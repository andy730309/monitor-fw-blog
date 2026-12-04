---
title: "角落永遠比中間暗？Uniformity 補償表的線性域陷阱與亮度損失預算"
date: 2026-12-03
tags: [Demura, Uniformity, LUT, Mini-LED, DisplayHDR, Gamma, Linear Domain]
level: intermediate
prerequisites: ["色彩入門：RGB、Gamma、色溫、色域", "3D LUT 還是 3x3 矩陣？廣色域螢幕 sRGB 模式中間色爆掉的真正原因", "暗場字幕一圈光暈？Mini-LED local dimming 的 duty 演算法與 halo/blooming 抑制"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-03
---

## 前置知識

買了一台 4K 144Hz Mini-LED 電競螢幕，打開全白畫面卻發現四角明顯發暗、中間最亮。這就是面板的 **Uniformity（均勻度）** 問題。面板製程上，背光模組（Mini-LED 分區或傳統 LED 光條）、導光板、擴散片、面板本身的液晶厚度不均，都會造成不同位置的亮度與色彩不一致。

工廠出貨前會做 **Demura（去瑕疵）校正**：用色彩分析儀（如 Konica Minolta CA-410）掃描 9×9 或 17×17 點陣，算出每個網格點的補償係數，存成 **Uniformity Compensation Table（均勻度補償表）**，韌體在顯示管線裡套用這張表，把暗的地方拉亮、亮的地方壓暗，讓全螢幕看起來均勻。

但這裡有三個新手最容易踩的坑：

1. **補償 Gain 乘在錯誤的域（Gamma Domain vs Linear Domain）**：直接把 Gain 乘在經過 Gamma 2.2 編碼的像素值上，暗部會產生嚴重 Banding（階調斷裂）。
2. **正規化策略錯誤（Pull vs Push）**：為了讓四角亮度追上中間，把全域 Gain 往上推，結果犧牲了峰值亮度，導致 DisplayHDR 1400 認證的 Center Patch 測試直接 Failed。
3. **補償表沒防呆**：Flash 燒錄若發生 Bit Flip，韌體直接載入錯誤表，畫面花屏或嚴重色偏。

本篇將從 Scaler 管線架構切入，拆解這三個坑的根因與韌體修正方案。

---

## 技術核心

### Scaler 顯示管線與 Demura 補償的正確位置

先看一張簡化的 Scaler 資料流方塊圖，釐清 Demura 補償在管線的哪一段生效：

```mermaid
%% 圖：Scaler 顯示管線與 Demura 補償位置
flowchart LR
    A[輸入影像<br/>RGB / YCbCr] --> B[Input CSC<br/>色域轉換]
    B --> C[De-gamma 1D LUT<br/>非線性→線性域]
    C --> D[3D LUT / 3x3 Matrix<br/>色域映射、色溫調整]
    D --> E[Demura / Uniformity<br/>9x9 Grid 雙線性插值<br/>線性域 Gain 相乘<br/>（待查證：前後敘述不一致）]
    E --> F[Gamma 1D LUT<br/>線性→非線性域]
    F --> G[OSD Mixer<br/>選單疊圖]
    G --> H[Output Timing<br/>V-by-One / eDP / DP]
```

**關鍵原則**：Demura 補償**必須**作用在 **De-gamma 之後、Gamma 之前的線性光學域（Linear Domain）**。在這個域裡，像素值與實際光通量呈線性關係，Gain 相乘才符合光學疊加原理。

> **提示**：若在 Gamma 2.2 域（非線性域）直接做 `pixel_out = pixel_in × gain`，暗部微小的 Gain 差異會被 Gamma 曲線放大，造成 8-bit/10-bit 量化階躍現象，肉眼可見 Banding 條紋。

### 9×9 Grid 雙線性插值在線性域運算

面板實測只能取有限網格點（通常 9×9 = 81 點），任意像素座標的補償 Gain 需透過雙線性插值獲得。運算必須在線性域完成：

```c
/* 示意地址，非實際晶片規格 */
#define SCALER_REG_DEMURA_CTRL      0xFA00
#define SCALER_REG_DEMURA_BASE_ADDR 0xFA04
#define SCALER_REG_DEMURA_STATUS    0xFA08
#define SCALER_REG_GAMMA_BYPASS     0xFB00

#define GRID_COLS 9
#define GRID_ROWS 9
#define DEMURA_MAGIC 0x4D555241  /* "MURA" */

typedef struct {
    uint32_t magic;
    uint16_t width;
    uint16_t height;
    uint8_t  grid_data[GRID_ROWS][GRID_COLS][3]; /* R, G, B gain coefficients (fixed point Q2.10) */
    uint32_t crc32;
} __attribute__((packed)) DemuraTable_t;

static DemuraTable_t g_active_demura;

/**
 * @brief 計算 CRC-32 確保 Demura 補償表完整性
 */
static uint32_t calculate_crc32(const uint8_t *data, size_t length) {
    uint32_t crc = 0xFFFFFFFF;
    for (size_t i = 0; i < length; i++) {
        crc ^= data[i];
        for (int j = 0; j < 8; j++) {
            crc = (crc >> 1) ^ (-(int)(crc & 1) & 0xEDB88320);
        }
    }
    return ~crc;
}

/**
 * @brief 初始化並驗證 Demura 補償表，載入硬體管線
 * @param flash_addr Flash 中儲存校正表的位址
 * @return bool true = 載入成功並生效，false = 校驗失敗或降級
 */
bool Scaler_Init_Demura_Compensation(uint32_t flash_addr) {
    DemuraTable_t *p_flash_table = (DemuraTable_t *)flash_addr;

    /* 1. 檢查 Magic Number */
    if (p_flash_table->magic != DEMURA_MAGIC) {
        /* 降級策略：關閉 Demura，維持原生面板均勻度 */
        /* 示意地址，非實際晶片規格 */
        Scaler_Write_Register_Byte(SCALER_REG_DEMURA_CTRL, 0x00);
        return false;
    }

    /* 2. 驗證 CRC-32（排除 crc32 欄位本身） */
    size_t calc_len = sizeof(DemuraTable_t) - sizeof(uint32_t);
    uint32_t computed_crc = calculate_crc32((const uint8_t *)p_flash_table, calc_len);
    if (computed_crc != p_flash_table->crc32) {
        /* CRC 錯位：拒絕套用，防止畫面嚴重色偏 */
        Scaler_Write_Register_Byte(SCALER_REG_DEMURA_CTRL, 0x00);
        return false;
    }

    /* 3. 拷貝至 RAM 運行區 */
    g_active_demura = *p_flash_table;

    /* 4. 設定硬體管線：確保在 Linear Domain (De-gamma 後、3D LUT / Gamma 前) 套用補償（待查證：前後敘述不一致） */
    Scaler_Write_Register_Byte(SCALER_REG_GAMMA_BYPASS, 0x01); /* 先解開預設 Gamma */
    
    /* 設定 9x9 網格表基底位址 */
    Scaler_Write_Register_DWord(SCALER_REG_DEMURA_BASE_ADDR, (uint32_t)&g_active_demura.grid_data);

    /* 5. 啟用 Demura 補償引擎（採用 Center-referenced 僅壓不拉策略以保留 HDR 峰值亮度） */
    Scaler_Write_Register_Byte(SCALER_REG_DEMURA_CTRL, 0x03); /* Bit 0: Enable, Bit 1: Center-Ref Mode */

    return true;
}

/**
 * @brief VBlank 同步更新補償參數，避免動態切換模式時畫面撕裂
 */
void Scaler_VBlank_Demura_Commit(void) {
    if (Scaler_Read_Register_Byte(SCALER_REG_DEMURA_STATUS) & 0x80) {
        /* 確保硬體處於 VBlank 期間才更新暫存器 */
        Scaler_Write_Register_Bit(SCALER_REG_DEMURA_CTRL, 0x04, 0x04); /* Commit trigger */
    }
}
```

### 位址／長度或位元／欄位／說明／範例值 表

| 位址／長度 | 位元／欄位 | 說明 | 範例值 |
|------------|------------|------|--------|
| 0xFA00 / 1 Byte | Bit 0 | Demura Enable | 1 = 啟用 |
| 0xFA00 / 1 Byte | Bit 1 | Center-Ref Mode（僅壓不拉） | 1 = 以中心為基準 |
| 0xFA00 / 1 Byte | Bit 2 | VBlank Commit Trigger | 1 = 觸發雙緩衝提交 |
| 0xFA04 / 4 Bytes | [31:0] | Grid Table Base Address (RAM) | 0x2000_4000 |
| 0xFA08 / 1 Byte | Bit 7 | VBlank Active Flag | 1 = 目前在 VBlank 期間 |
| Flash Table | Magic (4 Bytes) | 識別碼 "MURA" | 0x4D555241 |
| Flash Table | grid_data[9][9][3] | R/G/B Gain Q2.10 定點數 | 中心格 0x400 (1.0x)，四角 0x480 (1.125x) |
| Flash Table | crc32 (4 Bytes) | CRC-32 (IEEE 802.3 多項式) | 0xA1B2C3D4 |

### Center-referenced 僅壓不拉策略

舊版演算法採用「全域正規化到最低角落亮度」（待查證：前後敘述不一致）：

```
Gain[x,y] = L_min / L_measured[x,y]   /* L_min 為四角最暗亮度 */
```

這會把四角 Gain 推到 >1.0（例如 1.3x）（待查證：前後敘述不一致），導致：
- Scaler 管線位元深度預算不足（Bit headroom 消耗）
- 面板驅動 IC 提前飽和
- **整體畫面平均與峰值亮度下降**，HDR 模式無法達 1400 cd/m²

正確策略：**以畫面中心亮度為參考基準，只壓不拉**（待查證：前後敘述不一致）：

```
L_center = L_measured[center]
Gain[x,y] = min(1.0, L_center / L_measured[x,y])
```

| 策略 | 四角 Gain | 中心 Gain | 峰值亮度保留 | Banding 風險 |
|------|-----------|-----------|--------------|--------------|
| Push (舊) | 1.2–1.5x | 1.0x | 差（-18% 以上，待查證） | 高（暗域放大量化誤差） |
| Pull (新) | 0.8–1.0x | 1.0x | 好（<5% 損失，待查證） | 低（線性域運算） |

這樣中心區域維持原始最大亮度，四角只壓暗不拉亮，犧牲四角絕對亮度換取整體峰值亮度與灰階連續性（待查證：前後敘述不一致）。

---

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

某高階 27 吋 4K 144Hz Mini-LED IPS 電競顯示器在 DVT 階段進行 VESA DisplayHDR 1400 預測試。工廠產線 9×9 Grid 量測顯示：中心亮度 1420 cd/m²，四角最暗 1050 cd/m²（均勻度 74%）。套用舊版 Uniformity 補償表後：

1. **全白畫面四角暗角明顯改善**，但中心亮度掉至 1150 cd/m²，**DisplayHDR Center Patch Peak White 測試 Failed**（門檻 1400 cd/m²）（待查證：前後敘述不一致）。
2. **中灰畫面（Gray 50%）出現 Banding 條紋**，特別是 OSD 選單邊緣與文字描邊處。
3. 產線偶發 **燒錄後畫面局部花屏、色偏嚴重**，追查發現 Flash 燒錄過程有極低機率 Bit Flip，但韌體無 CRC 校驗直接載入。

**協定層與管線分析**：

- 根因 1：補償 Gain 直接乘在 Gamma 2.2 編碼後的像素值（非線性域）。暗部 8-bit 量化階原本間距 1 LSB，乘上 1.3x Gain 後對應線性域亮度差異被 Gamma 曲線非線性放大，產生可見條紋。
- 根因 2：全域正規化策略把四角 Gain 推至 1.35x，Scaler 內部 12-bit 管線在中心區域已接近滿標度，無 Headroom 容納 HDR 高光內容（待查證：前後敘述不一致）。
- 根因 3：Demura 表缺乏 Magic Number 與 CRC-32，Bit Flip 導致局部 Gain 錯誤（如 0x400 → 0x000 或 0x7FF），造成該區域亮度歸零或過載。

**修正結果**：
- 改為線性域套用 + Center-referenced Pull 策略 → 中心峰值亮度恢復 1395 cd/m²，通過 DisplayHDR 1400 Center Patch（待查證：前後敘述不一致）。
- Banding 消失，9×9 雙線性插值在 12-bit 線性域運算，量化誤差降至 0.5 LSB 以下。
- 新增 CRC-32 + Magic Number，校驗失敗自動 Fallback 關閉補償並記錄 Error Code 0xDEMU_CRC_FAIL 至 NVRAM，產線可追溯。

---

## 新人避坑指南

1. **查 Scaler Pipeline 框圖，確認 Demura 硬體引擎位置**  
   不同廠商（Realtek RTD、Novatek、MStar/Sigmastar）的 Demura 引擎掛載點不同。有的在 CSC 之後、有的在 3D LUT 之後、有的在 Gamma 之前。一定要看該晶片的 Data Sheet 確認：Demura 是否在 **De-gamma 之後、Gamma 之前**。若文件不明，找 FAE 要 Pipeline 時序圖。

2. **補償表 Gain 定義要統一**  
   - Gain > 1.0 代表「拉亮」（Push）  
   - Gain < 1.0 代表「壓暗」（Pull）  
   工廠量測腳本與韌體端定義必須一致，否則會反向補償。

3. **VBlank Commit 是鐵律**  
   任何動態切換（OSD 開關 Uniformity、切換色域模式、HDR/SDR 切換）涉及 Demura 表或 Gamma LUT 更新，**必須**在 VBlank 期間透過 Double-buffer Commit。否則會看到畫面上半部舊表、下半部新表的撕裂，或閃爍一幀怪色。

4. **Flash 校正表防呆三件套**  
   - Magic Number（識別表格版本與格式）  
   - CRC-32 / CRC-16（資料完整性）  
   - 版本號 / 日期戳（追溯性）  
   校驗失敗**必須**有 Fallback 機制（關閉補償、載入預設表、記錄錯誤碼），不能讓錯誤表上螢幕。

5. **亮度損失預算要在 EVT 就算好**  
   DisplayHDR 1400 要求 Center Patch ≥ 1400 cd/m²，Corner Box ≥ 300 cd/m²（待查證：前後敘述不一致）。Uniformity 補償會犧牲亮度，EVT 階段就要用實測面板算出：  
   `Max_Loss = (L_center_original - L_center_after_comp) / L_center_original`  
   若 > 15%，面板選型或背光架構就要重評估。

---

## 思考題

**問題**：在 Mini-LED 分區背光架構下，Demura 補償表（面板級 9×9 Grid）與 Local Dimming 分區 Duty（背光級 576/1152 區）同時作用時，若某分區同時受到「面板暗角補償 Gain > 1.0」與「Local Dimming 熱節流 Duty 限制 < 100%」雙重影響，實際輸出亮度如何計算？韌體應如何協調兩者的優先權，避免該分區亮度過載或不足？

<details>
<summary>提示方向（不給標準答案）</summary>

- 面板 Demura Gain 作用於 **LCD 面板透射率補償**（線性域像素值相乘）
- Local Dimming Duty 作用於 **背光發光強度**（PWM Duty 相乘）
- 實際亮度 ≈ Backlight_Duty × LCD_Transmittance × Panel_Gain
- 熱節流觸發時，背光 Duty 已被壓制，若 Demura 仍要求 Gain > 1.0，LCD 端會嘗試開大透射率補償，但受限於面板物理最大透射率
- 參考：VESA DisplayHDR CTS 1.2 §3.5 Luminance Accuracy、各 Scaler 廠商 Local Dimming + Demura 協同應用文件（待查證）
</details>

---

## 常見問題

### Q1：為什麼不能在 Gamma 域做 Uniformity 補償？
**A**：Gamma 2.2 是非線性曲線（y = x^2.2）。在非線性域做乘法 `y' = (x^2.2) × gain` 等價於線性域的 `x' = x × gain^(1/2.2)`，Gain 的效果被 Gamma 指數壓縮，暗部微小 Gain 差異會被放大成可見 Banding。正確作法：De-gamma 到線性域 → 相乘 Gain → 再 Gamma 編碼。

### Q2：Center-referenced Pull 策略會不會讓四角太暗？
**A**：四角亮度會下降，但人眼對「中心亮、四角暗」的容忍度遠高於「全畫面峰值亮度不足」。DisplayHDR 認證的 Corner Box 門檻（300 cd/m²）通常遠低於 Center Patch（1400 cd/m²），只要四角不低於 300 cd/m² 即可。實務上 Mini-LED 四角原始亮度通常 > 1000 cd/m²，Pull 後仍有裕度（待查證）。

### Q3：9×9 Grid 夠不夠？要不要上 17×17？
**A**：9×9 對大多數面板足夠，插值誤差通常 < 2%（待查證）。高階專業顯示器（參考級、醫療級）會用 17×17 或 33×33，但 Flash 佔用與插值運算量成平方增長。Mini-LED 因分區背光已有空間調光能力，9×9 面板級補償通常足夠。

### Q4：CRC-32 失敗時 Fallback 到無補償，畫面會不會閃一下？
**A**：在初始化階段（開機、模式切換）做 CRC 檢查，失敗直接不啟用 Demura 引擎，畫面直接顯示原生均勻度，不會有「先亮後暗」的閃爍。若運行中偵測到錯誤（如 ECC 回報），才需透過 VBlank Commit 關閉引擎，配合 OSD 提示「均勻度補償異常，已停用」。

### Q5：Demura 表能不能 OTA 更新？
**A**：可以，但必須走 A/B Dual-bank 機制：新表寫入非作用中 Bank → CRC 驗證 → VBlank Commit 切換 Bank_Sel → 標記新表為 Active。若 OTA 中斷，舊表仍在 Active Bank，不會磚機。參考《OTA 更新沒寫 image OK，就等於沒寫成功？》一文的 Dual-bank 設計。

---

## 參考資料

[^1]: VESA DisplayHDR Compliance Test Specification (CTS) Version 1.2, Section 3.2 (Peak White Level & Center Patch Test), Section 3.5 (Luminance and White Point Accuracy). 官方公開下載：https://displayhdr.org/performance-criteria/
[^2]: VESA DisplayHDR CTS 1.2 Summary Table PDF. https://displayhdr.org/wp-content/uploads/2026/07/DisplayHDR_Chart_2026-July_Full_Table.pdf
[^3]: Konica Minolta CA-410 Color Analyzer Technical Specifications & Display Measurement Guidelines. https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf
[^4]: International Color Consortium (ICC) Specification ICC.1 / iccMAX Architecture for Display Calibration and Uniformity Handling. https://www.color.org/
[^5]: VESA DisplayPort Standard v2.1, Section 3.6.6 (LTTPR) — 公開摘要版。完整規格需 VESA 會員權限。
[^6]: HDMI 2.1b Specification — SCDC Register Map (0x54) 與 CED 錯誤計數。完整規格需 HDMI Adopter 權限。
[^7]: 示意程式碼中的暫存器地址（0xFA00、0xFA04 等）與 Macro 名稱（Scaler_Write_Register_Byte 等）為架構示意，**非實際特定晶片（RTD/Novatek/MStar）公開暫存器**。實際開發請對照對應 SoC SDK 文件。

---

> **注意**：本文涉及的 Scaler 硬體暫存器、Demura 引擎架構、Mini-LED 分區控光協同機制等細節，各廠商實作差異極大。文中程式碼與暫存器地址均為**架構示意**，非實際晶片規格。實際專案請務必對照手上 NDA 文件與 SDK 文件。標示「待查證」處請以官方規格為準。
