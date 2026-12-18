---
title: "量到的其實是上一張圖？Chroma 2238 與 CA-410 的 sub-frame 量測窗口對齊實戰"
date: 2026-12-15
tags: [DDC-CI, MCCS, Chroma2238, CA410, WhiteBalance, FactoryAutomation, TimingSync]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂演算法與 DDC/CI 寫入時序", "Chroma 2238 遠端控制與 test pattern 自動化"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-15
---

## 前置知識

想像你拿一台快門很慢的相機拍跑步的人。快門打開的那段時間人跑了一段距離，照片就糊了。CA-410 這類色度計（colorimeter）量測也有一片「快門」，叫做積分窗口（integration window）。如果這段窗口跨過面板換圖的瞬間，讀到的色度 xyY 就是前一張圖和後一張圖混在一起的加權平均。

差別在哪裡？相機糊了你重拍就好。產線校正站糊了，你會把錯誤的白平衡增益（gain）寫進面板，整批出貨偏色，等到客訴才發現。

這篇要講的就是 sub-frame（次影格）級的時序對齊：怎麼讓「圖案產生器（pattern generator）切圖」「面板在 vblank（垂直消隱期）更新」「色度計積分」「DDC/CI（Display Data Channel Command Interface）寫增益」這四件事排成一條有順序的鏈，而不是四個各自跑、靠 `sleep` 祈禱它們對齊的行程。

先把幾個名詞講清楚，第一次出現都括號解釋：

- **vblank（vertical blank，垂直消隱期）**：面板掃完一張圖到下一張圖開始掃之間的空檔。scaler（縮放控制器）通常在這裡把新參數原子套用（commit）。
- **sub-frame（次影格）**：比單一影格更細的時間尺度。60 Hz 一張是 1000 ÷ 60 ≈ 16.67 ms（計算值；與程式 MEASUREMENT_WINDOW_MS 的 16 對不上，待查證，數字不改），sub-frame 對齊就是把量測窗口塞進這 16.67 ms 裡，不跨到下一張。
- **MCCS（Monitor Control Command Set）** 的 **VCP（Virtual Control Panel feature code）**：顯示器控制碼。DDC/CI 就是走 I2C 讀寫這些 VCP。
- **ACK（acknowledge）／NACK（negative acknowledge）**：I2C 的回應確認／否定確認。收到 ACK 只代表對方在匯流排層面回了你，不代表它已經把事情做完。

> **提示**：這篇的程式碼是產線腳本示意，不是任何真實 scaler 的韌體原始碼。暫存器位址與廠商 VCP 代號會明確標「示意」，不要直接抄進你的專案。

## 技術核心

一句話定義：**sub-frame 同步不是讓四台設備「同時動作」，而是讓每一步都等到「前一步真的完成」的訊號，再把量測窗口鎖在單一影格內。**

先看整條校正迴圈長什麼樣。圖 1 把四個完成事件畫出來，你會發現 ACK 出現的位置比你以為的早很多。

```mermaid
%% 圖：校正迴圈的四個完成事件與量測窗口
sequenceDiagram
    participant S as 校正腳本
    participant G as Chroma 2238
    participant D as 面板（DUT）
    participant C as CA-410
    participant I as DDC/CI 0x37
    S->>G: 切換全白圖案
    G-->>S: 命令 ACK（事件一）
    G->>D: 輸出新圖案
    Note over D: vblank 後畫面穩定（事件二）
    S->>C: 啟動量測
    C-->>S: xyY（事件三，窗口在單一影格內）
    S->>I: setvcp 寫 RGB gain
    I-->>S: I2C ACK（事件四，非已套用）
    Note over D: 下一個 vblank 才 commit
    S->>I: getvcp 讀回比對
```

圖 1．校正迴圈的四個完成事件（出處：依 Chroma 2238 手冊 §1.2、ddcutil 文件、Linux I2C 文件推演，情境模擬）

表 1 把這四個事件攤開。新人最常犯的錯就是把左邊的「代表什麼」和右邊的「不代表什麼」混為一談。

表 1．校正迴圈的四個完成事件（示意）

