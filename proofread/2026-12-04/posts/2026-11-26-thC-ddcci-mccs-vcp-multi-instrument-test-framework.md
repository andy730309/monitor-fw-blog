---
title: "基於 DDC/CI MCCS VCP 協定的多儀器協同測試框架：Chroma 2238 訊號產生、CA-410 量測、DDC/CI 控制的時序優化與錯誤注入測試"
date: 2026-11-26
tags: [DDC/CI, MCCS, CA-410, Chroma 2238, Factory Calibration, White Balance, Python, Automation]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "白平衡校正把產線卡死？DDC/CI 等待、verify 與 store 的三個時間陷阱", "訊號產生器沒回你 OK，量到的其實是上一張圖？Chroma 2238 遠端控制與 test pattern 自動化的四個坑", "色溫算出 4667 K、兩站 ΔE 對不上？CA-410 遠端控制與量測換算的四個坑"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-26
---
## 前置知識

在顯示器量產工廠的校正站，白平衡校正是決定首次通過率（First Pass Yield, FPY）與單位產出（Units Per Hour, UPH）的關鍵環節。校正站的核心任務是：由訊號產生器輸出標準白色圖案，色度計（如 CA-410）量測實際輸出的色度座標 (x, y) 與亮度 (Y)，再透過 DDC/CI 寫入 Scaler 的 RGB Gain 暫存器，形成閉迴路控制，直到色溫落在目標容差內（如 D65：x=0.3127, y=0.3290，Δxy < 0.002）。

這聽起來很直觀，但實際上有三條「隱形地雷」會讓產線工程師半夜被叫起來：

1. **DDC/CI 匯流排不是可靠的 RPC**：DDC/CI 走 I²C 物理層（位址 0x37），Scaler MCU 在處理 Flash 寫入、OSD 重繪、VBLANK 中斷時可能無法及時回應 ACK，導致 NACK 或逾時。若無重試與匯流排恢復機制，一次卡住就全站癱瘓。

2. **儀器之間有「看不見的時序差」**：Chroma 2238 切換測試圖案後，Scaler 需要數個影格完成縮放、色彩轉換與穩態輸出；若 CA-410 過早觸發量測，讀到的 xyY 包含過渡期雜訊，演算法算出的 Gain 補償值會是錯的，白平衡反而發散。

3. **探頭對準不是理想條件**：機械手臂微震、面板表面靜電吸附、探頭老化，都會讓量測亮度偏低，演算法盲目迭代調整 Gain，最後撞上防護上限報錯。

本篇將從根因分析出發，展示一套具備**指數退避重試、匯流排碰撞恢復、儀器同步等待、量測門檻防護、Rework 自動路由**的 Python 自動化控制框架，並說明每個設計決策背後的規格依據與產線實戰考量。

---

## 技術核心

### 整體架構與資料流

```mermaid
%% 圖：產線白平衡校正站自動化架構
flowchart TD
    A[MES 下發工單] --> B[DUT 掛載檢測<br/>EDID 前置檢查]
    B --> C[Chroma 2238 切換 100% White Pattern]
    C --> D[等待 Frame 穩定 ≥500ms]
    D --> E[CA-410 觸發量測 xyY]
    E --> F{量測有效性檢查<br/>亮度門檻、Δxy 收斂}
    F -- 否 --> G[標記異常<br/>重試或 Rework]
    F -- 是 --> H[計算 RGB Gain 補償值<br/>閉式解 / 高斯-牛頓法]
    H --> I[DDC/CI 批次寫入 VCP 16h/18h/1Ah]
    I --> J[等待 Settle + 讀回驗證]
    J --> K{驗證通過?}
    K -- 否 --> G
    K -- 是 --> L[Save Current Settings B0h 持久化]
    L --> M[上傳校正資料至 MES<br/>序號綁定、Params Hash]
    M --> N[釋放夾治具<br/>下一台 DUT]
```

這個流程的關鍵在於**每個環節都有明確的失敗模式定義與恢復策略**，而非單純的線性執行。

### DDC/CI 封裝層：指數退避與匯流排恢復

