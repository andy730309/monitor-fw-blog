---
title: "DP 2.1 LTTPR PHY 適應失敗與連結訓練中止：逐跳狀態、中止清理、請求裁決一次講清"
date: 2026-11-25
tags: [DP 2.1, LTTPR, UHBR, Link Training, PHY Adaptation, Abort Handling]
level: advanced
prerequisites: ["DisplayPort link training 流程（8b/10b CR/EQ 與 128b/132b）與常見失敗模式", "LTTPR/UHBR20 failure recovery state machine design for DP 2.1"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-25
---

## 前置知識

DisplayPort 2.1 引入 UHBR（10/13.5/20 Gbps/lane）與 128b/132b 編碼，為了讓長線材、塢站、轉接器也能跑滿速，規格定義了 **LTTPR（Link Training Tunable PHY Repeater）**。簡單說，LTTPR 是一顆可被連結訓練控制的 PHY 中繼器，它坐在來源端與接收端（DPRX）之間，每一跳都有自己的等化器、自己的 DPCD 狀態區、自己的能力宣告。

一條有 LTTPR 的連結，拓樸長這樣：

```
Source → [LTTPR1] → [LTTPR2] → … → DPRX (scaler)
```

每一跳都要獨立完成 **Clock Recovery (CR)** 與 **Channel Equalization (EQ)**，最後才能互通。DPRX 只負責最後一跳；前面每一跳的狀態、能力、請求，都在各自的 DPCD 區塊（基址 0xF0010、間距 0x50）。若韌體只盯 DPRX 的 0x202–0x207，前面幾跳 EQ 沒收斂卻誤判成功，來源端就會在 TPS2_CDS 階段停約 4 秒、把 `TRAINING_PATTERN_SET`（0x102）寫 0 中止訓練，畫面黑屏。

本篇拆解三個在 DVT 與認證預測試常見、卻常被混淆的痛點：

1. **只看 DPRX，沒逐跳狀態** — 失敗點定位不到，重試永遠調錯地方
2. **把「中止」當「失敗」** — LT_FAILED 殘留、等化器帶舊係數進新訓練，形成「切輸入源必須拔插」的死結
3. **請求照單全收，不裁決能力上限** — swing/pre-emphasis 超過 LTTPR TX PHY 能力，CR 永遠不 done，等來源端 4 秒逾時

（情境模擬（依公開規格推演），非真實客戶或產品事件。）

---

## 技術核心

### DPCD 逐跳狀態地圖（已查證，出自 Linux kernel `include/drm/display/drm_dp.h`）

| 區塊 | 基址 | 間距 | 關鍵欄位（相對位移） | 說明 |
|------|------|------|---------------------|------|
| LTTPR 共用 | 0xF0000 | — | 0x00 REV、0x01 MAX_LINK_RATE、0x02 REPEATER_CNT（one-hot）、0x03 MODE、0x08 EQ_DONE | 所有跳共用 |
| LTTPR 第 1 跳 | 0xF0010 | 0x50 | +0x00 PATTERN_SET、+0x01–0x04 LANE_SET、+0x10 AUX_RD_INTERVAL（8b/10b）、+0x11 TX_CAP（bit0 VSWING3、bit1 PREEMPH3）、+0x12 AUX_RD_INTERVAL_128、+0x20 LANE0_1_STATUS、+0x22 ALIGN_STATUS_UPDATED、+0x23–0x24 ADJUST_REQUEST、+0x25–0x2B SYMBOL_ERROR_COUNT | 每跳獨立 |
| LTTPR 第 N 跳 | 0xF0010 + (N-1)×0x50 | 0x50 | 同上 | 以此類推 |
| DPRX（最後一跳） | 0x0202 | — | 0x202 LANE0_1_STATUS、0x204 ALIGN_STATUS_UPDATED、0x206–0x207 ADJUST_REQUEST | 僅最後一跳 |

> **提示**：`DP_PHY_REPEATER_CNT`（0xF0002）是 **one-hot** 型樣，不是線性數量。0x08 → 1 顆、0x04 → 2 顆、0x02 → 4 顆、0x01 → 8 顆、0x00 → 無、0xFF → 錯誤（kernel 回 -ERANGE）。切勿直讀當數量。（待查證：前後敘述不一致）。

### 連結訓練階段與輪詢時序（公開實作值，非規格條文）

```mermaid
%% 圖：DP 2.1 128b/132b 連結訓練階段與逐跳輪詢
flowchart TD
    A[Source 寫 0x100/0x101/0x108] --> B[Source 寫 0x102 = TPS1]
    B --> C[CR 階段：各跳收斂 voltage swing/pre-emphasis]
    C --> D{各跳 CR_DONE?}
    D -- 否 --> C
    D -- 是 --> E[Source 寫 0x102 = TPS2_EQ]
    E --> F[EQ 階段：各跳收斂 FFE preset]
    F --> G{各跳 EQ_DONE + SYMBOL_LOCKED?}
    G -- 否 --> F
    G -- 是 --> H[Source 寫 0x102 = TPS2_CDS]
    H --> I[CDS 階段：128b/132b 碼字對齊]
    I --> J{DPRX 0x204 bit2/bit3?}
    J -- 否 --> I
    J -- 是 --> K[正常傳輸]
    
    style C fill:#fff3cd
    style F fill:#fff3cd
    style I fill:#d1ecf1
```

**輪詢間隔（關鍵，別寫死）：**

| 階段 | 8b/10b | 128b/132b | 來源 |
|------|--------|-----------|------|
| DPRX CR 等待 | rev ≥ 1.4 固定 100 µs；否則 interval×4 ms | 固定 100 µs | kernel `__read_delay()` |
| DPRX EQ 等待 | interval 0 → 400 µs；否則 interval×4 ms | 0x2216 查表 400 µs～64 ms | 同上 |
| LTTPR CR 等待 | 100–200 µs | 同左 | `drm_dp_lttpr_link_train_clock_recovery_delay()` |
| LTTPR EQ 等待 | 讀該跳 +0x10 | 讀該跳 +0x12 | `drm_dp_lttpr_link_train_channel_eq_delay()` |

LTTPR 每跳宣告自己的間隔（+0x10 8b/10b、+0x12 128b/132b），kernel 對 LTTPR CR 固定等 100–200 µs，EQ 才讀該跳的 PHY cap。韌體若固定 100 µs 輪詢四跳，AUX 交易量暴增，遇到 DEFER/NACK 重試就吃掉訓練預算。

### 根因 1：只看 DPRX，沒逐跳狀態

DPRX 的 `LANE0_1_STATUS`（0x202）只代表**最後一跳**。前面每一跳的 `LANE0_1_STATUS_PHY_REPEATER`（+0x20）與 `ALIGN_STATUS_UPDATED_PHY_REPEATER`（+0x22）才是該跳的真實進度。

常見錯誤：DPRX 已回報 `SYMBOL_LOCKED`（bit2），但第一跳的 `CHANNEL_EQ_DONE`（bit1）從未置位。韌體以為訓練完成，不再調整 swing/pre-emphasis，來源端在 TPS2_CDS 等 4 秒後中止。

**正確輪詢邏輯：**

```c
/* 逐跳檢查：任何一跳未完成，就以前面那一跳為失敗點 */
for (hop = 1; hop <= hop_count; hop++) {
    r = lttpr_hop_poll(hop, &align);
    if (r == HOP_RESULT_LT_FAILED || r == HOP_RESULT_AUX_ERROR) {
        worst = r;
        break;  /* 這一跳掛了，後面不用看 */
    }
    if (r != HOP_RESULT_EQ_DONE) { worst = r; break; }
}
/* 最後一跳（DPRX）以本機狀態為準 */
if (worst == HOP_RESULT_EQ_DONE) {
    if (Scaler_Aux_Read(DPCD_LANE0_1_STATUS, s, 1) && (s[0] & 0x77) == 0x77)
        worst = HOP_RESULT_EQ_DONE;
    else
        worst = HOP_RESULT_PENDING;
}
```

### 根因 2：把「中止」當「失敗」，狀態沒歸零

來源端中止訓練的可觀測行為（依 AUX 觀察推論，各平台行為待儀器實測）：

1. 把 `TRAINING_PATTERN_SET`（0x102）寫成 0（`DP_TRAINING_PATTERN_DISABLE`）
2. 或改寫 `LINK_BW_SET`（0x100）／`LANE_COUNT_SET`（0x101）後重啟

中止本身不是錯誤，是正常流程（換解析度、切輸入源、熱插拔都會觸發）。但韌體若在 0x102 被寫 0 時仍停留在 TRAINING 狀態，會發生兩件事：

- **DPRX 的 `DP_128B132B_LT_FAILED`（0x204 bit4）沒被清**。這個位元由接收端內部維護、來源端唯讀；下一次訓練開始時若還是 1，來源端讀一次就判定失敗，直接放棄。這就是「切輸入源後需拔插」的直接原因。
- **每跳等化器狀態機沒被打回 IDLE**，重進訓練時帶著上一輪的 EQ 係數與 lane 對映，第一跳還沒重新收斂就先回報 symbol lock。

**中止清理（不拉 HPD，中止是正常流程）：**

```c
static void lt_abort_cleanup(const char *why)
{
    /* 1) 本機 DPRX 的 EQ/CDS 完成旗標歸零；位元由 sink 內部維護，非 AUX 寫入 */
    Scaler_Local_DpcdUpdate(DPCD_LANE_ALIGN_STATUS_UPDATED, 0x00);
    
    /* 2) 每跳等化器打回 IDLE，避免把上一輪的 EQ 係數帶進新訓練 */
    for (hop = 1; hop <= g_lt.hop_count; hop++)
        Scaler_Phy_ResetEqualizer(hop);  /* 示意 API */

    g_lt.abort_count++;
    Scaler_Log("DP LT abort (%s): pattern=%u aborts=%u",
               why, g_lt.target_pattern, g_lt.abort_count);
    
    /* 中止次數是現場診斷的金礦；不因次數多就拉 HPD */
    g_lt.state = LT_STATE_ABORTED;
}
```

> **注意**：`DP_128B132B_LT_FAILED` 只有接收端能清。若顯示器同時是機內 repeater 的擁有者，該跳的狀態也由韌體維護；務必在「新的訓練 pattern 被寫入」與「0x102 被 disable」兩個時機都清掉。

### 根因 3：請求裁決 — 把來源端要求壓到能力上限

來源端依 `ADJUST_REQUEST`（0x206/0x207）要求 swing/pre-emphasis；128b/132b 下改看每 lane 半個 byte 的 TX FFE preset（`DP_ADJUST_TX_FFE_PRESET_LANE0_MASK = 0xf`）。

若該跳的 `DP_TRANSMITTER_CAPABILITY_PHY_REPEATER`（+0x11）bit0 不支援 VSWING level 3，或 `DP_TRAINING_LANEn_SET` 的 `DP_TRAIN_MAX_SWING_REACHED`（bit2）已置位，韌體卻照單全收，clock recovery 永遠不會 done。

**裁決邏輯：**

```c
static bool lttpr_cap_adjust_request(uint8_t hop, uint8_t *lane_set0)
{
    uint8_t txcap = 0, val = *lane_set0;
    bool at_limit = false;

    if (!Scaler_Aux_Read(LTTPR_TX_CAP(hop), &txcap, 1)) return true;

    /* VSWING level 3 超過能力：壓回 level 2 並置 MAX_SWING_REACHED */
    if (((val & DP_TRAIN_VOLTAGE_SWING_MASK) == DP_TRAIN_VOLTAGE_SWING_MASK) ||
        !(txcap & DP_TX_CAP_VSWING3)) {
        if ((val & DP_TRAIN_VOLTAGE_SWING_MASK) == DP_TRAIN_VOLTAGE_SWING_MASK) {
            val = (val & ~DP_TRAIN_VOLTAGE_SWING_MASK) |
                  DP_TRAIN_MAX_SWING_REACHED | 0x2;
            at_limit = true;
        }
    }
    /* pre-emphasis level 3 超過能力：壓回 level 2 並置 MAX_PREEMPH_REACHED */
    if (!(txcap & DP_TX_CAP_PREEMPH3) &&
        (((val & DP_TRAIN_PRE_EMPHASIS_MASK) >> 3) == 3)) {
        val = (val & ~DP_TRAIN_PRE_EMPHASIS_MASK) |
              DP_TRAIN_MAX_PRE_EMPHASIS_REACHED | (2u << 3);
        at_limit = true;
    }
    *lane_set0 = val;
    return at_limit;  /* 告訴上層：已達能力上限 */
}
```

上層收到 `at_limit == true` 且仍在 CR 階段、且超過訓練預算（deadline），即提早進入降頻階梯（UHBR20 → UHBR13.5 → UHBR10 → HBR3），而不是等來源端 4 秒逾時。

### 根因 4：AUX 輪詢間隔動態排程

```c
/* 依公開實作值排下一次輪詢（簡化為 8b/10b；UHBR 走 0x2216 查表） */
uint8_t rd = 0;
if (Scaler_Aux_Read(DPCD_TRAINING_AUX_RD_INTERVAL, &rd, 1)) {
    rd &= 0x7f;
    g_lt.next_poll_ms = now + ((rd == 0) ? 1 : (rd * 4));
} else {
    g_lt.next_poll_ms = now + 1;
}
```

128b/132b 時改讀 `DP_128B132B_TRAINING_AUX_RD_INTERVAL`（0x2216），值 0x00=400µs、0x01=4ms、0x02=8ms…0x06=64ms，bit7 為 1ms 單位旗標（kernel 以 `(val+1) × unit` 換算）。（待查證：前後敘述不一致）。LTTPR 各跳的 CE 間隔讀各自的 +0x12。**逐跳輪詢要落在同一輪 AUX 交易排程裡，並照各跳宣告的間隔做，不要用單一固定值。**

### 根因 5：中止時 per-hop pattern 殘留與模式回滾

模式切換依 DP v2.0 §3.6.6.1：先明確設 Transparent（0xF0003 = 0x55），再設 Non-Transparent（0xAA）；設 Non-Transparent 失敗要回滾 Transparent（kernel `drm_dp_lttpr_init()` 同順序）。

若在 Non-Transparent 訓練中途被中止，來源端可能只把 DPRX 的 0x102 寫 0、而沒有清每一跳的 `TRAINING_PATTERN_SET_PHY_REPEATER`。下一輪進來時 per-hop pattern 仍是舊值；顯示器若內建 repeater 且自身就是被寫入的一方，韌體必須自己在中止後把該跳打回 idle。

```c
static bool lttpr_enter_non_transparent(void)
{
    uint8_t m = DP_LTTPR_MODE_TRANSPARENT;
    if (!Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1)) return false;
    m = DP_LTTPR_MODE_NON_TRANSPARENT;
    if (!Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1)) {
        m = DP_LTTPR_MODE_TRANSPARENT;
        (void)Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1);  /* 回滾 */
        return false;
    }
    return true;
}
```

---

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 4K 240 Hz 機種在 DVT 階段導入內建 re-timer，該 re-timer 以 LTTPR 身分出現在連結上，整條連結變成「來源端 → LTTPR1（機內）→ DPRX」三段。專案同時送 VESA DP 2.1 認證預測試與內部 interop matrix。

**症狀 1**：搭配 GPU 平台 A 與被動 DP80 線（1 m）時，開機約三成機率黑屏；換平台 B 正常。AUX 記錄顯示來源端在 UHBR20 的 TPS2_CDS 階段停留約 4 秒後，直接把 `TRAINING_PATTERN_SET`（0x102）寫成 0，然後重新開始連結訓練；重插線可恢復。

**症狀 2**：客訴「切換輸入源再切回來，螢幕黑畫面，要拔插 DP 線」。現場 log 顯示 `LANE_ALIGN_STATUS_UPDATED`（0x204）的 bit4（`DP_128B132B_LT_FAILED`）在第二次進入訓練時一直是 1，來源端讀到就立刻放棄，形成「黑屏→重試→再失敗」迴圈。

**症狀 3**：認證預測試中，LTTPR device test 要求逐一驗證每一跳的訓練狀態；實驗室讀 per-hop 狀態（LTTPR1 的 `LANE0_1_STATUS_PHY_REPEATER1`，0xF0030）發現 LTTPR1 這一跳的 channel equalization 從未回報完成，但 DPRX 端卻已回報 symbol locked。說明：失敗發生在第一跳，而韌體只盯 DPRX 的狀態，重試時永遠調錯地方。

**根因串聯**：
- 只看 DPRX 0x202 → 以為成功 → 不調整第一跳 swing/pre-emphasis
- 第一跳 EQ 永遠不 done → 來源端 4 秒逾時中止（寫 0x102=0）
- 中止時未清 LT_FAILED、未打回等化器 IDLE → 下一輪一開始 LT_FAILED=1 → 來源端直接放棄
- 請求裁決缺失 → 第一跳 VSWING3 超過能力 → CR 永遠不 done → 惡性循環

---

## 新人避坑指南

### 看懂關鍵暫存器與訊號線

| 觀測點 | DPCD 位址 | 關鍵位元 | 何時讀 | 正常值 |
|--------|-----------|----------|--------|--------|
| LTTPR 數量 | 0xF0002 | one-hot 解碼 | HPD assert 後、訓練前 | 0x08=1顆、0x04=2顆（待查證：前後敘述不一致） |
| 第 1 跳 TX 能力 | 0xF0021 | bit0=VSWING3、bit1=PREEMPH3 | 訓練前、裁決時 | 依硬體規格 |
| 第 1 跳 LANE0_1 狀態 | 0xF0030 | bit0=CR_DONE、bit1=EQ_DONE、bit2=SYMBOL_LOCKED | CR/EQ 階段輪詢 | 0x77=四 lane 全部 CR+EQ+SYMBOL（待查證：前後敘述不一致） |
| 第 1 跳 ALIGN 狀態 | 0xF0032 | bit0=interlane、bit2=EQ align、bit3=CDS align、bit4=LT_FAILED | EQ/CDS 階段輪詢 | bit4=0、其餘視階段 |
| DPRX ALIGN 狀態 | 0x0204 | 同上 | 最後一跳 | 同上 |
| 128b/132b AUX 間隔 | 0x2216 | 0x00–0x06、bit7=1ms旗標 | CE 階段前 | 查表換算 |
| LTTPR 第 1 跳 AUX 間隔 | 0xF0022 | 同上 | CE 階段前 | 查表換算 |

### 未來寫 Code 或驗證如何避免重蹈覆轍

1. **Bring-up 第一週就把「逐跳狀態 dump」做成 debug 指令** — 每跳 pattern、LANE0_1、ALIGN、ADJUST_REQUEST、symbol error count，沒有這個，LTTPR 問題只能猜。
2. **連結訓練 log 必須同時記錄 0x100/0x101/0x102/0x108 的每次變化與時間戳** — 才能區分「中止」與「失敗」。
3. **驗證 one-hot 解碼**：0x08→1、0x04→2、0x02→4、0x01→8、0x00→無、0xFF→錯誤、0x0C→錯誤。（待查證：前後敘述不一致）。
4. **在 0x102 寫 0 後量測本機進入 IDLE 的時間**，確認下一次 pattern 進來時 EQ 狀態已歸零（看 per-hop ALIGN 的 EQ/CDS 旗標不再殘留）。
5. **VSWING3/pre-emphasis3 能力表要建檔**：每顆 LTTPR 的 0xF0021 值寫進 factory log，量產換料時可直接比對。
6. **128b/132b 的 CE 輪詢間隔從 0x2216（DPRX）與 0xF0022（每跳）讀，不要寫死**；DP 2.0 errata 的 1ms/2ms 單位旗標（bit7）要一起解。
7. **Interop matrix 至少涵蓋**：平台 A/B/C × 被動 1m/主動 2m DP80 線 × 冷開機/熱插拔/輸入源來回切換 50 次。
8. **認證預測試要跑 LTTPR device tests 與 link training 相關項**；量測用 AUX analyzer，不要只看畫面。
9. **中止次數列入 DVT 期間的每日統計**；某平台特別高就是纜線或等化設定的訊號，不要當成偶發。
10. **機內 repeater 的韌體版本要與 scaler 韌體綁定釋出**，避免 per-hop 行為與 DPCD 宣告不一致（專案管理層面的風險）。

---

## 思考題

> 來源端在中止連結訓練時，是否會一併把每一跳的 `TRAINING_PATTERN_SET_PHY_REPEATER`（+0x00）寫成 0？若不會，顯示器端韌體應在什麼時機、用什麼方式把它們歸零？請查閱 DP 2.1b 規格對應章節與 Linux kernel `drm_dp_lttpr_init()` 的實作說明。

<details>
<summary>參考方向（非標準答案）</summary>

DP 2.1b 規格未公開全文，需 VESA 會員查閱。Linux kernel `drm_dp_lttpr_init()` 在進入 Non-Transparent 模式前會先設 Transparent，失敗回滾；但在中止處理上，kernel 主要針對 DPRX 端。實務上觀察到不同 GPU 平台行為不一：平台 A 只寫 DPRX 0x102=0，平台 B 會逐跳清 pattern。建議顯示器端在 `lt_abort_cleanup()` 中，對每一跳執行 `Scaler_Aux_Write(LTTPR_PATTERN(hop), 0, 1)`，並在進入新訓練前（偵測到新 pattern 寫入）再次確認歸零。這屬「待查證」，需用 AUX analyzer 實測各平台行為。
</details>

---

## 常見問題

### Q1: 為什麼不直接在中止時拉 HPD？
**A**：中止是正常流程（換解析度、切輸入源、熱插拔都會觸發）。拉 HPD 等於把來源端的重試放大成重新列舉：來源端會重讀 EDID、重跑完整 link training、重做 HDCP 認證，現場會變成「拔插才能恢復」。HPD 只在「降頻到底仍失敗」或「AUX 連續無回應達門檻」時才拉，且走 long pulse（≥2ms）（待查證）。

### Q2: `DP_128B132B_LT_FAILED`（0x204 bit4）是誰設、誰清？
**A**：由接收端（sink）內部硬體/微碼維護、來源端唯讀。sink 內部在偵測到訓練失敗條件時置 1；在新的訓練 pattern 被寫入（0x102 非 0）或 0x102 被寫 0 時，由 sink 內部邏輯清 0。顯示器韌體若同時擁有機內 repeater，該跳的對應位元也由韌體維護，必須在上述兩個時機主動清除。

### Q3: 為什麼要分 `LT_STATE_ABORTED` 和 `LT_STATE_FAILED`？
**A**：`ABORTED` = 來源端主動中止（寫 0x102=0 或改 0x100/0x101），可重入，只清狀態、記 log、等下一個 pattern；`FAILED` = 本端判定失敗（LT_FAILED=1、或能力到頂仍不收斂、或逾時），才進入降頻階梯。混在一起會導致「中止也降頻」或「失敗不降頻」。

### Q4: LTTPR 的 `REPEATER_CNT`（0xF0002）為什麼是 one-hot？
**A**：這是 DP 規格定義的編碼方式。kernel `drm_dp_lttpr_count()` 用 `hweight8()` 計算位元數：1 個位元 → `8 - ilog2(count)`；8 個位元全設 → -ERANGE；其他多位元 → -EINVAL。直讀當數量（0x08 當 8 顆）在 1 顆與 2 顆時就會顛倒。（待查證：前後敘述不一致）。

### Q5: 128b/132b 下 `ADJUST_REQUEST` 怎麼看？
**A**：DP 2.0 起，`ADJUST_REQUEST_LANE0_1`（0x206）每 lane 佔半個 byte（4 bits），即 TX FFE preset（0–15）。kernel 定義 `DP_ADJUST_TX_FFE_PRESET_LANE0_MASK = 0xf`。不再是 8b/10b 的 swing（2 bits）+ pre-emphasis（2 bits）。讀取時要依 128b/132b 格式解析。

---

## 參考資料

[^1]: Linux kernel `include/drm/display/drm_dp.h` — LTTPR 區塊 0xF0000–0xF02FF、`__DP_LTTPR1_BASE = 0xf0010`、`__DP_LTTPR2_BASE = 0xf0060`、`DP_LTTPR_REG()`、每跳 +0x00 pattern／+0x01–0x04 lane set／+0x10 AUX RD interval／+0x11 TX capability（bit0 VSWING3、bit1 PREEMPH3）／+0x12 128b132b interval／+0x20 LANE0_1 status／+0x22 ALIGN status／+0x23–0x24 ADJUST_REQUEST、`DP_LTTPR_COMMON_CAP_SIZE = 8`、`DP_LTTPR_PHY_CAP_SIZE = 3`、`DP_PHY_REPEATER_EQ_DONE 0xf0008`、0x100 LINK_BW_SET 值、0x102 pattern 值與 mask、0x103–0x106 位元、0x204 的 LT_FAILED bit4、0x206 的 TX FFE preset 欄位、`DP_128B132B_TRAINING_AUX_RD_INTERVAL 0x2216` 與其 400 µs～64 ms 編碼。https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h

[^2]: Linux kernel `drivers/gpu/drm/display/drm_dp_helper.c` — `drm_dp_lttpr_count()` 的 `hweight8()` one-hot 解碼與 -ERANGE/-EINVAL；`drm_dp_lttpr_init()` 先 Transparent 再 Non-Transparent、失敗回滾，註解引用 DP v2.0 §3.6.6.1；`drm_dp_lttpr_voltage_swing_level_3_supported()`/`pre-emphasis` 版本；`drm_dp_128b132b_link_training_failed()`；`__read_delay()`/`drm_dp_lttpr_link_train_clock_recovery_delay()` 的等待時間實作；`drm_dp_128b132b_read_aux_rd_interval()` 的 `(val+1) × unit` 換算。https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c

[^3]: VESA 新聞稿「VESA Releases DisplayPort 2.1 Specification」（2022-10-17）— DP40 纜線 UHBR10 10 Gbps/lane、四通道 40 Gbps；DP80 纜線 UHBR20 20 Gbps/lane、四通道 80 Gbps；DP40 超過 2 m、DP80 超過 1 m；DSC 可減超過 67% 傳輸頻寬、Panel Replay 減超過 99%。https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/

[^4]: Linux kernel `drm_dp_dpcd_read_phy_link_status()` 文件 — LTTPR PHY 狀態讀取後轉成與 DPRX 相同 layout，來源同第 2 項檔案。

[^5]: 先前回合已驗證、本回合未重新解析的補充資料（PDF 抓取僅回傳二進位，故不新增引用內容）：Unigraf「Brief Introduction to DisplayPort LTTPRs」、VESA SF Workshop May 2025 簡報、VESA Taipei Workshop Oct 2025 簡報；詳見 `notes/2026-11-18-advanced-lttpr-uhbr20-failure-recovery-state-machine-dp21.md` 的來源段。

> 誠信聲明：情境為「情境模擬（依公開規格推演）」，非真實客戶、機種或認證失敗事件；文中「平台 A／B／C」為匿名化描述。DPCD 位址與位元若標「已查證」者出自 Linux kernel 公開原始碼；scaler 內部暫存器（0x3A00 系列）與 `Scaler_Aux_*`、`Scaler_Phy_ResetEqualizer()` 等 Macro 皆為示意，非 RTD／Novatek／MStar 等具名晶片真實規格。等待時間表為 Linux 核心實作值，不是規格條文；DP 2.1 全文與 CTS 需 VESA 會員或 NDA，請對照手上文件。
