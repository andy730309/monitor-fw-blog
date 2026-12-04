---
title: "Chroma 2238 SCPI 命令誤區與測試圖案切換延遲的確界分析"
date: 2026-12-03
tags: [Chroma, 2238, DDC/CI, automation, latency]
level: advanced
prerequisites: ["從零成為顯示器架構師 — P4 自動化測試", "Chroma 2238 SCPI 指令優化與測試圖案切換延遲的確界分析"]
series: "從零成為顯示器架構師"
topic_track: C
sources_checked: 2026-12-03
roadmap_stage: senior
---

## 前置知識

Chroma 2238 是一款多張 signal module 同時輸出不同解析度與 pattern 的視訊模式產生器。在系統廠的自動化測試站中，2238 通常透過 RS-232（115200、8-N-1）由 Python 腳本遠端控制。新人最容易踩的第一個坑是**把 2238 的公開命令集當成 SCPI 查詢模型**。2238 的使用者手冊公開的 general command 只有寫入式命令（§3.2.2）：`RUN TIM xxxx` 和 `RUN PTN xxxx`。公開命令表裡沒有 `*IDN?`、`*OPC?`、`SYST:ERR?` 這類 SCPI 查詢與 status reporting 定義。這意味著 `write()` 成功只代表位元進了 OS 的 UART buffer，不代表 VPG 已換圖、更不代表 DUT 畫面已穩定。這也是本文反覆強調的核心誤區：沒有完成回報，就不可能用「送完命令後 sleep 一個魔術數字」得到可證明的上界。

另一個常見陷阱是忽視佇列上限。2238 的 FIFO 佇列沒有公開上限，生產腳本一次排入幾十個 test step，每個 step 都送 `RUN PTN`，佇列長度跟著 step 數成長，**端到端延遲沒有上界**。固定 sleep 只是在「平均值」上賭博，尾段（queue 快滿時）自然最容易失敗。本文會展示如何用有界狀態通道把佇列長度上限控制在每個 (module, port) 只留一個 in-flight + 一個 pending 槽，從而取得確定的延遲上界 `D_state_max ≤ 2 × S_max`。

## 技術核心

### 命令分類：狀態命令可合併，交易命令不可合併

2238 的 `RUN PTN` 語意是「把目前輸出設成 pattern N」，屬於**狀態命令**（state command）：同一個目標重複送是冪等的，後送的值覆蓋先送的值。但腳本用嚴格 FIFO 逐筆送，於是連續切 102 → 103 → 104 → 105 時，四個 pattern 都會真的上屏，量測若落在 103 或 104 的過渡期，就會得到「對不上最終 pattern」的資料。

以下是架構示意的 Python 片段（已查證：命令字串與序列埠參數出自 2238 User's Manual §3.1、§3.2.2）：

```python
from dataclasses import dataclass, field
from enum import Enum

class CmdKind(Enum):
    STATE = "state"        # RUN TIM / RUN PTN：設定目前輸出狀態，可合併、可覆蓋
    TRANSACTION = "transaction"  # 單次觸發、不可被覆蓋（例如 SMART I/O pulse）
    QUERY = "query"        # 2238 公開命令集沒有；保留給其他儀器抽象層

@dataclass(frozen=True)
class SwitchRequest:
    kind: CmdKind
    module: int            # 0..3，對應四張 signal module（實際 mapping 待查證）
    port: str              # "HDMI1" / "DP1" / ...（port 語法待查證）
    timing: int | None     # RUN TIM 參數；None 表示沿用目前 timing
    pattern: int | None    # RUN PTN 參數
    seq: int               # 單調遞增序號，用於 coalescing 判斷
    enqueue_ns: int
    deadline_ns: int | None = None

# 重點：STATE 用「每個 (module, port) 只保留最新意圖」的單槽佇列；
# TRANSACTION 用有界 FIFO，滿了就對生產端施加背壓（block 或回報 BUSY），不可默默丟。
```

### 有界狀態通道：把佇列延遲壓到一個 service time

本文的「確界」核心在於建立有界狀態通道。因為每個 key 只有「一個 in-flight + 一個 pending」，一筆請求最壞等待一輪 in-flight（`S_max`），再加上自己的 service（`S_max`），所以：

```
D_state_max ≤ 2 × S_max
```

若用無界 FIFO，k 筆排隊時最壞延遲是 `k × S_max`，k 隨 test step 數量成長，**沒有上界**。這就是症狀 1「尾段失敗率變高」的數學解釋。

延遲預算把 S_max 拆成可量測的分段：

