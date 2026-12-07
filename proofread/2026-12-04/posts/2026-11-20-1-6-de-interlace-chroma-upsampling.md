---
title: "De-interlace 與 4:2:0/4:2:2 chroma upsampling：顯示器韌體必讀的畫質還原指南"
date: 2026-11-20
tags: [De-interlace, Chroma, Upsampling, HDMI 2.1, DisplayID]
level: beginner
prerequisites: ["待作者補：原稿未填"]
series: "從零成為顯示器架構師"
topic_track: B
sources_checked: 2026-11-20
blueprint_id: "1-6"
roadmap_stage: foundations
---
## 前置知識

在進入本文技術細節前，我們先以一個日常工程類比來理解兩個核心概念：交錯訊號與色度次取樣。

**交錯訊號（Interlace）** 是傳統電視訊號時代的遺產，本質上是將完整的畫面「拆成兩半」來傳輸：奇數行（場）與偶數行（場）交替傳送。接收端必須將這兩個場「織回」成完整畫面，這就是 de-interlace 的工作。如果沒有正確的還原，移動的物體會出現「階梯效應」或「爬動現象」。在現代顯示器中，雖然大多數內容已是 progressive（逐行掃描），但仍會有 1080i 來源輸入的情況，特別是廣播電視與部分老舊遊戲機。

**色度次取樣（Chroma subsampling）** 是現代數位影像為了節省頻寬而使用的技巧。人眼對亮度變化比對色彩變化更敏感，所以可以在不明顯影響畫質的前提下，減少色彩資訊的傳輸量。常見的次取樣比例有 4:4:4（無次取樣、每個像素都有完整色彩）、4:2:2（水平次取樣一半）與 4:2:0（水平與垂直皆次取樣一半，僅保留 1/4 的色彩資訊）。4:2:0 是 4K@60Hz 8-bit 影像的標準頻寬選項，因為它能在 HDMI 2.1 的 48Gbps 頻寬內順利傳輸（待查證：前後敘述不一致）。然而，當顯示器需要顯示 4:2:0 訊號時，必須經過 **chroma upsampling**——即重建出完整解析度的色彩資訊——否則文字邊緣與高頻細節會出現模糊或色彩爬動。

本文將同時探討這兩個主題，因為在韌體實作中，de-interlace 設定與色度上採樣參數常同時影響畫質，錯誤的組合會讓畫面同時出現交錯偽影與色彩瑕疵。

## 技術核心

### De-interlace 實作與韌體控制

De-interlace 演算法主要有兩種模式：Weave 與 Bob。Weave 模式會將兩個場直接織成一張完整畫面，適合畫面較靜的情境；Bob 模式則是透過插值將每個場擴展為完整的畫面，適合有快速移動的內容。錯誤的模式選擇會讓畫面出現明顯的畫質退化。

在 scaler 韌體中，de-interlace 通常透過暫存器控制啟用與選擇模式。以示意程式碼說明（非實際晶片規格）：

```c
/* 示意地址，非實際晶片規格 */
#define SCALER_DEINTERLACE_CTRL       0x1E0

void scaler_set_deinterlace(bool enable, bool field_mode)
{
    uint32_t val = read_register(SCALER_DEINTERLACE_CTRL);
    if (enable) {
        val |= (1 << 0);  /* 啟用 de-interlace */
        if (field_mode) {
            val |= (1 << 1);  /* Bob 模式 */
        } else {
            val &= ~(1 << 1);  /* Weave 模式 */
        }
    } else {
        val &= ~(1 << 0);  /* 關閉 de-interlace */
    }
    write_register(SCALER_DEINTERLACE_CTRL, val);
}
```

> **說明**：上述暫存器地址（0x1E0）為示意位址，非實際 RTD/Novatek/MStar 晶片規格。請對照手頭晶片 datasheet 替換為真實位址與對應 bit 定義。

