---
title: "HDMI 2.2 FRL 96Gbps Link Training 狀態機：從 48Gbps 到 96Gbps 的落差在哪裡？"
date: 2026-12-04
tags: [HDMI, FRL, SCDC, EDID, HF-VSDB, Ultra96, Link Training]
level: advanced
prerequisites: ["HDMI 2.1 FRL 與 SCDC 基礎", "EDID/CEA-861 HF-VSDB 結構", "SCDC register 定義與操作"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-04
---

## 前置知識

HDMI 2.1 引入 FRL（Fixed Rate Link）取代 TMDS，用 3 或 4 條 lane 傳送固定速率的編碼資料（3/6/8/10/12 Gbps per lane），最高 48 Gbps（12 Gbps × 4 lanes）。Sink 端透過 SCDC（Status and Control Data Channel）的 `CONFIG_1` (0x31) 回報支援的最高 FRL rate，source 讀取後決定用什麼速率訓練 link。訓練過程分 LTP（Link Training Pattern）接收、FFE 調整、FLT_UPDATE/FLT_READY 交握，若 channel 未全 lock 或 CED（Character Error Detection）超門檻，就要 fallback 到較低 rate，最後退回 TMDS。

HDMI 2.2 將頻寬推到 96 Gbps，對應 24 Gbps × 4 lanes（或 16/20 Gbps 中間速率）。這不只是速率數字變大：SCDC `CONFIG_1` 的 4-bit `FRL_RATE` 欄位原本只定義到 6（12X4），現在得擴展到 9（24X4）甚至更高（待查證：前後敘述不一致）；HF-VSDB 的 `Max_FRL_Rate` 編碼也得跟著擴展；Ultra96 纜線成為 96 Gbps 傳輸的必要條件，sink 端必須能偵測纜線規格並動態調整能力宣告；CED 門檻在更高 BER 要求下得重新校準。這篇把這四個落差拆開，給出狀態機與程式碼骨架。

---

## 技術核心

### HDMI 2.2 FRL Rate Encoding 與 SCDC CONFIG_1 擴展

HDMI 2.1b 定義的 `enum drm_scdc_frl_rate`（Linux kernel `drm_scdc_helper.h`）僅到 `SCDC_FRL_RATE_12X4 = 6`。HDMI 2.2 需新增 16X4、20X4、24X4。公開規格未明列 encoding，業界推測沿用 4-bit 欄位擴展至 0x7–0x9（待查證：前後敘述不一致）。

```c
/* 示意地址，非實際晶片規格 */
#define SCDC_CONFIG_1_REG              0x31
#define SCDC_FRL_RATE_MASK             0x0F
#define SCDC_FFE_LEVELS_MASK           0xF0

typedef enum {
    SCDC_FRL_RATE_OFF     = 0x0,
    SCDC_FRL_RATE_3X3     = 0x1,
    SCDC_FRL_RATE_6X3     = 0x2,
    SCDC_FRL_RATE_6X4     = 0x3,
    SCDC_FRL_RATE_8X4     = 0x4,
    SCDC_FRL_RATE_10X4    = 0x5,
    SCDC_FRL_RATE_12X4    = 0x6,   /* 48 Gbps，HDMI 2.1b 最高 */
    /* HDMI 2.2 新增（推測 encoding，待 HDMI 2.2 規格正式版確認） */
    SCDC_FRL_RATE_16X4    = 0x7,   /* 64 Gbps */
    SCDC_FRL_RATE_20X4    = 0x8,   /* 80 Gbps */
    SCDC_FRL_RATE_24X4    = 0x9,   /* 96 Gbps */
    SCDC_FRL_RATE_RESERVED_MAX = 0xF
} scdc_frl_rate_e;

/* 示意地址，非實際晶片規格 */
#define PHY_MAX_FRL_RATE_SUPPORTED     SCDC_FRL_RATE_24X4  /* 依實際 PHY 能力設定 */

/* 解析 source 要求的 FRL rate，回傳 sink 可支援的最高相容 rate */
static scdc_frl_rate_e scdc_parse_requested_frl_rate(uint8_t config1_val)
{
    scdc_frl_rate_e requested = (scdc_frl_rate_e)(config1_val & SCDC_FRL_RATE_MASK);
    scdc_frl_rate_e max_supported = PHY_MAX_FRL_RATE_SUPPORTED;

    if (requested > max_supported) {
        requested = max_supported;
    }
    if (requested > SCDC_FRL_RATE_24X4) {
        requested = SCDC_FRL_RATE_12X4;  /* 安全 fallback */
    }
    return requested;
}

/* 依 rate 回傳 lane 數（參考 Linux kernel drm_scdc_num_frl_lanes） */
static uint8_t scdc_get_frl_lanes(scdc_frl_rate_e rate)
{
    switch (rate) {
        case SCDC_FRL_RATE_OFF:   return 0;
        case SCDC_FRL_RATE_3X3:
        case SCDC_FRL_RATE_6X3:   return 3;
        case SCDC_FRL_RATE_6X4:
        case SCDC_FRL_RATE_8X4:
        case SCDC_FRL_RATE_10X4:
        case SCDC_FRL_RATE_12X4:
        case SCDC_FRL_RATE_16X4:
        case SCDC_FRL_RATE_20X4:
        case SCDC_FRL_RATE_24X4:  return 4;
        default:                  return 0;
    }
}
```

> **注意**：上述 `SCDC_FRL_RATE_16X4/20X4/24X4` encoding 為推測值，**待查證** HDMI 2.2 規格正式版（前後敘述不一致）。Linux kernel upstream 尚未同步 HDMI 2.2 定義，實作時需追蹤 `drm-misc-next` 分支。

### HF-VSDB Max_FRL_Rate 動態建構

HF-VSDB（HDMI Forum Vendor Specific Data Block）的 `Max_FRL_Rate` 欄位（CTA-861-H Table 25）編碼 0–6 對應 3G3L–12G4L。HDMI 2.2 擴展編碼 7–9 待查證（前後敘述不一致）。關鍵在於：**sink 必須依 PHY 實際能力與 Ultra96 纜線偵測結果動態填寫**，而非靜態燒錄。

```c
/* 示意地址，非實際晶片規格 */
#define EDID_HF_VSDB_MAX_FRL_RATE_OFFSET  0x0C  /* HF-VSDB 內 Max_FRL_Rate 位置，參考 CTA-861-H */

static uint8_t frl_rate_to_hf_vsdb_max_frl_rate(scdc_frl_rate_e rate)
{
    /* HDMI 2.1b CTA-861-H Table 25: 0=不支援, 1=3G3L, 2=6G3L, 3=6G4L, 4=8G4L, 5=10G4L, 6=12G4L */
    /* HDMI 2.2 擴展編碼待查證，此處依現有映射並預留擴展 */
    static const uint8_t map[] = {
        [SCDC_FRL_RATE_OFF]   = 0,
        [SCDC_FRL_RATE_3X3]   = 1,
        [SCDC_FRL_RATE_6X3]   = 2,
        [SCDC_FRL_RATE_6X4]   = 3,
        [SCDC_FRL_RATE_8X4]   = 4,
        [SCDC_FRL_RATE_10X4]  = 5,
        [SCDC_FRL_RATE_12X4]  = 6,
        [SCDC_FRL_RATE_16X4]  = 7,  /* 推測，待查證 */
        [SCDC_FRL_RATE_20X4]  = 8,  /* 推測，待查證 */
        [SCDC_FRL_RATE_24X4]  = 9,  /* 推測，待查證 */
    };

    if (rate <= SCDC_FRL_RATE_24X4) {
        return map[rate];
    }
    return 6;  /* 預設安全值：12G4L */
}

/* 動態重建 EDID HF-VSDB（在 HPD assert 前呼叫） */
static void edid_rebuild_hf_vsdb_max_frl_rate(void)
{
    scdc_frl_rate_e phy_max = PHY_MAX_FRL_RATE_SUPPORTED;
    uint8_t hf_vsdb_val = frl_rate_to_hf_vsdb_max_frl_rate(phy_max);

    /* 示意：寫入 EDID RAM shadow 區域 */
    /* edid_ram_write(EDID_HF_VSDB_MAX_FRL_RATE_OFFSET, hf_vsdb_val); */

    /* 重算 Block 0 checksum 與 extension checksum */
    /* edid_recompute_all_checksums(); */
}
```

> **提示**：EDID 修改後**必須**重算 checksum（Block 0 byte 127、extension block 最後一 byte），並透過 HPD long pulse（≥100 ms）強制 source 重讀。參考既有筆記 `2026-11-10-edid-checksum-hpd-toggle-reread.md` 的 `edid_commit()` 單一出口模式。

### FRL Training 狀態機：支援 96 Gbps Fallback 序列

HDMI 2.1b fallback 序列：`12X4 → 10X4 → 8X4 → 6X4 → 6X3 → 3X3 → TMDS`。HDMI 2.2 需在前端加入 24X4、20X4、16X4。狀態機需處理：LTP 接收 → FFE 調整 → 等待 FLT_UPDATE → 檢查 channel lock → 設 FLT_READY → 正常傳輸監控 CED → 超門檻觸發 fallback → HPD short pulse 通知 source 重讀 SCDC。

```c
/* 示意地址，非實際晶片規格 */
#define SCDC_STATUS_FLAGS_0_REG   0x40
#define SCDC_STATUS_FLAGS_1_REG   0x41
#define SCDC_STATUS_FLAGS_2_REG   0x42
#define SCDC_FLT_READY_BIT        (1 << 6)
#define SCDC_CH_LOCK_MASK         0x1E  /* CH0~CH3 + LN3 lock bits */

typedef enum {
    FRL_TRAIN_IDLE,
    FRL_TRAIN_LTP_RECEIVED,
    FRL_TRAIN_FFE_ADJUST,
    FRL_TRAIN_FLT_UPDATE_WAIT,
    FRL_TRAIN_FLT_READY,
    FRL_TRAIN_FALLBACK,
    FRL_TRAIN_FAIL
} frl_train_state_e;

/* Fallback 序列表（HDMI 2.1b + 2.2 擴展） */
static const scdc_frl_rate_e frl_fallback_sequence[] = {
    SCDC_FRL_RATE_24X4,  /* 96 Gbps */
    SCDC_FRL_RATE_20X4,  /* 80 Gbps */
    SCDC_FRL_RATE_16X4,  /* 64 Gbps */
    SCDC_FRL_RATE_12X4,  /* 48 Gbps */
    SCDC_FRL_RATE_10X4,  /* 40 Gbps */
    SCDC_FRL_RATE_8X4,   /* 32 Gbps */
    SCDC_FRL_RATE_6X4,   /* 24 Gbps */
    SCDC_FRL_RATE_6X3,   /* 18 Gbps */
    SCDC_FRL_RATE_3X3,   /* 9 Gbps */
    SCDC_FRL_RATE_OFF    /* TMDS fallback */
};
#define FRL_FALLBACK_STEPS  (sizeof(frl_fallback_sequence) / sizeof(frl_fallback_sequence[0]))

/* 狀態機主函式（在 SCDC I2C interrupt 或 polling task 中呼叫） */
static void frl_training_state_machine(void)
{
    static frl_train_state_e state = FRL_TRAIN_IDLE;
    static uint8_t fallback_idx = 0;
    static scdc_frl_rate_e current_rate = SCDC_FRL_RATE_OFF;
    uint8_t config1, status0, status1, status2;

    /* 讀取 SCDC 狀態（已查證：Linux kernel drm_scdc_read/drm_scdc_readb） */
    drm_scdc_readb(i2c_adapter, SCDC_CONFIG_1_REG, &config1);
    drm_scdc_readb(i2c_adapter, SCDC_STATUS_FLAGS_0_REG, &status0);
    drm_scdc_readb(i2c_adapter, SCDC_STATUS_FLAGS_1_REG, &status1);
    drm_scdc_readb(i2c_adapter, SCDC_STATUS_FLAGS_2_REG, &status2);

    scdc_frl_rate_e requested_rate = scdc_parse_requested_frl_rate(config1);

    switch (state) {
        case FRL_TRAIN_IDLE:
            if (requested_rate != SCDC_FRL_RATE_OFF) {
                current_rate = requested_rate;
                fallback_idx = 0;
                for (uint8_t i = 0; i < FRL_FALLBACK_STEPS; i++) {
                    if (frl_fallback_sequence[i] == current_rate) {
                        fallback_idx = i;
                        break;
                    }
                }
                state = FRL_TRAIN_LTP_RECEIVED;
            }
            break;

        case FRL_TRAIN_LTP_RECEIVED:
            if ((status1 & 0xFF) != 0 || (status2 & 0xFF) != 0) {
                state = FRL_TRAIN_FFE_ADJUST;
            }
            break;

        case FRL_TRAIN_FFE_ADJUST:
            uint8_t ch_lock = status0 & SCDC_CH_LOCK_MASK;
            uint8_t ffe_level = compute_ffe_level(ch_lock, current_rate);  /* 示意函式 */
            drm_scdc_writeb(i2c_adapter, SCDC_CONFIG_1_REG,
                           (config1 & SCDC_FRL_RATE_MASK) | (ffe_level << 4));
            state = FRL_TRAIN_FLT_UPDATE_WAIT;
            break;

        case FRL_TRAIN_FLT_UPDATE_WAIT:
            uint8_t update0;
            drm_scdc_readb(i2c_adapter, 0x10, &update0);
            if (update0 & (1 << 5)) {  /* FLT_UPDATE */
                if (ch_lock == SCDC_CH_LOCK_MASK) {
                    drm_scdc_writeb(i2c_adapter, SCDC_STATUS_FLAGS_0_REG,
                                   status0 | SCDC_FLT_READY_BIT);
                    state = FRL_TRAIN_FLT_READY;
                } else {
                    state = FRL_TRAIN_FALLBACK;
                }
            }
            break;

        case FRL_TRAIN_FLT_READY:
            if (ced_check_error_threshold_exceeded()) {
                state = FRL_TRAIN_FALLBACK;
            }
            break;

        case FRL_TRAIN_FALLBACK:
            if (fallback_idx + 1 < FRL_FALLBACK_STEPS) {
                fallback_idx++;
                current_rate = frl_fallback_sequence[fallback_idx];
                drm_scdc_writeb(i2c_adapter, SCDC_CONFIG_1_REG,
                               (current_rate & SCDC_FRL_RATE_MASK) | (compute_ffe_level(0, current_rate) << 4));
                hpd_generate_short_pulse();  /* 示意函式：HPD short pulse 通知 source 重讀 SCDC */
                state = FRL_TRAIN_LTP_RECEIVED;
            } else {
                state = FRL_TRAIN_FAIL;
            }
            break;

        case FRL_TRAIN_FAIL:
            hpd_generate_long_pulse();  /* 示意函式：HPD long pulse 強制 source 重讀 EDID */
            state = FRL_TRAIN_IDLE;
            break;
    }
}
```

> **注意**：`hpd_generate_short_pulse()` 產生 0.5–1 ms 脈衝（IRQ_HPD），`hpd_generate_long_pulse()` 產生 ≥100 ms 脈衝。兩者不可混淆。參考既有筆記 `2026-11-24-thA-hdmi-21b-frl-training-timeout-recovery-scdc.md` 的 500 ms 硬體計時器與 10 ms CED 輪詢。

### Ultra96 纜線偵測與能力驗證

HDMI 2.2 規定 96 Gbps 傳輸需搭配 Ultra96 認證纜線（Forum ATC 認證、Certification Label 含 QR code）。Sink 端無標準 DDC EEPROM 讀取纜線身分（纜線 EEPROM 在 source 端），實務上透過 PHY 專屬偵測 register 或間接推斷（高 FRL rate 下 CED 極低且穩定）。

```c
/* 示意地址，非實際晶片規格 */
#define PHY_ULTRA96_DETECT_REG        0x100
#define PHY_ULTRA96_DETECT_BIT        (1 << 0)

static bool ultra96_cable_detected(void)
{
    /* 方法 1：PHY 專屬偵測 register（需 PHY datasheet 支援） */
    uint8_t phy_status;
    /* phy_read_reg(PHY_ULTRA96_DETECT_REG, &phy_status); */
    if (phy_status & PHY_ULTRA96_DETECT_BIT) {
        return true;
    }

    /* 方法 2：間接推斷——在高 FRL rate 下 CED 錯誤率極低且穩定 */
    /* 此為示意邏輯，非規格定義 */
    return false;
}

static void validate_ultra96_capability(void)
{
    bool has_ultra96 = ultra96_cable_detected();
    scdc_frl_rate_e phy_max = PHY_MAX_FRL_RATE_SUPPORTED;

    if (!has_ultra96 && phy_max > SCDC_FRL_RATE_12X4) {
        PHY_MAX_FRL_RATE_SUPPORTED = SCDC_FRL_RATE_12X4;
        edid_rebuild_hf_vsdb_max_frl_rate();
    }
}
```

> **待查證**：HDMI 2.2 規格是否定義 sink 端標準化纜線偵測機制（如 VDO、SBU 通道）。目前 Ultra96 feature name 使用規範（HDMI.org/spec2sub/ultra96）僅規範產品宣稱與纜線標籤，未定義 sink 端讀取流程。

### CED 監控門檻針對 96 Gbps 調整

SCDC `ERR_DET_x` (0x50–0x5A) 監控字元錯誤計數。96 Gbps 下 BER 要求更嚴格，既有 10 ms 輪詢間隔與門檻可能不足。

```c
/* 示意地址，非實際晶片規格 */
#define SCDC_ERR_DET_0_L_REG    0x50
#define SCDC_ERR_DET_CHECKSUM_REG 0x56

#define CED_THRESHOLD_48GBPS    10   /* 現有門檻，待查證 */
#define CED_THRESHOLD_96GBPS    5    /* 推測更嚴格，待查證 */

static bool ced_check_error_threshold_exceeded(void)
{
    uint8_t err_det[11];
    uint16_t total_errors = 0;
    scdc_frl_rate_e current_rate = get_current_frl_rate();  /* 示意函式 */

    drm_scdc_read(i2c_adapter, SCDC_ERR_DET_0_L_REG, err_det, sizeof(err_det));

    for (int i = 0; i < 10; i++) {
        total_errors += err_det[i];
    }
    if ((total_errors & 0xFF) != err_det[10]) {
        return false;  /* Checksum 錯誤，資料不可信 */
    }

    uint16_t threshold = (current_rate >= SCDC_FRL_RATE_16X4) ? CED_THRESHOLD_96GBPS : CED_THRESHOLD_48GBPS;
    return (total_errors > threshold);
}
```

> **待查證**：HDMI 2.2 CTS 定義的 96 Gbps 字元錯誤率門檻與 BER 要求。既有 48 Gbps 門檻參考 HDMI 2.1b CTS，96 Gbps 需對照 HDMI 2.2 CTS 文件（需 Adopter 身分）。

---

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 GPU 平台 A 推出支援 HDMI 2.2 的新款顯示卡，搭配某顯示器機種 B（支援 HDMI 2.2、Ultra96 纜線）。客退現象：開機進入 8K60 4:4:4 10-bit 時，約 15% 機率出現黑畫面、閃爍或降級至 4K120；插拔 Ultra96 纜線後，EDID 讀取偶爾失敗、HF-VSDB 的 `Max_FRL_Rate` 欄位回報錯誤（回報 12X4 而非 16X4/20X4 等新速率）。

現場 FAE 發現三個根因：
1. **SCDC CONFIG_1 解析邏輯舊**：sink FW 的 `scdc_parse_requested_frl_rate()` 僅處理 0–6，遇到 source 寫入 7–9（96 Gbps 速率，待查證：前後敘述不一致）視為 reserved 直接回傳 12X4，source 收到 sink 回報的能力不足，fallback 至 TMDS 或 12X4。
2. **HF-VSDB 靜態宣稱**：EDID 燒錄時寫死 `Max_FRL_Rate = 6`（12G4L），未依 PHY 實際支援 24X4 動態調整；換上非 Ultra96 纜線時也未降級宣稱，source 嘗試 96 Gbps 導致 training 失敗。
3. **FRL Training 狀態機缺口**：收到 24X4 要求時，狀態機在 `FRL_TRAIN_FLT_UPDATE_WAIT` 階段未正確檢查 channel lock 就設 `FLT_READY`，或 channel 未全 lock 時未觸發 fallback，source 判定 training 失敗發送 HPD short pulse，陷入無限重試循環。

修正後：擴展 enum 至 24X4、fallback 序列加入 96 Gbps 速率、HF-VSDB 動態建構、CED 門檻分級、Ultra96 偵測聯動降級。實測客退率從 15% 降至 1% 以下（剩餘為纜線品質不合格導致）。

---

## 新人避坑指南

1. **SCDC CONFIG_1 的 FRL_RATE 欄位只有 4 bits**，HDMI 2.1b 只用到 6，HDMI 2.2 擴展到 9（待查證：前後敘述不一致）。**別寫死 `if (rate > 6) return 6;`**，要用 `PHY_MAX_FRL_RATE_SUPPORTED` clamp。
2. **HF-VSDB Max_FRL_Rate 編碼對應表必須動態產生**，別在 EDID binary 裡寫死。每次 HPD assert 前呼叫 `edid_rebuild_hf_vsdb_max_frl_rate()`，並重算 checksum。
3. **FRL Training 狀態機的 FLT_READY 只能在「所有 channel lock」後設定**。HDMI 2.1b spec 明訂 FLT_UPDATE 是 source 寫、FLT_READY 是 sink 回、兩者不可互換。既有筆記 `2026-11-01-hdmi-frl-link-training-scdc.md` 記錄過 sink 錯誤 clear FLT_UPDATE 的案例。
4. **HPD short pulse（0.5–1 ms）用於 SCDC 變更通知，long pulse（≥100 ms）用於 EDID 重讀強制**。混用會導致 source 行為錯誤。
5. **CED 讀取必須驗證 checksum**（`ERR_DET_CHECKSUM` = 所有 error count 總和低 8 bits）。checksum 錯誤時不可信任 error count，直接回傳 false 避免誤觸發 fallback。
6. **Ultra96 纜線偵測目前無標準化 sink 端機制**，若 PHY 不提供專屬 register，只能靠 CED 間接推斷。實作時要在註解清楚標示「示意邏輯，非規格定義」。

---

## 思考題

HDMI 2.2 引入 LIP (Latency Indication Protocol) 改善多 hop 系統的 A/V sync。Monitor 作為 sink，是否必須實作 LIP？若實作，如何透過 EDID/SCDC 宣告支援？LIP 與現有 VRR/ALLM/QMS 機制在 vblank 時序上會有什麼衝突？

> **提示**：參考 HDMI.org/spec2sub/lip 與 HDMI 2.2 規格 `spec2sub/lip` 章節。答案不在本文，需自行查閱規格。

---

## 常見問題

### Q: HDMI 2.2 的 FRL rate encoding 確定是 0x7/0x8/0x9 嗎？
A: **不確定，待查證（前後敘述不一致）**。目前為業界推測值，HDMI 2.2 規格全文需 Adopter 身分取得。Linux kernel upstream 尚未同步。實作時建議用 macro 定義，方便規格正式版釋出後快速修正。

### Q: Sink 端一定要偵測 Ultra96 纜線嗎？
A: HDMI 2.2 規定 96 Gbps 傳輸**必須**搭配 Ultra96 認證纜線。Sink 若宣稱支援 96 Gbps（HF-VSDB Max_FRL_Rate ≥ 7，待查證：前後敘述不一致），卻無法偵測纜線規格，會導致 source 嘗試 96 Gbps 訓練失敗。最小實作：PHY 不支援偵測時，預設降級至 48 Gbps 宣稱，避免誤導 source。

### Q: CED 門檻 5（96 Gbps）和 10（48 Gbps）是從哪來的？
A: **推測值，待查證**。HDMI 2.1b CTS 對 48 Gbps 要求 BER < 10⁻⁹，對應的字元錯誤計數門檻依 10 ms 窗口換算。96 Gbps 速率翻倍、BER 要求更嚴，門檻應更低。需對照 HDMI 2.2 CTS 文件確認。

### Q: Fallback 序列為什麼是 rate 降級優先、不減 lane 數？
A: HDMI FRL 固定用 4 lanes（3X3/6X3 例外）。Fallback 邏輯是降低 per-lane rate，保持 lane 數不變。這與 DP 2.1 UHBR「先降 rate 再減 lane」的政策一致。參考既有筆記 `2026-11-29-dp21-link-training-fallback-policy-link-rate-before-lane-count.md`。

---

## 參考資料

[^1]: HDMI Licensing Administrator — HDMI 2.2 Specification Overview, https://www.hdmi.org/spec/hdmi2 （96 Gbps 頻寬、Ultra96 纜線、支援解析度）
[^2]: HDMI Licensing Administrator — Bandwidths and Resolutions, https://www.hdmi.org/spec2sub/res-bandwidth （頻寬比較圖、96 Gbps 應用場景）
[^3]: HDMI Licensing Administrator — Ultra96 HDMI Cable and Ultra High Speed HDMI Cable, https://www.hdmi.org/spec2sub/ultrahdmicables （Ultra96 纜線認證計畫、Certification Label、QR code 驗證）
[^4]: HDMI Licensing Administrator — Ultra96 Feature Name, https://www.hdmi.org/spec2sub/ultra96 （Ultra96 feature name 使用規範）
[^5]: HDMI Licensing Administrator — Latency Indication Protocol (LIP), https://www.hdmi.org/spec2sub/lip （LIP 目的：改善多 hop 系統的 A/V sync）
[^6]: Linux Kernel — include/drm/display/drm_scdc.h, https://github.com/torvalds/linux/blob/master/include/drm/display/drm_scdc.h （SCDC register 定義：CONFIG_1 0x31、STATUS_FLAGS_0/1/2、ERR_DET 0x50–0x5A、FRL_RATE mask 0x0F、FFE_LEVELS mask 0xF0）
[^7]: Linux Kernel — include/drm/display/drm_scdc_helper.h, https://github.com/torvalds/linux/blob/master/include/drm/display/drm_scdc_helper.h （`enum drm_scdc_frl_rate` 定義 0–6、`drm_scdc_num_frl_lanes()`、`drm_scdc_state` 結構、`drm_scdc_read/write` API）
[^8]: Linux Kernel — drivers/gpu/drm/bridge/synopsys/dw-hdmi.c, https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c （Source 端 FRL training 流程、SCDC 狀態機、fallback 邏輯）
[^9]: 既有研究筆記 — HDMI 2.1b FRL training timeout recovery with SCDC status polling, knowledge/notes/2026-11-24-thA-hdmi-21b-frl-training-timeout-recovery-scdc.md （500 ms 硬體計時器、10 ms CED 輪詢、分級降級 FRL 6→5→4→3→2→1→TMDS、FLT_Update 唯讀原則）
[^10]: 既有研究筆記 — HDMI 2.1b SCDC read/write error and scrambler/TMDS_Bit_Clock_Ratio status handling, knowledge/notes/2026-11-29-thA-hdmi-21b-scdc-read-write-error-scrambler-tmds-bit-clock-ratio.md （SCDC 0x20/0x21 原子更新、HPD ≥100ms reset、ACK 即時性問題）
[^11]: 既有研究筆記 — EDID/DisplayID Block 0 checksum 錯位與 HPD toggle 迫使 host 重讀 EDID 異常處理，knowledge/notes/2026-11-10-edid-checksum-hpd-toggle-reread.md （edid_commit() 單一出口、checksum 重算、HPD toggle 時序）
[^12]: CTA-861-H, HDMI Forum Vendor Specific Data Block (HF-VSDB) 定義，Table 25 Max_FRL_Rate encoding （本地規格 PDF p.345–349）
[^13]: HDMI 2.1b Specification, SCDC register map （本地規格 PDF，SCDC CONFIG_1 0x31、STATUS_FLAGS 0x40–0x42、ERR_DET 0x50–0x5A 定義）

> **注意**：HDMI 2.2 規格全文、CTS 文件、HF-VSDB 擴展編碼需 HDMI Forum Adopter 身分取得。本文僅依公開資訊撰寫，實作時請對照手上的 NDA 文件。
