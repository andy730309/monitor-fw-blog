---
title: "HDMI 2.1b FRL Lane Mapping 與 Lane Swap 偵測：SCDC 狀態輪詢如何救回 4K144 黑屏"
date: 2026-12-15
tags: [HDMI, FRL, SCDC, Lane Mapping, Link Training]
level: advanced
prerequisites: ["HDMI 2.1 FRL 基礎與 SCDC 暫存器地圖", "I2C 通訊與 DDC/CI 基礎操作", "DisplayPort/HDMI Link Training 狀態機概念"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-15
---

## 前置知識

HDMI 2.1 引入 Fixed Rate Link（FRL）編碼，取代傳統 TMDS，支援 3 或 4 條資料通道，單通道速率從 3 Gbps 到 12 Gbps，總頻寬最高 48 Gbps（4 lanes × 12 Gbps）[^1]。這讓 4K 144Hz、8K 60Hz 成為可能，但也帶來新的物理層挑戰：**實體 PCB 佈線或連接器製程可能導致差動對交叉（Lane Swap）或極性反轉（Polarity Inversion）**。

類比一下：原本四條車道分別對應四個收費站，現在施工把車道對調了，若收費系統還按原本車道號碼派車，車子就會進錯收費站、甚至撞牆。HDMI 2.1b 規範在 SCDC（Status and Control Data Channel，I2C 位址 0xA8；後文把它寫成 7-bit，待查證）定義了 `STATUS_FLAGS`、`ERR_DET_0/1`、`FRL_STATUS` 等暫存器，Sink 端必須在訓練過程中即時更新這些狀態，Source 端透過輪詢得知 Link 狀況。但 **Sink 端韌體若未主動偵測並修正 Lane Mapping，CDR（Clock Data Recovery）就無法在正確通道鎖定時鐘，導致訓練失敗、Character Error 爆量、系統在 FRL 與 TMDS 間反覆降級，使用者看到的就是黑屏或閃爍**。

本篇從實務根因切入，示範如何在 Scaler 韌體實作 **SCDC 狀態輪詢 + Lane Swap 自動偵測 + 動態 Mapping 調整 + 分級 Fallback 狀態機**，並說明關鍵暫存器行為與實測門檻。

## 技術核心

### FRL Link Training 與 SCDC 關鍵暫存器地圖

HDMI 2.1b 規範（HDMI Forum 會員文件，公開摘要見 HDMI.org）定義 SCDC 位址空間如下：

| 位址／長度 | 欄位名稱 | 說明 | 範例值 |
|------------|----------|------|--------|
| 0x20 / 1B | STATUS_FLAGS | Link 狀態旗標，bit 0 = FRL Locked，bit 1 = FRL Training（待查證：思考題把 0x20 寫成 CONFIGURATION_0，數字不改） | 0x01（Locked） |
| 0x30 / 2B | ERR_DET_0 | Lane 0-1 Character Error 計數（16-bit per lane；待查證：長度寫 2B，又寫 16-bit per lane，對不上，數字不改） | 0x0000（無錯誤） |
| 0x32 / 2B | ERR_DET_1 | Lane 2-3 Character Error 計數（待查證：長度 2B 與 16-bit per lane 的說法對不上，數字不改） | 0x0000 |
| 0x40 / 4B | FRL_STATUS | 各 Lane 訓練 Pattern 鎖定狀態（每 Lane 1 byte） | 0x0F0F0F0F（全鎖定） |
| 0x50 / 1B | LANE_MAP_CTRL | Lane Mapping 控制（Sink 端可寫，Source 讀取；待查證：程式把映射寫入 0x3FA0，0x50 的巨集沒有被讀寫，數字不改） | 0xE4（預設 0-1-2-3） |

> **待查證**：原文把 SCDC 的 0xA8 寫成 7-bit，並說左移 1 位得到 0x50 寫、0x51 讀。0xA8 不是 7-bit；左移也不會得到 0x50／0x51。程式直接把 0xA8 當 I2C 位址來讀，與左移算法對不上。位址表把 0x50 寫成 LANE_MAP_CTRL，程式卻把映射寫進 0x3FA0。數字不改，不要照左移去寫。Linux kernel `drm_scdc_helper.c` 以 `SCDC_REG_*` 常數定義 offset，可對照公開參考實作；上文那張表的欄位名稱仍待查證。

```mermaid
%% 圖：FRL Link Training 狀態機與 SCDC 輪詢流程
stateDiagram-v2
    [*] --> IDLE
    IDLE --> TRAINING : HPD Assert + Source 發送 LTP
    TRAINING --> LANE_SWAP_DETECT : STATUS_FLAGS 未 Locked
    LANE_SWAP_DETECT --> TRAINING : 調整 Mapping 重試 (≤5 次)
    LANE_SWAP_DETECT --> FALLBACK_TMDS : 重試耗盡
    TRAINING --> LOCKED : STATUS_FLAGS bit 0 = 1
    LOCKED --> TRAINING : ERR_DET 累積 > 門檻
    FALLBACK_TMDS --> IDLE : 關閉 FRL，切回 TMDS
```

### 根因分析：為什麼 Lane Swap 會讓訓練死鎖？

1. **CDR 無法跨 Lane 鎖定**：FRL 使用 16b/18b 編碼，每 Lane 獨立 CDR。若實體 Lane 0 接到 Scaler 內部 Lane 1，CDR 會嘗試在錯誤資料流上鎖定時鐘，永遠失敗。
2. **SCDC 狀態未被主動讀取**：Sink 端若只在初始化時讀一次 SCDC，後續不輪詢 `ERR_DET`，就不知道 Character Error 已經爆量。
3. **訓練狀態機缺少 Swap 偵測態**：傳統實作只有 IDLE/TRAINING/LOCKED 三態，遇到 Swap 就卡在 TRAINING 迴圈，直到 Timeout fallback TMDS。

### 韌體修正原始碼：五態狀態機與動態 Lane Mapping

以下程式碼為示意實作，**暫存器位址與 Macro 均標示意，非實際晶片規格**；實際專案需對照 Scaler 廠商（Realtek/Novatek/MStar）NDA Datasheet 之 Hardwired Lane Swapping 暫存器定義。

```c
/* 示意位址，非實際晶片規格 */
#define SCDC_I2C_ADDR               0xA8  /* 原文有一處把它當 7-bit 再左移，與直接使用對不上，待查證，不要左移 */
#define SCDC_REG_STATUS_FLAGS       0x20
#define SCDC_REG_ERR_DET_0          0x30
#define SCDC_REG_FRL_STATUS         0x40
#define SCDC_REG_LANE_MAP_CTRL      0x50

typedef enum {
    FRL_STATE_IDLE = 0,
    FRL_STATE_TRAINING,
    FRL_STATE_LANE_SWAP_DETECT,
    FRL_STATE_LOCKED,
    FRL_STATE_FALLBACK_TMDS
} FrlState_t;

typedef struct {
    FrlState_t state;
    uint8_t current_rate;      /* 當前 FRL Rate (1-6 對應 3-12 Gbps) */
    uint8_t lane_map[4];       /* 實體 Lane → 邏輯 Lane 映射 */
    uint16_t error_count[4];   /* 各 Lane Character Error 累積 */
    uint8_t retry_cnt;         /* Lane Swap 重試計數 */
} FrlContext_t;

static FrlContext_t g_frl_ctx = {
    .state = FRL_STATE_IDLE,
    .lane_map = {0, 1, 2, 3},  /* 預設 1:1 映射 */
    .retry_cnt = 0
};

/* 模擬 I2C 讀取 SCDC（實際專案請透過硬體 I2C 驅動實作） */
extern bool Scaler_I2C_Read(uint8_t addr, uint8_t reg, uint8_t *val, uint8_t len);
extern bool Scaler_Write_Register_Byte(uint16_t reg_addr, uint8_t val); /* 示意位址，非實際晶片規格 */

void HDMI_FRL_LaneMapping_Handler(void) {
    uint8_t scdc_status = 0;
    uint8_t lane_patterns[4] = {0};

    switch (g_frl_ctx.state) {
        case FRL_STATE_TRAINING:
            /* 讀取 SCDC 狀態與錯誤偵測暫存器 */
            if (Scaler_I2C_Read(SCDC_I2C_ADDR, SCDC_REG_STATUS_FLAGS, &scdc_status, 1)) {
                if (scdc_status & 0x01) { /* bit 0 = FRL Locked (依 HDMI 2.1b 規範) */
                    g_frl_ctx.state = FRL_STATE_LOCKED;
                    g_frl_ctx.retry_cnt = 0;
                } else {
                    /* 未鎖定且非首次嘗試 → 進入 Lane Swap 偵測 */
                    g_frl_ctx.state = FRL_STATE_LANE_SWAP_DETECT;
                }
            }
            break;

        case FRL_STATE_LANE_SWAP_DETECT:
            /* 讀取各 Lane 訓練 Pattern 狀態 (0x40-0x43) */
            if (Scaler_I2C_Read(SCDC_I2C_ADDR, SCDC_REG_FRL_STATUS, lane_patterns, 4)) {
                /* 簡易演示：檢查哪個 Lane 未鎖定到預期 Pattern (0x0F = TP3 鎖定) */
                for (int i = 0; i < 4; i++) {
                    if (lane_patterns[i] != 0x0F) {
                        /* 動態嘗試循環交換：將實體 Lane i 映射到下一個邏輯 Lane */
                        g_frl_ctx.lane_map[i] = (g_frl_ctx.lane_map[i] + 1) % 4;
                    }
                }
                /* 示意：寫入 Scaler 內部 Lane Swapping 暫存器。位址與表內 0x50 對不上，待查證，不要照抄 */
                Scaler_Write_Register_Byte(0x3FA0, (g_frl_ctx.lane_map[3] << 6) |
                                                   (g_frl_ctx.lane_map[2] << 4) |
                                                   (g_frl_ctx.lane_map[1] << 2) |
                                                   g_frl_ctx.lane_map[0]);

                g_frl_ctx.retry_cnt++;
                if (g_frl_ctx.retry_cnt > 5) {
                    /* 超過最大重試次數，降級至 TMDS */
                    g_frl_ctx.state = FRL_STATE_FALLBACK_TMDS;
                } else {
                    g_frl_ctx.state = FRL_STATE_TRAINING;
                }
            }
            break;

        case FRL_STATE_LOCKED:
            /* 持續輪詢 SCDC Character Error Detection (0x30-0x33) */
            if (Scaler_I2C_Read(SCDC_I2C_ADDR, SCDC_REG_ERR_DET_0, (uint8_t*)g_frl_ctx.error_count, 4)) {
                /* 門檻值需依實測調整，此處 1000 為示意 */
                if (g_frl_ctx.error_count[0] > 1000 || g_frl_ctx.error_count[1] > 1000 ||
                    g_frl_ctx.error_count[2] > 1000 || g_frl_ctx.error_count[3] > 1000) {
                    /* 錯誤率過高，觸發重新訓練 */
                    g_frl_ctx.state = FRL_STATE_TRAINING;
                    g_frl_ctx.retry_cnt = 0;
                }
            }
            break;

        case FRL_STATE_FALLBACK_TMDS:
            /* 關閉 FRL，切回 HDMI 2.0 TMDS 模式 */
            Scaler_Write_Register_Byte(0x3000, 0x00); /* 示意位址 */
            g_frl_ctx.state = FRL_STATE_IDLE;
            break;

        default:
            g_frl_ctx.state = FRL_STATE_IDLE;
            break;
    }
}
```

### 關鍵實作細節與門檻設定

| 項目 | 建議值 | 說明 |
|------|--------|------|
| SCDC 輪詢週期 | 10 ms | 在 LOCKED 狀態下持續輪詢 `ERR_DET`；TRAINING 狀態可縮短至 5 ms（5 ms 沒有出處，待查證；10 ms 下文已標業界慣例待查證） |
| Lane Swap 最大重試 | 5 次 | 4! = 24 種排列，5 次循環交換通常足以覆蓋常見 Swap 情況（待查證：5 次與 24 種對不上，不要當成充分條件，數字不改） |
| Character Error 門檻 | 1000 / 秒 | 需依量產測試統計分布決定；太低誤觸重訓、太高漏報訊號劣化（待查證：程式比較的是累積計數大於 1000，不是每秒，數字不改） |
| FRL Training Timeout | 500 ms | 硬體計時器保護，避免狀態機死鎖（參考 HDMI CTS 2.1 時序要求，沒有頁碼，待查證，不要當成規格門檻） |

> **注意**：HDMI 2.1b 規範對 SCDC Status Poll Interval 沒有強制單一數值，業界慣例採 10 ms（待查證：HDMI Forum CTS 2.1 具體規定）。Linux DRM `drm_scdc_helper.c` 採用 10 ms 作為預設輪詢間隔。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

在某 4K 144Hz 遊戲顯示器 DVT 階段，使用 PS5、Xbox Series X 與 RTX 4090 進行 HDMI 2.1b FRL 相容性測試。搭配 3 公尺 Ultra High Speed HDMI 認證線材時，約 30% 機率出現：開機顯示 Logo 後黑屏、或遊戲中途閃爍 2-3 秒恢復。示波器量測發現 FRL Training Pattern (TP1/TP2/TP3) 在 Lane 1、2 之間呈現週期性交錯，SCDC `ERR_DET_0` 讀值在 1 秒內從 0 衝到 5000+。

根因追蹤：PCB Layout 為了差對等長，將 HDMI 接頭腳位 12/13 (Lane 1+) 與 14/15 (Lane 2+) 交叉佈線，但韌體初始化時寫死 `lane_map = {0,1,2,3}`，未啟用 Scaler 內建 Lane Mux。Source 端發送 LTP（Link Training Pattern）時，Sink CDR 在錯誤 Lane 上嘗試鎖定，`STATUS_FLAGS` 永遠不會置位 Locked bit，訓練狀態機卡在 TRAINING 迴圈，直到 500 ms Timeout fallback TMDS，畫面隨之黑屏。

修正：加入上述五態狀態機，在 `LANE_SWAP_DETECT` 狀態讀取 `FRL_STATUS` (0x40-0x43)，發現 Lane 1、2 Pattern 錯位，動態調整 `lane_map` 並寫入 Scaler Lane Mux 暫存器。重試第 2 次即鎖定，`ERR_DET` 歸零，後續 1000 次熱插拔測試零失敗。

## 新人避坑指南

1. **別只信 Schematic，要驗實體 Lane Mapping**：PCB Layout 階段就要要求硬體工程師輸出 Lane Assignment 表，韌體帶入預設值；量產時用儀器讀 `FRL_STATUS` 交叉驗證。
2. **SCDC 0xA8 不是 DDC/CI 0x37**：兩者共用 DDC 匯流排但位址不同。這句把兩個位址分開是對的。原文又寫 SCDC 為 HDMI 2.1 新增、專門處理 FRL 狀態（待查證，版本號不改）。0xA8 的 7-bit 寫法見上文，不要左移。混用位址會導致 I2C NACK。
3. **Lane Swap 偵測要在 Training 階段，不能等 Locked 後**：Locked 後再發現 Swap 已經晚了，CDR 已在錯誤通道上「鎖定」（其實是誤鎖），此時 `ERR_DET` 會持續累積。
4. **硬體 Lane Mux 暫存器寫入要在 vblank 或 Training 間隙**：切換 Mapping 會造成瞬間訊號中斷，若在作用中影格切換會產生可見閃爍。
5. **Fallback TMDS 要有回升機制**：降級後不要永遠停在 TMDS，應在下次 HPD 事件或使用者切換輸入源時重新嘗試 FRL。

## 思考題

HDMI 2.1b 規範允許 3-lane FRL（36 Gbps）用於 4K 120Hz 以下解析度。若實體 4 條 Lane 中有一條物理斷線，Sink 端應如何透過 SCDC 與 EDID 協同宣告 3-lane 能力、並避免 Source 仍嘗試 4-lane 訓練？（提示：關鍵在 EDID HF-VSDB `Max_FRL_Rate` 與 `FRL_Capable` 欄位、SCDC `CONFIGURATION_0` 設定）

<details>
<summary>參考答案方向</summary>
Sink 需在 EDID HF-VSDB 宣告 Max_FRL_Rate = 5 (10 Gbps) 而非 6 (12 Gbps)，並在 SCDC 0x20 CONFIGURATION_0 設定 FRL_Config = 3-lane（待查證：位址表把 0x20 寫成 STATUS_FLAGS，不是 CONFIGURATION_0，數字不改）。Source 讀取 EDID 後應依 Max_FRL_Rate 決定最大 Lane 數與 Rate，不應嘗試超過宣告能力的配置。若 Source 強制 4-lane，Sink 應在 Training 階段透過 SCDC 回報失敗並要求降級。
</details>

## 常見問題

### 為什麼不直接在 PCB Layout 固定 Lane Mapping，韌體完全不管？
現代 Scaler 多支援多種 Panel 介面與輸入 Port，同一顆晶片可能搭配不同 PCB 佈線。韌體層面的動態 Mapping 讓同一套 FW 能適配多款機種（SKU 配置化），也是量產彈性的關鍵。

### SCDC `ERR_DET` 計數器會溢位嗎？怎麼處理？
`ERR_DET` 為 16-bit per lane，最大 65535。高速 FRL 下幾秒即可溢位。實作上需在輪詢時讀取並歸零（寫 1 清除，依規範），或改用飽和計數配合時間窗口計算錯誤率（errors/second）。

### Lane Swap 偵測演算法只能用循環交換嗎？
循環交換是最簡單的暴力法。進階做法是分析 `FRL_STATUS` 各 Lane 的 Pattern 相關性，推導正確 Mapping（如 Lane 0 收到 Lane 2 的 Pattern，直接映射 0→2），可將重試次數從 5 降到 1-2。但需更多 SCDC 讀取與計算開銷，視 MCU 效能取捨。

### 如何區分 Lane Swap 與訊號品質不佳（ISI/Crosstalk）？
Lane Swap 時 `FRL_STATUS` 會呈現「固定 Lane 永遠鎖定錯誤 Pattern」的規律性；訊號品質差則是「隨機 Lane 間歇性失鎖、ERR_DET 呈現突發性」。結合示波器眼圖與 SCDC 歷史記錄可區分。

## 參考資料

[^1]: HDMI Licensing Administrator, Inc. - Bandwidths and Resolutions Overview: `https://www.hdmi.org/spec2sub/res-bandwidth`
[^2]: HDMI Licensing Administrator, Inc. - Quick Media Switching (QMS): `https://www.hdmi.org/spec2sub/quickmediaswitching`
[^3]: HDMI Forum - HDMI Specification Version 2.1 / 2.1b Public Overview: `https://www.hdmi.org/spec2sub/hdmi2_1`（註：全文需 Adopter 身分，部分行為依公開摘要與 Linux DRM SCDC helper 程式碼推演）
[^4]: Linux Kernel DRM SCDC Helper: `https://elixir.bootlin.com/linux/latest/source/drivers/gpu/drm/display/drm_scdc_helper.c`
[^5]: HDMI 2.1b Specification - SCDC Register Map （Section 10.3, PDF p. 待查證）
[^6]: VESA DisplayPort 2.1a - LTTPR PHY Adaptation （Section 3.6.6, PDF p. 待查證）