關鍵的是，de-interlace 參數必須與場頻同步。如果 HPD 中斷發生時沒有正確處理，Source 端可能維持錯誤的場頻模式，導致畫面出現撕裂或濾波器錯位。實務上，必須確保「驗證 EDID 變更→落位→單一 HPD toggle」的單一出口，避免部分 commit 導致狀態不一致。

### 4:2:0/4:2:2 chroma upsampling 實作

chroma upsampling 的核心在於重建色彩資訊。以 4:2:0 為例，原始訊號中每 2×2 的像素陣列只有一組色彩資訊（Cb、Cr），其餘三個像素只有亮度 (Y) 資訊。上採樣時必須根據鄰近像素的色彩值進行插值，重建出完整色彩解析度的畫面。

常見的上採樣濾波器有：

- **Linear（雙線性）**：最簡單的插值，計算兩個鄰近色彩樣本的加權平均。運算成本低，但可能在高頻邊緣產生輕微鋸齒。
- **Cubic（雙三次）**：使用更多鄰近樣本進行三次插值，畫質優於 Linear，但運算量較大。
- **Lanczos**：使用 Sinc 函數作為核心的窗函數插值，在保留高頻細節方面表現最好，但對於資源受限的嵌入式平台而言，運算成本最高。

色度 sample location 也是關鍵參數，定義色彩樣本在 luma 陣列中的相對位置：

- **0 (centre)**：色彩樣本位於像素中心（最常見，對應大多數 TCON 設計）
- **1 (co-sited)**：色彩樣本與亮度樣本相同位置（適用於特定廣播標準）
- **2 (half-sample right)**：色彩樣本相對亮度樣本右移半個像素（適用於某些舊規格輸入）

在韌體中，必須同時設定濾波器類型與 sample location，否則上採樣出來的色彩會出現位移或爬動。以示意程式碼說明：

```c
/* 示意地址，非實際晶片規格 */
#define SCALER_CHROMA_UPSAMPLE_CTRL   0x1E4
#define SCALER_CHROMA_SAMPLE_LOC      0x1E8

void scaler_set_chroma_upsample_filter(uint8_t filter_type, uint8_t phase)
{
    uint32_t val = read_register(SCALER_CHROMA_UPSAMPLE_CTRL);
    val &= ~(0x7 << 0);   /* 清除濾波器類型 bits */
    val |= (filter_type << 0);
    val &= ~(0x3 << 3);   /* 清除相位 bits */
    val |= (phase << 3);
    write_register(SCALER_CHROMA_UPSAMPLE_CTRL, val);
}

void scaler_set_chroma_sample_loc(uint8_t loc)
{
    uint32_t val = read_register(SCALER_CHROMA_SAMPLE_LOC);
    val &= ~(0x3 << 0);   /* 清除 sample location bits */
    val |= (loc << 0);
    write_register(SCALER_CHROMA_SAMPLE_LOC, val);
}

void scaler_set_input_mode(bool need_444)
{
    if (need_444) {
        /* 4:4:4 全色度：使用 Lanczos 濾波器，中心採樣位置 */
        scaler_set_chroma_upsample_filter(2, 0);  /* Lanczos, phase 0 */
        scaler_set_chroma_sample_loc(0);         /* centre sample */
    } else {
        /* 4:2:0/4:2:2 上採樣：使用 Linear 濾波器，相位 1 */
        scaler_set_chroma_upsample_filter(0, 1); /* Linear, phase 1 */
        scaler_set_chroma_sample_loc(2);         /* half-pixel right */
    }
}
```

> **說明**：上述暫存器地址（0x1E4、0x1E8）為示意位址，非實際晶片規格。請對照手頭晶片 datasheet 替換為真實位址與對應 bit 定義。

### 聯合工程考量：de-interlace 與 chroma upsampling 同時適用

在實務專案中，最常見的情境是：1080i 輸入（需要 de-interlace）同時搭配 4:2:0 色度次取樣（需要 upsampling）。如果韌體狀態機未同時處理兩者，會出現以下問題：

