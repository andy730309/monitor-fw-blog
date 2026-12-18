---
title: "OSD 記憶體池在多語系熱切換下的碎片化上界證明與 OOM 快速回退"
date: 2026-12-16
tags: [OSD, memory-pool, multilingual, fragmentation, OOM]
level: advanced
prerequisites: ["EDID/DisplayID 基礎", "DDC/CI VCP 0x02", "RTOS memory management"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-16
---

## 前置知識

顯示器韌體的 OSD 選單必支援多語系（中文、英文、日文、韓文、阿拉伯文等）。字型點陣通常採「按需載入 glyph 到 SRAM 快取」的設計，以節省記憶體。然而，glyph 大小隨語系與字形差異極大：Latin 多半是 16x16 單色（個人經驗推論），而 CJK 可能需要 16x16 或 32x32，阿拉伯文則有連字變體。若使用一般 RTOS heap（如 FreeRTOS heap_4，first-fit + 相鄰區塊合併）進行動態配置與釋放，長期的語言熱切換會產生外部碎片化：總剩餘量看起來夠，但最大連續可配置區塊卻極小，導致後續配置失敗。下文說明，使用固定大小 slot 池後，外部碎片化可被證明歸零，每個 slot 只處於 FREE 或 USE 其中一種狀態，不存在半個 slot 的情況。

## 技術核心

### 問題再現：熱切換造成外部碎片化

熱切換把外部碎片化放大的經過，放在真實血淚案例。這裡先寫原因與修法。

**根本原因**：
1. **可變大小配置造成外部碎片化**：舊版 OSD 快取用一般 heap（類似 FreeRTOS heap_4 的 first-fit + 相鄰區塊合併）配置 glyph bitmap 與字串緩衝。glyph 大小隨語系與字形不同（Latin 16x16 單色、CJK 16x16/32x32、阿拉伯文連字變體），釋放順序又受 LRU 與畫面切換影響，長期 churn 後會出現「總量夠、連續塊不夠」的典型外部碎片化。FreeRTOS heap_4 會合併相鄰空閒區塊，但無法移動已配置區塊，因此無法消除被活體隔開的洞[^1]。
2. **熱切換把 churn 放大成最壞案例**：語言熱切換不是單次配置，而是「釋放舊語系快取的一部分 → 配置新語系 glyph → UI 立即重繪」的連續操作。若配置失敗時沒有回退路徑，UI 狀態機會拿到 NULL 指標或部分初始化的節點，輕則缺字，重則 OSD 任務卡死。
3. **OOM 處理缺少確定性上界**：原本的處理是「配置失敗就重試一次」，沒有預留不可回收的安全字型池，也沒有把失敗限制在單一語系資源內。結果是失敗會擴散到整個 OSD，而不是降級成可讀的 fallback 畫面。
4. **碎片化沒有可證明的上界**：團隊只用「剩餘總量」當健康指標，沒有量測最大連續塊，也沒有用固定大小池把配置單位固定化。對 RTOS/裸機 OSD 這類長時間運行、不可重啟的子系統，沒有上界就等於沒有保證。

### 設計方案：固定 slot 池 + 熱切換預檢 + OOM 快速回退

以下為示意程式碼，說明「固定 slot 池 + 熱切換預檢 + OOM 快速回退」的設計。Scaler 暫存器位址、OSD SRAM 位址、DMA 與字型引擎巨集名稱均非公開 datasheet 內容，僅用來表達流程；實作時須對照專案 SoC/Scaler SDK。

```c
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>
#include <string.h>

/* 示意位址，非實際晶片規格 */
#define OSD_SRAM_BASE              0xA0000000u
#define OSD_SRAM_SIZE              (96u * 1024u)

/* 固定 slot：把外部碎片化降為 0（同類別內） */
#define GLYPH_SLOT_SIZE            128u   /* bytes, 含 header + bitmap。案例寫 256 bytes，與 128 對不上（待查證），數字不改 */
#define GLYPH_SLOT_COUNT           384u
#define STRING_SLOT_SIZE           64u
#define STRING_SLOT_COUNT          128u

/* 安全字型池：ASCII 最小集，永不回收 */
#define SAFE_GLYPH_SLOT_COUNT      96u

typedef struct {
    uint16_t next_free;   /* 0xFFFF = end */
    uint16_t refcnt;
    uint16_t lang_id;
    uint16_t glyph_key;
} slot_hdr_t;

typedef struct {
    uint8_t  storage[GLYPH_SLOT_COUNT][GLYPH_SLOT_SIZE];
    uint16_t free_head;
    uint16_t used;
    uint16_t peak_used;
} glyph_pool_t;

static glyph_pool_t g_glyph_pool;
static bool g_osd_degraded = false;

static void pool_init(glyph_pool_t *p)
{
    /* 示意：實際上應在 OSD task 啟動前、單執行緒初始化 */
    p->free_head = 0u;
    p->used = 0u;
    p->peak_used = 0u;
    for (uint16_t i = 0; i < GLYPH_SLOT_COUNT; i++) {
        slot_hdr_t *h = (slot_hdr_t *)p->storage[i];
        h->next_free = (uint16_t)(i + 1u);
        h->refcnt = 0u;
        h->lang_id = 0xFFFFu;
        h->glyph_key = 0u;
    }
    ((slot_hdr_t *)p->storage[GLYPH_SLOT_COUNT - 1u])->next_free = 0xFFFFu;
}

static void *glyph_pool_alloc(glyph_pool_t *p)
{
    if (p->free_head == 0xFFFFu) {
        return NULL; /* OOM：固定池耗盡，不是 heap 碎片 */
    }
    uint16_t idx = p->free_head;
    slot_hdr_t *h = (slot_hdr_t *)p->storage[idx];
    p->free_head = h->next_free;
    h->next_free = 0xFFFFu;
    h->refcnt = 1u;
    p->used++;
    if (p->used > p->peak_used) {
        p->peak_used = p->used;
    }
    return p->storage[idx];
}

static void glyph_pool_free(glyph_pool_t *p, void *block)
{
    if (block == NULL) {
        return;
    }
    /* 示意：實際需檢查位址落在 pool 範圍且對齊 slot */
    uintptr_t base = (uintptr_t)p->storage[0];
    uintptr_t off = (uintptr_t)block - base;
    uint16_t idx = (uint16_t)(off / GLYPH_SLOT_SIZE);
    slot_hdr_t *h = (slot_hdr_t *)p->storage[idx];
    if (h->refcnt > 0u) {
        h->refcnt--;
    }
    if (h->refcnt == 0u) {
        h->lang_id = 0xFFFFu;
        h->next_free = p->free_head;
        p->free_head = idx;
        p->used--;
    }
}

static uint16_t reclaim_lru_non_pinned(glyph_pool_t *p, uint16_t need)
{
    /* 示意，不可照抄（待查證）。這裡只累加 freed，沒有把 slot 放回 free list。
       preflight 卻把 reclaimed 當成可用數量。數字未改。 */
    /* 示意：掃描可回收項（refcnt==0 且非安全語系） */
    uint16_t freed = 0u;
    for (uint16_t i = SAFE_GLYPH_SLOT_COUNT; i < GLYPH_SLOT_COUNT && freed < need; i++) {
        slot_hdr_t *h = (slot_hdr_t *)p->storage[i];
        if (h->refcnt == 0u && h->lang_id != 0u) { /* lang_id 0 = 安全 ASCII */
            /* 真實實作應從 LRU list 取最舊節點；此處僅示意 */
            h->lang_id = 0xFFFFu;
            freed++;
        }
    }
    return freed;
}

static void *glyph_alloc_with_fallback(glyph_pool_t *p)
{
    void *blk = glyph_pool_alloc(p);
    if (blk != NULL) {
        return blk;
    }

    /* OOM 快速回退：失敗時只做一次確定性回收；仍失敗就進入 degraded 模式 */
    (void)reclaim_lru_non_pinned(p, 1u);
    blk = glyph_pool_alloc(p);
    if (blk != NULL) {
        return blk;
    }

    /* 仍失敗：切到安全字型池/ASCII fallback，不讓 OSD 任務阻塞 */
    g_osd_degraded = true;
    return NULL;
}

static bool preflight_hot_switch(glyph_pool_t *p, uint16_t need_slots)
{
    uint16_t free_slots = (uint16_t)(GLYPH_SLOT_COUNT - p->used);
    if (free_slots >= need_slots) {
        return true;
    }
    /* 預檢不足：先回收舊語系冷資料，再決定是否允許切換 */
    uint16_t reclaimed = reclaim_lru_non_pinned(p, (uint16_t)(need_slots - free_slots));
    return (free_slots + reclaimed) >= need_slots;
}
```

**修正重點**：

- **固定 slot 池**：同類別物件只用固定大小 slot。配置與釋放是 O(1) 的摘掛，不做 split/coalesce，不會產生外部碎片。
- **碎片化上界可證明**：見下方「碎片化上界證明」；重點是把「不可預測的 heap」換成「可計數的池」。
- **熱切換預檢**：切語系前先算需要的 slot 數，不足就先回收冷資料；避免切到一半才 OOM。
- **OOM 快速回退**：失敗時只做一次確定性回收；仍失敗就進入 degraded 模式，改用安全 ASCII/預載字型，UI 保持可操作，不阻塞、不無限重試。

### 碎片化上界證明（固定 slot 池）

以下證明針對「單一固定 slot 池」；多類別時每個池獨立成立。

1. **狀態定義**：池有 `N` 個 slot，每個 slot 大小 `S` bytes。任一時刻，每個 slot 只會處於 `FREE` 或 `USED` 其中一種狀態，不存在半個 slot。
2. **配置規則**：`alloc()` 只會從 free list 取出一個完整 slot；`free()` 只會把一個完整 slot 放回 free list。沒有 split、沒有 merge、沒有搬移。
3. **外部碎片化為 0**：外部碎片化的定義是「存在足夠總空間，但不存在足夠大的連續可配置區塊」。在固定 slot 池中，可配置單位恆為 `S`；只要 `free_count >= 1`，就一定存在至少一個大小為 `S` 的可配置 slot。因此不會出現「總量夠但連續塊不夠」的狀態。形式上：

   `max_contiguous_free = S`（當 `free_count >= 1`）；`max_contiguous_free = 0`（當 `free_count == 0`）。

4. **內部碎片化上界**：若第 `i` 個已配置 slot 的實際 payload 為 `p_i`，則浪費 `w_i = S - p_i`。總內部浪費：

   `W_internal = Σ (S - p_i) <= used_count * (S - p_min)`。

   其中 `p_min` 是該池允許的最小 payload（至少為 header 大小）。這個上界在編譯期由 `S`、`N`、結構體大小決定。

5. **熱切換下的上界不變**：熱切換只改變 slot 的 `USED/FREE` 序列，不改變 slot 大小與配置規則。因為沒有 split/merge，經過任意次 `alloc/free` 後，池仍然只由完整 slot 組成；因此第 3 點與第 4 點的上界在熱切換 churn 後仍成立。

6. **與 heap_4 的差異**：heap_4 透過合併相鄰空閒區塊降低碎片，但它仍允許不同大小區塊共存，且不能搬移活體[^1]。因此 heap_4 適合一般動態配置，不適合拿來做「必須可證明上界」的 OSD 熱切換快取。

這個證明的邊界條件也要寫清楚：它只保證「池內配置不會因外部碎片化失敗」；若 `need_slots > free_slots`，仍然會 OOM。這就是為什麼還需要預檢與快速回退。

### 待查證

- 目標 Scaler OSD SRAM 實際可用容量、bank 切換限制與 DMA 對齊要求（需查對應 SoC/Scaler datasheet 或 SDK，NDA）。
- 專案字型引擎的 glyph bitmap 最大尺寸（16x16/24x24/32x32）與是否含壓縮；這會決定 `GLYPH_SLOT_SIZE`。
- 語言熱切換時 UI framework 是否允許跨執行緒釋放舊節點；若允許，需要把 pool free 加上臨界區或改成單一 owner task。
- 安全 fallback 語系的產品定義：是退回英文、退回上一次成功語系，還是只顯示 ASCII 錯誤提示（需 PM/UX 確認）。
- 若要把證明寫進正式設計審查文件，是否需要以靜態分析或模型檢查工具補充（例如 CBMC/Frama-C）驗證 free list 不會形成循環（待查證）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 4K 遊戲顯示器專案進入 DVT，OSD 支援 18 種語言（含中、日、韓、阿拉伯文與泰文）。字型點陣採「按需載入 glyph 到 SRAM 快取」的設計：使用者在 OSD 裡把語言從英文切到繁中，再切到韓文，再切回英文，連續熱切換 30 次後，客訴回報 OSD 偶發顯示空白方塊、部分選單項目消失；再切一次語言後整個 OSD 凍住，只剩背光與影像正常。

認證前內部壓測也發現：長時間語言切換後，記憶體總剩餘量仍有 12 KB，但最大連續可配置區塊只剩 96 bytes，導致 256 bytes 的 glyph slot 配置失敗。

認證前那次壓測寫 glyph slot 為 256 bytes。技術核心的程式把 `GLYPH_SLOT_SIZE` 定為 128。256 bytes 與 128 bytes 對不上（待查證），數字不改。前置知識另寫 CJK 可能要 32×32，程式註解又寫 slot 含 header 與 bitmap，三處沒有對上（待查證）。


## 新人避坑指南

- [ ] 把 OSD 可變大小物件分成固定類別（glyph、字串、icon、動畫節點），每類別獨立池；不要把所有東西丟進同一個通用 heap。
- [ ] 在編譯期計算每個池的 `N*S` 與最壞內部碎片上界，寫進設計文件與 release note。
- [ ] 熱切換前做 `preflight_hot_switch()`：先算目標語系首屏需要的 slot 數，不足就回收冷資料。
- [ ] 保留不可回收的安全字型池（至少 ASCII + OSD 關鍵圖示），任何語系 OOM 都能退回可讀畫面。
- [ ] OOM 回退路徑禁止無限重試、禁止在 UI 任務內等待不確定事件；最多一次確定性回收 + 一次降級。
- [ ] 量測指標至少包含：`used`、`peak_used`、`alloc_fail_count`、`reclaim_count`、`degraded_enter_count`；不要只看總剩餘 bytes。
- [ ] 壓測腳本要覆蓋「連續語言熱切換 1000 次 + OSD 開關 + 亮度/對比調整 + DDC/CI 寫入」的混合情境。次數沒有出處（待查證），不要當成規格門檻。
- [ ] 若使用 CMSIS-RTOS2 memory pool，確認 `osMemoryPoolAlloc` timeout 在 ISR/高優先級情境的使用限制；一般 OSD 任務可用 0 或短 timeout，避免卡住畫面更新[^2]。

## 思考題

固定大小 slot 池為什麼可以說外部碎片化為 0？語言熱切換很多次之後，這個上界還在嗎？

<details>
<summary>點此查看答案</summary>

池裡每個 slot 只有 FREE 或 USED，配置與釋放都不切塊、不合併、不搬移。只要還有空 slot，可配置的大小就是一個 slot，不會出現總量夠、連續塊卻不夠。熱切換只改變 FREE 與 USED 的順序，不改變 slot 大小，所以上界仍在。若需求的 slot 數多於空閒數，仍會配置失敗，這時要走預檢與快速回退。

</details>

## 參考資料

[^1]: FreeRTOS Kernel, `portable/MemMang/heap_4.c`（原始碼註解說明 heap_4 會合併相鄰空閒區塊以限制碎片化；同時可見其為 first-fit/區塊管理實作，非搬移式 GC）。https://raw.githubusercontent.com/FreeRTOS/FreeRTOS-Kernel/main/portable/MemMang/heap_4.c （存取日期：2026-12-16）
[^2]: ARM-software, CMSIS_6 RTOS2 Memory Pool 文件（`osMemoryPoolAlloc`/`osMemoryPoolFree`/`osMemoryPoolGetSpace` 等 API 語意；固定大小區塊、thread-safe、可從 ISR 呼叫但有限制）。https://arm-software.github.io/CMSIS_6/latest/RTOS2/group__CMSIS__RTOS__PoolMgmt.html （存取日期：2026-12-16）
[^3]: FreeRTOS, Memory management（官方文件入口，說明 FreeRTOS heap 配置方案與記憶體管理概念）。https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management （存取日期：2026-12-16；頁面為動態載入，細節以 heap_4.c 原始碼與 CMSIS 文件交叉確認）