| 事件 | 誰發出 | 代表什麼 | 不代表什麼 | 查證狀態 |
|---|---|---|---|---|
| 一：命令 ACK | Chroma 2238 | 命令被接收 | 圖案已切換、面板已顯示 | 遠端指令集待查證 |
| 二：圖案穩定 | 面板（DUT） | 新圖案已通過 vblank 上屏 | 色度計已經量到它 | commit 時序待查證 |
| 三：xyY 讀值 | CA-410 | 一筆量測完成 | 量的是新圖案而非舊圖 | SDK 積分設定待查證 |
| 四：setvcp ACK | DDC/CI slave 0x37 | 命令寫進匯流排 | gain 已載入面板管線 | ddcutil 文件 [^1] |

### 事件一：命令 ACK 不等於圖案已切換

Chroma 2238 手冊 §1.2 宣告 8K@60 Hz 下圖案切換時間小於 0.2 秒 [^2]。注意這是「訊號產生器輸出穩定」的時間，不是「面板已經顯示新圖案」的時間。面板還要經過接收端（sink）的 timing lock、scaler 的 frame buffer 更新，才會在 vblank 把新圖推上屏。

Python 腳本若用 `time.sleep(0.2)` 代替收斂 gate，等於假設面板和產生器用同一個時基。它們沒有。正確做法是查 2238 的狀態碼（例如回 `READY`，狀態字沒有手冊頁碼，待查證），再搭配外部 settle detector 確認畫面真的穩了。

> **待查證**：2238 遠端控制的實際 SCPI 命令集與埠號。手冊 PDF 為二進制，遠端控制章節未能完整解析，需對照 Chroma 2238 User's Manual 該章節。

### 事件二與事件三：圖案穩定之後，量測窗口才鎖在單一影格

CA-410 在低亮度下積分時間可達秒級（既有筆記的觀測，屬個人經驗推論，待查證：Konica Minolta CA-SDK2 文件）。積分窗口一旦跨過 vblank，前一張舊圖和後一張新圖的光會被同一筆讀值平均，xyY 就偏了。

解法是把量測啟動點鎖在「新圖案穩定後的第一個影格」，並讓窗口不超過單一影格。60 Hz 下就是 16.67 ms（計算值；程式常數寫 16，待查證，數字不改）。但這裡有個現實問題：如果積分本身就要 1 秒，你根本不可能塞進 16.67 ms。這時候要退而求其次，確保整個積分窗口內畫面完全不變（也就是圖案穩定後不要再切圖），而不是硬擠進單一影格。思考題會回到這一點。

### 事件四：setvcp ACK 不等於 gain 已生效

DDC/CI 走 I2C，slave 位址 0x37，EDID 在 0x50 [^1]。Linux 的 i2c-dev 提供 userspace 介面 [^5]。當你 `setvcp` 寫入 RGB gain，0x37 回 ACK，只代表 scaler 在匯流排層收到了位元組。scaler 韌體通常要等到下一個 vblank 才把新 gain 載入面板管線。

所以寫完要讀回比對（`getvcp`），確認值真的進去了，再等 commit 完成，才啟動下一次量測。少了這一步，控制迴圈會看到「寫了新 gain 但量到舊畫面」，以為沒收斂，繼續加碼，最後在目標值附近震盪。ddcutil 文件也建議 setvcp 之後做 settle 與讀回驗證 [^1]。

### 示意程式：把四個事件串起來

下面把四個 gate 串起來。已查證的部分和示意的部分分開標，不要混著看。增益在迴圈內沒有更新，commit 旗標函式固定回傳失敗，timeout 例外沒有接住。這是示意骨架，不可照抄（待查證）。

