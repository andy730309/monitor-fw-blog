---
title: "改一行校正邏輯就佔站三小時？用 Python 數位孿生把白平衡校正站搬進 CI"
date: 2026-11-27
tags: [DDC/CI, 白平衡校正, 自動化測試, 數位孿生, CI, Chroma, CA-410]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-27
---

## 前置知識

想像你要訓練一個飛行員，但每次練習都得真的開一架飛機上天，而且飛機只有一台、每小時的油錢還很貴。你會怎麼做？答案是先進模擬機，把引擎熄火、儀表失靈、通訊中斷這些狀況人為灌進去，讓學員在安全環境裡把反應練成肌肉記憶，再上真機。

產線的白平衡校正站就是那架飛機。一台顯示器（DUT）要經過訊號產生器（Chroma 2238）打測試圖案、色度計（CA-410）量色度、再透過 DDC/CI 寫 RGB gain，閉式迭代到色差達標。校正腳本改一行邏輯，就得排隊佔用實體站驗證；真正難搞的異常——匯流排忙碌、儀器斷線、圖案沒切換——偏偏只在夜間 regression 才冒出來，白天想重現都重現不了。

數位孿生（digital twin）就是把這三路儀器的行為用程式模擬出來，讓校正腳本在沒有硬體的電腦上也能跑。它不是要取代實站量測，而是把「邏輯寫錯、時序競態、異常恢復路徑沒寫」這類問題，在提交到產線前就撈掉。

> **提示**：這套做法的價值不在模擬得多像，而在「可重現」。實站上三個月難得一見的 bus busy，在孿生裡一個開關就能注入，nightly 每次都跑得到。

## 技術核心

數位孿生是一層可程式化、可注入故障、可加速時間的虛擬儀器介面，讓同一支校正腳本既能接真儀器、也能接模擬器，而不用改校正邏輯。

先看整塊地圖：三路虛擬儀器（Chroma、CA-410、DDC/CI）被一個協調器串起來，校正腳本只跟抽象介面講話。

```mermaid
%% 圖：白平衡校正站數位孿生架構
flowchart LR
    S[校正腳本] -->|SCPI 指令| C[Chroma 虛擬訊號源]
    S -->|setvcp/getvcp| D[DDC/CI 虛擬匯流排]
    S -->|量測要求| M[CA-410 虛擬色度計]
    C -->|測試圖案| P[DUT 畫面模型]
    D -->|RGB gain| P
    P -->|光訊號| M
    M -->|xyY/ΔE| S
    F[故障注入器] -.->|bus busy/NOT_READY| D
    F -.->|斷線| M
    F -.->|pattern 失敗| C
```

圖 1．白平衡校正站數位孿生架構（自製，依 ddcutil 公開文件與情境推演）

### 先搞懂 DDC/CI 的讀寫語意

要模擬得對，得先知道真實 DDC/CI 怎麼運作。Host 用 DDC/CI 設備地址 0x37 對顯示器讀寫 VCP（Virtual Control Panel）feature code；EDID 則在 0x50，兩者別混在一起[^1]。VCP code 範圍是 0 到 255，分成連續值（Continuous）、非連續值（Non-continuous）、表格（Table）三種類型，並標註可讀寫（RW）、唯讀（RO）或只寫（write-only）[^2]。

關鍵陷阱在寫入：`setvcp` 收到的是 I2C 層級的 ACK，只代表指令送到匯流排，不代表顯示器已經把 gain 套用完成。ddcutil 預設會在寫入後自動 `getvcp` 回讀驗證，除非你用 `--noverify` 跳過；write-only 的 feature 則無法驗證[^3]。

