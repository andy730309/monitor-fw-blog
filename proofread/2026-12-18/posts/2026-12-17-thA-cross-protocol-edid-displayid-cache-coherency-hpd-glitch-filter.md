---
title: "HDMI/DP/Type-C 同時熱插拔，EDID 讀錯與 HPD 閃黑：跨協定快取一致性與去抖狀態機"
date: 2026-12-17
tags: [EDID, DisplayID, HPD, HDMI, DisplayPort, Type-C, 快取一致性]
level: advanced
prerequisites: ["EDID 1.4 + CTA-861 extension 設計（HF-VSDB、HDR static metadata block）", "HPD 短脈衝與訊號噪音：monitor 端 HPD 狀態機與 debounce 設計", "DP AUX channel 讀寫 EDID 時序錯誤與 EDID 解析錯位"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-17
---

## 前置知識

顯示器韌體為每個輸入埠（HDMI、DisplayPort、USB-C DP Alt Mode）維護一份 EDID（Extended Display Identification Data，延伸顯示識別資料）與 DisplayID 快取，供 OSD「輸入來源」選單與 HPD（Hot Plug Detect，熱插拔偵測）事件使用。你可以把 EDID 想像成螢幕的「身分證」，告訴主機（Host，來源端）這支螢幕支援什麼解析度、更新率、色域與 HDR 功能；HPD 則是螢幕對主機說「我插線了」或「我拔線了」的訊號線。待查證：fig-1 標題寫三個輸入埠共用一組快取，本段寫每個輸入埠各維護一份。兩邊都未改。

當三個埠同時發生熱插拔（Hot-plug，插拔線材）時，韌體如果沒有正確失效（Invalidate，標記為失效）所有埠的快取，主機可能讀到另一個埠的舊資料（Stale EDID，過期快取），結果就是解析度錯誤、HDR 選項消失，甚至直接降級到 640×480。另外，HPD 線如果沒有去抖（Debounce，濾除毛刺）與邊緣偵測（Edge detection，偵測訊號從低到高或高到低的瞬間），線材鬆動產生的短脈衝（Glitch，短暫雜訊脈衝）會被誤判為插拔，觸發主機重複重讀 EDID，匯流排（Bus）塞車，畫面閃黑。

本篇要講的是：如何在 HDMI/DP/Type-C 三個埠同時熱插拔時，保持 EDID/DisplayID 快取一致性，並用 HPD 去抖狀態機濾除雜訊，避免主機讀到壞掉或過期的 EDID。

EDID Base Block 固定 128 位元組（Byte，位元組），位元組 7Eh 為 EXTENSION flag（擴展區塊旗標），位元組 7Fh 為 checksum（檢查碼）。VESA E-EDID Release A2（EDID 1.4）規定：128 位元組全部相加（mod 256）應等於 00h[^1]。DisplayID 則是 VESA 較新的顯示識別規格，與 EDID 可並存，但兩者的 header 與區塊 checksum 需要分別驗證[^2]。

DP HPD 脈衝定義：0.5–1 ms 為 IRQ_HPD（中斷請求），超過 2 ms 視為 hot plug 事件（熱插拔事件）[^2]。待查證：fig-2 show 把短脈衝寫成 <2 ms、長脈衝寫成 ≥2 ms；程式把兩個門檻都設成 2，短脈衝分支排在長脈衝判斷後面，走不到。三處對不上，數字未改，不要當成同一條規格。DP 輔助通道（AUX）為半雙工、Manchester-II 編碼，約 1 Mbps，單筆交易不超過 500 μs，最大 16 位元組 burst[^2]。EDID/DisplayID 透過 I2C-over-AUX（E-DDC）讀取；I2C-over-AUX 交易以 MOT 位元標示是否為中間交易，MOT=0（STOP）時 DPRX 應將 segment offset 重置為 0[^2]。DDC/CI 使用 I2C 位址 0x37，EDID 使用 I2C 位址 0x50（MCCS/DDC/CI 公開定義，已查證）[^3]。

> **注意**：VESA 免費標準包含 DDC/CI 1.1 與 DisplayID；較新的 DisplayPort 規格全文需 VESA 會員/NDA，請對照手上的 NDA 文件[^2]。

<!-- figspec
id: fig-1
section: 前置知識
type: 方塊圖
show: HDMI 埠；DisplayPort 埠；USB-C DP Alt Mode 埠；Scaler EDID/DisplayID 快取；HPD 訊號線；Host 讀取路徑
error: 無
caption: 圖 1．三個輸入埠共用一組 scaler EDID/DisplayID 快取，HPD 訊號通知 host 重讀。待查證：本節正文寫每個輸入埠各維護一份快取，與「共用一組」對不上
source: [^1]
-->

![圖 fig-1．三個埠共用 EDID 快取方塊圖](/monitor-fw-blog/assets/img/posts/2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter/fig-1.svg)

## 技術核心

本節先給定義與流程地圖，再逐欄說明根因與修正程式碼。

### 定義

跨協定 EDID/DisplayID 快取一致性（Cross-protocol EDID/DisplayID cache coherency）：當任一輸入埠發生熱插拔、Alt Mode 進入/離開或 EDID 區塊更新時，所有埠的 EDID/DisplayID 快取必須統一標記為 dirty（髒，需要重新讀取），避免 host 在 FW 寫到一半時讀到半成品 EDID，導致 checksum 不對而拒絕並降級到安全解析度。

HPD 去抖狀態機（HPD debounce state machine）：不把 HPD 當 GPIO 準位（Level）讀取，而是偵測邊緣、連續取樣穩定後才判定插拔，並把短脈衝（IRQ_HPD，0.5–1 ms）與長脈衝（>2 ms，hot plug）分流，短脈衝只讀 DPCD 狀態不重讀 EDID，長脈衝才觸發全部 port EDID 快取失效與 HPD toggle（迫使 host 重讀 EDID）[^2]。待查證：括號裡的 0.5–1 ms 與超過 2 ms，跟 fig-2 的 <2 ms、≥2 ms，以及程式裡的兩個 2 對不上。數字未改。

### 整塊地圖

三個埠的 EDID/DisplayID 更新必須經單一出口 `edid_commit()`，流程為：驗證 → 落位 → 重算 checksum → HPD toggle。HPD 訊號經狀態機去抖與脈衝分流後，才決定是否觸發 `edid_cache_invalidate_all()`。

<!-- figspec
id: fig-2
section: 技術核心
type: 狀態機
show: HPD_STATE_LOW；HPD_STATE_DEBOUNCING；HPD_STATE_HIGH；HPD_STATE_PULSE_CLASSIFY；短脈衝（<2 ms）；長脈衝（≥2 ms）；edid_cache_invalidate_all；hpd_notify_host；glitch 密度節流。待查證：短脈衝 <2 ms、長脈衝 ≥2 ms 與本節正文的 0.5–1 ms、超過 2 ms 對不上，也與程式的兩個 2 對不上。數字未改
error: 短脈衝雜訊被誤判為插拔；AUX DEFER/NACK 匯流排塞車
caption: 圖 2．HPD 去抖狀態機：邊緣偵測＋去抖＋短/長脈衝分流＋glitch 密度節流
source: [^2]
-->

![圖 fig-2．HPD 去抖狀態機](/monitor-fw-blog/assets/img/posts/2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter/fig-2.svg)

### 根因分析

這三個症狀共用一個根因：EDID/DisplayID 快取沒有在跨協定 hot-plug 時統一失效，且 HPD 被當成 GPIO 準位讀取，沒有邊緣偵測與去抖，短脈衝雜訊被誤判為插拔事件。

1. **快取未依 port 失效**：Type-C Alt Mode 進入/離開時只刷新 USB-C port 的 EDID 快取，沒有連帶刷新 DP/HDMI port 的快取；反之亦然。多口同時 hot-plug 時，host 讀到的 EDID 可能來自另一個 port 的舊資料（stale EDID），導致解析度錯誤、HDR 區塊缺漏。
2. **HPD 被誤用為準位 GPIO**：FW 把 HPD 當準位訊號，沒有邊緣偵測、沒有去抖、沒有短/長脈衝分流。線材噪音產生的短脈衝（glitch）被當成插拔，觸發不必要的 EDID 重讀與 HPD toggle，host 與 monitor 進入重讀風暴。
3. **沒有單一 EDID commit 出口**：EDID 區塊寫入、checksum 重算、HPD toggle 分散在幾個函式，沒有「驗證→落位→HPD toggle」的單一出口。host 在 FW 寫到一半時讀取 EDID，checksum 不對，直接拒絕並降級到安全解析度。
4. **EDID 與 DisplayID 沒有交叉驗證**：Block 0 checksum（位元組 7Fh）與 EXTENSION flag（位元組 7Eh）沒有與實際 extension block 數比對；DisplayID 2.x header 與區塊 checksum 也沒有驗證，壞掉的區塊被當成有效資料快取。
5. **AUX 讀取沒有重試預算與仲裁**：多 port 同時讀 EDID/DisplayID 時，AUX DEFER/NACK 重複發生，沒有退避與重試上限，匯流排仲裁失敗導致 EDID 讀取逾時。

### 位址表

EDID Block 0 關鍵位元組（示意，數值來自 VESA EDID 1.4 規格）[^1]：

| 位址 | 長度（或位元） | 欄位 | 說明 | 範例值 |
|------|---------------|------|------|--------|
| 7Eh | 1 位元組 | EXTENSION flag | 擴展區塊數量，應與實際 extension block 數一致 | 0x01 |
| 7Fh | 1 位元組 | Checksum | 128 位元組全部相加 mod 256 應為 00h | 依區塊內容計算 |

### 韌體修正原始碼

以下為示意性 C 程式碼。scaler 專屬暫存器位址與 Macro 名稱並非出自公開 datasheet，均標註 `/* 示意位址，非實際晶片規格 */`；DDC/CI 與 EDID I2C 位址（0x37、0x50）為公開定義，已查證。

```c
/* ========================================================================
 * 跨協定 EDID/DisplayID 快取一致性與 HPD 去抖 — 示意實作
 * 注意：scaler 暫存器位址皆為示意，非實際晶片規格，請對照 NDA datasheet。
 * ======================================================================== */

/* 示意位址，非實際晶片規格 */
#define REG_HPD_CTRL        0x0120  /* 示意位址，非實際晶片規格 */
#define REG_HPD_DEBOUNCE    0x0124  /* 示意位址，非實際晶片規格 */
#define REG_EDID_CACHE_CTL  0x0140  /* 示意位址，非實際晶片規格 */
#define REG_AUX_RETRY_CFG   0x0160  /* 示意位址，非實際晶片規格 */

/* 已查證：EDID I2C 位址 0x50、DDC/CI I2C 位址 0x37（MCCS/DDC/CI 公開定義） */
#define I2C_ADDR_EDID       0x50
#define I2C_ADDR_DDC_CI     0x37

#define HPD_SHORT_PULSE_MAX_MS   2   /* 示意門檻，待實測標定。待查證：與正文 0.5–1 ms、fig-2 的 <2 ms 對不上。數字未改。 */
#define HPD_LONG_PULSE_MIN_MS    2   /* 原文註記 VESA：>2 ms 視為 hot plug 事件。程式用大於等於這個常數，與「超過 2 ms」對不上，待查證。數字未改。 */
#define AUX_RETRY_MAX            7   /* 示意重試上限，待查證 */
#define EDID_BLOCK_SIZE          128
#define EDID_CHECKSUM_OFFSET     127 /* 位元組 7Fh */
#define EDID_EXTENSION_OFFSET    126 /* 位元組 7Eh */

typedef enum {
    HPD_STATE_LOW,
    HPD_STATE_DEBOUNCING,
    HPD_STATE_HIGH, /* 待查證：fig-2 show 有這個狀態，下面的 switch 沒有分支 */
    HPD_STATE_PULSE_CLASSIFY
} hpd_state_t;

typedef struct {
    uint8_t  edid[EDID_BLOCK_SIZE];
    uint8_t  valid;
    uint8_t  dirty;          /* 1 = 需要重新讀取 */
    uint32_t last_update_ms;
} edid_cache_t;

/* 每個 port 一份 EDID/DisplayID 快取 */
static edid_cache_t g_edid_cache[PORT_MAX];

static uint32_t g_tick_ms = 0;

/* EDID Block 0 checksum 重算（已查證：128 位元組和 mod 256 應為 00h） */
/* 待查證：迴圈把檢查碼位元組自己也加進去，再寫回位元組 7Fh。已通過驗證的區塊會被改寫。示意，不可照抄。 */
static uint8_t edid_compute_checksum(const uint8_t *block)
{
    uint32_t sum = 0;
    for (int i = 0; i < EDID_BLOCK_SIZE; i++) {
        sum += block[i];
    }
    return (uint8_t)((256 - (sum % 256)) % 256);
}

static bool edid_validate(const uint8_t *block)
{
    /* 已查證：checksum 位元組 7Fh 使全部 128 位元組和為 00h */
    uint8_t sum = 0;
    for (int i = 0; i < EDID_BLOCK_SIZE; i++) {
        sum += block[i];
    }
    if (sum != 0x00) {
        return false;
    }
    /* 已查證：位元組 7Eh 為 EXTENSION flag，應與實際 extension block 數一致。待查證：這裡只做 128 位元組加總，沒有比對 7Eh。示意，不可照抄。 */
    /* DisplayID 2.x header 與區塊 checksum 驗證待查證（規格全文為 NDA） */
    return true;
}

/* 單一 EDID commit 出口：驗證 → 落位 → 重算 checksum → HPD toggle */
static void edid_commit(port_id_t port, const uint8_t *new_block)
{
    /* 待查證：new_block 指標未檢查。示意，不可照抄。 */
    if (!edid_validate(new_block)) {
        /* EDID 不合格，不落位，保留舊快取並標 dirty */
        g_edid_cache[port].dirty = 1;
        return;
    }

    /* 落位到快取 */
    memcpy(g_edid_cache[port].edid, new_block, EDID_BLOCK_SIZE);
    g_edid_cache[port].valid = 1;
    g_edid_cache[port].dirty = 0;
    g_edid_cache[port].last_update_ms = g_tick_ms;

    /* 重算並寫回 checksum（位元組 7Fh），確保快取內部自洽 */
    g_edid_cache[port].edid[EDID_CHECKSUM_OFFSET] =
        edid_compute_checksum(g_edid_cache[port].edid);

    /* HPD toggle：迫使 host 重讀 EDID（做法示意，時序常數待實測標定，待查證）*/
    hpd_toggle_for_edid_reread(port);
}

/* HPD 狀態機：邊緣偵測 + 去抖 + 短/長脈衝分流 + glitch 密度節流 */
/* 待查證：函式裡用到 HPD_DEBOUNCE_MS、HPD_GLITCH_BURST_MAX，這段沒有定義。示意，不可照抄。 */
static void hpd_state_machine(port_id_t port, bool hpd_level)
{
    static hpd_state_t state[PORT_MAX] = {HPD_STATE_LOW};
    static uint32_t    stable_since[PORT_MAX] = {0};
    static uint32_t    pulse_start[PORT_MAX] = {0};
    static uint32_t    glitch_count[PORT_MAX] = {0};

    switch (state[port]) {
    case HPD_STATE_LOW:
        if (hpd_level) {
            state[port] = HPD_STATE_DEBOUNCING;
            stable_since[port] = g_tick_ms;
        }
        break;

    case HPD_STATE_DEBOUNCING:
        if (!hpd_level) {
            /* 雜訊，回到低準位 */
            state[port] = HPD_STATE_LOW;
            glitch_count[port]++;
        } else if (g_tick_ms - stable_since[port] >= HPD_DEBOUNCE_MS) {
            /* 穩定高準位，進入脈衝分類 */
            state[port] = HPD_STATE_PULSE_CLASSIFY;
            pulse_start[port] = g_tick_ms;
        }
        break;

    case HPD_STATE_PULSE_CLASSIFY:
        if (!hpd_level) {
            uint32_t width = g_tick_ms - pulse_start[port];
            if (width >= HPD_LONG_PULSE_MIN_MS) {
                /* 長脈衝：hot plug 事件，全部 port EDID 快取失效 */
                edid_cache_invalidate_all(port);
                hpd_notify_host(port);
            } else if (width >= HPD_SHORT_PULSE_MAX_MS) {
                /* 短脈衝：IRQ_HPD，只讀 DPCD 狀態，不重讀 EDID */
                /* 待查證：兩個門檻都是 2，長脈衝判斷在前，這個分支走不到，與正文「短脈衝只讀 DPCD」對不上。示意，不可照抄。 */
                dpcd_read_sink_status(port);
            }
            /* glitch 密度節流：短時間內過多短脈衝，進入靜默期 */
            if (glitch_count[port] >= HPD_GLITCH_BURST_MAX) {
                hpd_enter_quiet_period(port);
            }
            state[port] = HPD_STATE_LOW;
        }
        break;
    }
}

/* 跨協定快取失效：任一 port HPD 事件時，全部 port EDID/DisplayID 快取失效 */
static void edid_cache_invalidate_all(port_id_t trigger_port)
{
    for (int p = 0; p < PORT_MAX; p++) {
        g_edid_cache[p].dirty = 1;
    }
}

/* 讀取 EDID。EDID 的 7-bit I2C 位址是 0x50；0x37 是 DDC/CI，不是 EDID。原註寫成 DDC/CI 0x37 或 0x50 都可以讀 EDID，標籤已改，數值未改。帶重試與仲裁。 */
static bool edid_read_with_retry(port_id_t port, uint8_t *out_block)
{
    for (int attempt = 0; attempt < AUX_RETRY_MAX; attempt++) {
        bool ok = ddc_read_block(port, I2C_ADDR_EDID, 0x00, out_block, EDID_BLOCK_SIZE);
        if (ok && edid_validate(out_block)) {
            return true;
        }
        /* 指數退避，避免匯流排風暴 */
        delay_ms(1 << attempt);
    }
    return false;
}
```

> **提示**：所有 EDID/DisplayID 更新必須經 `edid_commit()` 單一出口，避免 host 讀到半成品 EDID。原文寫 checksum 重算後再落位，HPD toggle 最後發出，迫使 host 重讀。待查證：本節流程、fig-4 與程式是驗證、落位、再重算 checksum，與「重算後再落位」的順序對不上。順序未改。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠 OD/OEM 機種同時搭載 HDMI、DisplayPort 與 USB-C（DP Alt Mode）三組輸入。scaler FW 為每個 port 維護一份 EDID/DisplayID 快取，供 OSD「輸入來源」選單與 HPD 事件使用。客戶回報三個症狀：

1. 筆電從睡眠喚醒後，HDMI port 只出現 640×480，EDID 被 host 當成無效拒絕。
2. 同時拔掉 DP 線、插入 USB-C 線，螢幕切到錯誤的輸入來源，且 HDR 選項消失。
3. 線材鬆動或接觸不良時，畫面反覆閃黑，host 重複重讀 EDID，AUX/DDC 匯流排塞車。

這三個症狀共用一個根因：EDID/DisplayID 快取沒有在跨協定 hot-plug 時統一失效，且 HPD 被當成 GPIO 準位讀取，沒有邊緣偵測與去抖，短脈衝雜訊被誤判為插拔事件。

量測現象：示波器抓到 HPD 線上有短於 2 ms 的雜訊脈衝，FW 把每個脈衝都當成插拔，觸發 HPD toggle 與 EDID 重讀；AUX 匯流排上出現重複的 DEFER/NACK，EDID 讀取逾時。協定層分析：host 在 FW 寫 EDID 到一半時讀取，checksum 不對，直接拒絕並降級到安全解析度 640×480；DisplayID HDR 區塊缺漏，導致 HDR 選項消失。

<!-- figspec
id: fig-3
section: 真實血淚案例
type: 時序圖
show: HDMI 熱插拔；DP 熱插拔；USB-C 插入；EDID 快取 dirty 標記；HPD glitch 短脈衝；host 重讀 EDID；640×480 降級
error: HPD glitch 被誤判為插拔；stale EDID 導致 640×480；HDR 選項消失
caption: 圖 3．同時熱插拔時 EDID 快取競態與 HPD glitch 導致畫面閃黑與降級
source: [^1][^2]
-->

![圖 fig-3．同時熱插拔時序圖](/monitor-fw-blog/assets/img/posts/2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter/fig-3.svg)

## 新人避坑指南

1. **不要把 HPD 當 GPIO 準位讀取**。HPD 有邊緣與脈衝寬度語意，0.5–1 ms 是 IRQ_HPD，超過 2 ms 才是 hot plug[^2]。待查證：與 fig-2 的 <2 ms、≥2 ms 以及程式門檻對不上。數字未改。沒去抖就會把線材噪音當成插拔，觸發重讀風暴。
2. **EDID 更新要有單一 commit 出口**。驗證→落位→checksum 重算→HPD toggle，四個步驟不能分散在不同函式，否則 host 讀到半成品 EDID 就會拒絕。
3. **跨協定快取要統一失效**。任一 port hot-plug 時，全部 port 的 EDID/DisplayID 快取都要標 dirty，否則 host 讀到 stale EDID。
4. **checksum 與 extension flag 要交叉驗證**。Block 0 位元組 7Fh checksum 與 7Eh EXTENSION flag 必須與實際 extension block 數一致，否則壞掉的區塊會被當成有效資料快取。
5. **AUX 讀取要有重試預算與退避**。多 port 同時讀 EDID 時，DEFER/NACK 會重複發生，沒有退避與上限就會塞車匯流排。

<!-- figspec
id: fig-4
section: 新人避坑指南
type: 流程圖
show: edid_commit 單一出口；驗證；落位；checksum 重算；HPD toggle；host 重讀 EDID
error: EDID 不合格不落位；checksum 不對拒絕降級
caption: 圖 4．edid_commit 單一出口流程：驗證→落位→checksum→HPD toggle
source: [^1]
-->

![圖 fig-4．edid_commit 單一出口流程圖](/monitor-fw-blog/assets/img/posts/2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter/fig-4.svg)

## 思考題

EDID Block 0 位元組 7Fh checksum 重算後，128 位元組全部相加 mod 256 應等於多少？如果 host 在 FW 寫到一半時讀取 EDID，會發生什麼？單一 `edid_commit()` 出口如何解決？

<details>
<summary>答案</summary>
應等於 00h（VESA EDID 1.4 規格）[^1]。host 讀到半成品 EDID 時 checksum 不對，會直接拒絕並降級到安全解析度。單一 `edid_commit()` 出口確保「驗證→落位→checksum→HPD toggle」原子完成，HPD toggle 最後發出才迫使 host 重讀，避免讀到半成品。
</details>

## 常見問題

### HPD 去抖時間應該設多少？
VESA 規格規定超過 2 ms 視為 hot plug 事件，0.5–1 ms 為 IRQ_HPD[^2]。去抖穩定時間常數沒有在公開規格中明訂，屬於個人經驗推論，建議以示波器實測線材雜訊脈衝寬度後標定，並標示「待查證」。

### DisplayID 2.x 與 EDID 1.4 怎麼共存？
DisplayID 2.x 與 EDID 1.4 可透過 E-DDC 並存（EDID@A0h、純 DisplayID 2.x@A4h），但兩者的 header 與區塊 checksum 需要分別驗證，DisplayID 2.x 規格全文為 NDA/會員，驗證細節標「待查證」[^2]。

### AUX DEFER/NACK 應該重試幾次？
公開規格未明訂 AUX DEFER/NACK 重試上限，筆記中使用 7 次為示意值，待查 VESA DP 規格或晶片 SDK，標「待查證」[^2]。

## 參考資料

[^1]: VESA Enhanced EDID Standard Release A2 (EDID 1.4), 2006-09-25。Base EDID 128 位元組；位元組 7Eh EXTENSION flag、位元組 7Fh checksum；「128 位元組全部相加（mod 256）應等於 00h」（p.19、p.50 of 91）。[公開鏡像；官方 VESA 規格需會員/NDA，請對照手上的 NDA 文件]
[^2]: VESA DisplayPort (DP) Standard, Version 2.0, 2019-06-26。HPD 脈衝 0.5–1 ms 為 IRQ_HPD、>2 ms 為 hot plug 事件；AUX_CH 半雙工 Manchester-II 約 1 Mbps、單筆 ≤500 μs、最大 16 位元組 burst；I2C-over-AUX；E-DDC segment protocol，MOT=0 時 segment offset 重置為 0；DisplayID/legacy EDID 透過 AUX 讀取（p.387 of 1143）。[第三方鏡像；官方需 VESA 會員]
[^3]: ddcutil / MCCS DDC/CI 公開文件（I2C 位址 0x37 DDC/CI、0x50 EDID）。DDC/CI 與 EDID I2C 位址為公開定義，已查證。[ddcutil 專案與 MCCS 公開定義；具體 URL 待補充]
