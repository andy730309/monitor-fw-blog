---
title: "GtG、MPRT 與背光脈衝：解開高更新率電競螢幕的殘影與閃爍之謎"
date: 2026-12-02
tags: [GtG, MPRT, Backlight Strobing, Overdrive, VRR, Panel]
level: advanced
prerequisites: ["顯示器系統方塊圖入門", "動態背光與調光基礎"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-02
---

## 前置知識

在選購或開發高更新率電競顯示器時，「1 ms GtG」與「1 ms MPRT」往往是宣傳重點，但對韌體工程師而言，這兩個指標背後代表的是完全不同的物理機制與控制挑戰。

我們可以將液晶螢幕的像素轉態想像成田徑場上的短跑選手：**GtG（Grey-to-Grey，灰階反應時間）** 量測的是選手從起跑點（某個灰階）加速衝刺到終點（另一個灰階）所需的 10%–90% 物理時間，由液晶分子受電場驅動旋轉的速度決定。而 **MPRT（Moving Picture Response Time，動態畫素響應時間）** 量測的則是動態畫面下的視覺殘留，主要受顯示器的 **sample-and-hold（取樣保持）** 效應主導——在傳統沒做背光閃爍的螢幕上，每一幀畫面會持續點亮直到下一幀更新，人眼追隨移動物件時，網膜上的殘影會拉長等於一幀的時間（例如 240 Hz 下約 4.17 ms）（待查證：前後敘述不一致）。

為了壓低 MPRT 達到宣稱的「1 ms MPRT」，韌體必須啟動 **Backlight Strobing（背光脈衝／黑框插入 BFI）**，在液晶完成轉態後的極短視窗內瞬間閃亮背光，其餘時間關閉背光，藉此「凍結」人眼視網膜上的殘影。然而，若液晶轉態速度（GtG）跟不上背光閃爍的時序，或是當主機開啟 **VRR（Variable Refresh Rate，可變更新率）** 時更新率不斷變動，過驅動（Overdrive, OD）與背光相位（Strobe Phase）若未動態調整，就會爆發嚴重的 inverse ghosting（反向殘影）、strobe crosstalk（殘影疊影）與畫面閃爍。

```mermaid
%% 圖：GtG 與 Backlight Strobing 時序協同
sequenceDiagram
    participant Host as 主機 / GPU
    participant Vsync as 垂直同步 (Vblank)
    participant LCD as 液晶分子 (GtG)
    participant Backlight as 背光脈衝 (Strobe)
    Host->>Vsync: 傳送新影格
    Vsync->>LCD: 觸發灰階轉態 (10%->90%)
    Note over LCD: GtG 物理轉態期 (~3.2ms)
    LCD-->>Backlight: 轉態穩定點
    Note over Backlight: 閃爍背光 (Strobe Width ~300us)
    Backlight-->>Host: 輸出清晰無殘影影格
```

---

## 技術核心

### 1. Variable Overdrive 雙 Bank 與 vblank 切換架構

液晶在不同更新率下的像素響應時間非線性變化：高更新率（如 240 Hz）時影格間隔僅 4.16 ms（待查證：前後敘述不一致），需要強烈的 Overdrive 電壓來加速液晶扭轉；但在低更新率（如 60 Hz）時影格間隔長達 16.67 ms，若繼續套用 240 Hz 的強烈 OD 參數，會導致像素過衝（overshoot），在畫面邊緣產生明顯的白色暈邊（inverse ghosting）。

韌體必須維護一個三維查找表（`from_gray` × `to_gray` × `refresh_rate`），並在更新率變更時利用雙 Bank 記憶體與 vblank 中斷進行無縫切換：

```c
/* 示意地址，非實際晶片規格 */
#define OD_TABLE_BASE_ADDR        0x80000000  /* 示意地址，非實際晶片規格 */
#define OD_TABLE_ENTRY_SIZE       64          /* bytes per entry */
#define MAX_REFRESH_RATES         12          /* 48Hz 至 240Hz */
#define GRAY_LEVELS               32          /* 32 階灰階（5-bit 索引） */

typedef struct {
    uint8_t from_gray;      /* 0-31 */
    uint8_t to_gray;        /* 0-31 */
    uint16_t refresh_rate;  /* Hz */
    int16_t  od_gain;       /* Q7.8 格式，正值過驅、負值 underdrive */
    uint8_t  reserved[2];
} __attribute__((packed)) od_table_entry_t;

volatile od_table_entry_t *g_od_active_bank = (od_table_entry_t *)OD_TABLE_BASE_ADDR;
volatile od_table_entry_t *g_od_pending_bank = (od_table_entry_t *)(OD_TABLE_BASE_ADDR + 0x10000);

/* 已查證：DDC/CI VCP 0xDC 為 MCCS 標準定義（待查證：本文參考資料未給出處）；Scaler_Write_Register_Byte 為平台特定 macro */
void od_table_commit_on_vblank(uint32_t current_refresh_hz)
{
    od_table_entry_t *src = g_od_pending_bank;
    od_table_entry_t *dst = g_od_active_bank;

    for (uint16_t from = 0; from < GRAY_LEVELS; from++) {
        for (uint16_t to = 0; to < GRAY_LEVELS; to++) {
            for (uint32_t i = 0; i < MAX_REFRESH_RATES * GRAY_LEVELS * GRAY_LEVELS; i++) {
                if (src[i].from_gray == from && src[i].to_gray == to &&
                    src[i].refresh_rate == current_refresh_hz) {
                    dst[from * GRAY_LEVELS + to] = src[i];
                    break;
                }
            }
        }
    }

    /* 示意地址，非實際晶片規格：觸發硬體 DMA 於下一個 vblank 載入 OD table */
    Scaler_Write_Register_Byte(0x1F20, 0x01);  /* OD_TABLE_LOAD_TRIGGER */
    Scaler_Write_Register_Byte(0x1F21, 0x00);  /* LOAD_ON_NEXT_VBLANK */

    volatile od_table_entry_t *tmp = g_od_active_bank;
    g_od_active_bank = g_od_pending_bank;
    g_od_pending_bank = tmp;
}
```

### 2. Strobe Phase 溫度補償與 VRR 互斥策略

當面板溫度從冷機 20°C 升高到熱機 45°C 時，液晶分子的黏滯性下降，轉態速度會顯著加快。若背光閃爍相位（Strobe Phase）維持固定，高溫下背光會打在液晶轉態尚未完成的時刻，導致嚴重的 **strobe crosstalk（殘影疊影）**。

同時，當主機啟用 VRR 時，更新率隨影格動態抖動，背光脈衝若無法同步調整會造成強烈亮度閃爍。韌體必須實作溫度感測與 VRR 互斥策略：

```c
/* 示意地址，非實際晶片規格 */
#define TEMP_SENSOR_ADDR          0x40005000  /* 示意地址，非實際晶片規格 */
#define STROBE_PHASE_REG          0x1F30      /* 示意地址，非實際晶片規格 */
#define STROBE_WIDTH_REG          0x1F31      /* 示意地址，非實際晶片規格 */
#define STROBE_ENABLE_REG         0x1F32      /* 示意地址，非實際晶片規格 */

typedef struct {
    int16_t temp_celsius_x10;   /* 溫度 ×10，例如 250 = 25.0°C */
    uint16_t strobe_phase_us;   /* vblank 起始後的延遲（微秒） */
    uint16_t strobe_width_us;   /* 脈衝寬度（微秒） */
} strobe_temp_comp_t;

const strobe_temp_comp_t g_strobe_temp_table[] = {
    {  0,  1200,  400 },
    { 100,  1000,  350 },
    { 200,   800,  300 },
    { 300,   600,  250 },
    { 400,   500,  200 },
    { 500,   450,  180 },
};

void strobe_phase_update_by_temperature(void)
{
    int16_t temp_x10 = (int16_t)Scaler_Read_Register_Word(TEMP_SENSOR_ADDR); /* 示意 */

    if (temp_x10 <= g_strobe_temp_table[0].temp_celsius_x10) {
        temp_x10 = g_strobe_temp_table[0].temp_celsius_x10;
    } else if (temp_x10 >= g_strobe_temp_table[5].temp_celsius_x10) {
        temp_x10 = g_strobe_temp_table[5].temp_celsius_x10;
    }

    for (int i = 0; i < 5; i++) {
        if (temp_x10 >= g_strobe_temp_table[i].temp_celsius_x10 &&
            temp_x10 <= g_strobe_temp_table[i+1].temp_celsius_x10) {
            int16_t t0 = g_strobe_temp_table[i].temp_celsius_x10;
            int16_t t1 = g_strobe_temp_table[i+1].temp_celsius_x10;
            uint16_t p0 = g_strobe_temp_table[i].strobe_phase_us;
            uint16_t p1 = g_strobe_temp_table[i+1].strobe_phase_us;
            uint16_t w0 = g_strobe_temp_table[i].strobe_width_us;
            uint16_t w1 = g_strobe_temp_table[i+1].strobe_width_us;

            uint16_t phase = p0 + ((p1 - p0) * (temp_x10 - t0)) / (t1 - t0);
            uint16_t width = w0 + ((w1 - w0) * (temp_x10 - t0)) / (t1 - t0);

            Scaler_Write_Register_Word(STROBE_PHASE_REG, phase);  /* 示意 */
            Scaler_Write_Register_Word(STROBE_WIDTH_REG, width);  /* 示意 */
            break;
        }
    }
}

void strobe_vrr_policy_handler(bool vrr_active, uint16_t current_refresh_hz)
{
    if (vrr_active) {
        Scaler_Write_Register_Byte(STROBE_ENABLE_REG, 0x00);  /* VRR 開啟時強制關閉 strobing */
    } else if (current_refresh_hz >= 120) {
        Scaler_Write_Register_Byte(STROBE_ENABLE_REG, 0x01);
        strobe_phase_update_by_temperature();
    }
}
```

### 3. 背光 PWM 頻率與混合調光設計

在 strobing 關閉時，背光調光方式（PWM vs DC dimming）直接影響低亮度下的閃爍與階調斷層。韌體需依據更新率動態調整 PWM 頻率，確保符合 TÜV Flicker Free 規範（0–3000 Hz 範圍內無可見閃爍），並在低亮度區採用 Hybrid 調光[^5]（出處與連結不一致，待查證）：

```c
/* 示意地址，非實際晶片規格 */
#define PWM_FREQ_REG              0x1F40      /* 示意地址，非實際晶片規格 */
#define PWM_DUTY_REG              0x1F41      /* 示意地址，非實際晶片規格 */
#define BACKLIGHT_CTRL_MODE_REG   0x1F42      /* 示意地址，非實際晶片規格 */

typedef enum {
    BL_MODE_PWM_ONLY     = 0,
    BL_MODE_DC_ONLY      = 1,
    BL_MODE_HYBRID       = 2,
} backlight_mode_e;

void backlight_mode_select(uint8_t brightness_pct, uint16_t refresh_hz)
{
    backlight_mode_e mode;
    uint32_t pwm_freq_hz;
    uint16_t duty_cycle;

    if (brightness_pct > 30) {
        mode = BL_MODE_DC_ONLY;
        Scaler_Write_Register_Byte(BACKLIGHT_CTRL_MODE_REG, mode);
        Scaler_Write_Register_Word(PWM_DUTY_REG, 0xFFFF);
    } else {
        mode = BL_MODE_HYBRID;
        pwm_freq_hz = (refresh_hz * 4 > 10000) ? refresh_hz * 4 : 10000;
        if (pwm_freq_hz > 50000) pwm_freq_hz = 50000;

        Scaler_Write_Register_Byte(BACKLIGHT_CTRL_MODE_REG, mode);
        Scaler_Write_Register_DWord(PWM_FREQ_REG, pwm_freq_hz);  /* 示意 */
        duty_cycle = (uint16_t)((uint32_t)brightness_pct * 65535 / 100);
        Scaler_Write_Register_Word(PWM_DUTY_REG, duty_cycle);
    }
}
```

---

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

某專案在 DVT 階段推出一款 240 Hz 電競螢幕，行銷規格標榜「1 ms MPRT」。但在實際測試中爆發重大客訴：當使用者在 PC 上開啟 G-SYNC Compatible（VRR）玩遊戲時，畫面移動出現嚴重的反向殘影（inverse ghosting）；若手動關閉 VRR 並開啟 ULMB（Backlight Strobing），畫面雖然變清晰，但亮度驟降 70%，且在 100 Hz 以下更新率時螢幕劇烈閃爍。

研發團隊透過高速攝影機與示波器進行量測，發現三個根本原因：
1. **OD Table 缺乏 VRR 支援**：原廠提供的過驅表僅針對固定 240 Hz 調校。當 GPU 因為畫面負擔重掉到 80 fps 時，原本剛好的過驅電壓變成過強，導致動態邊緣出現刺眼的白色殘影。
2. **Strobe 參數與 VRR 衝突**：背光閃爍頻率綁死在 240 Hz。當 VRR 隨影格率在 48–240 Hz 之間抖動時，背光脈衝與液晶更新完全不同步，導致嚴重 crosstalk 與亮度頻繁突變（flicker）。
3. **PWM 頻率過低**：低亮度下 20 kHz PWM 的 duty 階調不足，配合 FRC 產生明顯噪點。

**修正手段**：
- 導入 32×32 灰階的 Variable Overdrive 雙 bank 查表架構，依當前更新率在 vblank 內無縫切換 OD table。
- 實作 VRR 與 Strobing 互斥策略：當 VRR 啟用時自動關閉 Strobing，改以 DC dimming 維持亮度；當固定更新率 ≥120 Hz 時才允許啟用 Strobing，並依 NTC 溫度感測器即時動態調整 Strobe Phase。
- 調整 PWM 頻率至 ≥10 kHz 且隨更新率動態跟隨，順利通過 TÜV 認證。

---

## 新人避坑指南

1. **切勿將宣傳用的「1 ms MPRT」誤認為面板物理 GtG**：宣傳 MPRT 1ms 絕對是靠背光閃爍（Strobing）達成，若面板本身 GtG 超過 5 ms，強行開 Strobing 只會看到滿屏的殘影疊影（crosstalk）。
2. **OD Table 切換必須在 Vblank 執行**：如果在畫面的 active region 寫入 OD register，會造成畫面暫時性撕裂或色塊異常。務必透過硬體 vblank 中斷與雙 bank DMA 載入。
3. **溫度會改變液晶特性**：冷機與熱機的 GtG 轉態時間差異可達 30% 以上。背光相位（strobe phase）若不做溫度補償，使用者開機 10 分鐘後就會開始抱怨殘影變嚴重。

---

## 思考題

1. 為什麼當使用者在可變更新率（VRR）環境下開啟背光閃爍（Strobing / BFI）時，畫面經常會出現嚴重的亮度閃爍（flicker）或殘影疊影（crosstalk）？
2. VESA ClearMR 規範在測試時為什麼強制要求關閉背光 Strobing 模式？這對評估面板原生動態表現有何意義？

---

## 常見問題

### Q1：為什麼 240 Hz 螢幕在 60 Hz 輸入下手動開 Overdrive 會出現很粗的白邊？
**A**：因為 Overdrive 的目的是給予額外電壓加速液晶分子扭轉。240 Hz 的影格間隔僅 4.16 ms（待查證：前後敘述不一致），需要強烈電壓；但在 60 Hz 下影格間隔長達 16.67 ms，液晶早已轉到位，若繼續施加 240 Hz 的強烈電壓會導致液晶過衝（overshoot），在物件移動邊緣形成白色殘影（inverse ghosting）。因此必須實作 Variable Overdrive。

### Q2：為什麼 Backlight Strobing 開啟後螢幕亮度會大幅下降？
**A**：因為 Strobing 的本質是「間歇性發光」（例如每 4.17 ms 僅亮 0.5 ms）（待查證：前後敘述不一致）。人眼感受到的亮度是時間平均值（Duty cycle 約 10%–20%），因此亮度會顯著衰減。韌體需要在開啟 Strobing 時適當提高背光峰值電流，但同時需受限於 LED 熱功耗與過溫保護（Thermal Throttling）。

### Q3：TÜV Flicker Free 測試對背光調光有什麼具體要求？
**A**：TÜV 認證要求在 0–100% 亮度調節範圍內，背光不得有肉眼或相機可察覺的可感閃爍。一般要求 PWM 頻率必須高於 3 kHz（業界常追求 10 kHz 以上），或者在低亮度改用 DC dimming / Hybrid 調光，以避免低頻 PWM 造成的視覺疲勞（待查證）。

---

## 參考資料

[^1]: Blur Busters, "GtG versus MPRT: Frequently Asked Questions About Pixel Response On Displays", 2019-05-07. https://blurbusters.com/gtg-versus-mprt-frequently-asked-questions-about-display-pixel-response/  
    - 關鍵段落：GtG 10%–90% 定義、MPRT = persistence、sample-and-hold MPRT ≈ 1/refresh rate、strobing 可使 MPRT < GtG。

[^2]: TFTCentral, "Why Moving Picture Response Time (MPRT) Specs Can Be Misleading and Where 1ms MPRT is Sometimes Abused", 2019-04-28. https://tftcentral.co.uk/articles/why-moving-picture-response-time-mprt-specs-can-be-misleading-and-where-1ms-mprt-is-sometimes-abused  
    - 關鍵段落：無 strobing 時 MPRT 由 refresh rate 決定、1 ms MPRT 需 strobing 或 1000 Hz、規格誤導防範。

[^3]: VESA, "VESA Brings Clarity to Motion Blur in Digital Displays with New Compliance Test Specification and Logo Program", 2022-08-22. https://vesa.org/vesa-brings-clarity-to-motion-blur-in-digital-displays-with-new-compliance-test-specification-and-logo-program/  
    - 關鍵段落：ClearMR 使用 CMR 取代 MPRT、測試時關閉 strobing、限制 overshoot/undershoot。

[^4]: panel-display-hardware skill 內部參考：PWM dimming、Flicker-free、TÜV Flicker Free 測試範圍（0–3000 Hz）、Overdrive 與 VRR 下的 variable OD。

[^5]: monitor-color-calibration skill 內部參考：HDR tone mapping、DisplayHDR CTS 1.2 測試項目、CA-410 量測自動化。
