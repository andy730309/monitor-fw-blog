---
title: "HDR tone mapping 曲線：hard clip 致死白，knee roll-off 與 MaxCLL/MaxFALL 怎麼修"
date: 2026-12-06
tags: [HDR, tone mapping, PQ, BT.2390, EDID, MaxCLL, MaxFALL]
level: intermediate
prerequisites: ["色彩入門：RGB、Gamma、色溫、色域 (sRGB/DCI-P3/Adobe RGB)", "EDID 入門：用 edid-decode 解析顯示器身分證", "HDR10 PQ tone mapping 與 MaxCLL/MaxFALL 處理"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-06
---

## 前置知識

把 HDR 訊號想像成一張畫了 10,000 燭光的畫布，而你的面板只能畫 600～1000 燭光。PQ（Perceptual Quantizer，感知量化）傳輸函數把 0～10,000 cd/m² 的亮度編碼進 10-bit 或 12-bit 訊號，但面板峰值亮度有限，韌體必須決定超出的部分怎麼處理。最簡單的做法是 hard clip（硬剪裁）：一切超過面板峰值的都壓成同一亮度，結果高光細節全丟，變成「死白」。較好的做法是 knee roll-off（膝蓋捲曲）：中央區域保持 1:1 映射，只在接近峰值的高光區域漸進壓暗，保留細節。MaxCLL（Maximum Content Light Level，內容最大亮度）與 MaxFALL（Maximum Frame Average Light Level，幀平均最大亮度）來自 EDID / CTA-861 HDR static metadata，告訴韌體這支內容的實際亮度需求，讓 tone mapping 曲線能依內容與面板能力動態調整，而不是寫死一條曲線。

## 技術核心

HDR tone mapping 曲線設計的核心問題在於：PQ 訊號編碼範圍達 10,000 cd/m²[^1]，但 panel 峰值亮度有限（例如 600～1000 cd/m²）。FW 若直接 clamp 到 panel 峰值，高光區域所有超出部分都壓成同一亮度，失去細節。ITU-R BT.2408-9 說明，部分顯示器會在峰值輸出能力處 clip，部分則採 soft-clip tone mapping[^2]。ITU-R BT.2390-12 則說明 EETF（electrical-electrical transfer function，電電轉換函數）應提供「toe 與 knee」來 graceful roll off 高光與暗部[^3]。

### Tone mapping 讀取與修正流程

下圖說明 FW 如何從 EDID 讀取 HDR static metadata、計算 knee 參數、經雙 bank 原子 commit 下發到 scaler。

```mermaid
%% 圖：HDR tone mapping 參數讀取與 vblank 原子 commit 流程
flowchart TD
    A[EDID 0x50 讀取 HDR static metadata SM_0] --> B[解析 MaxCLL / MaxFALL]
    B --> C{MaxCLL/MaxFALL 為 0？}
    C -- 是 --> D[fallback 到 panel_peak / panel_peak/2]
    C -- 否 --> E[使用 EDID 宣告值]
    D --> F[計算 knee 起始點 KS = 1.5 × maxLum − 0.5]
    E --> F
    F --> G[hermite spline roll-off，中央區域 1:1 映射]
    G --> H[雙 bank 寫入 scaler tone mapping register]
    H --> I[vblank 原子 commit]
    I --> J[panel 輸出 HDR 畫面]
```

### 位址與欄位對照（示意）

下表為 EDID / CTA-861 HDR static metadata 相關欄位的示意對照。實際位元定義與頁碼需對照 CTA-861 官方規格（本地未找到公開頁碼，標示意）。

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
|------|-----------|------|------|--------|
| EDID 0x50 | 1 byte | I2C 位址 | EDID E-DDC 讀寫位址（ddcutil / MCCS 公開定義） | 0x50 |
| DDC/CI 0x37 | 1 byte | DDC/CI I2C 位址 | 顯示器控制通道的 I2C 位址，不是 VCP 碼（ddcutil／MCCS 公開定義） | 0x37 |
| EDID HDR SM_0 | 變長 | MaxCLL | Maximum Content Light Level，cd/m²（CTA-861，位元定義待查證） | 待查證 |
| EDID HDR SM_0 | 變長 | MaxFALL | Maximum Frame Average Light Level，cd/m²（CTA-861，位元定義待查證） | 待查證 |
| SCALER_TM_KNEE_ADDR | 1 byte（示意） | Tone mapping knee | Knee 起始點 KS，正規化 0～1（示意地址，非實際晶片規格） | 0.6 |
| SCALER_TM_CLIP_EN_ADDR | 1 byte（示意） | Clip enable | 0x00=bypass，0x01=啟用 tone mapping（示意地址，非實際晶片規格） | 0x01 |
| SCALER_TM_VBLANK_COMMIT | 1 byte（示意） | Vblank commit | 原子 commit 旗標，避免半新半舊（示意地址，非實際晶片規格） | 0x01 |

> **提示**：表中 SCALER_TM_* 位址均為示意，非出自公開 datasheet，註解 `/* 示意地址，非實際晶片規格 */`；實作時必須對照手上的 scaler NDA datasheet。

### 韌體修正原始碼（示意）

下列 C 片段為示意，暫存器地址與 Macro 名稱非出自公開 datasheet，均標註 `/* 示意地址，非實際晶片規格 */`；DDC/CI 與 EDID 位址（0x50 EDID、DDC/CI 0x37）為公開定義，已註明來源。

```c
/* 示意地址，非實際晶片規格 */
#define SCALER_TM_KNEE_ADDR       0x1F40   /* tone mapping knee 設定（示意） */
#define SCALER_TM_CLIP_EN_ADDR    0x1F44   /* tone mapping clip 使能（示意） */
#define SCALER_TM_VBLANK_COMMIT   0x1F48   /* vblank 原子 commit 旗標（示意） */

/* 已查證：EDID 位址 0x50、DDC/CI 位址 0x37（ddcutil / MCCS 公開定義）。
   EDID HDR static metadata block（SM_0）MaxCLL/MaxFALL 欄位出處：CTA-861（需會員/NDA，此處未查到公開頁碼，標示意）。
   PQ / HLG：SMPTE ST 2084（2014）、ITU-R BT.2100 Table 4 / Table 5、H.273 code point 16（kernel drm_color_management 公開文件）。 */

typedef struct {
    uint16_t max_cll;   /* MaxCLL, cd/m²，來自 EDID HDR static metadata */
    uint16_t max_fall;  /* MaxFALL, cd/m²，來自 EDID HDR static metadata */
    uint16_t panel_peak;/* panel 峰值亮度，cd/m²，來自 panel spec / EDID */
    bool     hdr_mode;
} tm_cfg_t;

/* PQ 逆 EOTF：係數來自 SMPTE ST 2084 / ITU-R BT.2100 Annex 2，此處只引用公式結構，
   具體係數與頁碼需對照官方規格（未編造）。 */
static float pq_eotf_inverse(float c)
{
    /* 示意：PQ 逆 EOTF，實作係數待查證 */
    return 0.0f;
}

/* Knee roll-off：參考 ITU-R BT.2390-12 EETF，KS = 1.5*maxLum - 0.5，hermite spline。
   具體係數與精確頁碼待查證（PDF 為二進位，未能擷取頁碼）。 */
static float tm_knee_rolloff(float e1, float ks, float max_lum)
{
    if (e1 < ks) return e1;                 /* 中央區域 1:1 映射 */
    /* hermite spline roll-off，示意，係數來自 BT.2390-12 §5，待查證 */
    return e1; /* 待實作 */
}

void tone_mapping_commit(tm_cfg_t *cfg)
{
    if (!cfg->hdr_mode) {
        /* SDR 模式：bypass tone mapping，直接 gamma，避免 SDR 內容被誤壓 */
        Scaler_Write_Register_Byte(SCALER_TM_CLIP_EN_ADDR, 0x00); /* 示意地址 */
        return;
    }

    /* 讀取 EDID HDR static metadata MaxCLL/MaxFALL（EDID I2C 0x50，不是 DDC/CI 0x37；位址見 ddcutil。
       解析 SM_0 區塊出處 CTA-861，此處為示意）。全零 = unknown，fallback 到 panel 能量。 */
    uint16_t max_cll = edid_read_max_cll();   /* 示意函數，DDC/CI 讀 EDID 已查證 */
    uint16_t max_fall = edid_read_max_fall(); /* 示意函數，DDC/CI 讀 EDID 已查證 */
    if (max_cll == 0) max_cll = cfg->panel_peak;
    if (max_fall == 0) max_fall = cfg->panel_peak / 2;

    /* 待查證：這裡把 panel 峰值 cd/m² 除以 10000 當成 BT.2390 的 maxLum。規格裡的 maxLum 是否為 PQ 正規化值，本文沒有 PDF 頁碼。係數 1.5 與 0.5 未改。 */
    float ks = 1.5f * (float)cfg->panel_peak / 10000.0f - 0.5f;
    if (ks < 0.0f) ks = 0.0f;
    if (ks > 1.0f) ks = 1.0f;

    /* 雙 bank + vblank 原子 commit，避免切模式閃色與半新半舊（參考既有 3D LUT 雙 bank 做法） */
    Scaler_Write_Register_Byte(SCALER_TM_KNEE_ADDR, float_to_reg(ks)); /* 示意地址 */
    Scaler_Write_Register_Byte(SCALER_TM_CLIP_EN_ADDR, 0x01);           /* 示意地址 */
    Scaler_Write_Register_Byte(SCALER_TM_VBLANK_COMMIT, 0x01);          /* 示意地址：vblank commit */
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

一支 4K 144Hz Mini-LED 顯示器在 HDR10 模式下，高光場景出現「死白」與色階斷層；SDR 內容切換回 HDR 後色彩偏暖。客戶回報（客訴）高光細節全丟，認證送測時 DisplayHDR 高光保持項目失敗。根因懷疑為 FW tone mapping 曲線採全域 hard clip，未依 panel 峰值亮度與 MaxCLL/MaxFALL 做 knee roll-off，且未正確解析 EDID / CTA-861 HDR static metadata 的 MaxCLL/MaxFALL 欄位。

量測現象：高光區域所有超出 panel 峰值的 PQ 訊號都被 clamp 到同一亮度，失去細節；SDR↔HDR 切換時色溫不一致。協定層分析：EDID HDR static metadata block（SM_0）的 MaxCLL/MaxFALL 若全零代表 unknown，FW 若不讀取或不 fallback 到 panel 能量，tone mapping 參數會錯誤。不要把 HDMI AVI InfoFrame、InfoFrame type 0x07、HF-VSDB 寫成同一件事，也不要寫成接收端要在 HF-VSDB 寫入 MaxCLL（待查證：三種結構不同，寫入方向沒有頁碼）。0x07 未改。

## 新人避坑指南

1. **不要把 PQ 當純 gamma 處理。** PQ 是 SMPTE ST 2084 / ITU-R BT.2100 定義的絕對亮度傳輸函數，編碼範圍達 10,000 cd/m²[^1]，不能直接套用 gamma 2.2 查表。
2. **Hard clip 是最後手段，不是預設。** 全域 hard clip 會把高光細節壓死，DisplayHDR 認證的高光保持項目會失敗。應先評估 panel 峰值亮度，再決定是直通、knee roll-off 還是 clip。
3. **MaxCLL/MaxFALL 全零不等於沒有 HDR。** CTA-861 規定全零代表 unknown，FW 必須 fallback 到 panel 能量（panel_peak 與 panel_peak/2），不能用 0 當作 knee 起始點，否則 tone mapping 曲線會錯得離譜。
4. **暫存器地址不要硬編碼成真實晶片規格。** 示意地址必須註解 `/* 示意地址，非實際晶片規格 */`，實作時對照 NDA datasheet。DDC/CI 0x37、EDID 0x50 是公開定義，可以直接用。
5. **切模式要原子 commit。** 使用雙 bank + vblank commit，避免 tone mapping 參數半新半舊造成閃色或半新半舊的畫面。
6. **SDR 模式要 bypass tone mapping。** hdr_mode 為 false 時關閉 clip enable，直接走 gamma 管線，避免 SDR 內容被誤壓導致色彩偏暖。

## 思考題

ITU-R BT.2390-12 規定 knee 起始點 KS = 1.5 × maxLum − 0.5，這個公式中的 1.5 與 0.5 係數來自哪一節、哪一頁？如果 panel 峰值亮度是 600 cd/m²，正規化到 0～1 後 KS 等於多少？答案請對照官方 ITU-R BT.2390-12 PDF，並標註頁碼。

<details>
<summary>參考方向（不給直接答案）</summary>
查 ITU-R BT.2390-12 §5 Calculating the EETF，hermite spline 係數與 KS 公式的精確出處。
</details>

## 常見問題

### Q：HGIG 是什麼？FW 要不要實作？
A：HGIG（HDR Games Interest Group）是遊戲 HDR tone mapping 的業界指引。筆記中標註：具體參數與實作細節未在公開來源找到，標「待查證」，需查 HGIG 官方文件或業界慣例。

### Q：PQ 與 HLG 哪個需要 tone mapping？
A：PQ 是絕對系統，峰值 10,000 cd/m²，超出顯示器能力者需 tone mapping（clip 至峰值或 soft-clip）；HLG 是相對系統，隨顯示器峰值縮放，通常不需要額外 tone mapping[^4]。具體行為依 ITU-R BT.2100 Table 4（PQ）與 Table 5（HLG）實作。

### Q：MaxCLL/MaxFALL 從哪裡讀？
A：從 EDID / CTA-861 HDR static metadata block（SM_0）讀取，位址 EDID 0x50（已查證）；SM_0 區塊的位元定義出處 CTA-861，需會員/NDA，此處未查到公開頁碼，標示意。全零時 fallback 到 panel 能量。

## 參考資料

[^1]: Recommendation ITU-R BT.2100-3 (02/2025)，Image parameter values for high dynamic range television for use in production and international programme exchange。PQ 與 HLG 傳輸函數，Annex 2 電光/光電轉換函數參數化表示。https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2100-3-202502-I!!PDF-E.pdf（官方，頁碼待查證）
[^2]: Report ITU-R BT.2408-9 (03/2026)，Guidelines for operational practices in high dynamic range television production。顯示器 tone mapping：clip vs soft-clip，EETF 具 toe 與 knee 做 graceful roll-off（§3.1 Display of PQ signals，§3.1.1 Mapping to displays with limited luminance range，依 websearch 摘錄約第 12 頁，非整頁核對，待查證）。https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.2408-9-2026-PDF-E.pdf（官方，頁碼約）
[^3]: Report ITU-R BT.2390-12 (03/2025)，High dynamic range television for production and international programme exchange。EETF tone mapping，中央區域 1:1 映射，knee roll-off（hermite spline），KS = 1.5 maxLum – 0.5（§5 Calculating the EETF，依 websearch 摘錄約第 23 頁，非整頁核對，待查證）。https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.2390-12-2025-PDF-E.pdf（官方，頁碼約）
[^4]: BBC R&D，Hybrid Log-Gamma and Displayed Light。PQ 絕對系統峰值 10,000 cd/m²，超出顯示器能力者需 tone mapping（clip 至峰值），HLG 相對系統隨顯示器峰值縮放。https://downloads.bbc.co.uk/rd/pubs/papers/HDR/BBC_HDRTV_HLG_and_Displayed_Light.pdf（非官方，頁碼待查證）

注意：ITU、CTA、SMPTE 規格多為會員或付費文件，以上頁碼依 websearch 摘錄標註「約」，實作時請對照手上的 NDA 文件與官方 PDF，未能確認者已標「待查證」。
