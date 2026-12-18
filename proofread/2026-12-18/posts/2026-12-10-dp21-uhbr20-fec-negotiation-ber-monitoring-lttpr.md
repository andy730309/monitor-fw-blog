---
title: "DP 2.1 UHBR20 FEC 能力宣告與錯誤率監控：從開關協商到 LTTPR 錯位防護的韌體實戰"
date: 2026-12-10
tags: [DP 2.1, UHBR20, FEC, LTTPR, BER]
level: advanced
prerequisites: ["DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告", "DP 2.1 連結訓練降級策略"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-10
---

## 前置知識

在高頻寬數位顯示介面中，隨著 DisplayPort 1.4 引入 Reed-Solomon (RS) Forward Error Correction (FEC)，再到 DP 2.1 支援 UHBR20（高達 80 Gbps 總頻寬），通道上的訊號完整性面臨極嚴峻的物理挑戰。把 FEC 想像成高速公路上的「自動修復護欄」：當傳輸速率高達每通道 20 Gbps（UHBR20）時，任何微小的訊號反射、串擾或線材衰減都會在接收端（sink）造成位元翻轉。若搭配 Display Stream Compression (DSC) 使用，壓縮流的高度封包化意味著單一 bit error 就可能擴散成整塊畫面破損（Macroblock corruption）。

因此，VESA 規範明訂在啟用 DSC 時必須同步啟用 FEC[^2]。然而，在系統廠與 ODM 的開發實務中，sink 端韌體的 DPCD（DisplayPort Configuration Data）能力宣告、來源端（source）與 sink 之間的 FEC 開關協商、具備 LTTPR（Link Training Tunable PHY Repeater，連結訓練可調式實體層中繼器）串接時的位址解析，以及運行期位元錯誤率（BER, Bit Error Rate）的監控計數器選取，往往因為疏忽或複製舊專案範本而埋下隱性 Bug。下面整理這些協定盲點，以及韌體側可以做的防護。

## 技術核心

### FEC 運作原理與位址地圖

DisplayPort 的 FEC 這段原文同時寫了 Reed-Solomon RS(254, 250)、250 個 8b/10b 連結符號外加 4 個 RS parity symbols、再加上 5 個 FEC parity code 與 1 個 CD_ADJ（disparity）code、整體 overhead 約為 2.4%，以及每個 block 最多糾正 2 個符號錯誤[^2]。RS(254, 250) 的 4 個 parity、2.4%，和後面多出來的 5 個加 1 個 code，三者對不上（待查證）。數字都保留，不要當成同一組規格參數。這段用 8b/10b 描述 FEC block，避坑第 3 點則寫 UHBR 為 128b/132b。原文沒有說明 RS(254, 250) 是否原樣用於 UHBR（待查證），不要把 8b/10b 的 block 組成直接套到 UHBR20。在無 FEC 的情況下，DP 1.4 的未糾正 BER 約為 $10^{-9}$，加入 FEC 後可降至 $10^{-18}$ 左右，相當於全頻寬下約一年出現一個未糾正錯誤 [^4]。

相關的 DPCD 暫存器與位址定義如下表所示（公開來源：Linux kernel `drm_dp.h` 與 Unigraf 規格簡報）：

| 位址／長度 | 欄位名稱 | 讀寫方 | 說明 |
|---|---|---|---|
| 0x090 / 1 byte | FEC_CAPABILITY | sink 宣告 | bit0: FEC_CAPABLE, bit1: Uncorr Blk Err Cap, bit2: Corr Blk Err Cap, bit3: Bit Err Cap [^1] |
| 0x091 / 1 byte | FEC_CAPABILITY_1 | sink 宣告 | DP 2.0 新增能力宣告，具體欄位定義待查證 [^1] |
| 0x120 / 1 byte | FEC_CONFIGURATION | source 控制 | bit0: FEC_READY, bits[3:1]: Error count select, bits[5:4]: Lane select [^1] |
| 0x280 / 1 byte | FEC_STATUS | sink 回報 | bit0: DECODE_EN detected, bit1: DECODE_DIS detected [^1] |
| 0x281 / 1 byte | FEC_ERROR_COUNT_LSB | sink 回報 | 錯誤計數值低 8 位元 [^1] |
| 0x282 / 1 byte | FEC_ERROR_COUNT_MSB | sink 回報 | bits[6:0]: 錯誤計數高位, bit7: ERR_COUNT_VALID [^1] |
| 0xF0294 + (n-1)×8 | FEC_CAPABILITY_PHY_REPEATERn | sink 宣告 | 第 n 個 LTTPR 的 FEC 能力（DP 1.4a） [^1] |

### 協商流程與狀態機架構

```mermaid
%% 圖：DP FEC 啟用與位元錯誤監控流程
graph TD
    A[Link Training 結束] --> B{是否啟用 DSC?}
    B -- 否 --> C[FEC 可選：略過或直接啟用]
    B -- 是 --> D[讀取 Sink 0x090 檢查 FEC_CAPABLE]
    D --> E{是否存在 LTTPR?}
    E -- 是 --> F[逐級讀取 0xF0294 + (n-1)*8 檢查 capability]
    E -- 否 --> G[寫入 0x120: FEC_READY = 1]
    F --> G
    G --> H[輪詢 0x280 確認 DECODE_EN 旗標]
    H --> I{逾時或失敗?}
    I -- 是 --> J[觸發 Fail-safe: 降級或退回未壓縮時序]
    I -- 否 --> K[FEC 啟動成功，進入執行期 BER 監控]
```

圖上只要讀到 LTTPR，下一步就寫 `0x120` 的 FEC_READY。程式 `DpSrc_FecEnable()` 在任一中繼器不支援時直接返回 `FEC_ERR_NO_LTTPr_CAP`，不會寫 `0x120`。兩處對不上（待查證），不要把圖或程式當成同一步驟。

### 韌體修正原始碼

以下提供具備防護機制的韌體實作骨架，包含能力初始化、source 端協商、fail-safe 降級與 BER 監控讀取 [^1][^2][^6]：

```c
/* DPCD 位址與欄位定義查證過：Linux kernel include/drm/display/drm_dp.h
 * （github.com/torvalds/linux）與 Unigraf 簡報，兩者一致。
 * 晶片內部 FEC engine 暫存器一律為示意，非實際晶片規格。 */

#include <stdint.h>

/* ---- DPCD（公開定義，非示意） ---- */
#define DPCD_FEC_CAPABILITY            0x090u
#define DPCD_FEC_CONFIGURATION         0x120u
#define DPCD_FEC_STATUS                0x280u
#define DPCD_FEC_ERROR_COUNT_LSB       0x281u
#define DPCD_FEC_ERROR_COUNT_MSB       0x282u

#define FEC_CAP_CAPABLE                (1u << 0)
#define FEC_CAP_UNCORR_BLK_CNT         (1u << 1)
#define FEC_CAP_CORR_BLK_CNT           (1u << 2)
#define FEC_CAP_BIT_ERR_CNT            (1u << 3)

#define FEC_CFG_READY                  (1u << 0)
#define FEC_CFG_ERR_SEL_SHIFT          1u
#define FEC_CFG_ERR_SEL_MASK           (7u << FEC_CFG_ERR_SEL_SHIFT)
#define FEC_CFG_LANE_SEL_SHIFT         4u
#define FEC_CFG_LANE_SEL_MASK          (3u << FEC_CFG_LANE_SEL_SHIFT)
#define FEC_ERR_SEL_DIS                (0u << FEC_CFG_ERR_SEL_SHIFT)
#define FEC_ERR_SEL_BIT                (3u << FEC_CFG_ERR_SEL_SHIFT)

#define FEC_STATUS_DECODE_EN           (1u << 0)
#define FEC_STATUS_DECODE_DIS          (1u << 1)
#define FEC_CNT_VALID                  (1u << 7)
#define FEC_CNT_MSB_MASK               0x7Fu

/* LTTPR 分支：stride 8（kernel __DP_FEC1_BASE=0xF0290、__DP_FEC2_BASE=0xF0298） */
#define DPCD_FEC_CAP_LTTPr(n)          (0xF0294u + ((uint32_t)(n) - 1u) * 8u)

extern int DpAuxRead (uint32_t dpcd_addr, uint8_t *buf, uint32_t len);
extern int DpAuxWrite(uint32_t dpcd_addr, const uint8_t *buf, uint32_t len);
extern void FwDelayMs(uint32_t ms);
extern void FwLog(const char *fmt, ...);
extern void DpSrc_DscDisable(void);

typedef enum {
    FEC_OK = 0,
    FEC_ERR_NO_CAP,
    FEC_ERR_NO_LTTPr_CAP,
    FEC_ERR_TIMEOUT,
    FEC_ERR_CNT_INVALID,
} fec_result_t;

/* 1) Sink 端能力初始化：防止複製範本漏改 0x090 */
void DpSink_FecCapabilityInit(uint8_t fec_engine_present, uint8_t cnt_cap_flags)
{
    uint8_t cap = 0;
    if (fec_engine_present) {
        cap |= FEC_CAP_CAPABLE;
        cap |= (cnt_cap_flags & (FEC_CAP_UNCORR_BLK_CNT |
                                  FEC_CAP_CORR_BLK_CNT |
                                  FEC_CAP_BIT_ERR_CNT));
    }
    /* 示意 API，將能力寫入 DPCD 影子暫存器 */
    // DpcdShadow_Write(DPCD_FEC_CAPABILITY, &cap, 1);
}

/* 2) Source 端 FEC 啟用協商（含 LTTPR 逐級檢查） */
fec_result_t DpSrc_FecEnable(uint8_t lttpr_count)
{
    uint8_t cap = 0, st = 0;
    uint32_t i;

    if (DpAuxRead(DPCD_FEC_CAPABILITY, &cap, 1) != 0 || !(cap & FEC_CAP_CAPABLE))
        return FEC_ERR_NO_CAP;

    for (i = 1; i <= lttpr_count; i++) {
        uint8_t rcap = 0;
        if (DpAuxRead(DPCD_FEC_CAP_LTTPr(i), &rcap, 1) != 0 || !(rcap & FEC_CAP_CAPABLE))
            return FEC_ERR_NO_LTTPr_CAP;
    }

    uint8_t cfg = (uint8_t)(FEC_CFG_READY | FEC_ERR_SEL_DIS);
    if (DpAuxWrite(DPCD_FEC_CONFIGURATION, &cfg, 1) != 0)
        return FEC_ERR_TIMEOUT;

    /* 示意：下面的重試次數與 FwDelayMs 間隔沒有頁碼（待查證），不可照抄成規格門檻。 */
    for (i = 0; i < 10; i++) {
        FwDelayMs(10);
        if (DpAuxRead(DPCD_FEC_STATUS, &st, 1) == 0 && (st & FEC_STATUS_DECODE_EN))
            return FEC_OK;
    }
    return FEC_ERR_TIMEOUT;
}

/* 3) BER 監控：寫入選取器後讀取，並嚴格檢查 ERR_COUNT_VALID */
fec_result_t DpSrc_FecReadErrorCount(uint8_t lane, uint8_t err_sel, uint32_t *count)
{
    uint8_t cfg, lsb, msb;
    if (lane > 3 || count == NULL) return FEC_ERR_CNT_INVALID;

    cfg = (uint8_t)(FEC_CFG_READY | (err_sel & FEC_CFG_ERR_SEL_MASK) |
                    ((lane << FEC_CFG_LANE_SEL_SHIFT) & FEC_CFG_LANE_SEL_MASK));
    if (DpAuxWrite(DPCD_FEC_CONFIGURATION, &cfg, 1) != 0) return FEC_ERR_CNT_INVALID;
    FwDelayMs(10);

    if (DpAuxRead(DPCD_FEC_ERROR_COUNT_LSB, &lsb, 1) != 0) return FEC_ERR_CNT_INVALID;
    if (DpAuxRead(DPCD_FEC_ERROR_COUNT_MSB, &msb, 1) != 0) return FEC_ERR_CNT_INVALID;

    if (!(msb & FEC_CNT_VALID)) return FEC_ERR_CNT_INVALID; /* 嚴禁將無效值當 0 */

    *count = ((uint32_t)(msb & FEC_CNT_MSB_MASK) << 8) | lsb;
    return FEC_OK;
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 4K 240Hz 旗艦電競顯示器在 VESA DP 2.1 認證預測試中頻頻掛點：當切換至 UHBR20、啟用 DSC 壓縮流時，畫面上會隨機出現細小的綠色雪花與色塊；但若關閉 DSC 或降回 4K 120Hz 則完全正常。測試工程師更換多條高規格 DP80 線材、交叉比對三張不同品牌的高階顯示卡，故障依舊偶發。

研發團隊起初懷疑是 UHBR20 的 PHY 實體層眼圖過窄或等化器（Equalizer）設定不當，耗費數天調校 Driver 輸出振幅與 pre-emphasis，毫無進展。直到透過 AUX 協定分析儀抓取連結封包，真相才浮出水面：該機種的 sink 端 DPCD 0x090 暫存器（FEC_CAPABILITY）之 bit0（FEC_CAPABLE）竟然為 0！原來這款韌體是從舊版 4K 144Hz 機種的程式碼基底複製修改，RD 漏掉了 DPCD 表格中 FEC 欄位的初始化設定。

來源端在進行連結協商時，讀取到位址 0x090 宣告「不支援 FEC」，於是主動放棄開啟 FEC 功能，讓 DSC 壓縮流直接裸跑在高達 20 Gbps/lane 的連結上。任何微小的通道雜訊直接衝擊解壓縮器，導致畫面雪花。這個案例說明：協定層能力宣告寫錯，後果不亞於硬體 PHY 的訊號品質。

## 新人避坑指南

1. **不可盲目複製專案**：每次衍生新機種時，DPCD 宣告表（尤其是 0x090 之後的 FEC 與 DSC 擴展欄位）必須逐位核對硬體規格書，絕不能整塊照搬舊程式碼。
2. **BER 計數器防呆機制**：讀取錯誤計數器（0x281/0x282）時，絕不能略過 MSB 的 bit7（ERR_COUNT_VALID）。若資料無效卻當成 0 記錄，產線可靠性系統會形同虛設。
3. **UHBR 下的計數類型選擇**：在 128b/132b 編碼（UHBR）環境下，依 DP 2.0 Errata E11，parity block 與 parity bit error count 已經廢棄不用、恆為 0。若要監控 BER 必須選擇 bit error count 或 uncorrected block count [^6]。
4. **Fail-safe 機制**：DSC 與 FEC 是生命共同體，韌體必須具備降級防護：一旦 FEC 協商失敗，寧可自動退回未壓縮時序或降頻，也不要帶病出貨。

## 思考題

當系統存在多級 LTTPR 中繼器時，來源端在確認 FEC 能力時，為什麼不能只讀取連結末端 sink 的 0x090 位址，而必須逐級讀取 0xF0294 + (n-1)×8？

## 常見問題

### 為什麼 DSC 啟用時，規範要求同時有 FEC？

DSC 採用高壓縮比編碼，單一 bit error 會透過區塊演算法擴散。無 FEC 時 BER 大約在 $10^{-9}$ 級別，畫面會頻繁出現馬賽克或雪花；加入 FEC 後降至 $10^{-18}$，用來維持高頻寬下的視覺穩定性 [^2][^4]。

### 為什麼執行期讀取的錯誤計數常拿到 0，甚至是舊數值？

因為 0x120 的 error count select 與 lane select 是動態選擇器。若未先寫入選取器就去讀 0x281/0x282，或者讀完高位元未檢查 valid bit，就會拿到暫存器殘留的舊值或無效資料 [^1][^6]。

## 參考資料

1. Linux kernel, `include/drm/display/drm_dp.h`（torvalds/linux, GitHub）— DPCD FEC 位址與欄位：DP_FEC_CAPABILITY 0x090、DP_FEC_CONFIGURATION 0x120、DP_FEC_STATUS 0x280、DP_FEC_ERROR_COUNT 0x281/0x282、LTTPR FEC 區 0xF0294 與 stride 8。官方原始碼：https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h （查閱日期 2026-12-09）
2. Unigraf, "Forward Error Correction & Display Stream Compression"（FEC/DSC 簡報 PDF）— RS(254,250)、2.4% overhead、可糾 2 errors、DPCD 位址表與 DSC 搭配 FEC 規範要求。儀器廠公開文件：https://unigraf.fi/app/uploads/2020/02/Forward-error-correction-and-display-stream-correction.pdf （查閱日期 2026-12-09）
3. Unigraf, "Roadmap for DisplayPort 1.2 Protocol Testers"（DP 1.4 Overview，2018-07-02）— FEC 特性與 DPCD 區段地圖。儀器廠公開文件：https://www.unigraf.fi/app/uploads/2020/02/DP-1.4-Overview.pdf （查閱日期 2026-12-09）
4. Rambus, "Forward Error Correction (FEC) IP Cores" — DP 1.4 RS(254,250)、BER $10^{-9} \to 10^{-18}$、DSC mandate FEC。晶片廠公開頁面：https://www.rambus.com/interface-ip/forward-error-correction （查閱日期 2026-12-09）
5. NVIDIA, open-gpu-kernel-modules, `src/common/inc/displayport/dpcd.h` — NV_DPCD_FEC_STATUS 0x00000280 欄位與錯誤計數器枚舉。公開原始碼：https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/common/inc/displayport/dpcd.h （查閱日期 2026-12-09）
6. Intel/Altera, DisplayPort IP User Guide, "11.4 FEC Registers" — DPRX_FEC_CONFIG 選取器欄位、DP 2.0 Errata E11：parity block/bit error count 在 128b/132b 不再使用、預期恆 0。晶片廠公開文件：https://docs.altera.com/r/docs/683273/25.3/displayport-ip-user-guide/dprx_fec_config （查閱日期 2026-12-09）
7. VESA DisplayPort 規格（1.4／2.1 正文）— 本文未取得全文，依授權規範處理。VESA 規格入口：https://vesa.org/displayport-specifications/ （官方）
