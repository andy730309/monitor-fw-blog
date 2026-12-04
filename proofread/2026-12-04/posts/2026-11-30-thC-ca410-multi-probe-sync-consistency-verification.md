---
title: "CA-410 多探頭同步量測與跨站一致性校驗：Python 自動化腳本與 DDC/CI 匯流排仲裁"
date: 2026-11-30
tags: [DDC/CI, CA-410, Chroma 2238, 自動化測試, 產線校正, Python]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序", "多 DUT 並行校正站排程與 UPH 優化"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-30
---

## 前置知識

想像產線上有四個校正站，每個站都要量一台顯示器的白平衡。每個站需要三樣東西：一支 CA-410 彩度計探頭（量色度 xyY、色溫、DeltaE）、一台 Chroma 2238 訊號產生器（輸出測試圖案）、以及一條 DDC/CI 控制通道（透過 I2C 寫入 VCP 0x62/0x64/0x66 調 RGB gain（待查證：前後敘述不一致）、VCP 0x10 調亮度）[^1]。

問題來了：如果四個站同時啟動，卻只有一支 CA-410 探頭和一台 Chroma 訊號源，誰先用誰後用？如果兩個站同時對同一台顯示器的 DDC/CI 匯流排（I2C slave 位址 0x37）發 setvcp，I2C 起訖條件會碰撞，VCP 寫入失敗，白平衡收斂不穩，良率掉下來[^2]。

這篇文章要講的是：用 Python asyncio 寫一個排程器，讓多站在共享 CA-410 探頭、Chroma 訊號源與 DDC/CI 匯流排時不互相搶，並把多支探頭量到的結果做跨站一致性校驗，避免白平衡校正站因為資源爭奪而 rework。

讀這篇之前，建議先看過 DDC/CI 與 MCCS 入門（了解 VCP、setvcp/getvcp、I2C slave 0x37）[^3]，以及產線白平衡校正閉式解（了解 RGB gain 收斂與 DDC/CI 寫入時序）[^4]。多 DUT 並行校正站排程與 UPH 優化也是相關背景[^5]。

## 技術核心

本節核心定義：CA-410 多探頭同步量測與跨站一致性校驗，是以 Python asyncio 實作的產線排程器，管理 CA-410 探頭、Chroma 訊號源、DDC/CI 匯流排三類共享資源的互斥與佇列，並對多支探頭量到的同一 DUT 結果做 DeltaE 一致性校驗，失敗則標記複檢而不直接判失敗。

### 讀取與握手流程

單站白平衡校正的讀取／握手順序如下：

```mermaid
%% 圖：單站白平衡校正流程
sequenceDiagram
    participant Station as 校正站
    participant Scheduler as 排程器
    participant CA410 as CA-410 探頭
    participant Chroma as Chroma 2238 訊號源
    participant DDC as DDC/CI 匯流排 (I2C 0x37)
    participant DUT as 顯示器 DUT

    Station->>Scheduler: 提交校正工作 (dut_serial, target_xy)
    Scheduler->>CA410: 取得探頭鎖 (FIFO 佇列)
    CA410-->>Scheduler: 鎖取得
    Scheduler->>Chroma: 取得訊號源鎖 (FIFO 佇列)
    Chroma-->>Scheduler: 鎖取得
    Scheduler->>DDC: 取得 per-monitor 匯流排鎖 (dut_serial)
    DDC-->>Scheduler: 鎖取得
    Scheduler->>DDC: EDID 前置檢查 (read block 0)
    DDC-->>Station: EDID 正確？
    Station->>Chroma: 輸出白場測試圖案 (SCPI)
    Chroma-->>Station: 圖案輸出中
    Station->>CA410: 量測色度 xyY、色溫
    CA410-->>Station: 量測結果
    Station->>Scheduler: 記錄量測結果，跨站一致性校驗
    Scheduler-->>Station: 一致性 Pass / 需複檢
    Station->>DDC: 閉式迴圈 setvcp VCP 0x62/0x64/0x66 (RGB gain)（待查證：前後敘述不一致）
    DDC-->>Station: ACK
    Station->>DDC: getvcp 回讀驗證
    DDC-->>Station: 回讀值
    Station->>Scheduler: 收斂？是 -> 結束，否 -> 重試 (指數退避)
```

整塊地圖：三類資源（CA-410 探頭、Chroma 訊號源、DDC/CI 匯流排）都由 `CalibrationScheduler` 管理，每類資源各自維護一把 asyncio 鎖與一個 FIFO asyncio.Queue；DDC/CI 匯流排額外以 monitor 序號做 per-device 鎖，避免多站同時對同一支顯示器發 setvcp 造成 I2C 封包碰撞。

