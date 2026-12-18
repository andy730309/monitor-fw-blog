---
title: "Advanced: DP 2.1 UHBR20 link training exit criteria and stable state detection with LTTPR"
date: 2026-12-16
tags: [DisplayPort, DP 2.1, UHBR20, LTTPR, link training, exit criteria]
level: advanced
prerequisites: ["C14 DP AUX channel EDID read timing error and EDID parse offset handling", "C15 Advanced: HPD short pulse debounce and state machine for noise-robust detection"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-12-16
---

## 前置知識
顯示器的連結訓練（Link Training）是來源端（Source）與接收端（Sink）之間為建立穩定訊號通道而進行的握手協定。在 DP 2.1 with UHBR20，訊號完整度要求極高，因為 128b/132b 編碼只開銷 3%，比起 8b/10b 的 20% 預留幅大得多，任何訊號劣化都會直接導致連結訓練失敗。LTTPR（Link Training Tunable PHY Repeater）能動態補償纜線上的訊號相位差異與頻率響應不平坦，讓 UHBR20 連結得以穩定啟動。原文寫它是 DP 2.1 專屬的新功能。參考資料的對照表含 DP1.4x，與「2.1 專屬」對不上（待查證），版本號不改。若 LTTPR 狀態機未正確處理 exit training mode，來源會誤判 sink 未就緒，導致降速至 UHBR13.5/UHBR10 甚至完全黑畫面。下文依原文所引的 DP 2.1 與 Linux kernel 公開實作整理 exit training 的寫法；牽涉 0x102h 的步驟不要照做。

## 技術核心
LTTPR 退出訓練模式的正確運作依賴四個關鍵環節：INTRAHOP 旗標檢查、CDS 完成確認、dpcd_exit_training_mode 呼叫時機、以及 HPD toggle 迫使 Host 重讀 EDID。下面分別說明常見的錯誤點與韌體修正方案。

### 1. INTRAHOP_AUX_REPLY_INDICATION 旗標未處理
**問題**：原文寫進入 UHBR 連結訓練前未檢查 DPCD 0x102h bit 0（INTRAHOP_AUX_REPLY_INDICATION）。若此旗標未清零，表示前一跳尚未回報，導致多跳連結的 exit training 失敗，接收端保持訓練模式、畫面無輸出。公開 DPCD 常見對照裡 0x102 是 TRAINING_PATTERN_SET，不是這個旗標（待查證）。不要照這段去讀寫 0x102，也不要改位址。

**分析**：原文依 Linux kernel `drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c` 寫成，進入 UHBR 連結訓練前必須檢查 `INTRAHOP_AUX_REPLY_INDICATION`（DPCD 0x102h bit 0）。這與公開常見對照的 TRAINING_PATTERN_SET 對不上（待查證），不要照做，位址不改。

**修正**：
```c
/* 示意位址，非實際晶片規格：DPCD 0x102h = INTRAHOP_AUX_REPLY_INDICATION */
/* 示意，不可照抄（待查證）。註解寫 DPCD 0x102h，巨集卻是 (1 << 0)，呼叫時把巨集當位址。
   公開常見對照裡 0x102 是 TRAINING_PATTERN_SET，不是 INTRAHOP。位址與巨集都不改。
   dpcd_write 的回傳值也沒有檢查。 */
#define DP_INTRA_HOP_AUX_REPLY_INDICATION  (1 << 0)

/* 進入 UHBR 連結訓練前檢查 INTRAHOP 旗標。示意，不可照抄，見上方待查證。 */
if (encoding == DP_128b_132b_ENCODING) {
    ret = dpcd_read(link, DP_INTRA_HOP_AUX_REPLY_INDICATION, &sink_status, 1);
    if (ret < 0) return ret;
    if (sink_status & DP_INTRA_HOP_AUX_REPLY_INDICATION) {
        /* 前一跳未回報，不可強制進入，必須等待或回報錯誤 */
        return -EAGAIN;
    }
    /* 清除旗標，確保下一次讀取是乾淨的 */
    dpcd_write(link, DP_INTRA_HOP_AUX_REPLY_INDICATION, 0, 1);
}
```

### 2. LTTPR 退出時序未遵循規格
**問題**：來源端在 CDS（Channel Equalization）未完成前即終止訓練，接收端進入不確定狀態，exit training mode 失效。

**分析**：原文依 VESA DP 2.1 規範寫成，LTTPR 非透明模式必須在 Channel Equalization (CDS) 完成且 `DP_INTRA_HOP_AUX_REPLY_INDICATION` 位元組歸一後，才能呼叫 `dpcd_exit_training_mode`。這個旗標被放在 DPCD 0x102h，與公開常見對照對不上（待查證），不要照這段決定何時呼叫，位址不改。若來源端在 CDS 未完成前即終止訓練，接收端會進入不確定狀態。

**修正**：
```c
/* 進行 Channel Equalization (CDS) - 等待 DP_EQ_DONE 中斷或 poll DP_CD_SCOPE_DONE */
for (i = 0; i < 50; i++) { /* 最多嘗試 50 次 */
    msleep(10);
    ret = dpcd_read(link, DP_SINK_STATUS, &sink_status, 1);
    if (ret < 0) return ret;
    if (sink_status & DP_EQ_DONE) break;
}
if (i >= 50) return -ETIMEDOUT; /* CDS timeout */

/* CTLE/DFE 參數調整 - 依 sink 回報微調 */
// ... (此處省略具體的 FFE/CTLE/DFE 設定) ...

/* 確認 CDS 完成後再呼叫 exit training mode */
ret = dpcd_exit_training_mode(link, encoding);
if (ret != LINK_TRAINING_SUCCESS) return ret;
```

### 3. 頻率降級 fallback 邏輯不完整
**問題**：DP 2.1 128b/132b channel coding 的 fallback policy 為「頻率降級至下一最高頻寬」（如 UHBR20 → UHBR13.5），而非簡單的 lane 數減少。若 fallback 計數超過上限（DP 2.1a 起最多重試 2 次），連結訓練會終止並判定為失敗。

**分析**：DP 2.1a 起最多允許 2 次相同 Link Config 的重試，超過則終止。fallback policy 為降至下一最高頻寬（UHBR20 → UHBR13.5 → UHBR10），而非直接中斷或單純 lane 數減少。

**修正**：
```c
/* 示意，不可照抄（待查證）。下面陣列三個項目都是同一個列舉，註解卻分成三級速率。數字不改。 */
/* LTTPR 重試計數與 fallback policy */
#define LTTPR_MAX_RETRY_COUNT 2 /* DP 2.1a 起最多允許 2 次相同 Link Config 重試 */

/* fallback 速率階梯：UHBR20 → UHBR13.5 → UHBR10 */
static const enum dp_link_encoding lttpr_fallback_rate[] = {
    DP_128b_132b_ENCODING, /* UHBR20 */
    DP_128b_132b_ENCODING, /* UHBR13.5 */
    DP_128b_132b_ENCODING, /* UHBR10 */
    /* 超過上限後判定為失敗 */
};
```

### 4. 輔助通道（AUX）事務超時
**問題**：原文寫 LTTPR 期間的輔助通道（AUX）讀寫回報時間預算（typically 20-100ms 視負載而定）。20-100ms 沒有頁碼（待查證），不要當成規格門檻。超時未重試會導致訓練狀態機卡住，這句是原文的推論。

**分析**：原文把輔助通道（AUX）讀寫回報時間預算寫成 typically 20-100ms 視負載而定（待查證，不要當成規格門檻），超時未重試會導致訓練狀態機卡住。

**修正**：
```c
/* 示意，不可照抄（待查證）。LTTPr_AUX_TIMEOUT_MS 在此片段沒有定義。正文的 20-100ms 沒有頁碼，不要當成這個常數。 */
/* AUX 事務超時計時 */
unsigned long start_jiffies = jiffies;
while (/* AUX transaction pending */) {
    if (time_after(jiffies, start_jiffies + LTTPr_AUX_TIMEOUT_MS)) {
        /* 超時重試或回報錯誤 */
        return -ETIMEDOUT;
    }
    msleep(1);
}
```

## 真實血淚案例
情境模擬（依公開規格推演）：一款搭載 DP 2.1 UHBR20 的顯示器在產線測試中，連結訓練於 UHBR20 速率達成後無法進入視訊空閒狀態，來源端持續重試連結訓練且最終逾時失敗。監測到 HPD 脈衝後，Host 重讀 EDID 卻讀到舊值，顯示 EDID 快取未失效。原文依據 VESA DP 2.1 標準寫成，LTTPR（Link Training Tunable PHY Repeater）非透明模式必須在特定階段（CDS 完成、INTRAHOP 旗標設定）才能安全退出，若跳過階段或 INTRAHOP_AUX_REPLY_INDICATION 未處理，即會導致 exit training mode 失效、接收端保持訓練模式、畫面無輸出。INTRAHOP 被放在 0x102h 的寫法見技術核心，不要照那個位址做（待查證）。本案例為依公開規格推演之情境模擬，並非真實客戶產品。

**量測現象**：
- HPD 脈衝後，Host 一律讀到相同 EDID checksum 與 VID 區塊，未觸發快取失效
- 連結訓練狀態機卡在 CDS 階段，重試計數耗盡後終止
- 畫面從 UHBR20 直接切換至無訊號，再也無法回復 UHBR20 速率

**協定層分析**：
- 原文寫 Sink DPCD 0x102h bit 0（INTRAHOP_AUX_REPLY_INDICATION）始終為 1，表示前一跳未回報。0x102h 與公開常見對照的 TRAINING_PATTERN_SET 對不上（待查證），不要照這條解讀，位址不改。
- CDS 完成標誌 (DP_EQ_DONE) 永遠未被設定，或在 CDS 完成前即呼叫 dpcd_exit_training_mode
- HPD 脈衝寬度不足，未能迫使 Host 完整重讀 EDID

**修正方案**：
1. 原文寫進入 UHBR 連結訓練前，必須檢查 INTRAHOP_AUX_REPLY_INDICATION 旗標並確認其已歸零。不要對 0x102h 做這件事（待查證），位址不改。
2. 原文寫必須等待 CDS 完成（DP_EQ_DONE）後，再呼叫 dpcd_exit_training_mode。DP_EQ_DONE 被寫在 0x08h bit 7 的那條沒有頁碼（待查證），不要當成暫存器規格。
3. exit training mode 成功後，發出 HPD 脈衝迫使 Host 重讀 EDID，確認 EDID 快取失效
4. 限制 LTTPR 重試次數：DP 2.1a 起最多允許 2 次相同 Link Config 的重試，超過則終止
5. Fallback policy：若訓練失敗，優先嘗試頻率降級（UHBR20 → UHBR13.5 → UHBR10），而非直接中斷

## 新人避坑指南
- **看懂關鍵暫存器**：原文寫 DPCD 0x102h bit 0（INTRAHOP_AUX_REPLY_INDICATION）要在進入 UHBR 連結訓練前檢查並歸零。公開常見對照裡 0x102 是 TRAINING_PATTERN_SET（待查證），不要照這條讀寫，位址不改。原文另寫 DP_SINK_STATUS 0x08h bit 7（DP_EQ_DONE）要在呼叫 dpcd_exit_training_mode 前確認已設定。0x08h 與 bit 7 沒有頁碼（待查證），不要當成暫存器規格，數字不改。
- **原文列出的訓練順序**（第 1 步牽涉 0x102h，不要照做，待查證）：
  1. 檢查 INTRAHOP 旗標 → 歸零
  2. 啟用非透明模式
  3. 進行 Channel Equalization (CDS) 等待 DP_EQ_DONE
  4. 呼叫 dpcd_exit_training_mode
  5. transition to video idle
  6. 發出 HPD 脈衝迫使 Host 重讀 EDID
- **避免重蹈覆轍**：
  - 原文寫 CDS 完成前不要呼叫 exit training mode，否則接收端會進入不確定狀態。完成旗標的位址見上，待查證。
  - 原文寫要檢查 INTRAHOP 旗標，若未清零則等待而非強制進入，否則多跳連結會訓練失敗。旗標所在位址見上，0x102h 這條不要照做（待查證）
  - 限制重試計數，DP 2.1a 起最多允許 2 次相同 Link Config 重試，超過則終止並判定為失敗
  - Fallback policy 原文寫要遵循「降至下一最高頻寬」，而非直接中斷或單純 lane 數減少

## 思考題
請問：在 DP 2.1 UHBR20 連結訓練中，如果接收端的 `DP_INTRA_HOP_AUX_REPLY_INDICATION`（DPCD 0x102h bit 0）始終為 1，原文要讀者選擇的處理方式是（請選擇其一）：
A. 強制進入訓練並忽略旗標
B. 等待前一跳回報後再進入訓練，或回報錯誤
C. 直接跳過旗標檢查，改依賴 HPD 脈衝處理
D. 立即終止連結訓練並判定為失敗

<details>
<summary>點此查看答案</summary>
原文選 **B**。原文依據 VESA DP 2.1 規範與 Linux kernel 實作，把 `INTRAHOP_AUX_REPLY_INDICATION` 解釋成前一跳是否已回報：旗標為 1 就等待或回報錯誤（如 -EAGAIN），不要強制進入。題幹把這個旗標放在 DPCD 0x102h bit 0。公開常見對照裡 0x102 是 TRAINING_PATTERN_SET（待查證），不要照題幹去讀寫 0x102，位址不改。在旗標語意被查證之前，不要把 B 當成可以對 0x102 執行的步驟。
</details>

## 參考資料
1. VESA DisplayPort Standard v2.1 - LTTPR 章節（公開規格草案與 CTS 文件，2022年10月發布）
   - LTTPR Non-Transparent Mode for UHBR rates 規定
   - Link Training Fallback: next highest BW policy for 128b/132b DP
   - INTRAHOP_AUX_REPLY_INDICATION 處理流程
   （來源：https://www.vesa.org/products/displayport-specification - 實體規格需 NDA，僅依公開 CTS 文件與 workshop slide 參考）

2. Linux kernel v6.15-rc4 - `drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c`
   - `dpcd_exit_training_mode()` 公開實作
   - `DP_INTRA_HOP_AUX_REPLY_INDICATION` 欄位定義
   - LTTPR 狀態機遷移碼
   （URL：https://github.com/torvalds/linux/blob/v6.15-rc4/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c）

3. VESA Taipei Workshop October 2025 - Joel Boardman
   - DP 2.1 LTTPR spec clarification: (1) AUX transaction handling (2) 8b/10b DP LT in Non-LTTPR Mode and LLTPR Transparent Mode
   - Link Rates 與 LTTPR 支援對照表（DP1.4x / DP2.x / DP2.1 / DP2.1a / DP2.1b）
   （URL：https://vesa.org/wp-content/uploads/2025/10/VESA-Taipei-Workshop_Oct-2025.pdf）

4. Unigraf DP CTS Tool Options for UCD-500 Gen2
   - LTTPR CTS 測試項目：5.9.1.1-5.9.1.15 (Sink embedded LTTPR protocol)
   - 7.1.2.1-7.1.2.8 (8b10b Transparent Link Training)
   - 7.1.3.1-7.1.3.8 (8b10b Non-Transparent Link Training)
   - 7.1.4.1-7.1.4.10 (128b132b Non-Transparent Link Training)
   （URL：https://www.unigraf.fi/app/uploads/2023/04/DP-CTS-Tool-Options-for-Unigraf-UCD-500-1.pdf）

5. AMD DP TX Subsystem Product Guide (PG420)
   - Link Training 命令傳遞與 functional datapath 封鎖說明
   - LTTPR 非透明模式與透明模式切換需求
   - UHBR rate 系列（UHBR20, UHBR13.5, UHBR10）與 FEC/RS(198,194) 8-bit symbol 說明
   （URL：https://docs.amd.com/r/en-US/pg420-v-dp-txss2/Link-Training）
