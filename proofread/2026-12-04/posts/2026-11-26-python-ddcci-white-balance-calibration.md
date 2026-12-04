---
title: "產線自動化血淚史：Python 串接 Chroma 與 CA-410 實現高穩定度 DDC/CI 白平衡校正"
date: 2026-11-26
tags: [Automation, DDC/CI, White Balance, Chroma, CA-410, Python]
level: intermediate
prerequisites: ["嵌入式 C 與 Python 基礎", "I2C/DDC/CI 通訊協議基礎"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: practitioner
sources_checked: 2026-11-26
---

## 前置知識

在顯示器量產製造（Mass Production, MP）的工廠環境中，色彩校正站（Color Calibration Station）是決定產品畫面品質與出貨良率的關鍵關卡。把顯示器生產線想像成一條高精密的高鐵維修線：每一台剛下線的顯示器（Device Under Test, DUT）必須在數秒內完成灰階與色彩校正（White Balance / RGB Gain Calibration），確保其色溫精準落在 D65（$x=0.3127, y=0.3290$）等標準規範內。

這項任務由自動化測試電腦（PC Test Rig）扮演總指揮，透過 DDC/CI（Display Data Channel Command Interface）協議向顯示器 Scaler 晶片寫入 Gain 值，同時指揮 Chroma 2238 訊號產生器切換測試畫面（Pattern），並透過 Konica Minolta CA-410 色度計讀取光學資料。若這套自動化閉迴圈（Closed-Loop）控制連結缺乏完善的容錯與同步機制，輕則導致產線 UPH（Units Per Hour）大跌，重則因匯流排掛起（Bus Hang）造成整站停機。

```mermaid
%% 圖：白平衡自動化閉迴圈架構
sequenceDiagram
    participant PC as 自動化測試 PC (Python)
    participant Generator as Chroma 2238 訊號產生器
    participant DUT as 顯示器 (Scaler / DDC/CI)
    participant Analyzer as Konica Minolta CA-410

    PC->>Generator: 1. 切換 100% 白畫面 Pattern
    Generator-->>PC: 2. ACK 畫面就緒
    Note over PC,DUT: 等待 500ms 確保 PLL 與 Scaler 穩態
    PC->>Analyzer: 3. 觸發光學量測 (x, y, Y)
    Analyzer-->>PC: 回傳色度座標與亮度資料
    PC->>DUT: 4. 發送 DDC/CI SetVCP (調整 RGB Gain)
    DUT-->>PC: 5. 應答 ACK (若忙碌則觸發重試機制)
```

---

## 技術核心

在自動化測試腳本開發中，最常遇到的技術痛點是 DDC/CI 匯流排衝突與儀器非同步。DDC/CI 基於實體層的 I2C 匯流排（標準位址 `0x37`）。當 PC 端頻繁發送 VCP 讀寫指令時，若 Scaler MCU 正處於內部 Flash 寫入或 OSD 渲染期，無法即時回應 ACK，會造成 I2C 匯流排被拉低。

### 1. 具備指數退避與匯流排重置的 DDC/CI 控制模組

以下為產線自動化控制框架的核心 Python 實現。程式碼中的暫存器與 VCP 碼遵循 MCCS 標準（待查證），底層 I2C 恢復函數標記為示意 [^1]：

```python
import subprocess
import time
import logging
from typing import Tuple, Optional

logging.basicConfig(level=logging.INFO, format='%(asctime)s [%(levelname)s] %(message)s')
logger = logging.getLogger("FactoryCalibration")

class ProductionCalibrationController:
    def __init__(self, display_bus_id: int = 1):
        self.display_bus_id = display_bus_id
        # /* 示意地址，非實際晶片規格：工廠自動化虛擬儀器介面初始化 */
        self.chroma_ip = "192.168.1.100"
        self.ca410_port = "COM3"

    def send_ddc_set_vcp(self, feature_code: int, value: int, retries: int = 3) -> bool:
        """
        使用 ddcutil 執行 VCP 寫入，內建指數退避重試與匯流排衝突恢復機制
        公開規格依據：MCCS v2.2 / ddcutil setvcp command specification
        """
        cmd = ["ddcutil", f"--display={self.display_bus_id}", "setvcp", f"0x{feature_code:02X}", str(value), "--noverify"]
        
        for attempt in range(1, retries + 1):
            try:
                result = subprocess.run(cmd, capture_output=True, text=True, timeout=3.0)
                if result.returncode == 0:
                    logger.info(f"DDC/CI SetVCP 0x{feature_code:02X} = {value} 成功 (嘗試 {attempt}/{retries})")
                    return True
                else:
                    logger.warning(f"DDC/CI SetVCP 失敗: {result.stderr.strip()} (嘗試 {attempt}/{retries})")
            except subprocess.TimeoutExpired:
                logger.warning(f"DDC/CI SetVCP 逾時 (嘗試 {attempt}/{retries})，執行 Bus Reset 恢復")
                self._recover_i2c_bus()
            except Exception as e:
                logger.error(f"DDC/CI 執行例外: {str(e)}")
            
            # 指數退避策略 (Exponential Backoff)
            time.sleep(0.2 * (2 ** (attempt - 1)))
            
        logger.error(f"DDC/CI SetVCP 0x{feature_code:02X} 最終失敗，觸發產線 Rework 流程")
        return False

    def _recover_i2c_bus(self):
        """
        /* 示意函數：當 I2C 匯流排掛起時，重置 DDC 介面或發送 Clock Toggle 清除 SDA 鎖死 */
        """
        logger.info("[SIMULATION] 執行 I2C Bus Soft Reset / SCL clock toggle 恢復通訊")
        time.sleep(0.5)

    def trigger_chroma_pattern(self, pattern_id: int) -> bool:
        """
        控制 Chroma 2238 切換測試畫面並等待穩定
        """
        logger.info(f"切換 Chroma 2238 測試 Pattern ID: {pattern_id}")
        # 實際專案中透過 SCPI Socket 或 PyVISA 傳送指令，此處為架構示意
        time.sleep(0.5) # 等待訊號源穩定與 Scaler PLL 鎖定
        return True

    def measure_ca410_xyy(self) -> Optional[Tuple[float, float, float]]:
        """
        讀取 CA-410 量測之色度與亮度 (x, y, Y)
        """
        # 實際專案中透過 Konica Minolta CA-SDK2 或 Serial 讀取
        # 此處模擬回傳標準 D65 點白平衡資料
        simulated_x, simulated_y, simulated_Y = 0.3127, 0.3290, 120.0
        logger.info(f"CA-410 量測結果: x={simulated_x}, y={simulated_y}, Y={simulated_Y}")
        return (simulated_x, simulated_y, simulated_Y)

    def execute_white_balance_calibration(self) -> bool:
        """
        執行白平衡閉迴圈校正流程
        """
        logger.info("=== 開始產線白平衡自動化校正回合 ===")
        
        if not self.trigger_chroma_pattern(10):
            return False
            
        measurement = self.measure_ca410_xyy()
        if not measurement:
            logger.error("CA-410 量測逾時或無效讀值")
            return False
            
        x, y, Y = measurement
        
        # /* 示意計算：依目標 D65 計算紅綠藍 Gain 暫存器微調量 */
        target_gain_r = 128
        if abs(x - 0.3127) > 0.002 or abs(y - 0.3290) > 0.002:
            target_gain_r = 130
            
        if not self.send_ddc_set_vcp(0x62, target_gain_r):  # （待查證）
            return False
            
        logger.info("白平衡校正與驗證成功完成")
        return True
```

### 2. 自動化測試控制參數對照表

| 參數／控制項 | 建議設定值 | 說明與產線考量 |
| :--- | :--- | :--- |
| DDC/CI Timeout | $3.0\text{ 秒}$ | 預防 Scaler 內部 Flash 寫入或重繪時阻塞導致腳本無限等待 [^1]。 |
| 重試次數（Retries） | 3 次 | 搭配指數退避（$0.2\text{s}, 0.4\text{s}, 0.8\text{s}$），兼顧 UPH 與成功率。 |
| Pattern 穩定延遲 | $\ge 500\text{ ms}$ | 確保 Chroma 訊號切換後 PLL 穩定且 Scaler 縮放濾波器完成暫態過渡。 |
| 白平衡收斂容忍度 | $\Delta x, \Delta y < 0.002$ | 避免過度迭代導致時間成本暴增或觸發硬體極限保護 [^2]。 |

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

在某量產機種的 DVT 試產階段，產線回報 CA-410 色彩校正站頻繁出現「White Balance Calibration Timeout」錯誤，導致首次通過率（FPY）從 98% 驟降至 82%。工程團隊進駐現場後，發現以下三個致命問題：

1. **匯流排掛起（Bus Hang）**：當測試腳本以極高頻率連續發送 DDC/CI `setvcp` 指令時，若逢顯示器正進行 OSD 選單存檔（EEPROM/Flash write），MCU 無暇回應 I2C ACK，導致 SDA 導線被從機拉低，後續指令全部變為 `NACK`。
2. **儀器盲目搶拍**：Chroma 2238 切換 100% 白畫面時，測試腳本僅等待 $100\text{ ms}$ 即呼叫 CA-410 量測。此時面板液晶分子與背光尚未完全達到穩態，量測到的亮度 $Y$ 帶有暫態殘影波動，導致演算法算出錯誤的 RGB Gain，使畫面色溫越調越偏。
3. **卡站（Station Jam）**：單台 DUT 校正失敗後，腳本進入死循環嘗試重新寫入，導致治具夾持超時，整個產線區段被迫手動復位。

解決手段：
- 在 Python 框架中全面導入帶有指數退避機制的 DDC/CI 封裝，當偵測到 `TimeoutExpired` 時自動執行軟重置（Soft Reset）與 SDA 釋放。
- 將 Chroma 切換 Pattern 後的等待時間調高至 $500\text{ ms}$。
- 設定最大重試上限為 3 次，超標後立即拋出 `REWORK_FAIL` 並自動退測，交由 MES 記錄與分類。

---

## 新人避坑指南

1. **切忌無條件盲目重試**：在 I2C 匯流排通訊中，若硬體層面出現實體短路或晶片死機，無限重試只會白白浪費產線寶貴的 takt time。必須設定明確的重試上限與指數退避時間間隔。
2. **重視儀器與訊號源的暫態響應**：硬體設備（如訊號產生器、色度計、Scaler）切換狀態都需要時間，韌體工程師撰寫自動化測試時，切勿假設指令送達即代表畫面已完全穩態。
3. **落實日誌追溯性**：自動化腳本必須記錄每一次 DDC/CI 指令的發送時間、回應狀態、CA-410 原始 xyY 數值及重試次數，這是在產線發生客訴或良率異常時唯一的除錯依據。

---

## 思考題

當產線測試腳本在執行大規模白平衡校正時，若因突發的 EMS 突波導致 DDC/CI 匯流排完全失效，韌體架構端除了依賴 PC 端重試外，Scaler 內部 MCU 是否需要具備 Watchdog 或硬體 I2C SCL Timeout 偵測功能來自動解鎖？

---

## 常見問題

### Q1：為什麼 DDC/CI 匯流排經常會發生掛起（Bus Hang）？
**A1**：DDC/CI 基於 I2C 協議，當 Master（PC）在 Slave（Scaler MCU）忙於內部核心任務（如 Flash 燒錄、EDID 動態重構、高負載 OSD 渲染）時發送讀寫請求，若未正確處理 ACK/NACK 或缺乏時鐘脈衝恢復（Clock Toggle）機制，容易導致 SDA 導線被持續拉低，造成通訊匯流排死鎖。

### Q2：CA-410 光學探頭量測資料不穩定的主要原因是什麼？
**A2**：除了環境雜散光干擾外，主因多半是訊號產生器切換 Pattern 後等待時間不足，導致面板背光或液晶響應處於暫態過渡期。建議加入至少 $500\text{ ms}$ 的穩態等待期，並確保探頭緊密貼合面板玻璃。

---

## 參考資料

[^1]: ddcutil Documentation: Command `setvcp` and I2C Permissions, <https://www.ddcutil.com/command_setvcp/>
[^2]: Konica Minolta CA-410 Catalog & Manual: Display Color Analyzer Specifications, <https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf>
[^3]: VESA Display Monitor Control Command Standard (MCCS): Version 2.2, VCP Codes for RGB Gain and Brightness Control.
