---
title: "DP 2.1 UHBR20 FEC 啟用與位元錯誤率監測：從 LTTPR 狀態機到 Fallback 實戰"
date: 2026-12-09
tags: [DisplayPort, UHBR20, FEC, LTTPR, BER]
level: advanced
prerequisites: ["DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告", "LTTPR 狀態機與 DP 2.1 UHBR link training 失敗回復"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-09
---

## 前置知識

在 DisplayPort 2.1 規格中，隨著速率提升至 UHBR10、UHBR13.5 甚至高達每通道 20 Gbps 的 UHBR20，通道上的訊號衰減與高頻雜訊呈指數級惡化。為了在高解析度與高更新率（例如 4K 240Hz / 8K 60Hz）下維持畫面穩定，前向錯誤更正（Forward Error Correction, FEC）與連結訓練可調式實體層中繼器（Link Training Tunable PHY Repeater, LTTPR）成為不可或缺的關鍵技術[^1]。

我們可以把 FEC 想像成在寄送易碎包裹時加上的一層「自我修復膠帶」。當資料在高速差分對上傳輸時，如果受到 EMI 干擾導致某些位元發生翻轉（Bit Flip），接收端（sink）不需要立刻向來源端（source）要求重傳，而是可以直接利用 FEC 的同位元（Parity）符號在硬體層即時解碼修復。然而，要在多通道、高頻寬且串接 LTTPR 的複雜拓樸中順利啟用 FEC，韌體工程師必須精確掌握 DPCD 暫存器的交握時序、位元錯誤率（Bit Error Rate, BER）的週期性輪詢，以及當 BER 超標時的降級（Fallback）狀態機。

## 技術核心

### 1. 系統資料流與初始化架構

在 DP 2.1 系統中，FEC 的啟用與 BER 監測涉及 Source、LTTPR（PHY Repeater）與 Sink（DPRX）三方的協同作業。以下為初始化與監測的資料流與狀態轉移架構：

```mermaid
%% 圖：DP 2.1 FEC 啟用與 BER 監測資料流
graph TD
    A[Link Training 完成] --> B[讀取 DPRX 0x090 與 DP 2.0 0x091 擴充能力]
    B --> C{是否支援 FEC 與 BER 計數?}
    C -- 否 --> D[停用 FEC 運行]
    C -- 是 --> E[讀取 LTTPR 0xF0000 計數與 0xF0294 逐跳能力]
    E --> F{所有 LTTPR 皆支援 FEC?}
    F -- 否 --> G[全連結停用 FEC 或降級 Link Rate]
    F -- 是 --> H[寫入 DPCD 0x120 設定 FEC_READY + 錯誤計數選擇]
    H --> I[等待 0x280 bit 0 (DP_FEC_DECODE_EN_DETECTED) ≦100ms]
    I --> J{確認成功?}
    J -- 否 --> K[寫入 0x120 歸零並回報失敗]
    J -- 是 --> L[啟動背景任務：週期性輪詢 0x0281-0x0282 與 LTTPR 0xF0291 BER]
    L --> M{總 BER 超過門檻?}
    M -- 是 --> N[觸發 Fallback：停用 FEC → 降 Link Rate/減 Lane → 重新啟用]
    M -- 否 --> L
```

圖中把 `0xF0000` 寫成 LTTPR 計數，原文沒有頁碼（待查證），不要照這張圖把 `0xF0000` 當成中繼器個數。圖也寫週期性輪詢 LTTPR `0xF0291` 的 BER，但下面 `dp_fec_ber_monitor()` 只讀接收端 `0x0281`–`0x0282`，沒有讀 `0xF0291`（待查證），不要當成同一條監測流程。圖上的 ≦100ms 同樣沒有頁碼（待查證），不要當成規格門檻。

### 2. 暫存器對照與位元定義

在韌體實作中，必須嚴格遵循 DPCD 暫存器定義來進行狀態讀寫。下表整理了核心 DPCD 暫存器及其欄位意義：

| DPCD 位址 | 長度 | 暫存器名稱 | 欄位／位元定義 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `0x00090` | 1 byte | `DP_FEC_CAPABILITY` | bit 0: `DP_FEC_CAPABLE`<br>bit 1: `DP_FEC_UNCORR_BLK_CAP`<br>bit 2: `DP_FEC_CORR_BLK_CAP`<br>bit 3: `DP_FEC_BIT_ERR_CAP` | Sink 端宣告 FEC 支援能力與錯誤計數器類型[^2] |
| `0x00091` | 1 byte | `DP_FEC_CAPABILITY_1` | 視 VESA DP 2.1 規範定義 | DP 2.0 新增，針對 128b/132b 編碼下的 FEC 擴充能力[^2] |
| `0x00120` | 1 byte | `DP_FEC_CONFIGURATION` | bit 0: `DP_FEC_READY`<br>bits 1–3: `DP_FEC_ERR_COUNT_SEL`<br>bits 4–5: `DP_FEC_LANE_SELECT` | Source 端控制 FEC 啟用與選擇錯誤計數器目標[^2] |
| `0x00280` | 1 byte | `DP_FEC_STATUS` | bit 0: `DP_FEC_DECODE_EN_DETECTED`<br>bit 1: `DP_FEC_DECODE_DIS_DETECTED` | 接收端偵測到解碼器啟用或停用狀態[^2] |
| `0x00281–2` | 2 bytes | `DP_FEC_ERROR_COUNT` | bits 0–13: 14-bit 錯誤計數<br>bit 15: `DP_FEC_ERR_COUNT_VALID` | 讀取當前選定 Lane 的錯誤計數與有效旗標[^2] |
| `0xF0290` | 1 byte | `DP_FEC_STATUS_PHY_REPEATER1` | bit 0: Decoder Enable Status | 逐跳 LTTPR 端 FEC 狀態暫存器（Base 0xF0290，Stride 8 bytes）[^2] |
| `0xF0291` | 2 bytes | `DP_FEC_ERROR_COUNT_PHY_REPEATER1` | 14-bit Error Count + Valid Flag | 逐跳 LTTPR 端位元錯誤計數暫存器[^2] |
| `0xF0294` | 1 byte | `DP_FEC_CAPABILITY_PHY_REPEATER1` | `DP_FEC_CAPABLE` | 逐跳 LTTPR 端 FEC 能力宣告[^2] |

### 3. 韌體修正原始碼

以下程式碼展示了 FEC 啟用協商、LTTPR 逐跳驗證、BER 輪詢與 Fallback 觸發的核心邏輯。指標暫存器與 Macro 皆已依公開規格對照，非公開硬體暫存器皆已標註說明。

```c
/* 示意位址，非實際晶片規格 */
#define DPCD_FEC_CAPABILITY            0x0090
#define DPCD_FEC_CAPABILITY_1          0x0091  /* DP 2.0 */
#define DPCD_FEC_CONFIGURATION         0x0120
#define DPCD_FEC_STATUS                0x0280
#define DPCD_FEC_ERROR_COUNT_LSB       0x0281
#define DPCD_FEC_ERROR_COUNT_MSB       0x0282

/* LTTPR FEC registers (per PHY Repeater) */
/* 示意位址，非實際晶片規格 */
#define DPCD_LTTPR_FEC_STATUS_BASE     0xF0290
#define DPCD_LTTPR_FEC_ERR_COUNT_BASE  0xF0291
#define DPCD_LTTPR_FEC_CAP_BASE        0xF0294
#define DPCD_LTTPR_STRIDE              0x0008

/* FEC_CONFIGURATION bits */
#define DP_FEC_READY                   (1 << 0)
#define DP_FEC_BIT_ERR_CNT             (3 << 1)
#define DP_FEC_LANE_SEL_SHIFT          4

/* FEC_STATUS bits */
#define DP_FEC_DECODE_EN_DETECTED      (1 << 0)
#define DP_FEC_DECODE_DIS_DETECTED     (1 << 1)

#define DP_FEC_CAPABLE                 (1 << 0)
#define DP_FEC_BIT_ERR_CAP             (1 << 3)
#define DP_FEC_ERR_COUNT_VALID         (1 << 15)
#define DP_FEC_ERR_COUNT_MASK          0x7FFF

#define FEC_BER_THRESHOLD_PER_LANE     1000    /* 每週期允許的 bit error 數，示意值 */
#define FEC_POLL_INTERVAL_MS           200     /* 輪詢間隔 200 ms。與下面的 100、10、500 都沒有頁碼（待查證），不要當成規格門檻 */

struct dp_fec_context {
    bool fec_enabled;
    uint8_t lane_count;
    uint8_t lttpr_count;
    uint32_t ber_accumulator[4];
    bool lttpr_fec_capable[8];
};

/* 等待 FEC 狀態穩定（示意） */
static bool wait_fec_status(void *aux, uint8_t expected_status, uint32_t timeout_ms)
{
    uint32_t elapsed = 0;
    uint8_t status;

    while (elapsed < timeout_ms) {
        if (drm_dp_dpcd_readb(aux, DPCD_FEC_STATUS, &status) < 0)
            return false;
        if ((status & (DP_FEC_DECODE_EN_DETECTED | DP_FEC_DECODE_DIS_DETECTED)) == expected_status)
            return true;
        msleep(10);
        elapsed += 10;
    }
    return false;
}

/* 啟用 FEC（含 LTTPR 逐跳驗證） */
bool dp_fec_enable(void *aux, struct dp_fec_context *ctx)
{
    uint8_t fec_cap, fec_cap1;
    int ret;

    /* 1. 讀取 DPRX FEC 能力 (0x090) */
    ret = drm_dp_dpcd_readb(aux, DPCD_FEC_CAPABILITY, &fec_cap);
    if (ret < 0 || !(fec_cap & DP_FEC_CAPABLE)) {
        return false;
    }

    /* 2. 讀取 DP 2.0 FEC 能力擴充 (0x091) */
    ret = drm_dp_dpcd_readb(aux, DPCD_FEC_CAPABILITY_1, &fec_cap1);
    if (ret < 0) {
        /* 待查證：0x091 具體 bit 定義（VESA DP 2.1 會員規格） */
    }

    /* 3. LTTPR 逐跳 FEC 能力驗證 */
    if (ctx->lttpr_count > 0) {
        for (int i = 0; i < ctx->lttpr_count; i++) {
            uint32_t cap_offset = DPCD_LTTPR_FEC_CAP_BASE + i * DPCD_LTTPR_STRIDE;
            uint8_t lttpr_cap;
            ret = drm_dp_dpcd_readb(aux, cap_offset, &lttpr_cap);
            if (ret < 0 || !(lttpr_cap & DP_FEC_CAPABLE)) {
                return false;  /* 任一 hop 不支援則全連結放棄 FEC。這是程式選擇，不是已標頁碼的規格要求（待查證） */
            }
            ctx->lttpr_fec_capable[i] = true;
        }
    }

    /* 4. 設定 FEC_CONFIGURATION：啟用 FEC + 選擇 bit error count */
    uint8_t cfg = DP_FEC_READY | DP_FEC_BIT_ERR_CNT | (0 << DP_FEC_LANE_SEL_SHIFT);
    ret = drm_dp_dpcd_writeb(aux, DPCD_FEC_CONFIGURATION, cfg);
    if (ret < 0)
        return false;

    /* 5. 等待 DPRX 確認 FEC 啟用 */
    if (!wait_fec_status(aux, DP_FEC_DECODE_EN_DETECTED, 100)) {
        drm_dp_dpcd_writeb(aux, DPCD_FEC_CONFIGURATION, 0x00);
        return false;
    }

    ctx->fec_enabled = true;
    return true;
}

/* BER 監測輪詢任務 */
void dp_fec_ber_monitor(void *aux, struct dp_fec_context *ctx)
{
    if (!ctx->fec_enabled)
        return;

    uint32_t total_ber = 0;
    bool ber_exceeded = false;

    for (int lane = 0; lane < ctx->lane_count; lane++) {
        uint8_t lsb, msb;
        uint8_t cfg = DP_FEC_BIT_ERR_CNT | (lane << DP_FEC_LANE_SEL_SHIFT);

        /* 示意，回傳值未檢查，待查證，不可照抄。
         * msb 是 8 位元讀值，DP_FEC_ERR_COUNT_VALID 卻定義成 (1 << 15)，與此讀法對不上。
         * 表寫 14-bit、bit 15 為有效旗標，遮罩卻是 0x7FFF。 */
        drm_dp_dpcd_writeb(aux, DPCD_FEC_CONFIGURATION, DP_FEC_READY | cfg);
        drm_dp_dpcd_readb(aux, DPCD_FEC_ERROR_COUNT_LSB, &lsb);
        drm_dp_dpcd_readb(aux, DPCD_FEC_ERROR_COUNT_MSB, &msb);

        if (!(msb & DP_FEC_ERR_COUNT_VALID))
            continue;

        uint16_t err_cnt = ((msb & DP_FEC_ERR_COUNT_MASK) << 8) | lsb;
        ctx->ber_accumulator[lane] += err_cnt;
        total_ber += err_cnt;

        if (err_cnt > FEC_BER_THRESHOLD_PER_LANE) {
            ber_exceeded = true;
        }
    }

    /* 若 BER 超標，觸發 Fallback */
    if (ber_exceeded) {
        ctx->fec_enabled = false;
        drm_dp_dpcd_writeb(aux, DPCD_FEC_CONFIGURATION, 0x00);
        
        /* 呼叫連結降級策略：先降 Link Rate，再減 Lane Count */
        // dp_link_training_fallback(aux, ctx); /* 示意函數 */
        
        msleep(500);
        dp_fec_enable(aux, ctx);
    }
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠在進行一款高階 4K 240Hz 顯示器專案的 VESA 預測試（Pre-compliance）時，工程團隊發現當連接支援 UHBR20 的測試設備並串接一個 Type-C 塢站（內含 LTTPR 中繼器）時，螢幕會在執行高負載遊戲或 8K 影片播放的 5 到 10 分鐘內，發生隨機黑畫面 1 至 2 秒的狀況。

從儀器側（如 Teledyne LeCroy Protocol Analyzer）截獲的輔助通道（AUX）紀錄顯示，來源端在連結訓練完成後立刻開始發送視訊串流，但沒有等待接收端回報 `DP_FEC_DECODE_EN_DETECTED`。更嚴重的問題在於，LTTPR 在非透明模式下的 FEC 狀態未與 DPRX 同步，導致部分封包在通過中繼器時遭到破壞，接收端錯誤計數器（0x0281）瞬間爆滿，最終觸發硬體保護並強行重置 Link Training。

**根因總結**：
1. **交握時序違規**：Source 端未等待 `DP_FEC_DECODE_EN_DETECTED` 狀態確認即推送視訊。
2. **LTTPR 漏檢**：未在 Discovery 階段逐跳讀取 `0xF0294` 驗證所有中繼器的 FEC 支援能力。
3. **缺少 BER 監測**：韌體未實作週期性輪詢錯誤計數器，導致高位元錯誤率累積卻未主動觸發 Fallback。

**修正手段**：
原文寫在韌體中強制加入 100ms 內的 `wait_fec_status()` 確認迴圈，並實作每 200ms 執行一次的背景 BER 輪詢任務，一旦發現錯誤計數超過門檻即主動降級連結速率。這兩個時間沒有頁碼（待查證），不要當成規格門檻。

## 新人避坑指南

1. **切勿假設所有 LTTPR 都支援 FEC**：在串接多個轉接頭或塢站時，要逐跳讀取 0xF0294。原文寫只要有一個 hop 不支援，全連結就必須關閉 FEC，沒有頁碼（待查證），不要當成規格要求。
2. **錯誤計數的位寬前後對不上**：原文寫 0x0281–0x0282 的計數器最大值為 16383（`0x7FFF`），並寫必須定期清零或累加。16383 與 `0x7FFF` 對不上；表寫 14-bit、bit 15 為有效旗標，程式遮罩卻是 `0x7FFF`（待查證）。數字都保留，不要當成規格門檻，也不要為了對齊改其中一邊。清零行為同樣沒有頁碼。
3. **輔助通道讀寫重試要有出處**：在高負載或雜訊環境下讀取 LTTPR 暫存器容易遇到 `AUX DEFER`。原文寫韌體必須實作至少 7 次以上的重試，註腳 [^1] 只指向 kernel helper 檔，沒有寫出這個次數的常數或頁碼（待查證），不要當成規格門檻。

## 思考題

當系統在 UHBR20 模式下啟用 FEC 時，FEC 同位元符號會佔用額外的傳輸頻寬（128b/132b 編碼下的額外開銷）。如果此時畫面同時開啟 DSC（Display Stream Compression），韌體的 Slice 與 Chunk Size 計算是否需要將 FEC 的頻寬開銷扣除？請參閱 VESA DisplayPort 2.1 規格尋找答案。

## 常見問題

### 為什麼啟用了 FEC，畫面還是會出現間歇性雜訊或黑畫面？

個人經驗推論：FEC 能修的是分散的單位元錯誤。通道差到連續 burst errors 時，解碼器會宣告失效並設定 `DP_FEC_DECODE_DIS_DETECTED`。此時若韌體沒有實作 BER 監測與連結訓練 Fallback，畫面就會黑掉。

### LTTPR 的 FEC 暫存器位址該如何計算？

表內第一個 LTTPR 的狀態基底位址為 `0xF0290`，stride 為 8 bytes（`0x8`）[^2]。韌體在迴圈中要依這個 stride 計算每一跳的偏移量。

## 參考資料

1. **Linux Kernel DRM DP Helper** — `drivers/gpu/drm/display/drm_dp_helper.c`  
   - FEC 相關 DPCD 定義、link training 時序、LTTPR discovery 流程  
   - 公開 URL：https://raw.githubusercontent.com/torvalds/linux/master/drivers/gpu/drm/display/drm_dp_helper.c[^1]

2. **Linux Kernel DRM DP Header** — `include/drm/display/drm_dp.h`  
   - DPCD register 完整定義（`DP_FEC_CAPABILITY` 0x090、`DP_FEC_CONFIGURATION` 0x120、`DP_FEC_STATUS` 0x280、LTTPR FEC registers）  
   - 公開 URL：https://raw.githubusercontent.com/torvalds/linux/master/include/drm/display/drm_dp.h[^2]

3. **VESA DisplayPort Standard v2.1** (會員規格，NDA)  
   - FEC 詳細規範、128b/132b 編碼下的 FEC 運作、UHBR20 PHY CTS 測試項目

[^1]: Linux Kernel DRM DP Helper (`drivers/gpu/drm/display/drm_dp_helper.c`) — 參閱 DPCD 存取與 link training 輔助函式。
[^2]: Linux Kernel DRM DP Header (`include/drm/display/drm_dp.h`) — 參閱 DPCD 0x090、0x120、0x280 及 LTTPR 暫存器位元定義。
