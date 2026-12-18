---
title: "產線白平衡校正的 RL 自適應演算法：從 Gauss-Newton 到強化學習的多目標 Gain 優化"
date: 2026-12-17
tags: [DDC/CI, MCCS, White Balance, Calibration, Reinforcement Learning, Python, CA-410, Chroma]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門", "產線白平衡校正閉式解：RGB Gain 收斂演算法", "Python 非同步協程整合 Chroma/CA-410/DDC/CI 三路管線"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-17
---

## 前置知識

在顯示器產線，白平衡校正（White Balance Calibration）是把面板原生的 RGB 增益調整到目標白點（例如 D65：x=0.3127, y=0.3290）。原文接著寫的通過條件是 ΔE00 < 1.0、亮度準確度在 ±2% 內、色溫一致性在 ±100 K 內（沒有出處，待查證，不要當成規格門檻）。傳統做法是**閉式解迭代**：用色度計（CA-410）量測當前 xyY，算出誤差，經 Gauss-Newton 或 Levenberg-Marquardt 更新 RGB Gain，再透過 DDC/CI 寫入 Scaler，重複直到收斂。原文把寫入位址寫成 MCCS VCP 0x14/0x16/0x18，並標成 RGB Gain。0x14 在公開 MCCS 不是紅色增益，這組紅／綠／藍標籤與公開白平衡 gain 對不上。位址不改，不要照這個標籤寫入，待查證。

這就像開車停車：你測量距離牆壁多遠（量測），估計要轉多少方向盤（Jacobian 近似），打方向盤（寫 Gain），再測一次。問題在於：

1. **非線性嚴重**：低亮度（< 10 cd/m²）與廣色域（DCI-P3 > 95%）面板上，RGB Gain 與色度 xy 的關係高度非線性，Hessian 近似誤差大，導致收斂震盪或陷入局部極小值。這兩個範圍沒有出處，待查證。
2. **冷啟動慢**：面板批次間色度偏移可達 Δx, Δy ±0.015，固定初始 Gain（個人經驗推論：用規格書典型值或上一批次平均）離最優解太遠，白白多花 3–5 次迭代。±0.015 與 3–5 次沒有出處，待查證。
3. **多目標權重死板**：ΔE00、亮度誤差、色溫偏差三目標的 Pareto 權重換機種、換供應商就要人工重調，缺乏線上自適應。

強化學習（RL）的切入點是把校正過程建模為**馬可夫決策過程（MDP）**：狀態是當前色度、Gain、迭代數；動作是三通道 Gain 增量；獎勵是多目標加權負值。代理在線上學習「在什麼狀態下該探索、什麼時候該利用」，並能根據歷史軌跡動態調整多目標權重。這篇文章把完整的 RL 自適應校正協調器架構、DDC/CI 封包處理、以及產線部署檢查清單一次講清楚。


## 技術核心

### 整體架構與資料流

```mermaid
%% 圖：RL 自適應白平衡校正系統架構
flowchart TD
    A[Chroma 2238\n白場/灰階圖案] --> B[面板顯示]
    B --> C[CA-410 量測 xyY/CCT]
    C --> D[Python 協調器\nCalibrationStation]
    D --> E[RL 代理 RLAgent\nDQN + ε-greedy]
    E --> F[動作：Gain 增量]
    F --> G[DDC/CI 寫入 VCP\n0x14/0x16/0x18]
    G --> H[Scaler 硬體更新 Gain]
    H --> B
    D --> I[歷史軌跡 history]
    I --> J[權重自適應\nadapt_weights]
    J --> E
    D --> K[MES 上傳\n序號、Gain、ΔE00 軌跡]
```

待查證：上圖寫「DDC/CI 寫入 VCP 0x14/0x16/0x18」，與公開 MCCS 的增益標籤對不上。位址未改。

