---
title: "3D LUT 切模式閃怪色、VRR 下半新半舊？雙 Bank 原子 Commit 與 CRC 影子比較一次講清"
date: 2026-12-11
tags: [3D LUT, CRC, VRR, Double Buffer, VESA DisplayHDR, Color Accuracy]
level: advanced
prerequisites: ["3D LUT 動態插值與模式切換：多模式 LUT 載入時序、插值方法與 vblank commit", "3D LUT Tetrahedral 插值在 10-bit/12-bit Pipeline 與 VRR 下的精度與效能取捨", "DisplayHDR CTS 1.2 測試項目與 VESA 官方 test tool"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-11
---

## 前置知識

想像你在玩 4K 144Hz 電競螢幕，OSD 選單裡一鍵切換從「sRGB 模式」到「DCI-P3 廣色域」，或是 HDR10 內容切到 Dolby Vision 動態 Tone Mapping。這背後其實是 Scaler 要在幾毫秒內把一張 33×33×33 的 3D LUT 換掉。原文括號寫約 10 萬個節點，與 33×33×33、以及後表約 108 KB（程式為 33×33×33×3 個位元組）對不上（待查證），不要把約 10 萬當成節點數。

3D LUT（三維查找表）是色彩管線的核心：輸入 RGB 三通道各 10-bit 或 12-bit，經過 Tetrahedral（四面體）或 Trilinear（三線性）插值，輸出校正後的 RGB。為什麼不用單一 3×3 矩陣？因為 LCD/OLED 面板的色域邊界、灰階追蹤、交叉調制都是非線性的，矩陣只能做線性變換，修不了中間色的 crosstalk。

問題來了：Scaler 常見雙 Bank（Bank 0 / Bank 1）架構（個人經驗推論）。一個 Bank 正在給 TCON 掃描輸出，另一個 Bank 給韌體寫入新 LUT。若寫入沒在垂直空白期（vblank）完成、或寫一半就被 TCON 讀走，畫面就會出現「半新半舊 LUT」——上半部還是 sRGB 色域，下半部已經是 DCI-P3，中間一條明顯的色彩分離線，或是 Banding 條紋、亮度閃爍。

在 VESA DisplayHDR CTS（如 DisplayHDR 1400 / True Black 1400）的 Subtitle Flicker 與 Color Accuracy 測試中，這類瞬間色差若超過門檻（Subtitle Flicker 差值 > 10%–13%、ΔE00 飆高），直接認證失敗；量產端則會變成客戶客訴（Claim）。10%–13% 與後文 DisplayHDR 1400「不得超過 13%」「≤ 13%」對不上（待查證），不要當成同一條 CTS 門檻。

本篇要解決的核心：**如何在 VRR（48–240Hz 動態更新率）極短的 vblank 窗格內，安全完成「DMA 載入 → 硬體 CRC 驗證 → 原子 Commit」三步驟，並用 CRC 檢查匯流排有沒有把資料打壞。**

## 技術核心

### 3D LUT 雙緩衝架構與時序圖

```mermaid
%% 圖：3D LUT 雙緩衝 vblank 安全切換時序
sequenceDiagram
    participant FW as 韌體
    participant DMA as 硬體 DMA
    participant CRC as 硬體 CRC 引擎
    participant REG as 暫存器群
    participant TCON as TCON 掃描輸出
    participant VBL as Vblank 訊號

    Note over FW, VBL: 階段 1：Shadow Bank 載入（可在 active 期間進行）
    FW->>REG: 設定 REG_LUT_SHADOW_BANK = target (非作用中 Bank)
    FW->>DMA: 啟動 DMA 傳輸 LUT 資料至 Shadow Bank
    DMA->>CRC: 同步計算 CRC32
    CRC-->>REG: 寫入 REG_LUT_CRC_VALUE
    FW->>FW: 輪詢 REG_LUT_DMA_STATUS 等待完成

    Note over FW, VBL: 階段 2：CRC 影子比較（載入完成後、vblank 前）
    FW->>REG: 讀取 REG_LUT_CRC_VALUE
    alt CRC 匹配
        FW->>FW: 標記 Shadow Bank 就緒
    else CRC 不匹配
        FW->>FW: 回報 LUT_ERR_CRC_MISMATCH，重載或 fallback
    end

    Note over FW, VBL: 階段 3：Vblank 原子 Commit（極短窗格，< 500µs @ 240Hz）
    VBL->>REG: 置位 REG_GLOBAL_VBLANK_FLAG
    FW->>REG: 等待 Vblank 旗標
    FW->>REG: 寫入 REG_LUT_COMMIT_TRIGGER = 0x01 (硬體 Bank Swap)
    REG->>TCON: 下一幀起改讀新 Bank
    FW->>FW: DSB memory barrier 確保暫存器立即生效
```
圖 1．3D LUT 雙緩衝 vblank 安全切換完整時序

### 關鍵暫存器定義表（示意位址，非實際晶片規格）

| 位址／長度 | 位元／欄位 | 說明 | 範例值 |
|------------|------------|------|--------|
| 0xF0000300 / 1 byte | [7:0] | REG_LUT_ACTIVE_BANK：目前作用中 Bank（0/1） | 0x00 / 0x01 |
| 0xF0000301 / 1 byte | [7:0] | REG_LUT_SHADOW_BANK：下一幀要切換的目標 Bank | 0x00 / 0x01 |
| 0xF0000302 / 1 byte | [0] | REG_LUT_DMA_STATUS：DMA 完成旗標（1=完成） | 0x01 |
| 0xF0000304 / 4 bytes | [31:0] | REG_LUT_CRC_VALUE：硬體計算的 CRC32 值 | 0x5A6B7C8D |
| 0xF0000308 / 1 byte | [0] | REG_LUT_COMMIT_TRIGGER：觸發 Bank Swap（自動清零） | 0x01 |
| 0xF0000010 / 1 byte | [0] | REG_GLOBAL_VBLANK_FLAG：全域 Vblank 旗標（硬體置位、韌體清除） | 0x01 |

表 1．3D LUT 雙緩衝控制暫存器地圖（示意）

### 核心演算法：CRC 影子比較與原子 Commit

```c
/**
 * @file 3d_lut_commit.c
 * @brief 3D LUT Double-Buffered Atomic Commit with CRC Shadow Validation
 * @note 示意程式碼，暫存器與 Macro 為架構模型，非特定晶片真實規格
 */

#include <stdint.h>
#include <stdbool.h>

/* 示意位址，非實際晶片規格 */
#define SCALER_REG_BASE               0xF0000000UL
#define REG_LUT_ACTIVE_BANK           (*(volatile uint8_t  *)(SCALER_REG_BASE + 0x0300))
#define REG_LUT_SHADOW_BANK           (*(volatile uint8_t  *)(SCALER_REG_BASE + 0x0301))
#define REG_LUT_DMA_STATUS            (*(volatile uint8_t  *)(SCALER_REG_BASE + 0x0302))
#define REG_LUT_CRC_VALUE             (*(volatile uint32_t *)(SCALER_REG_BASE + 0x0304))
#define REG_LUT_COMMIT_TRIGGER        (*(volatile uint8_t  *)(SCALER_REG_BASE + 0x0308))
#define REG_GLOBAL_VBLANK_FLAG        (*(volatile uint8_t  *)(SCALER_REG_BASE + 0x0010))

#define LUT_SIZE_33_33_33             (33 * 33 * 33 * 3) /* RGB 3 通道 */
#define CRC_EXPECTED_MAGIC            0x5A6B7C8DUL        /* 預期 CRC，實際需依 LUT 內容計算 */

typedef enum {
    LUT_OK = 0,
    LUT_ERR_DMA_TIMEOUT,
    LUT_ERR_CRC_MISMATCH,
    LUT_ERR_VBLANK_TIMEOUT
} LutError_t;

/**
 * @brief 透過 DMA 將 3D LUT 載入至非作用中的 Shadow Bank，並計算硬體 CRC
 * @param p_lut_data 指向 3D LUT 資料緩衝區（33×33×33×3 bytes）
 * @param size 資料大小，必須等於 LUT_SIZE_33_33_33
 * @return LutError_t 執行結果
 */
LutError_t Scaler_Load_3DLUT_Shadow(const uint8_t *p_lut_data, uint32_t size)
{
    if (p_lut_data == NULL || size != LUT_SIZE_33_33_33) {
        return LUT_ERR_DMA_TIMEOUT; /* 示意：尺寸不符卻回傳 DMA timeout，不可照抄 */
    }

    /* 1. 確認當前 Shadow Bank 是否可寫入（非作用中 Bank） */
    uint8_t target_shadow = (REG_LUT_ACTIVE_BANK == 0) ? 1 : 0;
    REG_LUT_SHADOW_BANK = target_shadow;

    /* 2. 啟動硬體 DMA 傳輸至 Shadow Bank（示意函數） */
    /* Scaler_DMA_Start(target_shadow, p_lut_data, size); */
    /* 示意，不可照抄：啟動 DMA 的呼叫被註解掉，下面卻等 DMA 完成旗標。回傳值未檢查。 */

    /* 3. 等待 DMA 傳輸完成與硬體 CRC 計算 */
    uint32_t timeout = 10000; /* 原文註解寫 10ms timeout。迴圈只遞減次數，沒有時基，與 10ms 對不上（待查證）。示意，不可照抄。 */
    while ((REG_LUT_DMA_STATUS & 0x01) == 0) {
        if (--timeout == 0) {
            return LUT_ERR_DMA_TIMEOUT;
        }
    }

    /* 4. 驗證硬體 CRC 影子比較 */
    if (REG_LUT_CRC_VALUE != CRC_EXPECTED_MAGIC) {
        return LUT_ERR_CRC_MISMATCH;
    }

    return LUT_OK;
}

/**
 * @brief 在 Vblank 區間安全執行 3D LUT 雙緩衝原子 Commit
 * @return LutError_t 執行結果
 */
LutError_t Scaler_Commit_3DLUT_Atomic(void)
{
    uint32_t vblank_timeout = 5000; /* 原文註解寫 5ms timeout。同樣只遞減次數，與 5ms 對不上（待查證）。示意，不可照抄。避坑第 5 點寫不要寫死 timeout。 */

    /* 等待進入 Vblank 區間以避免畫面撕裂或色彩瞬變 */
    while (REG_GLOBAL_VBLANK_FLAG == 0) {
        if (--vblank_timeout == 0) {
            return LUT_ERR_VBLANK_TIMEOUT;
        }
    }

    /* 觸發硬體 Bank Swap (Atomic Commit) */
    REG_LUT_COMMIT_TRIGGER = 0x01;

    /* 確保暫存器立即生效（ARM Cortex-M DSB barrier） */
    __asm__ volatile("dsb" ::: "memory");

    return LUT_OK;
}
```

> **提示**
>
> `CRC_EXPECTED_MAGIC` 在實務上不應寫死，而應由建置系統或韌體端依 LUT 內容預先計算（如 CRC-32C / Castagnoli 多項式），並存放於 LUT 標頭或獨立 CRC 表中。硬體 CRC 引擎需支援相同多項式，否則比較會永遠失敗。

### VRR 環境下的 vblank 預算試算

| 更新率 | 幀週期 | 典型 vblank 時間 | LUT 大小 (33³×3) | DMA 頻寬需求 (假設 200 MB/s) | 可行性 |
|--------|--------|------------------|------------------|------------------------------|--------|
| 60 Hz  | 16.67 ms | ~1.2 ms         | ~108 KB          | ~0.54 ms                     | 寬裕   |
| 144 Hz | 6.94 ms  | ~0.5 ms         | ~108 KB          | ~0.54 ms                     | 緊湊   |
| 240 Hz | 4.17 ms  | ~0.3 ms         | ~108 KB          | ~0.54 ms                     | **超時風險** |

表 2．不同更新率下 vblank 時間與 DMA 傳輸預算對比（待查證：實際 DMA 頻寬視 Scaler 匯流排架構而定）

> **注意**
>
> 240Hz 環境下 vblank 可能小於 DMA 傳輸時間。解法有二：(1) 採用 65×65×65 LUT 時改用壓縮格式或分塊傳輸；(2) 在 active 期間預先載入 Shadow Bank、僅在 vblank 做 CRC 驗證與 Commit（本文架構即採此法）。表 2 的「超時風險」是拿整段 DMA 去比 vblank，不要把它讀成這個先載入、vblank 只 Commit 的做法在 240Hz 不能做。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某高階專業繪圖顯示器（4K 144Hz、Mini-LED、DisplayHDR 1400 目標）在 DVT 階段送 DisplayHDR CTS 1.2 測試。Subtitle Flicker 測試項，原文寫亮度差值不得超過 13%。這與前置知識的 10%–13% 對不上（待查證），不要當成已核過的 CTS 門檻。

**現象**：測試過程中，當測試腳本透過 DDC/CI 切換色彩模式（sRGB → DCI-P3 → Adobe RGB → User），或是 VRR 環境下 HDR 內容觸發動態 Tone Mapping 切換 LUT 時，量測儀器（CA-410）連續擷取畫面發現：切換瞬間的第 1–2 幀出現明顯的水平色帶，ΔE00 從 < 1.0 飆升至 8.5，Subtitle Flicker 差值瞬間飆至 22%，導致認證失敗。參考資料寫 CA-410 在 0.001 cd/m² 約 1 秒一筆[^3]，與連續擷取第 1–2 幀對不上（待查證），不要當成 CA-410 量得到單幀。

**協定層分析**：
1. 韌體原本採用「盲目延遲」：寫入 LUT 後固定延遲 2ms 再觸發 Commit，未等待 Vblank。
2. 在 144Hz 下 vblank 約 0.5ms，若 Commit 落在 active 掃描區，TCON 會讀到半舊半新的 LUT。
3. 無硬體 CRC 驗證，DMA 傳輸若遇匯流排雜訊或位元組對齊錯誤，資料損壞無法偵測。

**根因定位**：
- 非同步寫入與 DMA 競態條件（Root Cause #1）
- VRR 變頻下 vblank 窗格縮減，Commit 時機未同步（Root Cause #2）
- 缺乏 Shadow Compare 與硬體 CRC 檢驗（Root Cause #3）

**修正手段**：
1. 引入雙 Bank 架構，DMA 專寫非作用中 Shadow Bank。
2. 載入完成後由硬體 CRC 引擎計算 CRC32，韌體比對預期值，失敗則重載或 fallback 至上一組已驗證 LUT。
3. Commit 只在 Vblank 旗標置位後執行，單一暫存器寫入觸發硬體 Bank Swap，配合 DSB barrier 確保原子性。

修正後重送 CTS：Subtitle Flicker 差值穩定在 6%–8%。原文接寫 Color Accuracy ΔE00 切換瞬間最大 2.1，並寫通過認證門檻。正文沒有寫出 ΔE 的 CTS 門檻（待查證），不要把 2.1 當成規格上限。

## 新人避坑指南

1. **別信「寫完就好」**：DMA 完成旗標只代表資料進了 SRAM，不代表 CRC 正確。一定要讀硬體 CRC 暫存器比對。
2. **Vblank 不是隨便等**：`while (!vblank_flag) ;` 這種忙等在 240Hz 會吃光 CPU 週期。實務上應用硬體中斷或事件旗標通知 task，或在 ISR 中直接觸發 Commit（需評估 ISR 執行時間上限）。
3. **CRC 多項式要對齊**：軟體預計算 CRC、硬體 CRC 引擎、驗證端比對，三邊要用同一個多項式。原文舉例：CRC-32C 0x1EDC6F41、CRC-32 0x04C11DB7。規格書若未公開，標註「待查證」並向 FAE 索取。
4. **雙 Bank 切換要有狀態機**：單純 `active_bank ^= 1` 在中斷巢狀或 VRR 變頻時會亂。建議定義 `enum { LUT_IDLE, LUT_LOADING, LUT_CRC_VERIFIED, LUT_COMMIT_PENDING }` 狀態，配合 `atomic_flag` 保護。
5. **VRR 下 vblank 不固定**：別寫死 timeout。原文寫可從 DPCD／HDMI SCDC 或內部 timing generator 取得 vblank 時間。SCDC 是 HDMI 的暫存器區，這裡沒有指出哪個位址帶 vblank 時間（待查證），不要照這句去讀 SCDC。上面的程式把等待寫死在迴圈次數，與這點對不上（待查證），不可照抄。內部 timing generator 仍是這篇用來等 vblank 旗標的做法。
6. **FallBack 機制要有**：CRC 失敗或 Vblank timeout 時，要能回退到上一組已知良好的 LUT Bank，不能讓畫面停在壞資料上。

## 思考題

在 10-bit pipeline 下，33×33×33 3D LUT 的 Tetrahedral 插值需要 4 個鄰近節點的加權平均。若輸入 RGB 各 10-bit（1024 階），LUT 節點間距為 32 階。請問：暗部（低灰階）量化誤差為何較大？若改用 65×65×65 LUT，記憶體需求增加多少倍？DMA 傳輸時間會如何變化？這在 240Hz VRR 下是否可行？（答案放 `<details>` 中）

<details>
<summary>參考答案</summary>

暗部量化誤差較大原因：Tetrahedral 插值在低灰階時，四個節點的權重分配受量化影響大，且人眼對暗部對比度敏感（Weber-Fechner 定律），微小誤差即可見 Banding。

原文寫 65³ / 33³ ≈ 7.9 倍記憶體增加（約 856 KB vs 108 KB），DMA 傳輸時間同比例增加至 ~4.3 ms @ 200 MB/s，遠超 240Hz vblank（~0.3 ms），不可行。65³／33³ 與 7.9 倍對不上（待查證）。856 KB 對 108 KB、以及 4.3 ms，是沿著 7.9 這個倍數寫的。數字保留，不要當成記憶體倍數，也不要改成別的比值。

實務解法：採用動態 LUT 尺寸（暗部加密節點、亮部稀疏）、或改用 1D LUT + 3×3 矩陣處理灰階追蹤、3D LUT 只修色域邊界非線性，配合硬體壓縮格式（如 10-bit packed）減少傳輸量。
</details>

## 常見問題

### 為什麼不直接在 active 期間寫入作用中的 Bank？

TCON 正在逐行掃描讀取 LUT 輸出畫面。若同時寫入，讀取端會抓到新舊混雜的資料，造成畫面撕裂式的色彩分離。雙 Bank 架構正是為了解決這個讀寫衝突。

### 硬體 CRC 比軟體 CRC 好在哪裡？

硬體 CRC 由 DMA 控制器同步計算，不佔用 CPU 週期，且能覆蓋匯流排傳輸全程（含位元翻轉、位元組對齊錯誤）。軟體 CRC 需要 CPU 讀回資料再算，既慢又無法偵測匯流排層面的錯誤。

### VRR 下 vblank 時間不固定，怎麼設定 timeout？

從 Timing Generator 讀取當前 `vtotal`、`vactive`、`vblank` 參數，換算出實際 vblank 微秒數。原文寫預留 20%–30% 安全邊界作為 timeout，沒有頁碼（待查證），不要當成規格門檻。若 timeout 觸發，放棄本次 Commit，下一幀 vblank 重試。

### CRC 失敗時 fallback 到哪一組 LUT？

維護一個 `last_good_bank` 變數，每次 CRC 驗證通過後更新。CRC 失敗時，`REG_LUT_SHADOW_BANK` 設回 `last_good_bank`，並在下一個 vblank Commit 回舊資料。同時記錄失敗計數，連續 N 次失敗觸發 FW assert 或進入安全模式。

### DisplayHDR CTS 的 Subtitle Flicker 測試具體怎麼量？

原文要讀者參考 VESA DisplayHDR CTS 1.2 §5.3。測試模式寫的是全白背景（100% 白）疊加 5% 灰階字幕水平移動，亮度公式為 `(L_max - L_min) / L_max × 100%`。原文又寫 DisplayHDR 1400 要求 ≤ 13%。前置知識另寫門檻 > 10%–13%。兩處對不上，註腳頁碼是 p. 28–31 整段（待查證），不要當成已核過的 CTS 門檻。

## 參考資料

[^1]: VESA DisplayHDR Performance Criteria CTS 1.2, §5.3 Subtitle Flicker Test Method, PDF p. 28–31。p. 28–31 是整段頁碼（待查證），不要當成已逐頁核過。
[^2]: International Color Consortium (ICC), ICC.1:2022 Specification, §6.3 3D LUT (clut) Tag Structure
[^3]: Konica Minolta CA-410 Technical Specifications & Catalog, "Measurement Speed: 0.001 cd/m² approx. 1 sec", PDF p. 4
[^4]: VESA DisplayPort Standard v2.1a, §3.6.6 LTTPR Discovery and Configuration (公開摘要版)
[^5]: HDMI 2.1b Specification, SCDC Register Map (0x54), §10.3 (公開摘要版)
[^6]: ARM Cortex-M Programming Guide, Memory Barriers (DSB/DMB/ISB) Usage
[^7]: 研究筆記：notes/2026-12-11-thB-real-time-3d-lut-interpolation-validation-crc-shadow-compare.md（情境模擬、根因分析、示意程式碼、實務 checklist、待查證項目）

> **待查證**
>
> 特定 Scaler 平台（Realtek RTD 系列 / Novatek NT 系列）的 3D LUT DMA 暫存器實際中斷向量編號、硬體 CRC 暫存器支援細節、CRC 多項式選擇、雙 Bank 切換延遲週期。需參閱對應晶片 NDA SDK 手冊或向 FAE 索取。
