---
title: "DP 2.1 MST with LTTPR：多串流拓樸探索與每串流頻寬分配的三個坑"
date: 2026-12-13
tags: [DP 2.1, MST, LTTPR, UHBR, VC Payload, PBN, AUX, FEC, GUID, CTS]
level: advanced
prerequisites: ["DP 2.1 link training 基礎", "MST sideband message 與 daisy-chain 架構", "LTTPR 狀態機與 AUX DEFER 處理"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-13
---

## 前置知識

想像你手上有一台支援 DP 2.1 UHBR20 的顯示器，要串接三台 4K60 面板組成 MST daisy-chain。Source（顯示卡）要先發現拓樸、算出每條串流需要多少頻寬、再把 payload 切好分給每台面板。這聽起來像「切蛋糕」，但蛋糕大小（link rate × lane count）是固定的，切法（VC Payload 計算）若算錯一刀，不是畫面花屏就是黑屏。

DP 2.1 引入 128b/132b 編碼與 LTTPR（Link Training Tunable PHY Repeater）。原文寫 UHBR 速率下強制要求 LTTPR 參與連結訓練（待查證），不要當成沒有 repeater 的連結也要插入 LTTPR。MST 拓樸探索序列（CTS 4.10.1）若有一步跳過或時序錯，後續的 PBN（Payload Bandwidth Number）就會用錯數字，導致頻寬不足或衝突。再加上原文所寫的 FEC（RS(198,194)）約 2% overhead（與常見問題的有效頻寬算法對不上，待查證）、Daisy-chain 時每台 Branch Device 都要寫 16-byte GUID、輔助通道（AUX）還要同時處理 LTTPR 狀態機與 EDID 讀取……這就是今天要講的三個坑。

## 技術核心

### MST 拓樸探索標準序列（依 VESA DP 2.1 CTS 4.10.1）

Source DUT 必須**依序**完成下列步驟，任何一步失敗都要回頭重來：

1. **讀取 MST Capability**（原文把 DPCD 0x111h 的 MSTM_CTRL 稱作 MST Capability，位址不改）。原文要確認 `MST_EN=1`、`UP_REQ_EN=1`、`UPSTREAM_IS_SRC`。Capability 與 Control 是不是同一個暫存器，本篇沒有頁碼（待查證），不要照這一步直接當讀取流程
2. **傳送 Link Address Request**：取得拓樸中每個 device 的 GUID 與相對位置
3. **執行 Enum Path Resources**：對每個 sink 讀取 PBN、VC Payload Size、時間槽資訊
4. **Allocate Payload**：依算出的 PBN 為每個 stream 分配 VC payload
5. **Generate Multiple Streams**：同時產生多路影像串流驗證

```mermaid
%% 圖：MST 拓樸探索與 Payload 分配流程
sequenceDiagram
    participant Source
    participant Branch1 as Branch Device 1
    participant Branch2 as Branch Device 2
    participant Sink1 as Sink 1 (4K60)
    participant Sink2 as Sink 2 (4K60)
    participant Sink3 as Sink 3 (4K60)
    
    Source->>Branch1: Read DPCD 0x111h (MST Cap)
    Branch1-->>Source: MST_EN=1, UP_REQ_EN=1
    Source->>Branch1: Link Address Request
    Branch1-->>Source: GUID + topology (3 sinks)
    loop For each sink
        Source->>Branch1: Enum Path Resources
        Branch1-->>Source: PBN, VC Payload, time slots
    end
    Source->>Branch1: Allocate Payload (per stream)
    Branch1-->>Source: ACK
    Source->>Branch1: Generate video streams
    Note right of Source: 驗證 3x 4K60 同時顯示
```

### LTTPR 狀態機與 AUX 交易競態處理

UHBR 速率下，原文把 LTTPR 狀態機放在 DPCD 0xF0000 區段（one-hot 計數）。AUX handler 若只做 `memcpy` 而未鎖住此區段，會導致狀態遷移錯誤。下面的函式只是示意，不是 Linux kernel `dp_mst.c` 的原文，不可照抄（待查證）：

```c
/* 示意位址，非實際晶片規格 */
// LTTPR 狀態機檢查（含 AUX 交易完成後才更新計數）
void lttpr_state_machine_check(uint8_t aux_status)
{
    // 檢查 AUX transaction 完成標誌
    if ((aux_status & AUX_XACT_DONE) == 0) {
        return; // 尚未完成，等待中
    }
    // 讀取 DPCD 0xF0000 區段的 one-hot 計數
    uint8_t lttpr_count = read_dpcd(0xF0000);
    // 檢查計數是否符合預期（非透明模式需驗證）
    if (lttpr_count >= LTTPR_COUNT_MAX) {
        // 觸發頻率降級 fallback
        lttpr_fallback_enable();
    }
    // 示意：把 0xF0000 的讀值當計數再加 1，和 one-hot 的說法對不上，不可照抄（待查證）
    update_lttpr_count(lttpr_count + 1);
}
```

> **提示**
> DEFER 重試至少 7 次（依 Linux kernel 公開定義 `DP_AUX_DEFER_MAX_RETRY`），NACK 不重試。EDID 讀取與 LTTPR discovery 共用輔助通道（AUX）匯流排，需走優先級佇列加 arbitration quantum。

### VC Payload 計算公式（依 DisplayPort 2.1 Section 2.6.4.3.1）

| 參數 | 公式 | 說明 |
|------|------|------|
| VC Bandwidth Unit | `link_rate × lane_count × 100` | Table 2-136，單位：symbols/MTP |
| Average Stream Symbol Time Slot per MTP | `(pixel_rate × bpp/8 / VC_Bandwidth) × 64` | 像素率 × 位元深度 / 8 再除以 VC bandwidth，乘 64 |
| VC Payload Size | `2/4 symbol aligned of (time_slots_per_mtp)` | `(time_slots + 3) / 4 * 2` 達成 2/4 symbol alignment |
| FEC Overhead | `VC_Payload × 102 / 100` | RS(198,194) 約 2% overhead。原文用 102/100。精確係數待查證，且與常見問題約 78 Gbps 的算法對不上，不要當成規格 |

```c
/* 示意位址，非實際晶片規格 */
// VC Payload 計算（依 DisplayPort 2.1 Section 2.6.4.3.1）
void calculate_vc_payload(uint32_t link_rate, uint8_t lane_count,
                          uint32_t pixel_rate, uint8_t bpp,
                          uint16_t *vc_payload, uint16_t *time_slots_per_mtp)
{
    // VC bandwidth unit = link_rate × lane_count × 100 (Table 2-136)
    uint32_t vc_bandwidth = link_rate * lane_count * 100;
    // Average Stream symbol Time slot per MTP
    // = (Pixel_rate × Bits_per_pixel/8 / VC_Bandwidth) × 64
    // 示意：先除後乘，整數會截斷；單位未寫明，不可照抄（待查證）
    *time_slots_per_mtp = ((pixel_rate * bpp / 8) / vc_bandwidth) * 64;
    // VC Payload Size = 2/4 symbol aligned of (Average Stream symbol Time slot per MTP)
    *vc_payload = (*time_slots_per_mtp + 3) / 4 * 2; /* 2/4 symbol alignment */
    // 示意：102/100 與常見問題的頻寬算法對不上，不可照抄（待查證）
    // 若 FEC 開啟，需額外增加 overhead (RS(198,194) 約 2%)
    if (fec_enabled) {
        *vc_payload = (*vc_payload * 102) / 100; /* approximate FEC overhead */
    }
}
```

> **注意**
> `pixel_rate` 要用實際 timing 算出的 pixel clock（含 blanking），`bpp` 為 bits per pixel（如 24、30、36）。錯誤的 pixel rate 或 bit depth 會導致時間槽不足，造成畫面閃爍或黑屏。本節算的是 VC payload 與 time slot，沒有寫出 PBN 本身怎麼換算（待查證），不要把這張表當成 PBN 定義。

### FEC 啟用時的 Overhead 計入

DP 2.1 128b/132b channel coding 下，原文寫 FEC（RS(198,194) 8-bit symbol）增加約 2% overhead。原文又要在 Payload allocation 前確認 FEC 狀態，並把 DPCD 0x00A0h bit 3 寫成 `FEC_CAPABLE`、0x00A1h bit 0 寫成 `FEC_ENABLE`，再把 overhead 計入 VC Payload Size。這組位址與位元沒有頁碼（待查證），不要照 0x00A0h／0x00A1h 去寫暫存器。約 2% 的加法與常見問題的有效頻寬算法對不上，見該處待查證。原文又寫 FEC 狀態不一致時會發生 FEC 錯誤重傳、降低有效頻寬；FEC 是前向訂正，這句把重傳寫進來，沒有頁碼（待查證），不要當成頻寬算法。

### Daisy-chain GUID 寫入與 CSN 處理

每個 MST device 需寫入 16-byte GUID 至 DPCD 0xF020h–0xF02Fh。GUID 寫入錯誤或遺漏，Branch Device 無法識別自己在拓樸中的位置，導致 CSN（Change Stream Notification）處理錯誤，拔除或新增設備時整個 MST 組合重置。

```c
/* 示意位址，非實際晶片規格 */
// MST 拓樸探索主函數（依 VESA DP 2.1 CTS 4.10.1.1–4.10.1.11）
int mst_topology_discovery(void)
{
    int ret = 0;
    uint8_t mst_en;
    
    // 4.10.1.1: Source DUT reads the MST Capability and Sets the MSTM of MST Branch
    mst_en = read_dpcd(DPCD_MST_CAP) & 0x04; /* 示意：原文把 bit 2 當成 MST_EN，沒有頁碼，待查證，不可照抄 */
    if (mst_en != 0x04) {
        return -1; /* MST not supported */
    }
    
    // 4.10.1.2: Source DUT sends Link Address Request after detecting an MST branch
    ret = send_link_address_request();
    if (ret != 0) return ret;
    
    // 4.10.1.3: Source DUT sends Enum Path Resources for each sink
    ret = enum_path_resources();
    if (ret != 0) return ret;
    
    // 4.10.1.4: Source DUT Initiates and completes Allocate Payload sequence
    ret = allocate_payload();
    if (ret != 0) return ret;
    
    // 4.10.1.5: Source DUT Generates multiple video streams at once
    ret = generate_multiple_streams();
    if (ret != 0) return ret;
    
    // 4.10.1.6–4.10.1.11: CSN handling, EDID read, DSC/FEC capability, error handling
    // ... (依 CTS 測試項目逐一驗證)
    
    return 0;
}
```

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

系統廠／ODM 顯示器韌體團隊在進行 DP 2.1 UHBR20 MST 多串流傳輸驗證時，發現掛載 3 台 4K60 面板的 MST Daisy-chain 組合時，來源端在第 2 台面板（Branch Device）後進行 Enum Path Resources 時，DPCD 讀取的 PBN 對不上，畫面花屏或黑屏。客戶回報「開機後第 2 台顯示器無訊號」或「切換 MST 組合後畫面異常」，需要韌體重複做連結訓練，並重新分配 payload，畫面才回到正常。

**根因分析：**
1. Source DUT 跳過 Enum Path Resources 步驟，直接用預設 PBN 分配 payload
2. AUX handler 未鎖住 DPCD 0xF0000 區段，LTTPR 狀態機在 MST 探索期間遷移錯誤
3. 原文把算錯的 link rate 寫成「HBR3 的 5.4 Gbps 而非 UHBR20 的 20 Gbps」。HBR3 與 5.4 Gbps 對不上（待查證），不要把 5.4 Gbps 當成 HBR3，也不要改這兩個數字
4. 原文把漏計的 overhead 寫成 2%，並要把它計入 VC Payload Size。2% 與常見問題約 78 Gbps 的算法對不上（待查證），不要照 2% 去加 payload
5. 第 2 台 Branch Device 的 GUID 未寫入，CSN 處理失敗導致拓樸重置

**修正後現象：** 原文寫依序執行 CTS 4.10.1 序列、AUX 交易完成後更新 LTTPR 計數、把 FEC overhead 計入 VC Payload、每台 device 寫入並驗證 GUID 之後，三台 4K60 同時顯示穩定。FEC 怎麼計入，以及 HBR3 與 5.4 Gbps，兩處都待查證，不要把這段當成已驗證的修正。

## 新人避坑指南

1. **MST 拓樸探索序列不可跳步**：CTS 4.10.1.1–4.10.1.11 每一步都要有 ACK/NACK 回覆確認。寫 code 時用狀態機，不要用 `if-else` 串聯。
2. **LTTPR 計數區段要加鎖**：原文寫 DPCD 0xF0000 one-hot 計數在 AUX transaction 完成後才更新，否則多執行緒／ISR 同時存取會競態。上文程式把讀值加 1，和 one-hot 對不上（待查證），不可照抄。
3. **VC Payload 公式不要背了就抄**：`link_rate × lane_count × 100` 是 VC bandwidth unit 基礎，`pixel_rate × bpp/8` 是資料率，兩者比值乘 64 得 time slots，再做 2/4 symbol alignment。程式把除法寫在乘 64 之前，整數會截斷（待查證），不要照那一行抄。
4. **FEC overhead 別照抄**：原文寫 DPCD 0x00A0h／0x00A1h 確認 FEC 狀態，啟用時 VC Payload 乘 1.02。位址與 1.02 都沒有頁碼，且與常見問題的有效頻寬對不上（待查證精確係數），不要照這組位址或 1.02 去改 payload。
5. **GUID 寫入要驗證回覆**：DPCD 0xF020h–0xF02Fh 寫完要讀回比對，Branch Device 才能正確處理 CSN。
6. **HPD toggle 時機**：MST payload 重新分配後，是否必須強制 HPD 脈衝通知 Host 重讀 EDID？（待查證，建議在 allocate_payload 成功後發送 HPD short pulse）

## 思考題

DP 2.1 MST 環境下，當 Source 發現下游 Branch Device 回報的 PBN 總和超過可用 VC bandwidth 時，正確的 fallback 策略是什麼？（提示：參考 VESA DP 2.1 CTS 4.10.1.10 與 4.10.1.11，答案涉及 stream priority、DSC 啟用與 link rate 降級順序）

<details>
<summary>參考答案方向</summary>
原文依 CTS 4.10.1.10–4.10.1.11 寫：優先降低低優先級 stream 的 resolution／refresh rate、嘗試啟用 DSC（若 sink 支援）、最後才降 link rate（UHBR20→UHBR13.5→UHBR10→HBR3），且要先降 link rate 再降 lane count（次高頻寬規則）。具體實作需查 VESA DP 2.1 CTS PDF 確認優先級定義與 fallback 階梯（待查證），不要把這段順序當成規格。
</details>

## 常見問題

### MST daisy-chain 最多可以掛幾台 4K60 面板？

取決於 link rate × lane count 的總頻寬。原文寫 UHBR20 × 4 lanes = 80 Gbps 原始頻寬，128b/132b 編碼效率約 97%，扣除 FEC overhead 約 78 Gbps 有效。同一篇技術核心把 FEC 另乘 102/100、約 2% 加進 VC Payload，和這裡「約 97% 之後得到約 78 Gbps」對不上（待查證），不要拿 78 Gbps 或 6 路當規格門檻。原文又寫單路 4K60 24bpp 約需 12.5 Gbps（含 blanking），並據此說理論上可支援 6 路，但實際受限於 MST 拓樸深度（原文寫最多 7 層、31 裝置）與 sink 能力。7 層、31 裝置與 12.5 Gbps 都沒有頁碼（待查證）。

### LTTPR 透明模式與非透明模式差在哪？

透明模式下 LTTPR 不修改訊號、只轉發輔助通道（AUX）；非透明模式下 LTTPR 參與 equalization、可調整 PHY 參數。原文寫 UHBR 強制最終進入非透明模式（待查證）。探索序列原文寫：HPD → 讀 F0000h count → 讀 00000h sink caps → 先透明後非透明。這段順序沒有頁碼（待查證），不要照這條順序實作。

### Enum Path Resources 回覆的 PBN 會不會變？

會。當下游 sink 切換解析度／refresh rate／bpp 時，PBN 會改變。原文寫 Source 應處理 CSN（DPCD 0x2000h 區段），重新執行 Enum Path Resources 並重新分配 payload。0x2000h 沒有頁碼（待查證），不要照這個位址實作。

### DPCD 0x111h MSTM_CTRL 三個 bit 分別是什麼？

原文寫 Bit 2 = `MST_EN`（MST 功能啟用）、Bit 1 = `UP_REQ_EN`（Up Request 啟用）、Bit 0 = `UPSTREAM_IS_SRC`（上游為 Source），並說三個都要為 1 才算完整 MST 能力。這組位元配置沒有頁碼（待查證），不要照這三個 bit 寫遮罩。

## 參考資料

[^1]: VESA DisplayPort 2.1 Specification (October 2022), Chapter 2: Link Layer, Section 2.6.4.3.1 - VC Payload Calculation, Section 4.10.1 - MST Source Device Tests. (PDF)
[^2]: VESA DisplayPort 2.1 CTS (Compliance Test Specification), Chapter 4: Source Device MST Tests, items 4.10.1.1 to 4.10.1.21, Chapter 6: MST Source CTS CDF entries. (PDF, VESA website)
[^3]: VESA Tokyo Workshop October 2024 - Supporting Transport of Multiple Streams presentation. (https://vesa.org/wp-content/uploads/2024/10/VESA-Tokyo-Workshop_October-2024.pdf)
[^4]: VESA SF Workshop May 2025 - Stream Transport Headroom Provided by DPv2.x presentation. (https://vesa.org/wp-content/uploads/2025/06/VESA-SF-Workshop_May-2025.pdf)
[^5]: VESA Taipei Workshop October 2025 - DP 2.1 Compliance Tests Update Rev 1.1. (https://vesa.org/wp-content/uploads/2025/10/VESA-Taipei-Workshop_Oct-2025.pdf)
[^6]: DisplayPort 2.1b FAQ, https://www.displayport.org/faq/#tab-displayport-2-1-standard (DisplayPort.org, 2025)
[^7]: AMD DisplayPort 2.1 TX Subsystem Product Guide (PG420), "Enabling MST" and "Payload Bandwidth Management" sections. (https://docs.amd.com/r/en-US/pg420-v-dp-txss2)
[^8]: Linux kernel DP MST driver implementation, dp_mst.c - topology discovery, GUID assignment, and AUX transaction handling. (https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/dp/dp_mst.c)

> **待查證**
>
> 下次研究回合補齊：
> - DP 2.1b 會員規格中，LTTPR 非透明模式進入條件與透明模式切換的精確時序
> - MST Daisy-chain 中，Branch Device 回覆 Enum Path Resources 時的 PBN 更新機制
> - FEC 開啟時，VC Payload Size 調整公式的精確係數（是否為 102/100 或其他值）
> - HPD toggle 時機：在 MST payload 重新分配後，是否要強制 HPD 脈衝通知 Host 重讀 EDID