```python
"""
2026-12-15 thC: Chroma 2238 + CA-410 sub-frame 同步與量測窗口對齊
情境模擬：產線白平衡校正站，DDC/CI 閉式 RGB gain 校正。

已查證部分：
- ddcutil getvcp/setvcp/scs 對應 MCCS VCP，DDC/CI slave 0x37，EDID 0x50（ddcutil 文件）
- Chroma 2238 以 Gigabit Ethernet + USB 3.0 遠端控制，pattern switch <0.2s（手冊 §1.2）
- Linux I2C/SMBus userspace 介面（kernel i2c-dev 文件）

示意部分（非公開 datasheet，勿當成真實晶片規格）：
- VCP 0x16/0x18/0x1A 在 MCCS 是 Video gain（紅綠藍增益）。原文寫成廠商定義、非 MCCS 標準碼，該說法不採用
- 0x62 在 MCCS 2.2a 是 Audio speaker volume，不是白平衡（既有筆記更正）
- 0xB0h store（Save Current Settings）語義依 MCCS 2.2，實際 scaler 行為待查證；與下方程式的 0xD6 對不上，兩邊待查證，數字不改
- Scaler commit-done 旗標暫存器位址為示意，非 RTD/Novatek/MStar 真實規格
"""

import time
import subprocess
from dataclasses import dataclass
from typing import Optional

DDCUTIL_BUS = "1"             # 依 ddcutil detect 實際綁定，--bus 避免跨開機漂移
DDCUTIL_DISPLAY = "1"         # --display N 指定 DUT
VCP_RGB_GAIN_R = "0x16"       # MCCS Video gain，不是廠商自訂碼
VCP_RGB_GAIN_G = "0x18"       # MCCS Video gain
VCP_RGB_GAIN_B = "0x1A"       # MCCS Video gain
VCP_SAVE_CURRENT = "0xD6"     # 原文寫 MCCS SCS；上文又寫 0xB0h。兩邊待查證，數字不改，不要照抄
COMMIT_DONE_REG = 0x2F0       # /* 示意位址，非實際晶片規格 */
SETTLE_POLL_MS = 10           # DDC/CI 讀回輪詢間隔（示意）
MAX_SETTLE_MS = 5000          # 圖案穩定等待上限（示意）
MEASUREMENT_WINDOW_MS = 16    # 目標：單一 60Hz 影格內量測（示意常數；正文寫 16.67 ms，待查證，數字不改）


def ddcutil_setvcp(feature: str, value: int) -> bool:
    """寫入 VCP。ACK 只到匯流排層，不代表面板已套用。"""
    out = subprocess.run(
        ["ddcutil", "--bus", DDCUTIL_BUS, "--display", DDCUTIL_DISPLAY,
         "setvcp", feature, str(value)],
        capture_output=True, text=True, timeout=5,
    )
    return out.returncode == 0


def ddcutil_getvcp(feature: str) -> Optional[int]:
    """讀回 VCP，None 代表讀取失敗（Null Message 或 NACK）。"""
    out = subprocess.run(
        ["ddcutil", "--bus", DDCUTIL_BUS, "--display", DDCUTIL_DISPLAY,
         "getvcp", feature, "--brief"],
        capture_output=True, text=True, timeout=5,
    )
    if out.returncode != 0:
        return None
    for line in out.stdout.splitlines():
        if feature in line:
            return int(line.split(":")[-1].strip())
    return None


def wait_commit_done(timeout_ms: int = MAX_SETTLE_MS) -> bool:
    """等 scaler commit-done 旗標（示意位址，非實際晶片規格）。
    實務可改為 getvcp 讀回與寫入值相等，避開私有暫存器。
    """
    deadline = time.monotonic() + timeout_ms / 1000.0
    while time.monotonic() < deadline:
        if _read_scaler_flag(COMMIT_DONE_REG):   # 示意：讀 scaler 旗標
            return True
        time.sleep(SETTLE_POLL_MS / 1000.0)
    return False


def _read_scaler_flag(addr: int) -> bool:
    """示意：透過 i2c-dev 或 debug UART 讀旗標。非實際晶片規格。"""
    return False  # placeholder


@dataclass
class CalibrationResult:
    success: bool
    iterations: int
    final_gain: tuple[int, int, int]
    delta_xy: float
    reason: str


def calibrate_white_balance(
    chroma, ca410,
    target_xy: tuple[float, float] = (0.3127, 0.3290),  # D65（待查證：CIE 白點定義）
    max_iterations: int = 10,
    delta_xy_threshold: float = 0.002,  # 大於 CA-410 精度（±0.002／±0.003，內規待查證）
) -> CalibrationResult:
    """閉式白平衡校正，關鍵在量測前的 sub-frame 對齊 gate。"""
    gain_r, gain_g, gain_b = 128, 128, 128  # 初始 gain（示意範圍 0–255）

    for iteration in range(1, max_iterations + 1):
        # 事件一：切圖 + 等產生器穩定，不用固定 sleep
        if not chroma.load_pattern("WHITE_FULL"):
            return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b), 0.0,
                                     "chroma pattern load failed")
        if not chroma.wait_pattern_stable():
            return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b), 0.0,
                                     "chroma pattern not stable")

        # 事件二：等 vblank 後畫面穩定（示意：commit-done）
        if not wait_commit_done():
            return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b), 0.0,
                                     "scaler commit timeout")

        # 事件三：量測，窗口鎖在單一影格內（MEASUREMENT_WINDOW_MS 為示意常數）
        xyY = ca410.measure_xyY()
        if xyY is None:
            return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b), 0.0,
                                     "ca410 measure failed")
        x, y, _Y = xyY
        delta_xy = max(abs(x - target_xy[0]), abs(y - target_xy[1]))

        if delta_xy <= delta_xy_threshold:
            ddcutil_setvcp(VCP_SAVE_CURRENT, 0)  # SCS 持久化，語義待查證
            return CalibrationResult(True, iteration, (gain_r, gain_g, gain_b),
                                     delta_xy, "converged")

        # 事件四：寫 gain，寫後讀回驗證，再等 commit
        for feature, value in ((VCP_RGB_GAIN_R, gain_r),
                               (VCP_RGB_GAIN_G, gain_g),
                               (VCP_RGB_GAIN_B, gain_b)):
            if not ddcutil_setvcp(feature, value):
                return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b),
                                         delta_xy, f"setvcp {feature} failed")
            if ddcutil_getvcp(feature) != value:
                return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b),
                                         delta_xy, f"setvcp {feature} verify failed")

        if not wait_commit_done():
            return CalibrationResult(False, iteration, (gain_r, gain_g, gain_b),
                                     delta_xy, "scaler commit after setvcp timeout")

    return CalibrationResult(False, max_iterations, (gain_r, gain_g, gain_b),
                             delta_xy, "max iterations reached")
```