系統由三大塊組成：儀器控制層（Chroma/CA-410 SCPI、DDC/CI I2C）、RL 決策層（RLAgent）、協調層。關鍵在於**階段感知探索**（Exploration→Exploitation→Fine-tune→Verification）與**線上權重自適應**，這兩點解決了傳統閉式解的震盪與冷啟動問題。

### RL 代理：狀態、動作、獎勵

**狀態空間**（14 維，離散化後作 Q-table key）：

| 維度 | 內容 | 量化方式 |
|------|------|----------|
| x, y | CIE 1931 色度座標 | ×1000 取整 |
| Y | 亮度 | 以 10 cd/m² 為單位量化 |
| CCT | 相關色溫 | 以 100 K 為單位量化 |
| gain_r/g/b | 當前 RGB Gain | 0–255 直接用 |
| iteration | 迭代次數 | 上限 15。待查證：後文寫最多 12 迭代強制結束，兩個上限對不上。數字未改。 |
| phase | 校正階段 | one-hot：warmup/exploration/exploitation/fine_tune/verification |

**動作空間**：三通道 Gain 增量組合，每通道 ∈ {−5, 0, +5}，排除全零，共 26 個動作（再加亮度微調保留 27 個）。Gain 邊界檢查 0–255。

**獎勵函數**：

```
reward = -(w₁·ΔE00 + w₂·|luminance_err| + w₃·|cct_err| + w₄·step_penalty)
```

預設權重 `w = [1.0, 0.5, 0.3, 0.01]`，會在 `adapt_weights()` 中線上調整。

> **提示**：ΔE00 這裡用簡化近似 `√((x−tx)²+(y−ty)²)×1000` 做示意；量產程式碼必須用 CIEDE2000 完整公式（參考 CIE 15:2018 §5.2 或 `colour-science` 套件）。

### 階段感知 ε-greedy 探索策略

```python
phase_eps = {
    CalibrationPhase.EXPLORATION: self.epsilon * 1.5,   # 前 3 迭代：大膽探索
    CalibrationPhase.EXPLOITATION: self.epsilon,        # 第 4–8 迭代：標準探索
    CalibrationPhase.FINE_TUNE: self.epsilon * 0.3,     # 第 9–10 迭代：微調
}.get(state.phase, self.epsilon)
```

探索期允許代理嘗試較大幅度 Gain 變化跳出局部最優；微調期幾乎純利用，確保收斂精度。這直接對應筆記根因分析第 4 點「探索-利用失衡」。

### 多目標權重線上自適應

```python
def adapt_weights(self, history: list[CalibrationState]):
    if len(history) < 3:
        return
    recent_de = [s.delta_e00 for s in history[-3:]]
    if all(abs(recent_de[i] - recent_de[i-1]) < 0.1 for i in range(1, 3)):
        # 連續 3 步 ΔE00 改善 < 0.1 → 收斂停滯
        # 待查證：註解寫連續 3 步，下面只取最後 3 筆做相鄰比較，對不上。數字未改。
        self.weights[0] *= 1.1  # 更重視 ΔE00
        self.weights[3] *= 0.9  # 降低步數懲罰，鼓勵探索
```

檢測到收斂停滯時，自動增加 ΔE00 權重、降低步數懲罰，誘導代理跳出平台期。面板批次漂移時，初始 ΔE00 會遠大於歷史均值，第一步就會觸發探索階段的高 ε，同樣達到自適應效果。

### DDC/CI MCCS 封包處理（C 端韌體視角）

Monitor 端 Scaler 需正確解析 MCCS Set/Get VCP Feature 封包。關鍵點：

