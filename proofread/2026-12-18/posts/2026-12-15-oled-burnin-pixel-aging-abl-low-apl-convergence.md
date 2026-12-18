---
title: "OLED 防燒屏進階：像素級老化模型與動態 ABL 三段曲線在低 APL 場景的收斂驗證"
date: 2026-12-15
tags: [OLED, burn-in, ABL, pixel aging, low APL]
level: advanced
prerequisites: ["OLED burn-in 保護：pixel shift、ABL、pixel refresh 的 FW 實作", "3D LUT 動態插值與模式切換：多模式 LUT 載入時序、插值方法與 vblank commit"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-15
---

## 前置知識

OLED 螢幕的每個像素都是自發光的，像一盞小燈泡。同一個位置長期顯示靜態高對比內容（作業系統工作列、遊戲 HUD、品牌 Logo），那幾個像素就會一直亮、一直老，亮度先衰退，畫面就留下殘影，這就是燒屏（burn-in）。

FW 目前常見的做法是動態 ABL（Auto Brightness Limiter，自動亮度限制）：依全螢幕平均亮度（APL，Average Picture Level）整體降壓。但這有個盲點——暗場景（低 APL）時，局部靜態亮點仍可能持續過亮，全螢幕平均看不出來，局部像素卻在加速老化。

本篇要講的是更進階的做法：在 FW 層建立像素級老化累計模型，把每個像素（或區塊）的亮度×時間應力記下來，再依老化狀態動態調整 ABL 三段曲線（低／中／高 APL），並驗證低 APL 場景下曲線是否收斂。先打個比方：舊做法是「看全班平均分數決定大家要不要補課」，新做法是「針對每個學生的弱點單獨補課，並確認補課後分數不再波動才結束」。

第一次出現的英文術語：OLED（有機發光二極體，Organic Light-Emitting Diode）、APL（平均畫面亮度）、ABL（自動亮度限制）、burn-in（燒屏）、pixel shift（像素位移）、pixel refresh（像素刷新，關機後面板自行清潔的程序）、vblank（垂直消隱期，畫面更新間隙）。

## 技術核心

### 定義與整體流程

像素級老化模型的定義：將每個像素或區塊的歷史亮度與時間累計為應力值（stress_accum），再映射為老化等級（age_level，0~3）。老化等級越高，該區域越容易燒屏，FW 應主動降低該區域的驅動亮度或觸發保護機制。

整體防線以老化風險分數為中心調度，三層防線（pixel shift、ABL、pixel refresh）不再各自為政：

```mermaid
%% 圖：OLED 防燒屏三層防線與老化風險分數調度
flowchart TD
    A[幀進入：計算 APL 與區域亮度] --> B[像素老化表累計 stress_accum]
    B --> C{老化風險分數？}
    C -->|高| D[啟動 pixel shift / logo dimming]
    C -->|中| E[動態 ABL 三段曲線降壓]
    C -->|低| F[維持正常亮度]
    D --> G[收斂驗證：連續 N 幀變化 < epsilon]
    E --> G
    F --> G
    G -->|收斂| H[退出動態調整，鎖定曲線]
    G -->|未收斂| I[繼續微調 ABL 增益]
    I --> E
```

### 示意暫存器位址表

下表為示意程式碼使用的位址，**非實際晶片規格**，實際開發須對照 panel vendor NDA datasheet。

表 1．OLED 防燒屏示意暫存器位址（示意位址，非實際晶片規格）

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0x10 | 1 byte | DDC_CI_VCP_BRIGHTNESS | 已查證：MCCS VCP 0x10 Brightness，ddcutil 可對照 | 0x00~0xFF |
| 0x2F00 | 1 byte | OLED_REG_ABL_CTRL | 示意位址，非實際晶片規格；ABL 三段增益寫入 | 0x00~0xFF |
| 0x2F04 | 1 byte | OLED_REG_AGE_RESET | 示意位址，非實際晶片規格；老化表重置 | 0x01 |

### 韌體修正原始碼

以下為示意程式碼，暫存器位址與 Macro 名稱非出自公開 datasheet，標註 `/* 示意位址，非實際晶片規格 */`；DDC/CI VCP 0x10 亮度控制為 MCCS 公開定義（ddcutil 文件可對照），其餘 OLED 專屬行為為示意。

```c
/* OLED 防燒屏：像素級老化模型與動態 ABL 三段曲線（低 APL 收斂驗證） */
/* 示意位址，非實際晶片規格 */

#define OLED_AGE_UPDATE_INTERVAL_MS   1000   /* 每秒累計一次像素應力 */
#define OLED_ABL_LOW_APL_THRESHOLD    20     /* 低 APL 門檻（%） */
#define OLED_ABL_HIGH_APL_THRESHOLD   70     /* 高 APL 門檻（%） */
#define OLED_ABL_CONVERGE_EPSILON     2      /* 收斂門檻：連續幀亮度變化 < 2% */
#define OLED_ABL_CONVERGE_FRAMES      8      /* 連續幀數達標才判收斂 */

/* 像素級老化累計表（示意：實際應依 panel vendor NDA 規格分配 SRAM/NVRAM） */
typedef struct {
    uint32_t stress_accum;      /* 應力累計值（cd·h 對應單位） */
    uint32_t brightness_hist;   /* 亮度歷史 EMA */
    uint8_t  age_level;         /* 老化等級 0-3 */
} oled_pixel_age_t;

/* 示意位址，非實際晶片規格 */
#define OLED_AGE_TABLE_ADDR   0x1000

/* 動態 ABL 三段曲線參數 */
typedef struct {
    uint8_t  low_apl_gain;      /* 低 APL 段增益 */
    uint8_t  mid_apl_gain;      /* 中 APL 段增益 */
    uint8_t  high_apl_gain;     /* 高 APL 段增益 */
    uint8_t  knee_low;          /* 低→中 轉折點 */
    uint8_t  knee_high;         /* 中→高 轉折點 */
} oled_abl_curve_t;

/* 已查證：DDC/CI VCP 0x10 為亮度控制（MCCS 公開定義，ddcutil 文件可對照）；
   以下 OLED 專屬暫存器為示意，非實際晶片規格。 */
#define DDC_CI_VCP_BRIGHTNESS   0x10   /* 已查證：MCCS VCP 0x10 Brightness */
#define OLED_REG_ABL_CTRL       0x2F00 /* 示意位址，非實際晶片規格 */
#define OLED_REG_AGE_RESET      0x2F04 /* 示意位址，非實際晶片規格 */

/* 像素應力累計：依當前幀 APL 與區域亮度更新老化表 */
void oled_age_accumulate(const uint16_t *frame_luma, uint32_t width, uint32_t height)
{
    uint32_t apl = compute_average_luma(frame_luma, width, height); /* 全螢幕平均 APL */
    uint32_t i;

    for (i = 0; i < width * height; i++) {
        /* 應力 = 亮度 × 時間，低 APL 下仍累計，避免暗場靜態內容被忽略 */
        oled_age_table[i].stress_accum += frame_luma[i] * OLED_AGE_UPDATE_INTERVAL_MS;
        oled_age_table[i].brightness_hist = ema_update(
            oled_age_table[i].brightness_hist, frame_luma[i], 0.1f);
        oled_age_table[i].age_level = age_level_from_stress(oled_age_table[i].stress_accum);
    }
}

/* 動態 ABL 三段曲線：低 APL 段採保守斜率，避免暗場震盪 */
uint8_t oled_abl_compute_gain(uint8_t apl, const oled_abl_curve_t *curve)
{
    if (apl < curve->knee_low) {
        /* 低 APL：保守增益，減少來回擺盪 */
        return curve->low_apl_gain;
    } else if (apl < curve->knee_high) {
        return curve->mid_apl_gain;
    } else {
        return curve->high_apl_gain;
    }
}

/* 收斂驗證：連續 N 幀亮度變化小於 epsilon 才判定收斂 */
bool oled_abl_is_converged(uint8_t prev_gain, uint8_t curr_gain, uint32_t *converge_cnt)
{
    if (abs((int)prev_gain - (int)curr_gain) < OLED_ABL_CONVERGE_EPSILON) {
        (*converge_cnt)++;
    } else {
        *converge_cnt = 0;
    }
    return *converge_cnt >= OLED_ABL_CONVERGE_FRAMES;
}

/* vblank 安全提交：雙緩衝切換，避免畫面閃爍（示意位址，非實際晶片規格） */
void oled_abl_commit_vblank(const oled_abl_curve_t *curve)
{
    /* 等待 vblank 邊緣後再寫入 ABL 參數，避免撕裂 */
    wait_for_vblank();
    scaler_write_register(OLED_REG_ABL_CTRL, curve->low_apl_gain);
    scaler_write_register(OLED_REG_ABL_CTRL + 1, curve->mid_apl_gain);
    scaler_write_register(OLED_REG_ABL_CTRL + 2, curve->high_apl_gain);
}
```

> **注意**：上述 `OLED_REG_ABL_CTRL`、`OLED_REG_AGE_RESET`、`OLED_AGE_TABLE_ADDR` 均為示意位址，非實際 RTD／Novatek／MStar 規格；實際位址須查閱 scaler SDK 與 panel vendor NDA 文件。DDC/CI VCP 0x10 為 MCCS 公開定義，已查證；OLED 面板上的實際執行時序與 settle time 待查證。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 OLED 顯示器機種在 DVT 階段收到客訴：長期顯示靜態高對比內容（作業系統工作列、遊戲 HUD、品牌 Logo）後，螢幕出現局部殘影與亮度不均。FW 端目前僅依全螢幕平均亮度（APL）執行動態 ABL，低 APL 場景下三段曲線（低／中／高 APL）收斂不足，導致局部像素持續過亮，加速有機發光層老化，最終形成燒屏。

量測現象：在低 APL 暗場景下，亮度數值來回擺盪，未見穩定下降；靜態 Logo 區域長時間顯示後，局部 ΔE 與亮度不均明顯高於鄰近區域。

協定層分析：FW 缺乏 per-pixel 或 per-block 的應力／亮度歷史累計，無法知道哪些區域已過度老化；動態 ABL 三段曲線在低 APL 下缺乏收斂驗證機制，沒有穩定性門檻或 CRC 影子比較來確認曲線已收斂；pixel shift、ABL、pixel refresh 各自為政，缺少以老化風險分數為中心的統一調度。

## 新人避坑指南

1. **老化累計表別直接寫 NVRAM**：每秒累計一次，直接寫快閃記憶體會快速耗盡寫入壽命。應先放 SRAM，定期（例如關機前或閒置時）以 wear-leveling 方式寫回 NVRAM，這點在量產前必須確定。
2. **ABL 參數提交綁定 vblank**：在畫面途中切換 ABL 曲線會造成畫面閃爍或撕裂，必須等 vblank 邊緣後再寫入暫存器，並用雙緩衝避免半新半舊。
3. **收斂門檻不可硬編碼**：epsilon 與連續幀數需依實機色度計量測後標定，不同 panel 老化特性不同，拿來即用一定出問題。
4. **pixel refresh 執行期間禁止斷電**：需加上看門狗與狀態回報，避免使用者在清潔過程中拔電源導致面板狀態異常。
5. **示意位址別當真**：程式碼中的 `0x2F00` 等均為示意，非實際晶片規格，實際開發須對照 NDA datasheet。

## 思考題

OLED 面板的像素級老化模型，若要把 Arrhenius 參數與冪次律係數寫進 FW，這兩組係數應該從哪份文件取得？若 panel vendor 只給 NDA datasheet，FW 團隊該如何在不違反 NDA 的前提下完成標定？（答案不給，請自行查 Spec 與廠商文件。）

## 常見問題

### 為什麼不直接用全螢幕 APL 做 ABL，還要搞像素級老化模型？
全螢幕 APL 是平均值，暗場景下的局部靜態亮點會被平均掉，FW 看不出哪些像素過度老化。像素級模型能精確定位高風險區域，避免燒屏。

### 低 APL 下 ABL 三段曲線收斂不足，會有什麼實際後果？
亮度來回擺盪，局部像素持續過亮，加速有機發光層老化，最終形成燒屏，導致客退。

### pixel refresh 約要執行多久？
依公開 FAQ，ASUS 與 BenQ 的 OLED 顯示器 pixel refresh / pixel cleaning 約需 6 分鐘，期間不可斷電[^1][^2]。細節仍依實機驗證，標「待查證」。

## 參考資料

[^1]: ASUS 支援，「[LCD Monitor] ASUS OLED Monitor Protection Mechanism & Warranty Service」，Last Update 2026/02/24，https://www.asus.com/global/support/faq/1048131/（官方 FAQ；Pixel Shift、Screen Saver、Pixel Cleaning 約 6 分鐘、Adjust Logo Brightness）
[^2]: BenQ 支援，「How can I protect BenQ OLED monitor against image burn-in?」，01-19-2026，https://www.benq.com/en-us/support/faq/0125018.html（官方 FAQ；Pixel Refresh 約 6 分鐘、Idle Dimmer、Logo Dimming、Pixel Shift）
[^3]: VESA，「VESA Brings Clarity to Motion Blur in Digital Displays with New Compliance Test Specification and Logo Program」，2022-08-22，https://www.vesa.org/featured-articles/vesa-brings-clarity-to-motion-blur-in-digital-displays-with-new-compliance-test-specification-and-logo-program/（官方；ClearMR 主要講 motion blur，與 burn-in 無直接關聯，僅供 OLED panel 認證背景參考）
[^4]: ddcutil，https://www.ddcutil.com/（非官方／社群工具；VCP 0x10 Brightness 為 MCCS 公開定義，已查證；OLED 專屬行為待查證）

待查證項目：
- 像素級老化模型的 Arrhenius 參數與冪次律係數（依 panel vendor NDA datasheet，公開來源未見，標「待查證」）。
- 動態 ABL 三段曲線的精確門檻值（knee_low／knee_high／gain）與低 APL 收斂 epsilon，需依實機色度計量測後確定（待查證）。
- DDC/CI VCP 0x10 亮度控制在 OLED 面板上的實際執行時序與 settle time（MCCS 公開定義已查證，OLED 專屬行為待查證）。
- pixel refresh 約 6 分鐘的執行條件與斷電防護細節（已見 ASUS／BenQ 公開 FAQ，細節仍依實機驗證，標「待查證」）。