### 資源鎖定與排程邏輯

排程器的核心是 `CalibrationScheduler` 類別，維護三個資源表：

表 1．資源類型與管理方式（示意）

| 資源類型 | 資源 ID 範例 | 鎖粒度 | 佇列方式 | 已查證／示意 |
|----------|-------------|--------|----------|-------------|
| CA-410 探頭 | CA410-01, CA410-02 | process-level / asyncio 鎖 | FIFO asyncio.Queue | 鎖機制示意；PyUSB 存取已查證[^6] |
| Chroma 訊號源 | CHROMA-2238-01 | asyncio 鎖 | FIFO asyncio.Queue | SCPI 指令集待查證[^7] |
| DDC/CI 匯流排 | I2C-BUS-1 (per dut_serial) | per-monitor asyncio.Lock | FIFO asyncio.Queue | I2C slave 0x37 已查證[^8] |

資源取得順序固定為：CA-410 → Chroma → DDC/CI。固定順序是為了避免多站之間發生死結（deadlock）：如果站 A 持有 CA-410 等 Chroma，站 B 持有 Chroma 等 CA-410，就會互相等待永遠不結束。

DDC/CI 匯流排的仲裁特別之處在於：多個校正站 PC 可能同時對同一支顯示器（同一個 dut_serial）發送 setvcp。ddcutil 已查證 DDC/CI 運作在 I2C 之上，顯示器作為 I2C slave 位址 0x37[^8]。因此排程器以 dut_serial 作為 key，建立 per-monitor asyncio.Lock，同一支顯示器的 DDC/CI 交易序列化，不同顯示器可並行。

### 多探頭同步量測與跨站一致性校驗

多支 CA-410 探頭量測同一支顯示器的同一灰階時，因為探頭個體差異與 CCMX/CCSS 修正不同，量測結果會有偏差。排程器把每次量測結果（probe_id、dut_serial、x、y、Y、ct、timestamp）匯總到 `self._measurement_results[dut_serial]`。

跨站一致性校驗邏輯：同一 DUT 被兩支以上探頭量測時，比較不同 probe_id 的量測結果。以簡化 DeltaE 估算（實際應使用 ΔE00 公式，待查證精確實作），若色度差異超過閾值（預設 2.0，業界慣例推論，待查證），標記該 DUT 需複檢，但不直接判定校正失敗，避免誤殺好品。

### 錯誤恢復與指數退避

DDC/CI bus 衝突、CA-410 連線中斷、Chroma pattern 切換失敗後，腳本不直接判失敗進入 rework，而是採用指數退避重試：

```
backoff = base * 2^(attempt - 1)
```

例如 base = 0.5 秒，第 1 次重試等 0.5 秒，第 2 次等 1.0 秒，第 3 次等 2.0 秒。max_retries 可依產線 takt 調整。

EDID 讀取作為白平衡校正前置檢查（preflight），失敗即跳過該 DUT 並記錄，避免在訊號不穩的顯示器上做白平衡。

### 程式碼骨架（Python）

以下為修正後的 Python 自動化腳本骨架。DDC/CI 底層讀寫參考 ddcutil 已查證的 i2c-dev 介面；排程邏輯、暫存器地址與 SCPI 指令若非出自公開 datasheet，一律標示為示意。

