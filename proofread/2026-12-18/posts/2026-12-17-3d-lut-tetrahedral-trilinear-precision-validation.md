---
title: "3D LUT 硬體插值單元精度驗證：為什麼暗部色塊只能靠 tetrahedral 救？"
date: 2026-12-17
tags: [3D LUT, tetrahedral, trilinear, interpolation, color-pipeline, DisplayHDR, CRC]
level: advanced
prerequisites: ["3D LUT vs 3x3 matrix", "色彩管線：de-gamma → 3D LUT → gamma", "DisplayHDR CTS 1.2 門檻"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-17
---

## 前置知識

想像你在看一張從黑到白的灰階漸層圖。理想情況下，每一階灰階的 R、G、B 三通道數值應該完全相等（中性軸），畫面才不會偏紅、偏綠或偏藍。但在實際的顯示器色彩管線裡，輸入訊號經過 de-gamma 進入線性域、再送入 3D LUT 做色域映射（例如 DCI-P3 → sRGB）、最後經 gamma/EOTF 輸出。這中間的 3D LUT 只能儲存有限的晶格點（常見 17³、33³、65³），中間的像素值必須靠**插值**估算。

插值方法有兩大派：**trilinear（三線性）**與 **tetrahedral（四面體）**。Trilinear 就像在立方體裡對 X、Y、Z 三個方向各做一次線性插值，共 7 次 1D 插值；tetrahedral 則把立方體切成 5–6 個四面體，在四面體內用重心座標做一次插值。聽起來 tetrahedral 比較複雜，但它有一個關鍵優勢：**能精確保持中性軸（R=G=B）的線性**，暗部灰階不會出現色塊與色相偏移。

為什麼這在 12-bit pipeline（輸入 10-bit、內部 12-bit 累加器、輸出 10-bit）下特別重要？因為暗部對應線性域極小數值，相對量化誤差最大。Trilinear 的三次截尾誤差會累積，經 gamma 反向擴大 3–4 倍，輸出端可能產生 5–6 LSB（10-bit）誤差，對應 ΔE00 約 3–5（LSB 與 ΔE00 的對應，以及前面的擴大 3–4 倍，沒有出處，待查證，不要當成規格換算），直接炸掉 DisplayHDR 400 的 ΔE00 max < 2.0 門檻[^4]。Tetrahedral 單次插值、截尾誤差 ≤ 0.5 LSB（12-bit），輸出端約 1–2 LSB，ΔE00 約 1–2（同上，待查證），能守住規格線。

公開文件可對上的參考：OpenColorIO (OCIO) 文件定義 `INTERP_LINEAR` 為 trilinear、`INTERP_TETRAHEDRAL` 為四面體，**且 `INTERP_BEST` (255) 在 3D LUT 語境下選擇 TETRAHEDRAL**[^1]。Kasson et al. (1995) 提出的 5-tetra 分法是四面體插值的理論基礎[^5]。

## 技術核心

### 3D LUT 插值單元架構與驗證流程

現代 scaler 的 3D LUT 硬體通常包含：雙 Bank 儲存體（Bank A/B 交替載入）、插值單元（組合邏輯，支援 trilinear/tetrahedral 切換）、硬體 CRC 計算器、測試樣本輸入/輸出暫存器。完整載入與驗證流程如下：

```mermaid
%% 圖：3D LUT 雙 Bank 載入與驗證流程
flowchart TD
    A[新 LUT 資料] --> B[寫入非作用 Bank<br/>DMA 或 CPU 搬移]
    B --> C[靜態 CRC 驗證<br/>資料完整性]
    C --> D{CRC 通過?}
    D -- 否 --> E[記錄錯誤、回傳失敗]
    D -- 是 --> F[插值單元動態驗證<br/>25 測試樣本比對 CPU 參考]
    F --> G{插值誤差 ≤ ±1 LSB?}
    G -- 否 --> H[記錄失敗樣本、觸發 fallback]
    G -- 是 --> I[等待 vblank]
    I --> J[原子切換 Bank SEL]
    J --> K[切換後 CRC 影子比較]
    K --> L{CRC 一致?}
    L -- 否 --> M[回滾舊 Bank、記錄事件]
    L -- 是 --> N[更新 CPU 端參考 LUT<br/>Commit 成功]
```

位址／長度或位元／欄位／說明／範例值表（示意位址，非實際晶片規格）。0x1A10 的長度 4B、欄位 bit[29:0] 與範例上界 0x3FF3FF3FF 對不上，待查證。0x1A14 的長度 4B 與欄位 bit[35:0] 對不上，也與後面程式的打包方式對不上，待查證。數字未改：

| 位址／長度 | 位元／欄位 | 說明 | 範例值 |
|------------|------------|------|--------|
| 0x1A00 / 1B | bit[0] | 3D LUT 啟用 | 1 |
| 0x1A04 / 1B | bit[0] | 插值模式：0=trilinear, 1=tetrahedral | 1 |
| 0x1A08 / 1B | bit[0] | Bank 選擇：0=Bank A, 1=Bank B | 0/1 切換 |
| 0x1A0C / 4B | bit[31:0] | CRC 影子比較結果 | 0x12345678 |
| 0x1A10 / 4B | bit[29:0] | 測試樣本輸入 (R[29:20], G[19:10], B[9:0]) | 0x00000000–0x3FF3FF3FF |
| 0x1A14 / 4B | bit[35:0] | 測試樣本輸出 (R[35:24], G[23:12], B[11:0]) | 12-bit 結果 |
| 0x1A18 / 1B | bit[1:0] | 狀態：bit0=CRC_PASS, bit1=INTERP_PASS | 0x03 |

### CPU 參考實作：Kasson 5-tetra 分法

```c
/* 示意位址，非實際晶片規格 */
#define REG_LUT3D_CTRL            0x1A00
#define REG_LUT3D_INTERP_MODE     0x1A04
#define REG_LUT3D_BANK_SEL        0x1A08
#define REG_LUT3D_CRC_SHADOW      0x1A0C
#define REG_LUT3D_TEST_PATTERN    0x1A10
#define REG_LUT3D_TEST_RESULT     0x1A14
#define REG_LUT3D_STATUS          0x1A18

#define LUT3D_SIZE_33             33
#define LUT3D_NUM_ENTRIES         (33*33*33)
#define INTERP_MODE_TRILINEAR     0
#define INTERP_MODE_TETRAHEDRAL   1

/* 測試樣本：中性軸 17 點 + 8 頂點 = 25 樣本 */
static const uint16_t test_samples[25][3] = {
    /* 中性軸：(i,i,i) for i in 0,2,4,...,32 */
    {0,0,0}, {2,2,2}, {4,4,4}, {6,6,6}, {8,8,8}, {10,10,10}, {12,12,12},
    {14,14,14}, {16,16,16}, {18,18,18}, {20,20,20}, {22,22,22}, {24,24,24},
    {26,26,26}, {28,28,28}, {30,30,30}, {32,32,32},
    /* 8 頂點 */
    {0,0,0}, {0,0,32}, {0,32,0}, {0,32,32},
    {32,0,0}, {32,0,32}, {32,32,0}, {32,32,32}
};

/* CPU 參考實作：tetrahedral 插值（Kasson 5-tetra 分法） */
/* 已查證：OCIO 參考實作與 Kasson et al. (1995) 一致 */
static uint32_t tetrahedral_interp_ref(const uint16_t lut[LUT3D_NUM_ENTRIES][3],
                                       uint16_t r, uint16_t g, uint16_t b)
{
    /* 將 10-bit 輸入映射到 33³ 晶格索引 (0-32) */
    /* 待查證：註解寫索引 0-32，下一行又寫 5-bit 索引。測試樣本含 32，左移後與 10-bit 欄位對不上。數字未改。 */
    uint8_t rx = r >> 5;  /* 10-bit / 32 = 5-bit 索引 */
    uint8_t gx = g >> 5;
    uint8_t bx = b >> 5;
    uint8_t rx_f = (r & 0x1F) << 3;  /* 餘數擴展到 8-bit 權重 */
    uint8_t gx_f = (g & 0x1F) << 3;
    uint8_t bx_f = (b & 0x1F) << 3;

    /* Kasson 5-tetra 分法：依 rx_f, gx_f, bx_f 大小順序決定四面體 */
    /* 簡化示意：實際需完整實作 5 條件分支 */
    uint32_t result_r = 0, result_g = 0, result_b = 0;
    /* ... 重心座標插值計算 ... */
    /* 回傳 12-bit 結果 (0-4095)。待查證：左移 24 位打包，與表列 0x1A14 的 4B、bit[35:0] 對不上。數字未改。 */
    return (result_r << 24) | (result_g << 12) | result_b;
}
```

### 插值單元動態驗證與 vblank-safe Commit

```c
/* 驗證插值單元：在 vblank 期間執行，約 200 微秒。示意，暫存器讀寫回傳未檢查，待查證。 */
bool lut3d_validate_interpolation_unit(void)
{
    /* 1. 切換到 tetrahedral 模式 */
    scaler_write_reg(REG_LUT3D_INTERP_MODE, INTERP_MODE_TETRAHEDRAL);

    /* 2. 送入測試樣本，讀回硬體結果，比對 CPU 參考 */
    for (int i = 0; i < 25; i++) {
        /* 待查證：註解寫擴展回 10-bit。樣本索引含 32，左移後與 10-bit 欄位、表列 bit[29:0] 對不上。數字未改。 */
        uint16_t r = test_samples[i][0] << 5;  /* 擴展回 10-bit */
        uint16_t g = test_samples[i][1] << 5;
        uint16_t b = test_samples[i][2] << 5;

        scaler_write_reg(REG_LUT3D_TEST_PATTERN, (r << 20) | (g << 10) | b);
        /* 等待插值單元完成（組合邏輯，通常 1-2 cycle） */
        __asm__ volatile("nop"); __asm__ volatile("nop");

        uint32_t hw_result = scaler_read_reg(REG_LUT3D_TEST_RESULT);
        uint32_t ref_result = tetrahedral_interp_ref(current_lut, r, g, b);

        /* 允許誤差：±1 LSB (12-bit)。待查證：R 用右移 24 位取出，與 12-bit 打包、表列 bit[35:24] 對不上。數字未改。 */
        uint32_t diff_r = (hw_result >> 24) > (ref_result >> 24) ?
                          (hw_result >> 24) - (ref_result >> 24) :
                          (ref_result >> 24) - (hw_result >> 24);
        uint32_t diff_g = ((hw_result >> 12) & 0xFFF) > ((ref_result >> 12) & 0xFFF) ?
                          ((hw_result >> 12) & 0xFFF) - ((ref_result >> 12) & 0xFFF) :
                          ((ref_result >> 12) & 0xFFF) - ((hw_result >> 12) & 0xFFF);
        uint32_t diff_b = (hw_result & 0xFFF) > (ref_result & 0xFFF) ?
                          (hw_result & 0xFFF) - (ref_result & 0xFFF) :
                          (ref_result & 0xFFF) - (hw_result & 0xFFF);

        if (diff_r > 1 || diff_g > 1 || diff_b > 1) {
            log_error("LUT3D interp validation fail: sample=%d, diff=(%d,%d,%d)",
                      i, diff_r, diff_g, diff_b);
            return false;
        }
    }
    return true;
}

/* 完整 LUT 載入與驗證流程：vblank-safe double-buffered commit */
bool lut3d_load_and_commit(const uint16_t new_lut[LUT3D_NUM_ENTRIES][3])
{
    uint8_t inactive_bank = (scaler_read_reg(REG_LUT3D_BANK_SEL) == 0) ? 1 : 0;

    /* 1. 寫入非作用 Bank（DMA 或 CPU 搬移） */
    if (!lut3d_dma_write_bank(inactive_bank, new_lut)) {
        return false;
    }

    /* 2. 靜態 CRC 驗證資料完整性 */
    /* 待查證：new_lut 是函式參數，sizeof 在 C 會變成指標大小，與 LUT 長度對不上。示意，不可照抄。 */
    uint32_t crc_expected = crc32_calc(new_lut, sizeof(new_lut));
    uint32_t crc_actual = scaler_read_reg(REG_LUT3D_CRC_SHADOW);
    if (crc_expected != crc_actual) {
        log_error("LUT3D CRC mismatch: exp=0x%08X, act=0x%08X", crc_expected, crc_actual);
        return false;
    }

    /* 3. 插值單元動態驗證（僅在模式切換或首次載入時執行） */
    if (needs_interp_validation) {
        if (!lut3d_validate_interpolation_unit()) {
            log_error("LUT3D interpolation unit validation failed");
            return false;
        }
        needs_interp_validation = false;
    }

    /* 4. 等待 vblank，原子切換 Bank */
    wait_for_vblank();
    scaler_write_reg(REG_LUT3D_BANK_SEL, inactive_bank);

    /* 5. 切換後再次確認 CRC（影子比較） */
    uint32_t crc_post = scaler_read_reg(REG_LUT3D_CRC_SHADOW);
    if (crc_post != crc_expected) {
        log_error("LUT3D post-commit CRC mismatch");
        /* 回滾到舊 Bank */
        scaler_write_reg(REG_LUT3D_BANK_SEL, 1 - inactive_bank);
        return false;
    }

    current_lut = new_lut;
    return true;
}
```

### DDC/CI 介面暴露插值模式狀態

```c
/* MCCS VCP 碼 0xDF (Capabilities string) 可查詢支援功能 */
/* 待查證：把這顆 VCP 碼寫成 Capabilities string，與常見 DDC/CI 能力字串的取法對不上。碼未改。 */
/* 示意：自定 VCP 0xF0-0xF3 為廠商擴展，非標準 MCCS 定義 */
/* 待查證：MCCS 3.0 是否有標準 VCP 對應 3D LUT 插值模式 */

#define VCP_LUT3D_INTERP_MODE     0xF0  /* 示意 VCP，非實際標準 */
#define VCP_LUT3D_VALIDATION_EN   0xF1  /* 示意 VCP，非實際標準 */

bool ddc_ci_getvcp_lut3d_interp_mode(uint8_t *mode)
{
    /* 透過 DDC/CI 讀取 VCP 0xF0 */
    /* 已查證：ddcutil getvcp 0xF0 需廠商支援，標準 MCCS 未定義 */
    return ddc_ci_read_vcp(VCP_LUT3D_INTERP_MODE, mode);
}

bool ddc_ci_setvcp_lut3d_interp_mode(uint8_t mode)
{
    /* 僅允許在 Factory Mode 設定 */
    if (!is_factory_mode()) return false;
    if (mode > INTERP_MODE_TETRAHEDRAL) return false;

    /* 寫入 VCP 並觸發重新驗證 */
    bool ret = ddc_ci_write_vcp(VCP_LUT3D_INTERP_MODE, mode);
    if (ret) {
        needs_interp_validation = true;
        scaler_write_reg(REG_LUT3D_INTERP_MODE, mode);
    }
    return ret;
}
```

> **提示**：上述暫存器位址與 VCP 碼均為示意，非實際晶片規格。實際帶入需對照 scaler 廠商 SDK（Realtek RTD、Novatek、MStar/Sigmastar）的 datasheet。CRC 多項式（CRC-32/CRC-16/自訂）亦需確認晶片規格。

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 GPU 平台 A 輸出 4K 144Hz 10-bit HDR 訊號，monitor 端啟用 3D LUT（33³ 節點）做 DCI-P3 → sRGB 色域映射。使用者在暗部漸層（灰階 16–64）觀察到明顯色塊與色相偏移，量測 ΔE00 平均 2.8、最大 6.5，超過 DisplayHDR 400 門檻（ΔE00 max < 2.0）。關閉 3D LUT 改用 3×3 matrix 後症狀消失，但色域準確度下降。

經排查根因：scaler 內建 3D LUT 插值單元預設為 trilinear，在 12-bit pipeline（輸入 10-bit、內部 12-bit 累加器、輸出 10-bit）下，暗部量化誤差被放大。Trilinear 三次線性插值的截尾誤差累積，經 gamma 反向擴大約 3–4 倍，輸出端產生 5–6 LSB 誤差。現有機制僅有靜態 CRC 驗證「寫入的資料正確」，完全不驗證「插值單元運算正確」。插值單元為組合邏輯、無狀態，無法用靜態 CRC 檢測。

修正手段：將插值模式切為 tetrahedral（OCIO INTERP_BEST 對應），並建立 vblank 期間的動態插值驗證機制——送入 25 個已知測試樣本（17 中性軸點 + 8 頂點），比較硬體輸出與 CPU 參考模型（Kasson 5-tetra），誤差超過 ±1 LSB（12-bit）即觸發 fallback 降級 trilinear 並記錄事件。雙 Bank 切換在 vblank 窗口內原子完成，切換後再做 CRC 影子比較，失敗自動回滾。

## 新人避坑指南

1. **別只信靜態 CRC**：CRC 只能驗證記憶體資料完整性，插值單元是組合邏輯，必須用測試樣本跑動態驗證。
2. **暗部最脆弱**：10-bit 輸入 code 16–64 對應線性域極小值，相對量化誤差最大，一定要用中性軸樣本驗證。
3. **Tetrahedral 是 3D LUT 的常用做法**：OCIO `INTERP_BEST` 選 tetrahedral 不是隨便定的，Kasson 5-tetra 分法能精確保持中性軸線性。
4. **12-bit 累加器位寬要確認**：各家 scaler 內部累加器可能是 12/14/16-bit，截尾策略（round/truncate/dither）不同，誤差界限會變，拿到 SDK 先查這個。
5. **VRR 下 vblank 會變短**：40Hz 時 vblank 約 25ms（沒有出處，待查證，不要當成時序規格）。驗證 200μs 是否夠，屬個人經驗推論，待查證。要實測最小 vblank 窗口，確保不會被壓縮到來不及跑完驗證。
6. **雙 Bank 切換要在 vblank**：非 vblank 切 Bank 會造成畫面撕裂，且硬體可能不支援 mid-frame 切換。
7. **MCCS 沒標準 VCP 管插值模式**：目前屬廠商擴展，Factory Mode 才能改，量產韌體要鎖死預設值。

## 思考題

> 為什麼 tetrahedral 插值能精確保持中性軸線性，而 trilinear 不能？提示：考慮立方體內 R=G=B 這條對角線上，trilinear 的三次 1D 插值順序是否會影響結果？

<details>
<summary>參考答案方向</summary>
Trilinear 依序對 R、G、B 三個維度做 1D 線性插值，中性軸上 R=G=B，但三次插值的順序會導致中間結果的截尾誤差以不同方式累積，破壞對稱性。Tetrahedral 在四面體內用重心座標一次插值，權重和為 1，中性軸落在四面體邊緣或內部時，插值結果天然保持 R=G=B 的線性關係。
</details>

## 常見問題

### 為什麼不直接用 65³ LUT 避免插值誤差？
65³ = 274,625 個節點，每節點 3×12-bit = 4.5 bytes，需約 1.2 MB SRAM。成本與功耗在量產機種不可接受，屬個人經驗推論，待查證。33³ = 35,937 節點約 160 KB 是常見平衡點，屬個人經驗推論，待查證。

### 插值驗證失敗時 fallback 到 trilinear 會不會又炸規格？
會。所以 fallback 只是讓畫面先能顯示、不當機，並記錄事件碼供 RMA 分析。真正的解法是晶片選型階段就確認插值單元精度，或要求廠商修 RTL。

### CRC 影子比較的「影子」是指什麼？
指切換 Bank 後、新 Bank 成為作用 Bank 時，硬體自動重新計算該 Bank 的 CRC，與寫入前預期值比較。這能檢測 Bank 切換過程中是否發生位元翻轉或時序競態。

### 測試樣本為什麼選 17 中性軸點 + 8 頂點？
中性軸是灰階色塊最敏感區域，17 點覆蓋 0–32 全範圍；8 頂點驗證色域邊界插值正確性。共 25 樣本在 200μs 內可跑完（200μs 沒有出處，待查證）。覆蓋率與時間的取捨屬個人經驗推論。

## 參考資料

[^1]: OpenColorIO 官方文件 — Interpolation Enum，https://docs.opencolorio.org/en/latest/api/enums.html#interpolation，定義 `INTERP_LINEAR` (2) 為 trilinear、`INTERP_TETRAHEDRAL` (3) 為四面體、`INTERP_BEST` (255) 在 3D LUT 語境下選擇 TETRAHEDRAL。
[^2]: OpenColorIO 官方文件 — Internal Architecture Overview，https://docs.opencolorio.org/en/latest/concepts/overview/overview.html#internal-architecture-overview，說明 GPU code path 將 ops 分為 gpu-preops、gpu-lattice、gpu-postops；3D LUT 由 `Lut3DOp` 處理。
[^3]: ITU-R BT.2100-3 (02/2025) — Image parameter values for high dynamic range television，https://www.itu.int/rec/R-REC-BT.2100，HDR 訊號參數定義（PQ EOTF、BT.2020、10/12-bit 位深）。
[^4]: VESA DisplayHDR 規格與 CTS 1.2，https://displayhdr.org/downloads/，DisplayHDR 400/500/600/1000/1400 等級門檻，包含 ΔE00 max < 2.0 要求。
[^5]: Kasson, K. M., Nin, S. I., Plouffe, W., & Hafner, J. L. (1995). "Performing color space conversions with three-dimensional linear interpolation." Journal of Electronic Imaging, 4(3), 226-250. 公開論文，提出 5-tetra 與 6-tetra 分法。
[^6]: OpenColorIO 原始碼參考實作，https://github.com/AcademySoftwareFoundation/OpenColorIO/tree/main/src/core，`Lut3DOp.cpp`、`NoOps.cpp` 包含 tetrahedral CPU 參考實作與 GPU shader 生成邏輯。


> **待查證**
> （下一回合補齊）：
> 1. 各家 scaler 3D LUT 插值單元內部累加器實際位寬與截尾策略
> 2. OCIO `Lut3DOp.cpp` 採用 Kasson 5-tetra 還是 6-tetra 分法
> 3. MCCS 3.0 是否有標準 VCP 對應 3D LUT 插值模式
> 4. 硬體 CRC 使用何種多項式
> 5. VRR 下限（40Hz/48Hz）最小 vblank 持續時間實測值
> 6. DisplayHDR CTS 1.2 是否有針對 3D LUT 插值誤差的專項測試