1. **I2C 從機位址**：0x37（7-bit），已查證 VESA MCCS / ddcutil 文件。
2. **VCP 特徵碼**：原文寫 0x10 Brightness、0x14 Red Gain、0x16 Green Gain、0x18 Blue Gain，並註記已查證 MCCS V2.2a / ddcutil COLOR 群組。0x10 的亮度標籤可留。0x14／0x16／0x18 的紅／綠／藍標籤與公開 MCCS 對不上（0x14 不是紅色增益）。位址不改，待查證。
3. **封包結構**：原文寫 `[Addr|Cmd|VCP|Val_H|Val_L|Checksum]`，Checksum 為所有位元組 XOR 後取反 + 1，並註記 MCCS V2.2a Section 3.2。待查證：常見 DDC/CI 校驗是 XOR 到整包為 0，與「取反 + 1」對不上；常見寫入在命令前還有長度位元組，與這組欄位順序對不上。算式與欄位未改，不要照抄。
4. **Get VCP 回覆**：含 Feature Type（0=Continuous）、MH/ML/SH/SL 四位元組值。

> **注意**：下列 C 程式碼中的暫存器位址（`REG_DDC_CI_RX_BUF` 等）均為**示意位址，非實際晶片規格**；實際帶入需對照 RTD/Novatek/MStar SDK datasheet。

```c
/* 示意位址，非實際晶片規格 */
#define DDC_CI_SLAVE_ADDR     0x37u   /* 已查證：VESA MCCS */
#define MCCS_SET_VCP_CMD      0x03u   /* 已查證 */
#define MCCS_GET_VCP_CMD      0x01u   /* 已查證 */
#define MCCS_REPLY_FLAG       0x80u   /* 已查證 */

#define VCP_RED_GAIN          0x14u   /* 待查證：巨集名叫 RED，位址是 0x14。公開 MCCS 裡 0x14 不是紅色增益。數值與識別字未改，不可照抄。 */
#define VCP_GREEN_GAIN        0x16u   /* 待查證：巨集名叫 GREEN，與公開白平衡 gain 的標籤對不上。數值未改。 */
#define VCP_BLUE_GAIN         0x18u   /* 待查證：巨集名叫 BLUE，與公開標籤對不上。數值未改。 */
#define VCP_BRIGHTNESS        0x10u

/* 示意暫存器映射，非實際晶片規格 */
#define REG_DDC_CI_RX_BUF     0x4000u
#define REG_DDC_CI_TX_BUF     0x4020u
#define REG_DDC_CI_CTRL       0x4040u
#define REG_DDC_CI_STATUS     0x4041u

static uint8_t mccs_checksum(const uint8_t *buf, uint8_t len) {
    uint8_t sum = 0;
    for (uint8_t i = 0; i < len; i++) sum ^= buf[i];
    return (uint8_t)(~sum + 1);  /* 待查證：XOR 之後又取反 + 1，與常見 DDC/CI XOR 校驗對不上。示意，不可照抄。 */
}

/* Set VCP Feature 處理：驗證 VCP 碼、邊界檢查、寫硬體、回 ACK/NACK */
bool ddc_ci_handle_set_vcp(const uint8_t *rx_buf, uint8_t rx_len,
                           uint8_t *tx_buf, uint8_t *tx_len) {
    /* 待查證：只擋 rx_len < 5。VCP 碼、數值邊界、封包 checksum、指標都沒檢查，仍回成功。rx_buf[2] 被當成 VCP，與常見含長度位元組的寫法對不上。示意，不可照抄。 */
    if (rx_len < 5) return false;
    uint8_t vcp_code = rx_buf[2];
    uint16_t new_value = (rx_buf[3] << 8) | rx_buf[4];
    /* 查 VCP 表、邊界檢查、寫硬體暫存器（示意） */
    /* 回覆 ACK (Result Code=0x00) 或 NACK (0x01) */
    tx_buf[0] = DDC_CI_SLAVE_ADDR | MCCS_REPLY_FLAG;
    tx_buf[1] = 0x03;
    tx_buf[2] = MCCS_SET_VCP_CMD;
    tx_buf[3] = 0x00;  /* Success */
    tx_buf[4] = mccs_checksum(tx_buf, 4);
    *tx_len = 5;
    return true;
}
```

