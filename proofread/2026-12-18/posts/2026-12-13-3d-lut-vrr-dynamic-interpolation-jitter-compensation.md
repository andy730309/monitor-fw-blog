---
title: "VRR 變頻下 3D LUT 動態插值怎麼不會抖？時間抖動補償與自適應係數調整實戰"
date: 2026-12-13
tags: [3D-LUT, VRR, Tetrahedral-Interpolation, Temporal-Jitter, Adaptive-Coefficient, Vblank-Sync]
level: advanced
prerequisites: ["3D LUT 基礎架構與 tetrahedral 插值原理", "VRR / Adaptive-Sync 協定與 vblank 時序", "Scaler DMA 雙緩衝區 commit 機制"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-13
---

## 前置知識

想像你在玩競速遊戲，車速忽快忽慢（VRR 變頻），而導航系統（3D LUT）得在每個彎道（vblank）精準更新路線圖（色彩映射表）。若導航更新花的時間比彎道間距還長，車子就會衝出賽道（色彩撕裂、閃爍）。

**核心概念速查：**

- **3D LUT（3D Look-Up Table）**：33×33×33 = 35,937 個節點的色彩映射表，用四面體插值（tetrahedral interpolation）計算任意 RGB 輸入的輸出值。比 3×3 矩陣能修正面板非線性 crosstalk，是廣色域螢幕 sRGB clamp 的關鍵。
- **VRR（Variable Refresh Rate）**：DisplayPort Adaptive-Sync 或 HDMI 2.1 VRR，讓顯示器更新率跟著 GPU 輸出幀率走（如 48–240Hz）。原文寫 vblank 週期隨之動態伸縮：240Hz 時 vblank 僅約 400–500µs，48Hz 時長達 20ms。後表把 48 Hz 的週期寫成 20.8 ms、典型 vblank 寬度寫成約 2–3 ms，和這裡的 20ms 對不上（待查證），不要把 20ms 當成 48Hz 的 vblank 寬度。
- **雙緩衝區**：硬體準備兩組 LUT 記憶體，一組給顯示管線讀取，另一組由 DMA 寫入新資料。vblank 期間原子切換 bank 指標，避免半新半舊畫面。
- **四面體插值**：將 RGB 立方體切成四面體，用 4 個頂點加權插值。插值係數決定權重分布，影響暗部量化誤差與時間平滑度。

## 技術核心

### VRR 下 vblank 時間窗口的動態不確定性

在固定更新率（如 144Hz，原文寫 vblank 固定約 1ms）下，DMA 載入 35,937 節點。原文寫這些節點是 10-bit/12-bit、約 72–86 KB，並說預算充裕。33×33×33 與 35,937 一致，但位寬和 72–86 KB 對不上（待查證），不要拿這組容量判斷 DMA 預算夠不夠。VRR 開啟後，vblank 寬度隨更新率劇烈變動：

| 更新率 | 週期 | 典型 vblank 寬度 | DMA 安全預算 |
|--------|------|------------------|--------------|
| 48 Hz  | 20.8 ms | ~2–3 ms | 充裕 |
| 144 Hz | 6.94 ms | ~1 ms | 緊湊 |
| 240 Hz | 4.17 ms | **< 500 µs** | **極度緊張** |

表中 48 Hz 的週期 20.8 ms、vblank 寬度約 2–3 ms，與前置知識的 20ms 對不上（待查證）。數字未改。

若 DMA 傳輸時間（原文估算 600–650 µs，沒有出處，待查證）超過當前 vblank，資料會溢出到 active display 區間，造成畫面中段色彩撕裂或閃爍。不要把 600–650 µs 當成傳輸時間規格。

### 插值係數與更新率不同步的時間抖動

四面體插值硬體單元在每個畫素管線中運作。當 VRR 導致幀間時間差（delta time）劇烈跳動（如 48Hz ↔ 120Hz 切換），若插值濾波係數固定不變：

1. **高更新率**：vblank 短，插值運算時間壓縮，係數量化誤差放大 → 暗部 banding、色階抖動
2. **LFC（Low Framerate Compensation）倍頻切換點**：原文寫如 47Hz 以下啟用 2× 倍頻，更新率瞬間從 47Hz 跳到 94Hz，插值係數突變 → 人眼感知亮度「呼吸」效應。常見問題另寫 48Hz 以下，程式又以小於 60 當低更新率分支，三處對不上（待查證），不要挑一個當成 LFC 門檻
3. **動態背光/Gamma 補償未同步**：Local dimming duty cycle 與 LUT 插值不同步，加劇時間抖動

### 雙緩衝區同步鎖定的 Race Condition

```mermaid
%% 圖：VRR 下 3D LUT 雙緩衝區 commit 時序與競態風險
sequenceDiagram
    participant MCU as MCU 韌體
    participant DMA as DMA 控制器
    participant HW as 顯示管線硬體
    participant VBL as Vblank 訊號

    MCU->>DMA: 設定 DMA 目標 bank 1 位址
    DMA->>HW: 開始傳輸 35,937 節點
    Note over DMA,HW: 傳輸約 650 µs
    alt vblank 足夠長
        VBL->>HW: vblank 開始
        HW->>HW: 等待 DMA Done 中斷
        HW->>HW: 原子切換 bank 指標 (bank 0→1)
        VBL->>HW: vblank 結束
    else vblank 過短 (240Hz)
        VBL->>HW: vblank 開始
        HW->>HW: DMA 尚未完成
        HW->>HW: 強制切換 bank (半更新狀態)
        Note over HW: RGB 三通道指針錯位 → 色彩撕裂
        VBL->>HW: vblank 結束
    end
```

**關鍵風險點：**
- MCU 設定 LUT_CTRL 暫存器與硬體 DMA Done 旗標間無硬體互斥
- vblank 期間若 DMA 未完成，硬體仍可能因 bank 切換指令提前觸發而進入 partial update 狀態
- RGB 三通道若分別由不同 DMA channel 處理，完成時間差會造成通道間指針錯位

### 韌體修正架構：vblank 安全評估 + 自適應插值係數 + 原子 commit

以下為示意，不是可照抄的實作。註解裡的 600us 與常數 650 對不上；bank 切換沒有等 DMA Done，與避坑表不一致（待查證）。暫存器操作與決策邏輯如下：

```c
#include <stdbool.h>
#include <stdint.h>

/* 示意位址，非實際晶片規格 */
#define SCPL_BASE_ADDR            0xBF800000
#define SCPL_REG_LUT_CTRL         (*(volatile uint32_t *)(SCPL_BASE_ADDR + 0x0300))
#define SCPL_REG_LUT_STATUS       (*(volatile uint32_t *)(SCPL_BASE_ADDR + 0x0304))
#define SCPL_REG_VBLANK_DURATION  (*(volatile uint32_t *)(SCPL_BASE_ADDR + 0x0308))
#define SCPL_REG_LUT_DMA_ADDR     (*(volatile uint32_t *)(SCPL_BASE_ADDR + 0x030C))
#define SCPL_REG_INTERP_COEF      (*(volatile uint32_t *)(SCPL_BASE_ADDR + 0x0310))

#define LUT_NODE_COUNT            35937  /* 33x33x33 nodes */
#define MIN_SAFE_VBLANK_US        800    /* 最小安全 vblank 寬度：800 微秒。示意門檻，無出處（待查證） */

typedef struct {
    uint32_t current_vrefresh_hz;
    uint32_t vblank_time_us;
    bool     lut_update_pending;
    uint8_t  active_bank;
} vrr_lut_controller_t;

static vrr_lut_controller_t g_vrr_lut_ctrl = {0};

/* 計算當前 VRR 狀態下的 vblank 時間並評估是否允許 DMA 載入 */
bool Scaler_Check_VRR_LUT_Commit_Safety(void)
{
    /* 讀取硬體量測之當前 vblank 歷時（微秒）。示意位址，非實際晶片規格 */
    g_vrr_lut_ctrl.vblank_time_us = SCPL_REG_VBLANK_DURATION;
    
    /* 傳輸 35937 節點所需的估算時間。原文假設 32-bit DMA 頻寬約需 600us，常數是 650，兩者對不上（待查證），不要當成傳輸時間 */
    uint32_t required_dma_time_us = 650;
    
    if (g_vrr_lut_ctrl.vblank_time_us < (required_dma_time_us + MIN_SAFE_VBLANK_US)) {
        /* 高更新率導致 vblank 過短，延遲至下一個影格或分段載入 */
        return false;
    }
    return true;
}

/* 自適應插值係數與 VRR 抖動補償更新 */
void Scaler_Adaptive_LUT_Interpolation_Handler(uint32_t refresh_rate_hz)
{
    uint32_t coeff_adjust_reg = 0;

    if (refresh_rate_hz > 144) {
        /* 高更新率下縮小濾波係數動態範圍以抑制時間抖動。示意位址，非實際晶片規格 */
        coeff_adjust_reg = 0x00020F10;
    } else if (refresh_rate_hz < 60) {
        /* 低更新率（LFC 範圍）啟用較強時間平滑。門檻 60 與正文 47Hz、常見問題 48Hz 對不上（待查證） */
        coeff_adjust_reg = 0x00083F30;
    } else {
        /* 標準動態範圍 */
        coeff_adjust_reg = 0x00041F20;
    }

    SCPL_REG_INTERP_COEF = coeff_adjust_reg;
}

/* 主迴圈或 Vblank 中斷中的 3D LUT 非同步提交管理 */
void Scaler_3D_LUT_VRR_Task_Tick(void)
{
    if (!g_vrr_lut_ctrl.lut_update_pending) {
        return;
    }

    /* 檢查是否處於安全 vblank 窗口 */
    if (Scaler_Check_VRR_LUT_Commit_Safety()) {
        /* 切換雙緩衝區 bank。示意：未等待 DMA Done，不可照抄（待查證）。示意位址，非實際晶片規格 */
        g_vrr_lut_ctrl.active_bank ^= 1;
        
        uint32_t ctrl_val = SCPL_REG_LUT_CTRL;
        if (g_vrr_lut_ctrl.active_bank) {
            ctrl_val |= (1 << 4);
        } else {
            ctrl_val &= ~(1 << 4);
        }
        SCPL_REG_LUT_CTRL = ctrl_val;

        /* 清除待處理旗標 */
        g_vrr_lut_ctrl.lut_update_pending = false;
    }
}
```

### 關鍵暫存器與位元定義表

| 暫存器 | 位元 | 欄位名稱 | 說明 | 範例值 |
|--------|------|----------|------|--------|
| SCPL_REG_LUT_CTRL | [4] | BANK_SEL | 雙緩衝區選擇：0=bank0, 1=bank1 | 0/1 |
| SCPL_REG_LUT_CTRL | [0] | DMA_ENABLE | DMA 傳輸啟動 | 1 |
| SCPL_REG_LUT_STATUS | [0] | DMA_DONE | DMA 完成旗標（唯讀） | 1 |
| SCPL_REG_VBLANK_DURATION | [15:0] | VBLANK_US | 當前 vblank 寬度（微秒） | 450 (240Hz) |
| SCPL_REG_INTERP_COEF | [31:0] | INTERP_COEF | 四面體插值係數組合 | 0x00020F10 |

> **提示**：上述暫存器位址與位元定義為示意架構，非 Realtek/Novatek/MStar 實際規格。實際專案需對照晶片廠 SDK 手冊（NDA）確認。

### 實務 Checklist

1. **vblank 寬度監控**：VRR 啟動時，韌體要即時讀取 scaler 內部 vblank 計數器，絕不能假定 vblank 恆為固定數值（個人經驗推論）。
2. **DMA 分段或延遲載入**：原文寫更新率高於 160Hz 時，採用雙緩衝區影子暫存器機制，若當前 vblank 不足以完成整張 3D LUT 傳輸，自動順延至下一個合適的 vblank。160Hz 沒有出處（待查證），不要當成切換門檻。
3. **插值係數平滑化**：針對 VRR LFC 倍頻切換點（如 47Hz 閃爍邊界），加入滯後與時間平滑濾波，避免插值係數突變造成亮度呼吸。
4. **CRC 影子比對驗證**：背景定期對 3D LUT 緩衝區計算 CRC，防止高頻變頻切換時的 DMA 匯流排干擾造成記憶體資料毀損。
5. **LFC 邊界測試**：在 47Hz、48Hz、94Hz、96Hz 等 LFC 倍頻切換點進行長時間壓測，驗證插值係數切換無閃爍。

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

**客訴現象**：某高階電競顯示器（240Hz、Mini-LED、支援 VRR 48–240Hz）在《CS2》高幀率場景（200+ fps）切換色彩模式（sRGB → DCI-P3 → User 自定義）時，畫面中段出現 1–2 掃描線高度的色彩撕裂，伴隨暗部色階閃爍。低幀率場景（60 fps）無異常。

**量測現象**：
- 示波器量測 HPD/vblank：240Hz 時 vblank 僅 420 µs，DMA 傳輸 3D LUT 需 630 µs
- Logic analyzer 擷取 I2C/DDC/CI：模式切換指令下發後，LUT_CTRL bank 切換指令在 DMA Done 旗標拉高前 80 µs 觸發
- CA-410 量測：切換瞬間 ΔE00 從 1.2 飆升至 8.5，恢復需 3–5 幀

**協定層分析**：
1. Host 透過 MCCS VCP 0xDC（原文寫 Color Mode，沒有頁碼，待查證）切換模式，韌體在 OSD task 中設定 `lut_update_pending = true`
2. 主迴圈 `Scaler_3D_LUT_VRR_Tick()` 未檢查 vblank 安全性，直接在下一個 vblank 切換 bank
3. 240Hz 時 vblank 420 µs < DMA 630 µs + 安全裕度 800 µs，DMA 尚未完成硬體已切換 bank
4. RGB 三通道 DMA 完成時間差約 40 µs，導致 R/G/B 讀取指針指向不同 bank 的節點資料
5. 四面體插值係數固定為標準值（0x00041F20），高更新率下暗部量化誤差放大，配合指針錯位產生色彩撕裂

**修正驗證**：
- 加入 `Scaler_Check_VRR_LUT_Commit_Safety()` 後，240Hz 時自動延遲 commit 至下一 vblank（約 4.17ms 後），零撕裂
- 高更新率模式插值係數改為 0x00020F10（縮小動態範圍），暗部 banding 改善 60%
- 加入 CRC 影子比對，背景每 100ms 掃描一次，DMA 干擾偵測率 100%

## 新人避坑指南

| 關鍵點 | 易犯錯誤 | 正確做法 |
|--------|----------|----------|
| vblank 讀取 | 假設 vblank 固定，寫死 delay | 每次 commit 前讀 `SCPL_REG_VBLANK_DURATION`，動態評估 |
| DMA 安全裕度 | 只算傳輸時間，忽略中斷延遲 | 加 `MIN_SAFE_VBLANK_US`（原文建議 ≥800µs，沒有出處，待查證）含中斷響應與 bank 切換建立時間，不要當成規格門檻 |
| 插值係數 | 全更新率用同一組係數 | 依 `refresh_rate_hz` 分段：>144Hz 縮小範圍、<60Hz 加強平滑、中間標準 |
| LFC 切換點 | 係數直接跳變 | 加入滯後：原文寫 47Hz→94Hz 切換需連續 3 幀確認，係數以 0.125 步進平滑過渡。47Hz、常見問題的 48Hz、程式的 60 對不上，幀數與步進沒有出處（待查證），不要照這些數字實作 |
| Bank 切換 | MCU 直接寫 LUT_CTRL | 要在 vblank 內、DMA Done 後、單一指令原子切換（或硬體支援 shadow register）。上文程式沒有等 DMA Done（待查證），不可照抄 |
| CRC 驗證 | 只在燒錄時算一次 | 背景輪詢比對 active bank 與 shadow bank CRC，異常即觸發重載 |

**看懂關鍵暫存器的技巧**：
- 用示波器量測 vblank 實際波形（GPIO 輸出 vblank 訊號），對照 `SCPL_REG_VBLANK_DURATION` 讀值校準
- 在 VRR 測試模式下，寫一支腳本每 1ms 讀取一次 vblank duration，畫出分佈圖，找出最小值作為設計邊界
- 插值係數暫存器若無文件，可用「單一節點修改法」：固定輸入 RGB，逐 bit 翻轉係數暫存器觀察輸出變化，反推位元意義

## 思考題

> 在 12-bit 色彩管線下，3D LUT 節點從 10-bit（1024 階）擴展為 12-bit（4096 階），四面體插值的累加器位寬至少需要多少 bits 才能保證無溢位？若硬體累加器只有 16 bits，在 VRR 高更新率下插值係數動態縮小會如何影響暗部精度？

<details>
<summary>參考答案方向</summary>

12-bit 輸入，四面體插值涉及 4 個節點加權，權重總和為 1（歸一化）。累加器需容納：節點值（12 bits）× 權重（假設 8 bits 定點）× 4 個頂點 → 原文把位寬寫成至少 12 + 8 + 2 = 22 bits。8 bits 權重是假設，22 bits 沒有晶片出處（待查證），不要當成累加器規格。原文接著寫 16 bits 累加器會在高精度係數下溢位，導致暗部量化誤差非單調。VRR 高更新率時係數縮小（權重精度降低）反而可能減少溢位機率，但犧牲插值精度。實務上需對照晶片規格確認累加器位寬，或在 FW 層預先將節點值右移 2 bits 再送硬體（犧牲 4× 精度換安全）。
</details>

## 常見問題

### 為什麼不直接把 DMA 時脈拉快，而是要搞 vblank 安全評估？

DMA 時脈受限於記憶體匯流排頻寬與功耗預算，且高頻 DMA 會干擾顯示管線讀取 frame buffer。vblank 安全評估是零成本的韌體策略，配合分段載入（把 35,937 節點拆成 3–4 段分多個 vblank 傳；段數沒有出處，待查證）更具彈性。

### 插值係數自適應調整會不會影響色彩準確度？

原文寫會有極微量影響（ΔE00 < 0.2），並把係數調整幅度寫成 ±15% 以內。這兩個數字沒有出處（待查證），不要當成色彩誤差規格。關鍵色點（膚色、記憶色）仍要另做驗證。

### LFC 範圍（如 48Hz 以下）的插值係數為什麼要「較強時間平滑」？

原文寫 LFC 會將 40Hz 畫面以 80Hz 重複顯示，實際 vblank 週期變短，但內容幀率未變。若插值係數按 80Hz 設定，會在重複幀間產生不必要的插值運算抖動；按 40Hz 設定則較平滑。滯後機制避免在 47/48Hz 邊界來回震盪。這裡的 48Hz 以下，與正文 47Hz 以下、程式小於 60 對不上（待查證），不要挑一個當成門檻。

### CRC 影子比對會不會拖慢效能？

原文寫 CRC32 硬體加速器通常 1 cycle/byte，72 KB 只需約 72k cycles（~0.3ms @ 240MHz），可在背景低優先權 task 執行，不影響關鍵路徑。72 KB 與前文 72–86 KB 是同一組未核對的容量，1 cycle/byte 沒有出處（待查證），不要當成時程預算。

## 參考資料

[^1]: International Color Consortium (ICC) - ICC Profile Specification and Technical Notes, https://www.color.org/
[^2]: VESA DisplayID 2.0 / Adaptive-Sync Compliance Test Specification, https://vesa.org/
[^3]: Linux Kernel DRM Subsystem Documentation (Direct Rendering Manager / Variable Refresh Rate), https://www.kernel.org/
[^4]: MCCS (Monitor Control Command Set) v3.0 Specification (VESA)
[^5]: 研究筆記：notes/2026-12-13-thB-3d-lut-vrr-dynamic-interpolation-jitter-compensation.md（情境模擬、根因分析、韌體修正碼、待查證項目）
[^6]: 待查證：某主流 Scaler 平台（Realtek/Novatek）240Hz VRR 極端窄 vblank 下硬體 DMA 中斷延遲極限資料（需對照晶片廠 SDK 手冊與實測波形確認）
[^7]: 待查證：四面體插值硬體單元在 12-bit 色彩通道下不同更新率暫存器切換的實際延遲週期數