```python
from dataclasses import dataclass

@dataclass
class LatencyBudget:
    t_uart_s: float          # 可由命令長度與 baud rate 算：bytes*10/115200
    t_vpg_s: float | None    # 待查證：8K 廠商稱 0.2 s；其他 timing 需實測
    t_link_s: float | None   # 實測：capture card 看到第一個新畫格
    t_scaler_s: float | None # 實測：DUT 鎖定、HDR/local dimming 套用
    t_panel_s: float | None  # 實測：CA-410 讀值穩定（ΔL、Δxy 門檻）
    guard_s: float           # 專案 policy，例如 max(3σ, 10% × 總和)

    def s_max(self) -> float:
        parts = [self.t_uart_s, self.t_vpg_s, self.t_link_s,
                 self.t_scaler_s, self.t_panel_s]
        if any(p is None for p in parts):
            raise ValueError("預算未量測完整，不可宣稱上界")
        return sum(parts) + self.guard_s
```

UART 分段可直接算：

```
t_uart = 命令位元數 × 10 bits ÷ 115200 bit/s
14 bytes ≈ 1.22 ms
20 bytes ≈ 1.74 ms
```

相對於數百毫秒的 settle，UART 幾乎可以忽略；**真正的成本在 VPG、link、scaler、panel**。把 0.2 秒當全部，等於只算了 `t_vpg` 的一部分。

### 完成偵測：用外部觀測取代 *OPC?

沒有 `*OPC?` 就只能「看畫面」。兩個互補的 settle detector：

1. **Capture card 畫格穩定**：連續 K 張畫格的 hash 相同，且與目標 pattern 的參考 hash 相符。
2. **CA-410 讀值穩定**：連續 M 次取樣的亮度與色度變化低於門檻（門檻依量測不確定度與製程規格訂，需在專案內驗證）。

```python
def wait_frame_stable(capture, target_hash, k=3, poll_s=0.02, timeout_s=1.0):
    same = 0
    end = time.monotonic() + timeout_s
    while time.monotonic() < end:
        h = capture.grab_hash()
        if h == target_hash:
            same += 1
            if same >= k:
                return True
        else:
            same = 0
        time.sleep(poll_s)
    return False
```

把 settle detector 的實測時間分布（p50、p99、max）回填到 `LatencyBudget`，才有資格說 `S_max`。**只用平均值 + 固定 sleep，不能稱為上界。**

### 排程：用 deadline 反推送出時間，而不是量測前才等

這段的重點不是程式炫技，而是把「量測前 sleep 500 ms」換成「**先證明 S_max，再要求系統在 deadline 前完成**」。UPH 要提升，應該從 `S_max` 的分段下手（例如換 module、降低 timing 切換次數、把同 timing 的 pattern 排在一起），而不是把 sleep 調小。

```python
def schedule_switch(channel, req, measure_at_ns, budget, now_ns):
    s_max_ns = int(budget.s_max() * 1e9)
    latest_dispatch = measure_at_ns - s_max_ns
    if now_ns > latest_dispatch:
        raise RuntimeError(
            f"deadline missed: need dispatch by {latest_dispatch}, now {now_ns}"
        )
    channel.submit_latest(req)
    if not channel.wait_idle(timeout_s=s_max_ns / 1e9):
        raise TimeoutError("switch did not settle within S_max")
```

### 多模組與 DDC/CI 的 barrier

多模組時，`channel` 的 key 必須含 `(module, port)`；log 也要記 `(module, port, timing, pattern, seq, enqueue_ns, settle_ns)`。沒有這幾個欄位，報表就無法回答「這個 pattern 到底送到哪個輸出」。

