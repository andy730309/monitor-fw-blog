---
title: "低亮度校正站為何翻車？CA-410 SDK2 不確定度模型、CCMX/CCSS 插值與跨探頭一致性實戰"
date: 2026-11-23
tags: [CA-410, CCMX, CCSS, 低亮度量測, 白平衡校正, DDC/CI, 產線自動化]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "白平衡校正把產線卡死？DDC/CI 等待、verify 與 store 的三個時間陷阱", "白點怎麼校都偏一邊？Colorimeter 沒做 CCMX/CCSS 光譜修正，校正站就是在用錯的尺"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-23
---

## 前置知識

在高階顯示器產線（Mini-LED 區域控光、OLED 專業電競螢幕），為通過 VESA DisplayHDR True Black 400/500/1000 認證，面板黑階亮度常壓到 $0.0005\text{ cd/m}^2$ 甚至更低。這時候色彩分析儀（Konica Minolta CA-410）的光電感測器面臨極嚴峻的信噪比挑戰。

若自動化腳本未針對低亮度建立不確定度補償模型，或未動態套用探頭色彩校正矩陣（CCMX）與光譜分佈校正集（CCSS），會導致低灰階（1%–5% Gray）色溫嚴重飄移、$\Delta E_{00}$ 超標，進而引發產線誤判或各廠區量測資料無法對齊。

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

## 技術核心

### 低亮度下的三大根因

#### 1. 光子散粒雜訊與暗電流主導（Photon Shot Noise & Dark Current）

當亮度降至 $0.01\text{ cd/m}^2$ 以下，CA-410 預設快速量測模式的積分時間過短，接收光子數不足，SNR 急劇惡化。測得的 $x, y$ 色度座標產生隨機跳動（$\Delta xy > 0.005$），白平衡收斂演算法陷入震盪（待查證）。

**對策**：依亮度分檔動態切換 SDK sync mode。

```mermaid
%% 圖：CA-410 量測模式動態切換決策樹
flowchart TD
    A[取得當前量測亮度 Y] --> B{Y < 0.05 cd/m²?}
    B -->|是| C[切換 Slow/High Sensitivity Mode]
    B -->|否| D[維持 Normal Mode]
    C --> E[設定 averaging=4<br/>延長積分時間]
    D --> F[averaging=1]
    E --> G[執行量測]
    F --> G
    G --> H[輸出 xyY + 不確定度估計]
```

> **提示**：CA-SDK2 的 `set_sync_mode` 參數名稱與支援的模式需對照 KM 官方 SDK 文件（需 NDA），上述為示意邏輯。

#### 2. 光譜不匹配的系統性偏差（Spectral Mismatch & CCMX/CCSS 缺失）

現代背光技術多樣（WLED、KSF 螢光粉、Quantum Dot、WOLED、QD-OLED）。CA-410 內建濾片近似的是典型 CRT/LCD 光譜，窄頻 primary 會放大濾片殘差，造成固定的色度偏差。

| 校正層級 | 綁定對象 | 適用情境 | 來源 |
|----------|----------|----------|------|
| CCMX（Color Calibration Matrix） | 特定 colorimeter + 特定 display 類型 | 已知 display 光譜類型，需最高準度 | KM CA-SDK2 / CIE 15:2004 |
| CCSS（Color Calibration Spectral Set） | 特定 display 光譜分佈 | 同一面板型號大量生產，探頭可共用 | KM CA-SDK2 |

**實務選用規則**：
- 不同背光架構（WLED vs QD vs OLED）**必須**分別建立 CCSS
- 同背光架構但不同色域（sRGB vs DCI-P3）可共用 CCSS，但需驗證殘差
- CCMX 需以參考級分光輻射儀對照該探頭、該面板實測得出

#### 3. 跨探頭一致性漂移

產線多台 CA-410 經過數萬次接觸與環境溫濕度變化，光學響應會老化漂移。缺乏定期 Probe Matching，不同工位測出的白平衡 Gain 會有顯著差異。

**Probe Matching 流程**：
1. 以參考級分光輻射儀量測標準光源（或已知特性面板）
2. 同時間讓待校 CA-410 量測同一目標
3. 計算兩者色度差異，推導修正矩陣
4. 寫入 CA-410 記憶體槽作為新 CCMX
5. 記錄校正時間、環境溫濕度、參考儀器序號供追溯

### DDC/CI 白平衡寫入時序與容錯

白平衡校正閉式解的最後一哩路是透過 DDC/CI 寫入 Scaler 端的 RGB Gain。關鍵 VCP 碼（依 VESA MCCS 2.2a）：