```mermaid
%% 圖：setvcp 寫入與 getvcp 回讀驗證握手
sequenceDiagram
    participant S as 校正腳本
    participant B as DDC/CI 匯流排
    participant M as 顯示器
    S->>B: setvcp(code, value)
    B->>M: I2C Write (0x37)
    M-->>B: ACK（僅匯流排層）
    Note over S,M: ACK ≠ 已套用，需 settle 時間
    S->>B: getvcp(code)
    B->>M: I2C Read (0x37)
    M-->>S: 實際值
    alt 實際值 ≠ 寫入值
        S->>S: 指數退避重試
    else 一致
        S->>S: 進入量測
    end
```

圖 2．setvcp 寫入與 getvcp 回讀驗證握手（自製，依 ddcutil setvcp 文件推演）

> **待查證**：ddcutil 建議的 40–200ms 等待時間，究竟來自 MCCS 規格明訂或經驗值，目前沒有查到官方條文，本文按「業界慣例」處理，實際專案要對照 MCCS 版本文件。

### VCP feature 對照表

下表整理校正腳本會碰到的 feature code。0x10 亮度是已查證的 MCCS 定義；RGB gain 的 0x16/0x18/0x1A 在本文標為示意，官方定義待查證。

表 1．校正腳本 VCP feature 對照（部分示意）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| 0x37 | — | DDC/CI 設備地址 | I2C 上的 DDC/CI 位址，已查證[^1] | 0x37 |
| 0x50 | — | EDID 設備地址 | EDID 讀取位址，已查證[^1] | 0x50 |
| 0x10 | 1 byte | 亮度 | Luminance，已查證 MCCS 定義[^2] | 50 |
| 0x16 | 1 byte | 紅 gain | 示意，MCCS 官方定義待查證 | 50 |
| 0x18 | 1 byte | 綠 gain | 示意，MCCS 官方定義待查證 | 50 |
| 0x1A | 1 byte | 藍 gain | 示意，MCCS 官方定義待查證 | 50 |

> **注意**：0x62 在 MCCS 2.2a 是 Audio: speaker volume，不是白平衡增益。把 0x62 當 gain 寫，動到的是喇叭音量，這是前幾個回合已經踩過並釐清的坑。

### 虛擬 DDC/CI 匯流排：把 ACK 與執行分開

模擬層要如實反映「ACK 不等於執行完成」。底下把寫入後需要 settle 時間這件事直接寫進 `setvcp`，並讓故障注入能模擬 bus busy 與 Null Message 的兩種語意。

```python
"""
產線白平衡校正站 - 數位孿生與虛擬除錯框架
情境模擬（依公開規格推演）。非公開晶片/儀器暫存器地址與 Macro 均標註示意。
DDC/CI 行為已依 ddcutil 公開文件查證；Chroma/CA-410 SCPI 指令集為示意，待查證。
"""

import asyncio
import enum
from dataclasses import dataclass


class DdcCiStatus(enum.IntEnum):
    OK = 0x00
    NOT_READY = 0x01   # 示意：Null Message「not ready」，官方位元定義待查證
    UNSUPPORTED = 0x02  # 示意：Null Message「不支援」，官方位元定義待查證
    BUS_BUSY = 0x03     # 示意：匯流排衝突，非 MCCS 標準定義


@dataclass
class VcpFeature:
    code: int
    value: int
    max_value: int = 100
    writable: bool = True


class DdcCiVirtualBus:
    """模擬 DDC/CI 匯流排。地址 0x37 為 ddcutil 公開定義，EDID 為 0x50。"""

    DDC_CI_ADDR = 0x37  # 已查證：ddcutil / MCCS 公開定義

    def __init__(self) -> None:
        self.features: dict[int, VcpFeature] = {}
        self._lock = asyncio.Lock()
        self._bus_busy = False
        self._inject_fault: DdcCiStatus | None = None

    def register_feature(self, code: int, value: int, max_value: int = 100) -> None:
        self.features[code] = VcpFeature(code, value, max_value)

    async def getvcp(self, code: int) -> tuple[DdcCiStatus, int]:
        """讀取 VCP feature。已查證：ddcutil getvcp 對應 DDC/CI Read Feature。"""
        async with self._lock:
            if self._bus_busy:
                return DdcCiStatus.BUS_BUSY, -1
            if self._inject_fault is not None:
                fault, self._inject_fault = self._inject_fault, None
                return fault, -1
            feat = self.features.get(code)
            if feat is None:
                return DdcCiStatus.UNSUPPORTED, -1
            return DdcCiStatus.OK, feat.value

    async def setvcp(self, code: int, value: int) -> DdcCiStatus:
        """
        寫入 VCP feature。已查證：setvcp 僅收到 I2C 級 ACK，不保證已執行；
        ddcutil 預設 getvcp 回讀驗證（--noverify 可跳過）。
        """
        async with self._lock:
            if self._bus_busy:
                return DdcCiStatus.BUS_BUSY
            if self._inject_fault is not None:
                fault, self._inject_fault = self._inject_fault, None
                return fault
            feat = self.features.get(code)
            if feat is None or not feat.writable:
                return DdcCiStatus.UNSUPPORTED
            feat.value = min(max(value, 0), feat.max_value)
            # 示意：真實晶片的事務時序與 settle 時間非公開規格
            await asyncio.sleep(0.05)
            return DdcCiStatus.OK

    def inject_fault(self, status: DdcCiStatus) -> None:
        self._inject_fault = status

    def set_bus_busy(self, busy: bool) -> None:
        self._bus_busy = busy
```