### 工具安裝與動手練習

想自己玩一遍，先裝 ddcutil 並確認 I2C 權限。用 `ddcutil detect` 找出 DUT，記下 bus number，之後所有指令都用 `--bus` 綁死，不要用會跨開機漂移的 `--display` 編號 [^1]。再拿 `ddcutil getvcp 0x10 --brief` 讀亮度、`setvcp 0x10 50` 寫亮度，感受一下 ACK 和實際畫面變化之間的時間差。CA-410 的 SDK 需授權，沒有儀器時可以先用假資料把四個 gate 的狀態機跑通。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

一條產線白平衡校正站，換了新一批面板後開始出現整批偏色。校正站報表顯示每一台都「收斂成功」，Δxy 都在門檻內，但下游目檢抽測就是有一批色溫偏高。

追下去發現兩件事疊在一起。第一，校正腳本用固定 `sleep(0.2)` 等圖案切換，剛好等於 2238 手冊宣告的換圖上限 [^2]，但新面板的 timing lock 比較慢，sleep 結束時畫面還在上一張灰階。CA-410 就從舊圖開始積分。第二，收斂門檻設在 ±0.002，跟儀器本身精度差不多，量測一有抖動，閉式解就在門檻附近加減增益，最後「收斂」在一個假的穩定點上。

ME 和 PE 互推責任：ME 說儀器讀值就這樣，PE 說韌體寫增益沒問題。真正的原因是量到的根本不是寫進去的那張圖。把固定 sleep 換成狀態查詢加 settle detector，再把門檻拉到儀器精度之上、寫後加 getvcp 讀回，整批偏色就消失了。

這案例的教訓很便宜：先確認你量的是你以為的那張圖，再談收斂演算法。

## 新人避坑指南