| VCP Code | 名稱 | 用途 | 備註 |
|----------|------|------|------|
| 0x10 | Brightness | 背光亮度 | 標準碼 |
| 0x16 | Red Gain | 紅通道增益 | 標準碼 |
| 0x18 | Green Gain | 綠通道增益 | 標準碼 |
| 0x1A | Blue Gain | 藍通道增益 | 標準碼 |
| 0x62 | Audio Speaker Volume | **非白平衡** | 常被誤用，勿用於 RGB Gain |
| 0xB0 | Save Current Settings | 持久化至 NVRAM | 必須在 Gain 寫入後送出 |

> **注意**：MCCS 2.2a §7.4 Table 8-15 明定 0x62 為 Audio Speaker Volume。白平衡請用 0x16/0x18/0x1A（或廠商擴展碼 0x6C/0x6E/0x70，需查對應 Scaler SDK）（待查證）。

**寫入時序要求**：
1. 批次送出 RGB Gain（建議單次 I2C 交易寫完三通道）
2. **強制等待 50–100 ms**（Scaler OSD/MCU 處理 I2C 事務、更新內部暫存器、準備 double-buffer commit）（待查證）
3. Read-back 驗證三通道 Gain 值
4. 送出 VCP 0xB0 持久化
5. 再次 Read-back 確認存檔完成

### 自動化腳本架構示意

```python
"""
/* 示意程式碼：CA-410 SDK 呼叫與 DDC/CI MCCS VCP 白平衡寫入，非實際晶片底層私有暫存器 */
"""
import time
import logging
from dataclasses import dataclass
from typing import Optional

@dataclass
class MeasurementResult:
    x: float
    y: float
    Y: float
    cct: float
    delta_e00: float
    uncertainty_xy: float  # 估計不確定度

class CA410AutomatedCalibration:
    def __init__(self, port: str, display_ddc_bus: int):
        self.port = port
        self.display_bus = display_ddc_bus
        self.logger = logging.getLogger("CA410_Calib")
        self.ccmx_profile_map = {
            "WLED": 1,
            "KSF": 2,
            "QD": 3,
            "WOLED": 4,
            "QD-OLED": 5,
        }

    def configure_measurement_mode(self, luminance: float) -> None:
        """根據受測畫面亮度動態調整 CA-410 積分時間與測量模式以優化 SNR"""
        if luminance < 0.05:
            # 低亮度模式：採用長積分時間以降低雜訊
            # /* 示意 API：實際應調用 KM CA-SDK2 設置 sync mode 與 slow integration */
            self.logger.info("Low luminance detected (<0.05 cd/m2). Switching to CA-410 Slow/High Sensitivity mode.")
            # self.ca_sdk.set_sync_mode(mode="slow", averaging=4)
        else:
            # 標準亮度模式
            # self.ca_sdk.set_sync_mode(mode="normal", averaging=1)
            pass

    def apply_ccmx_matrix(self, panel_type: str) -> bool:
        """載入並套用面板專屬的 CCMX"""
        matrix_id = self.ccmx_profile_map.get(panel_type)
        if matrix_id is None:
            self.logger.error(f"Unknown panel type: {panel_type}")
            return False
        try:
            # /* 示意 API：通過 SDK 選擇已校正的 CCMX 記憶體槽 */
            self.logger.info(f"Applying CCMX Profile ID: {matrix_id} for {panel_type}")
            # self.ca_sdk.select_memory_channel(matrix_id)
            return True
        except Exception as e:
            self.logger.error(f"Failed to apply CCMX: {e}")
            return False

    def send_ddc_ci_white_balance(self, red_gain: int, green_gain: int, blue_gain: int) -> bool:
        """透過 DDC/CI MCCS VCP 0x16/0x18/0x1A 寫入白平衡校正值"""
        # MCCS VCP code 0x16/0x18/0x1A 用於 RGB Gain 控制（依 VESA MCCS 2.2a）
        # /* 示意函數：底層調用 ddcutil 或 I2C 匯流排發送 DDC/CI 指令 */
        try:
            self.logger.info(f"Writing White Balance RGB Gain -> R: {red_gain}, G: {green_gain}, B: {blue_gain}")
            # ddcutil_set_vcp(self.display_bus, 0x16, red_gain)
            # ddcutil_set_vcp(self.display_bus, 0x18, green_gain)
            # ddcutil_set_vcp(self.display_bus, 0x1A, blue_gain)
            time.sleep(0.08)  # 確保 Scaler OSD/MCU 有時間處理 I2C/DDC 事務（50–100ms）
            # 驗證讀回
            # r = ddcutil_get_vcp(self.display_bus, 0x16)
            # g = ddcutil_get_vcp(self.display_bus, 0x18)
            # b = ddcutil_get_vcp(self.display_bus, 0x1A)
            # assert abs(r - red_gain) <= 2 and abs(g - green_gain) <= 2 and abs(b - blue_gain) <= 2
            # ddcutil_set_vcp(self.display_bus, 0xB0, 1)  # Save Current Settings
            return True
        except Exception as e:
            self.logger.error(f"DDC/CI White Balance write failed: {e}")
            return False

    def execute_calibration_step(self, target_xyY: tuple, panel_type: str) -> Optional[MeasurementResult]:
        # 1. 取得當前量測亮度（先用快速模式粗估）
        current_luminance = 0.003  # 假設量測值，實際應呼叫 SDK 讀取
        self.configure_measurement_mode(current_luminance)
        
        # 2. 套用光譜與探頭矩陣
        if not self.apply_ccmx_matrix(panel_type):
            return None
        
        # 3. 精密量測（slow mode, averaging=4）
        # measured = self.ca_sdk.measure()
        # xyY = (measured.x, measured.y, measured.Y)
        
        # 4. 計算 Gain 修正（閉式解或高斯-牛頓法，參考前篇文章）
        # red_gain, green_gain, blue_gain = compute_gain_correction(xyY, target_xyY)
        
        # 5. 寫入白平衡與亮度
        success = self.send_ddc_ci_white_balance(red_gain=512, green_gain=508, blue_gain=515)
        if not success:
            return None
        
        # 6. 回測驗證
        # final = self.ca_sdk.measure()
        # return MeasurementResult(...)
        return None  # 示意
```