> **待查證**：Linux i2c-dev 介面在特定 SoC（Realtek RTD2885、Novatek NT72668）上的實際行為：I2C 時脈頻率支援、SMBus PEC 支援、DDC/CI 封包最大長度限制。

### 校正主流程時序

1. **Warmup**：切白場圖案、等待面板穩定（≥500 ms，沒有出處，待查證）、讀取初始 Gain。
2. **Exploration（Iter 1–3）**：高 ε 探索，建立 Q-table 初始知識。
3. **Exploitation（Iter 4–8）**：標準 ε-greedy，朝最優解收斂。
4. **Fine-tune（Iter 9–10）**：低 ε 微調，鎖定精度。
5. **Verification**：多灰階點（5/10/20/50/80/100%）驗證灰階追蹤。

收斂條件：`ΔE < 1.0 且 luminance_err < 2%`。待查證：這裡寫 ΔE，開頭寫 ΔE00，符號對不上；1.0 與 2% 沒有出處，不要當成規格門檻。最多 12 迭代強制結束並標記需 Rework。待查證：狀態表寫迭代上限 15，與 12 對不上。數字未改。


## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 GPU 平台 A 的 27 吋 4K 144Hz Mini-LED 顯示器在 DVT 階段，產線白平衡校正站首件良率（FPY）僅 62%，平均迭代 9.3 次，takt time 180 秒/台，遠低於目標 95 秒/台。三大痛點：

1. **低灰階震盪**：< 10 cd/m² 時，Gauss-Newton 更新 Gain 幅度過大，ΔE00 在 0.8–1.5 間來回跳動，需人工介入降低阻尼係數。
2. **換批次收斂慢**：面板供應商 B 批次色度偏藍（Δy ≈ +0.012），固定初始 Gain (128,128,128) 導致前 4 次迭代只是在「走回頭路」，UPH 直接掉 15%。
3. **權重調不完**：專案組為了趕 DisplayHDR 600 認證，手動把亮度權重拉高，結果色溫偏移超標，客訴「白點偏暖」；改回色溫優先，亮度又不達標。工程師在產線旁邊用 Excel 試錯調了兩週。

導入 RL 自適應演算法後：FPY 升至 91%，平均迭代 4.7 次，takt 92 秒/台。關鍵改變：

- 階段感知 ε 讓前 3 步大膽探索，自動找到適合該批次的 Gain 區域，冷啟動不再「走回頭路」。
- `adapt_weights()` 偵測到第 5 步 ΔE00 改善 < 0.1 時，自動降低步數懲罰、提高 ΔE00 權重，代理主動嘗試 ±5 Gain 組合跳出平台期。
- 多目標權重不再靜態寫死，換機種、換供應商時，RL 代理在前幾台 DUT 上自動學出適合的權重分佈，工程師只需設定初始權重與邊界。


## 新人避坑指南

