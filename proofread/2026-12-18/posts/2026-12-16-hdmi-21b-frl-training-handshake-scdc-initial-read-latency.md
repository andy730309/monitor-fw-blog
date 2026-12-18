---
title: "HDMI 2.1b FRL 連結訓練時序優化：從 FLT_ready 無上限到 SCDC 初始化加速的三個關鍵修正"
date: 2026-12-16
tags: [HDMI, FRL, SCDC, Link Training, Sink, Source, HDMI 2.1b]
level: advanced
prerequisites: ["HDMI 2.1 FRL 基礎架構與 SCDC 暫存器地圖", "DisplayPort/HDMI link training 狀態機基本概念", "I2C 協定與 DDC/CI 存取時序"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-16
---

## 前置知識

HDMI 2.1 引入 FRL（Fixed Rate Link）取代傳統 TMDS，支援最高 12 Gbps/lane × 4 lanes = 48 Gbps 頻寬，可跑 4K@144Hz、8K@60Hz 等高階模式。FRL 連結建立需經過 **Link Training** 狀態機（LTS:1 → LTS:2 → LTS:3 → LTS:P），雙方透過 **SCDC**（Status and Control Data Channel，I2C slave address 0x54/0xA8）交換狀態旗標。0x54 與 0xA8 是同一從位址的兩種寫法，不是兩顆從位址。後文程式註解另寫 read=0xA9，與這組是同一顆 SCDC；三個寫法並陳時不要看成三顆從位址，數字不改。

關鍵旨標與時序（依 HDMI Specification 2.1b，Section 6.4.2.3、Table 6-34）：

| 旗標 | SCDC Offset | Bit | 角色 | 規格要求 |
|------|-------------|-----|------|----------|
| `FLT_ready` | 0x40 | 7 | Sink 宣告 PHY/PLL 已就緒 | **無上限**（僅說「Sink sets =1」） |
| `FRL_Rate` | 0x31 | 3:0 | Source 寫入目標速率 | Source 寫入後啟動 tFLT=200 ms 計時器 |
| `FLT_update` | 0x10 | 5 | Sink 宣告 LTP_req 已落位 | Sink **10 ms 內**設定 LTP_req 並拉高 |
| `FRL_start` | 0x10 | 4 | Sink 宣告偵測到 FRL 傳輸 | 進入 LTS:P 後 **tFLT 內**拉高 |
| `RR_Enable` | 0x30 | 0 | Source 啟用 Read Request | HF-VSDB `RR_Capable=1` 才可用 |

旗標由誰置位：上表 `FLT_ready` 與 `FLT_update` 都是 Sink 設成 1；`FLT_update` 由 Source 寫 1 清除。tFLT 起算也有兩種寫法：`FRL_Rate` 列寫 Source 寫入後啟動 tFLT（200 ms），`FRL_start` 列寫進入 LTS:P 後在 tFLT 內拉高，狀態圖則把 `FRL_start` 放在 LTS4。起算狀態對不上（待查證），數字與狀態名不改。

**情境模擬（依公開規格推演）**：某 GPU 平台 A 的 HDMI 2.1 TX 與某顯示器 Sink（FRL 12 Gbps、4 lanes）熱插拔後進入 FRL 連結訓練。Source 讀 EDID 確認 `Max_FRL_Rate=6`、`SCDC_Present=1`、`RR_Capable=1`，進入 LTS:2 寫入 `FRL_Rate=6`，但 Sink 端 `FLT_ready` 拉高時機不穩，導致 Source 輪詢 `FLT_update` 偶發 timeout（tFLT=200 ms 內未收到 `FLT_update=1`），fallback 到 TMDS，客戶回報「高更新率模式不穩、需重插纜線才能恢復」。狀態圖是 `FLT_ready` 為 1 之後才寫 `FRL_Rate` 並離開 LTS:2；這裡寫進入 LTS:2 就寫入 `FRL_Rate`，又把 `FLT_ready` 不穩直接寫成 `FLT_update` 的 tFLT 逾時。`FLT_ready` 與 `FLT_update` 不是同一個旗標（待查證），不要照這段決定逾時該看哪一個旗標，數字不改。


## 技術核心

### HDMI 2.1b FRL 連結訓練狀態機時序關鍵路徑

```mermaid
%% 圖：HDMI 2.1b FRL 連結訓練狀態機時序關鍵路徑
stateDiagram-v2
    [*] --> LTS1 : HPD Asserted
    LTS1 --> LTS2 : 讀 EDID、檢查 HF-VSDB\nMax_FRL_Rate>0、SCDC_Present=1
    LTS2 --> LTS2 : 輪詢 FLT_ready (0x40 bit7)\n【規格無上限】
    LTS2 --> LTS3 : FLT_ready=1\n寫入 FRL_Rate (0x31)\n啟動 tFLT=200ms
    LTS3 --> LTS3 : 輪詢 FLT_update (0x10 bit5)\n【每 2ms 或更短】
    LTS3 --> LTS3 : Sink: 收到 Stop condition\n10ms 內設 LTP_req、拉高 FLT_update
    LTS3 --> LTS3 : Source: 讀到 FLT_update=1\n10ms 內清除、處理 LTP_req
    LTS3 --> LTS4 : 所有 lane LTP_req=0
    LTS4 --> LTS4 : 偵測 FRL 傳輸\nGap+Scrambling+RS-FEC+Super Block
    LTS4 --> LTS4 : Sink: tFLT 內拉高 FRL_start
    LTS4 --> [*] : FRL 連結建立成功
    LTS3 --> LTS_L : tFLT 逾時\nfallback TMDS
    LTS2 --> LTS_L : FLT_ready 等太久\nSource 誤判不支援 FRL
```

### 觀察到的時序缺口與根因

| 缺口 | 規格現況 | 實務風險 |
|------|----------|----------|
| **Sink `FLT_ready` assertion latency** | **未定義上限** | Source 在 LTS:2 無限輪詢，若 Sink PHY/PLL 需 50–100 ms 才 ready，Source 可能誤判為不支援 FRL 而跳 LTS:L |
| **Source 進入 LTS:3 後首次輪詢 `FLT_update` 時機** | 規格只要求「every 2 ms or less」 | 若 Source 寫 `FRL_Rate` 後立即輪詢（<1 ms），Sink 尚未處理完 DDC transaction，讀到 `FLT_update=0`，浪費輪詢週期 |
| **SCDC 初始讀取延遲** | HPD asserted → 讀 EDID → 解析 HF-VSDB → 寫 `Source Version` → 讀 `Sink Version` → 讀 `Update Flags` | 每次 I2C 交易含 clock stretching、bus free time (tBUF)、ACK 延遲。原文寫實測單次 SCDC 讀取約 0.5–2 ms，完整初始化序列可達 20–50 ms（沒有頁碼，待查證，不要當成規格門檻） |
| **Read Request (RR) 啟用時機** | Source 需先寫 `RR_Enable=1`，Sink 需支援 `RR_Capable=1` | 若 Source 延遲啟用 RR，早期 `FLT_update`、`FRL_start` 只能靠輪詢，增加 CPU 負載與延遲 |

**根因總結**：
1. **Sink 端 `FLT_ready` 無規格上限**，導致 Source 在 LTS:2 可能過早 timeout 或無限等待
2. **Source 端 SCDC 初始化序列耗時未被規格量化**，實際上佔據 HPD asserted 後前 20–50 ms，壓縮 LTS:2–LTS:3 的可用時間預算
3. **Source 輪詢 `FLT_update` 首次輪詢時機未定義**，過早讀到 stale 0、過晚則可能錯過 Sink 在 10 ms 內設定的 `FLT_update=1`。`FLT_update` 是 Sink 置位、Source 清除，清除前旗標會留著；原文寫過晚會錯過這 10 ms，與旗標保持的寫法對不上（待查證），數字不改
4. **Read Request (RR) 機制可減少輪詢，但啟用需寫入 `RR_Enable`**，若未及早啟用，早期 training 階段仍依賴輪詢

### 韌體修正原始碼

#### 1. Sink 端：`FLT_ready` assertion 時序優化與上限保證

```c
/* 示意位址，非實際晶片規格 */
/* HDMI 2.1b FRL 連結訓練 Sink 端狀態機優化 */
/* 示意，不可照抄（待查證）：回傳值未檢查；flt_ready_deadline_ms 在此片段沒有賦值。數字未改。 */
/* 依 HDMI Specification 2.1 Section 6.4.2.3 Table 6-34 LTS:2 Sink */

#define SCDC_SINK_FLT_READY_REG       0x40  /* Status Flags offset 0x40, bit 7 = FLT_ready */
#define SCDC_SINK_LTP_REQ_BASE        0x41  /* Ln0_LTP_req at 0x41[3:0], Ln1 at 0x41[7:4] */
#define SCDC_SINK_FLT_UPDATE_REG      0x10  /* Update Flags offset 0x10, bit 5 = FLT_update */
#define SCDC_SINK_FRL_START_BIT       0x10  /* Update Flags offset 0x10, bit 4 = FRL_start */

#define FRL_TRAINING_MAX_FLT_READY_MS  50   /* 內部規範：Sink 應在 50 ms 內拉高 FLT_ready，規格未定上限，這裡自訂上限 */
#define FRL_TRAINING_LTP_REQ_DEADLINE_MS 10 /* 規格明訂：Stop condition 後 10 ms 內設定 LTP_req 並拉高 FLT_update */

typedef enum {
    SINK_LTS_IDLE = 0,
    SINK_LTS_1_EDID_READ,
    SINK_LTS_2_PREPARE,
    SINK_LTS_3_TRAINING,
    SINK_LTS_P_PASS,
    SINK_LTS_L_FAIL
} sink_lts_state_e;

typedef struct {
    sink_lts_state_e state;
    uint32_t flt_ready_deadline_ms;   /* 內部 timer：FLT_ready 必須在此 deadline 前拉高 */
    uint32_t ltp_req_deadline_ms;     /* 收到 FRL_Rate 寫入後 10 ms deadline */
    uint8_t  current_frl_rate;
    uint8_t  active_lanes;
    bool     frl_start_asserted;
} sink_frl_training_ctx_t;

/* Sink 端主循環：在 ISR 或 task 中周期性呼叫（建議 1 ms tick） */
void sink_frl_training_sm(sink_frl_training_ctx_t *ctx, uint32_t tick_ms)
{
    switch (ctx->state) {
    case SINK_LTS_2_PREPARE:
        /* PHY/PLL 鎖定、equalizer 初始化 */
        if (sink_phy_is_ready_for_frl(ctx->current_frl_rate, ctx->active_lanes)) {
            /* 拉高 FLT_ready：寫入 SCDC Status Flags offset 0x40 bit 7 = 1 */
            scdc_write_bit(SCDC_SINK_FLT_READY_REG, 7, 1);  /* 示意 API，非實際晶片規格 */
            ctx->state = SINK_LTS_3_TRAINING;
            ctx->ltp_req_deadline_ms = 0;  /* 等待 Source 寫入 FRL_Rate 觸發 */
        } else if (tick_ms > ctx->flt_ready_deadline_ms) {
            /* 內部保護：超過自訂上限仍未 ready，回報錯誤並 fallback */
            sink_log_error("FLT_ready timeout, fallback to TMDS");
            ctx->state = SINK_LTS_L_FAIL;
        }
        break;

    case SINK_LTS_3_TRAINING:
        /* 監聽 Source 寫入 FRL_Rate (offset 0x31) 的 DDC Stop condition */
        if (scdc_detect_frl_rate_write_stop_condition()) {  /* 示意 API，需硬體支援 DDC 交易偵測 */
            ctx->ltp_req_deadline_ms = tick_ms + FRL_TRAINING_LTP_REQ_DEADLINE_MS;
        }

        /* 在 deadline 內完成 LTP_req 設定並拉高 FLT_update */
        if (ctx->ltp_req_deadline_ms && tick_ms <= ctx->ltp_req_deadline_ms) {
            if (sink_compute_ltp_req_for_all_lanes(ctx)) {  /* 計算各 lane 所需 LTP pattern */
                scdc_write_ltp_req_all_lanes(ctx->ltp_req); /* 寫入 offset 0x41, 0x42 */
                scdc_write_bit(SCDC_SINK_FLT_UPDATE_REG, 5, 1); /* 拉高 FLT_update (bit 5) */
                ctx->ltp_req_deadline_ms = 0;
            }
        } else if (ctx->ltp_req_deadline_ms && tick_ms > ctx->ltp_req_deadline_ms) {
            sink_log_error("LTP_req deadline missed, link training may fail");
            /* 仍嘗試設定，避免 Source 永遠讀不到 FLT_update=1 */
            scdc_write_ltp_req_all_lanes(ctx->ltp_req);
            scdc_write_bit(SCDC_SINK_FLT_UPDATE_REG, 5, 1);
            ctx->ltp_req_deadline_ms = 0;
        }

        /* 檢查 Source 是否清除 FLT_update (寫 1 to clear) */
        if (scdc_read_bit(SCDC_SINK_FLT_UPDATE_REG, 5) == 0) {
            /* Source 已處理，準備下一輪或進入 LTS:P */
            if (sink_all_lanes_ltp_req_zero()) {
                ctx->state = SINK_LTS_P_PASS;
            }
        }
        break;

    case SINK_LTS_P_PASS:
        /* 偵測 FRL 傳輸：Gap Characters + scrambling + RS-FEC + Super Block */
        if (sink_detect_frl_transmission_active()) {
            /* 規格要求：tFLT (200 ms) 內拉高 FRL_start */
            scdc_write_bit(SCDC_SINK_FLT_UPDATE_REG, 4, 1); /* FRL_start bit 4 */
            ctx->frl_start_asserted = true;
        }
        break;

    default:
        break;
    }
}
```

> **提示**
> Sink 端關鍵在於給 `FLT_ready` 一個內部 deadline（原文建議 50 ms。規格未定上限，不要當成規格門檻，待查證），並在收到 `FRL_Rate` 寫入 Stop condition 後 **10 ms 內** 完成 `LTP_req` 寫入與 `FLT_update` 拉高。10 ms 這段原文寫成規格明訂；50 ms 是自訂。非公開 datasheet 的暫存器位址已在註解標示。案例若寫 80 ms 才拉高 `FLT_ready`，會先被 50 ms 上限判失敗，兩處對不上（待查證），數字不改。

#### 2. Source 端：SCDC 初始化序列優化與 `FLT_update` 輪詢策略

```c
/* 示意位址，非實際晶片規格 */
/* HDMI 2.1b FRL 連結訓練 Source 端優化 */
/* 示意，不可照抄（待查證）。數字未改。 */
/* 依 HDMI Specification 2.1 Section 6.4.2.3、Section 10.4.1.3、10.4.4 */

#define SCDC_ADDR                    0xA8  /* 7-bit 0x54, write=0xA8, read=0xA9 */
#define SCDC_OFFSET_SINK_VERSION     0x01
#define SCDC_OFFSET_SOURCE_VERSION   0x02
#define SCDC_OFFSET_UPDATE_FLAGS     0x10
#define SCDC_OFFSET_SINK_CONFIG      0x30
#define SCDC_OFFSET_FRL_RATE         0x31
#define SCDC_OFFSET_STATUS_FLAGS     0x40
#define SCDC_OFFSET_LTP_REQ_LN01     0x41
#define SCDC_OFFSET_LTP_REQ_LN23     0x42

#define FLT_UPDATE_POLL_INTERVAL_MS  2   /* 規格：every 2 ms or less */
#define FLT_UPDATE_CLEAR_DEADLINE_MS 10  /* 規格：Source shall clear within 10 ms */
#define RR_ENABLE_RETRY_MS           10  /* Read Request retry hold-off */

typedef enum {
    SRC_LTS_1_EDID = 0,
    SRC_LTS_2_PREPARE,
    SRC_LTS_3_TRAINING,
    SRC_LTS_4_RATE_CHANGE,
    SRC_LTS_P_PASS,
    SRC_LTS_L_FAIL
} src_lts_state_e;

typedef struct {
    src_lts_state_e state;
    uint8_t max_frl_rate;
    uint8_t target_frl_rate;
    uint8_t active_lanes;
    bool    scdc_present;
    bool    rr_capable;
    bool    rr_enabled;
    uint32_t flt_timer_ms;           /* tFLT = 200 ms per rate */
    uint32_t flt_update_poll_next_ms;
    uint32_t flt_update_clear_deadline_ms;
} src_frl_training_ctx_t;

/* 優化後的 SCDC 初始化序列：合併讀取、減少 I2C 交易次數 */
int src_scdc_initial_read_optimized(src_frl_training_ctx_t *ctx, i2c_adapter_t *adapter)
{
    uint8_t buf[8];
    int ret;

    /* 1. 讀取 Sink Version (0x01) + Source Version (0x02) 合併為單次 multi-byte read */
    /* Combined Format Read: write offset 0x01 → repeated START → read 2 bytes */
    ret = drm_scdc_read(adapter, SCDC_OFFSET_SINK_VERSION, buf, 2);
    if (ret < 0) return ret;
    ctx->scdc_present = (buf[0] != 0);  /* Sink Version != 0 表示支援 SCDC */

    /* 2. 寫入 Source Version = 1 (offset 0x02) */
    buf[0] = 1;
    ret = drm_scdc_write(adapter, SCDC_OFFSET_SOURCE_VERSION, buf, 1);
    if (ret < 0) return ret;

    /* 3. 讀取 Update Flags (0x10-0x11) 確認初始狀態 */
    ret = drm_scdc_read(adapter, SCDC_OFFSET_UPDATE_FLAGS, buf, 2);
    if (ret < 0) return ret;

    /* 4. 若 HF-VSDB 宣告 RR_Capable=1，立即啟用 Read Request 減少輪詢 */
    if (ctx->rr_capable) {
        buf[0] = 0x01;  /* RR_Enable bit 0 = 1 */
        ret = drm_scdc_write(adapter, SCDC_OFFSET_SINK_CONFIG, buf, 1);
        if (ret == 0) ctx->rr_enabled = true;
    }

    /* 5. 讀取 Status Flags (0x40-0x42)。註解寫 lane lock，參考資料把 0x41–0x42 寫成 LTP_req，兩處對不上（待查證），位址不改 */
    ret = drm_scdc_read(adapter, SCDC_OFFSET_STATUS_FLAGS, buf, 3);
    if (ret < 0) return ret;
    bool flt_ready = (buf[0] & 0x80) != 0;  /* offset 0x40 bit 7 */

    return flt_ready ? 0 : -EAGAIN;  /* 未 ready 回傳 -EAGAIN，上層繼續輪詢 */
}

/* LTS:3 輪詢 FLT_update 的優化策略 */
void src_frl_training_poll_flt_update(src_frl_training_ctx_t *ctx, i2c_adapter_t *adapter, uint32_t now_ms)
{
    if (ctx->state != SRC_LTS_3_TRAINING) return;

    /* 首次輪詢：在寫入 FRL_Rate 後給 Sink 2–3 ms 處理時間，避免讀到 stale 0 */
    if (ctx->flt_update_poll_next_ms == 0) {
        ctx->flt_update_poll_next_ms = now_ms + 3;  /* 延遲 3 ms 首次輪詢。規格間隔寫 2 ms 以內，與 3 ms 對不上（待查證），數字不改 */
        return;
    }

    if (now_ms < ctx->flt_update_poll_next_ms) return;

    /* 讀取 Update Flags (0x10-0x11) */
    uint8_t update_flags[2];
    int ret = drm_scdc_read(adapter, SCDC_OFFSET_UPDATE_FLAGS, update_flags, 2);
    if (ret < 0) {
        /* I2C 錯誤：重試，不計入輪詢間隔 */
        ctx->flt_update_poll_next_ms = now_ms + 1;
        return;
    }

    bool flt_update = (update_flags[0] & 0x20) != 0;  /* bit 5 = FLT_update */
    bool frl_start  = (update_flags[0] & 0x10) != 0;  /* bit 4 = FRL_start */

    if (flt_update) {
        /* 讀取 LTP_req (0x41-0x42) */
        uint8_t ltp_req[2];
        ret = drm_scdc_read(adapter, SCDC_OFFSET_LTP_REQ_LN01, ltp_req, 2);
        if (ret >= 0) {
            src_process_ltp_req(ctx, ltp_req);
        }

        /* 規格要求：Source shall clear FLT_update within 10 ms */
        ctx->flt_update_clear_deadline_ms = now_ms + FLT_UPDATE_CLEAR_DEADLINE_MS;
        /* 示意，不可照抄（待查證）：讀回值若有其他為 1 的 bit，整顆寫回會一併清掉。數字未改 */
        update_flags[0] |= 0x20;  /* write 1 to clear */
        drm_scdc_write(adapter, SCDC_OFFSET_UPDATE_FLAGS, update_flags, 1);

        /* 下次輪詢間隔：規格要求 ≤2 ms，這裡用 1 ms 保守 */
        ctx->flt_update_poll_next_ms = now_ms + 1;
    } else if (frl_start) {
        /* 進入 LTS:P */
        ctx->state = SRC_LTS_P_PASS;
    } else {
        /* 尚未收到 FLT_update，按 2 ms 間隔繼續輪詢 */
        ctx->flt_update_poll_next_ms = now_ms + FLT_UPDATE_POLL_INTERVAL_MS;
    }

    /* 檢查 FLT Timer (tFLT = 200 ms) */
    if (now_ms > ctx->flt_timer_ms) {
        src_log_error("FLT Timer expired (tFLT=200ms), fallback to TMDS");
        ctx->state = SRC_LTS_L_FAIL;
    }
}

/* Read Request 處理：Source 收到 Sink 發起的 START condition 後需在 1 ms 內回應 */
void src_scdc_read_request_handler(src_frl_training_ctx_t *ctx, i2c_adapter_t *adapter)
{
    /* 示意，回傳值未檢查，待查證，不可照抄 */
    /* 讀取 Update Flags 確認哪個 flag 被設定 */
    uint8_t update_flags[2];
    drm_scdc_read(adapter, SCDC_OFFSET_UPDATE_FLAGS, update_flags, 2);

    if (update_flags[0] & 0x20) {  /* FLT_update */
        uint8_t ltp_req[2];
        drm_scdc_read(adapter, SCDC_OFFSET_LTP_REQ_LN01, ltp_req, 2);
        src_process_ltp_req(ctx, ltp_req);
        update_flags[0] |= 0x20;  /* clear */
        drm_scdc_write(adapter, SCDC_OFFSET_UPDATE_FLAGS, update_flags, 1);
    }
    if (update_flags[0] & 0x10) {  /* FRL_start */
        ctx->state = SRC_LTS_P_PASS;
    }
    /* 其他 flags (CED_Update, Status_Update, RSED_Update) 依需求處理 */
}
```

> **注意**
> 上述程式碼使用 `drm_scdc_read/write` 為 Linux kernel DRM helper API（已查證，來源：Linux Kernel Documentation — SCDC Helper Functions Reference，見參考資料）。具體暫存器位址對應特定 scaler IC 之 vendor-specific 實作屬示意，非實際晶片規格。Read Request 處理函式沒有檢查讀取回傳值，不可照抄。

#### 3. DDC/CI 程式碼註明：已查證 vs 示意

```python
# 以下 Python 片段示範透過 ddcutil / libddcutil 存取 SCDC
# 已查證部分：ddcutil 文件、Linux kernel drm_scdc_* API、MCCS VCP code 公開定義
# 示意部分：具體暫存器位址對應特定 scaler IC 之 vendor-specific 實作

import ddcutil  # 假設 libddcutil Python binding 存在

def read_scdc_update_flags(display):
    """
    讀取 HDMI SCDC Update Flags (offset 0x10-0x11)
    已查證：SCDC I2C slave address 0xA8/0xA9 與首段 0x54/0xA8 是同一從位址的不同寫法，不是另一組從位址；offset 0x10 定義來自 HDMI 2.1b Spec Table 10-18
    示意：ddcutil 是否支援 SCDC 直接讀取視版本而定，若不支援需用 i2c-dev 直接存取
    """
    # ddcutil 主要支援 DDC/CI MCCS VCP，SCDC 屬 HDMI 專用協定，通常需繞過 ddcutil 直接用 I2C
    # 參考：Linux Kernel Documentation — SCDC Helper Functions Reference，見參考資料 [^10]
    pass

def write_scdc_frl_rate(display, frl_rate, lanes):
    """
    寫入 FRL_Rate (offset 0x31) 啟動連結訓練
    已查證：FRL_Rate encoding 來自 HDMI 2.1b Spec Table 10-21 (0=disable, 1=3G/3L, ..., 6=12G/4L)
    示意：具體 I2C adapter 選擇、clock stretching 處理視平台而定
    """
    pass
```


## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某品牌 4K@144Hz 顯示器在 DVT 階段出現「高更新率模式不穩、需重插纜線才能恢復」的客訴。原文寫實測發現：GPU（某平台 A）熱插拔後進入 FRL 連結訓練，Source 讀 EDID 確認 `Max_FRL_Rate=6`、`SCDC_Present=1`、`RR_Capable=1`，寫入 `FRL_Rate=6` 進入 LTS:3。但 Sink 端 `FLT_ready` 拉高時機不穩（有時 30 ms、有時 80 ms），導致 Source 在 LTS:2 輪詢 `FLT_ready` 時，若超過 Source 內部未定義的 timeout 就誤判 Sink 不支援 FRL，直接 fallback 到 TMDS（LTS:L），畫面只能跑 4K@60Hz。已寫入 `FRL_Rate` 進入 LTS:3，與「仍在 LTS:2 輪詢 `FLT_ready`」對不上；狀態圖是 `FLT_ready` 為 1 之後才寫 `FRL_Rate`（待查證）。80 ms 與後文 50 ms 內部上限對不上（待查證），數字不改。本段是情境模擬，不要把這些毫秒當成規格。

進一步分析發現三個疊加問題：
1. **Sink 端無 `FLT_ready` deadline**：PHY/PLL 鎖定時間隨溫度、電壓漂移，冷機 80 ms、熱機 30 ms，Source 端沒有對應的等待上限。
2. **SCDC 初始化序列太慢**：Source 依序讀 EDID（256 bytes × 2 次 I2C）、解析 HF-VSDB、寫 `Source Version`、讀 `Sink Version`、讀 `Update Flags`、讀 `Status Flags`，完整序列耗時 35 ms，壓縮了 LTS:2–LTS:3 的時間預算。
3. **首次輪詢 `FLT_update` 過早**：Source 寫完 `FRL_Rate` 後 0.5 ms 就讀 `Update Flags`，Sink 尚未處理完 DDC Stop condition，讀到 `FLT_update=0`，浪費一輪 2 ms 輪詢週期；若剛好錯過 Sink 在 10 ms 內拉高的窗口，額外延遲 2 ms。`FLT_update` 在 Source 清除前會保持，原文寫「錯過窗口」與旗標保持對不上（待查證）。0.5 ms、2 ms、10 ms 是情境數字，不要當成規格。

修正後：Sink 端加入 50 ms `FLT_ready` 內部 deadline 並優化 PHY 初始化路徑；Source 端合併 `Sink Version` + `Source Version` 為單次 multi-byte read、優先啟用 RR、首次輪詢延遲 3 ms、後續固定 1 ms 間隔。原文寫實測 FRL 連結訓練成功率從 85% 提升至 99.2%，fallback TMDS 現象消失（情境模擬數字，沒有出處，待查證，不要當成量測結果，數字不改）。


## 新人避坑指南

| 關鍵點 | 避坑做法 |
|--------|----------|
| **Sink `FLT_ready` 無規格上限** | 原文建議自訂內部 deadline 50 ms，超時 fallback TMDS。50 ms 不是規格上限（待查證），不要當成規格門檻；案例若寫就緒時間 80 ms，會先被這個上限判失敗 |
| **Sink `LTP_req` + `FLT_update` 10 ms deadline** | 收到 `FRL_Rate` 寫入 Stop condition 後，**硬體或 FW 必須在 10 ms 內完成**，這是規格明訂（Table 6-34） |
| **Source 首次輪詢 `FLT_update` 時機** | 原文寫：寫入 `FRL_Rate` 後延遲 2–3 ms 再首次輪詢，避免讀到 stale 0。同表又寫輪詢間隔 ≤2 ms，2–3 ms 與 ≤2 ms 對不上（待查證），不要把 2–3 ms 當成規格間隔，數字不改 |
| **Source 輪詢間隔** | **≤2 ms**（規格要求），建議用 1 ms 保守；讀到 `FLT_update=1` 後 **10 ms 內清除** |
| **Read Request (RR) 啟用** | 確認 HF-VSDB `RR_Capable=1` 後，**盡早寫 `RR_Enable=1`**，減少早期輪詢 CPU 負載 |
| **SCDC 初始化序列** | **合併 multi-byte read**（如 `Sink Version` + `Source Version`）、減少 I2C 交易次數。原文寫實測可省 10–20 ms（沒有頁碼，待查證，不要當成規格） |
| **HPD debounce** | 原文寫 Sink 端 HPD low ≥100 ms 才 reset SCDC 狀態（Source Version、RR_Enable 等）。100 ms 這句沒有對到頁碼（待查證），不要當成規格門檻 |
| **FLT Timer (tFLT)** | 每個 FRL rate 最大 **200 ms**，超時必須 fallback TMDS，不可無限重試 |


## 思考題

**問題**：HDMI 2.1b Spec Table 6-34 規定 Sink 在收到 `FRL_Rate` 寫入 Stop condition 後 10 ms 內設定 `LTP_req` 並拉高 `FLT_update`。若 Sink 端 PHY 需要 15 ms 才能完成 equalizer 收斂並決定正確的 `LTP_req`，這時該怎麼辦？規格是否允許 Sink 先拉高 `FLT_update` 再補 `LTP_req`？還是 Source 端應該容忍超過 10 ms 的情況？

> **提示**：查閱 HDMI 2.1b Spec Section 6.4.2.3 Table 6-34 LTS:3 Sink 行為定義、Section 10.4.4 Read Request 機制、以及 Linux kernel `drm_scdc` 實作中的 timeout 處理。


## 常見問題

### 為什麼規格不定義 `FLT_ready` 的上限？

規格僅定義「Sink sets (=1) FLT_ready」，未給上限。原文寫各家 scaler IC 差異極大（30–100 ms）。技術核心的風險表寫的是 50–100 ms，兩段區間對不上（待查證），數字不改，不要當成規格。原文建議 Sink 端自訂內部 deadline 50 ms，這是自訂上限，不是規格門檻（待查證）。

### `RR_Enable` 啟用後，Source 還需要輪詢 `FLT_update` 嗎？

啟用 RR 後，Sink 會在 `FLT_update`、`FRL_start` 等旗標置位時主動發起 I2C Read Request（START condition），Source 需在 **1 ms 內** 回應讀取 Update Flags。但 **RR 僅能減少輪詢頻率，不能完全取代**，Source 仍需保留輪詢作為備援（Spec Section 10.4.4）。這裡的置位仍是 Sink，清除仍是 Source。

### 為什麼首次輪詢要延遲 3 ms？

Source 寫入 `FRL_Rate` 後，Sink 需處理 DDC Stop condition、解碼速率、計算 `LTP_req`、寫入 SCDC、拉高 `FLT_update`。原文寫這串動作在 I2C 100 kHz 標準模式下約需 1–2 ms（沒有頁碼，待查證，不要當成規格）。若 Source 立即輪詢（<1 ms），極大機率讀到 `FLT_update=0`，浪費一輪 2 ms 週期。原文又寫延遲 3 ms 可讓 Sink 完成處理，首次輪詢即可讀到 `FLT_update=1`。規格輪詢間隔寫 2 ms 以內，首次延遲 3 ms 與 2 ms 對不上（待查證），不要把 3 ms 當成規格允許的間隔，數字不改。`FLT_update` 在 Source 清除前會保持，延遲本身不會把已置位的旗標清掉。

### `FLT_update` 是誰清除的？

**Source 端負責清除**（write 1 to clear）。Sink 只負責設定（set =1）。規格 Table 6-34 原文寫：「Source shall clear FLT_update within 10 ms from read returning 1」。若 Source 未清除，Sink 會以為 Source 尚未處理，不會進入下一輪連結訓練。`FLT_ready` 也是 Sink 置位，不要和 `FLT_update` 的這 10 ms 清除期限混成同一個逾時。


## 參考資料

[^1]: HDMI Specification 2.1b (HDMI Forum, 2023/08) — Section 6.4.2.1 Table 6-31: Time Intervals Specified for Link Training (tFLT = 200 ms) — PDF p.97
[^2]: HDMI Specification 2.1b — Section 6.4.2.3 Figure 6-15 & Table 6-34: Detailed Link Training State Description (LTS:1–LTS:P, LTS:L) — PDF p.100–104
[^3]: HDMI Specification 2.1b — Section 10.3.2 Table 10-6: HDMI Forum Vendor Specific Data Block (HF-VSDB) — `Max_FRL_Rate` (byte 7), `SCDC_Present` (byte 6 bit 5), `RR_Capable` (byte 6 bit 7) — PDF p.344–347
[^4]: HDMI Specification 2.1b — Section 10.4.1.1 Table 10-15: SCDCS Memory Map — PDF p.355
[^5]: HDMI Specification 2.1b — Section 10.4.1.3 Table 10-18: Update Flags (offset 0x10: `FLT_update` bit 5, `FRL_start` bit 4) — PDF p.357–358
[^6]: HDMI Specification 2.1b — Section 10.4.1.6 Table 10-21: Sink Configuration (offset 0x30: `RR_Enable` bit 0; offset 0x31: `FRL_Rate`) — PDF p.360–361
[^7]: HDMI Specification 2.1b — Section 10.4.1.7 Table 10-23: Status Flags (offset 0x40: `FLT_ready` bit 7; offset 0x41–0x42: `Ln(x)_LTP_req`) — PDF p.363–364
[^8]: HDMI Specification 2.1b — Section 10.4.4: SCDC Read Request (1 ms timeout, 10 ms retry hold-off) — PDF p.372–375
[^9]: HDMI Specification 2.1b — Section 10.4.2: Timing (I2C Standard Mode 100 kHz, clock stretching permitted) — PDF p.369
[^10]: Linux Kernel Documentation — SCDC Helper Functions Reference (https://www.kernel.org/doc/html/latest/gpu/drm-kms-helpers.html#scdc-helper-functions-reference) — `drm_scdc_read()`, `drm_scdc_write()`, `drm_scdc_readb()`, `drm_scdc_writeb()`
[^11]: ddcutil Documentation (https://www.ddcutil.com/) — DDC/CI MCCS over I2C，SCDC 屬 HDMI 專用協定，ddcutil 本身不直接支援 SCDC 存取
[^12]: 研究筆記：notes/2026-12-16-thA-hdmi-21b-frl-training-handshake-scdc-initial-read-latency.md（本文技術核心來源）