### 關鍵暫存器與參數對照表

| 項目 | 位址/碼 | 長度/位元 | 說明 | 範例值 | 來源 |
|------|-----------|-----------|------|--------|------|
| MCCS VCP Red Gain | 0x16 | 2 bytes | 紅通道增益（0–1023 或 0–65535） | 512 | VESA MCCS 2.2a Table 8-15 |
| MCCS VCP Green Gain | 0x18 | 2 bytes | 綠通道增益 | 508 | VESA MCCS 2.2a Table 8-15 |
| MCCS VCP Blue Gain | 0x1A | 2 bytes | 藍通道增益 | 515 | VESA MCCS 2.2a Table 8-15 |
| MCCS VCP Brightness | 0x10 | 2 bytes | 背光亮度 | 256 | VESA MCCS 2.2a Table 8-15 |
| MCCS VCP Save Settings | 0xB0 | 1 byte | 觸發 NVRAM 寫入 | 1 | VESA MCCS 2.2a |
| CA-410 Sync Mode | SDK API | — | normal/slow/high-sensitivity | slow | KM CA-SDK2（待查證） |
| CA-410 Averaging | SDK API | — | 平均次數（1/2/4/8/16） | 4 | KM CA-SDK2（待查證） |
| CA-410 Memory Channel | SDK API | — | CCMX Profile 槽位（1–N） | 2 | KM CA-SDK2（待查證） |

> **待查證**：KM CA-SDK2 具體 API 名稱、參數範圍、極低亮度（< 0.001 cd/m²）下的硬體逾時極限值與錯誤碼定義。需對照 KM 官方 SDK 文件（需 NDA）。

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

某高階電競螢幕產線（Mini-LED 576 zones，DisplayHDR 1000），黑階亮度 $0.0003\text{ cd/m}^2$。產線早期使用固定 Fast Mode 量測所有灰階，低灰階（1% Gray, ~0.03 cd/m²）色度跳動 $\Delta xy \approx 0.008$，導致白平衡迭代 8–10 輪仍無法收斂至 $\Delta E_{00} < 1.0$，重測率高達 22%。

根因分析：
1. **量測模式錯誤**：Fast Mode 積分時間 ~20 ms，在 0.03 cd/m² 下光子數不足，SNR < 10。
2. **CCMX 缺失**：Mini-LED 背光光譜含 KSF 紅光峰，CA-410 內建矩陣為標準 WLED 校正，系統性偏移 $\Delta x \approx +0.003, \Delta y \approx -0.002$。
3. **探頭漂移**：A 站與 B 站 CA-410 相差半年校正週期，同一面板測出 Gain 差異達 15 counts（10-bit 尺度）。

