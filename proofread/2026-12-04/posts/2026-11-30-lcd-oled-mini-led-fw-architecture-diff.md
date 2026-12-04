---
title: "換個面板韌體就炸？LCD、OLED、Mini-LED 三大技術在 Scaler 端的架構差異與避坑指南"
date: 2026-11-30
tags: [Panel, OLED, Mini-LED, LCD, Firmware Architecture, Burn-in, Local Dimming, Flicker]
level: intermediate
prerequisites: ["顯示器系統方塊圖入門", "背光 PWM 與 DC dimming 入門", "OLED 燒屏防護三層防線"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-30
---

## 前置知識

換面板不只是換硬體，韌體架構若不跟著變，量產就是一場災難。

同一顆 Scaler，接上 Fast IPS、WOLED、Mini-LED 三種面板，背光驅動、像素響應、壽命管理三者完全不同。LCD 靠背光模組持續發光，液晶分子轉態要時間（GtG 1–10 ms），韌體要管 Overdrive 查表、Variable OD 隨更新率切表、DC dimming 或高頻 PWM（>3000 Hz）過 TÜV Flicker Free（待查證）。OLED 自發光、無背光，有機材料隨累積發光時間與熱能衰減，韌體必須常駐跑 Pixel Shift（每幾分鐘平移 1–2 像素）、Static Logo Dimming（偵測靜態 UI 降光）、ABL（自動亮度限制）、關機後的 Pixel Refresh（清潔週期），少一項就會在 EVT 老化測試就看到烙印。Mini-LED 有數百到數千個獨立調光分區，韌體要即時抓影格直方圖或 APL，算出各分區 PWM Duty，透過 SPI/I2C 丟給 LED Driver IC，核心難點是背光更新時序必須跟 Scaler 的 Vblank/Scanout 同步，否則背光跑在畫面前面或 blooming 擴散。

這篇把三種面板在韌體層面的根本差異拆解，給出抽象化架構與實務 checklist，幫你在專案初期就把面板驅動隔離乾淨，避免 DVT 才發現 OSD 卡頓、Vblank 逾時、認證全軍覆沒。

## 技術核心

### 面板特性對比與韌體責任對照

| 面板類別 | 發光機制 | 韌體核心責任 | 關鍵時序約束 |
|----------|----------|--------------|--------------|
| IPS/VA/TN (LCD) | 背光模組持續發光 + 液晶調變 | Overdrive 查表、Variable OD、DC/PWM 調光、Flicker Free 合規 | OD 表隨 Refresh Rate 切換、PWM 頻率 >3000 Hz、Vblank 內完成 LCD gain 更新（待查證） |
| OLED (WOLED/QD-OLED) | 自發光、有機材料光子疲勞 | Pixel Shift、Static Logo Dimming、ABL、Pixel Refresh、壽命預測 | Pixel Shift 週期性（分鐘級）、ABL 逐幀、Pixel Refresh 關機後數分鐘 |
| Mini-LED (直下式分區) | 數百–數千獨立 LED 分區 | Local Dimming 演算法、分區 PWM Duty 計算、SPI/I2C 批次更新、熱節流 | 分區資料必須在 Vblank 內 DMA 提交、與 LCD gain 同步、溫度回授週期性讀取 |

### 韌體架構抽象化設計

若將背光與面板控制寫成單一共用迴路，OLED 的防護計數器與 Mini-LED 的高頻 Local Dimming 運算會互搶 MCU 週期，導致 OSD 反應遲鈍或 Vblank 逾時。正確做法是建立 **Panel Manager** 抽象層，依面板類型分發專屬 handler，並在 Vblank 中斷以 switch-case 或 function pointer 分派。

以下示意程式碼展示多面板技術驅動與防護分發架構（暫存器地址與 Macro 皆為示意，非實際晶片規格）：

```c
/* ========================================================================== */
/* 示意程式碼：多面板技術驅動與防護分發架構                                        */
/* 註解：暫存器地址與 Macro 皆為示意，非實際晶片規格                                */
/* ========================================================================== */

#include <stdint.h>
#include <stdbool.h>

/* 示意硬體暫存器地址與常數定義 */
#define /* 示意地址，非實際晶片規格 */ SCALER_PANEL_TYPE_REG     0xFA00
#define /* 示意地址，非實際晶片規格 */ SCALER_BACKLIGHT_PWM_REG  0xFA04
#define /* 示意地址，非實際晶片規格 */ OLED_PROTECT_CTRL_REG     0xFB00
#define /* 示意地址，非實際晶片規格 */ MINI_LED_ZONE_DATA_REG    0xFC00

typedef enum {
    PANEL_TYPE_LCD_IPS = 0,
    PANEL_TYPE_OLED_WOLED,
    PANEL_TYPE_MINI_LED_LCD
} Panel_Type_t;

typedef struct {
    Panel_Type_t panel_type;
    uint32_t current_refresh_rate;
    bool blur_reduction_enabled;
} Display_Context_t;

static Display_Context_t g_display_ctx;

/* 初始化面板驅動策略 */
void Panel_Manager_Init(Panel_Type_t type) {
    g_display_ctx.panel_type = type;
    
    /* 寫入 Scaler 面板類型設定（示意地址） */
    // *(__IO uint32_t*)SCALER_PANEL_TYPE_REG = (uint32_t)type;

    if (type == PANEL_TYPE_OLED_WOLED) {
        /* 初始化 OLED 防燒屏保護模組：啟用像素偏移與靜態標誌偵測 */
        // *(__IO uint32_t*)OLED_PROTECT_CTRL_REG |= 0x00000003; 
    } else if (type == PANEL_TYPE_MINI_LED_LCD) {
        /* 初始化 Mini-LED 區域控光演算法與 SPI 雙緩衝區 */
        // MiniLED_Zone_Init_Buffers();
    }
}

/* 每幀 Vblank 觸發的畫質與背光控制回調 */
void Panel_Vblank_Handler(void) {
    switch (g_display_ctx.panel_type) {
        case PANEL_TYPE_LCD_IPS:
            /* LCD 模式：依據當前 Refresh Rate 更新 Variable Overdrive 查表 */
            // Update_Variable_Overdrive_Table(g_display_ctx.current_refresh_rate);
            break;

        case PANEL_TYPE_OLED_WOLED:
            /* OLED 模式：執行背景像素偏移運算（每 N 分鐘平移 1-2 像素） */
            // OLED_Execute_Pixel_Shift();
            /* 檢查靜態 UI 累積發光時間，觸發 ABL 降光 */
            // OLED_Check_Static_Logo_Dimming();
            break;

        case PANEL_TYPE_MINI_LED_LCD:
            /* Mini-LED 模式：更新分區控光 PWM Duty，確保與 Vblank 同步 */
            // MiniLED_Commit_Local_Dimming_DMA();
            break;

        default:
            break;
    }
}
```

### 關鍵時序圖：Vblank 內三種面板的處理流程

```mermaid
%% 圖：Vblank 內三種面板處理流程時序
sequenceDiagram
    participant Vblank as Vblank Interrupt
    participant PM as Panel Manager
    participant LCD as LCD Handler
    participant OLED as OLED Handler
    participant ML as Mini-LED Handler
    
    Vblank->>PM: Panel_Vblank_Handler()
    PM->>LCD: Update_Variable_Overdrive_Table(rate)
    Note right of LCD: 1. 讀取當前 refresh rate<br/>2. 選對應 OD LUT<br/>3. 寫入 Scaler OD registers
    PM->>OLED: OLED_Execute_Pixel_Shift()
    Note right of OLED: 1. 累計分鐘計數器<br/>2. 達門檻則平移 1-2 px<br/>3. 更新 TCON offset registers
    PM->>OLED: OLED_Check_Static_Logo_Dimming()
    Note right of OLED: 1. 影格差分偵測靜態區塊<br/>2. 累計發光時間超閾值<br/>3. 該區塊 PWM duty 降級
    PM->>ML: MiniLED_Commit_Local_Dimming_DMA()
    Note right of ML: 1. 影格直方圖/APL 分析<br/>2. 計算各分區 target duty<br/>3. 雙緩衝 DMA 寫入 LED Driver<br/>4. Vblank 結束前 latch 生效
```

### Mini-LED 分區控光與 Vblank 同步的關鍵點

Mini-LED 的分區資料更新必須在 Vblank 期間完成，否則會出現「背光跑在畫面前面」的 tearing 效應。實務上採用 **雙緩衝區 + DMA** 設計：

1. **前景緩衝區**：正在輸出給 LED Driver IC 的分區 duty 資料
2. **背景緩衝區**：CPU/DSP 計算下一幀的分區 duty
3. **Vblank 進入時**：DMA 將背景緩衝區整塊搬移到前景緩衝區，並觸發 LED Driver IC latch
4. **時序預算**：假設 144 Hz（Vblank 約 0.5–1 ms），576 分區 × 2 bytes = 1152 bytes，SPI 20 MHz 下約 0.46 ms，留有餘裕

### OLED 防燒屏四層防線時序

| 防線 | 觸發條件 | 韌體動作 | 時序 |
|------|----------|----------|------|
| Pixel Shift | 固定週期（如 4 分鐘） | TCON 水平/垂直 offset ±1–2 px | 背景任務，分鐘級 |
| Static Logo Dimming | 偵測到連續 N 幀（如 300 幀）相同高亮區塊 | 該區塊目標亮度降至 50–70% | 逐幀檢查，秒級反應 |
| ABL (Auto Brightness Limiter) | 全螢幕 APL 超過門檻 | 全域亮度上限壓制，保護電流與熱 | 逐幀運算，即時生效 |
| Pixel Refresh | 關機/待機指令、或累計使用時間達門檻 | 全白/全灰掃描、補償像素衰減差異 | 關機後 2–10 分鐘 |

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 專案同時帶三款機種：27 吋 Fast IPS、32 吋 WOLED、32 吋 576-zone Mini-LED。專案初期為趕進度，韌體團隊用單一 `Backlight_Control()` 函式處理所有面板的亮度調整，面板類型只用 `#ifdef` 區隔編譯。

**客訴與產線問題爆發點：**

1. **OLED 機種**：EVT 老化測試 500 小時後，Windows 工作列位置出現明顯殘影。根因：韌體完全沒實作 Pixel Shift 與 Static Logo Dimming，ABL 只在全白畫面觸發，靜態 UI 長時間高亮無保護。
2. **Mini-LED 機種**：賽車遊戲全螢幕高速移動物件時，車尾燈拖出明顯光暈，暗部細節被提亮。根因：Local Dimming 演算法用單幀 max 統計分區 duty，沒有 PSF（點擴散函數）外擴補償，且分區資料更新沒鎖 Vblank，背光比畫面早半幀生效。
3. **IPS 機種**：使用者在 20% 亮度下回報眼睛酸澀，量測確認 PWM 頻率僅 480 Hz，違反 TÜV Flicker Free 3000 Hz 門檻。VRR 切換時（144 Hz → 60 Hz）畫面閃爍一次，根因：背光驅動 IC 電流斜率未隨更新率調整，VRR 切換瞬間電流不穩。

**修正動作：**
- 重構為 Panel Manager 架構，三種面板各自獨立 handler，Vblank 內分派
- OLED 補上四層防線，Pixel Shift 用獨立 timer 觸發，不佔 Vblank 預算
- Mini-LED 改雙緩衝 DMA，分區統計改 percentile 混合 + PSF 外擴，LCD gain 反向補償同步提交
- IPS 低亮度強制切 DC dimming，VRR 切換時背光驅動加入 slew rate 控制

## 新人避坑指南

1. **面板驅動隔離度檢查**：Scaler 韌體中的 PQ 管道與背光調光邏輯必須具備抽象介面。換 panel 供應商時只替換底層 HAL，不影響高層 OSD 邏輯。Code review 時檢查是否有 `#ifdef PANEL_TYPE` 散落在業務邏輯中。
2. **OLED 防烙印機制覆蓋率驗證**：Pixel Shift、Static Logo Dimming、ABL、Pixel Refresh 四項缺一不可。特別要測試突發斷電下 Pixel Refresh 能否安全恢復（NVRAM 記錄進度、下次開機續跑）。
3. **Mini-LED Blooming 抑制與熱節流**：分區控光在極高對比場景（如星空、字幕）必須實測暈光半徑。整合溫度感測器（通常在 LED Driver IC 內建或外掛 NTC），超過 85°C 觸發 Thermal Throttling，分區 duty 漸進降低 1–2%/°C（待查證）。
4. **Flicker-Free 與 VRR 相容性**：低更新率或 PWM 調光下必須實測無肉眼可見閃爍。VRR 範圍內背光驅動電流斜率要隨更新率自適應調整，切換瞬間不產生電流突變。
5. **Vblank 預算管理**：三種面板的 Vblank handler 總執行時間必須 < Vblank 寬度的 70%（留給 Scaler 內部處理）（待查證）。Mini-LED DMA 搬移、OLED 像素偏移計算、LCD OD 表切換都要計入預算。

## 思考題

**問題**：某 576-zone Mini-LED 顯示器在 4K 144 Hz 下開啟 Local Dimming，Vblank 寬度約 0.5 ms。SPI 匯流排時脈 20 MHz，每分區 16-bit duty + 8-bit address = 3 bytes，576 分區共 1728 bytes。純 SPI 傳輸需 1728 × 8 / 20M = 0.69 ms，已超過 Vblank。請問韌體端有哪些優化方向？（答案放 `<details>`）

<details>
<summary>參考答案</summary>

1. **雙緩衝 + DMA**：CPU 準備資料在背景緩衝區，Vblank 時 DMA 搬移到前景緩衝區並觸發 LED Driver latch，CPU 不佔用 Vblank 傳輸時間。
2. **分區分組並行**：將 576 分區分成 4 組，各接獨立 SPI 匯流排或 4-channel LED Driver IC，並行傳輸，單匯流排負載降為 1/4。
3. **差分更新**：只傳輸 duty 變化超過門檻的分區，靜態畫面大幅減少傳輸量。
4. **提高 SPI 時脈**：部分 LED Driver IC 支援 40–80 MHz，視 PCB 佈局與訊號完整性評估。
5. **壓縮編碼**：相鄰分區 duty 差值編碼（Delta encoding）或 Run-Length Encoding，配合 LED Driver 端解碼邏輯。
</details>

## 常見問題

### Q1：OLED 的 Pixel Shift 會不會讓使用者感覺到畫面在動？
A：不會。Pixel Shift 通常每 4–8 分鐘平移 1–2 像素，幅度遠小於視覺解析度極限，且採用橢圓軌跡（Orbit）而非單向平移，避免邊緣產生固定殘影。

### Q2：Mini-LED 的 Local Dimming 關閉後，面板表現等同一般 LCD 嗎？
A：不等同。關閉 Local Dimming 時，所有分區輸出相同 duty（通常對應目標亮度），但 Mini-LED 直下式背光的光學特性（較窄發光角度、較高峰值亮度）仍與側邊入射 WLED 不同，需重新調校 OD 表與 Gamma。

### Q3：LCD 用 DC dimming 就完全沒有 Flicker 了嗎？
A：DC dimming 在極低亮度（< 5–10%）會因 LED 順向電流過低導致色溫飄移、色度偏移，甚至進入非線性區。實務上常用 Hybrid：中高亮度用 DC，低亮度切高頻 PWM（> 3000 Hz）並配合 dithering/FRC 維持灰階表現。

### Q4：OLED 的 ABL 會不會影響 HDR 高光表現？
A：會。ABL 是為了保護面板壽命與電源預算，會在全螢幕高 APL 時壓制峰值亮度。HDR 內容通常 APL 較低（高光佔比小），ABL 觸發較晚。韌體需區分「全螢幕白畫面」與「HDR 高光小區塊」，後者不應被 ABL 過度壓制。

### Q5：面板驅動抽象層會不會增加韌體體積與延遲？
A：函式指針或 switch-case 的開銷極小（幾個指令週期）。真正的體積來自各面板專屬的演算法（Local Dimming、Pixel Shift 等），這部分無論是否抽象都必須存在。抽象層反而讓編譯器能依 SKU 裁剪未用程式碼（link-time optimization）。

## 參考資料

[^1]: Blur Busters, "GtG versus MPRT: Frequently Asked Questions About Pixel Response On Displays", https://blurbusters.com/gtg-versus-mprt-frequently-asked-questions-about-pixel-response-on-displays/
[^2]: TFTCentral, "Why Moving Picture Response Time (MPRT) Specs Can Be Misleading and Where 1ms MPRT is Sometimes Abused", https://tftcentral.co.uk/articles/why-moving-picture-response-time-mprt-specs-can-be-misleading-and-where-1ms-mprt-is-sometimes-abused
[^3]: ASUS / BenQ 公開 OLED 護理與防燒屏功能說明白皮書（公開資訊）
[^4]: VESA DisplayHDR CTS 1.2 Test Specification（會員規格，公開摘要版）
[^5]: TÜV Rheinland, "Flicker-Free Certification Criteria for Displays"（公開認證標準摘要）
[^6]: 研究筆記 notes/2026-11-30-thB-lcd-oled-mini-led-fw-diff.md（本回合技術深度拆解來源）
