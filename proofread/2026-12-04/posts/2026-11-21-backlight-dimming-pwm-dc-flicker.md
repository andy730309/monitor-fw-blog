---
title: "低亮度螢幕在閃、滑桿拉一半就卡？背光 PWM 與 DC dimming 入門"
date: 2026-11-21
tags: [backlight, PWM, DC dimming, flicker, 調光, TÜV]
level: beginner
prerequisites: ["顯示器系統方塊圖入門：Scaler、T-CON、Panel、Backlight、PD、Hub 是怎麼分工的？"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: foundations
sources_checked: 2026-11-21
blueprint_id: "1-11"
---

## 前置知識

畫面再漂亮，背光不亮、亂亮、一直閃，使用者只會覺得「這台螢幕有問題」。背光（backlight）是 LCD 背後的 LED 光源，亮度調節靠「調光」（dimming）。你可以把調光想成水管的兩個閥門：一個是「把水關小一點」（DC dimming，連續調電流），另一個是「快速開關水龍頭，用開的時間比例決定流量」（PWM，Pulse Width Modulation，脈波寬度調變）。兩個閥門各有各的毛病：關小水壓，遠端的水柱會不穩（低電流下 LED 不均）；快速開關，旁邊的人會覺得燈在抖（flicker，閃爍）。

本篇搞懂三件事：背光亮度是怎麼被控制的、PWM 頻率跟 flicker 什麼關係、FW 拿到 host 的亮度指令後要盯哪幾個地方。PWM 頻率與 bit depth 的物理耦合、dithering/FRC 拍頻是進階主題，本系列已有兩篇專文（[低亮度 banding、beat 條紋、量測波動？背光 PWM 頻率與 bit depth 的三個取捨](posts/2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md) 與 [Mini-LED PWM 與 FRC 拍頻](posts/2026-11-14-backlight-pwm-frequency-bit-depth-dithering-frc.md)），本文只補入門，不重寫。

## 技術核心

**定義先講清楚**：調光就是控制流過 LED 的「平均電流」，平均電流決定平均亮度。PWM 用固定電流＋快速開關改 duty cycle（佔空比，一個週期內導通的時間比例）；DC dimming 直接連續改電流大小；hybrid 兩者混用。FW 的責任不是「把數字寫進暫存器」，而是把亮度指令翻譯成正確的 duty／電流、選對模式、顧好模式交接。

### 三條調光路徑與亮度指令的流程

```mermaid
%% 圖：亮度指令到背光輸出的調光流程
flowchart TD
    A[亮度指令 OSD / DDC VCP 0x10] --> B[感知映射 CIE 1931]
    B --> C{模式選擇 hybrid}
    C -->|高亮度| D[DC dimming 調電流]
    C -->|低亮度| E[PWM 調 duty]
    D --> F[duty 下限與交接遲滯]
    E --> F
    F --> G[背光 LED 平均亮度]
```

圖 1．亮度指令到背光輸出的調光流程

整塊地圖先比較三條路徑：

| 路徑 | 做法 | 優點 | 缺點 |
|---|---|---|---|
| PWM dimming | 固定電流、快速開關，改 duty cycle | 效率高、全亮度範圍色一致性較好 | 頻率不夠高會可見閃爍；極低 duty 受最小 on-time 限制 |
| DC（analog）dimming | 連續調整恆定電流大小 | 無開關波形，理論上無 temporal flicker | 低電流下 LED 發光不均、個別晶粒亮起來 |
| hybrid（DC＋PWM） | 高亮度用 DC、低亮度切 PWM | 想同時拿兩者好處 | 模式交接處要做平滑，否則跳變 |

表 1．三條調光路徑比較（前兩列出處見參考資料[^1]，hybrid 列為個人經驗推論＋進階文[^5]）

### PWM 的效率例子與 DC 的代價

Newhaven Display 的公開文章給了一個很好懂的例子：某型號顯示器標稱 LED 驅動電流 120 mA、對應典型亮度 50 NIT；改成用 5 倍電流（600 mA）只導通 1/5 的時間，平均電流還是 120 mA、平均亮度一樣，但人眼感受到的亮度更接近高峰值的狀態[^1]。同一份文章也說，這樣平均功耗可以至少砍一半[^1]。

DC dimming 的代價，同一份文章寫得很直白：用 DC 電流調亮度時，電流一低，「個別 LED 發光體開始變得可見，背光看起來不均勻」[^1]。低亮度不均勻先查是不是踩到這個區，不要直接退面板。

### flicker 與認證的驗收語言

flicker（閃爍）是光的時間性變化被人眼感知的結果，兩件事決定會不會被看到：

1. **頻率**：頻率低到某個程度，人眼直接看到明暗交替。Newhaven 引的例子是電影每秒 24–30 張，靠視覺暫留（persistence of vision）看起來是連續的[^1]——反過來講，背光開關頻率如果低到接近這個量級，就會被看成在閃。
2. **調變深度與波形**：頻率夠高但 duty 極低、或波形有低頻包絡（例如 dithering/FRC 的拍頻），仍然可能被感知。這部分的頻率與 bit depth 取捨、拍頻消除見進階兩篇[^5]，本文不重複。

認證端的公開基準：TÜV Rheinland 的 Flicker Free（certipedia keyword 1830）說明是，在多種亮度設定下，**0–3000 Hz** 範圍內沒有該標準定義的可見與不可見 flicker[^2]。這給了 FW 一個很實際的驗收語言：不是「PWM 頻率越高越好」一句話帶過，而是「在所有亮度設定下、0–3000 Hz 檢測範圍內」都要過。

> 注意：不要把單一晶片廠的應用建議（例如 Newhaven 的重複頻率大於 100 Hz、不大於 1,000 Hz[^1]）當成認證門檻。那是該廠對自己產品的應用建議，驗證目的不同；量產機種以認證實驗室的測試規範為準。

### FW 的角色：映射、下限、模式管理

host 端的亮度有兩條常見進來的路：OSD 按鍵，與 DDC/CI（MCCS 的 VCP code 0x10 亮度，屬公開定義；ddcutil setvcp 文件的範例就是 `ddcutil setvcp 10 50`，先前回合另依 ddcutil 文件與 MCCS 查證[^6]）。FW 拿到 0–100 或 0–max 的亮度值後，要做三件事：

1. **映射**：亮度值 → 感知線性的 duty／電流。Linux kernel 的 PWM backlight driver 內建用 CIE 1931 lightness 公式產生預設亮度表（`Y = (L*/903.3)` 若 L* ≤ 8，`Y = ((L* + 16)/116)^3` 否則），把線性的 PWM duty 變成人眼感覺線性的亮度[^3]。這就是「為什麼 OSD 亮度滑桿中間值看起來不是一半亮」的根因——沒做感知映射，使用者會覺得滑桿前半段變化劇烈。
2. **下限保護**：PWM 有最小 on-time，duty 不能無限小。kernel 的 `pwm_bl.c` 用 `lth_brightness`（lowest threshold brightness）把 duty 墊在下限上，公式是 `duty = level × (period − lth) / scale + lth`[^3]。沒有這層，最低幾階亮度會因為脈衝太窄而點不亮或閃爍。
3. **模式管理**：選 PWM、選 DC 還是 hybrid，切換時做遲滯（hysteresis）與斜率限制，避免在臨界亮度附近反覆跳模式；切換瞬間 duty 與電流的交接要有重疊區間，不能一個先關、另一個還沒上來。

另有兩個 kernel 原始碼裡公開、量產也用得上的細節：

- `max_brightness` 的預設值上限是 4096 階——原始碼註解寫「一旦有 4096 階，再高就沒意義了，互動滑桿與動畫都吃不到」[^3]。亮度階數不是越多越好，要跟 PWM 解析度、dithering 策略一起看（進階文主題）。
- **關 PWM 不等於輸出會停在 inactive 狀態**。`pwm_bl.c` 的註解明講：如果板子上沒有 enable GPIO 也沒有 regulator，就必須保持 PWM 開著、duty 設 0，才能保證輸出是穩定的非激發態[^3]。這條直接對應模式切換與關機路徑：只「把 PWM disable」，輸出可能停在任意狀態。

### 修正程式碼：映射、下限、交接

以下程式碼的暫存器 Macro 與常數都是示意，用來說明控制流程，不是任何真實 Scaler 晶片或背光驅動 IC 的規格。

```c
/* 示意地址，非實際晶片規格 */
#define BL_MODE_CTRL            0x0300u  /* 示意：背光模式選擇 */
#define BL_MODE_DC              0x0u
#define BL_MODE_PWM             0x1u
#define BL_DUTY_REG             0x0304u  /* 示意：PWM duty */
#define BL_CURRENT_REG          0x0308u  /* 示意：DC 恆流設定 */
#define BL_ENABLE_GPIO_BIT      (1u << 0)/* 示意：背光 enable */
#define BL_PWM_STATUS_BIT       (1u << 1)/* 示意：PWM 輸出狀態 */

/* 示意 Macro，非實際晶片 SDK */
#define Scaler_Read_Register_Byte(addr)  示意_讀取(addr)
#define Scaler_Write_Register_Byte(a, v) 示意_寫入((a), (v))

typedef enum { BL_DIM_PWM = 0, BL_DIM_DC, BL_DIM_HYBRID } bl_dim_mode_t;

/* 示意：感知映射表。實務可用 CIE 1931 lightness 公式產生，
   Linux pwm_bl.c 的 cie1931() 是公開可參考的實作（已查證）[^3] */
static const uint16_t bl_level_to_duty[BL_MAX_LEVEL + 1] = { /* 示意表 */ 0 };

#define BL_DC_PWM_CROSSOVER_PCT  30u  /* 示意：30% 以上走 DC，以下走 PWM */
#define BL_CROSSOVER_HYST_PCT     5u  /* 示意：切模式遲滯 5%，避免臨界抖動 */

static void backlight_apply(uint8_t brightness /* 0..BL_MAX_LEVEL */)
{
    uint16_t duty  = bl_level_to_duty[brightness];
    uint16_t pct   = (uint16_t)((uint32_t)brightness * 100u / BL_MAX_LEVEL);
    static uint8_t cur_mode = BL_DIM_PWM;
    static uint8_t cur_pct  = 0;

    /* 1. 模式選擇：加遲滯，不要在門檻附近來回跳 */
    if (cur_mode == BL_DIM_PWM &&
        pct > BL_DC_PWM_CROSSOVER_PCT + BL_CROSSOVER_HYST_PCT) {
        cur_mode = BL_DIM_DC;
    } else if (cur_mode == BL_DIM_DC &&
               pct < BL_DC_PWM_CROSSOVER_PCT - BL_CROSSOVER_HYST_PCT) {
        cur_mode = BL_DIM_PWM;
    }

    /* 2. 最小 duty 下限：PWM 有最小 on-time，太窄的脈衝點不亮還會閃。
          概念對應 Linux pwm_bl.c 的 lth_brightness（已查證）[^3] */
    if (duty < BL_MIN_DUTY)            /* BL_MIN_DUTY 示意，實測標定 */
        duty = BL_MIN_DUTY;

    /* 3. 交接：先讓新路徑上來，再收掉舊路徑（示意順序，實際時序查背光 IC spec） */
    if (cur_mode == BL_DIM_DC) {
        Scaler_Write_Register_Byte(BL_CURRENT_REG, /* 示意 */ duty >> 4);
        Scaler_Write_Register_Byte(BL_MODE_CTRL, BL_MODE_DC);
    } else {
        Scaler_Write_Register_Byte(BL_MODE_CTRL, BL_MODE_PWM);
        Scaler_Write_Register_Byte(BL_DUTY_REG, duty);
    }

    /* 4. enable GPIO 先開、PWM 維持輸出（不要只 disable PWM，
          否則輸出狀態不保證，參考 pwm_bl.c 註解[^3]） */
    uint8_t ctrl = Scaler_Read_Register_Byte(BL_MODE_CTRL);
    Scaler_Write_Register_Byte(BL_MODE_CTRL, ctrl | BL_ENABLE_GPIO_BIT);

    cur_pct = pct;
}
```

DDC/CI 部分：host 端 `ddcutil setvcp 10 <n>`（VCP code 0x10 亮度）是 MCCS 公開定義，ddcutil 官方文件的 setvcp 範例即以 feature 10 當亮度操作[^6]；上面的 `backlight_apply()` 是 scaler 端接收該值之後的示意映射，暫存器全部是示意。DC/PWM 切換門檻、遲滯、`BL_MIN_DUTY` 的實際數值要依背光驅動 IC datasheet 與實測標定（需 NDA 或實測，本文不給死數字）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某款 monitor 在 DVT 階段收到三類回饋，看起來互不相干：

1. 辦公室用戶反映「低亮度時螢幕在閃」，手機拍照拍不出來，但餘光盯著螢幕很不舒服。送預測試，TÜV Flicker Free 測試項在某個亮度設定下 fail。
2. 低亮度（10% 以下）時背光不均，角落一塊塊暗斑；量產端以為是面板不良，換料也一樣。
3. 從 OSD 把亮度從 100 拉到 0 的過程中，畫面「卡一下」才繼續變暗；示波器上看是調光模式切換的瞬間 duty 與電流交接沒接好。

三個現象指向同一件事：FW 把「亮度」當成單一數字在寫，沒有區分背光驅動的模式（PWM / DC）、沒有管理模式切換的接縫，也沒有把 flicker 當成驗收條件。症狀一量出來是 PWM 頻率與 duty 下限的問題，症狀二查到是 DC 低電流不均[^1]，症狀三是 hybrid 交接沒做遲滯——三個根因都不在面板。

## 新人避坑指南

- **先確認調光架構**：純 PWM、純 DC 還是 hybrid；查背光驅動 IC 的公開 datasheet，確認支援哪些模式。
- **亮度映射要做感知線性**（CIE 1931 lightness 或實測校正表），不要把 OSD 亮度線性寫進 duty[^3]。
- **PWM 最小 on-time 要有 duty 下限**，最低幾階不能只是把 duty 除到 0[^3]。
- **模式切換加遲滯與斜率限制**，切換瞬間先讓新路徑上來再收舊路徑，否則滑桿中段會卡一下。
- **關背光／suspend 路徑不要只 disable PWM**：沒有 enable GPIO/regulator 時要維持 PWM 輸出、duty 設 0[^3]。
- **flicker 驗收語言用 TÜV Flicker Free**：多亮度設定、0–3000 Hz 範圍內無可見與不可見 flicker[^2]；預測試要在低、中、高亮度各測一輪。
- **低亮度不均勻先查是不是 DC dimming 的低電流問題**，不要直接退面板[^1]。
- **PWM 頻率與更新率的整數倍關係、dithering 拍頻**是進階問題，交給 2026-11-14 與 2026-11-16 兩篇的 checklist[^5]。
- **host 端亮度控制走 DDC/CI VCP 0x10**（MCCS 公開定義，已查證[^6]）；OSD 與 host 同步改值時要防來回覆寫。
- **量測用示波器看背光驅動波形與 PWM 週期**，不要只看 FW log；CA-410 類儀器量亮度波動是另一條驗證路徑。

## 思考題

假設你的機種是 hybrid 調光，跨界點設在 30%、遲滯 5%。使用者把亮度從 20% 慢慢拉到 40% 再拉回來，FW 會在哪幾個亮度值切模式？如果沒有遲滯會發生什麼？再查一次 `pwm_bl.c` 的 `lth_brightness` 計算[^3]，想一想如果 period 變了（PWM 頻率換檔），下限要不要跟著重算？

<details><summary>提示</summary>
有遲滯時：向上 30%+5%=35% 才切到 DC，向下 30%−5%=25% 才切回 PWM，25%–35% 之間維持原模式；沒有遲滯則在 30% 附近反覆跳，畫面會抖。`lth_brightness` 在 probe 時用 `period / scale` 換算（pwm_bl.c），period 變了下限就不同，換檔後要重新計算，不能沿用舊值。
</details>

## 常見問題

### 為什麼把 PWM 頻率提高就沒事了？

頻率提高確實讓 flicker 比較不容易被看到，但不是免費的：PWM 頻率與 bit depth 受同一顆振盪器限制，要高頻就得犧牲亮度階數，低亮度量化變粗，banding 會更明顯。這組取捨是進階文的主題[^5]，入門階段先把模式選擇、映射、下限、交接四件事做對。

### DC dimming 不是完全不會閃嗎，為什麼還要用 PWM？

DC dimming 沒有開關波形，理論上無 temporal flicker，但低電流下 LED 發光不均[^1]，最低亮度也受 LED 可用電流範圍限制。所以量產常見的是 hybrid：高亮度走 DC 拿均勻，低亮度走 PWM 拿解析度，代價是要把交接做好。

### TÜV Flicker Free 的 0–3000 Hz 是說 PWM 頻率要在 3000 Hz 以上？

不是。那是認證的「檢測範圍」，在多種亮度設定下於此範圍內不能有該標準定義的可見與不可見 flicker[^2]。PWM 頻率只是其中一項，調變深度、波形包絡、dithering 的低頻成分都會被檢測到。完整測試規範（測試距離、攝影機規格、亮度階數）keyword 頁沒寫，要查 TÜV 文件（待查證）。

### OSD 亮度滑桿拉到一半，為什麼看起來不是一半亮？

因為人眼對亮度的感知不是線性的。kernel 的 `pwm_bl.c` 用 CIE 1931 lightness 公式產生預設亮度表[^3]，把線性 duty 轉成感知線性。沒做這層映射，滑桿前半段會感覺變化劇烈、後半段沒感覺。

## 參考資料

[^1]: Newhaven Display, "Backlight Driving with PWM", 更新 2021-12-14, https://support.newhavendisplay.com/hc/en-us/articles/4415342182551-Backlight-Driving-with-PWM （官方支援中心文章，公開；120 mA/50 NIT、5× 電流 1/5 時間、重複頻率 >100 Hz 且 ≤1,000 Hz 應用建議、功耗至少砍一半、DC 低電流不均、電影 24–30 張/秒視覺暫留）
[^2]: TÜV Rheinland, "Flicker Free" keyword 1830, https://www.certipedia.com/keywords/1830 （官方認證標籤說明，公開；多亮度設定下 0–3000 Hz 範圍內無該標準定義的可見與不可見 flicker）
[^3]: Linux kernel, "drivers/video/backlight/pwm_bl.c"（cie1931() 的 CIE 1931 lightness 公式、max_brightness 上限 4096 註解、lth_brightness 與 duty 計算 `duty = level × (period − lth) / scale + lth`、無 enable GPIO/regulator 時維持 PWM 輸出保證 inactive 的註解）, https://github.com/torvalds/linux/blob/master/drivers/video/backlight/pwm_bl.c （官方原始碼，公開）
[^4]: The Linux Kernel documentation, "Backlight support", https://www.kernel.org/doc/html/latest/gpu/backlight.html （官方文件，公開；brightness/actual_brightness/max_brightness、update_status、backlight_type）
[^5]: 既有進階文（本系列）：[posts/2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md](posts/2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md)、[posts/2026-11-14-backlight-pwm-frequency-bit-depth-dithering-frc.md](posts/2026-11-14-backlight-pwm-frequency-bit-depth-dithering-frc.md)（PWM 頻率/bit depth 取捨、FRC 拍頻與 DC/PWM 混合調光）
[^6]: ddcutil Documentation, "Command setvcp", https://www.ddcutil.com/command_setvcp/ （官方文件，公開；`ddcutil setvcp 10 50` 範例、I2C ack ≠ 執行完成的 --noverify 語意）