```python
"""
CA-410 多探頭同步量測與跨站一致性校驗
情境模擬（依公開規格推演）。非公開晶片暫存器地址皆標示為示意。
DDC/CI 讀寫介面：已查證（ddcutil.com，Linux i2c-dev /dev/i2c-n，slave 0x37）。
PyUSB 存取：已查證（pyusb/pyusb GitHub，libusb 1.0 backend）。
CA-410 / Chroma SCPI 指令：待查證（廠商公開文件未取得）。
排程與錯誤恢復邏輯：示意，非晶片廠規格。
"""

import asyncio
import logging
import time
from contextlib import asynccontextmanager
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional

logger = logging.getLogger("ca410-multi-probe-calibration")

# 已查證：DDC/CI VCP feature code（參考 ddcutil vcpinfo / MCCS 定義表）
# VCP 0x10 = Luminance（亮度），0x60 = Input Source
# VCP 0x62 / 0x64 / 0x66 = Red/Green/Blue Gain（白平衡）：待查證（VESA MCCS 規格章節未取得）
VCP_LUMINANCE = 0x10
VCP_INPUT_SOURCE = 0x60
VCP_RED_GAIN = 0x62          # 待查證：MCCS 規格對應章節與頁碼
VCP_GREEN_GAIN = 0x64        # 待查證：MCCS 規格對應章節與頁碼
VCP_BLUE_GAIN = 0x66         # 待查證：MCCS 規格對應章節與頁碼

# DDC/CI 透過 I2C，顯示器 slave 位址 0x37（已查證：ddcutil.com/ddc_vs_i2c/）
DDC_CI_SLAVE_ADDR = 0x37     # 已查證：ddcutil 文件

# 示意地址，非實際晶片規格（Scaler FW 內部 DDC/CI 邏輯暫存器，範例用）
SCALER_DDC_CI_CTRL_REG = 0x1F40   /* 示意地址，非實際晶片規格 */
SCALER_DDC_CI_STATUS_REG = 0x1F44 /* 示意地址，非實際晶片規格 */
SCALER_DDC_CI_DATA_REG = 0x1F48   /* 示意地址，非實際晶片規格 */
```

注意：註解中的 `/* 示意地址，非實際晶片規格 */` 是 C 風格註解，Python 實際應用 `#`。這裡為了對照筆記保留原樣，實際寫入 .py 檔時請改為 Python 註解。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

系統廠 ODM 的顯示器產線校正站，同時啟動三個 DUT 進行白平衡校正。每個校正站需要三種資源：CA-410 彩度計探頭、Chroma 2238 訊號產生器、以及透過 DDC/CI 寫入 VCP 0x62/0x64/0x66 與 VCP 0x10 的控制通道（待查證：前後敘述不一致）。

實際發生的問題（情境模擬）：三個校正站並行時，站 A 與站 B 都搶用同一支 CA-410 探頭，導致量測資料寫錯 DUT 序號；站 C 在 Chroma 訊號源正在輸出 4K60 圖案時，站 D 強制切換成 1080p60，造成站 C 的 DUT 畫面中斷、DDC/CI 讀寫超時；兩個站同時對同一支顯示器的 DDC/CI 匯流排（I2C slave 0x37）發出 setvcp，封包碰撞導致 VCP 寫入失敗，白平衡收斂不穩，最終良率下降、UPH 無法達標。

客訴導向的根因：產線白平衡校正腳本缺乏跨站資源鎖定與 DDC/CI 匯流排仲裁，多站並行時沒有排程演算法協調探頭切換、訊號源共享與匯流排競爭，導致校正失敗與 rework 流程頻繁觸發。

## 新人避坑指南

1. **不要把 DDC/CI ACK 當成執行完成**：setvcp 的 ACK 只代表 I2C 匯流排層收到封包，不代表 scaler FW 已把新 gain 寫進面板 pipeline。寫後要 getvcp 回讀驗證，並等待 settle 時間[^9]。
2. **不要把 CA-410 探頭當無限資源**：多站 Python 腳本各自開啟連線到同一支 CA-410，沒有 process-level lock，量測指令交錯，xyY 資料會被錯誤歸屬到錯誤 DUT 序號。必須用 asyncio Queue 或 process-level lock 做互斥。
3. **不要讓多站同時切 Chroma 訊號源圖案**：Chroma 2238 透過 SCPI 遠端控制切換測試圖案與時序，多站同時下 PATTERN/TIMING 指令，後下指令覆蓋前站設定，正在校正的 DUT 會收到錯誤圖案。必須用 FIFO 佇列排序，pattern 切換前先檢查佔用狀態。
4. **不要忽略 DDC/CI 匯流排仲裁**：多個主機同時對同一支顯示器發 setvcp，I2C 起訖條件碰撞，ACK/NACK 時序錯亂。必須以 monitor 序號做 per-device asyncio.Lock 仲裁。
5. **資源取得順序要固定**：CA-410 → Chroma → DDC/CI，避免多站死結。
6. **錯誤恢復不能省**：DDC/CI bus 衝突、CA-410 連線中斷、Chroma pattern 切換失敗，都要納入指數退避重試，不要直接判失敗進入 rework。
7. **非公開 datasheet 的 Scaler 暫存器地址（如 0x1F40/0x1F44/0x1F48）在註解標示 `/* 示意地址，非實際晶片規格 */`，對照手上的 NDA 文件再替換。**
8. **VCP 0x62/0x64/0x66 白平衡增益對應 MCCS 規格章節與頁碼待查證（VESA MCCS 公開文件未取得），不要編造。**