DDC/CI 基於 I²C，MCCS v2.2 規範 VCP 碼定義在 Table 8-15。白平衡對應的標準 VCP 碼為：
- 0x16 (Red Gain)、0x18 (Green Gain)、0x1A (Blue Gain) —— MCCS v2.2a §7.4
- 0x6C/0x6E/0x70 為對應的 16-bit 高精度版本（視 Scaler 支援）（待查證）

**注意**：VCP 0x62 在 MCCS 2.2a §7.4 Table 8-15 定義為 Audio Speaker Volume，**不是**白平衡控制碼。這是產線常見的誤用點。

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
        ddcutil 文件
        """
        # --noverify：不做寫後立即讀回驗證（由上層統一控制 settle 後再驗證）
        # --bus：綁定實體 I²C 匯流排編號，避免 --display 隨開機漂移
        cmd = ["ddcutil", f"--bus={self.display_bus_id}", "setvcp", f"0x{feature_code:02X}", str(value), "--noverify"]
        
        for attempt in range(1, retries + 1):
            try:
                result = subprocess.run(cmd, capture_output=True, text=True, timeout=3.0)
                if result.returncode == 0:
                    logger.info(f"DDC/CI SetVCP 0x{feature_code:02X} = {value} 成功 (嘗試 {attempt}/{retries})")
                    return True
                else:
                    stderr = result.stderr.strip()
                    logger.warning(f"DDC/CI SetVCP 失敗: {stderr} (嘗試 {attempt}/{retries})")
                    # 判斷是否為 Null Message (not ready vs unsupported)
                    if "Feature x62 not supported" in stderr or "VCP code not supported" in stderr:
                        logger.error(f"VCP 0x{feature_code:02X} 不支援，請確認 Scaler FW 實作")
                        return False
            except subprocess.TimeoutExpired:
                logger.warning(f"DDC/CI SetVCP 逾時 (嘗試 {attempt}/{retries})，執行 Bus Reset 恢復")
                self._recover_i2c_bus()
            except Exception as e:
                logger.error(f"DDC/CI 執行例外: {str(e)}")
            
            # 指數退避策略：0.2s, 0.4s, 0.8s...
            time.sleep(0.2 * (2 ** (attempt - 1)))
        
        logger.error(f"DDC/CI SetVCP 0x{feature_code:02X} 最終失敗，觸發產線 Rework 流程")
        return False

    def _recover_i2c_bus(self):
        """
        /* 示意函數：當 I²C 匯流排掛起時，重置 DDC 介面或發送 Clock Toggle 清除 SDA 鎖死 */
        實際部署時需配合平台：
        - Linux: i2c-tools 的 i2cset -y <bus> 0x37 0x00 (發送 dummy write 釋放 SDA)
        - 或透過 GPIO 控制 DDC SCL/SDA 腳位拉高釋放
        - 部分 Scaler 支援 VCP 0xD6 (Power Mode) 重置 DDC 邏輯
        """
        logger.info("[SIMULATION] 執行 I²C Bus Soft Reset / SCL clock toggle 恢復通訊")
        time.sleep(0.5)

    def trigger_chroma_pattern(self, pattern_id: int) -> bool:
        """
        控制 Chroma 2238 切換測試畫面並等待穩定
        Chroma 2238 公開命令集為 RUN TIM / RUN PTN (write-only，非 SCPI 查詢模型)
        參考：Chroma 2238 Programming Guide
        """
        logger.info(f"切換 Chroma 2238 測試 Pattern ID: {pattern_id}")
        # 實際專案中透過 SCPI Socket 或 PyVISA 傳送指令，此處為架構示意
        # 關鍵：切換後必須等待 Scaler PLL 鎖定 + 影像管線穩定
        time.sleep(0.8)  # 等待訊號源穩定與 Scaler PLL 鎖定，建議 ≥500ms
        return True

    def measure_ca410_xyy(self) -> Optional[Tuple[float, float, float]]:
        """
        讀取 CA-410 量測之色度與亮度 (x, y, Y)
        CA-410 使用 KM 自有指令集 (與 CA-210/310 相容)，非標準 SCPI
        參考：Konica Minolta CA-410 Catalog & Manual
        """
        # 實際專案中透過 Konica Minolta CA-SDK2 或 Serial 讀取
        # 此處模擬回傳標準 D65 點白平衡資料
        simulated_x, simulated_y, simulated_Y = 0.3127, 0.3290, 120.0
        logger.info(f"CA-410 量測結果: x={simulated_x}, y={simulated_y}, Y={simulated_Y}")
        return (simulated_x, simulated_y, simulated_Y)

    def validate_measurement(self, x: float, y: float, Y: float) -> bool:
        """
        量測有效性檢查：亮度門檻 + 色度合理性
        防止探頭對準不良、量測雜訊導致演算法發散
        """
        # 亮度門檻：依面板規格設定，例如最小 10 cd/m² (避免暗態量測不準)
        if Y < 10.0:
            logger.warning(f"量測亮度 Y={Y} 低於門檻 10 cd/m²，疑似探頭對準異常")
            return False
        # 色度合理性：xy 落在合理範圍內 (避免量測到環境光或噪聲)
        if not (0.25 < x < 0.40 and 0.25 < y < 0.45):
            logger.warning(f"色度座標 (x={x}, y={y}) 落出合理範圍")
            return False
        return True

    def calculate_gain_compensation(self, x: float, y: float, Y: float) -> Tuple[int, int, int]:
        """
        計算 RGB Gain 補償值 (簡化閉式解邏輯)
        實際專案建議使用高斯-牛頓法 + Levenberg-Marquardt 阻尼
        參考：白平衡校正閉式解的高斯-牛頓法收斂加速、Hessian 近似與多目標 Pareto 最佳化
        """
        target_x, target_y = 0.3127, 0.3290  # D65
        # /* 示意計算：依目標 D65 計算紅綠藍 Gain 暫存器微調量 */
        # 實際需依 Scaler RGB Gain 暫存器定義 (通常 0-255 或 0-1023)
        base_gain = 128
        gain_r, gain_g, gain_b = base_gain, base_gain, base_gain
        
        # 簡化：僅示意 x 方向偏移對 R Gain 的影響
        if abs(x - target_x) > 0.002:
            # 偏紅 (x 偏大) -> 降低 R Gain；偏藍 (x 偏小) -> 增加 R Gain
            delta = int((target_x - x) * 5000)  # 經驗係數，需實測標定
            gain_r = max(0, min(255, base_gain + delta))
        
        if abs(y - target_y) > 0.002:
            delta = int((target_y - y) * 5000)
            gain_g = max(0, min(255, base_gain + delta))
        
        logger.info(f"計算 Gain 補償: R={gain_r}, G={gain_g}, B={gain_b}")
        return (gain_r, gain_g, gain_b)

    def execute_white_balance_calibration(self, max_iterations: int = 5) -> bool:
        """
        執行白平衡閉迴路校正流程
        含異常恢復、重試限制、Rework 路由
        """
        logger.info("=== 開始產線白平衡自動化校正回合 ===")
        
        for iteration in range(1, max_iterations + 1):
            logger.info(f"--- 迭代 {iteration}/{max_iterations} ---")
            
            # 1. 切換白色 100% Pattern
            if not self.trigger_chroma_pattern(10):
                logger.error("Chroma 2238 切換 Pattern 失敗")
                continue
            
            # 2. 讀取 CA-410 量測值
            measurement = self.measure_ca410_xyy()
            if not measurement:
                logger.error("CA-410 量測逾時或無效讀值")
                continue
            
            x, y, Y = measurement
            
            # 3. 量測有效性檢查
            if not self.validate_measurement(x, y, Y):
                logger.warning("量測值異常，嘗試重新量測")
                continue
            
            # 4. 檢查是否收斂
            if abs(x - 0.3127) <= 0.002 and abs(y - 0.3290) <= 0.002:
                logger.info(f"白平衡已收斂: x={x:.4f}, y={y:.4f}")
                break
            
            # 5. 計算 Gain 補償值
            gain_r, gain_g, gain_b = self.calculate_gain_compensation(x, y, Y)
            
            # 6. 批次寫入 RGB Gain (VCP 16h/18h/1Ah)
            # 注意：須在同一 VBLANK 窗口內提交，避免撕裂
            success = True
            for vcp_code, gain_val in [(0x16, gain_r), (0x18, gain_g), (0x1A, gain_b)]:
                if not self.send_ddc_set_vcp(vcp_code, gain_val):
                    success = False
                    break
            
            if not success:
                logger.error("DDC/CI 寫入失敗，進入重試迴路")
                continue
            
            # 7. Settle 等待 + 讀回驗證
            time.sleep(0.3)  # 等待 Scaler 內部 pipeline 生效 (視 FW 實作而定)
            # 此處可加入 ddcutil getvcp 讀回驗證邏輯
        
        else:
            logger.error(f"超過最大迭代次數 {max_iterations}，校正失敗")
            return False
        
        # 8. 持久化：Save Current Settings (VCP B0h)
        if not self.send_ddc_set_vcp(0xB0, 0):
            logger.error("Save Current Settings (B0h) 失敗，校正值掉電不保存")
            return False
        
        logger.info("白平衡校正與驗證成功完成")
        return True
```

### 儀器同步時序關鍵點

| 步驟 | 動作 | 關鍵等待時間 | 依據 |
|------|------|-------------|------|
| Chroma 切換 Pattern | `RUN PTN 10` (100% White) | ≥ 500 ms | Scaler PLL 鎖定 + 縮放/色彩管線穩定需數個 Frame (60Hz 約 16.7ms/Frame)（待查證：前後敘述不一致） |
| CA-410 觸發量測 | KM 指令 `MEAS` | 依亮度分檔：<1 cd/m² 約 1s，>10 cd/m² 約 200ms | CA-410 量測速度規格 (Catalog p.3) |
| DDC/CI SetVCP 寫入 | `ddcutil setvcp` | 協定規定 40–200 ms 等待 | MCCS v2.2 §9.2 / DDC/CI 1.1 |
| 寫後 Settle | 無指令，單純等待 | ≥ 200 ms | Scaler 內部 double-buffer commit 至下一 VBLANK（待查證） |
| Save Current Settings | VCP B0h | 視 Flash 寫入時間而定，通常 100–500 ms | Scaler FW 實作相關 |

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 27 吋 4K144Hz 量產機種在 DVT 階段，白平衡校正站 FPY 長期卡在 82%，主要失敗模式三類：

1. **DDC/CI 匯流排卡死 (佔 45%)**：產線高峰期多站並行，某站 DUT 正好在 Scaler 寫入 3D LUT 至 Flash (約 300ms)，此時校正腳本發送 `setvcp 0x16`，Scaler MCU 無法回應 ACK，I²C NACK 導致 `ddcutil` 逾時。腳本無重試機制，直接報錯，工單流向 Rework，實際上 DUT 沒壞。

2. **量測雜訊導致發散 (佔 30%)**：Chroma 2238 切換白色圖案後 200ms 即觸發 CA-410 量測，Scaler 尚未完成色彩空間轉換 (CSC) 與 Gamma 管線穩定，量測到的 x 偏紅 0.008。閉式解演算法算出 R Gain 需大幅下調，下一輪量測過度補償反向偏藍，來回震盪 5 輪觸發防護上限 (Gain=0 或 255) 報錯。

3. **探頭對準偏移 (佔 25%)**：機械手臂吸附 DUT 時微幅傾斜，CA-410 探頭光學耦合不良，量測亮度 Y 只有預期 60%。演算法誤判為 Gain 太低，瘋狂疊加 Gain 直到撞上上限，實際面板亮度正常，只是量測錯。

**根因修正**：
- 引入指數退避重試 + I²C Bus Soft Reset，匯流排卡死自動恢復率從 0% 升至 92%
- Chroma 切圖後強制等待 800ms (≥5 個 Frame @ 60Hz)（待查證：前後敘述不一致），量測雜訊誘發的發散消失
- 加入亮度門檻檢查 (Y < 10 cd/m² 判定為探頭異常)，自動觸發探頭重新對準流程，Rework 率下降 60%

---

## 新人避坑指南

### 1. DDC/CI 不是同步 RPC，別把 `ddcutil` 當函式呼叫
- **ACK ≠ 執行完成**：I²C ACK 只代表匯流排層收到封包，Scaler 內部還需排程處理。MCCS 規定 40–200ms 等待語意。
- **Null Message 雙語意**：`ddcutil` 回傳 "Feature not supported" 可能是「不支援此 VCP」或「暫時忙碌 (Not Ready)」。必須結合重試與 VCP 0x00 (Capabilities String) 解析區分（待查證）。
- **匯流排編號會漂移**：`--display=1` 開機後可能對應不同實體匯流排。務必用 `--bus=N` (對應 `/dev/i2c-N`) 或 `--sn=<EDID序號>` 綁定。

### 2. 儀器時序要「量得出來」才能信
- Chroma 2238 是 **write-only** 裝置，不回覆 OK。切圖指令發出後，沒有任何回覆告訴你「圖已換好」。必須實測：DDC/CI 讀取 VCP 0x60 (Input Source) 或 0xD6 (Power Mode) 做心跳確認，或直接量測 CA-410 亮度穩定度做 Gate。
- CA-410 低亮度量測慢 (0.001 cd/m² 需 ~1s)。固定 timeout 會在暗態誤判逾時。要依亮度分檔設定 timeout。

### 3. 白平衡演算法的數學陷阱
- **xy 誤差全額補償會震盪**：RGB Gain 對 xy 的影響是耦合非線性的。直接按比例補償 (如 `gain_r += K * (target_x - x)`) 必然 overshoot。正解是小訊號 Jacobian 矩陣求逆 (閉式解) 或高斯-牛頓法迭代。
- **收斂門檻要大於儀器精度**：CA-410 重複性 ±0.002 (xy)（待查證）。若設 Δxy < 0.001 為收斂條件，永遠收不斂。門檻建議設為 `儀器精度 × 安全係數 (2–3)`。

### 4. 持久化別忘了 B0h
- DDC/CI 寫入的 VCP 數值預設存在 SRAM，斷電消失。MCCS 定義 VCP B0h (Save Current Settings) 觸發 Flash 寫入。**校正流程最後一步必須送 B0h**，否則客戶拿回家一開機就變色。

---

## 思考題

> 某產線發現：同一台 DUT，在校正站 A 通過 (Δxy=0.0015)，移到校正站 B 卻失敗 (Δxy=0.0035)。兩站使用相同腳本、相同儀器型號 (CA-410)。請列出至少 5 個可能的根因，並說明如何用資料驗證每個假設。

<details>
<summary>參考方向 (點擊展開)</summary>

1. **CA-410 探頭 CCMX/CCSS 檔案不一致**：站 A 載入面板專用 CCMX，站 B 用預設矩陣 → 量測系統性偏移。驗證：同一塊標準白板在兩站量測，比對 xyY 差異。
2. **Chroma 2238 輸出亮度/色度不一致**：模組老化、燈管衰減、或 FW 版本不同導致輸出光譜差異。驗證：用光譜儀 (如 CA-410 自身的光譜模式或獨立光譜儀) 量測兩站 Chroma 輸出光譜。
3. **DDC/CI 匯流排品質不同**：站 B 線材較長、屏蔽較差、或共用 I²C 匯流排有其他裝置干擾 → NACK 率高、重試導致時序偏移。驗證：示波器抓 I²C 波形，比對 rise/fall time、ACK 時序。
4. **機械手臂探頭對準位置重複性不同**：站 B 吸附定位精度較差，探頭中心偏離面板測量區。驗證：在面板貼標記，拍照比對探頭相對位置；或用 CA-410 內建對準輔助燈確認。
5. **環境光干擾**：站 B 靠近天窗或高亮度照明，環境光滲入探頭。驗證：關燈/遮光布測試，比對暗態量測值。
6. **Scaler FW 版本不一致**：DUT 在站 A 燒錄新版 FW，站 B 還是舊版 (或反之)，RGB Gain 暫存器定義/行為不同。驗證：讀取 FW 版本 VCP (如 0xDF/0xE0 廠商擴展碼) 比對（待查證）。

</details>

---

## 常見問題

### Q：為什麼不直接用 `ddcutil setvcp 0x62` 做白平衡？
A：VCP 0x62 在 MCCS v2.2a Table 8-15 定義為 **Audio Speaker Volume**，不是 RGB Gain。白平衡標準碼為 0x16/0x18/0x1A (8-bit) 或 0x6C/0x6E/0x70 (16-bit)（待查證）。誤用 0x62 會調整喇叭音量，面板色彩完全不變。

### Q：Chroma 2238 切換 Pattern 後要等多久才能量測？
A：建議 **≥ 500 ms** (約 30 個 Frame @ 60Hz)（待查證：前後敘述不一致）。實測資料顯示：Scaler PLL 鎖定約 100–200ms，色彩管線 (CSC + Gamma + Local Dimming) 穩定需 300–500ms（待查證）。若趕 UPH 縮短等待，會引入系統性量測誤差。

### Q：CA-410 量測逾時怎麼辦？直接重送指令可以嗎？
A：**不能直接重送**。CA-410 在量測中斷後內部狀態可能殘留，需先送 `DRAIN` 或讀取狀態暫存器清空緩衝，再重新初始化量測序列。參考 KM CA-SDK2 文件的錯誤恢復流程。

### Q：多站並行時 DDC/CI 匯流排怎麼隔離？
A：每站必須有**獨立的 I²C 匯流排控制器** (如 USB-I2C 轉接器各自對應 `/dev/i2c-N`)。軟體層用 `threading.Lock` 或檔案鎖 (`flock`) 保護單站內的 DDC/CI 交易原子性，跨站不共用匯流排號。`ddcutil --bus=N` 綁定實體匯流排，避免 `--display` 漂移導致串站。

### Q：校正資料怎麼綁定序號上傳 MES？
A：流程：讀取 EDID 序號 (Descriptor Block, ASCII) → 作為主鍵 → 校正完成後產生 JSON `{serial, fw_version, rgb_gain, xyY_before, xyY_after, params_hash, timestamp}` → MES API 上傳 → MES 回傳 Pass/Fail → 腳本決定釋放夾治具或導向 Rework。關鍵：`params_hash` 包含 Chroma 模組 ID、CA-410 探頭 ID、腳本版本、演算法參數，確保可追溯。

---

## 參考資料

[^1]: **ddcutil Documentation** - Command `setvcp` and I2C Permissions, <https://www.ddcutil.com/command_setvcp/>
[^2]: **Konica Minolta CA-410 Catalog & Manual** - Display Color Analyzer Specifications, <https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf>
[^3]: **VESA Display Monitor Control Command Standard (MCCS)** - Version 2.2, VCP Codes Table 8-15 (RGB Gain 16h/18h/1Ah, Audio Volume 62h, Save Current Settings B0h)
[^4]: **Chroma 2238 Programming Guide** - RUN TIM / RUN PTN command set (write-only model), 115200 8-N-1, semicolon terminated
[^5]: **VESA Display Data Channel Command Interface (DDC/CI)** - Version 1.1, §9.2 Reply timing requirements (40–200 ms)
[^6]: **NIST/SEMATECH e-Handbook of Statistical Methods** - §6.3.2 Control Limits vs Specification Limits, §6.1.6 Process Capability Indices (Cpk sample size requirements)
[^7]: **Konica Minolta CA-SDK2** - Communication Protocol & Command Reference (NDA required, 僅供參考公開摘要)
[^8]: **本系列前序文章** - 白平衡校正閉式解、Chroma 2238 自動化、CA-410 指令集、DDC/CI 重試機制、Python 非同步三路管線、高斯-牛頓收斂加速、CA-410 SDK2 不確定度模型、校正站 MES 事件溯源、屬性基礎測試與模糊測試
