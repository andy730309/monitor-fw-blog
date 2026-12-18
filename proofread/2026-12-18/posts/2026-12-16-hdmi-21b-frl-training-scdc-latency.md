---
title: "HDMI 2.1b FRL 連結訓練時序與 SCDC 初始讀取延遲解析：從 Source 輪詢盲點到韌體防禦設計"
date: 2026-12-16
tags: [HDMI 2.1b, FRL, SCDC, Link Training, EDID]
level: advanced
prerequisites: ["HDMI 2.0 TMDS 與 SCDC 基礎", "I2C 匯流排與 DDC 通訊協定"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: principal
sources_checked: 2026-12-16
---

## 前置知識

在 HDMI 2.0 時代，最高 18 Gbps 的傳輸速率仰賴 TMDS（Transition Minimized Differential Signaling）編碼與 SCDC（Status and Control Data Channel）來進行基本的時脈比例與訊號加重控制。進入 HDMI 2.1b 時代後，最大頻寬提升至 48 Gbps，改採 FRL（Fixed Rate Link）技術，透過 3 或 4 條高速資料通道（Lane）傳輸固定速率（3、6、8、10、12 Gbps/lane）[^1]。

HDMI 2.1b 的 FRL 連結訓練（Link Training）可以想成兩支高鐵列車在雙軌並行前的無線電對講與號誌確認程序。來源端（Source）與接收端（Sink）必須透過 DDC 通道讀取 EDID、檢查 HF-VSDB（HDMI Forum Vendor Specific Data Block），並透過 SCDC 暫存器進行交握。若中間的時序（Timing）拿捏不準、暫存器輪詢過於急躁或逾時保護缺失，雙方就會在訓練狀態機（LTS）中陷入死鎖，最終導致高更新率（如 4K@144Hz）連結失敗，被迫降級（Fallback）至傳統 TMDS 模式。

下文整理 HDMI 2.1b FRL 連結訓練狀態機的時序關鍵路徑、SCDC 初始讀取延遲，以及韌體狀態機的防禦與最佳化，用來降低黑屏與不穩定。


## 技術核心

### 1. HDMI 2.1b FRL 連結訓練狀態機時序架構

HDMI 2.1b 規格書詳細定義了 FRL 連結訓練的各個狀態（LTS:1 至 LTS:P）與嚴格的時序要求[^1]。以下為雙方互動的時序流程圖：

```mermaid
%% 圖：HDMI 2.1b FRL 連結訓練與 SCDC 互動時序
sequenceDiagram
    participant Source
    participant Sink
    Note over Source,Sink: HPD Asserted (熱插拔觸發)
    Source->>Sink: 讀取 EDID 與 HF-VSDB (SCDC_Present, Max_FRL_Rate)
    Source->>Sink: 寫入 Source Version (offset 0x02 = 1)
    Source->>Sink: 讀取 Sink Version (offset 0x01) & 啟用 RR (offset 0x30)
    Note over Source,Sink: 進入 LTS:2 準備階段
    loop 輪詢 FLT_ready
        Source->>Sink: 讀取 Status Flags (offset 0x40 bit 7)
    end
    Sink-->>Source: 內部 PHY/PLL 鎖定，設定 FLT_ready = 1
    Note over Source,Sink: 進入 LTS:3 訓練階段
    Source->>Sink: 寫入 FRL_Rate (offset 0x31) 與啟動 tFLT Timer (200 ms)
    Note over Sink: 收到 Stop condition 10 ms 內
    Sink->>Sink: 計算並寫入 Ln(x)_LTP_req (0x41-0x42)
    Sink->>Sink: 拉高 FLT_update (offset 0x10 bit 5 = 1)
    loop 每隔 ≤2 ms 輪詢 FLT_update
        Source->>Sink: 讀取 Update Flags (offset 0x10)
    end
    Source->>Sink: 讀取 LTP_req 並寫 1 清除 FLT_update (≤10 ms 內)
    Note over Source,Sink: 進入 LTS:P 通道傳輸確認
    Sink->>Source: 偵測 FRL 傳輸，拉高 FRL_start (offset 0x10 bit 4)
    Source->>Sink: 進入正常影音顯示
```

狀態圖的順序是先輪詢 `FLT_ready`，接收端設為 1 之後，來源端才寫 `FRL_Rate`。後文案例把鎖定時間寫在寫入 `FRL_Rate` 之後，又把逾時放在 LTS:2，兩邊對不上（待查證），圖上的數字不改。

### 2. 關鍵暫存器與時序規範對照表

下表彙整了 HDMI 2.1b FRL 連結訓練中涉及的 SCDC 暫存器、位址、規格要求與實務風險：

| 暫存器名稱 | SCDC 位址與欄位 | 規格要求（HDMI 2.1b Spec） | 實務風險與韌體對策 |
| :--- | :--- | :--- | :--- |
| **Sink Version** | 0x01 [7:0] | Sink 應填入支援的 SCDC 版本（原文寫通常為 1，待查證，不要當成規格門檻） | 若未正確回應，Source 會將其視為不支援 SCDC 的舊設備。 |
| **Source Version** | 0x02 [7:0] | Source 寫入 1 以告知 Sink 具備 SCDC 處理能力 | 需在讀取 EDID 後、寫入 FRL_Rate 前完成寫入。 |
| **Update Flags** | 0x10 [5] (`FLT_update`)<br>0x10 [4] (`FRL_start`) | Sink 設定後，Source 應在 **≤10 ms** 內清除（寫 1 清除） | 若 Source 清除過慢，Sink 可能重複觸發中斷或逾時。 |
| **Sink Configuration** | 0x30 [0] (`RR_Enable`) | 支援 Read Request 的 Sink 可由 Source 啟用 | 提早啟用 RR 可大幅減少 I2C 輪詢負載與匯流排衝突。 |
| **FRL_Rate** | 0x31 [3:0] | Source 寫入目標速率代碼（1 至 6），啟動 tFLT (200 ms) | 原文寫：寫入後 Source 首次輪詢應延遲 2–3 ms，避免讀到過時狀態（Stale 0）。狀態圖的輪詢間隔是 ≤2 ms，2–3 ms 與 ≤2 ms 對不上（待查證），不要當成規格間隔，數字不改。 |
| **Status Flags** | 0x40 [7] (`FLT_ready`) | Sink 內部準備就緒時拉高（=1） | **規格未定上限**。若 Sink PHY 鎖定慢，Source 可能無限等待。原文寫自訂內部防禦上限（如 50 ms）。50 ms 不是規格（待查證），不要當成規格門檻。 |
| **LTP Request** | 0x41–0x42 | Sink 在收到 FRL_Rate 後 **≤10 ms** 內設定各 Lane 的訓練圖樣請求 | 超時未設定將導致 Source 的 tFLT (200 ms) 倒數歸零並 Fallback。 |

### 3. 韌體修正原始碼片段

以下提供經過強化的 Sink 端與 Source 端狀態機防禦程式碼片段（示意位址，非實際晶片規格）：

```c
/* 示意位址，非實際晶片規格 */
/* HDMI 2.1b FRL 連結訓練 Sink 端超時與 Deadline 防禦 */
#define SCDC_SINK_FLT_READY_REG       0x40  /* Status Flags offset 0x40, bit 7 = FLT_ready */
#define SCDC_SINK_FLT_UPDATE_REG      0x10  /* Update Flags offset 0x10, bit 5 = FLT_update */
#define FRL_TRAINING_MAX_FLT_READY_MS  50   /* 內部規範：Sink 應在 50 ms 內拉高 FLT_ready */
#define FRL_TRAINING_LTP_REQ_DEADLINE_MS 10 /* 規格明訂：Stop condition 後 10 ms 內設定 LTP_req */

void sink_frl_training_sm(sink_frl_training_ctx_t *ctx, uint32_t tick_ms)
{
    /* 示意，回傳值未檢查，待查證，不可照抄。數字未改。 */
    switch (ctx->state) {
    case SINK_LTS_2_PREPARE:
        if (sink_phy_is_ready_for_frl(ctx->current_frl_rate, ctx->active_lanes)) {
            scdc_write_bit(SCDC_SINK_FLT_READY_REG, 7, 1);  /* 拉高 FLT_ready */
            ctx->state = SINK_LTS_3_TRAINING;
            ctx->ltp_req_deadline_ms = 0;
        } else if (tick_ms > ctx->flt_ready_deadline_ms) {
            /* 內部保護：超過自訂 50 ms 上限仍未 ready，回報錯誤並 fallback */
            sink_log_error("FLT_ready timeout, fallback to TMDS");
            ctx->state = SINK_LTS_L_FAIL;
        }
        break;

    case SINK_LTS_3_TRAINING:
        if (scdc_detect_frl_rate_write_stop_condition()) {
            ctx->ltp_req_deadline_ms = tick_ms + FRL_TRAINING_LTP_REQ_DEADLINE_MS;
        }
        if (ctx->ltp_req_deadline_ms && tick_ms <= ctx->ltp_req_deadline_ms) {
            if (sink_compute_ltp_req_for_all_lanes(ctx)) {
                scdc_write_ltp_req_all_lanes(ctx->ltp_req);
                scdc_write_bit(SCDC_SINK_FLT_UPDATE_REG, 5, 1); /* 拉高 FLT_update */
                ctx->ltp_req_deadline_ms = 0;
            }
        }
        break;
    default:
        break;
    }
}
```


## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

在某次專案的 DVT 階段驗證中，測試團隊回報：某款主流 4K 144Hz 顯示器連接特定高階遊戲主機 Source 平台 A 時，在熱插拔（Hot Plug）或切換遊戲解析度瞬間，高達 15% 的機率會卡在 4K 60Hz TMDS 模式，無法順利建立 4K 144Hz FRL 連結。

工程團隊透過示波器與 DDC I2C 匯流排觀測器擷取交握過程，發現根源在於：
1. **Sink 端 PLL 鎖定時間波動**：當主機寫入 `FRL_Rate=6`（12 Gbps, 4 lanes）後，Sink 端的內部等化器（Equalizer）與 CDR 需要約 35–45 ms 才能完成鎖定。雖然 HDMI 2.1b 規格未對 `FLT_ready` 設立硬性時間上限，但部分 Source 平台的驅動程式在 LTS:2 階段的輪詢逾時設定過短（僅設 30 ms），導致 Source 誤以為 Sink 內部尚未就緒，直接觸發逾時並終止 FRL 連結。狀態圖是先等 `FLT_ready` 再寫 `FRL_Rate`；這裡把鎖定寫在寫入 `FRL_Rate` 之後，逾時卻放在 LTS:2，兩邊對不上（待查證）。35–45 ms 與 30 ms 是情境數字，不要當成規格。
2. **SCDC 初始化序列過長**：Source 在 HPD 觸發後，依序執行 EDID 讀取、HF-VSDB 解析、SCDC 版本確認與 `RR_Enable` 設定。由於每次 I2C 交易包含 ACK 與可能的 Clock Stretching，整套初始化序列耗費了近 40 ms，壓縮了後續連結訓練的時間預算。
3. **首次輪詢時機不當**：Source 寫入 `FRL_Rate` 後立即進行第一次 `FLT_update` 輪詢（<1 ms），此時 DDC 交易尚未結束，讀到過時的 `0`，白白浪費了寶貴的輪詢週期。

**修正手段**：
- Sink 端導入內部 `FLT_ready` 預算控制（≤50 ms），並優化 PHY/PLL 初始化參數，將鎖定時間壓至 20 ms 以內。20 ms 與 50 ms 是情境數字。案例的 Source 逾時寫 30 ms，預算 50 ms 仍長於 30 ms（待查證），不要當成規格，數字不改。
- Source 端將首次 `FLT_update` 輪詢延遲 3 ms，並改用合併讀取（Combined Read）減少 I2C 交易次數，配合 Read Request 機制（`RR_Enable=1`）大幅降低輪詢負載。修改後，原文寫 FRL 連結成功率提升至 100%，隨機降級不再出現（情境模擬數字，不要當成實測，待查證）。


## 新人避坑指南

1. **不要在 LTS:2 階段無限等待 `FLT_ready`**：規格雖未明確規範 Sink 準備好 `FLT_ready` 的最大時間，但原文寫實務上 Host 端都有隱式逾時。原文又寫必須在 50 ms 內給出明確狀態，否則極易在相容性測試中被判 Fail。50 ms 沒有頁碼（待查證），不要當成 CTS 門檻。案例另寫某 Source 逾時只有 30 ms，50 ms 仍長於 30 ms，兩處對不上（待查證），數字不改。
2. **注意 `FLT_update` 的「寫 1 清除（Write 1 to Clear）」語意**：在操作 SCDC Update Flags（offset 0x10）時，讀到 `FLT_update=1` 後，必須在 10 ms 內寫入 `1` 將其清除。若誤用「寫 0 清除」或漏掉清除動作，會導致 Sink 狀態機卡死或重複發送中斷。
3. **I2C 匯流排與 Clock Stretching 的陷阱**：SCDC 暫存器存取頻繁，Scaler 韌體在處理 I2C Slave 請求時，若遇上內部正在進行繁重的 OSD 渲染或 Flash 寫入，必須妥善支援 Clock Stretching，否則會造成 Host 端讀到 NACK 或資料毀損。


## 思考題

> 在 HDMI 2.1b 連結訓練中，當 Source 寫入 `FRL_Rate`（offset 0x31）後，若 Sink 在規格規定的 10 ms 內未能將 `Ln(x)_LTP_req` 寫入完成並拉高 `FLT_update`，Source 端的 `tFLT` 計時器（規格註記為 200 ms）逾時後會採取什麼強制動作？請翻閱 HDMI 2.1b 規格書 Section 6.4.2.3 尋找解答[^1]。

<details>
<summary>點擊檢視提示與解答</summary>
依據 HDMI Specification 2.1 Section 6.4.2.3 與 Table 6-31，當 `tFLT`（200 ms）逾時發生時，Source 會判定該 FRL 速率訓練失敗，並切換至失敗狀態（LTS:L），隨後執行 Fallback 機制——嘗試降低 FRL 速率（例如由 Rate 6 降至 Rate 5 或更低）；若所有 FRL 速率皆失敗，則最終降級（Fallback）回傳統 TMDS 模式（如 4K@60Hz）。
</details>


## 常見問題

### 為什麼 SCDC 暫存器讀寫常常發生 NACK 或回傳全 0？

原文寫通常有三個原因（待查證，不要當成規格）：第一，未先寫入 Source Version（offset 0x02 = 1）啟動 SCDC 協定；第二，HPD 剛觸發時，Sink 端的 I2C 模組尚未完成硬體重置或初始化；第三，DDC 匯流排受到相鄰高頻差分對（如 TMDS/FRL 實體線）的 EMI 干擾，導致 I2C ACK 遺失。建議在韌體中加入匯流排重試機制與硬體平臺的 I2C Filter 設定。

### Read Request（RR）機制開啟後，為什麼仍會偶發輪詢延遲？

雖然 Read Request 允許 Sink 主動發起 START condition 來回報狀態，但前提是 Sink 必須在 HF-VSDB 中宣告 `RR_Capable=1`，且 Source 必須正確設定 `RR_Enable=1`（offset 0x30 bit 0）。若交握過程中有任何一方未正確配置，系統會自動退回傳統的週期性輪詢（Polling）模式，從而增加延遲。


## 參考資料

1. **HDMI Specification 2.1** (HDMI Forum, 2017/11，2.1b 2023/08)：
   - Section 6.4.2.1 Table 6-31: Time Intervals Specified for Link Training (tFLT = 200 ms) — PDF p.97
   - Section 6.4.2.3 Figure 6-15 & Table 6-34: Detailed Link Training State Description (LTS:1–LTS:P, LTS:L) — PDF p.100–104
   - Section 10.3.2 Table 10-6: HDMI Forum Vendor Specific Data Block (HF-VSDB) — `Max_FRL_Rate`, `SCDC_Present`, `RR_Capable` — PDF p.344–347
   - Section 10.4.1.3 Table 10-18: Update Flags (`FLT_update`, `FRL_start`) — PDF p.357–358
   - Section 10.4.1.6 Table 10-21: Sink Configuration (`RR_Enable`, `FRL_Rate`) — PDF p.360–361
   - Section 10.4.1.7 Table 10-23: Status Flags (`FLT_ready`, `Ln(x)_LTP_req`) — PDF p.363–364
   - Section 10.4.4: SCDC Read Request — PDF p.372–375
2. **Linux Kernel Documentation — SCDC Helper Functions Reference** (https://www.kernel.org/doc/html/latest/gpu/drm-kms-helpers.html#scdc-helper-functions-reference)
3. **ddcutil Documentation** (https://www.ddcutil.com/) — DDC/CI MCCS over I2C 與 SCDC 存取限制說明

[^1]: HDMI Specification 2.1（HDMI Forum，2017/11，2.1b 2023/08）。章節與頁碼見上方參考資料第 1 項。
