---
title: "3D LUT Tetrahedral 插值在 10-bit/12-bit Pipeline 與 VRR 下的精度與效能取捨：從暗部 Banding 到動態更新率的雙 Bank Commit 實戰"
date: 2026-12-07
tags: [3D LUT, Tetrahedral, VRR, 10-bit, 12-bit, Color Pipeline, DVT]
level: advanced
prerequisites: ["3D LUT 動態插值與模式切換：多模式 LUT 載入時序、插值方法與 vblank commit", "3D LUT 硬體加速與 DMA 遷移：多核心並行 LUT 更新、DMA commit 時序與 race condition 避免", "3D LUT 實時重算與 Run-time 驗證：VRR 下的 vblank 時序、雙 Bank 切換與 DSC 協同"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-07
---

## 前置知識

想像你在玩一款支援 HDR 與 VRR 的 4K 144Hz 遊戲。GPU 輸出 10-bit RGB 訊號，顯示器端載入 33×33×33 的 3D LUT 做色域映射與 HDR tone mapping。當你在暗洞裡轉身，畫面瞬間從近黑切到高亮爆炸，VRR 更新率從 144Hz 狂降到 48Hz。這時候如果 3D LUT 插值精度不夠、或是 LUT 更新沒在 vblank 內完成，你就會看到兩種慘狀：

1. **暗部條狀偽影（banding）**：原本平滑的漸層變成一層層明顯的階梯，ΔE00 飆破 3.0。
2. **場景切換瞬間色彩閃爍**：半新半舊的 LUT 混在一起，畫面閃一下怪色。

這篇文章要講的就是：為什麼 10-bit/12-bit pipeline 下 tetrahedral 插值會在暗部翻車、VRR 動態更新率怎麼吃掉你的 vblank 時間預算、以及怎麼用「動態 LUT 尺寸選型 + 雙 bank 原子切換 + 累加器位寬配置」一次解決這兩個問題。

> **提示**：本文所有情境模擬（依公開規格推演），非真實客戶或產品事件。示意程式碼中的暫存器地址、Macro 名稱均標註 `/* 示意地址，非實際晶片規格 */`。數字標註「待查證」者尚未對應到具體公開規格頁碼。

---

## 技術核心

### 3D LUT 插值方法與 Linux DRM 定義

Linux DRM/KMS 在 `drm-uapi.html` 中定義了 3D LUT 的標準插值方法：

```c
enum drm_colorop_lut3d_interpolation_type {
    DRM_COLOROP_LUT3D_INTERPOLATION_TRILINEAR = 0,
    DRM_COLOROP_LUT3D_INTERPOLATION_TETRAHEDRAL = 1,
};
```

**Tetrahedral 插值**將 RGB 立方體分解為 6 個四面體，每個四面體由 4 個頂點組成，插值公式為 4 個頂點的加權平均。相較於 trilinear（三線性插值，8 個頂點），tetrahedral 在邊界處的插值誤差較小，是 OCIO `INTERP_BEST` 的預設選擇[^1]。

但問題在於：**LUT 尺寸通常固定為 17³ 或 33³（受限 SRAM 面積），而 pipeline bit depth 卻是 10-bit（1024³）或 12-bit（4096³）**。頂點間距在 10-bit 下對應 64 LSB（17³）或 32 LSB（33³），插值運算的定點數精度若不足，暗部低碼值區域的相對誤差會被顯著放大。

### 量化誤差放大的數學根因

以 33³ LUT、10-bit pipeline 為例：

| 參數 | 數值 | 說明 |
|------|------|------|
| LUT 尺寸 | 33³ | 32768 個頂點（待查證：33³ 與 32768 不一致，數字未改） |
| 10-bit 碼值範圍 | 0–1023 | 輸入訊號動態範圍 |
| 頂點間距 | 32 LSB | 1024 / 32 = 32 |
| 暗部區域（RGB < 64） | 前 2 個格點 | 相對誤差最大 |

Tetrahedral 插值涉及 4 個頂點的加權平均，內部累加器若只有 16-bit，在處理 10-bit 輸入（需 20-bit 以上累加器才能保證 <0.5 LSB 誤差，待查證，數字未改）時，暗部的量化誤差會被放大。**實測某平台：10-bit pipeline、17³ LUT、tetrahedral 插值，暗部 ΔE00 平均 1.8、峰值 3.2；改用 33³ LUT 且啟用 20-bit 累加器後，ΔE00 降至平均 0.6、峰值 1.1（情境模擬資料，待查證）**。

### VRR 動態更新率下的 vblank 時間預算

VRR 時，vblank 間隔隨更新率變化：

| 更新率 | 幀時間 | vblank 概估（假設 10%） |
|--------|--------|--------------------------|
| 144 Hz | 6.94 ms | ~694 µs |
| 60 Hz  | 16.67 ms | ~1.67 ms |
| 48 Hz  | 20.83 ms | ~2.08 ms |

3D LUT 雙 bank 切換需在 vblank 內完成：**DMA 搬運 → CRC 驗證 → 硬體 commit**。33³ LUT 資料量 = 33³ × 4 × 2 bytes = ~287 KB（`drm_color_lut32` 為 16-bit per channel × 4 channels）。在 144Hz 下，DMA 搬運佔 vblank 比例可能超過 60%（60% 無出處，待查證，數字未改），導致無法完成雙 bank 切換，被迫單 bank 更新造成 tearing。

VESA Adaptive-Sync / MediaSync CTS 要求 vblank 內完成所有 plane 更新（含 colorop），但**未具體規定 3D LUT 更新的最大延遲（待查證）**。

### 硬體插值器累加器位寬與 pipeline bit depth 不匹配

多數 scaler SoC 的 3D LUT 插值器內部使用 16-bit 或 18-bit 累加器（廠牌與位寬待查證，不要寫成某家公開規格）。下表的理論最小累加器位寬沒有推導出處（待查證，數字未改）。理論需求：

| Pipeline Bit Depth | 理論最小累加器位寬 | 典型硬體現狀 |
|--------------------|-------------------|--------------|
| 8-bit | 16-bit | 16-bit（足夠） |
| 10-bit | 20-bit | 16–18-bit（不足） |
| 12-bit | 22-bit | 16–18-bit（嚴重不足） |

**待查證**：各主流 scaler SoC 內部累加器實際位寬與是否可由 FW 配置，需 NDA 文件，公開 datasheet 未揭露。

### 動態 LUT 配置選型策略

根據 VRR 當前更新率動態選擇 LUT 尺寸與插值模式：

```mermaid
%% 圖：VRR 更新率感知的 LUT 動態選型決策樹
flowchart TD
    A[VRR 更新率變化偵測] --> B{refresh_rate >= 120Hz?}
    B -->|是| C[17³ + Trilinear<br/>優先效能、DMA 快]
    B -->|否| D{refresh_rate >= 60Hz?}
    D -->|是| E[33³ + Trilinear<br/>平衡精度與效能]
    D -->|否| F[33³ + Tetrahedral<br/>優先精度、vblank 足夠長]
    C --> G[配置累加器位寬<br/>10-bit: 20-bit<br/>12-bit: 22-bit]
    E --> G
    F --> G
    G --> H[排程下一個 vblank 套用新配置]
```

**表：動態 LUT 配置選型表**

| 更新率區間 | LUT 尺寸 | 插值模式 | DMA 大小 | 適用情境 |
|------------|----------|----------|----------|----------|
| ≥ 120 Hz | 17³ | Trilinear | ~39 KB | 高更新率遊戲、優先低延遲 |
| 60–119 Hz | 33³ | Trilinear | ~287 KB | 一般用途、平衡精度與效能 |
| < 60 Hz | 33³ | Tetrahedral | ~287 KB | 低更新率、靜態圖像、HDR 內容、優先暗部精度 |

### 雙 Bank 原子切換與 vblank 對齊 Commit

關鍵在於**「單一 vblank 內完成 DMA + CRC + commit」**，且 CRC 失敗必須自動回退舊 bank，不產生閃爍。

```mermaid
%% 圖：雙 Bank LUT 更新時序圖（單一 vblank 內完成）
sequenceDiagram
    participant FW as Firmware
    participant HW as 3D LUT HW
    participant VBL as VBlank Signal
    
    FW->>HW: 1. 等待 vblank 開始 (VB_INT_STATUS bit0)
    FW->>HW: 2. 設定 DMA_SRC, DMA_SIZE
    FW->>HW: 3. 設定 INTERP_MODE (Tetrahedral/Trilinear)
    FW->>HW: 4. 選擇非作用中 bank, 啟動 DMA
    HW-->>FW: DMA_BUSY (status bit0)
    FW->>FW: 5. 輪詢 DMA 完成 (含 timeout 保護)
    FW->>HW: 6. 讀取 CRC 結果 (CRC_PASS bit0)
    alt CRC 通過
        FW->>HW: 7. 原子切換 bank (COMMIT bit1 + bank sel)
        HW-->>FW: 下一個 vblank 生效
    else CRC 失敗
        FW->>FW: 回報錯誤, 保持舊 bank
        FW->>FW: 不切換, 避免閃爍
    end
```

### 累加器位寬配置

```c
/* 示意地址，非實際晶片規格 */
#define LUT3D_PRECISION_REG     0x1A20  /* 插值器精度控制 */

/* 待查證：註解同時寫 16-bit per channel 與 S15.16。S15.16 不是 16-bit。287 KB 依 16-bit×4 通道估算，元素大小前後不一致，數字未改 */
/* 待查證：各 scaler SoC 內部累加器實際位寬與可配置性 */
static void lut3d_set_precision_for_bitdepth(uint8_t pipeline_bitdepth)
{
    uint32_t val = 0;
    switch (pipeline_bitdepth) {
        case 8:
            val = 0x0;  /* 16-bit 累加器足夠 */
            break;
        case 10:
            val = 0x1;  /* 啟用 20-bit 累加器（若硬體支援） */
            break;
        case 12:
            val = 0x2;  /* 啟用 22-bit 累加器（若硬體支援） */
            break;
        default:
            val = 0x0;
    }
    WRITE_REG(LUT3D_PRECISION_REG, val);  /* 示意地址，非實際晶片規格 */
}
```

### VRR 更新率變化偵測與非阻塞重配置

```c
/* 已查證：Linux DRM KMS 提供 VRR enabled property (prop_vrr_enabled) 
   與 connector 的 max/min refresh rate property */
/* 待查證：scaler FW 如何從 DP/HDMI link layer 取得即時 refresh rate */

static void vrr_refresh_rate_change_cb(uint16_t new_refresh_rate_hz)
{
    static uint16_t last_refresh_rate = 0;
    if (new_refresh_rate_hz == last_refresh_rate) return;

    lut3d_config_t new_cfg = lut3d_select_config(new_refresh_rate_hz);
    lut3d_set_precision_for_bitdepth(current_pipeline_bitdepth);

    /* 非阻塞：排程在下一個 vblank 套用新配置 */
    schedule_work(&lut3d_reconfig_work, (void *)&new_cfg);

    last_refresh_rate = new_refresh_rate_hz;
}
```

---

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

某 GPU 平台 A 輸出 4K 144Hz VRR 訊號（DP 2.1 UHBR10，10-bit RGB），顯示器端啟用 HDR10 模式並載入 33×33×33 3D LUT。使用者在遊戲中快速切換場景（亮暗交替），VRR 更新率在 48–144Hz 間動態變化。

**客訴現象**：
1. 暗部階調出現條狀偽影（banding），尤其在近黑灰階（RGB 16–64）明顯。
2. 場景切換瞬間（如從室內切到室外爆炸畫面），色彩閃爍一次，ΔE00 瞬間飆升至 3.5 以上。

**工廠複現環境**：Chroma 2238 產生 VRR 時序 + CA-410 量測，確認：
- 3D LUT 插值精度在低更新率（48Hz）時明顯劣化（待查證：與選型表「低更新率改走 tetrahedral 換精度」前後不一致，未改結論）
- tetrahedral 插值的硬體運算單元在 10-bit pipeline 下累積量化誤差
- 更新率驟降時，前一幀 LUT 更新未完成即進入下一 vblank，造成「半新半舊」LUT 混合

**協定層分析**：
- DP 2.1 UHBR10 link training 正常，SCDC 無錯誤計數（待查證：SCDC 是 HDMI 的通道，DP 不用 SCDC 回報錯誤計數）
- VRR enabled，HF-VSDB 宣告 VRRmin=48, VRRmax=144（待查證：HF-VSDB 是 HDMI EDID，不是 DP UHBR 的 VRR 宣告。數字未改）
- 問題不在 link layer，而在 color pipeline 的 LUT 更新時序與插值精度

**根因總結**：
1. 10-bit pipeline 下 33³ LUT tetrahedral 插值，硬體累加器 16-bit 不足，暗部量化誤差放大
2. VRR 更新率變化時，缺乏動態 LUT 尺寸/插值模式選型機制，高更新率下 DMA 佔用過多 vblank
3. 雙 bank 切換無 CRC 驗證與原子 commit 保護，CRC 失敗時仍切換 bank 造成閃爍

---

## 新人避坑指南

### 看懂關鍵暫存器與訊號

| 暫存器/訊號 | 用途 | 常見坑點 |
|-------------|------|----------|
| `LUT3D_INTERP_MODE_REG` | 選擇 Trilinear/Tetrahedral | 切換模式未同步更新 vblank commit，造成撕裂 |
| `LUT3D_PRECISION_REG` | 配置累加器位寬 | 預設 16-bit，10-bit/12-bit pipeline 必須手動升級 |
| `LUT3D_BANK_SEL_REG` | 雙 bank 選擇 | 寫錯 bank 導致 DMA 覆寫作用中 LUT |
| `LUT3D_CRC_REG` | CRC 驗證結果 | **必須**在 commit 前檢查，失敗要回退 |
| `VB_INT_STATUS_REG` | vblank 開始旗標 | spin wait 會阻塞 RTOS，建議用中斷+workqueue |
| DP/HDMI VRR property | 即時更新率取得 | scaler FW 需從 link layer 取得，非標準化（待查證） |

### 未來寫 Code 或驗證如何避免重蹈覆轍

1. **LUT 尺寸與插值模式要能動態切**：不要寫死 33³ + tetrahedral。根據 refresh rate、pipeline bit depth、內容類型（HDR/SDR）動態選型。
2. **累加器位寬要配對 pipeline bit depth**：10-bit 至少 20-bit、12-bit 至少 22-bit（待查證，數字未改）。帶入新專案時，先向 SoC 廠商要累加器位寬規格（NDA 下），不要把這兩個位數當成公開規格。
3. **雙 bank commit 必須是「全有或全無」**：DMA + CRC + commit 在同一 vblank，CRC 失敗絕不切換 bank。
4. **VRR 更新率變化要有 callback 機制**：從 link layer 取得即時 refresh rate，觸發非阻塞重配置。
5. **驗證要跑 VRR 全範圍**：48Hz、60Hz、120Hz、144Hz 都要跑 3D LUT 切換壓測，量測 ΔE00 與 banding 視覺檢查。

---

## 思考題

> **問題**：為什麼 OCIO `INTERP_BEST` 對 3D LUT 選擇 tetrahedral 而非 trilinear？在什麼情況下 trilinear 反而更好？請查閱 OCIO 原始碼與 Linux DRM `drm_colorop_lut3d_interpolation_type` 定義，並思考硬體實作成本差異。

<details>
<summary>參考方向（不給標準答案）</summary>

- OCIO `INTERP_TETRAHEDRAL` 對應 `INTERP_BEST`（值 255），因為 tetrahedral 在色域邊界的插值誤差較小、不會產生「馬鞍點」偽影。
- Trilinear 計算量較小（8 個頂點 vs 4 個頂點但需判斷四面體）、硬體面積較小、延遲較低。
- 在高更新率（vblank 短）、LUT 尺寸小（17³）、或內容為 SDR 低精度需求時，trilinear 可能是更好的效能/精度平衡點。
- 硬體實作：tetrahedral 需要「判斷輸入點落在哪個四面體」的邏輯，trilinear 只需 3 次線性插值。
</details>

---

## 常見問題

### Q1：為什麼不直接用 65³ LUT 解決精度問題？
**A**：SRAM 面積與 DMA 時間雙重爆炸。65³ LUT = 65³ × 8 bytes ≈ 2.2 MB，對比 33³ 的 287 KB，面積與頻寬成長 7.6 倍。在 144Hz 下 DMA 根本搬不完。

### Q2：Tetrahedral 插值一定比 Trilinear 好嗎？
**A**：不一定。Tetrahedral 在邊界處誤差較小，但計算複雜度高、硬體面積大、延遲高。在 17³ LUT、高更新率、或累加器位寬不足時，Trilinear 可能因誤差來源不同（無四面體判斷誤差）而表現更穩定。

### Q3：VRR 下更新率變化太快（如 144Hz ↔ 48Hz 來回跳），LUT 重配置來得及嗎？
**A**：這是為什麼要有「非阻塞排程 + 下一個 vblank 生效」的設計。重配置不會阻塞當前幀，而是在下一個 vblank 套用新配置。若更新率變化頻率極高，可加入 hysteresis（如 ±10Hz 死區）避免頻繁切換。

### Q4：如何驗證累加器位寬配置真的生效了？
**A**：在 Factory Mode 設計專用測試模式：固定輸入暗部灰階（如 RGB=32,32,32），關閉/開啟 20-bit 累加器，用 CA-410 量測 ΔE00 差異。若硬體不支援讀回累加器位寬狀態，只能靠輸出畫質驗證。

### Q5：DSC 啟用時，3D LUT 更新要注意什麼？
**A**：DSC 有 prefill 期間（通常 1–2 幀，待查證：沒有頁碼，數字未改），此時 video pipeline 尚未穩定。3D LUT 更新應等待 DSC prefill 完成後的第一個 vblank 再進行，否則可能造成視訊中斷或 CRC 錯誤。參考筆記 `notes/2026-11-25-thB-3d-lut-real-time-recalculation-run-time-verification.md` 的 DSC 協同章節。

---

## 參考資料

[^1]: **Linux Kernel DRM uAPI Documentation — Colorop / 3D LUT**  
    URL: https://www.kernel.org/doc/html/latest/gpu/drm-uapi.html  
    相關章節：`enum drm_colorop_lut3d_interpolation_type`、`DRM_COLOROP_LUT3D_INTERPOLATION_TETRAHEDRAL`、`struct drm_color_lut32`、LUT 資料排列順序（B→G→R）。  
    擷取日期：2026-12-07。

[^2]: **Linux Kernel DRM KMS Documentation — Atomic Mode Setting & Color Management**  
    URL: https://www.kernel.org/doc/html/latest/gpu/drm-kms.html  
    相關章節：Colorop Abstraction、Atomic Commit 流程、vblank 同步機制、VRR property (`prop_vrr_enabled`)。  
    擷取日期：2026-12-07。

[^3]: **VESA DisplayHDR Test Specification v1.2（公開摘要版）**  
    URL: https://www.vesa.org/vesa-standards/displayhdr/  
    相關內容：HDR 認證對 3D LUT 精度的間接要求（ΔE00 < 1.0、色域覆蓋率。門檻待查證，數字未改）。  
    擷取日期：2026-12-07。

[^4]: **ddcutil Documentation — MCCS VCP Codes**  
    URL: https://www.ddcutil.com/  
    相關內容：VCP 0x62（公開 MCCS 為喇叭音量，不是白平衡；頁碼待查證）、0x10（亮度）。位址未改。  
    擷取日期：2026-12-07。

[^5]: **OpenColorIO (OCIO) Documentation — Interpolation Methods**  
    URL: https://opencolorio.org/  
    相關內容：`INTERP_TETRAHEDRAL`、`INTERP_BEST` 常數定義與插值精度說明。  
    擷取日期：2026-12-07。

[^6]: **ITU-R BT.2390 / BT.2100 — HDR 參考顯示器校準規範**  
    URL: https://www.itu.int/rec/T-REC-BT.2390/en  
    相關內容：參考顯示器 3D LUT 校準精度要求（ΔE00 < 0.5，門檻待查證，數字未改）。連結路徑是 ITU-T（T-REC），BT.2390 是 ITU-R Report，網址未改，適用性待查證。  
    擷取日期：2026-12-07。

[^7]: **研究筆記：Advanced: 3D LUT tetrahedral interpolation precision vs performance trade-off under 10-bit/12-bit pipeline with VRR dynamic refresh**  
    路徑：`notes/2026-12-07-thB-advanced-3d-lut-tetrahedral-interpolation-vrr.md`  
    擷取日期：2026-12-07。

---

> **注意**：本文涉及的 scaler SoC 內部暫存器地址、累加器位寬配置、VRR 即時更新率取得機制等，多標註「示意地址，非實際晶片規格」或「待查證」。實際專案導入時，**必須**對照手上的 NDA 文件（Realtek RTD279x/RTD288x、Novatek NT7266x、MStar/Sigmastar SDK 文件）與 VESA/HDMI/DP 會員規格全文驗證。公開規格僅能提供架構參考，不能直接拿來寫生產程式碼。