修正後：
- 低亮度自動切 Slow Mode（averaging=4，積分 ~200 ms），$\Delta xy$ 降至 0.0015 以內
- 載入 Mini-LED 專用 CCMX（Profile ID 2），系統性偏移消除
- 每班次 Probe Matching，跨站 Gain 差異壓至 3 counts 內
- 重測率從 22% 降至 3%，takt time 從 180s 降至 95s

## 新人避坑指南

1. **別用固定 timeout**：低亮度量測時間隨亮度非線性增長，必須依亮度分檔設定動態 timeout（參考 CA-410 規格：0.001 cd/m² 約需 1 秒以上）。
2. **別信內建矩陣**：任何廣色域、特殊背光面板，沒有 CCMX/CCSS 就是在用錯尺子。建立面板光譜資料庫，出廠前完成 CCMX 校正。
3. **DDC/CI ack ≠ 執行完成**：I2C ACK 只代表匯流排層收到，Scaler 內部處理需額外 50–100 ms。一定要 Read-back 驗證。
4. **VCP 0x62 不是白平衡**：這是 MCCS 定義的 Audio Speaker Volume。白平衡用 0x16/0x18/0x1A（標準碼）或廠商擴展碼。
5. **Probe Matching 要有紀錄**：每次校正記錄時間、環境溫濕度、參考儀器序號、修正矩陣版本。沒有追溯就等於沒做。

## 思考題

> 為什麼在極低亮度（< 0.001 cd/m²）下，單純增加 averaging 次數無法無限改善 SNR？請從光子統計學與暗電流特性說明，並查閱 CIE 15:2004 §4.2 與 KM CA-410 規格書中的暗電流規格。

<details>
<summary>參考方向（展開查看）</summary>

- 光子散粒雜訊隨 $\sqrt{N}$ 遞減（$N$ 為光子數），但暗電流雜訊與積分時間成正比。當積分時間過長，暗電流雜訊會超過光子雜訊成為主導。
- CA-410 具備暗電流補償機制，但補償有殘差且隨溫度漂移。極長積分會放大補償誤差。
- 實務上有最佳積分時間窗口，超過反而惡化總不確定度。需查 KM 規格書中的最大建議積分時間與暗電流規格（通常以 pA 或 e-/s 給出）。
</details>

## 常見問題

### Q：CA-410 低亮度量測不穩，能不能直接把所有灰階都用 Slow Mode？
A：可以，但會大幅增加 takt time。建議分檔：> 1 cd/m² 用 Normal（averaging=1），0.05–1 cd/m² 用 Normal（averaging=2），< 0.05 cd/m² 用 Slow（averaging=4）。依實測 SNR 與 takt 平衡點決定。

### Q：CCMX 和 CCSS 可以同時套用嗎？
A：不能同時套用。CCMX 是針對特定探頭+特定顯示器類型的 3x3 矩陣修正；CCSS 是顯示器光譜分佈資料，供探頭內部演算法即時計算修正。二選一：有 CCSS 時優先用 CCSS（較通用），無 CCSS 時用 CCMX（較精準但綁定探頭）。

### Q：產線有 10 台 CA-410，每台都要做 Probe Matching 嗎？
A：必須。每台探頭的光學響應、老化程度不同。建議建立「探頭健康度儀表板」，追蹤每台探頭的校正歷史、殘差趨勢、更換週期。

### Q：DDC/CI 寫入 Gain 後不送 0xB0 會怎樣？
A：Gain 只存在暫存器（volatile），斷電重開機後遺失，回到出廠預設值。客戶收到螢幕白平衡全錯，這是典型客退案例。

## 參考資料

[^1]: Konica Minolta CA-410 Color Analyzer Specifications & Capabilities, https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf
[^2]: VESA DisplayHDR Compliance Test Specification (CTS) Version 1.2, https://displayhdr.org/performance-criteria/
[^3]: VESA Monitor Control Command Set (MCCS) Standard Version 2.2, DDC/CI VCP code definitions (0x10 Brightness, 0x16/0x18/0x1A RGB Gain, 0x62 Audio Speaker Volume, 0xB0 Save Current Settings)
[^4]: CIE 15:2004 Colorimetry, 3rd Edition, CIE standard colorimetric observers and CCMX matrix transformation mathematics
[^5]: Konica Minolta CA-SDK2 Programming Guide（需 NDA，僅供參考 API 架構）
[^6]: 研究筆記 notes/2026-11-23-thC-ca410-sdk2-low-luminance-ccmx-ccss.md（本回合技術深度拆解來源）