這段程式碼裡，`0x37`、`0x50`、`setvcp`／`getvcp` 的語意、`--noverify` 的存在，都是查過 ddcutil 文件的；`NOT_READY`／`UNSUPPORTED` 的具體數值、bus busy 狀態碼、0.05 秒的 settle 時間都是示意，註解已標清楚。新人抄這段去用之前，第一件事是把「示意」的地方換成你手上 NDA 文件的真實定義。

### 故障注入：把夜間偶發變成 nightly 必現

校正腳本最怕的不是算不準，而是異常來了不知道怎麼恢復。把異常做成可注入的開關，重試與恢復路徑才測得到。

```mermaid
%% 圖：故障注入與重試恢復狀態
stateDiagram-v2
    [*] --> 寫入gain
    寫入gain --> 回讀驗證: setvcp OK
    回讀驗證 --> 量測: 值一致
    回讀驗證 --> 退避重試: 值不符/NOT_READY
    退避重試 --> 寫入gain: 重試 < 3 次
    退避重試 --> 回報失敗: 重試耗盡
    量測 --> 收斂判斷: xyY 回傳
    收斂判斷 --> [*]: ΔE 達標
    收斂判斷 --> 寫入gain: 未達標且未超迭代
    量測 --> 重連: CA-410 斷線
    重連 --> 量測: 重建連線成功
```

圖 3．故障注入與重試恢復狀態（自製，依校正流程推演）

指數退避重試最多 3 次、間隔 50ms → 100ms → 200ms 是本文採用的示意參數，最佳次數與間隔待查證。CA-410 斷線的處理順序是 drain → 重建連線 → 身分查詢，再恢復量測；圖案切換後要等 pattern stable 才量，避免抓到過渡畫面。

### 收斂門檻不能小於儀器精度

白平衡閉式解用 RGB gain 迭代把色度推向 D65 白點（x=0.3127、y=0.3290）。這裡有個新手常犯的錯：把 ΔE 門檻訂得比色度計精度還小。CA-410 的色度精度本文按 ±0.002／±0.003 的量級處理（官方來源待查證），門檻若訂在精度之內，腳本會在雜訊裡來回震盪，永遠收斂不了，或假收斂後到客戶端被退件。

> **待查證**：CA-410 色度精度 ±0.002／±0.003 的官方頁碼、Jacobian 阻尼參數在實際 scaler 上的適用性，都要對照 Konica Minolta 官方文件與手上 NDA 規格確認[^5]。

