---
title: "輸入偵測怎麼判斷 mode？量 H/V 頻率、比對 timing table 的新手指南"
date: 2026-11-19
tags: [mode detect, timing, DMT, CTA-861, VGA, HDMI, out of range]
level: beginner
prerequisites: ["Scaler 是什麼：從輸入到面板的八級資料流方塊圖", "時序基礎：一條掃描線拆成 active、blanking、sync"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: foundations
sources_checked: 2026-11-19
blueprint_id: "1-4"
---

## 前置知識

顯示器的每一幀畫面，底層是一條條水平掃描線組成的時序（timing）。一條掃描線分成「有效像素（active）」與「消隱（blanking）」兩段。Pixel clock（像素時脈）就是每秒送出幾個像素的頻率，公式是：

> Pixel clock (Hz) = H_TOTAL × V_TOTAL × refresh_rate

其中 H_TOTAL = H_ACTIVE + H_BLANKING，V_TOTAL = V_ACTIVE + V_BLANKING。[^1]

從 pixel clock 可以推導出兩個 mode detect 最常用的量：

- **H 頻率（水平頻率）** = pixel clock / H_TOTAL，單位 kHz，代表每秒送幾條掃描線。
- **V 頻率（垂直頻率，即 refresh rate）** = H 頻率 / V_TOTAL，單位 Hz，代表每秒送幾幀。

VESA DMT（Display Monitor Timing）定義了數十種標準 timing，每一個都有固定的 pixel format、refresh rate、H 頻率、pixel clock 與 sync 極性。[^2] CTA-861 則以 VIC（Video Identification Code）定義 CE/IT timing，附 H_TOTAL、V_TOTAL、pixel clock。[^3] Monitor 的 scaler 在收到 source 訊號時，必須量測 H/V 頻率，再與這些 table 比對，才能知道「source 送的是哪一種 mode」。

## 技術核心

### Mode detect 流程

```mermaid
%% 圖：Mode detect 流程
flowchart TD
    A[Sync 偵測 separate/composite/sync-on-green] --> B[量測 H 週期與 V 週期]
    B --> C[計算 H 頻率與 V 頻率]
    C --> D[量測 sync 極性]
    D --> E[比對 timing table DMT/CTA/CVT]
    E -->|命中| F[載入 mode 參數]
    E -->|未命中| G[Out of Range / No Signal]
```

### Timing table 比對的 key

比對時不能只用 H 頻率。VESA DMT 以 (pixel format, refresh rate) 為主鍵，並附 H 頻率、pixel clock、sync 極性；CTA-861 以 VIC 為主鍵。[^2][^3] 實務上至少要比對五項：

| 項目 | 說明 | 範例（DMT 0x52） |
|------|------|------------------|
| H 頻率 | 水平掃描頻率 | 67.5 kHz |
| V 頻率 | 垂直更新率 | 60 Hz |
| H_ACTIVE | 水平有效像素 | 1920 |
| V_ACTIVE | 垂直有效行數 | 1080 |
| Sync 極性 | H/V sync 極性 | H+ / V- |

### 常見 timing 範例

| Timing | H 頻率 | V 頻率 | Pixel clock | DMT ID |
|--------|--------|--------|-------------|--------|
| 1920×1080@60 | 67.5 kHz | 60 Hz | 148.5 MHz | 0x52 |
| 1280×1024@60 | 64.0 kHz | 60 Hz | 108.0 MHz | 0x23 |
| 1280×1024@75 | 80.0 kHz | 75 Hz | 135.0 MHz | 0x24 |
| 1024×768@60 | 48.4 kHz | 60 Hz | 65.0 MHz | 0x10 |
| 1024×768@75 | 60.0 kHz | 75 Hz | 78.75 MHz | 0x12 |
| 1280×720@60 | 45.0 kHz | 60 Hz | 74.25 MHz | 0x55 |
| 3840×2160@60 | 135.0 kHz | 60 Hz | 594.0 MHz | CTA VIC 97 |

數值來自 VESA DMT 1.0 Rev 13 Table 1-1 與 CTA-861-G Table 1。[^2][^3]

### Out of range 的判定

當量測到的 H/V 頻率、pixel clock 或 sync 類型不在 scaler 支援範圍內，monitor 進入 out-of-range 狀態。常見條件（業界慣例，需以自家 panel spec 與 scaler SDK 為準）：

1. H 頻率超出 scaler 支援範圍。
2. V 頻率超出 panel 支援範圍。
3. Pixel clock 超過 port 頻寬（例如 HDMI 2.0 的 18 Gbps 上限）。
4. Sync 極性或 sync 類型（composite、sync-on-green）不支援。
5. Interlace 訊號但 scaler 不支援 interlace。
6. H_ACTIVE / V_ACTIVE 超過 panel 解析度。

### 示意程式碼

```c
/* 示意地址，非實際晶片規格 */
#define SCALER_REG_H_PERIOD_L   0x10
#define SCALER_REG_V_PERIOD_L   0x12
#define SCALER_REG_SYNC_STATUS  0x14  /* bit0=H, bit1=V, bit2=H pol, bit3=V pol */

#define H_FREQ_TOL_PCT  1  /* 容差百分比，待實測標定 */
#define V_FREQ_TOL_PCT  1

typedef struct {
    uint16_t h_active, v_active;
    uint32_t pixel_clock_khz, h_freq_hz, v_freq_hz;
    int8_t hsync_pol, vsync_pol;
} timing_entry_t;

static const timing_entry_t TIMING_TABLE[] = {
    { 1920, 1080, 148500, 67500, 60000, +1, -1 },
    { 1280, 1024, 108000, 64000, 60000, +1, +1 },
    { 1280, 1024, 135000, 80000, 75000, +1, +1 },
};

static int mode_detect_measure(uint32_t *h_freq, uint32_t *v_freq,
                               int8_t *h_pol, int8_t *v_pol)
{
    uint16_t h_period, v_period;
    uint8_t status = Scaler_Read_Register_Byte(SCALER_REG_SYNC_STATUS);
    if (!(status & 0x03)) return -1;  /* 無 H 或 V sync */
    *h_pol = (status & 0x04) ? +1 : -1;
    *v_pol = (status & 0x08) ? +1 : -1;
    h_period = Scaler_Read_Register_Word(SCALER_REG_H_PERIOD_L);
    v_period = Scaler_Read_Register_Word(SCALER_REG_V_PERIOD_L);
    if (h_period == 0 || v_period == 0) return -1;
    *h_freq = SCALER_REF_CLK_HZ / h_period;   /* 示意常數，待查證 */
    *v_freq = SCALER_REF_CLK_HZ / (h_period * v_period);  /* 示意 */
    return 0;
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某機種具備 HDMI、DisplayPort、VGA 三組輸入。DVT 階段 QA 回報：同一台 source 送出 1920×1080@60，HDMI 輸入畫面正常，但 VGA 輸入被判定為「Out of Range」；另外 1280×1024@75 的 source 接上後，monitor 卻套用 1280×1024@60 的 timing，畫面左右被裁切。客退（RMA）樣品送回後發現：mode detect 只用水平頻率做單一 key 查表，且量測容差設為 ±5%，把 1280×1024@75 的 80.0 kHz 與 1280×1024@60 的 64.0 kHz 誤判（待查證：前後敘述不一致）；VGA 路徑的 V 頻率量測因 sync-on-green 極性未處理而得到 0，直接被 out-of-range 拒絕。修正為「H 頻率 + V 頻率 + sync 極性」三項比對，並在 VGA 路徑先判斷 sync 類型，問題解決。

## 新人避坑指南

1. **不要只用 H 頻率查表**：1280×1024@60（64.0 kHz）與 @75（80.0 kHz）差距大（待查證：前後敘述不一致），但 1024×768@60（48.4 kHz）與某些 CVT timing 可能接近。至少要比對 H 頻率、V 頻率、sync 極性三項。
2. **容差不要設太寬**：±5% 會把不同 mode 合併。建議 ±1% 以內，並在 DVT 階段用多台 source 驗證。
3. **VGA 路徑先判 sync 類型**：sync-on-green 的極性處理必須在 mode detect 之前完成，否則 V 頻率量測會得到 0。
4. **Out-of-range 訊息要明確**：OSD 應顯示「Out of Range」而非黑畫面，方便使用者與客服判斷。
5. **命中 table 後做 sanity check**：載入的 timing 參數必須與 source 送出的一致，避免 table 資料錯誤導致畫面異常。

## 思考題

如果一個 source 送出 2560×1440@60（CVT-RB），但 monitor 的 timing table 只有 DMT 標準 timing，mode detect 會得到什麼結果？要查哪份規格才能確認 2560×1440@60 的 H 頻率與 pixel clock？

<details>
<summary>提示</summary>
2560×1440@60 不在 VESA DMT 1.0 Rev 13 的標準 table 中，但 CVT 可以產生。需查 VESA CVT 2.1 規格或 Linux kernel drm_cvt_mode() 的實作，計算 H 頻率與 pixel clock。mode detect 未命中 DMT table 時，若 scaler 支援 CVT 公式產生 timing，可動態產生；否則進入 out-of-range。
</details>

## 常見問題

### Mode detect 和 EDID 有什麼關係？

EDID 宣告 monitor 支援的 timing（DTD、Standard Timing、CVT 3-byte code），source 依 EDID 選擇 timing 送出。Mode detect 是 monitor 端量測 source 實際送出的 timing，兩者應一致。若 EDID 宣告與 mode detect 結果不符，可能是 EDID 錯誤或 source 未依 EDID 選擇。

### 為什麼 HDMI 輸入正常但 VGA 輸入 out of range？

HDMI 為數位訊號，timing 由 source 端的 TMDS clock 決定，monitor 端可直接量測。VGA 為類比訊號，sync 類型多樣（separate/composite/sync-on-green），mode detect 必須先判斷 sync 類型。若 sync-on-green 極性未處理，V 頻率量測會失敗。

### 容差百分比應該設多少？

公開規格未定義。建議以 ±1% 為起點，在 DVT 階段用多台 source（不同品牌、不同 cable 長度）交叉驗證，記錄於機種文件。設太寬會誤判、設太窄會把正常訊號判 out-of-range。

## 參考資料

- VESA DMT 1.0 Rev 13 — https://glenwing.github.io/docs/VESA-DMT-1.13.pdf（非官方鏡像；官方 https://vesa.org/vesa-standards/）— Table 1-1 Summary of Display Monitor Timings。
- CTA-861-G — https://archive.org/stream/CTA-861-G/CTA-861-G_djvu.txt — Table 1 Video Format Timings。
- libdisplay-info dmt.h — https://emersion.pages.freedesktop.org/libdisplay-info/libdisplay-info/dmt.h.html — `di_dmt_timing` 結構。
- Linux kernel DRM KMS documentation — https://www.kernel.org/doc/html/latest/gpu/drm-kms.html — mode validation 概念。
- VESA CVT 2.1 — https://app.box.com/s/vcocw3z73ta09txiskj7cnk6289j356b/file/1405504624207 — CVT-RB timing 產生公式。
- ShowTrak Display Timing Reference — https://showtrak.co.uk/tools/video/video-timing-reference — pixel clock / H frequency 公式。

[^1]: ShowTrak Display Timing Reference https://showtrak.co.uk/tools/video/video-timing-reference
[^2]: VESA DMT 1.0 Rev 13, Table 1-1 & Table 2-1 https://glenwing.github.io/docs/VESA-DMT-1.13.pdf
[^3]: CTA-861-G, Table 1 Video Format Timings https://archive.org/stream/CTA-861-G/CTA-861-G_djvu.txt
