---
title: "Scaler 是什麼：從輸入到面板的八級資料流方塊圖"
date: 2026-11-19
tags: [Scaler, Frame Buffer, Scaling, CSC, Gamma, OSD, DRM KMS]
level: beginner
prerequisites: ["顯示器系統方塊圖入門", "色彩基礎：RGB、Gamma、CCT、色域"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: foundations
sources_checked: 2026-11-19
blueprint_id: "1-1"
---

## 前置知識

把 Scaler 想成一條工廠生產線。原料（影像訊號）從大門進來，先由警衛（input mux）決定放哪一條線進去；接著檢驗員（measure）量這批原料的規格；倉庫（frame buffer）先把整批貨堆好，讓進料速度和出料速度可以不同；再來加工機台（scaling）把尺寸改成面板要的規格；調色師（CSC、gamma）把顏色調對；最後貼標員（OSD mixer）把選單蓋上去，出貨口（output timing）照面板的節奏一批批送出去。

這八個關卡有**固定先後順序**，不能照「想到什麼寫什麼」排。順序一錯，後面每一級都在處理前一級留下的爛攤子。這篇要給你一張能照抄的方塊圖，並用 Linux DRM KMS 的公開模型交叉驗證這個順序不是我瞎編的。英文術語第一次出現會在括號說明，後續保留英文。

讀完你應該能回答：一張影像從輸入到面板，總共經過哪幾級？為什麼 OSD 一定要排在 scaling 之後？為什麼色彩矩陣要在 gamma 之前做？

## 技術核心

### 定義與整體資料流

Scaler 是顯示器裡負責把「輸入影像」轉換成「面板能顯示的影像」的影像管線（pipeline）。它不是一顆做單一事情的晶片，而是八個功能級串起來的資料流（待查證：前後敘述不一致）：

1. input mux（輸入多工器）
2. measure（時序量測）
3. frame buffer（影格暫存）
4. scaling（縮放）
5. CSC（色彩空間轉換，Color Space Conversion）
6. gamma（伽馬轉換）
7. OSD mixer（選單疊加）
8. output timing（輸出時序）

![圖 1．Scaler 八級資料流方塊圖（依平台公開概況與 Linux DRM KMS 模型推演，部分級別順序屬業界慣例，待查證）](/monitor-fw-blog/assets/img/posts/scaler-block-diagram-data-flow/fig-1.svg)

圖 1．Scaler 八級資料流方塊圖（依平台公開概況與 Linux DRM KMS 模型推演，部分級別順序屬業界慣例，待查證）


這個順序和 Linux DRM KMS（Kernel Mode Setting，核心模式設定）的公開模型對得上：framebuffer 餵進 plane，一個或多個 plane 把像素資料交給 CRTC 做混合（blending），再經 encoder 到 connector；色彩則是 degamma LUT → CTM（Color Transform Matrix，色彩轉換矩陣）→ gamma LUT[^1]。差別在於 monitor 的 Scaler 多了 scaling 這一級（把輸入時序轉成面板時序），而且 OSD 疊圖是在 Scaler 內部完成，不是 host 端合成。

### 逐級拆解：每一級吃什麼、吐什麼

表 1．Scaler 八級的輸入、輸出與放錯位置的症狀（示意，依公開概況推演）

| 級別 | 輸入 → 輸出 | 做什麼 | 放錯位置的症狀 | 依據 |
|---|---|---|---|---|
| input mux | 多路輸入 → 選定一路 | 從 DP／HDMI／Type-C／VGA 選一路 | 選錯路、切源黑屏 | 平台架構，公開概況[^2] |
| measure | 輸入訊號 → mode 參數 | 量 H/V 頻率與 pixel clock，判斷 mode | mode 判錯、out of range | VESA DMT／CVT 公開標準[^3] |
| frame buffer | 輸入影格 → 暫存影格 | 暫存整張影格，讓輸入與輸出時序解耦 | 讀寫 race、撕裂 | DRM framebuffer 抽象[^1] |
| scaling | 輸入解析度 → 面板解析度 | 把輸入解析度轉成面板解析度 | 糊、ringing、比例錯 | 平台 PQ pipeline（業界慣例，待查證） |
| CSC | gamma-coded → 線性 → 轉換後 | 色彩空間／range 轉換（3×3 矩陣） | 偏色、黑階灰 | DRM CTM 在 degamma 之後[^1] |
| gamma | 線性 → 顯示 gamma 域 | 線性域轉回顯示 gamma 域 | 亮度階調錯 | DRM gamma LUT 在 CTM 之後[^1] |
| OSD mixer | 影像 + OSD layer → 合成影像 | 把選單疊到影像上 | 字被縮放、位置飄 | 平台 OSD 架構（業界慣例，待查證） |
| output timing | 合成影像 → 面板訊號 | 產生面板／TCON 時序 | 面板不鎖、抖動 | VESA 時序標準[^3] |

### 兩個最常排錯的順序

**OSD mixer 必須在 scaling 之後。** 如果把 OSD layer 和影像一起送進 scaling，選單的字會被 polyphase filter 跟著放大，非原生解析度下字邊就糊掉。正確做法是影像先 scaling 到面板解析度，再把 OSD 疊上去，最後才送 output timing。

**CSC 必須在 gamma 之前，而且是 de-gamma → CSC → gamma。** 3×3 矩陣是線性運算，拿到的資料必須先從 gamma-coded 域轉回線性域（de-gamma），乘完矩陣再轉回顯示 gamma 域（re-gamma）。Linux DRM 把 CTM 排在 degamma LUT 與 gamma LUT 之間，就是這個道理[^1]。

> **提示**：記「先解 gamma、再乘矩陣、最後上 gamma」，就不會在 gamma-coded 域直接乘矩陣而偏色。

### 韌體修正原始碼

以下暫存器位址與 Macro 均為示意，非實際晶片規格。真實 register map 屬各供應商 NDA，請對照手上的 SDK 文件。

```c
/* 示意地址，非實際晶片規格；僅用來說明資料流順序 */
enum pipe_stage {
    STAGE_INPUT_MUX,
    STAGE_MEASURE,
    STAGE_FRAME_BUFFER,
    STAGE_SCALING,
    STAGE_CSC,          /* 3x3 matrix，線性域 */
    STAGE_GAMMA,        /* re-gamma */
    STAGE_OSD_MIXER,    /* 必須在 scaling 之後 */
    STAGE_OUTPUT_TIMING,
    STAGE_COUNT,
};

/* 示意 Macro，非實際晶片規格 */
#define PIPE_CFG_BASE        0xA000u
#define PIPE_CFG_STAGE(i)    (PIPE_CFG_BASE + (i) * 4u)
#define PIPE_CFG_ENABLE      (1u << 0)

/* 正確順序：OSD 在 scaling 之後，CSC 在 gamma 之前 */
static const enum pipe_stage kCorrectOrder[] = {
    STAGE_INPUT_MUX, STAGE_MEASURE, STAGE_FRAME_BUFFER,
    STAGE_SCALING, STAGE_CSC, STAGE_GAMMA,
    STAGE_OSD_MIXER, STAGE_OUTPUT_TIMING,
};

static void pipe_program_order(void)
{
    for (unsigned i = 0; i < STAGE_COUNT; i++) {
        /* 示意寫入，非實際晶片規格 */
        Scaler_Write_Register_Byte(PIPE_CFG_STAGE(i),
                                   (uint8_t)(kCorrectOrder[i] | PIPE_CFG_ENABLE));
    }
}

/* 模式切換：矩陣與 gamma 必須同一個 vblank 一起 commit */
static void pipe_commit_color(const struct color_cfg *cfg)
{
    wait_for_vblank();                 /* 示意，非實際 API */
    Scaler_Write_Matrix(cfg->ctm);     /* 示意 Macro，非實際晶片規格 */
    Scaler_Write_GammaLut(cfg->gamma); /* 示意 Macro，非實際晶片規格 */
    Scaler_Apply_Commit();             /* 示意 Macro，非實際晶片規格 */
}
```

這段程式碼要區分「已查證」和「示意」兩部分：

- **已查證**：host 端透過 DDC/CI 寫 MCCS VCP code 觸發 OSD 動作，`ddcutil getvcp`／`setvcp` 的行為有 ddcutil 官方文件可查[^4]；EDID 走 I²C 0x50、DDC/CI 走 0x37 是公開定義[^3]。
- **示意**：Scaler 內部 OSD layer 要疊在哪一級，沒有公開暫存器規格。上面 `STAGE_OSD_MIXER` 的位置是依資料流推論，屬示意，要對照平台 SDK 確認。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠一款 27 吋機種在 DVT 階段收到兩件測試報告，都不是單一模組壞掉，而是「順序放錯」造成的整合問題。

症狀一：輸入 1920×1080、面板原生 2560×1440，OSD 選單的字邊緣糊掉、有輕微 ringing；1:1 輸入時卻正常。量測現象是選單文字在放大後邊緣出現振鈴，但影像本身正常。協定層分析發現 OSD layer 跟影像一起進了 scaling 的 polyphase filter，被當成影像內容放大。根因是 OSD mixer 排在 scaling 之前。

症狀二：從 Standard 切到 sRGB 模式的瞬間，白點短暫偏綠再回正，用色度計抓到 xy 偏了約 0.01（數值為示意，待實測）。協定層分析發現 CSC 矩陣排在 gamma 之後，在 gamma-coded 域做線性運算，而且矩陣與 gamma LUT 沒在同一個 vblank 一起 commit，過渡幀就偏色。根因是色彩三級順序錯，加上更新不是原子提交。

兩件看似無關，根因都在同一件事：新人把處理順序照「想到什麼寫什麼」排，沒照資料流的先後。修正後，OSD 移到 scaling 之後，色彩改成 de-gamma → CSC → gamma 並在同一 vblank 單一 commit，兩個症狀都消失。

## 新人避坑指南

1. 畫方塊圖時，每一級都要寫清楚「輸入是什麼、輸出是什麼」，不要只寫方塊名字，不然順序錯了也看不出來。
2. OSD 一定要排在 scaling 之後，否則非原生解析度下字會被縮放。
3. 矩陣（CSC）做在線性域：de-gamma → CSC → gamma，不要在 gamma-coded 域直接乘矩陣。
4. 模式切換時，矩陣、gamma LUT、3D LUT 要在同一個 vblank 單一 commit，避免過渡幀偏色。
5. frame buffer 讀寫要分離（double buffer），避免輸入與輸出時序不同步造成撕裂。
6. 每換一個平台就重新對一次 SDK 的 pipeline 順序，不要沿用上一顆的假設。
7. 所有暫存器地址若非公開規格，都要標註「示意地址，非實際晶片規格」，別把示意碼當成真實 RTD／Novatek／MStar 暫存器。

## 思考題

如果把 OSD mixer 從 scaling 之後移到 scaling 之前，在 1:1 輸入（輸入解析度等於面板解析度）時，選單字邊還會糊嗎？為什麼這個 Bug 在 1:1 輸入時不容易被發現？

<details>
<summary>答案（點擊展開）</summary>
1:1 輸入時 scaling 級等於沒作用（放大率為 1），OSD 就算排在 scaling 之前也不會被放大，所以字邊正常。這正是這個 Bug 陰險的地方：工程師用 1:1 測試圖驗證時一切正常，換到非原生解析度才出問題。測試計畫一定要涵蓋「輸入解析度 ≠ 面板解析度」的組合。
</details>

## 常見問題

### Q1：Scaler 的八級順序是業界標準嗎？

A：input mux → measure → frame buffer → scaling → CSC → gamma → OSD mixer → output timing 是依平台公開概況整理的典型順序，其中 OSD 在 scaling 之後、矩陣在線性域做，可由 Linux DRM KMS 的 degamma→CTM→gamma 模型交叉印證[^1]。但各供應商（MediaTek／Realtek／Novatek）實際的可程式化順序與暫存器屬 NDA，需對照手上的 SDK，本文不猜。

### Q2：frame buffer 為什麼要放在 scaling 之前？

A：frame buffer 把整張影格暫存下來，讓輸入時序和輸出時序解耦。輸入可能是 60 Hz、面板可能是 144 Hz，沒有 frame buffer 就沒辦法在不同時序之間緩衝，會出現讀寫 race 或撕裂。這對應 DRM 的 framebuffer → plane 抽象[^1]。

### Q3：DDC/CI 在 Scaler 資料流裡扮演什麼角色？

A：DDC/CI 不是影像資料流的一級，而是 host 端用來控制顯示器的通道。host 透過 DDC/CI 寫 MCCS VCP code 觸發 OSD 動作或調整亮度、色溫，`ddcutil` 就是走這條路[^4]。影像本身是從 DP／HDMI 等輸入進 Scaler，兩者不要混在一起。

## 參考資料

[^1]: Linux Kernel Documentation, "Kernel Mode Setting (KMS)", Overview 與 Color Management Properties（degamma_lut → ctm → gamma_lut 順序；頁面版本 7.4.0-rc3）。（kernel.org 官方公開文件，2026-11-19 抓取）
[^2]: 本地 skill `monitor-scaler-soc-firmware`（Scaler/SoC 典型架構：MCU core + input receiver + scaler/frame buffer + PQ/color pipeline + panel TX）。屬公開概況整理，細節以原廠 SDK／NDA 為準。
[^3]: VESA Free Standards 頁面列出的免費標準：DMT 1.0 Rev 13、CVT 1.2、E-EDID、DDC/CI 1.1、MCCS 2.2a 等。（vesa.org/vesa-standards/ 官方公開頁面，2026-11-19 抓取）
[^4]: ddcutil Documentation, Introduction（DDC/CI over I²C、MCCS、getvcp／setvcp）。（ddcutil.com 官方公開文件，2026-11-19 抓取）
[^5]: 本地 skill `image-processing-pipeline`（典型順序：input capture → deinterlace → CSC/range → scaling → PQ → color → HDR tone map → gamma → OD → dithering → panel TX）。屬業界慣例整理，非公開規格，標待查證（待查證：前後敘述不一致）。