### 接進 CI：讓每次提交都跑過異常路徑

數位孿生真正的威力在 CI。nightly 把正常路徑與四類故障注入各跑一遍，校正腳本有任何時序或恢復邏輯的回歸，當天就抓到，不用等產線夜班。每次執行結果要綁 FW build hash、DUT 序號、bench ID、params_hash 上傳 MES，偏色時才追得出是腳本版本還是韌體版本造成[^6]。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 顯示器產線的白平衡校正站，takt 本來就緊。PE 改了一行 gain 收斂的比例係數，想壓低迭代次數，直接在實站上試。第一次跑，夜間 regression 冒出三台 DUT 校正失敗，錯誤碼都是 `getvcp 驗證失敗`。FAE 到產線看，機台外觀正常、DDC/CI 也讀得到亮度，但 RGB gain 寫下去回讀就是舊值。

協定層拆開看，問題有兩層。第一層是 PE 把 `setvcp` 的 I2C ACK 當成 gain 已套用，寫完立刻量測，量到的是還沒生效的 gain，閉式解朝錯誤方向修正，越修越偏。第二層是那三台 DUT 剛好遇到 DDC/CI 匯流排忙碌，`setvcp` 回的是 busy，腳本沒區分 busy 與 not ready，一律重試三次就報失敗，白白浪費 takt。

因為沒有離線環境，PE 只能站在產線一台一台試，改一行、跑一輪、等結果，一個下午就燒掉三小時站點時間。後來把這套數位孿生接上，`bus busy` 與 `NOT_READY` 用開關注入，同樣的腳本在本機十幾秒就重現出「寫後立刻量測」與「busy 誤判為 not ready」兩個 bug，改完再跑 nightly 全綠，才排程上實站驗證。

> **注意**：這個案例是依公開規格推演的模擬情境，不是真實客戶或產品事件。真實專案的儀器指令、時序與重試參數，請對照你手上的儀器手冊與 NDA 文件。

## 新人避坑指南

- **ACK 不等於執行**：`setvcp` 收到 I2C ACK 只代表指令上匯流排，要 `getvcp` 回讀才算數。除非走效能關鍵路徑並記錄原因，否則別用 `--noverify` 跳過驗證[^3]。
- **Null Message 有兩種語意**：「not ready」要重試，「不支援」要直接回報。兩者當成同一種錯誤處理，不是空轉就是誤判。
- **0x37 與 0x50 分清楚**：DDC/CI 在 0x37，EDID 在 0x50，寫錯位址讀到的東西完全不一樣[^1]。
- **0x62 不是白平衡**：那是 Audio speaker volume。RGB gain 用 0x16/0x18/0x1A（本文標示意，官方定義待查證）。
- **門檻要大於精度**：收斂 ΔE 門檻訂在色度計精度之內，只會得到震盪或假收斂。
- **示意就標示意**：非公開的暫存器、Macro、SCPI 指令，程式碼註解要寫「示意地址，非實際晶片規格」，別讓新人誤以為是官方定義。
- **結果要能追溯**：build hash、序號、bench ID、params_hash 四個欄位缺一不可，出事才追得到。

## 思考題

ddcutil 的 `setvcp` 預設會做 `getvcp` 回讀驗證，但文件也提到 write-only 的 feature 不驗證。請查 MCCS 公開背景文件，回答：為什麼 write-only feature 無法回讀驗證？如果你的校正參數恰好被定義成 write-only，數位孿生該怎麼調整驗證策略才不會給出假綠燈？

<details>
<summary>提示</summary>

想想「回讀」這個動作本身需要什麼條件，以及 write-only 在 MCCS 的 RW/RO/write-only 三分類裡代表什麼。答案要能對應到你手上 MCCS 版本的章節。
</details>

## 常見問題

### 數位孿生要模擬到多像？需要把面板光譜也建進去嗎？

