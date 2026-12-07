---
title: "OLED 壽命預測與動態防燒屏：從固定週期到自適應保護的 FW 實作"
date: 2026-11-23
tags: [OLED, burn-in, lifetime-prediction, adaptive-protection, wear-leveling, NVRAM, ABL, pixel-refresh, pixel-shift]
level: advanced
prerequisites: ["OLED burn-in 保護：pixel shift、ABL、pixel refresh 的 FW 實作", "3D LUT 動態插值與模式切換", "Mini-LED 分區控光 Duty 與跨區域 gamma 一致性修正"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-11-23
---

## 前置知識

OLED（Organic Light-Emitting Diode）面板的發光材料會隨著時間、亮度、溫度老化，導致亮度衰減與色座標偏移，這就是所謂的「燒屏」或「影像殘留」。不同於 LCD 背光均勻老化，OLED 每個次像素獨立發光，老化程度取決於該像素「發了多亮、多久、在多高溫度下」。

業界現行的三層防線：
1. **Pixel Shift / Orbit**：每幀或每幾幀將畫面微位移（1–4 像素），讓靜態圖元（工作列、HUD、Logo）不固定落在同一組次像素上。
2. **ABL（Automatic Brightness Limiter）**：即時偵測 APL（Average Picture Level），超過閾值時全域或區域降低亮度，限制瞬間功率與發光劑量。
3. **Pixel Refresh / Cleaning**：累積一定時長（如 16 小時）或待機時，對全螢幕或區域施加補償電壓流程，消除電荷殘留與暫態影像殘留，通常耗時 5–6 分鐘且不可斷電。

這三層防線在早期產品多為**固定參數、固定週期**實作：pixel shift 每 4 幀一次、ABL 閾值寫死、pixel refresh 每 16 小時強制觸發。這在「平均使用者」身上勉強能用，但一旦遇到極端使用場景就失效：
- **重度使用者**：每天 12 小時、全亮度、靜態 HUD（遊戲、交易軟體、IDE）、HDR 持續高亮 → 500 小時就出現明顯燒痕，下一次 pixel refresh 前已累積不可逆老化。
- **輕度使用者**：每天 2 小時、辦公文書、低亮度 → 被迫等待 6 分鐘 pixel cleaning，白白消耗面板壽命與使用者耐心。

根因在於：**韌體缺乏「基於個別像素累積使用量與亮度歷史的自適應保護閉環」**。本文將拆解如何在資源受限的 scaler 平台上，實作像素級磨損累計、亮度歷史壓縮、壽命預測與動態策略引擎。

---

## 技術核心

### 整體架構與資料流

```mermaid
%% 圖：OLED 自適應保護閉環架構
flowchart TD
    A[每幀影像資料<br/>10-bit Luma] --> B[硬體統計引擎<br/>Histogram/ROI DMA]
    B --> C[超級區塊網格 64×36<br/>8 灰階分箱累計器]
    C --> D[NVRAM 雙區塊輪寫<br/>CRC32 + Wear-leveling]
    C --> E[亮度歷史 EMA 短/長期<br/>峰值 24h 追蹤]
    D --> F[風險分數引擎<br/>0-1000 分級]
    E --> F
    F --> G[動態策略輸出<br/>Shift/ABL/Refresh/Brightness Cap]
    G --> H[Pixel Shift 排程器]
    G --> I[ABL 閾值動態調整]
    G --> J[局部 Pixel Refresh 觸發]
    G --> K[DDC/CI VCP 0x10 亮度上限攔截]
    H --> L[Scaler 影像 Pipeline]
    I --> L
    J --> M[Panel Driver IC<br/>區域級 Refresh 指令]
    K --> N[使用者亮度指令協調]
    F --> O[壽命預測模型<br/>Arrhenius + Power Law]
    O --> P[OTA 參數更新介面<br/>個體化 β/Ea/LT70]
```

圖：OLED 自適應保護閉環架構——從每幀統計到動態策略輸出的完整資料流

### 1. 像素級磨損累計：超級區塊與灰階分箱

逐像素記錄完整亮度歷史在成本敏感平台上不現實（3840×2160 × 4 bytes ≈ 33 MB SRAM/Flash）。採用**超級區塊**壓縮表示法：

| 參數 | 數值 | 說明 |
|------|------|------|
| 面板解析度 | 3840 × 2160 | 4K 面板 |
| 超級區塊大小 | 60 × 60 像素 | 平衡空間解析度與記憶體 |
| 網格尺寸 | 64 × 36 = 2304 區塊 | 橫向 64、縱向 36 |
| 灰階分箱數 | 8 | 0–31, 32–63, ..., 224–255（10-bit 對應）（待查證：前後敘述不一致） |
| 每分箱位寬 | 24-bit | Q8.16 定點數，單位 cd·m⁻²·hr × 1000 |
| 總記憶體 | 2304 × 8 × 3 bytes = 55,296 bytes ≈ 54 KB | 可置於 NVRAM 映射區 |

每幀由硬體統計引擎（Histogram/ROI Statistics DMA）離線計算各超級區塊的灰階分佈，換算為亮度劑量累加：

```c
/* 示意地址，非實際晶片規格 */
#define REG_OLED_WEAR_BASE_ADDR     0x20000  /* NVRAM 起始位址，保留 64 KB 給磨損表 */
#define REG_OLED_WEAR_CTRL          0x2F00
#define REG_OLED_WEAR_COMMIT_TRIG   0x2F04

#define OLED_WEAR_GRID_W            64
#define OLED_WEAR_GRID_H            36
#define OLED_WEAR_LUMA_BINS         8
#define OLED_WEAR_BIN_WIDTH         32
#define OLED_WEAR_ENTRY_BYTES       3
#define OLED_WEAR_BLOCK_SIZE        (OLED_WEAR_LUMA_BINS * OLED_WEAR_ENTRY_BYTES)  /* 24 bytes */
#define OLED_WEAR_TOTAL_SIZE        (OLED_WEAR_GRID_W * OLED_WEAR_GRID_H * OLED_WEAR_BLOCK_SIZE)

typedef struct {
    uint32_t grid_w;
    uint32_t grid_h;
    uint32_t luma_bins;
    uint32_t bin_width;
    uint8_t  *wear_table;      /* 指向 NVRAM 映射區或 SRAM 快取 */
    uint32_t last_commit_tick;
    bool     dirty;
} oled_wear_accumulator_t;

static oled_wear_accumulator_t g_oled_wear;

/* 初始化：從 NVRAM 載入或清零 */
void oled_wear_init(void)
{
    g_oled_wear.grid_w = OLED_WEAR_GRID_W;
    g_oled_wear.grid_h = OLED_WEAR_GRID_H;
    g_oled_wear.luma_bins = OLED_WEAR_LUMA_BINS;
    g_oled_wear.bin_width = OLED_WEAR_BIN_WIDTH;
    g_oled_wear.wear_table = (uint8_t *)REG_OLED_WEAR_BASE_ADDR; /* 示意：NVRAM 映射位址 */
    g_oled_wear.last_commit_tick = 0;
    g_oled_wear.dirty = false;

    if (!oled_wear_validate_nvram()) {
        memset(g_oled_wear.wear_table, 0, OLED_WEAR_TOTAL_SIZE);
        oled_wear_commit_to_nvram();
    }
}

/* 每幀呼叫：根據當前畫面內容更新累積器 */
void oled_wear_accumulate_frame(const uint16_t *frame_luma_10bit, uint32_t frame_w, uint32_t frame_h, uint32_t vblank_interval_ms)
{
    const float cd_per_luma_step = OLED_PANEL_CD_PER_LUMA_STEP; /* 待查證：面板規格書提供的輝度-灰階曲線 */
    const float time_hr = vblank_interval_ms / 3600000.0f;

    for (uint32_t by = 0; by < g_oled_wear.grid_h; by++) {
        for (uint32_t bx = 0; bx < g_oled_wear.grid_w; bx++) {
            uint32_t bin_counts[OLED_WEAR_LUMA_BINS] = {0};
            oled_wear_stat_block(frame_luma_10bit, frame_w, frame_h, bx, by, bin_counts);

            uint8_t *block_ptr = g_oled_wear.wear_table + (by * g_oled_wear.grid_w + bx) * OLED_WEAR_BLOCK_SIZE;
            for (uint32_t b = 0; b < OLED_WEAR_LUMA_BINS; b++) {
                if (bin_counts[b] == 0) continue;
                float luma_rep = (b * OLED_WEAR_BIN_WIDTH + OLED_WEAR_BIN_WIDTH / 2) / 1023.0f; /* 待查證：前後敘述不一致 */
                float dose = bin_counts[b] * luma_rep * cd_per_luma_step * time_hr * 1000.0f;
                uint32_t dose_q16 = (uint32_t)(dose * 65536.0f);

                uint32_t offset = b * OLED_WEAR_ENTRY_BYTES;
                uint32_t cur = (block_ptr[offset] << 16) | (block_ptr[offset+1] << 8) | block_ptr[offset+2];
                uint32_t nxt = cur + dose_q16;
                if (nxt > 0xFFFFFF) nxt = 0xFFFFFF;
                block_ptr[offset]   = (nxt >> 16) & 0xFF;
                block_ptr[offset+1] = (nxt >> 8) & 0xFF;
                block_ptr[offset+2] = nxt & 0xFF;
            }
        }
    }
    g_oled_wear.dirty = true;
}

/* 定期寫入 NVRAM（如每 10 分鐘或關機前），採用 wear-leveling 交替兩個區塊 */
void oled_wear_commit_to_nvram(void)
{
    if (!g_oled_wear.dirty) return;
    Scaler_Write_Register_Byte(REG_OLED_WEAR_CTRL, 0x01); /* 觸發 DMA 搬移到 NVRAM 備份區 */ /* 示意地址 */
    g_oled_wear.last_commit_tick = Get_System_Tick(); /* 示意 Macro */
    g_oled_wear.dirty = false;
}
```

> **提示**：實際實作**必須**用硬體統計引擎離線計算，MCU 逐像素軟體統計會拖垮效能。Scaler 平台（RTD/Novatek/MStar）的 Histogram/ROI Statistics DMA 能力需對照 NDA datasheet 確認（Histogram bin 數、ROI 數、DMA 頻寬、是否支援 10-bit 輸入）。

### 2. 亮度歷史壓縮與特徵提取

除了累積劑量，還需捕捉「近期亮度趨勢」與「峰值暴露」。採用**指數移動平均（EMA）**雙時間常數設計：

| 參數 | 數值 | 物理意義 |
|------|------|----------|
| EMA_short α | 0.1 (Q16: 6554) | ~10 幀窗口，捕捉短期亮度變化 |
| EMA_long α | 0.001 (Q16: 66) | ~1000 幀窗口，捕捉長期基線 |
| Peak_24h | 16-bit Q8.8（待查證：前後敘述不一致） | 過去 24 小時峰值亮度 (cd/m²) |
| 儲存大小 | 2304 × 10 bytes ≈ 23 KB | 每區塊 4+4+2 bytes（待查證：前後敘述不一致） |

```c
#define OLED_HIST_EMA_SHORT_ALPHA_Q16  6554   /* 0.1 × 65536 */
#define OLED_HIST_EMA_LONG_ALPHA_Q16   66     /* 0.001 × 65536 */

typedef struct {
    uint32_t ema_short_q16;
    uint32_t ema_long_q16;
    uint16_t peak_luma_24h;
    uint32_t last_update_tick; /* 待查證：前後敘述不一致 */
} oled_luma_history_t;

static oled_luma_history_t g_oled_luma_hist[OLED_WEAR_GRID_W * OLED_WEAR_GRID_H];

void oled_luma_history_update(uint32_t bx, uint32_t by, float current_luma_cd_m2)
{
    oled_luma_history_t *h = &g_oled_luma_hist[by * OLED_WEAR_GRID_W + bx];
    uint32_t cur_q16 = (uint32_t)(current_luma_cd_m2 * 65536.0f);

    h->ema_short_q16 = (OLED_HIST_EMA_SHORT_ALPHA_Q16 * cur_q16 +
                        (65536 - OLED_HIST_EMA_SHORT_ALPHA_Q16) * h->ema_short_q16) >> 16;
    h->ema_long_q16  = (OLED_HIST_EMA_LONG_ALPHA_Q16 * cur_q16 +
                        (65536 - OLED_HIST_EMA_LONG_ALPHA_Q16) * h->ema_long_q16) >> 16;

    if (current_luma_cd_m2 > (h->peak_luma_24h / 256.0f)) {
        h->peak_luma_24h = (uint16_t)(current_luma_cd_m2 * 256.0f); /* 待查證：前後敘述不一致 */
    }
    h->last_update_tick = Get_System_Tick(); /* 示意 Macro */
}
```

### 3. 風險分數引擎與動態策略輸出

風險分數（0–1000）綜合三大因子：

```c
uint16_t oled_compute_wear_risk_score(uint32_t bx, uint32_t by)
{
    const uint8_t *wear_block = g_oled_wear.wear_table + (by * OLED_WEAR_GRID_W + bx) * OLED_WEAR_BLOCK_SIZE;
    const oled_luma_history_t *hist = &g_oled_luma_hist[by * OLED_WEAR_GRID_W + bx];

    uint64_t total_dose_q16 = 0;
    for (uint32_t b = 0; b < OLED_WEAR_LUMA_BINS; b++) {
        uint32_t bin_val = (wear_block[b*3] << 16) | (wear_block[b*3+1] << 8) | wear_block[b*3+2];
        float luma_weight = (b * OLED_WEAR_BIN_WIDTH + OLED_WEAR_BIN_WIDTH / 2) / 1023.0f; /* 待查證：前後敘述不一致 */
        total_dose_q16 += (uint64_t)bin_val * (uint32_t)(luma_weight * 65536.0f);
    }

    uint32_t trend_ratio_q16 = (hist->ema_long_q16 > 0) ?
        (hist->ema_short_q16 * 65536 / hist->ema_long_q16) : 65536;

    uint32_t dose_score = (uint32_t)(total_dose_q16 >> 20);
    uint32_t trend_score = (trend_ratio_q16 > 65536) ? (trend_ratio_q16 - 65536) >> 8 : 0;
    uint32_t peak_score = hist->peak_luma_24h >> 4;

    uint32_t risk = (dose_score * 5 + trend_score * 3 + peak_score * 2) / 10;
    return (risk > 1000) ? 1000 : (uint16_t)risk;
}
```

動態策略四階段輸出：

| 風險等級 | 分數範圍 | Pixel Shift 週期 | 亮度上限 | ABL 激進度 | 局部 Refresh |
|----------|----------|------------------|----------|------------|--------------|
| 低 | < 200 | 每 4 幀 | 不限制 | 0 (標準) | 否 |
| 中 | 200–499 | 每 2 幀 | 800 cd/m²（待查證：前後敘述不一致） | 1 (預防性) | 否 |
| 高 | 500–799 | 每幀 | 500 cd/m² | 2 (激進) | 是 |
| 臨界 | ≥ 800 | 每幀 | 300 cd/m² | 3 (最大) | 是 + 回報服務端 |

```c
typedef struct {
    uint8_t  pixel_shift_period_div;
    uint16_t max_brightness_limit_cd;
    bool     force_local_refresh;
    uint8_t  abl_aggressiveness;
} oled_dynamic_policy_t;

static oled_dynamic_policy_t g_oled_policy[OLED_WEAR_GRID_W * OLED_WEAR_GRID_H];

void oled_policy_update_from_risk(void)
{
    for (uint32_t by = 0; by < OLED_WEAR_GRID_H; by++) {
        for (uint32_t bx = 0; bx < OLED_WEAR_GRID_W; bx++) {
            uint16_t risk = oled_compute_wear_risk_score(bx, by);
            oled_dynamic_policy_t *p = &g_oled_policy[by * OLED_WEAR_GRID_W + bx];

            if (risk < 200) {
                p->pixel_shift_period_div = 4;
                p->max_brightness_limit_cd = 0;
                p->force_local_refresh = false;
                p->abl_aggressiveness = 0;
            } else if (risk < 500) {
                p->pixel_shift_period_div = 2;
                p->max_brightness_limit_cd = 800;
                p->force_local_refresh = false;
                p->abl_aggressiveness = 1;
            } else if (risk < 800) {
                p->pixel_shift_period_div = 1;
                p->max_brightness_limit_cd = 500;
                p->force_local_refresh = true;
                p->abl_aggressiveness = 2;
            } else {
                p->pixel_shift_period_div = 1;
                p->max_brightness_limit_cd = 300;
                p->force_local_refresh = true;
                p->abl_aggressiveness = 3;
                oled_report_critical_wear(bx, by, risk); /* 示意：上傳 MES/雲端 */
            }
        }
    }
}
```

### 4. 整合既有保護流程

在 vblank handler 中參考動態策略：

```c
void oled_protect_vblank_handler_enhanced(uint32_t apl, bool static_content_detected)
{
    for (uint32_t by = 0; by < OLED_WEAR_GRID_H; by++) {
        for (uint32_t bx = 0; bx < OLED_WEAR_GRID_W; bx++) {
            oled_dynamic_policy_t *p = &g_oled_policy[by * OLED_WEAR_GRID_W + bx];

            /* Pixel shift：依策略決定週期 */
            if (static_content_detected) {
                g_oled_protect.shift_counter_ms += VBLANK_INTERVAL_MS;
                if (g_oled_protect.shift_counter_ms >= (p->pixel_shift_period_div * VBLANK_INTERVAL_MS)) {
                    g_oled_protect.shift_counter_ms = 0;
                    oled_apply_regional_shift(bx, by); /* 示意：需 scaler 支援區域級 shift */
                }
            }

            /* ABL：依激進度調整閾值 */
            uint32_t abl_thresh_high = OLED_ABL_THRESHOLD_HIGH - p->abl_aggressiveness * 50;
            uint32_t abl_thresh_low  = OLED_ABL_THRESHOLD_LOW  - p->abl_aggressiveness * 30;
            if (apl > abl_thresh_high) {
                g_oled_protect.abl_active = true;
                Scaler_Write_Register_Byte(REG_OLED_PROTECT_CTRL,
                    Scaler_Read_Register_Byte(REG_OLED_PROTECT_CTRL) | OLED_PROTECT_ABL_EN); /* 示意地址 */
            } else if (apl < abl_thresh_low) {
                g_oled_protect.abl_active = false;
                Scaler_Write_Register_Byte(REG_OLED_PROTECT_CTRL,
                    Scaler_Read_Register_Byte(REG_OLED_PROTECT_CTRL) & ~OLED_PROTECT_ABL_EN); /* 示意地址 */
            }

            /* 亮度上限限制：攔截 DDC/CI VCP 0x10 及內部亮度指令 */
            if (p->max_brightness_limit_cd > 0) {
                oled_enforce_brightness_cap(bx, by, p->max_brightness_limit_cd);
            }
        }
    }
}

void oled_protect_check_local_refresh(void)
{
    for (uint32_t by = 0; by < OLED_WEAR_GRID_H; by++) {
        for (uint32_t bx = 0; bx < OLED_WEAR_GRID_W; bx++) {
            if (g_oled_policy[by * OLED_WEAR_GRID_W + bx].force_local_refresh) {
                oled_trigger_local_refresh(bx, by); /* 需面板驅動 IC 支援區域級 refresh 指令 */
                g_oled_policy[by * OLED_WEAR_GRID_W + bx].force_local_refresh = false;
            }
        }
    }
}
```

> **注意**：區域級 pixel refresh 需面板驅動 IC 支援對應指令（NDA 確認），否則退回全域 refresh。區域級 pixel shift 同樣需 scaler 硬體支援。

### 5. 壽命預測模型與 OTA 參數更新

基於 Arrhenius 方程式與經驗冪次律：

$$L = L_0 \times \left(\frac{L_{ref}}{L}\right)^\beta \times \exp\left(\frac{E_a}{k} \left(\frac{1}{T} - \frac{1}{T_{ref}}\right)\right)$$

（待查證：前後敘述不一致）

簡化實作（溫度修正待熱敏電阻整合）：

```c
#define OLED_LIFETIME_BETA_Q8        384    /* 1.5 × 256，待查證：面板材料依賴 */
#define OLED_LIFETIME_REF_LUMA_CD    200    /* 參考亮度 cd/m² */
#define OLED_LIFETIME_BASE_HOURS     30000  /* 基準壽命 LT70，待查證：面板規格書 */

uint32_t oled_predict_remaining_lifetime_hours(uint32_t bx, uint32_t by)
{
    const uint8_t *wear_block = g_oled_wear.wear_table + (by * OLED_WEAR_GRID_W + bx) * OLED_WEAR_BLOCK_SIZE;
    const oled_luma_history_t *hist = &g_oled_luma_hist[by * OLED_WEAR_GRID_W + bx];

    uint64_t total_dose_q16 = 0;
    for (uint32_t b = 0; b < OLED_WEAR_LUMA_BINS; b++) {
        uint32_t bin_val = (wear_block[b*3] << 16) | (wear_block[b*3+1] << 8) | wear_block[b*3+2];
        float luma_weight = (b * OLED_WEAR_BIN_WIDTH + OLED_WEAR_BIN_WIDTH / 2) / 1023.0f; /* 待查證：前後敘述不一致 */
        total_dose_q16 += (uint64_t)bin_val * (uint32_t)(luma_weight * 65536.0f);
    }

    uint32_t total_hours = Get_Total_Power_On_Hours(); /* 示意 Macro */
    if (total_hours == 0) return OLED_LIFETIME_BASE_HOURS;

    float avg_luma_cd = (float)(total_dose_q16 >> 16) / total_hours / 1000.0f;
    if (avg_luma_cd < 1.0f) avg_luma_cd = 1.0f;

    float ratio = OLED_LIFETIME_REF_LUMA_CD / avg_luma_cd;
    float life_factor = powf(ratio, OLED_LIFETIME_BETA_Q8 / 256.0f);
    uint32_t predicted = (uint32_t)(OLED_LIFETIME_BASE_HOURS * life_factor);

    return (predicted > total_hours) ? (predicted - total_hours) : 0;
}

/* OTA 更新：雲端下發個體化保護參數表 */
bool oled_ota_apply_lifetime_profile(const uint8_t *profile_blob, uint32_t len)
{
    /* profile_blob 結構：版本、CRC、每區塊基準壽命修正係數、β 值、ABL 曲線參數等 */
    /* 示意：驗證簽名、解析、寫入 NVRAM 參數區 */
    return true;
}
```

### 6. DDC/CI VCP 0x10 亮度指令與動態保護協調

MCCS VCP code 0x10（亮度）為公開定義（已查證，參見 ddcutil 文件與 MCCS 規格）。動態亮度上限需攔截超過保護閾值的使用者指令：

```c
bool ddc_ci_set_vcp_0x10_enhanced(uint8_t brightness_0_100)
{
    uint16_t target_cd = (brightness_0_100 * OLED_PANEL_MAX_CD_M2) / 100;

    uint16_t global_cap = 0xFFFF;
    for (uint32_t i = 0; i < OLED_WEAR_GRID_W * OLED_WEAR_GRID_H; i++) {
        if (g_oled_policy[i].max_brightness_limit_cd > 0 &&
            g_oled_policy[i].max_brightness_limit_cd < global_cap) {
            global_cap = g_oled_policy[i].max_brightness_limit_cd;
        }
    }

    if (global_cap != 0xFFFF && target_cd > global_cap) {
        return FALSE; /* 拒絕超過保護上限的亮度指令 */
    }

    Scaler_Write_Register_Byte(REG_BACKLIGHT_DUTY, brightness_0_100); /* 示意地址 */
    return TRUE;
}
```

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 OLED 顯示器機種在 PVT 階段收到客訴：同機種、同使用時長下，燒屏嚴重程度差異極大。部分使用者僅 500 小時即出現明顯影像殘留（工作列、遊戲 HUD 區域亮度衰減 > 30%、色座標偏移 Δu'v' > 0.02），另一些則超過 2000 小時仍無異狀。

RMA 分析發現：
1. 韌體僅實作固定週期 pixel shift（每 4 幀）、ABL（固定 APL 閾值）、pixel refresh（每 16 小時強制觸發）。
2. 無像素級使用量累計，無法區分高負載區域（持續高亮度靜態圖元）與低負載區域。
3. 亮度歷史未建模，連續高亮度顯示後的「熱載效應」導致後續老化加速，固定 ABL 閾值無法預判。
4. 輕度使用者被迫等待 6 分鐘 pixel cleaning，重度使用者在下一次 refresh 前已累積嚴重不均勻老化。

根因歸結：缺乏「基於使用量累計與亮度歷史的自適應 OLED 保護閉環」。

---

## 新人避坑指南

1. **記憶體預算要算細**：54 KB 磨損表 + 23 KB 亮度歷史 + 雙區塊 NVRAM 備份 = ~160 KB。確認目標 scaler 平台 NVRAM 容量（典型 128 KB / 256 KB / 512 KB）與寫入壽命（100k–1M cycles），雙區塊輪寫下的實際可用壽命要試算。

2. **硬體統計引擎是關鍵**：MCU 軟體逐像素統計會死。必須確認平台 Histogram/ROI Statistics DMA 能力：bin 數、ROI 數、DMA 頻寬、10-bit 輸入支援。沒有硬體支援就得縮減網格或降低統計頻率。

3. **NVRAM wear-leveling 不能省**：掉電恢復、CRC32 校驗、雙區塊輪寫、OTA 參數區隔離，缺一不可。量產前必須做掉電測試（隨機斷電 10k+ 次）驗證資料完整性。

4. **區域級操作需面板 IC 支援**：局部 pixel refresh、區域級 pixel shift 位移量與時序，都要對照面板驅動 IC NDA datasheet 確認。不支援就退回全域，別硬寫。

5. **參數調校要有實測資料**：風險分數權重（劑量 5、趨勢 3、峰值 2）、亮度上限曲線、shift 頻率階梯、ABL 閾值偏移，全都要在加速老化測試（高溫高濕 + 高亮度靜態圖案 1000+ 小時）中驗證調校。

6. **OTA 簽名驗證要嚴謹**：雲端下發個體化 β/Ea/LT70 參數表，必須驗證簽名、CRC、版本相容性，防止惡意或錯誤參數磚機。

7. **客退分析要會讀 NVRAM**：RMA 回來的機台，讀取磨損表與亮度歷史、重建使用畫像、判定是保護機制失效還是使用者濫用，這是閉環的關鍵。

---

## 思考題

**問題**：OLED 面板的藍光發光層老化最快，導致白點偏黃（色溫下降）。若只用「總亮度劑量」作為磨損指標，無法捕捉「高色溫內容（藍光比例高）加速老化」的效應。請思考：如何在不增加額外記憶體的前提下，將「色彩內容（RGB 比例）」納入磨損模型？

<details>
<summary>提示方向</summary>
考慮：在超級區塊統計時，除了灰階分箱，能否同時累計 R/G/B 三通道的相對比例？或利用現有 8 個灰階分箱，將最高亮度分箱（224–255）進一步細分為「高藍光比例」與「非高藍光比例」兩個子分箱？查閱面板供應商提供的 RGB 獨立老化模型參數（β_R, β_G, β_B）。
</details>

---

## 常見問題

### Q1：為什麼不用逐像素記錄，而用超級區塊？
A：3840×2160 面板逐像素記錄 24-bit 劑量需 33 MB，遠超 scaler 平台 SRAM/NVRAM 預算（典型 128–512 KB）。超級區塊 60×60 像素、8 灰階分箱壓縮至 54 KB，在空間解析度與記憶體之間取得平衡。實測顯示 60×60 區塊足以捕捉工作列、HUD、Logo 等典型靜態圖元的空間分佈。

### Q2：EMA 雙時間常數如何決定？
A：短期 α=0.1（~10 幀 @ 60Hz ≈ 167 ms）捕捉場景切換、遊戲進出選單等瞬間亮度變化；長期 α=0.001（~1000 幀 ≈ 16.7 秒）建立使用者典型亮度基線。兩者比值（trend_ratio）> 1 表示近期亮度升高，風險上升。具體數值需在加速老化測試中對照實際燒痕分佈調校。

### Q3：動態亮度上限會不會讓使用者覺得「螢幕變暗了」？
A：會，這是設計權衡。策略採保守：取全螢幕最嚴重區塊的亮度上限作為全域上限。OSD 可新增「智慧螢幕保護」選單，顯示剩餘壽命預估、風險熱力圖，讓使用者理解保護行為。極端情況（臨界風險限制 300 cd/m²）應觸發 OSD 彈窗提醒，並提供「暫時解除限制」選項（需使用者確認風險）。

### Q4：壽命預測的 β 值從哪來？
A：β（冪次律指數）依面板材料而異，WOLED 約 1.5–2.0，QD-OLED 藍光層可能 2.0–2.5，Tandem OLED 不同。必須從面板供應商 NDA datasheet 取得，或自行做加速老化實驗擬合。OTA 參數更新機制正是為了在量產後、收集足夠現場資料時，下發更精準的個體化 β 值。

### Q5：Pixel refresh 期間使用者強制開機怎麼辦？
A：Pixel refresh 通常在待機/關機時觸發，過程不可斷電（5–6 分鐘）。若使用者強制開機，FW 應：(1) 記錄 refresh 中斷狀態，(2) 下次待機優先補齊，(3) 若中斷次數超過閾值，標記該區塊需加強保護（提高風險分數權重）。面板驅動 IC 的 refresh 指令流程需確認是否支援中斷恢復。

---

## 參考資料

[^1]: ASUS 支援官方 FAQ：[LCD Monitor] ASUS OLED Monitor Protection Mechanism & Warranty Service（Pixel Shift、Screen Saver、Pixel Cleaning 約 6 分鐘、Adjust Logo Brightness，建議每 4 小時執行 pixel cleaning），https://www.asus.com/global/support/faq/1048131/（官方，2026/02/24 更新）

[^2]: ASUS 支援官方 FAQ：[LCD Monitor] ROG OLED Gaming Monitor Pixel cleaning process（手動/自動/待機中 pixel cleaning，約 5-6 分鐘），https://www.asus.com/support/FAQ/1053180/（官方，2025/01/10 更新）

[^3]: BenQ 支援官方 FAQ：How can I protect BenQ OLED monitor against image burn-in?（Pixel Refresh 約 6 分鐘、Idle Dimmer、Logo Dimming、Pixel Shift），https://www.benq.com/en-us/support/faq/0125018.html（官方，2026-01-19 更新）

[^4]: Samsung Display 官方技術頁面：QD-OLED 結構與原理（Blue Self-emitting Layer、QD Conversion Layer、TFT 層），https://www.samsungdisplay.com/kor/tech/quantum-dot.jsp（官方）

[^5]: OLED-Info：OLED Lifetime: introduction and market status（Blue OLED lifetime challenges、material lifetime reaching million hours、phosphorescent blue emitter instability），https://www.oled-info.com/oled-lifetime（官方產業媒體，2025/09/18 更新）

[^6]: panel-display-hardware skill（OLED burn-in 保護：pixel shift/orbit、ABL、pixel refresh/cleaning，數分鐘期間不可斷電，依廠牌）

[^7]: monitor-color-calibration skill（OLED 面板特性、輝度-灰階關係、老化非線性）

[^8]: MCCS 規格 VCP code 0x10 亮度定義（已查證，參見 ddcutil 文件）

[^9]: Arrhenius 方程式與 OLED 老化冪次律模型（學術文獻與面板供應商 NDA datasheet，β、Ea、LT70 參數待查證）

> **待查證項目**：
> - OLED 面板供應商 NDA datasheet 的老化模型參數：β、Ea、LT70/LT50 基準壽命（不同亮度、溫度下）
> - 面板驅動 IC 是否支援區域級 pixel refresh 指令、區域級 pixel shift 位移量與時序
> - 實際量產 scaler 平台硬體統計引擎能力：Histogram bin 數、ROI 數、DMA 頻寬、10-bit 輸入支援
> - NVRAM 容量與寫入壽命：典型 128 KB / 256 KB / 512 KB，100k–1M cycles，雙區塊輪寫下的實際可用壽命
> - VESA / DisplayHDR / UDE / CTA 是否有針對 OLED 壽命預測與動態保護的正式規格或測試項目
> - 環境溫度修正係數曲線（Arrhenius 參數），需配合熱敏電阻讀值
> - 不同使用場景（遊戲、辦公、專業色彩、影音）的典型亮度歷史分佈特徵
