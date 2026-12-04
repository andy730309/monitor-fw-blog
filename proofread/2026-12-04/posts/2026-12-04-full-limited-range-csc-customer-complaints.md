---
title: "PC 接 HDMI 黑發灰、機上盒暗部死黑？Full/Limited Range 與 CSC 的三個坑"
date: 2026-12-04
tags: [HDMI, CSC, Color Range, AVI InfoFrame, BT709, BT601, Scaler]
level: intermediate
prerequisites: ["影像介面總覽：VGA / DVI / HDMI / DisplayPort / USB-C 的差異與演進", "色彩入門：RGB、Gamma、色溫、色域 (sRGB/DCI-P3/Adobe RGB)"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-04
---

## 前置知識

先用一個類比把這篇的核心問題釘住：Full Range 與 Limited Range 就像兩種不同的尺。Full Range 的尺把 0 刻到 255 都拿來表示黑到白；Limited Range 的尺把黑放在 16、白放在 235，0 到 15 與 236 到 255 留作頭尾餘裕（footroom/headroom）。兩邊都用尺量同一張圖，但一邊以為 16 是黑、另一邊以為 0 才是黑，量出來的畫面當然會歪[^1][^2]。

這個問題在 HDMI（High-Definition Multimedia Interface，高畫質多媒體介面）上特別常見，因為來源端（source，送出影像的裝置）與接收端（sink，接收影像的顯示器）可能對 RGB 量化範圍有不同預設。YCbCr（亮度與色差分量格式）幾乎總是 Limited Range；RGB 則可能是 Full 或 Limited，而且預設值還會跟時序是電視慣例（CE timing）還是電腦慣例（IT timing）有關[^1][^3]。

另一個常一起出包的是 CSC（Color Space Conversion，色彩空間轉換）。當來源端送 YCbCr、顯示器面板管線需要 RGB 時，Scaler（影像縮放與處理晶片）必須先做量化範圍轉換，再用正確的矩陣把 YCbCr 轉成 RGB。BT.601、BT.709、BT.2020 的矩陣係數不同，選錯矩陣會讓膚色或綠色偏移；選錯 range 會讓黑白準位整體偏掉[^5][^6]。

## 技術核心

一句話定義：Full/Limited Range 決定「數位碼值怎麼對應黑與白」，CSC 決定「YCbCr 怎麼變成 RGB」；兩者任一判斷錯誤，都會變成使用者眼中的黑發灰、白發灰或暗部死黑。

接收端處理 HDMI 輸入時，應先解析 AVI InfoFrame（Auxiliary Video Information InfoFrame，輔助視訊資訊封包）中的色彩空間與量化範圍欄位，再決定 range 擴張與 CSC 矩陣，最後在 vblank（垂直消隱期間）原子套用。下面的流程圖是整體決策地圖。

```mermaid
%% 圖：HDMI 輸入色彩範圍與 CSC 決策流程
flowchart TD
    A[HPD 或模式切換] --> B[讀取 AVI InfoFrame]
    B --> C{色彩空間 Y1Y0}
    C -->|RGB| D{Q1Q0 有宣告?}
    D -->|Limited/Full| E[採用宣告 range]
    D -->|Default| F{CE 或 IT timing}
    F -->|CE| G[預設 RGB Limited]
    F -->|IT| H[預設 RGB Full]
    C -->|YCbCr| I[Range 視為 Limited]
    E --> J[決定 range 擴張]
    G --> J
    H --> J
    I --> K[依色度選 BT.601/709/2020]
    J --> L[vblank 原子 commit]
    K --> L
```

圖 1．HDMI 輸入色彩範圍與 CSC 決策流程（依 CTA-861 與 ITU-R BT.601/BT.709 公開資料整理，頁碼待查證）

### 量化範圍對照

表 1 先把 8-bit 的 Full/Limited Range 對齊。這張表是理解客訴現象的地圖：黑發灰通常是 Limited 被當 Full，或 Full 被錯誤擴張；暗部死黑通常是 footroom 被裁掉。

| 分量 | Full Range（8-bit） | Limited Range（8-bit） | 說明 |
| --- | --- | --- | --- |
| R/G/B 或 Y | 0–255 | 16–235 | 黑準位與白準位不同 |
| Cb/Cr | 0–255（少見） | 16–240，128 為中性點 | 色差分量通常使用 Limited |

表 1．8-bit Full / Limited Range 量化範圍對照（依 ITU-R BT.601/BT.709 與 CTA-861 慣例整理，頁碼待查證）[^1][^2]

### RGB 預設規則與 AVI InfoFrame

HDMI/CTA 生態中，YCbCr 幾乎總是 Limited Range；RGB 則要同時看來源端宣告與時序類型。CTA-861 定義的 CE Video Format（例如 1920×1080p60、3840×2160p60 等電視時序）預設 RGB 為 Limited Range；IT Video Format（例如 VESA DMT/CVT 電腦時序）預設 RGB 為 Full Range[^1][^3]。HDMI 規格也要求：使用 CEA-861 定義的視訊格式時，RGB 應使用 Limited Range，例外是 VGA（640×480）格式使用 Full Range[^4]。

韌體不能只看時序，也不能只看 InfoFrame。正確順序是：先讀 AVI InfoFrame 的 Y1Y0（色彩空間）、Q1Q0（量化範圍）、C1C0/EC（色度）欄位；若 Q1Q0 明確宣告 Limited 或 Full，就採用宣告；若為 Default，才依 CE/IT 時序套用預設[^1]。來源端不送 InfoFrame 或送錯欄位時，OSD（On-Screen Display，螢幕選單）應提供 Black Level / HDMI RGB Range（Auto/Limited/Full）覆寫選項，讓現場能止血。

### CSC 矩陣與狀態重建

當輸入是 YCbCr 時，Scaler 需要做 YCbCr→RGB 轉換。矩陣係數由色度標準決定：BT.601 常見於 SD 慣例、BT.709 常見於 HD 慣例、BT.2020 用於 UHD/WCG 場景[^5][^6]。矩陣選錯會造成色偏；range 轉換方向錯誤會造成黑白準位偏移。

模式切換是另一個高風險點。輸入源、時序、色彩空間切換時，若只更新部分暫存器，CSC 係數、range 擴張 bit、bypass bit 可能殘留前一個模式的值。修正策略是把 color space、quantization range、colorimetry 收斂成一個狀態物件，在 vblank 一次 commit，避免切換瞬間出現一幀錯色。

### 韌體修正示意

以下程式碼示意 AVI InfoFrame 解析後的 range/CSC 決策與原子套用。暫存器位址、bit 欄位、係數格式與 commit 機制皆為示意；實際實作須對照所用 Scaler SDK 與 HDMI RX IP datasheet。

```c
/* 示意地址，非實際晶片規格 */
#define REG_HDMI_AVI_YQ      0xA100u  /* 示意：AVI InfoFrame 色彩空間/量化欄位快照 */
#define REG_CSC_CTRL         0xB200u  /* 示意：CSC 控制暫存器 */
#define REG_CSC_COEF_BASE    0xB210u  /* 示意：CSC 係數起始位址 */
#define REG_PIPE_COMMIT      0xB2F0u  /* 示意：vblank commit 暫存器 */

typedef enum {
    CS_RGB = 0,
    CS_YCBCR444 = 1,
    CS_YCBCR422 = 2,
    CS_YCBCR420 = 3
} color_space_t;

typedef enum {
    QR_DEFAULT = 0,
    QR_LIMITED = 1,
    QR_FULL = 2
} quant_range_t;

typedef enum {
    CM_BT601 = 0,
    CM_BT709 = 1,
    CM_BT2020_NCL = 2
} colorimetry_t;

typedef struct {
    color_space_t cs;
    quant_range_t qr;
    colorimetry_t cm;
    bool is_ce_timing; /* true: CTA CE timing, false: IT timing */
} input_color_t;

static uint32_t rd_reg(uint32_t addr);              /* 示意：底層暫存器讀取 */
static void wr_reg(uint32_t addr, uint32_t val);    /* 示意：底層暫存器寫入 */

/* 依 CTA-861 慣例推導預設 range；實際規則以 CTA-861 對應版本為準（待查證頁碼） */
static quant_range_t resolve_rgb_range(quant_range_t qr, bool is_ce_timing)
{
    if (qr == QR_LIMITED || qr == QR_FULL) {
        return qr;
    }
    return is_ce_timing ? QR_LIMITED : QR_FULL;
}

static void load_csc_matrix(colorimetry_t cm)
{
    /* 示意係數：實際係數需依 Scaler CSC 格式換算。
     * BT.601/BT.709 矩陣定義見 ITU-R BT.601-7 / BT.709-6。 */
    static const uint32_t m709[9] = { /* 示意地址，非實際晶片規格 */
        0x1000u, 0x0000u, 0x1930u,
        0x1000u, 0xF330u, 0xED00u,
        0x1000u, 0x1DB0u, 0x0000u
    };
    static const uint32_t m601[9] = { /* 示意地址，非實際晶片規格 */
        0x1000u, 0x0000u, 0x1660u,
        0x1000u, 0xF4A0u, 0xEE60u,
        0x1000u, 0x1C20u, 0x0000u
    };
    const uint32_t *m = (cm == CM_BT601) ? m601 : m709;

    for (uint32_t i = 0; i < 9u; i++) {
        wr_reg(REG_CSC_COEF_BASE + i * 4u, m[i]);
    }
}

static void apply_input_color(const input_color_t *in)
{
    uint32_t ctrl = 0;

    if (in->cs == CS_RGB) {
        quant_range_t qr = resolve_rgb_range(in->qr, in->is_ce_timing);
        ctrl |= (qr == QR_LIMITED) ? (1u << 0) : 0u; /* 示意 bit：RGB range expand */
        ctrl |= (0u << 1); /* 示意 bit：CSC bypass */
    } else {
        /* YCbCr 一律視為 Limited Range 處理（CTA/HDMI 慣例） */
        ctrl |= (1u << 1); /* 示意 bit：CSC enable */
        ctrl |= (1u << 2); /* 示意 bit：YCbCr limited input */
        load_csc_matrix(in->cm);
    }

    wr_reg(REG_CSC_CTRL, ctrl);
    wr_reg(REG_PIPE_COMMIT, 1u); /* 示意：於下一個 vblank 原子套用 */
}
```

> 注意：上述 `REG_*`、bit 欄位、係數格式與 commit 機制皆為示意，非實際晶片規格。AVI InfoFrame 的 Q1Q0、Y1Y0、C1C0、EC 欄位定義屬 CTA-861 公開規格範圍，但實際 HDMI RX IP 暫存器映射需查晶片 datasheet（待查證）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 27 吋 4K 顯示器在 DVT 階段接到兩類客訴。第一類：接 PC 顯示卡走 HDMI 時，桌面黑色背景看起來發灰、白色不夠亮，客戶回報「對比變差」。第二類：同一台顯示器接機上盒走 HDMI 播放影片時，暗部細節被吃掉、黑色變成死黑，客戶回報「暗部糊成一片」。兩個問題在不同來源端切換後交替出現，產線端用內建 Test Pattern 看不出異常，RMA 初判為面板或背光問題，但更換面板後症狀不變。

量測現象很有代表性。客訴一在黑階量測時，原本應接近 0 的碼值被抬高；白階沒有乾淨到 255（待查證：前後敘述不一致）。客訴二在暗部灰階量測時，低於 16 的細節被裁掉，暗部階調斷崖式消失。兩者都不是面板壞掉，而是數位碼值的對應關係被搞錯。

協定層分析把問題拆開。客訴一的來源端在 4K60 CE 時序下輸出 RGB Full Range，但韌體只依 CE 時序預設把輸入當成 RGB Limited Range，又再做一次 Limited→Full 擴張，黑白準位被錯誤拉伸[^1][^3]（待查證：前後敘述不一致）。客訴二的機上盒正確輸出 YCbCr Limited Range（BT.709），但韌體在切換輸入源後殘留前一個模式的 CSC 設定，將 YCbCr 當成錯誤路徑處理，或使用錯誤矩陣，導致 footroom 資料被裁切、暗部細節消失[^5][^6]。

修正後的驗證矩陣至少要涵蓋：PC RGB Full + IT timing、PC RGB Full + CE timing、機上盒 YCbCr Limited BT.709、SD YCbCr BT.601、未送 InfoFrame 的舊裝置。不能只看內建 Test Pattern，因為內建圖通常走顯示器內部固定路徑，不會暴露 HDMI RX 的 range/CSC 判斷錯誤。

## 新人避坑指南

看訊號時，先分清楚三件事：來源端送的是 RGB 還是 YCbCr、量化範圍是 Full 還是 Limited、色度矩陣是 BT.601/BT.709/BT.2020 哪一套。這三個欄位不要混成一個「顏色怪怪的」結論。

看暫存器或除錯 log 時，至少要能回答四個問題：AVI InfoFrame 有沒有收到、Q1Q0/Y1Y0/C1C0/EC 解析出什麼、目前 CSC 是 bypass 還是 enable、range 擴張 bit 是不是在 vblank 一次 commit。只印「CSC on」不夠，因為 on 不代表矩陣對、range 對、commit 時機對。

寫程式碼時，把 range/CSC 當成狀態機，不要當成零散的 if-else 補丁。模式切換、HPD、解析度變更、色彩空間變更都應走同一個重建入口；更新係數與控制 bit 要在 vblank 原子套用。來源端 InfoFrame 不可信時，要有 OSD/DDC/CI 覆寫選項，但覆寫值也要進同一套狀態機，不能另開旁路。

量測時不要只相信肉眼。黑準位 16 被抬成 32、白準位 235 被壓成 220，肉眼有時只覺得「怪怪的」，儀器卻能直接看出碼值對應錯誤。驗證時要同時看 Test Pattern、真實 PC 桌面、機上盒影片與未送 InfoFrame 的舊裝置。

## 思考題

如果一台顯示器的 OSD 提供「HDMI RGB Range：Auto/Limited/Full」三個選項，你會如何設計 Auto 模式的判斷優先序？當 AVI InfoFrame 宣告與實際畫面症狀衝突時，你會先懷疑來源端、線材、EDID、還是 sink 韌體？請去查 CTA-861 對 RGB Quantization Range 的定義與 HDMI 規格對 CE/IT timing 的預設規則，再回答。

<details>
<summary>提示（點開前先自己想）</summary>

提示：先分「來源端有沒有明確宣告」與「宣告缺失時的預設規則」。Auto 不等於永遠猜測；有宣告就尊重宣告，沒宣告才用 CE/IT timing 預設。衝突時要保留可觀測證據：InfoFrame 原始值、時序類型、使用者覆寫狀態、CSC/range commit log。

</details>

## 常見問題

### Q1：PC 接 HDMI 為什麼常看到黑發灰？

常見原因是 RGB Full/Limited Range 錯配。PC 顯示卡可能輸出 RGB Full Range，但顯示器若誤判為 Limited Range 並再次擴張，或反過來把 Limited 當 Full，黑白準位就會偏移。排查時要同時看 AVI InfoFrame 的 Q1Q0、時序是 CE 還是 IT，以及顯示器 OSD 的 Black Level 設定[^1][^3]。

### Q2：YCbCr 也會有 Full/Limited 問題嗎？

YCbCr 在 HDMI/CTA 生態中幾乎總是 Limited Range，但韌體仍可能把它當成 RGB Full 或套錯 CSC 矩陣。這類錯誤不一定表現成單純黑發灰，也可能是暗部死黑、膚色偏移或整體對比異常。處理 YCbCr 時，range 與色度矩陣要一起檢查[^1][^5][^6]。

### Q3：為什麼內建 Test Pattern 看不出問題？

內建 Test Pattern 常走顯示器內部固定影像路徑，不一定經過 HDMI RX 的 AVI InfoFrame 解析、range 判斷與 CSC 狀態機。這代表它能驗證面板與後級管線，但不能證明 HDMI 輸入路徑正確。驗證客訴時要用真實來源端與可控訊號產生器交叉測試。

### Q4：OSD 提供 RGB Range 覆寫是不是就夠了？

覆寫選項是止血手段，不是根因修正。若韌體 Auto 模式判斷錯誤，使用者每次切來源都要手動改，體驗很差；若覆寫值沒有進同一套 vblank commit 狀態機，還可能造成切換瞬間錯色。正確做法是 Auto 判斷正確、覆寫可用、兩者共用同一個狀態重建入口。

## 參考資料

[^1]: CTA-861-H, *A DTV Profile for Uncompressed High Speed Digital Interfaces*, Consumer Technology Association, 2021. 官方標準頁面：https://shop.cta.tech/products/a-dtv-profile-for-uncompressed-high-speed-digital-interfaces-cta-861-h ；公開 PDF 存檔：https://dn760101.eu.archive.org/0/items/ansi-cta-861-h-final/ANSI-CTA-861-H-Final.pdf 。本回合未能直接抓取 PDF 內文，具體章節與頁碼待查證。
[^2]: ITU-R BT.601-7, *Studio encoding parameters of digital television for standard 4:3 and wide screen 16:9 aspect ratios*, 2011-03. https://www.itu.int/rec/R-REC-BT.601 （官方）。量化範圍對應的精確條文頁碼待查證。
[^3]: CTA-861 對 CE/IT Video Format 的 RGB quantization 預設規則常被 HDMI 實作引用；具體條文位置待查證。參考 CTA-861-H 官方頁面：https://shop.cta.tech/products/a-dtv-profile-for-uncompressed-high-speed-digital-interfaces-cta-861-h （官方）。
[^4]: HDMI 1.3a 公開規格文字中描述 YCbCr 為 Limited Range，RGB 在 CEA-861 視訊格式下使用 Limited Range，VGA（640×480）例外為 Full Range。此為公開流傳版本描述，正式條文應以授權規格為準（待查證）。
[^5]: ITU-R BT.709-6, *Parameter values for the HDTV standards for production and international programme exchange*, 2015-06. https://www.itu.int/rec/R-REC-BT.709 （官方）。
[^6]: ITU-R BT.601-7, *Studio encoding parameters of digital television for standard 4:3 and wide screen 16:9 aspect ratios*, 2011-03. https://www.itu.int/rec/R-REC-BT.601 （官方）。
[^7]: Linux Kernel Documentation, *Defining Colorspaces in V4L2*. https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/colorspaces-defs.html （官方開源文件）。
[^8]: Hans Verkuil, *Colorspaces and HDMI*, LinuxCon/GStreamer Conference 2015. https://gstreamer.freedesktop.org/data/events/gstreamer-conference/2015/Hans%20Verkuil%20-%20Colorspaces%20and%20HDMI.pdf （非官方技術簡報，作者為 V4L2/HDMI kernel 開發者）。
