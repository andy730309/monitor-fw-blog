---
title: "DP 2.1 LTTPR 逐跳 PHY 適應失敗與連結訓練中止處理實戰"
date: 2026-11-25
tags: [DP2.1, LTTPR, LinkTraining, EDID, PHY]
level: advanced
prerequisites: ["DP 2.1 連結訓練與 128b/132b 編碼基礎"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-25
---

## 前置知識

在 DisplayPort 2.1 系統設計中，當解析度拉高到 4K 144Hz 甚至 UHBR20（80 Gbps）時，主機端（Source）與顯示器接收端（DPRX）之間的訊號完整性（Signal Integrity）面臨極大挑戰。為了克服高頻衰減，系統常在機內配置線路中繼器（Re-timer / Re-driver），這在 DisplayPort 協定中稱為 LTTPR（Link Training Tunable PHY Repeater）。

用工程類比來說，LTTPR 就像是接力賽中的中繼跑者。原本主機到螢幕是「直通長跑」，加入 LTTPR 後變成了「分段接力」。每一段（Hop）的 PHY（實體層）都必須各自完成時脈恢復（Clock Recovery, CR）與通道等化（Channel Equalization, EQ／CDS）。若韌體架構師只盯著最後終點（DPRX）的狀態，而不去檢視每一跳的中間狀態，當某一段適應收斂失敗或主機中途中止訓練時，系統就會陷入黑屏或無限重試的死結。

## 技術核心

### 1. 拓樸架構與逐跳狀態機

在非透明模式（Non-Transparent Mode）下，LTTPR 拓樸由主機透過 AUX 通道逐一探測與管理[^1]。整條連結的控制關係如下：

```mermaid
%% 圖：DP 2.1 LTTPR 逐跳連結訓練拓樸
graph LR
    A[Source 主機] -->|AUX / Main Link| B[LTTPR 1 (機內中繼)]
    B -->|PHY Hop 1| C[DPRX (Scaler 接收端)]
```

DPRX 的狀態暫存地位在 DPCD 0x202～0x207，而每一顆 LTTPR 則擁有獨立的狀態區，起點為 0xF0010，每顆中繼器間隔 0x50[^1]。常見的每跳暫存器對照如下：

| 相對位移 | 欄位（Linux 核心巨集） | 說明與用途 |
|---|---|---|
| +0x00 | `DP_TRAINING_PATTERN_SET_PHY_REPEATER1` | 該跳目前被要求送哪種訓練圖樣 |
| +0x01～+0x04 | `DP_TRAINING_LANE0_SET_PHY_REPEATER1` … LANE3 | 該跳的電壓擺幅（Voltage Swing）與預加重（Pre-emphasis） |
| +0x10 | `DP_TRAINING_AUX_RD_INTERVAL_PHY_REPEATER1` | 8b/10b 訓練的 AUX 輪詢間隔 |
| +0x11 | `DP_TRANSMITTER_CAPABILITY_PHY_REPEATER1` | TX PHY 能力宣告（bit0: VSWING3, bit1: PREEMPH3）[^1] |
| +0x20／+0x21 | `DP_LANE0_1_STATUS_PHY_REPEATER1`／LANE2_3 | 每 lane 的 CR_DONE(bit0)、CHANNEL_EQ_DONE(bit1)、SYMBOL_LOCKED(bit2) |
| +0x22 | `DP_LANE_ALIGN_STATUS_UPDATED_PHY_REPEATER1` | 頻道對齊、128b/132b EQ/CDS 對齊與 LT_FAILED 旗標 |

### 2. 根因分析與韌體修正策略

在實務驗證中，常見的三大技術痛點與對應解法包括：

- **只看 DPRX 忽略每跳狀態**：若只讀 0x202，會得到「最後一跳成功」的假象，導致第一跳未收斂時重試參數不斷錯誤。解法是實作逐跳輪詢迴圈，任何一跳失敗即以前一跳作為失敗點。
- **中止（Abort）與失敗（Failure）混淆**：主機把 `DP_TRAINING_PATTERN_SET`（0x102）寫成 0 代表中止（待查證）。中止本身不是錯誤，但韌體若未清除本機 DPRX 的 `DP_128B132B_LT_FAILED`（0x204 bit4）並將每跳等化器打回 IDLE，下一次訓練就會直接被拒絕。解法是分離 `LT_STATE_ABORTED` 與 `LT_STATE_FAILED`，中止時僅清狀態、不拉 HPD。
- **PHY 能力上限未做裁決**：主機要求的擺幅若超過 LTTPR TX PHY 能力，韌體必須主動裁決並標記，避免主機 4 秒逾時（待查證）。

以下為顯示器 scaler 韌體處理 DP 2.1 LTTPR 連結訓練與中止清理的核心骨架：

```c
/* =====================================================================
 * DPCD 位址與位元：已查證，出自 Linux kernel include/drm/display/drm_dp.h
 * （公開原始碼）。scaler 內部暫存器與 Scaler_Aux_* 皆為示意，非實際晶片規格。
 * ===================================================================== */
#define DPCD_LINK_BW_SET                        0x100
#define DPCD_LANE_COUNT_SET                     0x101
#define DPCD_TRAINING_PATTERN_SET               0x102
#define DP_TRAINING_PATTERN_DISABLE             0       /* pattern = 0 */
#define DPCD_LANE0_1_STATUS                     0x202
#define DPCD_LANE_ALIGN_STATUS_UPDATED          0x204
#define DPCD_TRAINING_AUX_RD_INTERVAL           0x00e

/* 0x204 位元（已查證） */
#define DP_INTERLANE_ALIGN_DONE                 (1u << 0)
#define DP_128B132B_LT_FAILED                   (1u << 4)

/* LTTPR（已查證） */
#define DPCD_LTTPR_REPEATER_MODE                0xf0003
#define DPCD_LTTPR1_BASE                        0xf0010
#define DP_LTTPR_STRIDE                         0x50
#define DP_LTTPR_MODE_TRANSPARENT               0x55
#define DP_LTTPR_MODE_NON_TRANSPARENT           0xaa

#define LTTPR_LANE0_1_STATUS(hop) (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((hop) - 1) + 0x20)

/* ---------------------------------------------------------------------
 * 示意：scaler 內部鏡射的 DPCD 與 AUX 存取 Macro，非實際晶片規格。
 * --------------------------------------------------------------------- */
extern bool Scaler_Aux_Read(uint32_t dpcd_addr, uint8_t *buf, uint8_t len);  /* 示意 */
extern bool Scaler_Aux_Write(uint32_t dpcd_addr, const uint8_t *buf, uint8_t len); /* 示意 */
extern void Scaler_Local_DpcdUpdate(uint32_t dpcd_addr, uint8_t val);        /* 示意 */
extern void Scaler_Phy_ResetEqualizer(uint8_t hop);                          /* 示意 */
extern void Scaler_Log(const char *fmt, ...);                                /* 示意 */

typedef enum {
    LT_STATE_IDLE = 0,
    LT_STATE_TRAINING,
    LT_STATE_ABORTED,      /* 主機中止：只清狀態，不拉 HPD */
    LT_STATE_FAILED,       /* 本端判定失敗：走降頻 */
} lt_state_t;

typedef enum {
    HOP_RESULT_PENDING = 0,
    HOP_RESULT_CR_DONE,
    HOP_RESULT_EQ_DONE,
    HOP_RESULT_LT_FAILED,
    HOP_RESULT_AUX_ERROR,
} hop_result_t;

typedef struct {
    lt_state_t state;
    uint8_t    hop_count;
    uint8_t    target_pattern;
    uint8_t    abort_count;
    uint32_t   deadline_ms;
    uint32_t   next_poll_ms;
    uint8_t    last_bw;
    uint8_t    last_lane_count;
} lt_ctx_t;

static lt_ctx_t g_lt;

/* 模式切換：依 DP v2.0 §3.6.6.1，先 Transparent 再 Non-Transparent；
 * 失敗回滾 Transparent（kernel drm_dp_lttpr_init() 同順序）。 */
static bool lttpr_enter_non_transparent(void)
{
    uint8_t m = DP_LTTPR_MODE_TRANSPARENT;

    if (!Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1)) return false;
    m = DP_LTTPR_MODE_NON_TRANSPARENT;
    if (!Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1)) {
        m = DP_LTTPR_MODE_TRANSPARENT;
        (void)Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1); /* 回滾 */
        return false;
    }
    return true;
}

/* 中止清理：主機把 0x102 寫 0，清除本機鏡射與每跳 EQ 殘留，不拉 HPD。 */
static void lt_abort_cleanup(const char *why)
{
    uint8_t hop;

    Scaler_Local_DpcdUpdate(DPCD_LANE_ALIGN_STATUS_UPDATED, 0x00);
    for (hop = 1; hop <= g_lt.hop_count; hop++)
        Scaler_Phy_ResetEqualizer(hop);          /* 示意 API */

    g_lt.abort_count++;
    Scaler_Log("DP LT abort (%s): pattern=%u aborts=%u",
               why, g_lt.target_pattern, g_lt.abort_count);
    g_lt.state = LT_STATE_ABORTED;
}
```

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

在某次 4K 240Hz 顯示器專案的 DVT 階段，研發團隊導入了內建 Re-timer 的主機板設計，並同時送測 VESA DP 2.1 預測試與內部 Interop Matrix。測試過程中爆發了三個典型問題：

1. **開機隨機黑屏**：搭配 GPU 平台 A 與被動 DP80 線（1 m）時，開機約三成機率黑屏。AUX 記錄顯示主機在 UHBR20 的 `TPS2_CDS` 階段停留約 4 秒後，直接把 `TRAINING_PATTERN_SET`（0x102）寫成 0（disable）並重啟訓練。
2. **切換輸入源後無法復畫**：客訴模擬顯示「切換輸入源再切回來，螢幕黑畫面，必須拔插 DP 線」。現場 log 指出 `LANE_ALIGN_STATUS_UPDATED`（0x204）的 bit4（`DP_128B132B_LT_FAILED`）在第二次進入訓練時一直是 1，主機讀到後直接放棄。
3. **認證預測試逐跳狀態不一致**：實驗室讀取 LTTPR1 的 `LANE0_1_STATUS_PHY_REPEATER1`（0xF0030）發現該跳的通道等化從未回報完成，但 DPRX 端卻回報 symbol locked，導致韌體重試時永遠調錯對象。

根因在於韌體架構只盯著 DPRX，未將主機的「中止」視為正常控制流程去清除各跳狀態。經引入上述逐跳狀態機與 ABORTED/FAILED 分離機制後，開機成功率回升至 100%，切換輸入源也不再需要拔插線材。

## 新人避坑指南

1. **落實逐跳狀態 Dump**：bring-up 第一週就要把每跳 pattern、LANE0_1、ALIGN 等暫存器做成 debug 指令，否則 LTTPR 問題完全無法定位。
2. **區分中止與失敗**：`LT_STATE_ABORTED` 只清狀態、記 log；`LT_STATE_FAILED` 才進入降頻階梯。
3. **切勿輕易拉 HPD**：中止是正常流程，拉 HPD 等於把主機的重試放大成重新列舉，現場會變成拔插才能恢復。
4. **注意 one-hot 解碼陷阱**：`DP_PHY_REPEATER_CNT`（0xF0002）是 one-hot 型樣，不可當成線性數量直讀（應使用 kernel `hweight8()` 邏輯）[^1][^2]。
5. **動態調整 AUX 輪詢間隔**：不可固定每 100 µs 讀一次，應依 8b/10b（0x00E）與 128b/132b（0x2216、每跳 +0x12）宣告值動態排程。
6. **落實模式切換順序**：依 DP v2.0 §3.6.6.1，先設 Transparent 再設 Non-Transparent，失敗必須回滾[^2]。
7. **嚴格驗證 EDID 與 DPCD 宣告一致性**：避免 sink 能力與中繼器宣告互相衝突。
8. **建立完善的 Interop Matrix**：涵蓋多家 GPU 平台與被動/主動 DP80 纜線的極端壓力測試。
9. **追蹤認證規範與 Errata**：隨時對照 VESA CTS 與最新 Errata，確保 FW 行為合規。
10. **綁定中繼器與 Scaler 韌體版本**：避免 per-hop 行為與主機預期不一致。

## 思考題

> 為什麼 DPCD 0xF0002（`DP_PHY_REPEATER_CNT`）要採用 one-hot 編碼（例如 0x01 代表 1 顆、0x02 代表 2 顆、0x04 代表 4 顆）而不是直觀的數值（1, 2, 3...）？這對韌體解析暫存器有什麼實質好處？（待查證）

## 常見問題

### Q1：為什麼主機在連結訓練中途會突然把 TRAINING_PATTERN_SET 寫 0（Abort）？
**A**：當主機發現在預期時間內（例如 4 秒或特定 symbol clock 週期）無法完成通道收斂，或者使用者拔插線材、切換電源模式時，主機端協定堆疊會主動中止當前訓練，釋放頻寬或重新協調 Link Rate。這是正常控制流，韌體不應將其視為硬體錯誤去拉 HPD。

### Q2：DP_128B132B_LT_FAILED 為什麼會導致切換輸入源後永久黑屏？
**A**：該位元由接收端內部維護且為主機唯讀。若韌體在主機中止或切換來源時短暫留存了這個旗標，主機在下一次進入訓練時只要讀到該位元為 1，就會直接判定失敗放棄訓練，形成死結。

### Q3：LTTPR 處於透明模式（Transparent Mode）與非透明模式（Non-Transparent Mode）有何差別？
**A**：在透明模式下，LTTPR 對主機透明，主機直接與 DPRX 溝通，中繼器僅做訊號放大；在非透明模式下，主機將中繼器視為獨立的實體跳數（Hops）逐一進行訓練與等化控制，適合長距離或多段高頻傳輸。

## 參考資料

1. Linux kernel `include/drm/display/drm_dp.h`（LTTPR 區塊 0xF0000–0xF02FF、`__DP_LTTPR1_BASE`、每跳暫存器與 DPCD 欄位定義）：https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h
2. Linux kernel `drivers/gpu/drm/display/drm_dp_helper.c`（`drm_dp_lttpr_count()` one-hot 解碼、`drm_dp_lttpr_init()` 模式切換與 DP v2.0 §3.6.6.1 引用）：https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c
3. VESA 新聞稿「VESA Releases DisplayPort 2.1 Specification」（2022-10-17：DP40/DP80 規範與傳輸頻寬說明）：https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