不需要。數位孿生的目的是驗證校正腳本的邏輯、時序與異常恢復，不是取代實站量測。面板光譜、CCMX/CCSS 修正這些影響量測精度的部分，留在實站與校正流程處理；孿生只要能重現「寫入→回讀→量測→收斂」的資料流與故障路徑就夠了。

### 故障注入要注入哪些情境才夠？

至少四類：DDC/CI bus busy、Null Message 的 NOT_READY、CA-410 連線中斷、Chroma 圖案切換失敗。這四類涵蓋了匯流排、控制面、量測儀器、訊號源四個環節，是夜間 regression 最常曝光的異常組合[^7]。

### 指數退避重試 3 次、50/100/200ms 是標準值嗎？

不是標準值，是本文採用的示意參數。最佳重試次數與間隔要依你的匯流排負載與儀器時序實測標定，本文標「待查證」。抄去用之前，先在你的 bench 上量出真實的 busy 持續時間再決定。

### 校正結果為什麼要綁 params_hash？

build hash 只記錄韌體版本，但校正行為還受腳本參數（收斂門檻、重試次數、gain 初始值）影響。把這些參數算成 hash 一起上傳，偏色時才能分辨是韌體改了、還是有人調了校正參數。

## 參考資料

1. ddcutil Documentation — Command Overview（官方）：https://www.ddcutil.com/commands/
   （已查證：detect／capabilities／getvcp／setvcp／vcpinfo／scs 指令；DDC/CI 設備地址 0x37 與 EDID 0x50）

2. ddcutil Documentation — Monitor Control Command Set (MCCS) background（官方）：https://www.ddcutil.com/mccs_background/
   （已查證：VCP feature code 0–255、Continuous／Non-continuous／Table 三類型、RW／RO／write-only、MCCS 版本時間線）

3. ddcutil Documentation — setvcp command detail（官方）：https://www.ddcutil.com/command_setvcp/
   （已查證：setvcp 語法、--noverify、預設 getvcp 回讀驗證、write-only feature 不驗證）

4. Linux Kernel — I2C/SMBus Subsystem（官方）：https://www.kernel.org/doc/html/latest/i2c/
   （已查證：I2C 協定概要、i2c-dev userspace 介面、fault codes）

5. Konica Minolta CA-410 catalog（官方，PDF 內容未逐頁核對）：https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf
   （待查證：CA-410 指令集、量測時間、低亮度不確定度與色度精度頁碼）

6. monitor-test-automation skill（本地知識庫，非網頁來源）
   （ddcutil 命令列用法、pytest + CI 整合、結果綁 build hash 與 bench ID 的建議）

7. monitor-color-calibration skill（本地知識庫，非網頁來源）
   （工廠色彩校正流程、CA-410 與 spectroradiometer 比較、收斂門檻與儀器精度的關係）

[^1]: ddcutil Documentation, Command Overview, 官方線上文件（查證日 2026-11-27）。DDC/CI 設備地址 0x37、EDID 0x50。
[^2]: ddcutil Documentation, MCCS background, 官方線上文件（查證日 2026-11-27）。VCP code 0–255、三種 feature 類型、RW／RO／write-only 分類。
[^3]: ddcutil Documentation, setvcp command detail, 官方線上文件（查證日 2026-11-27）。--noverify、預設回讀驗證、write-only 不驗證。
[^4]: Linux Kernel, I2C/SMBus Subsystem, 官方線上文件（查證日 2026-11-27）。I2C ACK 層級語意。
[^5]: Konica Minolta, CA-410 catalog, 官方 PDF（內容未逐頁核對，頁碼待查證）。
[^6]: monitor-test-automation skill, 本地知識庫（非公開文件）。結果綁 build hash／bench ID 的建議。
[^7]: monitor-color-calibration skill, 本地知識庫（非公開文件）。工廠校正流程與異常處理建議。
