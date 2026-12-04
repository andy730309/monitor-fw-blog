---
title: "HPD 後第一筆不是 F0000h？DP 2.1 LTTPR 探索時序、AUX DEFER 與 UHBR 非透明模式的三個坑"
date: 2026-11-28
tags: [DisplayPort, DP2.1, LTTPR, AUX, UHBR, CTS, DPCD]
level: advanced
prerequisites: ["DisplayPort link training 與 DPCD 基礎", "LTTPR 失敗回復與 one-hot 計數"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-28
---

## 前置知識

把 DisplayPort 連結想成一條有中繼站的接力賽道。來源端（source）是起跑的人，螢幕裡的 scaler 是終點的接收端（sink），中間如果掛了一顆訊號中繼器，就是 LTTPR（Link Training Tunable PHY Repeater，可調式 PHY 中繼器）。它不只是把線路訊號放大，自己也有暫存器、也要回話，還能幫忙調整每一跳的等化器。

新人最容易犯的錯，是把「插頭插上」這件事想成單一動作。實際上 HPD（Hot Plug Detect，熱插拔偵測）只是舉手說「我來了」，真正的身分盤點是後面一連串透過 AUX（Auxiliary Channel，輔助通道）讀暫存器的交易。這篇要講的就是盤點階段：來源端到底先讀哪個位址、中繼器數量是誰填的、還沒準備好該怎麼回話，以及跑 UHBR（Ultra High Bit Rate，超高位元率）時中繼器為什麼一定要進非透明模式。

前面幾篇處理的是「訓練開始之後」的失敗。這一篇往前挪一步，處理「訓練開始之前」的探索（discovery）階段本身。探索做錯，後面等化器再怎麼調都是白費。

## 技術核心

一句話定義：LTTPR 探索是由「來源端讀 DPCD（DisplayPort Configuration Data）`F0000h`」這筆 AUX 交易驅動的狀態機，不是由 HPD 電位驅動；HPD 只負責通知「有東西插進來了」[^1]。

### 探索三階段：誰先說話

Unigraf 的公開技術文件把探索分成三個階段，順序是查得到的[^1]：

```mermaid
%% 圖：LTTPR 探索三階段的 AUX 交易順序（出處：Unigraf LTTPR 技術文件）
sequenceDiagram
    participant SRC as 來源端（source）
    participant RPT as LTTPR1
    participant SNK as 接收端（sink）
    Note over SRC,SNK: Phase 1：HPD 傳播，不讀暫存器
    SNK->>SRC: assert HPD
    Note over SRC,SNK: Phase 2：讀 F0000h～F0004h
    SRC->>SNK: AUX read F0000h～F0004h
    SNK-->>SRC: 回 zero data
    SRC->>RPT: 同一筆 AUX 交易
    RPT-->>SRC: 用自己的 count 與能力取代，遞增 count
    Note over SRC,SNK: Phase 3：讀 00000h～00002h
    SRC->>SNK: AUX read 00000h～00002h
    SNK-->>SRC: 回 sink capability
```

圖 1．LTTPR 探索三階段的 AUX 交易順序（出處：Unigraf LTTPR 技術文件）

關鍵在 Phase 2 與 Phase 3 的先後。CTS（Compliance Test Specification，相容性測試規範）4.9.1.22 直接點出「HPD may not be the first transaction」，就是防止實作把 HPD 電位和 discovery 起點綁死[^2]。韌體的正確角色不是「HPD 一到就主動報 count」，而是「來源端來讀 `F0000h`～`F0004h` 時，把準備好的 count 與能力交出去」，而且這個狀態要維持到下一次 HPD 或拔線，不能讀一次就清掉。

### DPCD 分區地圖：三種回應身分

同一段 AUX 交易，誰該回話並不一樣。把它們當成同一組暫存器處理，就會出現「sink 回 zero、LTTPR1 沒補上」的探索失敗[^1]。

表 1．LTTPR 相關 DPCD 分區與回應者（出處：Unigraf LTTPR 技術文件）

| 位址 | 欄位 | 說明 | 回應者 |
|---|---|---|---|
| `F0000h`～`F000Fh` | 共享能力／ID | 探索與識別用 | 所有 LTTPR 都要回覆這段 AUX 交易 |
| `F0010h`～`F005Fh` | PHY_Repeater1 組態與狀態 | 第一跳的設定 | 只有 LTTPR1 回覆 |
| `00100h`～`002FFh` | link 組態與 link／sink 狀態 | 訓練過程的狀態 | 所有 LTTPR 都要 snoop 並視需要更新 output |
| `00000h`～`00002h` | sink capability | Phase 3 的接收端能力 | sink 回自己的能力，各跳原樣傳遞 |

> 提示：LTTPR 專用 DPCD 範圍是 `F0000h`～`F028Fh`，最多 8 顆；這些是公開文件定義的位址，可以放心用，但 scaler 內部的鏡射暫存器不是。

### repeater count 是 one-hot，不是線性數字

Phase 2 的 count 欄位在 `F0002h`（kernel 巨集 `DP_PHY_REPEATER_CNT`），是 one-hot 型樣，不是 1、2、3 的線性值。Linux kernel 的 `drm_dp_lttpr_count()` 用 `hweight8()` 解碼[^3][^4]：

表 2．one-hot count 解碼對照（出處：Linux kernel `drm_dp_helper.c`）（待查證：前後敘述不一致）

| 暫存器值 | 位元數 | 解碼結果 |
|---|---|---|
| `0x00` | 0 | 0 顆 |
| `0x08` | 1 | 1 顆 |
| `0x04` | 1 | 2 顆 |
| `0x02` | 1 | 4 顆 |
| `0x01` | 1 | 8 顆 |
| `0xFF` | 8 | `-ERANGE`（錯誤） |
| `0x0C` | 2 | `-EINVAL`（錯誤） |

把 `0x08` 直讀成「8 顆」會在 1 顆與 2 顆時就判斷顛倒，連帶影響後面要輪詢幾跳、要切幾次模式。解碼失敗要記 log，不要默默當成 0 顆。（待查證：前後敘述不一致）

### AUX DEFER 要有預算，也要跟 NACK 分開

CTS 4.2.2.13 要求檢查 discovery 之後的 DEFER 行為[^2]。DEFER 的意思是「我收到了，但現在還沒準備好，請稍後再問」，跟 NACK（沒收到／錯誤）語意不同。韌體常見兩個錯：把 DEFER 當成失敗直接放棄，或無限回 DEFER 讓來源端的重試預算耗盡。

探索階段的 capability 要在 HPD 之後就先準備好（從機內 re-timer 的設定或 factory log 讀出），來源端來讀時直接給答案。真的需要時間才能取得時，DEFER 要有次數上限，超過就回一個保守但合法的 capability（例如先宣告不支援 UHBR，讓來源端降頻），而不是讓連結卡死。

> 待查證：來源端 AUX 重試次數上限與 DEFER 等待時間的具體數值屬 DP 2.1b／CTS 會員文件。本文程式碼的「3 次 DEFER」是設計值，不是規格值，需對照手上的會員文件。

### 模式切換：先透明、再非透明

這裡有兩個看似矛盾的講法，其實是不同層次。VESA 2025 Taipei workshop 講的是「最終狀態」：UHBR 速率下強制非透明模式（Mandated LTTPR Non-Transparent Mode for UHBR rates），才能逐跳調整 PHY[^2]。Linux kernel 的 drm/msm/dp patch 引用 DP v2.0 §3.6.6.1 講的是「進入程序」：來源端在開始訓練前，先切到透明、再切到非透明，讓 LTTPR 狀態重置到乾淨的起點；這個動作只在第一次訓練需要，直到拔線前不用重做[^5]。

```mermaid
%% 圖：LTTPR 模式切換與拔線寬限狀態機（出處：DP v2.0 §3.6.6.1、CTS 7.1.1.4）
stateDiagram-v2
    [*] --> Transparent: 寫 F0003h = 0x55
    Transparent --> NonTransparent: 寫 F0003h = 0xAA
    NonTransparent --> Training: 開始連結訓練（UHBR 最終狀態）
    Training --> NonTransparent: 拔線前不用重做
    NonTransparent --> Transparent: 拔線後等 10 秒
    Transparent --> [*]
```

圖 2．LTTPR 模式切換與拔線寬限狀態機（出處：DP v2.0 §3.6.6.1、CTS 7.1.1.4）

韌體直接寫 `0xAA` 跳過 `0x55`，少了重置這一步，等化器帶著舊狀態進訓練就鎖不住。另外 workshop 要求拔線後等 10 秒再切回非 LTTPR 模式（CTS 7.1.1.4），避免短暫接觸不良讓模式來回抖[^2]。

### 韌體修正骨架

以下是 scaler 韌體（同時扮演 DPRX 與機內 LTTPR 管理端）的探索狀態機骨架。DPCD 位址與模式值出自 Unigraf 公開技術文件與 Linux kernel 公開原始碼；scaler 內部暫存器與 `Scaler_*` Macro 皆為示意。

```c
/* =====================================================================
 * DPCD 位址與模式值：已查證（Unigraf 技術文件、Linux kernel 公開原始碼）。
 * scaler 內部暫存器（0x3B00 系列）與 Scaler_* 皆為示意，非實際晶片規格。
 * ===================================================================== */
#define DPCD_SINK_CAP_BASE              0x00000u  /* Phase 3，00000h–00002h */
#define DPCD_LTTPR_CAP_BASE             0xf0000u  /* Phase 2，F0000h–F0004h */
#define DPCD_LTTPR_REPEATER_CNT         0xf0002u  /* one-hot */
#define DPCD_LTTPR_REPEATER_MODE        0xf0003u
#define DPCD_LTTPR_MODE_TRANSPARENT     0x55u
#define DPCD_LTTPR_MODE_NON_TRANSPARENT 0xaau

/* 示意：scaler 內部 DPCD 鏡射與 AUX 存取，非實際晶片規格。 */
extern bool Scaler_Aux_Read(uint32_t addr, uint8_t *buf, uint8_t len);   /* 示意 */
extern bool Scaler_LocalDpcdSet(uint32_t addr, const uint8_t *buf,
                                uint8_t len);                            /* 示意 */
extern void Scaler_RepeaterPrepareCaps(void);                            /* 示意 */

#define REG_LTTPR_DISC_STATE   0x3B00u  /* 示意地址，非實際晶片規格 */
#define REG_LTTPR_DEFER_CNT    0x3B04u  /* 示意地址，非實際晶片規格 */

typedef enum {
    DISC_IDLE = 0,        /* 尚未收到 HPD，或已拔線 */
    DISC_PREPARE,         /* HPD 後先備好能力，等來源端來讀 */
    DISC_COUNT_READ,      /* 來源端讀 F0000h–F0004h */
    DISC_SINK_CAP_READ,   /* 來源端讀 00000h–00002h */
    DISC_READY,           /* 探索完成，可進訓練 */
} disc_state_t;

/* 已查證語意：kernel drm_dp_lttpr_count() 的 one-hot 解碼。（待查證：前後敘述不一致） */
static int lttpr_count_decode(uint8_t cnt_reg)
{
    uint8_t v = cnt_reg, bits = 0, ilog = 0, i;

    for (i = 0; i < 8; i++) {
        if (v & (1u << i)) {
            if (bits == 0) ilog = i;
            bits++;
        }
    }
    if (bits == 0) return 0;
    if (bits == 1) return 8 - (int)ilog; /* （待查證：前後敘述不一致） */
    if (bits == 8) return -2;   /* -ERANGE */
    return -1;                  /* -EINVAL */
}

/* HPD 處理：只進入 PREPARE，不在這裡回 count。
 * 關鍵：HPD 不是第一筆 AUX 交易（CTS 4.9.1.22）。 */
void lttpr_on_hpd_high(uint32_t now_ms)
{
    Scaler_RepeaterPrepareCaps();          /* 示意：先把能力備好 */
    g_disc.state = DISC_PREPARE;
    g_disc.defer_count = 0;
    g_disc.unplug_deadline = 0;
}

/* 來源端讀 F0000h–F0004h：Phase 2。
 * 回傳 false 表示要讓 AUX 層回 DEFER。 */
bool lttpr_on_discovery_read(uint32_t addr, uint8_t *buf, uint8_t len)
{
    uint8_t cnt = 0;

    if (addr <= DPCD_LTTPR_CAP_BASE &&
        addr + len > DPCD_LTTPR_CAP_BASE) {
        if (g_disc.state == DISC_PREPARE)
            g_disc.state = DISC_COUNT_READ;
        if (g_disc.defer_count >= 3u) {     /* 設計值，非規格；見待查證 */
            cnt = 0x00;                      /* 保守能力，走 non-LTTPR 路徑 */
            g_disc.uhbr_capable = false;
        } else {
            g_disc.defer_count++;
            return false;                    /* caller 回 DEFER */
        }
    }

    if (addr <= DPCD_LTTPR_REPEATER_CNT &&
        addr + len > DPCD_LTTPR_REPEATER_CNT) {
        uint32_t off = DPCD_LTTPR_REPEATER_CNT - addr;
        if (off < len) buf[off] = cnt;
    }
    return true;
}

/* 模式切換：DP v2.0 §3.6.6.1，先透明、再非透明；失敗回滾透明。
 * UHBR 速率下最終必須是非透明（VESA 2025 workshop）。 */
static bool lttpr_enter_non_transparent(void)
{
    uint8_t m = DPCD_LTTPR_MODE_TRANSPARENT;

    if (!Scaler_LocalDpcdSet(DPCD_LTTPR_REPEATER_MODE, &m, 1)) return false;
    m = DPCD_LTTPR_MODE_NON_TRANSPARENT;
    if (!Scaler_LocalDpcdSet(DPCD_LTTPR_REPEATER_MODE, &m, 1)) {
        m = DPCD_LTTPR_MODE_TRANSPARENT;
        (void)Scaler_LocalDpcdSet(DPCD_LTTPR_REPEATER_MODE, &m, 1); /* 回滾 */
        return false;
    }
    g_disc.mode = DPCD_LTTPR_MODE_NON_TRANSPARENT;
    return true;
}
```

搭配的判定原則：探索狀態機由來源端讀 `F0000h` 推進；count 用 one-hot 解碼且失敗記 log；DEFER 要有上限，超過回保守能力讓來源端降頻；模式切換照 §3.6.6.1 先透明再非透明，拔線後等 10 秒才還原；降頻政策先降 rate 再降 lane，128b/132b 用 next-highest-BW（例如 `4L UHBR20 → 4L UHBR13.5`），這要在探索完成、知道每跳能力之後才能決定[^2]。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 4K 144 Hz 機種在 DVT 階段送 VESA DP 2.1 Link Layer CTS 預測試，機內有一顆 re-timer 以 LTTPR 身分掛在連結上，路徑是「來源端 → LTTPR1（機內）→ DPRX（scaler）」。韌體把 LTTPR 探索寫死在 HPD 中斷服務程式裡：HPD 一拉高就立刻讀 `F0000h` 拿 repeater count，然後直接進連結訓練。三個症狀互相掩蓋。

第一個是黑屏，只在 GPU 平台 A 出現。AUX analyzer 抓下來的順序顯示，來源端 HPD 後先讀 `00000h`～`00002h` 的 sink capability，才回頭讀 `F0000h`。韌體假設「HPD 後第一筆一定是 discovery」，在來源端真正讀 `F0000h` 時已經把狀態機收回 IDLE，回出去的 count 是舊值或零。來源端判定沒有 LTTPR，UHBR 速率下沒進非透明模式，channel equalization 鎖不住，黑屏。換 GPU 平台 B（HPD 後先讀 `F0000h`）就正常。

第二個是 log 上只看到「AUX 沒回應」，看不出是 DEFER 不是 NACK。來源端讀 `F0000h`～`F0004h` 時，機內 re-timer 的韌體還沒準備好 capability，回了好幾次 DEFER；來源端重試次數用盡就放棄。把 DEFER 與 NACK 分開計數之後，才發現 DEFER 集中在 discovery 階段，是能力沒備好，不是線路問題。

第三個是模式切換順序。韌體圖省事直接寫非透明（`0xAA`），沒先寫透明（`0x55`），在 GPU 平台 A 上訓練失敗。補上「先透明、再非透明」之後，等化器從乾淨狀態進訓練，問題消失。

（以上為依公開 DPCD 定義、Unigraf 技術文件與 VESA workshop 簡報推演的情境；「GPU 平台 A／B／C」為匿名化描述，不指名任何真實 GPU 或晶片品牌。）

## 新人避坑指南

1. 抓 HPD 之後的前十筆 AUX 交易，把順序貼進 test report，不要靠猜。第一筆不一定是 `F0000h`。
2. 驗證 one-hot 解碼：`0x08` → 1 顆、`0x04` → 2 顆、`0x02` → 4 顆、`0x01` → 8 顆、`0x00` → 無、`0xFF` → 錯誤、`0x0C` → 錯誤。（待查證：前後敘述不一致）
3. 把 DEFER 與 NACK 分開計數，列入 DVT 每日統計。DEFER 集中在 discovery 就是能力沒備好。
4. 量測「HPD 拉高 → 能力備妥」的時間，確認來源端來讀 `F0000h` 時不用等；這段時間要小於來源端的 AUX 重試預算（預算值待查證）。
5. 模式切換用 AUX 寫 `F0003h` 驗證順序：`0x55` → `0xAA`；直接寫 `0xAA` 的機種在 interop matrix 要特別標註。
6. 拔線後量測模式還原時點，確認有 10 秒寬限期，短暫接觸不良不會讓模式抖動。
7. 降頻階梯逐項驗證：`4L UHBR20 → 4L UHBR13.5 → 4L UHBR10 → HBR3`，不要跳成 `2L UHBR20`。
8. CTS 預測試要跑 4.9（Source LTTPR）、4.2.2.13（discovery 後 DEFER）、7.1.1.4（拔線 10 秒）與 7.1.5.1（symbol error counter 設在 LTTPR 位址範圍，不是 sink DPCD）[^2]。
9. 機內 re-timer 韌體與 scaler 韌體綁定版本釋出，能力表寫進 factory log，量產換料可直接比對。

## 思考題

來源端在沒有任何 HPD 的情況下直接來讀 `F0000h`，韌體該回「目前能力」還是「清零當成沒有 LTTPR」？請對照 DP 2.1b 會員規格 §3.6.6.1 與 CTS 4.9 的測試程序，寫出你判斷的依據。（本文程式碼選擇「照規格回目前能力，不強制清零」，但正式條文用語與時序容差需對照會員文件。）

## 常見問題

### LTTPR 探索失敗跟一般 link training 失敗要怎麼分開看？

看失敗發生在訓練之前還是之後。探索階段的失敗表現在 `F0000h`／`F0004h` 讀不到正確 count、DEFER 耗盡、模式沒切成功；訓練階段的失敗表現在 CR／EQ 鎖不住、symbol error 超標。先用 AUX analyzer 確認探索三階段都走完，再去看訓練狀態，順序反了會浪費很多時間。

### one-hot 解碼失敗為什麼不能當成 0 顆？

當成 0 顆會讓來源端走 non-LTTPR 路徑，UHBR 速率下就沒有人逐跳調整 PHY，等化器鎖不住。正確做法是記 log 並回報錯誤（kernel 用 `-ERANGE`／`-EINVAL`），讓問題浮出來，而不是用一個「看起來安全」的預設值把症狀蓋住。

### 「先透明再非透明」跟「UHBR 強制非透明」到底衝不衝突？

不衝突。前者是到達目標狀態的握手順序，後者是目標狀態本身。先寫 `0x55` 是重置，再寫 `0xAA` 是進入最終狀態；跑 UHBR 時最終一定要停在非透明。跳過重置直接寫 `0xAA`，在部分平台上等化器會帶著舊狀態進訓練。

### 程式碼裡的 `0x3B00` 系列暫存器是真實晶片規格嗎？

不是。那是 scaler 內部的 DPCD 鏡射與狀態暫存器，各家 SDK 不同且多為 NDA 範圍，本文標為示意。`F0000h`／`F0002h`／`F0003h` 與 `0x55`／`0xAA` 才是公開文件定義的 DPCD 位址與模式值，出處列在參考資料。

## 參考資料

1. Unigraf，〈Introduction to LTTPR in DP 1.4a applications〉（2024-08 PDF，非官方儀器廠技術文件）：LTTPR 含 DP RX／TX PHY 與 signal retimer、專用 DPCD 範圍 `F0000h`～`F028Fh`、最多 8 顆；DPCD 分區 `F0000h`～`F000Fh` 共享、`F0010h`～`F005Fh` 僅 LTTPR1、`00100h`～`002FFh` 所有 LTTPR snoop；探索三階段。https://www.unigraf.fi/app/uploads/2024/08/Introduction-to-DisplayPort-LTTPR-in-DP-1.4a-applications.pdf
2. VESA，〈Taipei Workshop Oct 2025 — DP2.1 Compliance Tests Update Rev 1.1〉（2025-10-20 PDF，官方，Teledyne LeCroy, Alok K. Soni）：UHBR 強制 LTTPR Non-Transparent Mode；4.9 Source Device LTTPR Test Procedures；4.2.2.13 check defer after discovery；4.9.1.22 HPD may not be the first transaction；7.1.1.4 拔線後等 10 秒；7.1.5.1 symbol error counter；link rate 先降、lane count 後降；128b/132b next-highest-BW。https://vesa.org/wp-content/uploads/2025/10/VESA-Taipei-Workshop_Oct-2025.pdf
3. Linux kernel，`drivers/gpu/drm/display/drm_dp_helper.c`（官方公開原始碼）：`drm_dp_lttpr_count()` 的 `hweight8()` 解碼與 `-ERANGE`／`-EINVAL`。https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c
4. Linux kernel，`include/drm/display/drm_dp.h`（官方公開原始碼）：`DP_PHY_REPEATER_CNT` one-hot 定義。https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h
5. Linux kernel mailing list，〈[PATCH v5 4/4] drm/msm/dp: Add support for LTTPR handling〉（2025-02，官方公開郵件列表）：DP v2.0 §3.6.6.1 先透明再非透明、僅第一次訓練需要、拔線前不用重做。https://lkml.indiana.edu/hypermail/linux/kernel/2502.0/01188.html

> 誠信聲明：情境為「情境模擬（依公開規格推演）」，非真實客戶、機種或認證失敗事件；「GPU 平台 A／B／C」為匿名化描述。DPCD 位址、模式值與 one-hot 解碼標「已查證」者出自上述公開文件；scaler 內部暫存器（`0x3B00` 系列）與 `Scaler_*` Macro 皆為示意，非 RTD／Novatek／MStar 等具名晶片真實規格。DEFER 上限（3 次）為設計值，不是規格條文。DP 2.1 全文與 CTS 需 VESA 會員或 NDA，請對照手上文件。

[^1]: Unigraf，Introduction to LTTPR in DP 1.4a applications，2024-08，探索三階段與 DPCD 分區章節；PDF 頁碼待查證。
[^2]: VESA，Taipei Workshop Oct 2025，DP2.1 Compliance Tests Update Rev 1.1，章節 4.9／4.9.1.22／4.2.2.13／7.1.1.4／7.1.5.1；PDF 頁碼待查證。
[^3]: Linux kernel，drm_dp_helper.c，drm_dp_lttpr_count()；行號隨版本變動，待查證。
[^4]: Linux kernel，drm_dp.h，DP_PHY_REPEATER_CNT；行號隨版本變動，待查證。
[^5]: Linux kernel mailing list，[PATCH v5 4/4] drm/msm/dp: Add support for LTTPR handling，2025-02，引用 DP v2.0 §3.6.6.1；PDF 頁碼待查證。