| 關鍵點 | 易犯錯誤 | 正確做法 |
|--------|----------|----------|
| **DDC/CI 寫入時序** | `setvcp` 後立即 `getvcp` 驗證，以為 ACK 代表執行完成 | ACK 只代表封包收到；實際 Gain 更新需等面板下一幀 vblank。原文寫需加 `settle delay`（≥200 ms）並用 `commit-done` 旗標（vendor VCP）確認。200 ms 沒有出處，待查證，不要當成規格門檻。 |
| **CA-410 低亮度量測** | 固定 500 ms timeout，低灰階量測不穩定導致校正失敗 | 原文寫依亮度分檔：< 5 cd/m² ≥ 2 秒積分、5–20 cd/m² ≥ 1 秒、> 20 cd/m² ≥ 500 ms；用完成碼握手而非固定睡眠。這些秒數沒有手冊頁碼，待查證，不要當成規格門檻。 |
| **RL 代理部署** | 直接把 Python 訓練好的 Q-table 丟嵌入式跑，RAM 爆掉 | 量化為 `int8` Q-table 或蒸餾成 < 50 KB MLP；推論必須在 vblank 窗口外完成（參考 G3ab checklist） |
| **多目標權重** | 寫死在程式碼裡，換機種改程式碼 | 參數化存 NVRAM，支援 MES 下發；`adapt_weights()` 只在線上微調，大調整走換機種流程 |
| **Gain 邊界** | 允許單步 ±20 甚至更大，面板過衝閃爍甚至損壞 | 原文寫單步限制 ≤ 10（建議 ±5），硬體端再加飽和邊界 0–255，雙重保護。≤ 10 沒有出處，待查證。 |
| **儀器同步** | Chroma 換圖 → 立即觸發 CA-410 量測 | 必須等面板穩定：sub-frame 級同步（Chroma pattern ready → 面板穩定 → CA-410 觸發），避開 PWM 週期與 VRR 變頻過渡期 |


## 思考題

> 如果在產線上發現某批次面板的 RL 代理在第 2 步就收斂（ΔE00 < 0.5），但灰階追蹤驗證卻在 20% 灰階 ΔE00 > 3.0 失敗，這代表什麼？代理的獎勵函數該如何修改才能避免這種「白點過擬合、灰階崩壞」？

<details>
<summary>參考方向（點展開）</summary>
這是典型的「白點校正過擬合」：獎勵函數只看 100% 白場 ΔE00，代理學會把 Gain 推到只對上白點，但犧牲了灰階平衡。解法：把灰階驗證點（至少 50%、20% 灰階）納入獎勵函數，或改用多狀態獎勵（白場 + 關鍵灰階的加權 ΔE00）。也可在 Verification 階段失敗時，回傳負獎勵並觸發 Rework 流程，讓代理學到「只優化白點會被懲罰」。
</details>


## 常見問題

### RL 代理需要預先訓練嗎？還是線上從零學起？
建議**離線預訓練 + 線上微調**。用歷史校正軌跡（DUT 序號、面板批次、初始 Gain、收斂路徑）在數位孿生環境預訓練 Q-table 或 MLP，產線上新批次冷啟動時載入預訓練模型，再用 `adapt_weights()` 和 ε-greedy 線上適應。純線上從零學起前幾台 DUT 會很慘，不符合量產節拍。

### 怎麼處理 CA-410 量測噪聲對 RL 代理的干擾？
三層防護：(1) 量測端：低亮度加長積分時間、多次量測取中位數；(2) 狀態端：狀態離散化時把 Y 以 10 cd/m² 量化、x/y 以 0.001 量化，天然濾除高頻噪聲；(3) 獎勵端：用指數移動平均（EMA）平滑 ΔE00，避免單次量測抖動誤導代理。

### DDC/CI 匯流排在多 DUT 並行時怎麼避免衝突？
站級 `threading.Lock` 包整段交易（寫 Gain → settle → 讀回驗證），`pyserial exclusive=True` 綁定實體 port，`--bus/--sn` 用實體位址而非邏輯 display 編號。參考 `ddcutil` 的 `--bus` 機制與 G3v、G3z 文章的匯流排仲裁策略。

### RL 代理在嵌入式端跑不動怎麼辦？
選項：(a) 只在 Python 端跑推論，嵌入式只負責執行 Gain 寫入（現行架構）；(b) 量化 Q-table 為 `int8`，或蒸餾成 2 層 MLP（< 50 KB、< 1 ms 推論）；(c) 把探索策略簡化為查表式：預先離線算好各狀態的最優動作，嵌入式只做查表。量產多採 (a) 或 (b)。

