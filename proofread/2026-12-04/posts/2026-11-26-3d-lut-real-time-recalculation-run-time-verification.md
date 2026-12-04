---
title: "3D LUT 實時重算與 Run-time 驗證：VRR 下的 vblank 時序、雙 Bank 切換與 DSC 協同"
date: 2026-11-26
tags: [3D LUT, VRR, vblank, DSC, color pipeline, run-time verification]
level: advanced
prerequisites: ["3D LUT 動態插值與模式切換：多模式 LUT 載入時序、插值方法與 vblank commit", "3D LUT 硬體加速與 DMA 遷移：多核心並行 LUT 更新、DMA commit 時序與 race condition 避免", "Overdrive table 與 VRR 下的 variable overdrive", "Local dimming 演算法與 halo/blooming 抑制"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-26
---

## 前置知識

3D LUT（三維查找表）是顯示器色彩管線的核心組件，負責將輸入 RGB 值映射到面板所需的輸出值，實現色域限制、Gamma 修正、白平衡調整等功能。在固定更新率下，LUT 載入通常發生在模式切換時的 vblank 期間，有固定的時間預算。

但開啟 VRR（Variable Refresh Rate）後，情況變得複雜：refresh rate 在 48–144 Hz 之間動態變化，vblank 時長隨之波動（60 Hz 約 16.67 ms、48 Hz 約 20.83 ms）（待查證：前後敘述不一致）。若 LUT 重算與載入時間超過當前 vblank 窗口，畫面就會出現「半新半舊」的中間狀態，使用者會看到色溫偏移（Δu'v' ≈ 0.025）與暈後感。

更棘手的是，現代顯示器常同時啟用 DSC（Display Stream Compression）。DSC 的 prefill 階段也需要 vblank 期間的 memory bandwidth。若 3D LUT 載入與 DSC prefill 爭奪頻寬，會導致畫面壓縮錯誤，甚至觸發 VESA CTS 測試失敗。

本文將拆解：如何在 VRR 下精確計算 vblank 預算、雙 Bank 原子切換機制、DSC 協同設計、以及 Run-time 驗證流程。

---

## 技術核心

### VRR 下的 vblank 時間預算模型

在固定更新率下，vblank 時長是常數。VRR 開啟後，每幀的 vblank 時長公式為（待查證）：

```
vblank_us = (V_total - V_active) × (1 / refresh_rate) × 1_000_000
```

其中 `V_total` 與 `V_active` 可從 EDID/DTD 或 DPCD 0x11004（MaxFrameRate 相關欄位）取得。實務上必須用邏輯分析儀或 `ddcutil dump` 實測各 refresh rate 下的實際 vblank，規格值往往比實測值樂觀。

**關鍵判斷邏輯**：

```c
/* 示意：檢查當前 vblank 是否足夠進行 LUT load
 * 非實際晶片規格：僅說明邏輯架構
 * 參考來源：Linux kernel drm/i915/scaler, CTA-861 J, VESA DSC 1.2a
 */
bool check_lut_load_window(void)
{
    uint32_t refresh_rate = get_current_refresh_rate();      // 讀取 DPCD 0x11004 或同等欄位
    uint32_t vblank_us    = calculate_vblank_us(refresh_rate); // 依規格算出
    uint32_t lut_load_us  = estimate_lut_load_latency();     // 根據 LUT 規模估算

    /* 保留 1 ms 安全邊界：DSC prefill、OSD 更新、背光 PWM 同步都要搶這段時間 */
    if (lut_load_us > vblank_us - 1000) {
        return false; // 需要排程至下一個安全的 vblank
    }
    return true;
}
```

> **提示**：LUT size 取捨直接影響 `lut_load_us`。17×17×17 truncated LUT 約 4,913 entries，256×256×256 full LUT 約 16.7M entries。VRR 開啟時，優先用 17³ 配合 tetrahedral 插值；必須用 256³ 時，須證實 vblank > 20 ms（以 60 Hz 為例），否則會吃進 active video 區間（待查證：前後敘述不一致）。

### 雙 Bank 原子切換與 CRC 驗證

單 Bank 寫入最大的風險是「寫一半被讀走」。解法是雙 Bank（Bank A / Bank B）配合 vblank 原子切換：

```c
/* 示意：VRR 狀態下的 LUT load 程式碼片段
 * 非實際晶片規格：僅說明邏輯架構
 */
void vrr_safe_lut_load(const uint16_t *new_lut, uint32_t lut_size)
{
    /* 1. 檢查當前 vblank 是否足夠 */
    if (!check_lut_load_window()) {
        wait_for_next_safe_vblank();  // 延後到下一個安全窗口
    }

    /* 2. 寫入非作用 Bank（假設當前作用 Bank A，寫入 Bank B） */
    scaler_write_lut_to_bank(new_lut, lut_size, BANK_B);

    /* 3. CRC 驗證寫入完整性 */
    uint32_t crc = calculate_crc32(new_lut, lut_size);
    if (crc != read_bank_crc(BANK_B)) {
        /* CRC 不符：保留作用 Bank A，標記重試 */
        mark_lut_load_retry();
        return;
    }

    /* 4. 等待 vblank 邊緣，單一 commit 切換 Bank pointer */
    wait_for_vblank_start();
    set_active_lut_bank(BANK_B);  // 示意暫存器，非實際晶片規格

    /* 5. 只有在 DSC prefill 就緒時才標記成功 */
    if (dsc_prefill_ready()) {
        mark_lut_load_success();
    } else {
        /* DSC 未就緒：回退至安全模式，保留舊 Bank */
        fallback_to_safe_lut_mode();
    }
}
```

**關鍵點**：
- 寫入與 commit 分離：寫入可跨多個 vblank（大 LUT 分批），commit 必須在單一 vblank 內完成
- CRC 驗證在 commit 前，失敗不切換
- DSC prefill 就緒是成功的必要條件，否則回退

### DSC Prefill 與 LUT Load 的頻寬協同

DSC 1.2a 規範中，prefill 階段需在 vblank 期間將足夠的壓縮資料填入 line buffer，才能在 active video 開始時正常輸出。若 3D LUT 透過 DMA 佔用 memory bus，DSC prefill 可能來不及完成。

實務對策：
1. **時序錯開**：LUT load 安排在 vblank 早期，DSC prefill 晚期（或反向，視 scaler 架構而定）
2. **優先級仲裁**：在 scaler 內部 bus arbiter 給 DSC prefill 最高優先級，LUT DMA 次之
3. **回退機制**：DSC prefill 未就緒時，LUT load 判定失敗，下一幀重試

```c
/* 示意：DSC prefill 就緒檢查
 * 非實際晶片規格
 */
bool dsc_prefill_ready(void)
{
    /* 讀取 DSC 狀態暫存器：prefill_done bit */
    uint32_t status = read_reg(DSC_STATUS_REG);  // 示意地址，非實際晶片規格
    return (status & DSC_PREFILL_DONE) != 0;
}
```

> **待查證**：具體的 bus arbiter 設定值、DSC prefill 所需的最小 vblank 時長，需參考 scaler 晶片（Realtek RTD、Novatek、MStar）NDA 文件與 VESA DSC 1.2a 完整規格。

### 色域切換時的 CSC Matrix 與 LUT 同步更新

當使用者在 OSD 切換 sRGB ↔ DCI-P3 時，必須**同步**更新：
1. CSC matrix（色彩空間轉換矩陣）
2. 3D LUT base address（指向新色域的 LUT）
3. Gamma LUT（若 Gamma 曲線隨色域變化）

若只更新 LUT 而未重新啟動 scaler pipeline，舊 CSC matrix 會搭配新 LUT，產生錯誤的色彩輸出。正確流程：

```c
void colorspace_switch_pipeline(colorspace_t target_cs)
{
    /* 1. 準備新參數（非作用 Bank） */
    const csc_matrix_t *new_csc = get_csc_matrix(target_cs);
    const uint16_t *new_lut = get_3d_lut(target_cs);

    /* 2. 寫入新 CSC matrix 到影子暫存器 */
    write_csc_shadow_registers(new_csc);

    /* 3. 寫入新 LUT 到非作用 Bank */
    vrr_safe_lut_load(new_lut, LUT_SIZE);

    /* 4. vblank 邊緣：原子切換 CSC + LUT bank pointer */
    wait_for_vblank_start();
    commit_csc_and_lut_bank();  // 單一暫存器寫入觸發雙重切換
}
```

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

**現象**：某 27 吋 4K144 Mini-LED 顯示器，開啟 VRR（48–144 Hz）並切換 HDR 模式時，使用者回報「畫面偶爾閃一下怪色，色溫偏冷約 500 K，持續約 1–2 幀」。

**量測現象**：
- CA-410 量測 Δu'v' ≈ 0.025，ΔE00 瞬間飆升至 8.0 以上
- 發生頻率：VRR 範圍內 48–60 Hz 切換時最明顯
- 關閉 VRR 或固定 144 Hz 時不發生

**協定層分析**：
1. 追蹤 DPCD 0x11004 發現 refresh rate 從 60 Hz 降至 48 Hz 時，vblank 從 1.2 ms 變長至 2.1 ms（理論值），但實測 vblank 只有 1.8 ms（前 porch 變動）（待查證：前後敘述不一致）
2. 3D LUT 為 256³ full LUT，DMA 傳輸需 2.3 ms，超過實測 vblank
3. 同時 DSC prefill 需 0.8 ms，兩者加總 3.1 ms > 1.8 ms
4. 韌體原本邏輯：`if (frame_period > lut_load_time) load_now()` —— **把 frame period 當成 vblank**，這是根因

**修正後結果**：
- 改用實測 vblank 減 1 ms 安全邊界判斷
- 256³ LUT 改為分批載入（每 vblank 1/4），配合雙 Bank
- VRR 48–60 Hz 區間強制降級至 17³ LUT + tetrahedral 插值
- Δu'v' 從 0.025 降至 < 0.005，ΔE00 尖峰從 8.0 降至 1.2

---

## 新人避坑指南

| 關鍵點 | 易犯錯誤 | 正確做法 |
|--------|----------|----------|
| vblank 取得 | 直接用 `1/refresh_rate` 當 vblank | 必須實測或從 DPCD/EDID 讀取 V_total、V_active 計算，並扣除前 porch 變動量 |
| LUT size 選擇 | VRR 開著仍用 256³ full LUT | VRR 區間優先 17³ + 插值；256³ 僅在 vblank > 20 ms 且 DSC 關閉時使用（待查證：前後敘述不一致） |
| 寫入與切換 | 寫入 LUT 立即切換 bank pointer | 雙 Bank：寫入非作用 Bank → CRC 驗證 → vblank 邊緣原子切換 |
| DSC 協同 | 忽略 DSC prefill 頻寬需求 | LUT load 排程前檢查 `dsc_prefill_ready()`，失敗重試 |
| 色域切換 | 只換 LUT、忘記同步 CSC matrix | CSC matrix、LUT base address、Gamma LUT 三者同一 vblank 原子提交 |
| 量測驗證 | 只量固定更新率下的 ΔE | 必須在 VRR 切換期間（48↔60↔100↔144 Hz）連續量測 ΔE00/Δu'v' |

**關鍵暫存器/訊號線**（示意，需對照實際晶片 datasheet）：
- DPCD 0x11004：MaxFrameRate / 當前 refresh rate 回報
- Scaler LUT Bank Select Register：控制 Bank A/B 切換
- DSC Status Register：prefill_done、buffer_level
- DDC/CI VCP 0x95：LUT load command（MCCS 定義）

---

## 思考題

**問題**：在 VRR 範圍下限（如 48 Hz）時，vblank 理論上最長，為何反而最容易出現 LUT load 失敗？

<details>
<summary>點擊展開提示方向</summary>

提示：考慮前 porch 變動、DSC prefill 與 LUT DMA 的頻寬競爭、以及 scaler 內部時序邊界條件。答案不在本文，請查閱 VESA DSC 1.2a 規格與 scaler 晶片應用筆記。
</details>

---

## 常見問題

### Q1：為什麼不直接在 VRR 關閉時才允許 LUT 重算？
A：使用者期望在 VRR 開啟時也能切換色域模式（如遊戲中切 sRGB/DCI-P3）、啟用 HDR、調整色溫。禁止 VRR 期間換模式會嚴重降低使用體驗，且現代遊戲主機/PC 都預期 VRR 下支援模式切換。

### Q2：17³ LUT 配合 tetrahedral 插值真的能達到 ΔE < 2 嗎？
A：在大多數色域內可行，但在高飽和度邊界（如 BT.2020 紅/綠 primary 附近）插值誤差會放大。實務上需針對面板特性在邊界區域加密節點，或採用 33³ LUT 作為折衷。

### Q3：DSC prefill 失敗會有什麼可見症狀？
A：畫面出現綠條、亂碼、或整畫面凍結。VESA CTS 的 DSC 測試項會直接判定 FAIL。在開發階段若看到 VRR 切換時畫面異常，優先檢查 DSC prefill 與 LUT load 的時序衝突。

### Q4：雙 Bank 機制需要多少額外 SRAM？
A：2× LUT size。對 17³ LUT（4,913 entries × 3 ch × 2 bytes ≈ 57 KB）（待查證：前後敘述不一致）影響不大；256³ LUT（16.7M entries × 3 ch × 2 bytes ≈ 96 MB）通常超過 scaler 內部 SRAM，需用外部 DRAM 做 shadow buffer，再由 DMA 搬運到內部 SRAM，這又引入額外延遲。

---

## 參考資料

[^1]: VESA Display Stream Compression 1.2a Standard — DSC prefill stage 與 vblank 關係的官方定義（PDF 頁碼待查證，需會員下載）
[^2]: CTA-861 J: A DTV Profile for Uncompressed High Speed Digital Interfaces (October 2025, CTA) — 3D LUT 與 CSC matrix 同步更新需求
[^3]: Linux kernel drm/i915/scaler source code (公開 Git, 2024-2025) — `check if vblank is sufficient for dsc prefill` 邏輯與 scaler LUT load 時序實作
[^4]: Blur Busters Forums: "Complexity Of Overdrive for Variable Refresh Rate (G-SYNC, FreeSync)" (2020-06-23) — VRR overdrive LUT operation、frametime-dependent overdrive、17×17 vs 256×256 LUT trade-off
[^5]: EIZO ColorEdge CG2400S Review (2025-07-01, EIZO) — 硬體 calibration 與 3D LUT real-time recalculation 在硬體層面的實作細節
[^6]: KTC Blog: "Why Does Adaptive Sync Flicker Vary Between Firmware Releases?" (2026-06-03) — Firmware 變更對 VRR 行為、overdrive table、gamma tracking 的影響分析
[^7]: HDMI 2.1b Specification (HDMI LA, 2024) — FRL rate mismatch 與 SCDC 狀態機對 LUT load 時序的影響（部分需 NDA 文件）
[^8]: VESA DisplayPort 2.1 Standard — DPCD 0x11004 等 VRR 相關欄位定義（需會員下載）

> **注意**：標註「待查證」的規格細節（如具體暫存器位址、DSC prefill 最小 vblank 需求、scaler 晶片內部 bus arbiter 設定），請以手邊 NDA 文件與官方規格為準。本文僅依公開資訊推演邏輯架構。
