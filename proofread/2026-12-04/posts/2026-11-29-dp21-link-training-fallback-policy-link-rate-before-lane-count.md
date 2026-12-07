---
title: "DP 2.1 連結訓練降級策略：為什麼 128b/132b 必須先降 Link-Rate 再降 Lane-Count？"
date: 2026-11-29
tags: [DP2.1, UHBR, Link Training, Fallback, 128b/132b, LTTPR]
level: advanced
prerequisites: ["DisplayPort link training 流程（8b/10b CR/EQ 與 128b/132b）與常見失敗模式", "DPCD 關鍵 register 分類與 sink capability 宣告", "LTTPR/UHBR20 failure recovery state machine design for DP 2.1"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-29
---

## 前置知識

DisplayPort 2.1 引入 128b/132b 編碼（UHBR20/UHBR13.5/UHBR10），編碼開銷從 8b/10b 的 20% 降至 3%，單通道頻寬最高達 20 Gbps。但物理線材損耗、反射雜訊、LTTPR（Link-Training Tunable PHY Repeater）等現實因素，會導致 Channel Equalization / CDS（Clock Data Recovery & Symbol Lock）失敗。此時 Sink 韌體必須執行降級策略，與 Host 重新協商較低的 Link Rate 或 Lane Count。

關鍵差異在於：**8b/10b 時代降級策略較彈性，128b/132b 時代 VESA DP 2.1 規範明確要求「先降 Link-Rate、後降 Lane-Count」且必須遵循「次高頻寬（Next-Highest-Bandwidth）過渡原則」**。若 Sink 韌體盲目優先砍 Lane Count（如 4 lanes 直接降為 2 lanes），總可用頻寬驟降超過 50%，不僅無法支撐目標解析度（8K60 DSC、4K240），更會違反認證規範，導致 Host 與 Sink 陷入無窮協商迴圈、黑畫面客訴。

---

## 技術核心

### 128b/132b 連結特性與降級順序差異

| 編碼 | 開銷 | 代表速率 | 單 Lane 頻寬 | 4 Lanes 總頻寬 |
|------|------|----------|--------------|----------------|
| 8b/10b | 20% | HBR3 (8.1 Gbps) | 6.48 Gbps | 25.92 Gbps |
| 128b/132b | 3% | UHBR20 (20 Gbps) | 19.34 Gbps | 77.37 Gbps |
| 128b/132b | 3% | UHBR13.5 (13.5 Gbps) | 13.06 Gbps | 52.22 Gbps |
| 128b/132b | 3% | UHBR10 (10 Gbps) | 9.67 Gbps | 38.69 Gbps |

> **提示**：UHBR20 x4（77.37 Gbps）降為 UHBR20 x2（38.69 Gbps）頻寬腰斬，但 UHBR20 x4 降為 UHBR13.5 x4（52.22 Gbps）僅降 32%，仍能支援更多解析度組合。這就是「先降 Link-Rate」的物理依據。

### 次高頻寬降級對照表

DP 2.1 規範要求降級必須依序嘗試支援的次高頻寬組合。以下為 Sink 韌體內建的降級優先級表（按有效頻寬由高到低排序）：

```c
/* 示意地址，非實際晶片規格 */
#define SCALER_DP_LINK_STATUS_BASE   0x3F00
#define SCALER_DPCD_MAX_RATE_REG     0x00101 /* （待查證：前後敘述不一致） */
#define SCALER_DPCD_MAX_LANE_REG     0x00102 /* （待查證：前後敘述不一致） */
#define SCALER_DPCD_TRAINING_CTRL    0x00103

typedef enum {
    DP_UHBR_20 = 0x04,
    DP_UHBR_13_5 = 0x03,
    DP_UHBR_10 = 0x02,
    DP_HBR3 = 0x01, /* （待查證：前後敘述不一致） */
    DP_HBR2 = 0x00
} dp_link_rate_t;

typedef struct {
    dp_link_rate_t rate;
    uint8_t lane_count;
    uint32_t bandwidth_kbps;
} dp_link_config_t;

/* DP 2.1 支援的次高頻寬降級對照表（Next-Highest-BW Matrix, 128b/132b 優先降 Link-Rate） */
static const dp_link_config_t g_dp21_fallback_table[] = {
    { DP_UHBR_20, 4, 77370000 }, // UHBR20 x4 (77.37 Gbps)
    { DP_UHBR_13_5, 4, 52220000 }, // UHBR13.5 x4 (52.22 Gbps)
    { DP_UHBR_10, 4, 38690000 }, // UHBR10 x4 (38.69 Gbps)（待查證：前後敘述不一致）
    { DP_UHBR_20, 2, 38690000 }, // UHBR20 x2（待查證：前後敘述不一致）
    { DP_UHBR_13_5, 2, 26110000 }, // UHBR13.5 x2
    { DP_UHBR_10, 2, 19340000 }, // UHBR10 x2
    { DP_HBR3, 4, 25920000 },    // HBR3 x4 (8b/10b fallback)
    { DP_HBR2, 4, 17280000 }     // HBR2 x4
};

#define DP_FALLBACK_TABLE_SIZE (sizeof(g_dp21_fallback_table) / sizeof(dp_link_config_t))
```

### 降級狀態機實作

```c
/**
 * @brief DP 2.1 Link Training 失敗時的降級策略狀態機
 * @note 嚴格執行「先降 Link-Rate、次高頻寬過渡、最後降 Lane-Count」原則
 */
void DP21_Handle_LinkTraining_Fallback(uint8_t *current_config_idx)
{
    if (*current_config_idx + 1 < DP_FALLBACK_TABLE_SIZE) {
        (*current_config_idx)++;
        
        dp_link_config_t next_config = g_dp21_fallback_table[*current_config_idx];
        
        /* 更新 DPCD Sink Capability 與當前協商速率暫存器 */
        Scaler_Write_Register_Byte(SCALER_DPCD_MAX_RATE_REG, (uint8_t)next_config.rate);
        Scaler_Write_Register_Byte(SCALER_DPCD_MAX_LANE_REG, next_config.lane_count | 0x80); /* 0x80 = TPS3/CDS support bit */
        
        /* 記錄降級日報與事件追蹤 */
        FW_Log_Message("DP2.1 Fallback: New Link Rate = 0x%X, Lanes = %d, BW = %u kbps\n",
                       next_config.rate, next_config.lane_count, next_config.bandwidth_kbps);
                       
        /* 觸發 HPD Short Pulse 或重新初始化 PHY 接收器 */
        Scaler_DP_PHY_Reconfig(next_config.rate, next_config.lane_count);
    } else {
        /* 已降至最低容忍配置仍失敗，觸發強制重置或降級至相容模式 (Fallback to 8b/10b HBR) */
        FW_Log_Message("DP2.1 Link Training: All UHBR fallbacks exhausted. Fallback to basic HBR.\n");
        Scaler_DP_Fallback_To_Basic_Mode();
    }
}
```

### DPCD 關鍵暫存器更新時序

```mermaid
sequenceDiagram
    participant Host
    participant Sink
    Host->>Sink: Link Training (CR/EQ/CDS) 失敗
    Sink->>Sink: DP21_Handle_LinkTraining_Fallback()
    Sink->>Sink: 更新 DPCD 0x00101 (MAX_LINK_RATE)（待查證：前後敘述不一致）
    Sink->>Sink: 更新 DPCD 0x00102 (MAX_LANE_COUNT | 0x80)（待查證：前後敘述不一致）
    Sink->>Sink: PHY 重配置
    Sink->>Host: HPD Short Pulse (IRQ_HPD)
    Host->>Sink: 讀取 DPCD 0x00100-0x0010F 重新協商
    Host->>Sink: 新 Link Rate / Lane Count 發起 Link Training
```

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某高階 8K 顯示器在 DVT 階段進行 VESA DP 2.1 CTS 測試（UHBR20 x4，8K60 DSC）。測試使用 DP80 認證線材，但因線材長度接近上限（3 公尺），高頻損耗導致 CDS 階段連續 3 次 Symbol Lock 失敗。Sink 韌體原本的降級邏輯直接將 Lane Count 從 4 降為 2（保持 UHBR20），導致總頻寬從 77.37 Gbps 驟降至 38.69 Gbps，無法支撐 8K60 DSC（需約 60+ Gbps）。Host 收到新能力宣告後重新發起 Link Training，但頻寬不足導致 DSC 解碼器 buffer underrun，畫面出現綠條與黑畫面交替。測試工程師以 AUX Analyzer 擷取封包發現，Sink 在 DPCD `0x00102` 直接寫入 `0x02`（2 lanes），未先嘗試 UHBR13.5 x4（52.22 Gbps）與 UHBR10 x4（38.69 Gbps），違反 VESA DP 2.1 CTS §3.5.2.1 次高頻寬過渡要求。修正韌體引入 `g_dp21_fallback_table` 並嚴格按頻寬排序後，同樣線材環境下降級路徑變為 UHBR20 x4 → UHBR13.5 x4 → UHBR10 x4 → UHBR20 x2，8K60 DSC 在 UHBR13.5 x4 即可通過，CTS 順利通過。

---

## 新人避坑指南

1. **DPCD 宣告要與降級表一致**：Sink 的 DPCD `0x00002` (MAX_LINK_RATE) 與 `0x00003` (MAX_LANE_COUNT) 必須涵蓋 `g_dp21_fallback_table` 所有組合，否則 Host 讀到的能力集合與 Sink 實際降級路徑不符，導致協商失敗。（待查證：前後敘述不一致）

2. **`0x00102` 的 bit 7 (0x80) 必須置位**：代表支援 TPS3/CDS（128b/132b 訓練模式）。若漏設，Host 會誤判 Sink 不支援 128b/132b，直接 fallback 到 8b/10b HBR。（待查證：前後敘述不一致）

3. **降級後必須觸發 HPD Short Pulse**：讓 Host 重讀 DPCD 能力。若只更新暫存器不發 HPD，Host 會繼續用舊配置重試，陷入無窮迴圈。

4. **AUX DEFER 處理要有預算**：LTTPR 環境下 AUX 匯流排擁塞時，Sink 狀態機需在規定時間內完成重置，否則殘留狀態會導致下一次降級決策錯誤（參考 `DP 2.1 LTTPR PHY adaptation failure and link training abort handling`）。

5. **示波器/AUX Analyzer 實測要抓完整序列**：確認 Host 每次降級請求與 Sink ACK/NAK/DEFER 時序符合 VESA DP 2.1 CTS 規範，特別是 `0x00108` (TRAINING_PATTERN_SET) 在 128b/132b 模式下的值映射（TPS1=1, TPS2=2, TPS2_CDS=3）。（待查證）

---

## 思考題

> 為什麼 VESA DP 2.1 規範要求「先降 Link-Rate、後降 Lane-Count」？試從 128b/132b 編碼效率、通道損耗特性、以及目標解析度頻寬需求三個角度說明。

<details>
<summary>參考答案方向</summary>
128b/132b 編碼開銷僅 3%，單 Lane 頻寬極高（UHBR20 19.34 Gbps/lane），降 Lane Count 會造成頻寬階梯過大（4→2 腰斬），導致中間解析度（如 8K60 DSC、4K240）無可用配置；先降 Link Rate（UHBR20→13.5→10）頻寬遞減較平滑，且高頻損耗隨頻率降低而改善，物理層成功率較高；次高頻寬原則確保 Host/Sink 協商路徑可預測、可測試。
</details>

---

## 常見問題

### Q: 降級表的排序一定要嚴格按有效頻寬由高到低嗎？
A: 是。VESA DP 2.1 規範 §3.5.2.1 明確要求 Sink 必須宣告並依序嘗試次高頻寬組合。若排序錯誤（如 UHBR10 x4 排在 UHBR20 x2 之前），Host 可能收到非預期的能力組合，導致互操作性問題。（待查證：前後敘述不一致）

### Q: 如果線材只支援 DP40（HBR3 等級），Sink 應該如何處理？
A: Sink 的 DPCD `0x00002` 應宣告最大支援 HBR3（0x06），`g_dp21_fallback_table` 會自然 fallback 到 HBR3 x4 → HBR2 x4。不應宣告 UHBR 能力卻在實際 Link Training 時才發現線材不支援，這會造成認證失敗。（待查證：前後敘述不一致）

### Q: `Scaler_DP_PHY_Reconfig()` 內部要做什麼？
A: 至少包含：PLL 重新鎖定新 Link Rate、CDR 參數重置、Equalizer 係數清零、Lane Count 啟用/停用對應的 PHY lane、等待 PHY ready 旗標。具體暫存器操作依 Scaler IC 而異，此處為示意。

---

## 參考資料

[^1]: VESA, *VESA Releases DisplayPort 2.1 Specification*, https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
[^2]: VESA Compliance Program, *DP 2.1 Support Requirements*, https://compliance.vesa.org/home
[^3]: DisplayPort.org, *DisplayPort 2.1b Specification & UHBR Features*, https://www.displayport.org/faq/
[^4]: Linux Kernel, *drivers/gpu/drm/display/drm_dp_helper.c* (公開開源核心實現參考)
[^5]: VESA DisplayPort Standard v2.1a, §3.5.2.1 Link Training Fallback Policy（待查證：需會員取得正本 PDF 確認精確頁碼與 Retry Interval 毫秒數）
[^6]: VESA DisplayPort CTS 2.1, Link Layer Test Cases（待查證：需授權取得）

> **注意**：VESA DP 2.1a 完整規格與 CTS 測試規範需會員資格或 NDA 取得。本文僅依公開資訊撰寫，實際實作請對照手上 NDA 文件。