```python
def read_brightness_after_settle(dut, channel, req, budget):
    channel.submit_latest(req)
    if not channel.wait_idle(timeout_s=budget.s_max()):
        raise TimeoutError("pattern switch not settled; skip DDC/CI read")
    # 此時才碰 DDC/CI，避免在 link retrain 窗口讀到 NAK 或舊值。
    return dut.getvcp(0x10)  # MCCS VCP 0x10 = brightness（公開定義）
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠的 4K 144Hz 機種進入 DVT，lab 的 nightly 影像品質測試台與產線白平衡校正站共用一台 Chroma 2238。2238 插了四張 signal module，同一時間餵四個測試站位：A 站跑 HDMI 4K144、B 站跑 DP 2K240、C 站跑 HDMI 4K60 HDR、D 站做白平衡校正。控制端是一支 Python 腳本，透過 USB 轉 RS-232 送 `RUN TIM`／`RUN PTN`，量測端是 CA-410 加 DDC/CI 讀值。

一週內陸續冒出四個問題：

1. **夜間測試尾段（最後 10%）的失敗率是前段的 3 倍。** 白天單站手動跑都正常，晚上四站並行、命令密集時才發作。失敗大多是「量到的色彩座標對不上 pattern」，重跑又不一定重現。

2. **切 pattern 後的第一次 DDC/CI 讀值常 timeout。** 包裝層重試兩次會過，但偶爾讀到的是上一個 pattern 的亮度，造成校正 gain 算錯，複驗才被攔下。

3. **UPH 卡在換圖。** 工程師把腳本的固定 sleep 從 500 ms 一路降到 200 ms，測試時間縮短了，但失敗率飆高；調回 500 ms 又達不到產能目標。沒人說得出「到底最少要等多久」。

4. **報表無法回溯。** 四個模組共用一條命令流，log 只記 `RUN PTN 105`，沒記命令落到哪張卡、哪個 port。出事時只能重跑，不能舉證。

工程師一開始懷疑「2238 換圖不穩」或「CA-410 飄移」，但手動操作 2238 面板換圖、用碼錶計時，看起來都在 0.2 秒上下。真正的問題不是儀器壞，而是控制程式把三個不同性質的東西混在一起：**狀態命令、交易命令、完成偵測**。

## 新人避坑指南

- **看懂命令類型**：2238 的 `RUN TIM`/`RUN PTN` 是 write-only，非 SCPI 查詢模型。寫 Code 前先分類：是 STATE（可覆蓋、合併）還是 TRANSACTION（有界 FIFO、背壓）。
- **建立有界通道**：每個 (module, port) 只保留最新的 pending request。交易命令用有界 FIFO，滿了就施加背壓，不可默默丟棄。
- **量測前必須 settle**：固定 sleep 不是上界。量測前必須通過外部 settle detector（capture card hash 穩定或 CA-410 讀值收斂），才能進行 DDC/CI 讀值。
- **DDC/CI 切換期間停讀**：timing 切換伴隨 HPD 與 link retrain，DDC/CI I2C 通道會 NAK/逾時。`setvcp` 沒報錯 ≠ 畫面已套用；`getvcp` timeout ≠ DUT 壞掉，可能只是還在 retrain。切換期間停止 DDC/CI 讀值，settle 通過後再 `getvcp` 驗證。
- **log 必須追溯**：log 必含 `(bench_id, instrument_sn, module, port, timing, pattern, seq, fw_build_hash, dut_sn)`，供 traceability 與 RMA 分析。不要只記 `RUN PTN 105`。
- **把延遲拆成分段**：先量測 `t_uart`、`t_vpg`、`t_link`、`t_scaler`、`t_panel` 的分布（p50/p99/max），再填 `LatencyBudget`；未量到的欄位保持 `None`，不可用猜的。

## 思考題

請新人試著算出一條 14 bytes 的 `RUN PTN 1234 ;` 命令在 115200 8-N-1 下的 UART 傳輸時間，並說明為什麼這個時間相對於 VPG 換圖 settle time 可以忽略不計。答案請在 `<details>` 標籤中隱藏。

<details>
<summary>點此查看答案（滑鼠點擊後顯示）</summary>

t_uart = 14 bytes × 10 bits ÷ 115200 bit/s ≈ 1.22 ms。VPG 換圖的 settle time 常見數量級是 0.1–1.0 s，即使是廠商宣傳的 0.2 s（8K 特指），也比 1.22 ms 大兩個數量級。因此在包含 link retrain、scaler 重鎖、panel 穩定在內的完整連結中，UART 傳輸時間可以視為可以忽略的常數，真成本在後面幾個分段。

</details>

## 參考資料

1. Chroma ATE，Model 2238 Video Pattern Generator 產品頁（最多四張 signal module、同時輸出四種解析度與 pattern、8K 換圖約 0.2 秒、2000 timing／5000 pattern、Gigabit Ethernet、VPG Master 與 SDK、SMART I/O GPIO/+5V）：https://www.chromaate.com/en/product/video_pattern_generator_2238_287 （官方；本回合已抓取）
2. Chroma ATE，Video Pattern Generator 2238 Datasheet：https://www.chromaate.com/downloads/catalogue/Video/2238-EN.pdf （官方；PDF 未逐頁解析，具體數字待查證）
3. Chroma ATE，Video Pattern Generator 2238 User's Manual（§3.1 RS-232 115200、8-N-1；§3.2.2 General Commands `RUN TIM`／`RUN PTN`；公開命令表無 `*OPC?`／`SYST:ERR?`）：https://www.acquisys.fr/wp-content/uploads/2018/06/en_2238_usermanual_1709rv.pdf （官方文件，非官方鏡像；本回合沿用前作已核對內容）
4. ddcutil，`setvcp`（I2C 層只回 request packet received、沒有執行成功 ack；預設以 `getvcp` 驗證；`--noverify` 可跳過）：https://www.ddcutil.com/command_setvcp/ （官方；本回合已抓取）
5. ddcutil，Command Overview（`detect`／`getvcp`／`setvcp`／`scs`、`--bus`／`--display`）：https://www.ddcutil.com/commands/ （官方）
6. IVI Foundation，Specification Downloads（SCPI-99 由 IVI Foundation 維護；common command 與 status reporting 的定義）：https://ivifoundation.org/specifications/default.html （官方；本回合未逐節核對 `*OPC?` 條文，標待查證）
7. MCCS／VCP 定義（VCP 0x10 = brightness、0x62 = audio speaker volume 等；實際白平衡常用 vendor-defined VCP，需對照 DUT 的 capabilities string）：VESA Monitor Control Command Set（MCCS）標準，VESA 會員下載；本回合未取得公開全文頁碼，**待查證**。
