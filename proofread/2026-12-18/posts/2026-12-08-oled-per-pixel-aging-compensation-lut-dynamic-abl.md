---
title: "OLED 殘影補不回來、HDR 亮度忽快忽慢？per-pixel 老化補償 LUT 與動態 ABL 曲線的韌體實作"
date: 2026-12-08
tags: [OLED, Burn-in, Aging Compensation, ABL, QD-OLED, LUT, NVRAM]
level: advanced
prerequisites: ["OLED burn-in 保護：pixel shift、ABL、pixel refresh 的 FW 實作", "OLED 終身期預測與動態防燒屏演算法", "3D LUT 動態插值與模式切換", "3D LUT 硬體 DMA 遷移與雙 bank commit"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-08
---

## 前置知識

OLED 面板不像 LCD 需要一整片背光，它是每個子像素（sub-pixel）自己發光。你可以把它想成一整排各自獨立工作的燈泡：每一顆都能單獨調亮暗，好處是黑可以黑到全關、對比度極高；壞處是每顆燈泡的老化速度不一樣。

用久了，OLED 的發光材料效率會下降。同一組驅動碼值（同一份電流指令）送進去，老化的像素輸出亮度會比新像素低。如果某個區域長期顯示固定內容，例如交易軟體的工具列、遊戲的 HUD、Windows 開始列，那塊區域的像素就比鄰居累積更多應力（stress），褪得更快。等哪天你切到全畫面 50% 灰階，就會看到淡淡的殘影。這就是大家常說的燒屏（burn-in）。本質上它不是「燒」，而是老化不均勻的時間曝光問題。

這條路上有三個關鍵詞要先分清楚：

- **應力（stress）**：像素累積的劣化量。它跟亮多久、多亮、多熱、用什麼灰階與更新率都有關，不只是開機時數。
- **老化補償（aging compensation）**：既然老像素會變暗，韌體就在驅動資料上加一點增益，把它拉回目標亮度。補償做得越細（per-pixel 或 per-zone），殘影修得越準。
- **ABL（Automatic Brightness Limiter，自動亮度限制）**：OLED 的亮度直接綁定電流、發熱與壽命。當整個畫面平均很亮時，總電流會太兇，ABL 就壓低亮度上限來保護面板。它不是畫質功能，是可靠度機制。

這一篇要解兩個在 DVT 後期最容易冒出來的客訴：一是「長時間固定畫面後殘影」——代表補償不夠細；二是「HDR 高亮度場景亮度忽快忽慢地喘氣」——代表 ABL 曲線設計得太死。兩件事其實是同一個系統的兩面：老化補償決定「怎麼把暗的拉回來」，動態 ABL 決定「還剩多少亮度預算可以拉」。

## 技術核心

先把整個系統的資料流攤開來看。老化補償與 ABL 不是兩個獨立模組，而是共用同一份老化估計與溫度資訊的閉環。

```mermaid
%% 圖：OLED 老化補償與動態 ABL 資料流
flowchart LR
    IN[輸入畫面] --> STAT[畫面統計引擎<br/>APL、灰階分佈]
    STAT --> AGING[老化應力累積<br/>APL × 溫度因子]
    AGING --> LUT[per-zone 補償 LUT<br/>Q10 增益]
    AGING --> ABL[動態 ABL 曲線<br/>APL + 溫度 + 老化比]
    TMP[面板溫度 ADC] --> AGING
    TMP --> ABL
    LUT --> PIPE[補償 pipeline]
    ABL --> PIPE
    IN --> PIPE
    PIPE --> OUT[面板驅動]
    AGING -.-> NVRAM[NVRAM 老化記錄<br/>節流+磨損平衡]
```

### 補償 LUT 的資料結構

補償 LUT 的核心是一張「每區塊增益表」。下表的欄位與數值都是示意，用來講清楚資料怎麼組織，不是任何晶片的真實格式（待查證）。

表 1．per-zone 老化補償與老化記錄資料結構（示意）

| 欄位 | 型別 | 說明 | 範例值 |
| --- | --- | --- | --- |
| `gain_q10[36][64]` | uint16 | 每區塊補償增益，Q10 定點（1024 = 1.0×） | 1024～1126 |
| `stress_acc[36][64]` | uint32 | 每區塊累積應力，任意單位，需定義飽和 | 情境假設 |
| `crc32` | uint32 | 補償表與老化記錄的完整性檢查 | — |
| `version` | uint32 | 補償表版本，用於回退判斷 | 遞增 |
| `max_temp_c` | uint16 | 觀測到的最高面板溫度 | 情境假設 |
| `total_on_minutes` | uint32 | 累積開機分鐘數，需注意溢位 | — |

Q10 的意思是「實際值乘以 1024 的整數」。1.0 倍增益寫成 1024，1.1 倍寫成約 1126。用定點數是因為多數 scaler 的補償引擎沒有浮點單元，整數運算才跑得動（個人經驗推論）。

要注意的是，這張表有多大、更新多快，取決於面板或 TCON 給你的介面是「像素級」還是「區塊級」。真正 per-pixel 的補償表對一塊 4K 面板就是 3840×2160×2 bytes 起跳，不可能每秒全域重寫；多數顯示器方案會落在區塊級（例如 64×36 的網格），再靠插值補細節。這一點一定要在專案初期就跟面板廠問清楚，否則資料結構會整個對不上。

### 老化累積模型

最常見的第一版錯誤，是只拿「開機時數」當老化指標。可是同樣開 100 小時，全黑桌面跟全白桌面對面板的應力差很多。公開研究指出，frame rate、PWM、灰階與溫度都會影響 OLED 的亮度衰減，單一計時器不足以代表實際劣化[^1]。實務上至少要把 APL 與溫度放進模型：

```c
/* 示意：老化應力累積，參數皆為情境假設，非實際晶片規格 */
static void oled_aging_tick(uint16_t apl_percent, int16_t temp_c)
{
    uint32_t temp_factor_q10 = 1024u;
    if (temp_c > 35) {
        /* 高溫加速老化，每度高於 35°C 乘一個因子，待查證實際係數 */
        temp_factor_q10 = 1024u + (uint32_t)(temp_c - 35) * 10u;
    }
    uint32_t delta = ((uint32_t)apl_percent * temp_factor_q10) / 1024u;

    for (uint32_t y = 0; y < COMP_GRID_H; y++) {
        for (uint32_t x = 0; x < COMP_GRID_W; x++) {
            g_aging.stress_acc[y][x] += delta; /* 真實版應依畫面內容分區加權 */
        }
    }
    if ((uint16_t)temp_c > g_aging.max_temp_c) {
        g_aging.max_temp_c = (uint16_t)temp_c;
    }
    g_aging.total_on_minutes++; /* 示意，呼叫週期未定義，待查證，不可照抄 */
}
```

上面刻意把「分區加權」簡化成全域累加，只是為了讓主流程看得懂。真實產品要由畫面統計引擎算出每個區塊實際吃了多少亮度，否則固定工具列的區域不會比別區累積得更快，補償也就無從下手。

應力累積的第一個坑是**單位與飽和**。你要先定義這個計數器代表什麼（分鐘、幀、亮度積分），然後明確規定它到頂之後的行為。如果放任 32-bit 計數器溢位後反轉歸零，累積了好幾個月的歷史會瞬間「回春」，補償整個失效，而且這種 bug 往往要到量產後才被抓到（個人經驗推論）。

### 動態 ABL 曲線

固定 ABL 曲線的問題很直接：它在低溫、低老化時過度限亮，白白浪費亮度餘裕；在高溫、高 APL 長時間負載時又反應太慢，面板持續升溫、加速老化。ABL 本質上是「亮度」與「可靠度」的即時折衷，曲線應該由目前 APL、面板溫度、累積老化程度三個輸入共同決定（各家 scaler 與 TCON 的實作細節待查證）。

```c
/* 示意：依 APL、溫度、老化比計算 ABL 亮度上限（0~1024）。
 * 所有閾值與斜率皆為情境假設，需由面板可靠度實驗校正。 */
static uint16_t abl_calc_limit_q10(uint16_t apl_percent, int16_t temp_c,
                                   uint16_t aging_ratio_q10)
{
    uint32_t limit = 1024u; /* 1.0 = 不限 */

    if (apl_percent > 25u) {
        /* APL 25%~100% 線性從 1.0 降到約 0.70 */
        uint32_t x = (uint32_t)(apl_percent - 25u); /* 0~75 */
        limit = 1024u - ((1024u - 717u) * x) / 75u;
    }

    if (temp_c > 55) { /* 溫度警戒點，情境假設，待查證面板規格 */
        uint32_t over = (uint32_t)(temp_c - 55);
        uint32_t derate = 1024u - over * 20u; /* 每度降約 2%，情境假設 */
        if (derate < 700u) derate = 700u;
        limit = (limit * derate) / 1024u;
    }

    if (aging_ratio_q10 > 1024u) {
        /* 老化越不均勻，保留越多補償 headroom，全域上限略降 */
        uint32_t headroom = 1024u - ((aging_ratio_q10 - 1024u) / 2u);
        if (headroom < 900u) headroom = 900u;
        limit = (limit * headroom) / 1024u;
    }

    if (temp_c >= 65) { /* 臨界溫度，情境假設 */
        if (limit > 512u) limit = 512u; /* 強制降到約 50%，交熱保護接管 */
    }

    return (uint16_t)(limit < 256u ? 256u : limit);
}
```

兩個設計重點。第一，老化不均勻時要主動**保留 headroom**：補償是把暗區往上拉，但面板總功耗有上限，若同時又用滿 ABL 額度，補償一啟動就會撞到功耗牆。第二，曲線變更要加**斜率限制（slew rate）**。ABL 上限如果跟著 APL 瞬跳，使用者就會看到亮度一階一階地跳動，也就是客訴裡說的「喘氣」。

### 雙緩衝與 vblank 原子提交

補償 LUT 絕對不能在畫面正在掃描（active video）的時候直接改寫。半新半舊的增益資料會讓一幀畫面出現撕裂或閃爍。做法跟 3D LUT 模式切換是同一套原則：先把新表寫進非作用中的 bank，做 CRC 驗證，等 vblank 或 idle 視窗才提交（commit），翻轉作用中 bank。

```mermaid
%% 圖：補償 LUT 雙緩衝 vblank 提交
stateDiagram-v2
    [*] --> Idle
    Idle --> BuildNext: 每 30 分鐘觸發重算
    BuildNext --> WriteBank: 寫入非作用中 bank
    WriteBank --> VerifyCRC: 計算並比對 CRC32
    VerifyCRC --> WaitVblank: CRC 通過
    VerifyCRC --> Rollback: CRC 失敗
    WaitVblank --> Commit: vblank ISR 翻轉 bank
    Commit --> Idle
    Rollback --> Idle: 保留上一個良好 bank
```

圖上「每 30 分鐘觸發重算」在正文沒有對應週期；下文 NVRAM 寫的是每 60 分鐘落盤，兩件事不是同一個計時（待查證），不要把 30 分鐘當成規格。

```c
/* 示意：雙緩衝補償 LUT 提交，暫存器與 DMA 皆非公開規格 */
static void comp_lut_build_and_commit(void)
{
    uint8_t next = (g_active_bank == COMP_BANK_A) ? COMP_BANK_B : COMP_BANK_A;
    comp_lut_t *dst = &g_lut[next];

    uint32_t max_stress = 1u;
    for (uint32_t y = 0; y < COMP_GRID_H; y++)
        for (uint32_t x = 0; x < COMP_GRID_W; x++)
            if (g_aging.stress_acc[y][x] > max_stress)
                max_stress = g_aging.stress_acc[y][x];

    for (uint32_t y = 0; y < COMP_GRID_H; y++) {
        for (uint32_t x = 0; x < COMP_GRID_W; x++) {
            uint32_t stress = g_aging.stress_acc[y][x];
            /* 應力越低補償越大（把相對暗的拉回來），上限 +10% */
            uint32_t delta = ((max_stress - stress) * (COMP_GAIN_MAX - COMP_GAIN_1P0))
                             / max_stress;
            dst->gain_q10[y][x] = (uint16_t)(COMP_GAIN_1P0 + delta);
        }
    }

    dst->version = g_lut[g_active_bank].version + 1u;
    dst->crc32 = crc32_calc(dst->gain_q10, sizeof(dst->gain_q10));

    /* dma_copy 完成後才提交；提交失敗回退上一個良好 bank（皆為示意） */
    /* wait_dma_done(); */
    /* REG_OLED_COMP_COMMIT = (next & 1u) | BIT_VALID; */
    g_active_bank = next;
}
```

這裡有個常見的觀念誤區：補償增益「不是越大越好」。上限 +10% 是為了不讓補償把峰值亮度吃掉太多、也不讓局部過驅（overdrive）加速該區老化形成惡性循環。這個上限要用面板可靠度實驗訂，不能憑感覺。

### NVRAM 寫入與磨損平衡

老化累積資料如果只放 RAM，一斷電就全丟；如果每幾秒就往 flash 寫，SPI NOR 的寫入壽命很快見底。務實的做法是**節流 + 磨損平衡**：平常只更新 RAM，每 60 分鐘或關機前才落盤一次，寫入時帶序號與 CRC，開機時驗證，CRC 失敗就回到保守預設值（不套用可疑補償）。目標面板的 NVRAM 容量與寫入壽命要在設計階段就跟硬體確認（待查證）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 27 吋 QD-OLED 機種進入 DVT 後期，客訴回來兩類問題。第一類：使用者長時間開著固定版面（交易軟體工具列、遊戲 HUD），大約 300 小時後切到 50% 灰階全畫面，看得到淡淡殘影；RMA 回廠的面板在對應區域量到亮度下降約 3%（此為情境假設數值，實際門檻待查證）。第二類：同一台機器在 HDR 高 APL 場景，亮度忽快忽慢地喘氣，使用者抱怨畫面忽明忽暗；但只要把 ABL 關掉，面板溫度在十分鐘內就衝進規格書的警戒區（溫度數值依面板 datasheet，待查證）。

把量測與韌體行為對起來，根因其實是兩個設計債疊在一起。

第一，前一版韌體已經有 pixel shift、logo dimming 與定時 panel refresh，但它們都只能「分散」或「延後」老化，回補不了已經發生的效率差異。而且補償只做到區塊（region）層級，細線條或文字邊緣的殘影修不準。公開研究也顯示，外部補償要靠感測或估計各像素的老化差異後再調整驅動資料，粗粒度的補償在細節上必然失真[^2]。

第二，ABL 用的是固定曲線，只看 APL，沒有把面板溫度與累積老化一起考慮。低溫時它壓得太凶，浪費亮度；高溫高負載時又反應太慢，讓面板持續升溫。更糟的是，舊版會在 active video 期間直接改寫補償表，偶發一幀內新舊資料混用，畫面上就是一道不明顯的閃爍，工程師一開始還以為是面板本身抖動。

修正方向就是前面技術核心那套：把老化記錄改成每區塊累積應力、補償 LUT 走雙緩衝 + CRC + vblank 提交、ABL 曲線吃 APL／溫度／老化比三個輸入並加 slew rate。改完之後，50% 灰階的殘影在同樣 300 小時曝光下明顯變淡，HDR 場景也不再忽明忽暗。（以上改善幅度為情境推演，實測資料需依實驗室條件另行標定。）

## 新人避坑指南

- **先問清楚補償粒度**：面板或 TCON 給的是 per-pixel 還是 per-zone？LUT 格式、最大更新頻率、有沒有支援 vblank commit，這些沒問清楚，資料結構會全部重做。多數資料藏在 NDA 文件裡，只能跟原廠要。
- **老化計數器先定義單位再寫程式**：它代表分鐘、幀還是亮度積分？到頂後飽和還是回繞？沒定義清楚，幾個月後累積歷史會默默歸零。
- **補償增益要設上限**：無上限的過驅會讓該區老化更快，變成「越補越糟」的惡性循環。
- **ABL 曲線一定要做漸變**：直接跳上限，使用者就會看到喘氣。實際做法是把目標限值與目前限值之間做斜率限制。
- **補償表只在安全視窗提交**：vblank 或 idle，雙緩衝 + CRC，失敗回退上一個良好 bank。不要相信「寫很快所以不會被看到」。
- **NVRAM 要節流與磨損平衡**：每幾秒寫一次 flash 是殺壽命的行為；開機驗 CRC，壞了就回保守預設，不要硬套可疑補償。
- **驗證要有固定條件**：量 burn-in 改善時，暖機時間、pattern、亮度、色溫都要固定，否則前後資料根本不能比（實驗室 SOP 待查證）。至少涵蓋 50% 灰階均勻性、靜態圖案老化前後殘影、APL 階梯亮度響應、溫度 chamber 下的 ABL 行為、斷電重開後資料保留。

## 思考題

假設你的目標面板沒有提供價格昂貴的 per-pixel 補償介面，只有 64×36 的區塊級 LUT。使用者抱怨的是「細明體文字邊緣的殘影」。你要怎麼在區塊級補償的限制下，讓文字邊緣的殘影看起來不那麼明顯？

<details>
<summary>提示</summary>
想一想：區塊級補償修的是「大面積的亮度偏差」，那文字邊緣的細線殘影，是不是有其他層（例如 dithering、局部對比增強、pixel shift 的軌跡設計）可以幫忙分散視覺注意力？另外，殘影量測是用相機還是人眼判定？兩者對「看不看得出來」的門檻不同。
</details>

## 常見問題

### 為什麼不能只用開機時數當老化指標？

因為同樣開 100 小時，全黑桌面與全白桌面對面板的應力差很多。frame rate、PWM、灰階與溫度都會影響亮度衰減，單一計時器抓不到這些差異，補償就會抓錯方向[^1]。

### 補償增益可以無上限地往上加嗎？

不行。補償是把暗區拉亮，但面板總功耗與峰值亮度有上限；無上限過驅會讓被補償的區域老化更快，形成惡性循環。實務上要訂一個上限（本文示意為 +10%），並用可靠度實驗校正。

### ABL 會影響 HDR 認證嗎？

會，但要看認證條文。DisplayHDR、ENERGY STAR、TCO 對動態亮度調整各有規範，韌體不能為了護面板而隨意壓亮度。這一塊要對照各認證最新版條文確認（待查證）。

### 老化資料多久寫一次 flash 才安全？

沒有標準答案，取決於 SPI NOR 的寫入壽命與容量。原則是「能少寫就少寫」：平常更新 RAM，固定週期或關機前落盤，並做磨損平衡與 CRC 驗證。目標面板的實際壽命要在設計階段跟硬體確認。

## 參考資料

- Usui, T., Okada, T., Shimizu, T., Nakamura, K., Moriya, M., Katoh, H., "Development of an External Compensation Technique for Burn-in Degradation in a 4K Flexible AMOLED Display", ITE Transactions on Media Technology and Applications, Vol. 10, Issue 4, pp. 159-164, 2022. DOI: https://doi.org/10.3169/mta.10.159 （公開論文頁面，官方）
- Su, J. W. et al., "P-234: A Novel Deburn-in Machine Learning Framework for OLED Displays Considering Frame Rate, PWM, Grayscale, and Temperature", SID Symposium Digest of Technical Papers, 2025. https://sid.org/Portals/sid/Files/SID-Digest/docs/P-234.pdf （公開 PDF；本回合僅依標題與可見摘要引用，完整資料待查證）
- Lincoln Technology Solutions, "Advancing OLED Longevity and Uniformity: How Digital De-Burn-In Compensation reduces OLED burn-in over time using pixel-level data modeling validated by 3000-hour test results", Whitepaper, November 2025. https://lincolntechsolutions.com/wp-content/uploads/2025/11/OLED-De-Burn-In-Compensation-Whitepaper_Lincoln-Technology-Solutions_Nov-2025.pdf （廠商白皮書，非獨立標準，待查證獨立驗證）
- Antonio-Torres, D., Lister, P. F., Newbury, P., "LUT-based compensation model for OLED degradation", Journal of the Society for Information Display, Vol. 13, No. 5, 2005. DOI: https://doi.org/10.1889/1.1927736 （由 P-234 參考文獻可追溯，原文細節待查證）
- 內部延伸閱讀：OLED burn-in 保護：pixel shift、ABL、pixel refresh 的 FW 實作（posts/2026-11-04-oled-burn-in-protection-pixel-shift-abl-pixel-refresh.md）
- 內部延伸閱讀：OLED 終身期預測與動態防燒屏演算法（posts/2026-11-23-oled-lifetime-prediction-dynamic-burnin-prevention.md）

[^1]: Su et al., "P-234: A Novel Deburn-in Machine Learning Framework for OLED Displays Considering Frame Rate, PWM, Grayscale, and Temperature", SID 2025 Digest. 標題與可見摘要顯示模型納入 frame rate、PWM、grayscale、temperature；完整資料待查證原文。
[^2]: Usui et al., ITE Trans. on MTA Vol.10 No.4 (2022), DOI 10.3169/mta.10.159. 摘要指出外部補償可透過感測驅動 TFT 電流並補償 burn-in 與不均勻，本文以 4K flexible AMOLED 為例。