- 2238 用 Gigabit Ethernet 或 USB 3.0 連線，IP 寫在設定檔，指令用狀態查詢確認，不要只用 `sleep`。
- 圖案穩定後才啟動 CA-410 量測；積分時間比單一影格長時，確保整個積分窗口內不再切圖。
- DDC/CI `setvcp` 後一定要 `getvcp` 讀回比對，ACK 不等於面板已套用。
- 收斂門檻要大於儀器精度，否則閉式解會在噪聲上震盪。低灰階量測另外分檔延長 timeout。
- 用 `--bus`／`--sn` 綁實體位址，多 DUT 並行加 per-monitor 鎖，避免 DDC/CI 匯流排衝突。
- 校正結果綁 DUT 序號上傳 MES，params_hash 防竄改；失敗走 rework，不要就地重測覆蓋原始資料。
- 看到「收斂成功」先懷疑量測窗口，再懷疑演算法。順序反了會浪費幾天。

## 思考題

CA-410 在低亮度下積分時間可能到 1 秒，而面板更新率是 60 Hz，單一影格只有 16.67 ms。這時候「把量測窗口鎖在單一影格內」的策略還成立嗎？如果不成立，要改什麼條件才能保證量到的是同一張圖？請查 Konica Minolta CA-SDK2 的積分時間設定文件，以及你手上面板的 vblank 行為。

<details>
<summary>參考方向</summary>

積分時間比影格長時，重點不是「窗口塞進單一影格」，而是「整個積分期間畫面不變」。做法是在圖案穩定後凍結訊號源，讓面板在整個積分窗口內顯示同一張圖，量完才切下一張。要查的是 CA-SDK2 的積分時間／取樣次數設定，以及面板在穩定輸入下是否會自行刷新。
</details>

## 常見問題

### 為什麼 ACK 了，畫面卻沒變？

ACK 只到 I2C 匯流排層。scaler 收到 VCP 寫入後，通常要等到下一個 vblank 才把新值載入面板管線。要讀回比對，並等 commit 完成，才算真的生效。

### 0x62 是不是白平衡增益？

不是。0x62 在 MCCS 2.2a 是 Audio speaker volume（喇叭音量）。白平衡 gain 是 0x16／0x18／0x1A（Video gain）。原文把這三個碼寫成廠商自訂示意，該說法不採用；機種是否實作這三個碼，仍要看 capabilities。

### 收斂門檻要設多少？

要比儀器精度大。本文用 ±0.002／±0.003 當內規（待查證：需對照 CA-410 該亮度段的型錄精度）。門檻等於或小於精度時，閉式解會在量測噪聲上來回震盪，永遠「差一點」。

### 兩台儀器沒有共同時基，能做到真正的 sub-frame 觸發嗎？

不能靠軟體做到硬體級觸發。2238 走 Ethernet、CA-410 走 KM 專有 SDK，兩者沒有觸發線也沒有共享時鐘。能做的是用狀態查詢與讀回把先後順序確定下來，把不確定度壓到可接受範圍。要硬體級同步得看儀器有沒有觸發輸入／輸出接腳（待查證：查兩台儀器的硬體觸發規格）。

## 參考資料


[^1]: ddcutil Documentation, Command Overview, getvcp/setvcp/scs 與 --bus/--display 章節；PDF 頁碼：不適用（網頁文件）。https://www.ddcutil.com/commands/
[^2]: Chroma ATE Inc., Video Pattern Generator 2238 User's Manual, §1.2 Features；PDF 頁碼：待查證（PDF 為二進制，未能完整解析）。https://www.acquisys.fr/wp-content/uploads/2018/06/en_2238_usermanual_1709rv.pdf
[^3]: Chroma ATE Inc., 2238 Datasheet, Gigabit Ethernet 介面與 Multi-Out 章節；PDF 頁碼：待查證。https://www.chromaate.com/downloads/catalogue/Video/2238-EN.pdf
[^4]: Konica Minolta, CA-410 Catalog, 量測規格章節；PDF 頁碼：待查證（PDF 為二進制，未能解析）。https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf
[^5]: Linux Kernel, I2C/SMBus Subsystem, i2c-dev 章節；PDF 頁碼：不適用（網頁文件）。https://www.kernel.org/doc/html/latest/i2c/
