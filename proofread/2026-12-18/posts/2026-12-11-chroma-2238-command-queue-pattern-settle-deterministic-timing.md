---
title: "sleep 加到 800 ms 還是不準？Chroma 2238 指令佇列與換圖延遲的確定性時序設計"
date: 2026-12-11
tags: [Chroma-2238, SCPI, RS-232, DDC-CI, factory-calibration, deterministic-timing, Python, test-automation]
level: advanced
prerequisites: ["Chroma 2238 遠端控制與 test pattern 自動化（G3e）", "Python 非同步三路管線與背壓控制（G3m）", "產線白平衡校正閉式解與 DDC/CI 寫入時序（G3d）"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-11
---

## 前置知識

先看一個舞台比喻。產線換測試圖案，像工作人員在舞台上換布景：你喊一聲「換」，不等於布景已經到位，更不等於演員已經站定。如果你在喊完的瞬間就按下相機快門，拍到的是工作人員還在搬道具的畫面。校正腳本裡的 `sleep(0.4)` 就是「喊完之後閉著眼睛等 0.4 秒」，它不檢查布景到底換好了沒；只要今天道具比較重、或演員走得比較慢，你就會拍到半成品。

換圖這件事牽涉三條完全不同時間尺度的時間軸，很多「sleep 越加越長還是不準」的案子，就是把三條混成一條。

表 1．換圖流程的三條時間軸

| 時間軸 | 起點到終點 | 量級 | 你能觀測到什麼 | 依據 |
|---|---|---|---|---|
| 匯流排傳輸時間（wire time） | 主機送出第一個位元到最後一個位元 | 毫秒以下 | 只能算，不能量 | 115200 8-N-1 換算[^1] |
| 命令處理時間（device processing） | 裝置收到完整命令到回覆 OK／NG | 依裝置，需實測 | 序列埠上的回應字串 | 手冊 Chapter 3[^1] |
| 畫面穩定時間（settle） | 命令被接受後，DUT 畫面真正穩定到可量測 | 數百毫秒到數秒 | 只能用量測值間接判斷 | 待查證（依面板與圖案） |

把這三條分開之後，第一個結論很反直覺：序列埠從來不是瓶頸。115200 8-N-1 每個字元 10 個位元，換算下來一個位元組約 86.8 µs；`RUN PTN 1;` 加 CRLF 共 12 個位元組，線上時間大約 1.04 ms。你就算把 baud rate 拉到兩倍，對整體校正節拍的幫助也只有 1 ms 等級。真正吃掉 takt time 的，是「裝置處理」與「畫面穩定」這兩段，而它們都不會自己告訴你完成了。

所以本篇的關鍵字是**確界**：不是「大概等這樣應該夠」，而是「這一段有明確的完成事件、有量測得到的上限、超標時有定義好的動作」。確定性時序不是把 sleep 調得更準，是把 sleep 從「完成條件」降級成「上限之內的等待策略」。

圖 1 是修正後的指令流。注意 `OK` 只回到「命令被接受」這一格，畫面穩不穩是另一段，要靠量測自己證明。

```mermaid
%% 圖：ACK 對齊的單筆 outstanding 指令流與換圖後收斂 gate
sequenceDiagram
  participant PC as 測試 PC
  participant VPG as Chroma 2238
  participant DUT as DUT 面板
  participant CA as CA-410
  PC->>VPG: RUN PTN 1
  VPG-->>PC: OK
  Note over PC,DUT: OK 只代表命令被接受，畫面尚未穩定
  PC->>CA: 量測第 1 次
  CA-->>PC: xyY
  PC->>CA: 量測第 2 次
  CA-->>PC: xyY
  alt 兩次差值在雜訊門檻內
    PC->>DUT: setvcp 寫入 gain
  else 差值過大且未達上限
    PC->>CA: 繼續量測
  else 超過上限
    PC->>PC: 隔離 DUT 並記錄
  end
```

圖 1．`OK` 是命令層的完成事件，畫面穩定要另外用收斂 gate 證明（自製）。

## 技術核心

一句話定義：確定性時序＝每個階段都有「可觀測的完成事件」與「量測得到的上限」，整條流程的 worst case 不超過 takt 預算，超標時有明確的隔離或重試動作。

### 先把 ACK 對齊：單筆 outstanding 佇列

Chroma 2238 的遠端介面是 ASCII 命令列，格式為 `Command [Parameter 0], [Parameter 1]... ;`，以分號結尾；裝置解析參數範圍後回覆 `OK`，異常回覆 `NG;BOUNDARY ERROR`；手冊也列出 `TIM`／`PAT` 這類縮寫與 `RUN TIM`／`RUN PTN` 命令[^1]。這是 write-only 的指令模型，不是完整的 SCPI 查詢模型，所以腳本不能假設有 `*OPC?` 或 `*IDN?` 可以問狀態（待查證：公開手冊 Chapter 3 未見 IEEE 488.2 共通命令）。

最常見的錯，是把「寫出去」當成「這一條結束」。於是程式連續送出三條命令，裝置依序回三個 `OK`；但主機端的讀取若慢了一拍，第二條命令讀到的是第一條的 `OK`，第三條讀到第二條的 `OK`。整條管線就**錯位一格**：程式以為 `RUN PTN` 成功，其實那個 `OK` 是上一條 `RUN TIM` 的回應；或者反過來，`RUN PTN` 根本還沒被處理，程式已經開始量測。

這種錯位在 log 裡長得很乾淨，因為每一條都「有 OK」。它的症狀是間歇性的「畫面是上一張」與「偶發 NG」，而且換一批 DUT、換一個夜班就又出現。

修正原則只有三條：

1. 同一時間只能有一條 outstanding 命令，送出後必須讀到對應的回應才放行下一條。
2. 開場先 drain 序列埠緩衝區，避免上一次連線殘留的回應被當成這一次的結果。
3. `NG` 不重試。`BOUNDARY ERROR` 的意思是參數超出範圍，重送一百次還是同一條錯；重試只對「傳輸層失敗」有意義，例如 timeout、序列埠斷線。

```python
# -*- coding: utf-8 -*-
"""Chroma 2238 單筆 outstanding 指令佇列（示意）。

已查證的協定事實：
- RS-232 115200 8-N-1、ASCII 命令列以分號結尾、回覆 OK / NG（手冊 Chapter 3, p.65）
- DDC/CI 走 /dev/i2c-n，從機位址 0x37（ddcutil 文件）
示意的部分：
- 各命令的實際處理時間上限、換圖 settle 上限，需依機種與實測標定（待查證）
"""

import time
from collections import deque
from dataclasses import dataclass, field

RESP_OK = "OK"
RESP_NG_PREFIX = "NG"


@dataclass
class Command:
    marker: str
    params: list = field(default_factory=list)
    timeout_s: float = 2.0          # 待查證：依實測最長處理時間加 margin
    kind: str = "generic"           # "timing" / "pattern" / "generic"
    coalescible: bool = False       # 只有同類、且後面沒有 barrier 才能合併

    def encode(self) -> bytes:
        # 手冊 p.65：參數以逗號分隔，命令以分號結尾（已查證）
        body = ", ".join(str(p) for p in self.params)
        text = f"{self.marker} {body};" if body else f"{self.marker};"
        return (text + "\r\n").encode("ascii")


class ChromaSession:
    """單 writer、單 outstanding。沒有 lock，因為同時只有一個 owner。"""

    def __init__(self, ser):
        self.ser = ser
        self._q: deque[Command] = deque()
        self._epoch = 0
        self.metrics = []            # (kind, t_send, t_ack, t_done)

    def drain_input(self) -> None:
        """開場或逾時後清空殘留回應，避免錯位一格。"""
        self.ser.reset_input_buffer()

    def _send_one(self, cmd: Command) -> str:
        t_send = time.monotonic()
        self.ser.reset_input_buffer()
        self.ser.write(cmd.encode())
        # 回應以分號結尾（手冊 p.65 範例）；實機格式若不同以實測為準（待查證）
        # 示意，不可照抄：timeout_s 在讀取返回後才比較。讀取本身是否在期限內結束，取決於序列埠 timeout，此處未設定（待查證）。
        raw = self.ser.read_until(b";")
        t_ack = time.monotonic()
        resp = raw.decode("ascii", errors="replace").strip().rstrip(";").strip()

        self.metrics.append((cmd.kind, t_send, t_ack, time.monotonic()))

        if t_ack - t_send > cmd.timeout_s:
            # 逾時不原地重送：先重建 session，再讓上層決定是否重試
            raise TimeoutError(f"{cmd.marker} 超過 {cmd.timeout_s}s")
        if resp.startswith(RESP_NG_PREFIX):
            # 參數錯誤重試無用，直接往外拋，由校正流程記錄並隔離
            raise ValueError(f"{cmd.marker} 回覆 {resp}")
        return resp

    def submit(self, cmd: Command) -> None:
        # 合併規則：只有「佇列尾端是同類且可合併」才允許後蓋前，
        # 例如連續切同一個 pattern；barrier 或量測會打斷這個條件。
        if cmd.coalescible and self._q and self._q[-1].coalescible \
                and self._q[-1].kind == cmd.kind:
            self._q[-1] = cmd
            return
        self._q.append(cmd)

    def barrier(self) -> None:
        """插入 barrier：之後的命令不得與之前的合併或跨越。"""
        self._q.append(Command("__BARRIER__", [], kind="barrier"))

    def run(self) -> None:
        while self._q:
            cmd = self._q.popleft()
            if cmd.marker == "__BARRIER__":
                continue
            self._send_one(cmd)
```

這段程式碼的重點不是語法，而是把「一次只有一條在飛」變成佇列層守得住的規則。只要有人想在中間插一條不等待的命令，就得自己面對 barrier；而 barrier 會讓合併失效，保證「切圖→量測→寫 gain」的順序不會被優化掉。

### 換圖延遲確界：用地板時間＋收斂 gate 取代固定 sleep

`RUN PTN` 回 `OK` 之後，DUT 還要走完垂直消隱、面板響應、scaler 重新鎖定這幾段，這些都不會有中斷通知給測試 PC。能直接觀測的是量測值本身。所以 settle 的判定要用「量測值的變化」來做，而不是用一個猜出來的常數。

實務上可以用三層 gate：

1. **地板時間（floor）**：命令被接受後先等一個下限，避開明顯還在切換的區間。這個值要實測，不能沿用別臺機種。
2. **收斂判定**：連續兩次（或三次）量測的差值小於儀器雜訊門檻，才視為穩定。門檻必須大於儀器重複性，否則你會一直在「假震盪」裡打轉。
3. **上限（cap）**：超過上限就判定不穩定，隔離該 DUT 進 rework，不要讓它把整站拖住。

圖 2 是這個 gate 的流程。注意它有一個「假穩定」的失敗模式：如果面板正在緩慢漂移，兩次取樣可能剛好落在很近的兩點。這也是為什麼低灰階不能只量兩次就收工，最好要求連續三次的差值都單調縮小，或把地板時間拉長到已知的漂移區間之後。

```mermaid
%% 圖：換圖後的可觀測收斂 gate
flowchart TD
  A[送出 RUN PTN 並收到 OK] --> B[地板等待 t_floor]
  B --> C[量測第 1 次]
  C --> D[量測第 2 次]
  D --> E{差值小於雜訊門檻}
  E -- 是 --> F[判定穩定，進入 DDC/CI 寫入]
  E -- 否 --> G{已達上限}
  G -- 否 --> C
  G -- 是 --> H[標記不穩定，隔離 DUT]
```

圖 2．把 settle 從「時間常數」改成「可觀測的收斂條件」（自製）。

```python
def wait_until_stable(measure, *, floor_s, cap_s,
                      tol_xy, tol_luma_pct, max_samples=8):
    """量到穩定為止；回傳 (xyY, 樣本數)。

    tol_xy / tol_luma_pct 必須大於 CA-410 的重複性（待查證：依量測速度與亮度分檔），
    否則會把儀器雜訊當成畫面還在動。
    """
    time.sleep(floor_s)                    # 地板時間：待查證，逐 pattern 標定
    deadline = time.monotonic() + cap_s
    prev = measure()
    samples = 1

    while samples < max_samples and time.monotonic() < deadline:
        cur = measure()
        samples += 1
        dxy = max(abs(cur[0] - prev[0]), abs(cur[1] - prev[1]))
        dl = abs(cur[2] - prev[2]) / max(prev[2], 1e-6) * 100.0
        if dxy <= tol_xy and dl <= tol_luma_pct:
            return cur, samples
        prev = cur

    raise TimeoutError(f"settle 超過上限：{samples} 次取樣仍未收斂")
```

這裡有一個產線常見的誤解：把 `cap_s` 設得很大「比較保險」。錯。cap 設大只是讓不穩定的 DUT 更晚被發現，takt 一樣被吃掉，而且你會失去「這批面板有問題」的早期訊號。cap 應該由 takt 反推，而不是由「怕失敗」決定。

### 總預算：從 takt 反推每段上限

確定性時序要能回答一個問題：這一輪校正最壞情況要多久？如果答不出來，產線的 UPH 就是靠運氣。

表 2．單輪白平衡校正的分段預算（示意）

| 階段 | 完成事件 | 上限來源 | 超標動作 |
|---|---|---|---|
| 送命令 | 收到 `OK`／`NG` | 實測 p99.9＋margin | 重建連線，該輪作廢 |
| 換圖 settle | 連續取樣收斂 | 逐 pattern 實測表 | 隔離 DUT |
| CA-410 量測 | 回傳完整 xyY | 依量測速度分檔 | 重試一次，再失敗隔離 |
| DDC/CI 寫入 | `getvcp` 回讀符合 | 交易延遲＋套用延遲 | 重試，超過次數隔離 |
| 持久化 | Save 命令完成 | 依 scaler 行為 | 標記未持久化，禁止出站 |

把每一段的上限加起來，再加上排程與通訊的固定開銷，才是這一站的 worst case。這個 worst case 必須小於 takt 除以並行度；如果超過，解法不是把 sleep 調小，而是改流程（例如把量測與寫入重疊、或把 settle 較長的 pattern 集中處理），或承認這個站點在現有硬體下達不到目標 UPH。

另外一個常被忽略的點：**時間要用 monotonic clock**。`time.time()` 會被 NTP 或手動改時間影響，校正腳本跑一整晚，只要系統對時一次，你的 deadline 就會變成負的或暴增。`time.monotonic()` 才是量測延遲該用的時鐘。

### DDC/CI 端是同一個錯誤：ACK 只到匯流排層

校正迴圈的另一半是寫入。DDC/CI 走 I2C，從機位址 0x37（EDID 在 0x50），Linux 上透過 `/dev/i2c-n` 操作[^2][^5]。`ddcutil setvcp` 回傳 0，代表這一筆 DDC/CI 交易被 DUT 的 DDC/CI slave 收下了；它**不**代表 scaler 已經把新值套用到面板，更不代表寫進 NVRAM。

所以寫入端也要有自己的完成事件：寫完後等一小段時間，用 `getvcp` 回讀，確認值真的變了；需要持久化的話，再送 Save Current Settings。這一整套的延遲要一起算進表 2 的預算，而不是只算 `setvcp` 那一次呼叫。

還有一個編號陷阱要點名：VCP `0x62` 在 MCCS 裡是 Audio speaker volume，不是白平衡。白平衡 gain 對應的是 `0x16`／`0x18`／`0x1A` 這一組（紅／綠／藍），黑位準是 `0x6C`／`0x6E`／`0x70`；精確指派與頁碼請對照 VESA MCCS 正式文件（多為會員／NDA，本地無 PDF，待查證）[^3]。把 `0x62` 當白平衡寫，會得到寫入成功、畫面卻沒變的假象，因為它動的是喇叭音量。

```python
def write_and_verify(ddci, vcp_code, value, *, tol=1, settle_s=0.08,
                     retries=3):
    """寫入 VCP 並回讀驗證。ddci 是薄包裝，內部呼叫 ddcutil。

    tol 與 settle_s 是示意值（待查證）：回讀容差依 VCP 特性與 scaler 行為、
    套用延遲依 scaler 與 DDC/CI slave 實作，都要用實測標定。
    """
    for _ in range(retries):
        if ddci.setvcp(vcp_code, value) != 0:
            time.sleep(0.1)
            continue
        time.sleep(settle_s)               # 待查證：套用延遲
        cur = ddci.getvcp(vcp_code)
        if cur is not None and abs(cur - value) <= tol:
            return True
        time.sleep(0.1)
    return False
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 廠的 PVT 試產，白平衡校正站的重測率一直在 10% 上下，夜班特別嚴重。站點的腳本長這樣：切 Chroma 圖案、`sleep(0.4)`、叫 CA-410 量一次、算 gain、`ddcutil setvcp` 寫入、下一輪。工程師的第一反應是「sleep 不夠」，於是 0.4 拉到 0.8，重測率掉到 7%，再拉到 1.2，掉到 6% 就下不去了；但 takt time 已經被吃掉三成，UPH 達不到目標。

現場 log 有兩個很不起眼的特徵。第一，`RUN PTN` 的回應時間分布很寬，大部分在幾十毫秒，偶爾會出現一秒多的離群值；那段時間剛好是產線另一臺設備在抓圖，測試 PC 的序列埠 USB 轉接器被排隊。第二，某些失敗批次的量測值不是亂跳，而是「整批偏一個方向」，像是量到上一張圖的殘影。

拆下去是三個因加乘。第一個是 ACK 錯位：腳本在某些路徑沒有讀完回應就送下一條，遇到那一次一秒多的離群，回應就累積了兩條，之後每一條都對到前一條的結果。第二個是 settle 用固定值：這批面板在低灰階的穩定時間比樣機長，0.8 秒還在斜坡上，CA-410 量到的數值本來就會偏低。第三個是寫入端只看 `setvcp` 的 return code，沒有回讀；有時候 gain 寫進去了但面板還沒套用，下一輪量到的其實是舊 gain 的效果，閉式解就會往錯的方向修正。

修正分成三塊。Chroma 端改成單筆 outstanding、開場 drain、`NG` 直接拋出、timeout 重建連線；換圖改成地板時間加收斂 gate，收斂門檻依亮度分檔；DDC/CI 端改成寫後回讀，並把 VCP 編號從 `0x62` 改成白平衡 gain 對應的那一組。上線後重測率降到 3% 以下，但真正讓產線有感的不是這個數字，而是 takt 的變異變小了：以前最慢的一輪會拖到兩倍時間，現在 worst case 有上限，排程可以照最壞情況排。

這個案例裡沒有哪一行程式「寫錯」，錯的是把三個不同的完成事件當成同一個：命令送出、命令被接受、畫面真的穩定。把它們分開之後，sleep 反而可以縮短，因為你不再需要為最壞情況留一大段安全係數。

## 新人避坑指南

**先問「這一段的完成事件是什麼」。** 是收到 `OK`、是回讀值符合、還是量測值收斂？答不出來的地方，就是你之後會被客訴的地方。

**一次只能有一條 outstanding。** 這不是效能問題，是正確性問題。序列埠是位元組串流，沒有訊息邊界；你不對齊，它就會幫你錯位。

**開場先 drain。** 上一次連線、上一次逾時留下的半個回應，會讓第一條命令就讀錯。這個 bug 在實驗室很難重現，在產線每天發生。

**`NG` 不要重試。** 參數錯誤重試一百次還是錯，而且會把真正的問題（參數表填錯、pattern 號碼不存在）蓋掉。重試只留給傳輸層失敗。

**不要把 sleep 當完成條件。** sleep 是「上限內的等待策略」。完成條件必須是可觀測事件；否則你只是在賭。

**settle 門檻要大於儀器重複性。** 門檻設得比 CA-410 的雜訊還小，你會量到「永遠不穩定」，然後把 cap 越開越大。門檻要依量測速度與亮度分檔標定。

**低亮度不要只量兩次。** 低亮度單次量測時間長、雜訊大，兩次剛好接近可能只是巧合。用三次單調收斂，或把地板時間拉到漂移區間之後。

**用 monotonic clock。** `time.time()` 會被對時改掉，`time.monotonic()` 不會。延遲量測與 deadline 一律用後者。

**DDC/CI 寫入要回讀，要持久化。** `setvcp` 回 0 只到匯流排層。沒有回讀的寫入，等於沒有驗證；沒有 Save 的寫入，斷電就不見。

**VCP 編號要對規格，不要憑記憶。** `0x62` 是喇叭音量。寫錯編號最可怕的不是失敗，是「成功但沒效果」。

**量測資料要留分布，不要只留平均值。** 你需要的是一個能排 takt 的 p99.9，不是一個好看的平均值。

## 思考題

以 115200 8-N-1 傳送 `RUN PTN 1;` 加 CRLF，匯流排上的傳輸時間大約多少？算出這個數字之後，請回答：為什麼它對「換圖後多久可以量」這個問題幾乎沒有幫助？如果量到的 settle p99.9 是 1.2 秒，而 takt 要求每輪 900 ms，你會先動哪一段？

<details>
<summary>想看答案再點開</summary>

每個字元 10 個位元（1 start＋8 data＋1 stop），115200 baud 換算約 11520 位元組／秒，一個位元組約 86.8 µs。`RUN PTN 1;` 是 10 個字元，加 CRLF 共 12 個位元組，約 1.04 ms。這個數字只描述「命令何時到達裝置」，不包含裝置解析參數的時間，更不包含 DUT 畫面穩定的時間；後兩者才是 settle 的主體。若 p99.9 是 1.2 秒而預算是 900 ms，先把三段拆開看哪一段超支：若是量測段，考慮降低單次量測次數或把量測與其他 DUT 重疊；若是 settle，考慮換 pattern 順序或改用收斂較快的圖案；真的都降不下來，就承認這個站在現有硬體下達不到目標 UPH，而不是把 cap 改小假裝它會過。

</details>

## 常見問題

### Chroma 2238 是 SCPI 儀器嗎？

它用的是 ASCII 命令列加 `OK`／`NG` 回應的模型，指令以分號結尾，手冊 Chapter 3 有 RS-232 設定與命令格式[^1]。有人會把它歸在「SCPI 類」遠端控制（個人經驗推論），但不要假設它支援 IEEE 488.2 的共通命令；公開手冊頁面沒有看到 `*IDN?`、`*OPC?` 這類查詢（待查證）。腳本若需要「完成」的確認，只能靠 ACK 與量測收斂自己建。

### `RUN PTN` 回 `OK`，是不是就代表畫面換好了？

不是。`OK` 代表命令被接受、參數在範圍內；畫面穩定是 DUT 端的事，Chroma 不知道你的面板要多久。這一點和「DDC/CI `setvcp` 回 0 不代表面板已套用」是同一個結構性問題。

### 為什麼不能直接把 settle 設成 3 秒，反正比較保險？

三個理由。第一，takt 被吃掉，UPH 直接掉。第二，不同 pattern、不同亮度、不同更新率的穩定時間不同，一個常數一定有人在等、有人在浪費。第三，最大的問題是它會掩蓋真正的失敗：面板真的不穩時，你只會看到「偶爾量不準」，而不是「這臺 DUT 被隔離」。

### CA-410 可以用 SCPI 控制嗎？

不行。CA-410 用的是 Konica Minolta 自家的指令集，基本命令與 CA-210／CA-310 相容；把它當 SCPI 下 `*IDN?` 只會等到 timeout（KM 手冊本地未有，待查證）[^4]。量測速度有分檔，低亮度會更慢，這也直接影響收斂 gate 的取樣策略。

### 收斂 gate 的門檻要怎麼定？

先量儀器重複性：同一張圖、同一個 gain，原文寫連續量 30 次，沒有手冊頁碼（待查證），不要當成規定次數。看 xy 與亮度的分布。門檻取比這個分布更寬一點的值，並且依亮度分檔（低亮度往往要放寬，個人經驗推論）。門檻訂得比儀器雜訊還小，你會得到一個永遠不會收斂的 gate。

### 多臺 DUT 共用一臺 Chroma，settle 要怎麼算？

settle 是「畫面」的性質，不是「儀器」的性質。同一臺 Chroma 切到不同 DUT，每臺的穩定時間可能不同，所以 settle 表要以「DUT 機種＋pattern＋更新率」為鍵，而不是以 Chroma 為鍵。共用儀器時還要處理排隊與 barrier，否則 A 臺的量測會卡在 B 臺的換圖後面。

## 參考資料

[^1]: Chroma，《2238 Video Pattern Generator User's Manual》Version 1.0（2017-09），Chapter 3 Communication，p.65–66：RS-232 115200 8-N-1、ASCII 命令列以分號結尾、`OK`／`NG;BOUNDARY ERROR` 回應、`TIM`／`PAT` 縮寫與 `RUN TIM`／`RUN PTN`。公開頁面 https://www.easymanua.ls/chroma/2238/manual?p=65 （非官方鏡像；官方 PDF 待查證）。

[^2]: Sanford Rockowitz，《ddcutil》文件：DDC/CI 透過 `/dev/i2c-n`，從機位址 0x37（DDC）與 0x50（EDID），`setvcp`／`getvcp` 與 `detect` 指令。https://www.ddcutil.com/ 、https://www.ddcutil.com/command_detect/ （專案官方文件）。

[^3]: VESA，《MCCS（Monitor Control Command Set）》：VCP 0x10 亮度、0x62 為 Audio speaker volume、白平衡 gain 0x16／0x18／0x1A 與黑位準 0x6C／0x6E／0x70、Save Current Settings 0xB0。https://vesa.org/vesa-standards/ （官方；多為會員／NDA 文件，本地無 PDF，精確頁碼待查證）。

[^4]: Konica Minolta，《CA-410 Display Color Analyzer》使用手冊與 CA-SDK2 文件：KM 自有指令集、量測速度分檔。本地未有，官方 URL 與頁碼待查證。

[^5]: Linux kernel documentation，《I2C/SMBus Subsystem》：`/dev/i2c` 使用者空間介面與 I2C 協定。https://www.kernel.org/doc/html/latest/i2c/index.html （官方文件）。
