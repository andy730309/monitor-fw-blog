---
title: "改解析度就黑屏、右緣被裁？VGA mode detect 的 DMT 查表與 CVT 公式三個 timing 坑"
date: 2026-11-25
tags: [VGA, DMT, CVT, timing, mode-detect, pixel-clock]
level: intermediate
prerequisites: ["時序基礎：pixel clock、blanking、sync 極性", "VGA auto-adjust 與 mode detect"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-25
---

## 前置知識

把 timing 想成搭車。DMT（Display Monitor Timings，VESA 定義的標準 timing 表）是時刻表，幾點幾分固定，查就有；CVT（Coordinated Video Timings，VESA 定義的 timing 計算公式）是「班距變短時，月台停留時間要怎麼改」的規則。FW 出事通常不是算錯，是該查表的時候去算公式，或該算公式的時候拿錯版本。

一條 timing 由幾個數字決定：pixel clock（像素時脈，每秒送多少像素）、htotal／vtotal（一整行／一整幀的總像素數，含 blanking）、hsync_start／hsync_end 與 vsync_start／vsync_end（同步脈衝的位置），以及 sync polarity（同步極性，正或負）。blanking（消隱區）是 active 區以外留給回掃的空隙；reduced blanking（縮減消隱）刻意把這段壓短，數位連線愛用，類比 VGA 機種反而常遇到 host 送 RB timing。

> **提示**：DMT 是表，CVT 是公式，兩者不是同一件事。FW 的正確順序是「先查表，查不到才算公式，算完還要檢查 panel 吃得下」。

## 技術核心

先給定義：mode detect 的產出是一組 timing，這組 timing 要同時滿足 host 送出的訊號、scaler 輸入 PLL 與 panel 能力。三邊任一邊對不上，就是黑屏或裁切。圖 1 是整個決策動線。

```mermaid
%% 圖：1．mode detect 到 timing 提交的決策流程
flowchart LR
  A[量 HSYNC／VSYNC 頻率與極性] --> B[算 htotal／vtotal]
  B --> C{DMT 表命中？<br/>htotal＋vtotal＋極性}
  C -->|是| D[取表值]
  C -->|否| E[CVT 公式推算<br/>先分 RB／一般]
  E --> F[clock 量化到 250 kHz]
  D --> G{clock ≤ panel 上限？}
  F --> G
  G -->|是| H[寫 scaler 暫存器]
  G -->|否| I[保留舊 timing<br/>不覆寫]
```

圖 1．mode detect 到 timing 提交的決策流程（資料來源：kernel 公開實作，見參考資料）

### 一筆 timing 的九個欄位

表 1 用 DMT 0x10 當例子，把一筆 timing 拆開看。表 2 則列六筆常用模式，注意 @60 與 @75 的極性相反，這就是後面查表要用的判別點。

表 1．一筆 DMT timing 的欄位（0x10，1024×768@60 為例，kernel `drm_dmt_modes[]`）

| 欄位 | 意義 | 範例值 |
|---|---|---|
| clock | pixel clock，kHz | 65000 |
| hdisplay | 水平 active 像素 | 1024 |
| hsync_start | 水平同步起始 | 1048 |
| hsync_end | 水平同步結束 | 1184 |
| htotal | 水平總像素 | 1344 |
| vdisplay | 垂直 active 行 | 768 |
| vsync_start | 垂直同步起始 | 771 |
| vsync_end | 垂直同步結束 | 777 |
| vtotal | 垂直總行 | 806 |
| h_pol／v_pol | 同步極性 | 負／負 |

表 2．DMT timing 摘錄（kernel `drm_dmt_modes[]`，非完整表）

| DMT | 解析度@更新率 | clock（kHz） | htotal | vtotal | H 極性 | V 極性 |
|---|---|---:|---:|---:|---|---|
| 0x04 | 640×480@60 | 25175 | 800 | 525 | 負 | 負 |
| 0x09 | 800×600@60 | 40000 | 1056 | 628 | 正 | 正 |
| 0x10 | 1024×768@60 | 65000 | 1344 | 806 | 負 | 負 |
| 0x12 | 1024×768@75 | 78750 | 1312 | 800 | 正 | 正 |
| 0x1b | 1280×800@60 RB | 71000 | 1440 | 823 | 正 | 負 |
| 0x52 | 1920×1080@60 | 148500 | 2200 | 1125 | 負 | 負 |

這六筆的 clock 與 htotal／vtotal 可在 kernel 原始碼逐位核對[^1]。

> **待查證**：DMT 官方 PDF 的頁碼，以及示波器量到的 HSYNC 頻率與表值 `clock ÷ htotal` 的換算關係，需對照 VESA DMT 1.0 Rev 13 原文標定；本文表值以 kernel 原始碼交叉驗證[^3]。

### 先查表，查不到才算公式

FW 的正確策略是「查表優先、公式備援」。表裡有的直接用表值，因為那是 host 與 panel 都認的標準 timing；表裡沒有才用 CVT 公式推算，推算完還要再檢查是否落在 panel 能力內。把公式當唯一來源，或把表當唯一來源，都會在邊界解析度出事。查表時不能只比一個 HSYNC 頻率，要把 htotal、vtotal 與 sync polarity 一起比對，容差視窗也別開太大。

### CVT 兩套 blanking 公式不能混

CVT 有一般路徑與 reduced blanking 路徑，常數不同，選錯就整筆 timing 報銷。圖 2 是分流點，表 3 列出兩套常數。

```mermaid
%% 圖：2．CVT 兩條 blanking 路徑分流
flowchart LR
  A[CVT 公式推算] --> B{reduced blanking？}
  B -->|是| C[RB 固定值<br/>H_BLANK=160，H_SYNC=32<br/>VFPORCH=3，VBLANK=460us]
  B -->|否| D[一般 CVT<br/>M'/C' 隨 hperiod 變化]
  C --> E[clock 量化 250 kHz]
  D --> E
```

圖 2．CVT 兩條 blanking 路徑分流（資料來源：kernel `drm_cvt_mode()`，見參考資料）

表 3．CVT 常數（kernel `drm_cvt_mode()`）

| 常數 | 值 | 單位／意義 | 路徑 |
|---|---:|---|---|
| CVT_MIN_VSYNC_BP | 550 | µs，一般路徑最小垂直 blanking | 一般 |
| CVT_HSYNC_PERCENTAGE | 8 | % of line | 一般 |
| CVT_M_FACTOR | 600 | blanking duty 計算 | 一般 |
| CVT_C_FACTOR | 40 | blanking duty 計算 | 一般 |
| CVT_K_FACTOR | 128 | M'／C' 分母 | 一般 |
| CVT_J_FACTOR | 20 | C' 下限偏移 | 一般 |
| CVT_RB_MIN_VBLANK | 460 | µs，RB 最小垂直 blanking | RB |
| CVT_RB_H_SYNC | 32 | pixel，RB 水平同步寬 | RB |
| CVT_RB_H_BLANK | 160 | pixel，RB 水平 blanking | RB |
| CVT_RB_VFPORCH | 3 | 行，RB 垂直 front porch | RB |
| CVT_MIN_V_BPORCH | 6 | 行，最小垂直 back porch | 共用 |
| CVT_CLOCK_STEP | 250 | kHz，clock 量化步進 | 共用 |
| CVT_H_GRANULARITY | 8 | pixel，水平粒度 | 共用 |

一般路徑的 `M' = M*K/256`、`C' = (C-J)*K/256 + J`（下限 20%）在 kernel 裡隨水平週期變化；本文只列骨架，完整推導待對照原文補齊[^2][^4]。RB 路徑則是固定值：`htotal = hdisplay + 160`、H_SYNC = 32、VFPORCH = 3。把 RB 的 host timing 用一般 CVT 反推，htotal 會被算大，pixel clock 跟著爆掉。

### pixel clock 要量化到 250 kHz

kernel 在算出 clock 後做 `clock -= clock % CVT_CLOCK_STEP`，把結果往下對齊到 250 kHz 的倍數[^2]。FW 若直接把浮點結果寫進 PLL，host 端與 panel 端會各自四捨五入到不同的標準值，症狀就是「改解析度後黑屏幾秒才回來」這種重新鎖相。

### 查表要比三條件，不是比一個頻率

1024×768@60（DMT 0x10）與 @75（DMT 0x12）的 htotal、vtotal 與極性都不同，但量測誤差加上過寬的容差視窗會讓相近 timing 重疊。正確做法是把 htotal、vtotal 與 sync polarity 一起比對，極性當最後一道判別。

### 修正程式碼

以下程式碼的 DMT 數值、CVT 常數與量化規則取自 Linux kernel 公開原始碼（見「參考資料」），可逐位核對。scaler 暫存器寫入部分為示意，非實際晶片規格。

```c
/* DMT 表：數值取自 Linux kernel drivers/gpu/drm/drm_edid.c drm_dmt_modes[]
 * 格式：clock(kHz), hdisp, hs_start, hs_end, htotal,
 *       vdisp, vs_start, vs_end, vtotal, h_pol, v_pol
 */
struct dmt_mode {
    int clock_khz;
    int hdisp, hs_start, hs_end, htotal;
    int vdisp, vs_start, vs_end, vtotal;
    bool h_pos, v_pos;
};

static const struct dmt_mode dmt_table[] = {
    /* 0x04 640x480@60   25175 kHz */
    { 25175, 640, 656, 752, 800, 480, 490, 492, 525, false, false },
    /* 0x09 800x600@60   40000 kHz */
    { 40000, 800, 840, 968, 1056, 600, 601, 605, 628, true,  true  },
    /* 0x10 1024x768@60  65000 kHz */
    { 65000, 1024, 1048, 1184, 1344, 768, 771, 777, 806, false, false },
    /* 0x12 1024x768@75  78750 kHz */
    { 78750, 1024, 1040, 1136, 1312, 768, 769, 772, 800, true,  true  },
    /* 0x1b 1280x800@60 RB 71000 kHz */
    { 71000, 1280, 1328, 1360, 1440, 800, 803, 809, 823, true,  false },
    /* 0x52 1920x1080@60 148500 kHz */
    { 148500, 1920, 2008, 2052, 2200, 1080, 1084, 1089, 1125, false, false },
};

/* 查表：htotal／vtotal + sync polarity 一起比對，不用單一 HSYNC 頻率 */
static const struct dmt_mode *
dmt_lookup(int htotal, int vtotal, bool h_pos, bool v_pos, int tol)
{
    for (int i = 0; i < ARRAY_SIZE(dmt_table); i++) {
        const struct dmt_mode *m = &dmt_table[i];
        if (abs(m->htotal - htotal) <= tol &&
            abs(m->vtotal - vtotal) <= tol &&
            m->h_pos == h_pos && m->v_pos == v_pos)
            return m;
    }
    return NULL;   /* 查不到才走 CVT 公式 */
}

/* CVT 2.0 常數，取自 kernel drm_cvt_mode()（待查證） */
#define HV_FACTOR          1000
#define CVT_CLOCK_STEP     250    /* kHz */
#define CVT_H_GRANULARITY  8
#define CVT_MIN_V_PORCH    3
#define CVT_MIN_V_BPORCH   6
#define CVT_RB_MIN_VBLANK  460    /* us */
#define CVT_RB_H_SYNC      32
#define CVT_RB_H_BLANK     160
#define CVT_RB_VFPORCH     3

/* reduced=true 走 RB 路徑；一般 CVT 路徑常數不同，不可混用。
 * 以下為 RB 骨架，完整公式以 kernel drm_cvt_mode() 原文為準。 */
static void cvt_compute(int hdisplay, int vdisplay, int vrefresh,
                        bool reduced, struct dmt_mode *out)
{
    int vfieldrate = vrefresh;          /* 非 interlace */
    int hperiod;                        /* us * HV_FACTOR */
    int vsync = 5;                      /* 16:9 範例；依 aspect ratio 選 4/5/6/7/10 */
    int hdisplay_rnd = hdisplay - (hdisplay % CVT_H_GRANULARITY);
    long long tmp;

    if (reduced) {
        hperiod = (HV_FACTOR * 1000000 - CVT_RB_MIN_VBLANK * HV_FACTOR * vfieldrate)
                  / (vdisplay * vfieldrate);   /* 非 interlace 簡化 */
        int vbilines = CVT_RB_MIN_VBLANK * HV_FACTOR / hperiod + 1;
        if (vbilines < CVT_RB_VFPORCH + vsync + CVT_MIN_V_BPORCH)
            vbilines = CVT_RB_VFPORCH + vsync + CVT_MIN_V_BPORCH;

        out->hdisp = hdisplay_rnd;
        out->htotal = hdisplay_rnd + CVT_RB_H_BLANK;
        out->hs_end = hdisplay_rnd + CVT_RB_H_BLANK / 2;
        out->hs_start = out->hs_end - CVT_RB_H_SYNC;
        out->vdisp = vdisplay;
        out->vs_start = vdisplay + CVT_RB_VFPORCH;
        out->vs_end = out->vs_start + vsync;
        out->vtotal = vdisplay + vbilines;
        out->h_pos = true;  out->v_pos = false;   /* RB: PHSYNC | NVSYNC */
    } else {
        /* 一般 CVT：M'/C' blanking duty cycle 隨 hperiod 變化，此處只列骨架 */
    }

    /* pixel clock 量化到 250 kHz 倍數（kernel: clock -= clock % CVT_CLOCK_STEP） */
    tmp = (long long)out->htotal * HV_FACTOR * 1000 / hperiod;
    tmp -= tmp % CVT_CLOCK_STEP;
    out->clock_khz = (int)tmp;
}

/* 單一提交出口：查表優先 → 公式備援 → panel 能力檢查 → 寫 scaler */
static int timing_apply(int htotal, int vtotal, bool h_pos, bool v_pos,
                        int hdisplay, int vdisplay, int vrefresh, bool reduced,
                        int panel_max_clock_khz)
{
    struct dmt_mode m;
    const struct dmt_mode *hit = dmt_lookup(htotal, vtotal, h_pos, v_pos, 2);

    if (hit)
        m = *hit;
    else
        cvt_compute(hdisplay, vdisplay, vrefresh, reduced, &m);

    if (m.clock_khz > panel_max_clock_khz)
        return -1;   /* 超出 panel 能力，保留舊 timing，不覆寫 */

    /* 以下暫存器寫入為示意地址，非實際晶片規格 */
    Scaler_Write_Register_Word(/* 示意地址 */ 0xA000, m.htotal);
    Scaler_Write_Register_Word(/* 示意地址 */ 0xA002, m.vtotal);
    Scaler_Write_Register_Word(/* 示意地址 */ 0xA004, m.clock_khz);
    return 0;
}
```

> **注意**：查證 vs 示意。DMT 表數值、CVT 常數、`CVT_CLOCK_STEP=250` 量化與查表邏輯可在 kernel 公開原始碼逐位核對；`Scaler_Write_Register_Word` 與 `0xA000`／`0xA002`／`0xA004` 是示意 Macro 與示意地址，不是任何真實 RTD／Novatek／MStar 暫存器。本段沒有 DDC/CI 溝通；若要透過 DDC/CI 讀 host 宣告的 timing，VCP code 與 0x37／0x50 的 I²C 位址屬公開定義，但寫入時序需另查 MCCS 與 ddcutil 文件（待查證）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某商用機種保留 VGA 輸入。客退回報：接特定 PC 在 1280×800@60 畫面超出可視區，右側與下緣被裁；換到 1024×768@60 又正常。產線端則是另一種抱怨：同一張顯卡改解析度後，面板偶爾黑屏數秒才回來。

量測現象：示波器量到的 sync 落在 1280×800@60 RB 的 DMT 0x1b（clock 71000 kHz、htotal 1440、vtotal 823、PHSYNC／NVSYNC），FW 卻把這筆當一般 CVT 反推，算出非標準的 pixel clock，超過 scaler 輸入 PLL 與 panel 上限。另一台在 1024×768 時只比對單一 sync 頻率，把 @60（DMT 0x10，65000 kHz、htotal 1344、vtotal 806、NHSYNC／NVSYNC）與 @75（DMT 0x12，78750 kHz、htotal 1312、vtotal 800、PHSYNC／PVSYNC）的容差視窗開太寬而重疊，sync 極性對不上，panel 直接不認。

協定層分析：兩台的問題都不在 ADC 取樣，而在 mode detect 交出去的 timing 本身就錯。第一台是公式路徑選錯，第二台是查表條件不足。把 htotal、vtotal 與極性一起比對，兩台都能在查表階段就收斂，不必進 CVT 公式。

## 新人避坑指南

- mode detect 先量 HSYNC、VSYNC 頻率與極性，再算 htotal／vtotal；不要只憑單一 HSYNC 頻率查表。
- 查表優先、公式備援；查 DMT 表時把 htotal、vtotal、sync polarity 一起比對，容差視窗別開太大。
- 用 CVT 公式先確認 host 送的是一般 CVT 還是 reduced blanking；兩套常數不可混用。RB 的 htotal = hdisplay + 160、H_SYNC = 32、VFPORCH = 3 是固定值。
- pixel clock 算出後量化到 250 kHz 倍數，再與 panel 的 max pixel clock 比較；超出就保留舊 timing，不要勉強寫入。
- 相近解析度（1024×768@60 vs @75、1280×800 RB vs 非 RB）拿 sync polarity 當最後一道判別。
- 量產端把「解析度切換後多久內必須穩定輸出」列入測試項，抓黑屏數秒這種間歇問題。
- 韌體改 timing 表要綁版本號與 CRC，避免 OTA 後表與 panel 配置不同步。

## 思考題

同一台 host 在 1280×800@60 送 reduced blanking，FW 查 DMT 表命中 0x1b，但 panel 的 max pixel clock 只到 70000 kHz。FW 該怎麼辦？直接改用一般 CVT 算一筆較低的 clock，還是保留舊 timing？請對照 panel spec 與 kernel `drm_cvt_mode()` 的量化規則寫出你的判斷。

<details>
<summary>參考思路</summary>

先比較 0x1b 的 71000 kHz 與 panel 上限 70000 kHz，超標就保留舊 timing，不要覆寫。改用一般 CVT 算出較低 clock 看似可行，但那會讓 htotal／vtotal 偏離 host 實際送出的 timing，反而鎖不住；正確做法是讓 host 換成 panel 支援的 mode，或在 EDID 裡不要宣告這個 mode（個人經驗推論，需對照 panel spec 與 host 行為驗證）。
</details>

## 常見問題

### DMT 表和 CVT 公式到底哪個先？

先查表。表裡有的直接用表值，因為那是 host 與 panel 都認的標準 timing；表裡沒有才用 CVT 公式推算，推算完還要檢查是否落在 panel 能力內。把公式當唯一來源，或把表當唯一來源，都會在邊界解析度出事。

### reduced blanking 的 htotal 為什麼是 hdisplay + 160？

因為 RB 路徑把水平 blanking 固定成 160 pixel、H_SYNC 固定成 32 pixel，這是 kernel `drm_cvt_mode()` 的常數[^2]。一般 CVT 的 blanking duty cycle 會隨水平週期變化，兩套不能混。

### 250 kHz 量化為什麼是往下對齊不是四捨五入？

kernel 的寫法是 `clock -= clock % CVT_CLOCK_STEP`，等價於無條件往下對齊到 250 kHz 倍數[^2]。FW 照做才不會和 host、panel 各自四捨五入到不同標準值。

### sync 極性要怎麼量？

用示波器或 logic analyzer 看 HSYNC／VSYNC 脈衝是正還是負，再和 DMT 表的 h_pol／v_pol 比對。相近 timing 的 clock 可能很接近，極性是最後一道判別。

## 參考資料

1. Linux kernel，`drivers/gpu/drm/drm_edid.c`，`drm_dmt_modes[]`（官方原始碼，表值註記 autogenerated from the DMT spec）：https://raw.githubusercontent.com/torvalds/linux/master/drivers/gpu/drm/drm_edid.c
2. Linux kernel，`drivers/gpu/drm/drm_modes.c`，`drm_cvt_mode()`（官方原始碼，CVT 一般／RB 常數與 250 kHz 量化）：https://raw.githubusercontent.com/torvalds/linux/master/drivers/gpu/drm/drm_modes.c
3. VESA Display Monitor Timings (DMT) 1.0 Rev 13（非官方鏡像，PDF >5 MB 未逐頁核對；官方標準入口 vesa.org/vesa-standards/）：https://glenwing.github.io/docs/VESA-DMT-1.13.pdf
4. VESA Coordinated Video Timings (CVT) 官方規格（章節與頁碼待查證；本文公式以 kernel 實作反推）：https://vesa.org/vesa-standards/
5. Analog Devices，HDMI／VGA 轉換與 timing 說明（非官方）：https://www.analog.com/en/resources/analog-dialogue/articles/hdmi-made-easy.html

[^1]: Linux kernel，`drivers/gpu/drm/drm_edid.c`，`drm_dmt_modes[]`；DMT 官方 DMT 1.0 Rev 13 PDF 頁碼待查證。
[^2]: Linux kernel，`drivers/gpu/drm/drm_modes.c`，`drm_cvt_mode()`。
[^3]: VESA Display Monitor Timings (DMT) 1.0 Rev 13，非官方鏡像未逐頁核對，頁碼待查證。
[^4]: VESA Coordinated Video Timings (CVT)，官方章節與頁碼待查證。
