---
title: "LCD、OLED 與 Mini-LED 韌體架構差異：從防烙印到分區控光實戰"
date: 2026-11-30
tags: [LCD, OLED, Mini-LED, Firmware, Local Dimming, Burn-in]
level: intermediate
prerequisites: ["顯示器底層背光與驅動基礎"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-30
---

## 前置知識

在顯示器韌體開發中，不同的面板技術（Panel Technology）決定了 Scaler（影像處理晶片）底層驅動架構的天花板。如果把傳統液晶面板（LCD，包含 IPS、VA、TN）比喻為「隔著百葉窗看背光燈箱」，那麼 OLED 就像是「數百萬個會自己發光的小燈泡」，而 Mini-LED 則是「把背光燈箱細分成數千個可獨立調光的超小燈泡陣列」。

這三種技術在物理特性上有巨大差異，導致韌體在時序控制、畫質處理管線（Picture Quality Pipeline）與硬體防護機制上必須完全分流：
- **LCD 樣品保持與液晶響應**：依賴背光模組（WLED / KSF / QD）持續發光，液晶分子轉態需要灰階反應時間（GtG，Gray-to-Gray）。韌體需實作精準的 Overdrive（OD）加速表與 Variable OD，並透過直流調光（DC Dimming）或高頻脈衝寬度調變（PWM，> 3000 Hz）確保符合 TÜV Flicker Free 規範[^1][^5]。
- **OLED 自發光與光子疲勞**：無獨立背光，自發光畫素之有機發光材料隨著發光時間與累積熱能產生亮度衰減。韌體必須常駐執行像素偏移（Pixel Shift / Orbit）、靜態標誌降光（Static Logo Dimming）、自動亮度限制（ABL）以及關機後的畫素重置／清潔週期（Pixel Refresh / Cleaning Cycle）[^4]。
- **Mini-LED 分區直下式背光**：擁有數百至數千個獨立調光分區（Local Dimming Zones）。韌體需即時計算畫面直方圖或平均亮度（APL，Average Picture Level），運算各分區的 LED PWM Duty，並透過 SPI 或 I2C 匯流排快速更新 LED Driver IC。核心難點在於背光更新時序（Backlight Sync）必須與 Scaler 的 Vblank / Scanout 同步，避免「背光跑在畫面前面」或光暈（Blooming）擴散[^2][^3]。

---

## 技術核心

### 多面板韌體架構與資料流分發

為了支援多面板平台，韌體架構必須將高層 OSD 邏輯與底層硬體驅動解耦。當 Scaler 收到輸入源訊號後，會依據當前掛載的面板類型分發至對應的控制管線：

```mermaid
%% 圖：多面板韌體控制架構與資料流
graph TD
    Input[Input Source / Scaler Pipeline] --> PanelCheck{Panel Type Check}
    PanelCheck -->|IPS / VA LCD| LCDRoute[Variable Overdrive & PWM / DC Dimming]
    PanelCheck -->|WOLED / QD-OLED| OLEDRoute[Pixel Shift & Static Logo Dimming & ABL]
    PanelCheck -->|Mini-LED LCD| MiniLEDRoute[Local Dimming Zones & Vblank DMA Sync]
    LCDRoute --> Output[Panel Output]
    OLEDRoute --> Output
    MiniLEDRoute --> Output
```

### 關鍵暫存器與驅動控制邏輯

以下為支援多面板架構的底層 C 語言示意程式碼，示範如何依據面板類型初始化防護機制與在 Vblank 執行對應回調：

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

| 面板類型 | 核心驅動難點 | 韌體防護或加速策略 | 典型失效與客訴模式 |
| :--- | :--- | :--- | :--- |
| **IPS / VA LCD** | 液晶響應時間長、低亮度 PWM 閃爍 | Variable Overdrive、高頻 PWM 或 DC 調光 | 拖影（Ghosting）、視覺疲勞 |
| **WOLED / QD-OLED** | 有機發光材料衰減、無背光控制 | Pixel Shift、ABL、Static Logo Dimming、Pixel Refresh | 局部殘影、永久性烙印（Burn-in） |
| **Mini-LED LCD** | 數百區 Local Dimming 與 Vblank 同步 | SPI/I2C DMA 雙緩衝區更新、APL 計算 | 暈光（Blooming）、過衝（Overshoot） |

---

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 廠在進行新一代多面板平台（同時支援 Fast IPS、WOLED 與 Mini-LED 背光機種）的韌體架構重構時，專案團隊發現原有的單一背光與驅動控制邏輯在面對不同面板技術時遭遇嚴重的水土不服，導致 EVT 階段測試全面卡關：

1. **OLED 機種**：在長時間靜態辦公桌機介面（如 Windows 工作列、Office 視窗邊框）下，內部測試回報局部殘影明顯，而韌體缺乏自動像素偏移（Pixel Shift）與靜態標誌降光（Static Logo Dimming）常駐排程，導致老化測試提早出現輕微烙印[^4]。
2. **Mini-LED 機種**：在全螢幕高速移動物件場景（如賽車遊戲）中，分區控光演算法反應不及，背光動態 PWM Duty 調整與液晶 GtG 響應產生時間差，造成嚴重的過衝與光暈擴散。
3. **IPS/VA 傳統背光機種**：在低亮度下使用低頻 PWM 調光時，量測發現明顯可感閃爍，引發內部人員視覺疲勞，且切換 VRR 時因背光驅動電流不穩導致畫面閃爍。

根本原因在於原架構將所有面板控制寫成單一共用迴路，OLED 的防護計數器與 Mini-LED 的高頻 Local Dimming 運算互相搶佔 MCU 週期，造成 Vblank 逾時（Timeout）與 OSD 反應遲鈍。

---

## 新人避坑指南

1. **切勿共用背光與畫質控制迴路**：在 Scaler 韌體設計中，必須將 IPS/VA、OLED 與 Mini-LED 的 PQ 邏輯透過抽象介面（HAL）隔離，切換 panel 時僅載入對應的驅動模組。
2. **嚴格保護 OLED 背景排程**：OLED 的 Pixel Refresh 與 Pixel Shift 必須在背景 Task 或低優先權定時器中穩健執行，且斷電前必須將累積的發光時間與磨損計數寫入 NVRAM，避免重開機後計數歸零。
3. **確保 Mini-LED DMA 更新與 Vblank 同步**：分區控光的 PWM 資料寫入必須透過 DMA 並在 Vblank 期間觸發，絕不可在主迴路中用軟體迴路輪詢寫入，否則極易造成畫面撕裂與光暈閃爍。

---

## 思考題

當 OLED 面板在關機時觸發長達數分鐘的 Pixel Refresh（畫素清潔）週期，若使用者在執行途中強制拔除電源插頭，韌體該如何設計防護機制以避免面板出現局部亮度不均或記憶體損壞？

<details>
<summary>點擊查看提示與方向</summary>
韌體在進入 Pixel Refresh 前應設定專屬的 NVRAM 旗標（Flag）；清潔完成後才清除該旗標。若未完成清潔即遭斷電，開機引導程式（Bootloader）在檢測到未完成旗標時，應在下次開機或進入待機（Standby）時優先補足清潔程序，並在 UI 上給予適當提示，同時保護記憶體狀態一致性。
</details>

---

## 常見問題

### 為什麼 Mini-LED 會有明顯的光暈（Blooming）現象？
Mini-LED 透過將背光劃分為數百至數千個獨立控光分區（Zones），但背光的實體點光源擴散函數（PSF，Point Spread Function）遠大於液晶畫素的精細度。當暗背景上有極亮物件時，周圍背光分區必須提高亮度，光線溢出到相鄰暗區就會形成光暈。韌體端需透過演算法進行反向補償與空間濾波，並結合液晶透過率（LC Gain）進行聯合壓制。

### TÜV Flicker Free 規範對背光韌體有什麼具體要求？
TÜV Rheinland Flicker Free 認證要求在所有亮度調整範圍內（特別是 0% 至 100% 亮度），背光不得產生肉眼或儀器可測得的可感閃爍。傳統低頻 PWM 調光（如 200 Hz 至 500 Hz）極易產生干擾條紋，因此現代高階韌體多採用高頻 PWM（> 3000 Hz）或改用直流調光（DC Dimming），並在低亮度時採取混合調光（Hybrid Dimming）策略（待查證）。

---

## 參考資料

- [^1] VESA ClearMR Compliance Test Specification. https://vesa.org/featured-articles/vesa-brings-clarity-to-motion-blur-in-digital-displays-with-new-compliance-test-specification-and-logo-program/
- [^2] Blur Busters：GtG versus MPRT: Frequently Asked Questions About Pixel Response On Displays. https://blurbusters.com/gtg-versus-mprt-frequently-asked-questions-about-pixel-response-on-displays/
- [^3] TFTCentral：Why Moving Picture Response Time (MPRT) Specs Can Be Misleading and Where 1ms MPRT is Sometimes Abused. https://tftcentral.co.uk/articles/why-moving-picture-response-time-mprt-specs-can-be-misleading-and-where-1ms-mprt-is-sometimes-abused
- [^4] ASUS / BenQ 公開 OLED 護理與防烙印功能說明白皮書。https://www.asus.com/global/support/faq/1048131/
- [^5] TÜV Rheinland Flicker Free Certification Standards. https://www.certipedia.com/keywords/1830