## 思考題

如果產線上有 10 支 CA-410 探頭（筆記提到 CA-410 multi-probe 最多 10 支[^10]），但只有 2 台 Chroma 2238 訊號源，排程器應該如何調整資源鎖與佇列，才能讓 UPH 線性擴充而不讓訊號源成為瓶頸？

（答案：Chroma 訊號源本身也是共享資源，應該和 CA-410 一樣用 asyncio.Queue + 鎖管理；若訊號源數量少於站數，站數受限於訊號源並行度，takt = max(量測段, 非量測段/並行度) 中的並行度上限由較稀缺資源決定。）

## 常見問題

### Q：DDC/CI setvcp 寫入 VCP 0x62 後，為什麼白平衡沒變？
A：VCP 0x62 在 MCCS 2.2a §7.4 是 Audio: speaker volume，不是白平衡增益[^11]（待查證：前後敘述不一致）。白平衡標準碼應為 16h/18h/1Ah（紅/綠/藍 gain）與 6Ch/6Eh/70h，具體對應需查 VESA MCCS 規格（待查證）。另外 DDC/CI ACK 不等於面板已套用，要 getvcp 回讀並等待 settle。

### Q：CA-410 掛 USB 後，Python 用 PyUSB 讀不到色度資料怎麼辦？
A：PyUSB 與 libusb 1.0 存取已查證[^6]，但 CA-410 具體 SCPI 指令集待查證（Konica Minolta CA-SDK2 / CA-410 使用手冊，廠商公開文件未取得）。先確認裝置節點（lsusb）、再確認 backend 是否正確綁定，不要編造指令碼。

### Q：多站並行時 DDC/CI 匯流排一直超時，怎麼除錯？
A：先確認是否多站同時對同一支顯示器發 setvcp（I2C slave 0x37 已查證[^8]）。排程器應以 dut_serial 做 per-monitor asyncio.Lock 序列化。若仍超時，檢查 I2C bus number 是否跨開機漂移，必須用 EDID 序號重解析 bus，不要只靠 --display。

## 參考資料

[^1]: ddcutil 官方文件索引（DDC/CI 與 I2C 關係，i2c-dev 介面，getvcp/setvcp，vcpinfo/MCCS 定義表）：https://www.ddcutil.com/ （非官方，第三方專案文件）
[^2]: Linux kernel I2C/SMBus Subsystem 文件（i2c-dev 用戶空間介面，/dev/i2c-n，ioctl(I2C_SLAVE)）：https://www.kernel.org/doc/html/latest/i2c/ （官方，Linux kernel 文件）
[^3]: ddcutil GitHub 專案（DDC/CI 與 MCCS 控制，顯示器 I2C slave 位址 0x37，VCP feature code 定義）：https://github.com/rockowitz/ddcutil （非官方，第三方專案）
[^4]: 產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序 → posts/2026-11-02-factory-white-balance-closed-loop-rgb-gain-ddci.md（本站內部文章）
[^5]: 多 DUT 並行校正站排程與 UPH 優化 → posts/2026-11-04-multi-dut-parallel-calibration-uph.md（本站內部文章）
[^6]: PyUSB GitHub 專案（Python USB 存取，libusb 1.0 backend，適用於 CA-410 等 USB 彩度計）：https://github.com/pyusb/pyusb （非官方，第三方專案）
[^7]: Chroma 2238 訊號產生器 SCPI 遠端控制手冊（廠商公開文件未取得，待查證）
[^8]: ddcutil 官方文件（DDC/CI 與 I2C 關係，顯示器 I2C slave 位址 0x37）：https://www.ddcutil.com/ddc_vs_i2c/ （非官方，第三方專案文件）
[^9]: DDC/CI 1.1 規格（40ms 等待、重試、null message 時序）：VESA MCCS 規格（會員/NDA 規格，公開頁面未找到完整 PDF，待查證）（待查證：DDC/CI 與 MCCS 不是同一份文件）
[^10]: 多 DUT 並行校正站排程與 UPH 優化（CA-410 multi-probe 最多 10 支）→ posts/2026-11-04-multi-dut-parallel-calibration-uph.md（本站內部文章）
[^11]: DDC/CI MCCS VCP 0x62 白平衡與 0x10 亮度產線校正時序、錯誤重試與超時處理 → posts/2026-11-10-ddci-vcp62-whitebalance-vcp10-brightness-calibration-timing-retry.md（本站內部文章）