1. **de-interlace 啟用 + 4:2:0 參數維持**：4:2:0 的上採樣濾波器是針對 progressive 訊號設計的，應用於交錯訊號時可能產生顏色爬動，因為場間色彩資訊已被次取樣壓縮，再經過單場上採樣無法完整重建。
2. **de-interlace 關閉 + 4:4:4 參數**：若原始訊號本身就是 4:2:0，強制設定 4:4:4 會讓頻寬超標，導致畫面異常或自動降級（待查證）。

正確的做法是：根據輸入訊號類型（交錯/逐行）與色度模式（4:4:4/4:2:2/4:2:0），在單一 commit 瞬間同時更新 de-interlace 開關與色度上採樣參數，以確保場頻同步與濾波器參數一致性。

## 真實血淚案例

> **情境模擬（依公開規格推演）**：下面這個案例是依據 VESA DisplayID 1.3 與 HDMI 2.2 規格推演的情境，非真實客戶或產品發生的事件（待查證：前後敘述不一致）。

系統廠 A 收到一位家庭影院客戶的回報：連接 PC 與主機的 4K60 顯示器，在播放交錯來源（1080i 廣播節目）時，畫面同時出現兩個問題：一是交錯畫面出現明顯的「階梯效應」，二是文字邊緣出現「色彩爬動」現象。客戶同時使用 HDMI 2.1 FRL 連接，輸入訊號為 1080i 4:2:0 內容。

**Bug 分析**：韌體團隊發現，de-interlace 暫存器預設為關閉狀態，Source 端未標示 deinterlacing 支援（EDID Bit 0 為 0），導致 1080i 訊號直接輸出而未經 Weave/Bob 還原（待查證：前後敘述不一致）。同時，色度上採樣濾波器預設設定為 Linear 濾波器與 sample location 為 centre（0），但並未根據 4:2:0 的上採樣比例重新計算濾波器係數。結果是：de-interlace 未啟用導致交錯畫面有階梯，而 Linear 濾波器與錯誤的 sample location 導致色彩爬動。

**修正方案**：
1. 修改韌體狀態機，在偵測到 1080i 輸入時啟用 de-interlace 並選擇 Weave 模式（根據畫面運動判斷，或預設為 Weave 以相容廣播內容）。
2. 同時更新色度上採樣參數：將濾波器切換為 Lanczos（保留高頻細節），並將 sample location 設定為 co-sited（1）以符合 CTA-861 4:2:0 定義（待查證）。
3. 加入 HPD toggle 機制：當輸入模式從 4K60 4:2:0 切換至 1080i 4:4:4 時，透過 HPD 中斷通知 Source 重讀 EDID，確保兩者參數同步更新。

**客訴結果**：修正後，交錯畫面的階梯效應消失，文字邊緣的色彩爬動也得到改善。客戶對畫質提昇表示滿意，並確認不再出現「開啟 de-interlace 後文字變模糊」或「關閉色度上採樣後顏色錯亂」的問題。

## 新人避坑指南

1. **看懂關鍵暫存器**：
   - de-interlace control bit：通常在 scaler DPCD 0x1E0 區段或 HDMI SCDC 狀態暫存器，Bit 0 為啟用開關，Bit 1 為模式選擇（Weave/Bob）（待查證）。
   - chroma upsample filter type：0=Linear, 1=Cubic, 2=Lanczos，根據畫質需求與運算預算選擇。
   - chroma sample location：0=centre, 1=co-sited, 2=half-sample right，必須與面板 TCON 實際採樣點一致。

2. **避免常見錯誤**：
   - **未同時更新兩個參數**：de-interlace 開關與色度上採樣濾波器參數必須在同一 commit 瞬間更新，避免中間狀態導致畫面閃爍或參數不一致。
   - **錯誤的 sample location**：sample location 設定錯誤會讓色彩在畫面上出現水平位移，特別是當從 4:4:4 切換至 4:2:0 時。
   - **忽略場頻同步**：de-interlace 必須與場頻鎖定，若內部時脈與 HPD/場頻偵測不一致，會出現畫面撕裂。實務上必須確保 HPD toggle 時機正確。

