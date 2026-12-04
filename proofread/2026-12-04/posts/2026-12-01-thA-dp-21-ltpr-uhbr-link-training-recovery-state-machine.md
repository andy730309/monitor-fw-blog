---
title: "LTTPR 狀態機與 DP 2.1 UHBR link training 失敗回復：從根因到韌體修正"
date: 2026-12-01
tags: [EDID, HPD, LTTPR, DP2.1, UHBR]
level: advanced
prerequisites: ["C14 DP AUX channel EDID read timing error and EDID parse offset handling", "C15 Advanced: HPD short pulse debounce and state machine for noise-robust detection"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-12-01
---
## 前置知識
顯示器的連結訓練（Link Training）是來源（Source）與接收器（Sink）之間為建立穩定訊號通道而進行的握手協定。在 DP 2.1 with UHBR 下，訊號完整度要求極高，因為 128b/132b 編碼只開銷 3%，而 8b/10b 的 20% 預留幅大得多，任何訊號劣化都會直接導致 link training 失敗。LTTPR（Linear Time-Phase Equalizer，線性時間-相位均衡器）是 DP 2.1 專屬的新功能，它能動態補償纜線上的訊號相位差異與頻率響應不平坦，讓 UHBR 連結得以穩定啟動（待查證）。若 LTTPR 狀態機未正確啟動，或發現時序錯誤，來源會誤判 sink 未就緒，導致降速至 HBR3 或完全黑畫面。

## 技術核心
LTTPR 狀態機的正確運作依賴三個關鍵環節：發現時序、能力宣告、以及 EQ 完成後的 PHY 適配。下面分別說明常見的錯誤點與韌體修正方案。

### 1. LTTPR 發現時序錯誤
**問題**：Sink FW 在 HPD 脈衝結束前過早回應 AUX 讀取，或 HPD debounce 時間不足導致誤觸發。
**分析**：VESA DP 2.1 規格規定 sink 在 HPD 後應先回報 DPCD 0x00000h（sink capability count），來源讀取後才進入 sink capabilities（0x0100h~）與 LTTPR 發現（待查證）。若 sink FW 在 HPD debounce 結束前過早回應 AUX 讀取，來源會誤判 sink 未就緒，導致 link training 中斷。
**修正**：
```c
/* 示意地址，非實際晶片規格 */
#define SCALER_DP_LTTPR_STATE_REG      0x1F40  /* LTTPR 狀態機目前狀態 */
#define SCALER_DP_AUX_RETRY_BUDGET     0x1F50  /* AUX DEFER/NACK 重試上限 */

/* 公開規格定義：DDC/CI 位址 0x37（7-bit），EDID DDC 位址 0x50 */
/* 來源：VESA DDC/CI 1.1，Linux kernel include/drm/drm_edid.h (DDC_ADDR 0x50) */
#define DDC_CI_ADDR_7BIT   0x37   /* 已查證：MCCS/DDC/CI 7-bit 位址 */
#define EDID_DDC_ADDR      0x50   /* 已查證：EDID E-DDC 位址 */

/* LTTPR 狀態機狀態定義 */
typedef enum {
    LTTPR_STATE_IDLE            = 0x00,
    LTTPR_STATE_DISCOVERY       = 0x01,   /* HPD → 讀 DPCD 0x00000h count → 0x0100h sink caps（待查證） */
    LTTPR_STATE_CLOCK_RECOVERY  = 0x02,   /* CR 階段 */
    LTTPR_STATE_CHANNEL_EQ      = 0x03,   /* EQ / LANE_EQ 階段（128b/132b） */
    LTTPR_STATE_PHY_ADAPTATION  = 0x04,   /* LTTPR PHY 適配 */
    LTTPR_STATE_LINK_OK         = 0x05,
    LTTPR_STATE_TRAINING_FAIL   = 0x06,
    LTTPR_STATE_FALLBACK        = 0x07,   /* 降速回 HBR3/HBR2 */
} lttpr_state_t;

bool dptx_lttpr_discovery_sequence(void)
{
    uint8_t count_buf[3] = {0};
    uint8_t sink_cap_buf[4] = {0};
    int retry;

    /* 步驟 1：等待 HPD 穩定（debounce 已在 ISR 中處理） */
    if (!dptx_hpd_is_stable()) {
        return false;
    }

    /* 步驟 2：讀 DPCD offset 0x00000h，取得 sink device count（待查證） */
    for (retry = 0; retry < AUX_RETRY_MAX; retry++) {
        if (dptx_aux_read(0x00000, count_buf, 3) == AUX_OK) {
            break;
        }
        dptx_delay_us(AUX_DEFER_DELAY_US);  /* DEFER/NACK 後重試 */
    }
    if (retry >= AUX_RETRY_MAX) {
        return false;  /* AUX 匯流排異常，上報錯誤 */
    }

    /* 步驟 3：讀 DPCD offset 0x0100h，取得 sink capabilities（待查證） */
    for (retry = 0; retry < AUX_RETRY_MAX; retry++) {
        if (dptx_aux_read(0x0100, sink_cap_buf, 4) == AUX_OK) {
            break;
        }
        dptx_delay_us(AUX_DEFER_DELAY_US);
    }
    if (retry >= AUX_RETRY_MAX) {
        return false;
    }

    /* 步驟 4：檢查 LTTPR 能力位（DPCD LTTPR capability） */
    if (!(sink_cap_buf[0] & 0x01)) {  /* 示意位定義，非實際規格 */
        /* 不支援 LTTPR，退回標準 link training 流程 */
        return dptx_standard_link_training();
    }

    /* 步驟 5：進入 LTTPR 狀態機 */
    dptx_lttpr_state_set(LTTPR_STATE_DISCOVERY);
    return true;
}
```

### 2. AUX DEFER/NACK 重試預算不足
**問題**：AUX 匯流排上的 DEFER/NACK 重試預算設得過低（例如僅 3 次），在訊號雜訊環境下容易過早放棄，導致 EDID 讀取錯位或 DPCD capability 讀取失敗。
**分析**：DP AUX channel 在讀寫 EDID 或 DPCD 時，sink 可回應 DEFER（忙碌）或 NACK。若 FW 的重試預算設得過低，在訊號雜訊環境下容易過早放棄，導致 EDID 讀取錯位或 DPCD capability 讀取失敗，進而影響 link training 參數協商。
**修正**：將 AUX DEFER/NACK 重試預算從業界慣例的 3 次提升至 8 次以上，並在 DEFER 後給予足夠的等待時間（例如 500 us），確保匯流排有機會恢復就緒（待查證）。

```c
/* AUX DEFER/NACK 重試預算（業界慣例，具體數值需對照 scaler SDK） */
#define AUX_RETRY_MAX          8          /* 示意值，非規格規定，待查證 */
#define AUX_DEFER_DELAY_US     500        /* DEFER 後等待時間（微秒），示意值 */
```

### 3. HPD 短脈衝與 debounce 設計不足
**問題**：HPD short pulse（IRQ_HPD）表示 sink 事件通知，long pulse 表示連接/斷連。若 HPD debounce 時間過短，線纜雜訊會被誤判為 HPD 事件，觸發不必要的 link training 重新啟動；debounce 過長則會延遲正確的連接偵測，影響上電時序。
**分析**：HPD short pulse（IRQ_HPD）表示 sink 事件通知，long pulse 表示連接/斷連。若 HPD debounce 時間過短，線纜雜訊會被誤判為 HPD 事件，觸發不必要的 link training 重新啟動；debounce 過長則會延遲正確的連接偵測，影響上電時序。
**修正**：建議 HPD debounce 時間設為 10–20 ms，既能過濾掉大部分的短脈衝雜訊，又不至延遲正確的連接偵測（待查證：前後敘述不一致）。ISR 中應先記錄 debounce 起始時間，再比對經過的時間是否超過閾值。

```c
/* HPD debounce 預設值（業界慣例，待查證） */
#define HPD_DEBOUNCE_DEFAULT_MS 12        /* 12 ms debounce，示意值 */

/* HPD 中斷處理：debounce 與狀態機重設 */
void dptx_hpd_isr(bool hpd_level)
{
    static uint32_t debounce_start_ms = 0;
    static bool hpd_stable = false;

    if (!hpd_stable) {
        /* 進入 debounce 窗口 */
        debounce_start_ms = dptx_get_tick_ms();
        hpd_stable = true;
        dptx_lttpr_state_set(LTTPR_STATE_IDLE);  /* 重設 LTTPR 狀態機 */
        return;
    }

    if (dptx_get_tick_ms() - debounce_start_ms >= HPD_DEBOUNCE_DEFAULT_MS) {
        /* Debounce 結束，確認 HPD 最終電平 */
        if (hpd_level) {
            /* HPD asserted：連接，重新啟動 link training */
            dptx_lttpr_state_machine();
        } else {
            /* HPD de-asserted：斷連，進入 idle */
            dptx_lttpr_state_set(LTTPR_STATE_IDLE);
        }
        hpd_stable = false;
    }
}
```

### 4. EDID/DisplayID 區塊錯位導致能力宣告不正確
**問題**：EDID Block 0 checksum 錯誤，或 DisplayID 2.x 區塊與 EDID 共存時區塊偏移（offset）解析錯誤，來源會取得錯誤的 sink capability（例如最大 link rate、lane 數、DSC 支援），導致 link training 以不支援的速率啟動而失敗。
**分析**：若 EDID Block 0 checksum 錯誤，或 DisplayID 2.x 區塊與 EDID 共存時區塊偏移（offset）解析錯誤，來源會取得錯誤的 sink capability（例如最大 link rate、lane 數、DSC 支援），導致 link training 以不支援的速率啟動而失敗。
**修正**：
- 確認 EDID Block 0 checksum：128 位元組加總 mod 256 應為 0；錯誤時標記為無效，觸發 HPD toggle 迫使 host 重讀。
- 確認 DisplayID 2.x 區塊與 EDID 共存時的區塊偏移解析正確，避免能力宣告錯位。
- 使用 HPD toggle 迫使 host 重讀 EDID/DisplayID，確認能力宣告無誤後再進行 link training。

```c
/* EDID 讀取與 checksum 驗證（透過 I2C-over-AUX 或 DDC/CI）（待查證） */
/* DDC/CI 位址 0x37 已查證（VESA MCCS 1.1，ddcutil 文件；規格名稱待查證）；EDID 位址 0x50 已查證（Linux kernel drm_edid.h） */
/* EDID Block 0 checksum 計算：所有 128 位元組加總應為 0（mod 256） */
bool dptx_edid_validate_and_read(uint8_t *edid_buf, size_t buf_len)
{
    uint8_t checksum = 0;
    size_t i;

    if (buf_len < 128) {
        return false;
    }

    /* 透過 DDC/CI（I2C-over-AUX）讀取 EDID Block 0，位址 0x50 */
    if (dptx_ddc_read(EDID_DDC_ADDR, 0x00, edid_buf, 128) != DDC_OK) {
        return false;
    }

    /* 計算 Block 0 checksum：byte 0~127 加總 mod 256 應為 0 */
    for (i = 0; i < 128; i++) {
        checksum += edid_buf[i];
    }
    if (checksum != 0x00) {
        /* EDID checksum 錯誤：標記為無效，觸發 HPD toggle 迫使 host 重讀 */
        dptx_edid_mark_invalid();
        dptx_hpd_toggle_trigger();  /* 示意：HPD toggle 時序需對照規格 */
        return false;
    }

    return true;
}
```

## 真實血淚案例
情境模擬（依公開規格推演）：某款支援 DP 2.1 UHBR20 的顯示器，在 DVT 階段透過 VESA 授權測試中心送測時，與特定來源裝置（GPU 平台 A）組合時，link training 在 128b/132b 編碼下頻繁失敗，sink 端 LTTPR 狀態機卡在 LANE_EQ 階段，導致黑畫面或降速回 HBR3。客戶回報在冷開機（cold boot）與從睡眠喚醒（sleep/wake）後，HPD 事件發生後 link training 不穩定，約 30% 機率需要重新插拔線纜才能恢復 4K 144Hz。此為情境模擬，非真實客戶案例，不具名任何機種或品牌。

根因分析後發現問題點包括：LTTPR 發現時序未正確執行（HPD 後先讀 count 再讀 caps）、AUX DEFER/NACK 重試預算不足（僅 3 次、易過早放棄）、HPD debounce 時間過短（12 ms、雜訊誤觸發）（待查證：前後敘述不一致）以及 EDID Block 0 checksum 錯位（導致來源誤判能力）。經由上述韌體修正後，實測機率已降至約 5%，且冷開機與 sleep/wake 組合均能穩定維持 UHBR20 連結。

## 新人避坑指南
1. **LTTPR 發現時序**：永遠記住 HPD 後必須先讀 DPCD 0x00000h（sink count），再讀 0x0100h（sink capability），切勿顛倒順序（待查證）。
2. **AUX 重試預算**：DP AUX 匯流排上的 DEFER/NACK 重試預算務必設為 8 次以上，特別是在訊號雜訊環境下，切勿貪少（待查證）。
3. **HPD debounce**：HPD debounce 時間建議 10–20 ms，過短會誤判雜訊為連接事件，過長則延遲正確的連接偵測（待查證：前後敘述不一致）。
4. **EDID checksum**：EDID Block 0 的 128 位元組加總 mod 256 必須為 0，否則必須觸發 HPD toggle 迫使 host 重讀，確認能力宣告無誤後再進行 link training。
5. **Link training fallback**：實作 link rate 先降級、lane count 後降級的原則；128b/132b 模式下優先嘗試次高頻寬規則，提升跨平台互通成功率。

## 思考題
LTTPR 狀態機在 HPD 事件發生後，正確的發現時序是什麼？請說明為什麼順序錯誤會導致 link training 失敗。

<details>
<summary>點此查看答案</summary>
正確順序是：HPD 穩定 → 讀 DPCD 0x00000h 取得 sink count → 讀 DPCD 0x0100h 取得 sink capability → 檢查 LTTPR capability 位 → 進入 LTTPR 狀態機。若順序錯誤（例如直接讀 0x0100h 而不先讀 0x00000h），來源會誤判 sink 未就緒，從而中斷 link training 流程，導致黑畫面或降速回舊版 link rate（待查證）。
</details>

## 常見問題
### Q1：LTTPR 狀態機卡在 LANE_EQ 階段，可能的原因有哪些？
A1：LTTPR PHY 適配失敗、EQ 完成通知逾時、AUX 匯流排 DEFER/NACK 重試不足、或 sink capability 讀取錯誤導致源端誤判。

### Q2：HPD debounce 時間設錯會有什麼影響？
A2：debounce 時間過短會誤判線纜雜訊為 HPD 事件，觸發不必要的 link training 重啟；過長則延遲連接偵測，影響冷開機與 sleep/wake 時的上電時序。

### Q3：EDID checksum 錯誤時該如何處理？
A3：EDID checksum 錯誤時，應標記 EDID 為無效，觸發 HPD toggle 迫使 host 重讀 EDID，並同步重新解析 DisplayID 2.x 區塊，確認能力宣告無誤後再進行 link training。

## 參考資料
1. VESA Compliance — DisplayPort 2.1 認證需求：https://compliance.vesa.org/home
2. Linux kernel — include/drm/drm_edid.h（EDID struct、DDC_ADDR 0x50、extension tags、checksum 欄位）：https://github.com/torvalds/linux/blob/master/include/drm/drm_edid.h
3. Linux kernel — drivers/gpu/drm/drm_edid.c（EDID 解析、CTA extension、DisplayID 區塊、drm_edid_load_firmware）：https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_edid.c
4. Linux kernel — EDID admin-guide（EDID 基本概念、CONFIG_DRM_LOAD_EDID_FIRMWARE、edid_load 流程）：https://docs.kernel.org/5.19/admin-guide/edid.html
5. VESA DisplayPort 規格（公開摘要，link rates、UHBR、128b/132b、LTTPR、AUX channel）：https://vesa.org/vesa-display-compression-codecs/dsc/（DSC 頁面，含 DP 2.x 相關資訊）（出處與連結不一致，待查證）
6. VESA DisplayPort 2.1 規格發布文章：https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
7. ddcutil 文件（DDC/CI 0x37 位址、EDID 讀取時序）：https://www.ddcutil.com/