### 怎麼驗證 RL 代理沒有學到「作弊」策略（例如把亮度拉滿讓 ΔE00 看起來小）？
獎勵函數必須硬編碼硬約束：原文寫 `luminance_err > 5%` 直接給大負獎勵並終止回合；`gain_r/g/b` 觸及 0 或 255 邊界給懲罰。驗證階段原文寫必須跑完整灰階追蹤，任何灰階 ΔE00 > 2.0 判定失敗、寫入 MES 標記 Rework。5% 與 2.0 沒有出處，而且和開頭的 ΔE00 < 1.0、亮度 ±2% 不是同一組門檻，待查證，不要當成規格門檻。定期人工抽樣複核代理輸出的 Gain 軌跡。


## 參考資料

[^1]: ddcutil Documentation - Monitor Control Command Set (MCCS Background)，https://www.ddcutil.com/mccs_background/，ddcutil 3.x 文件（2026-09 更新），支援 MCCS 版本演進、VCP 特徵類型、特徵碼定義、封包 Checksum 演算法
[^2]: ddcutil Documentation - Command setvcp，https://www.ddcutil.com/command_setvcp/，支援 `setvcp` 語法、相對值操作、驗證機制、VCP 0x73 Gamma 複雜編碼
[^3]: ddcutil Documentation - Command getvcp，https://www.ddcutil.com/command_getvcp/，支援 `getvcp` 輸出格式、特徵群組定義
[^4]: ddcutil Documentation - Feature Selection，https://www.ddcutil.com/feature_selection/，支援 COLOR 群組包含 0x10/0x14/0x16/0x18 等特徵碼
[^5]: The Linux Kernel Documentation - I2C/SMBus Subsystem: Implementing I2C device drivers in userspace，https://www.kernel.org/doc/html/latest/i2c/dev-interface.html，Linux Kernel 7.4.0-rc7 文件，支援 `/dev/i2c-N` 介面、`ioctl(I2C_SLAVE)`、SMBus API、`i2c_rdwr_ioctl_data`
[^6]: VESA MCCS Standard Version 2.2a（需會員/NDA），Section 3.2 封包格式、Section 7 VCP 特徵碼定義、Table 8-15 特徵類型編碼
[^7]: arXiv:2501.02205 - Digital Twin Calibration with Model-Based Reinforcement Learning，https://arxiv.org/abs/2501.02205，Actor-Simulator 框架、模型基礎 RL 收斂證明、生物製藥製造驗證
[^8]: arXiv:2503.00971 - An Efficient and Uncertainty-aware Reinforcement Learning Framework for Quality Assurance in Extrusion Additive Manufacturing，https://arxiv.org/abs/2503.00971，Additive Manufacturing 110 (2025) 104912，視覺不確定度量化 + DQN、零樣本 sim-to-real
[^9]: arXiv:2612.17077 - L2M-RC: Calibration-Free Language-to-Motion Control under Hardware Variation via Residual Reinforcement Learning，https://arxiv.org/abs/2612.17077，殘差 RL 修正名義控制、域隨機化跨硬體變異
[^10]: Konica Minolta CA-410 SCPI 指令集（官方手冊，需 NDA），待查證：`MEAS:COL:XY Y?`、`MEAS:COL:CCT?` 確切語法與回傳格式
[^11]: Chroma 2238 程式設計手冊（官方文件，需 NDA），待查證：`SOUR:PATT` 參數完整列表、圖案切換完成查詢指令、觸發輸出時序規格
[^12]: CIE 15:2018 - Colorimetry，第 5.2 節 CIEDE2000 色差公式（ΔE00 完整定義）
[^13]: NIST/SEMATECH e-Handbook of Statistical Methods，§6.1.6 Cpk 計算、§6.3.2 Control limits vs Spec limits（SPC 監控理論基礎）


*本文對應研究筆記：`notes/2026-12-17-thC-rl-adaptive-white-balance-calibration.md`（Curriculum P4 第 190 項）*
*系列：從零成為顯示器架構師｜Topic Track: C（自動化與工廠端）｜Roadmap Stage: Senior*