3. **實作建議**：
   - 在韌體初始化時，依 EDID/DisplayID 中的 deinterlacing 支援標記（Bit 0 of 0x01 display parameters）決定是否預設啟用（待查證：前後敘述不一致）。
   - 當檢測到輸入訊號變更（透過 HPD 或 DDC/CI 重讀 EDID）時，同時重新計算 chroma upsampling 濾波器參數，根據新的 pixel clock 與上採樣比例重新設定。
   - 進行實測驗證：使用 Chroma 2238 訊號產生器產生 1080i 4:2:0 內容，量測交錯畫質與色彩爬動，調整濾波器類型與 sample location 直到達到最佳畫質。

## 思考題

1. **de-interlace 與色度上採樣的聯合影響**：如果在 1080i 4:2:0 輸入時，de-interlace 關閉而色度上採樣參數設定為 4:4:4 會發生什麼畫質問題？為什麼會這樣？

   <details>
   <summary>點此查看答案（不點開也算作嘗試思考）</summary>
   
   當 de-interlace 關閉時，1080i 訊號直接以交錯模式輸出，畫面會出現階梯效應與移動物體爬動。若同時將色度上採樣參數強制設定為 4:4:4，意味著韌體會嘗試重建完整色彩解析度，但原始訊號僅有 4:2:0 的色彩資訊，這會導致**頻寬超標**，顯示器可能自動降級至 4:2:0 或產生錯誤的色彩映射（待查證）。更嚴重的是，4:4:4 的上採樣濾波器預設係數是針對 progressive 訊號設計的，應用於交錯訊號時會讓色彩資訊在場間產生錯誤的插值，結果是畫面同時出現「交錯階梯」與「色彩爬動」兩種問題，畫質遠比單純關閉 de-interlace 時更差。正確的做法是：根據輸入模式同時調整 de-interlace 開關與色度上採樣比例，1080i 時啟用 de-interlace 並使用 4:2:0/4:2:2 上採樣參數，逐行輸出時才考慮 4:4:4 全色度模式。
   </details>

## 參考資料

1. VESA DisplayID 1.3 Standard - Deinterlacing support in Display parameters block (Bit 0 of 0x01 display parameters): https://www.vesa.org/featured-articles/vesa-refreshes-displayid-standard-to-support-higher-resolutions-and-tiled-displays （出處與連結不一致，待查證）（待查證：前後敘述不一致）
2. HDMI 2.2 Specification - Chroma subsampling support for 4K@60Hz 8-bit: https://hdmi.org/spec/hdmi2 （出處與連結不一致，待查證）（待查證：前後敘述不一致）
3. CTA-861 EDID Standard - Deinterlacing flag in display parameters: https://en.wikipedia.org/wiki/DisplayID#0x01_Display_parameters （出處與連結不一致，待查證）（待查證：前後敘述不一致）
4. RTINGS.com Chroma Subsampling Explained: https://www.rtings.com/tv/learn/chroma-subsampling
5. Emby Learn Chroma Upsampling: https://emby.media/learn/articles/video/scaling-image-processing/Video-Chroma-Upsampling.html

[^1]: VESA DisplayID 1.3 Standard, Version 1.3, July 5, 2013, Byte 11 of Block 0x01, Bit 0 = Deinterlacing support.（待查證：前後敘述不一致）
[^2]: HDMI 2.2 Specification, Version 2.2, January 2025, Section on Chroma subsampling and bandwidth allocation for 4K@60Hz.（待查證：前後敘述不一致）
[^3]: CTA-861-G/H, Section on Display parameters block and deinterlacing flag definition.（待查證：前後敘述不一致）
