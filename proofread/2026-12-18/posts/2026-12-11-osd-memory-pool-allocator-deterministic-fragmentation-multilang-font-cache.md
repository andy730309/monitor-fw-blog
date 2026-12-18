---
title: "OSD 開十天就掉字、切語言就當機？用固定 slot 記憶體池把碎片上界寫進設計"
date: 2026-12-11
tags: [OSD, memory pool, fragmentation, font cache, LRU, MCCS, CJK]
level: advanced
prerequisites: ["OSD menu table-driven 架構與資源壓縮", "Scaler FW 的 ISR 與 task 分工", "C 語言結構、連結串列與快取概念"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-11
---

## 前置知識

先想像一間倉庫。可變長度配置（variable-size allocation）就像倉庫裡不畫格子，貨來就找空地塞；剛開始很省，但出貨、退貨幾輪之後，地上全是大小不一的洞。明明加起來還有一大片面積，偏偏要放一個 288 bytes 的箱子時，每個洞都差一點。這就是外部碎片（external fragmentation）：總剩餘量足夠，最大連續區塊卻不夠。

顯示器的 OSD 字型快取正好是這種場景。CJK 16×16 單色字（1 bpp）大約 32 bytes，24×24 抗鋸齒（4 bpp）大約 288 bytes，32×32（4 bpp）大約 512 bytes，尺寸差一個數量級。如果這三種字形全部丟進同一個通用 heap，每天在那裡 alloc／free，碎片化是結構性結果，不是運氣不好。

另一種做法是把倉庫先畫好固定大小的格子，也就是固定 slot 記憶體池（fixed-size slot pool）。每個池的格子一樣大，free list 只串接同尺寸的格子，所以「最大可用區塊」永遠等於一個格子，外部碎片在設計上就是零。代價是內部碎片（internal fragmentation）：格子比實際 payload 大一點，那點浪費有明確上限。

還有兩個名詞要先分清楚。LRU（least recently used）是淘汰順序，決定快取滿了先丟誰；引用計數（reference count）是「這個字形現在還有沒有人在用」。兩者少一個都會出事，後面會看到。

## 技術核心

一句話定義：OSD 字型快取要的是一個「配置失敗原因只有一種」的配置器，而不是一個「大部分時候都配得到」的通用 malloc。

整體路徑如圖 1。字串表解出 codepoint，先查快取；命中就加引用計數並更新 LRU；未命中才依字型尺寸選 slot 類別，從該類別的 free list 彈一個格子。格子用完時不是去別的池借，也不是壓縮 heap，而是走 LRU 驅逐；真的驅不掉就畫方塊字並記 log。

```mermaid
%% 圖：OSD 字形請求在固定 slot 池與 LRU 快取之間的路徑
flowchart LR
    A[字串表取出 codepoint] --> B{快取命中}
    B -- 是 --> C[refcnt 加一並更新 LRU]
    B -- 否 --> D[依字型尺寸選 slot 類別]
    D --> E{該類別還有空 slot}
    E -- 有 --> F[配置 slot 並 rasterize]
    E -- 沒有 --> G[從 LRU 尾端找 refcnt 為零的節點]
    G --> H{找到可驅逐節點}
    H -- 是 --> F
    H -- 否 --> I[畫方塊字並記錄 log]
    F --> J[標記 READY 後回傳點陣]
```

圖 1．字形請求路徑。失敗只有兩條：快取無可驅逐節點，或該類別 slot 用完；兩條都走 graceful fallback。

### 為什麼通用 malloc 在 OSD 上一定會踩雷

first-fit／best-fit 的 free list 對外部碎片沒有保證上界。最壞情況就是本文開頭那個畫面：heap 還有 3 KB，最大連續區塊只剩 96 bytes，而下一個 24×24 抗鋸齒字形要 288 bytes。這不是某一行程式寫錯，是配置策略和物件尺寸分布不匹配。

Linux kernel 對「大量相同大小的物件」建議走 slab cache，而不是每次 `kmalloc`，理由之一就是避免不同尺寸物件在同一個 heap 裡互相製造碎片；`kmalloc` 本身還要求實體連續記憶體，並受 `KMALLOC_MAX_SIZE` 限制[^2]。OSD 的處境比 kernel 更單純：字形尺寸在設計期就固定，根本不需要通用配置器。

另一個常見誤解是「換一個更聰明的配置器就好」。TLSF（Two-Level Segregated Fit）這類即時配置器確實以 O(1) 與可分析的碎片行為聞名，但這次查閱官方頁面連線失敗，具體的 fragmentation bound 數字待查證[^5]。就算可用，對 OSD 這種尺寸類別少、生命週期可預測的場景，固定 slot 池還是更簡單、更容易證明。

### 固定 slot 類別的數學：外部碎片為零，內部碎片有上限

內部碎片率上限可以寫成一條式子：

內部碎片率上限 =（slot size − 最大 payload）÷ slot size

只要在編譯期確認每個類別的 payload 放得下，執行期就不會出現「有空間卻配不到」。表 1 是示意的類別規劃，數值為情境假設，量產前要用實際字型資產統計最大 glyph 位元組數，slot size 取 8 bytes 對齊後向上取整。

表 1．字型 slot 類別規劃（示意，數值為情境假設）

| 類別 | 字型用途 | payload | slot size | slot 數 | 池大小 | 內部碎片上限 |
|---|---|---|---|---|---|---|
| 0 | 8×16 單色（1 bpp） | 16 B | 24 B | 64 | 1536 B | 33.3% |
| 1 | 16×16 單色（1 bpp） | 32 B | 40 B | 96 | 3840 B | 20.0% |
| 2 | 24×24 抗鋸齒（4 bpp） | 288 B | 320 B | 24 | 7680 B | 10.0% |
| 3 | 32×32 抗鋸齒（4 bpp） | 512 B | 544 B | 8 | 4352 B | 5.9% |
| — | 合計 | — | — | 192 | 17408 B | ≤ 33.3% |

> **注意**
>
> 表 1 是設計示例，不是量產實測值。若某個語系出現比預期大的 glyph，正確做法是調整類別或加大 slot，不是回頭改成可變長度配置。

### 資料結構：pool 與 glyph entry 分開管

pool 只管「格子」，glyph entry 只管「這個格子對應哪個字形、被誰引用、在 LRU 的哪個位置」。兩者分開，配置器就不需要了解字型語意。

```c
/* osd_pool.h —— 示意架構，非特定 scaler SDK */
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>
#include <assert.h>

#define OSD_POOL_CLASSES      4u
#define OSD_GLYPH_ENTRIES     192u
#define OSD_SCRATCH_BYTES     2048u
#define OSD_INVALID_SLOT      0xFFFFu

/* 示意位址，非實際晶片規格 */
#define REG_OSD_ENGINE_CTRL   0x5B10u  /* OSD 引擎控制 */
#define REG_OSD_VBLANK_STAT   0x5B14u  /* vblank 狀態旗標 */

typedef struct {
    uint16_t slot_size;
    uint16_t slot_count;
    uint16_t used;
    uint16_t high_water;
    uint16_t free_head;
    uint8_t *base;
    uint16_t *next_free;      /* free list 連結，長度 = slot_count */
} osd_pool_t;

typedef enum {
    GLYPH_FREE = 0,
    GLYPH_LOADING,
    GLYPH_READY
} glyph_state_t;

typedef struct {
    uint32_t key;             /* hash(face_id, size, gindex, format) */
    uint16_t pool_idx;
    uint16_t slot_idx;
    uint16_t refcnt;
    uint16_t lru_prev;
    uint16_t lru_next;
    uint32_t last_use_tick;
    glyph_state_t state;
} glyph_entry_t;
```

pool 的 metadata（`next_free` 陣列）也要算進保留區預算，不要讓它自己回頭吃 heap。這是很多人第一版會漏掉的固定成本。

### 配置與釋放：O(1)，沒有「找洞」這一步

初始化時把每個 pool 切成固定格子串成 free list，只在開機跑一次。之後配置就是彈一個頭、釋放就是推回頭，完全沒有搜尋。

```c
static void pool_init(osd_pool_t *p, uint8_t *base, uint16_t slot_size,
                      uint16_t slot_count, uint16_t *links)
{
    p->slot_size  = slot_size;
    p->slot_count = slot_count;
    p->used       = 0;
    p->high_water = 0;
    p->free_head  = 0;
    p->base       = base;
    p->next_free  = links;

    for (uint16_t i = 0; i < slot_count; i++) {
        links[i] = (i + 1u < slot_count) ? (uint16_t)(i + 1u) : OSD_INVALID_SLOT;
    }
}

static void *pool_alloc(uint16_t pool_idx, uint16_t *out_slot)
{
    osd_pool_t *p = &g_pool[pool_idx];

    if (p->free_head == OSD_INVALID_SLOT) {
        g_alloc_fail[pool_idx]++;
        return NULL;
    }

    uint16_t slot = p->free_head;
    p->free_head  = p->next_free[slot];
    p->next_free[slot] = OSD_INVALID_SLOT;
    p->used++;

    if (p->used > p->high_water) {
        p->high_water = p->used;
        if (p->high_water > g_max_used[pool_idx]) {
            g_max_used[pool_idx] = p->high_water;
        }
    }

    *out_slot = slot;
    return &p->base[(uint32_t)slot * p->slot_size];
}

static void pool_free(uint16_t pool_idx, uint16_t slot_idx)
{
    osd_pool_t *p = &g_pool[pool_idx];

    assert(slot_idx < p->slot_count);
    assert(p->used > 0u);

    p->next_free[slot_idx] = p->free_head;
    p->free_head = slot_idx;
    p->used--;
}
```

`assert` 不是防禦性程式設計的終點，而是把「呼叫者保證」寫進程式。量產 build 若把 assert 關掉，至少要留 `used > 0` 的檢查與 log，否則 free list 損毀時只會看到更遠端的地方爆炸。

### 快取：LRU 與引用計數，缺一不可

只有 LRU 沒有引用計數，會在畫面繪製到一半把正在用的字形驅逐掉，出現半個字或方塊；只有引用計數沒有 LRU，快取滿了就永遠配置失敗。FreeType 的 cache sub-system 就是兩者並用：以 most-recently-used 順序 flush 節點，且被 acquire 的節點有引用計數保護，不會被 flush[^1]。

```mermaid
%% 圖：glyph entry 的狀態機與失敗回退
stateDiagram-v2
    [*] --> FREE
    FREE --> LOADING: 配置 slot 成功
    LOADING --> READY: rasterize 完成
    LOADING --> FREE: rasterize 失敗並歸還 slot
    READY --> READY: 命中時 refcnt 加一
    READY --> FREE: refcnt 為零且被 LRU 選中
```

圖 2．glyph entry 生命週期。注意 rasterize 失敗與「快取滿」是兩條不同的回退路徑。

```c
static int lru_evict_one(void)
{
    uint16_t cur = g_lru_tail;

    while (cur != OSD_INVALID_SLOT) {
        glyph_entry_t *e = &g_glyph[cur];
        if (e->state == GLYPH_READY && e->refcnt == 0u) {
            pool_free(e->pool_idx, e->slot_idx);
            e->state    = GLYPH_FREE;
            e->key      = 0u;
            e->slot_idx = OSD_INVALID_SLOT;
            return 0;
        }
        cur = e->lru_prev;
    }
    return -1;
}
```

`glyph_cache_get()` 的流程是：命中就 `refcnt++` 並 `lru_touch()`；未命中先找空的 entry，沒有就驅逐一筆，再配置 slot、rasterize、標記 READY。任何一步失敗都回 NULL，由呼叫端畫方塊字。

```c
static const uint8_t *glyph_cache_get(uint32_t key, uint16_t pool_idx,
                                      uint16_t *out_ref_slot)
{
    for (uint16_t i = 0; i < OSD_GLYPH_ENTRIES; i++) {
        if (g_glyph[i].state == GLYPH_READY && g_glyph[i].key == key) {
            g_glyph[i].refcnt++;
            g_glyph[i].last_use_tick = osd_tick();
            lru_touch(i);
            *out_ref_slot = i;
            return &g_pool[g_glyph[i].pool_idx].base[
                   (uint32_t)g_glyph[i].slot_idx * g_pool[g_glyph[i].pool_idx].slot_size];
        }
    }

    int idx = -1;
    for (uint16_t i = 0; i < OSD_GLYPH_ENTRIES; i++) {
        if (g_glyph[i].state == GLYPH_FREE) { idx = (int)i; break; }
    }
    if (idx < 0 && lru_evict_one() == 0) {
        for (uint16_t i = 0; i < OSD_GLYPH_ENTRIES; i++) {
            if (g_glyph[i].state == GLYPH_FREE) { idx = (int)i; break; }
        }
    }
    if (idx < 0) {
        return NULL;
    }

    uint16_t slot;
    void *dst = pool_alloc(pool_idx, &slot);
    if (dst == NULL) {
        return NULL;
    }

    if (rasterize_glyph(key, dst, g_pool[pool_idx].slot_size) != 0) {
        pool_free(pool_idx, slot);
        return NULL;
    }

    g_glyph[idx] = (glyph_entry_t){
        .key = key, .pool_idx = pool_idx, .slot_idx = slot,
        .refcnt = 1, .state = GLYPH_READY, .last_use_tick = osd_tick()
    };
    lru_push_front((uint16_t)idx);
    *out_ref_slot = (uint16_t)idx;
    return dst;
}
```

`refcnt` 歸零時不要立刻 free，留給 LRU 自然淘汰。這一行決定語言切換會不會 thrash：使用者從英文切到日文再切回英文，如果每次歸零就釋放，下一次進同一語言要全部重算，還會把 free list 切出一堆小洞。

### 單幀字串用 bump arena，不要 free

OSD 每次重繪都要組「輸入源：HDMI 1」這類字串，量小但頻繁。這種生命週期只有一個 frame 的配置，用 bump arena 最乾淨：整塊 buffer 線性往前推，frame 結束一次 reset，完全沒有 free，也就沒有碎片。

```c
static uint16_t g_scratch_off;

static void *scratch_alloc(uint16_t bytes)
{
    bytes = (uint16_t)((bytes + 3u) & ~3u);   /* 4 bytes 對齊 */
    if ((uint32_t)g_scratch_off + bytes > OSD_SCRATCH_BYTES) {
        return NULL;                          /* 超出單幀上限：截斷字串或換行 */
    }
    void *p = &g_scratch[g_scratch_off];
    g_scratch_off = (uint16_t)(g_scratch_off + bytes);
    return p;
}

static void scratch_frame_reset(void)
{
    g_scratch_off = 0;
}
```

超過上限時要截斷字串或換行，不是加大 buffer 了事。buffer 大小要被 OSD 版面與最長字串約束住，否則只是把失敗往後延。

### 不變式與遙測：把「不會碎片」變成可回歸測試

固定 slot 池的另一個好處是可驗證。走一次 free list，確認長度等於 `slot_count - used`、沒有環，就能在 debug build 抓到 double free 或漏歸還。

```c
static bool pool_invariant_ok(void)
{
    for (uint16_t c = 0; c < OSD_POOL_CLASSES; c++) {
        osd_pool_t *p = &g_pool[c];
        if (p->used > p->slot_count) {
            return false;
        }

        uint16_t n = 0, cur = p->free_head;
        while (cur != OSD_INVALID_SLOT && n <= p->slot_count) {
            n++;
            cur = p->next_free[cur];
        }
        if (n != (uint16_t)(p->slot_count - p->used)) {
            return false;
        }
    }
    return true;
}
```

遙測至少要四個：各類別 high-water mark、各類別配置失敗次數、最大請求大小、最大連續 free block。最後一項在固定 slot 池裡是設計常數（slot size 或 0），但還是要量，因為它會抓出「有人偷偷把別的配置塞進這塊 SRAM」這種架構破壞。

表 2．遙測指標與用途（門檻為情境假設）

| 指標 | 用途 | 判讀方式 |
|---|---|---|
| 各類別 high-water | 看容量是否配得太緊 | 常態接近 slot_count 就要調整類別 |
| 配置失敗次數 | 量產 soak 的硬門檻 | 72 小時燒機應為 0 |
| 最大請求大小 | 驗證 slot 假設 | 超過 slot size 代表字型資產盤點漏了 |
| 最大連續 free block | 抓架構破壞 | 應恆等於 slot size 或 0 |

### 語言切換：只投遞請求，不整批釋放

DDC/CI 命令處理或中斷服務常式（ISR）不能配置記憶體，也不能 rasterize。它的工作只有把請求放進佇列；真正的切換由 OSD task 在 vblank 空檔做，而且只切字串表指標，既有 glyph 快取留給 LRU 自然淘汰。

```c
typedef struct {
    uint8_t  op;              /* OSD_REQ_SET_LANGUAGE */
    uint16_t language_id;
} osd_req_t;

static volatile osd_req_t g_req_q[8];
static volatile uint8_t g_req_head, g_req_tail;

static void osd_post_language_change(uint16_t language_id)
{
    uint8_t next = (uint8_t)((g_req_head + 1u) % 8u);
    if (next == g_req_tail) {
        return;               /* 佇列滿：丟棄並計數，維持目前語言 */
    }
    g_req_q[g_req_head].op = 1u;
    g_req_q[g_req_head].language_id = language_id;
    g_req_head = next;
}
```

字串表本身放 flash（`const`），RAM 只放 glyph bitmap 與少量執行期狀態。這樣切語言的成本是「換一個指標＋預載首屏」，不是「free 掉全部再重載全部」。

MCCS 的 OSD Language 對應 VCP code，常見說法為 0xCC，但實際 code 與值定義要跟手上的 MCCS 版本逐條核對（待查證）；ddcutil 的 vcpinfo 對照可當公開參考[^3]。無論 code 是多少，DDC/CI 進來的那條路都只負責投遞，不負責配置。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 32 吋 4K 機種在 PVT 前的長時間燒機出現兩類客訴。第一類是機器連續開機 7～10 天，使用者反覆在英文、繁體中文、簡體中文、日文、韓文之間切換 OSD 語言後，選單開始出現半個字、方塊字，或整頁延遲，重開機才恢復。第二類是產線回報語言切換偶發當機，log 只留一行 `alloc failed`，重現率約 1/300（情境假設數值）。

把 log 拉出來看，失敗當下 OSD heap 的總剩餘位元組還有 3 KB，但最大連續區塊只剩 96 bytes，而下一次要配置的 CJK 24×24 抗鋸齒字形需要 288 bytes。也就是說，不是記憶體不夠，是碎片化讓足夠的總量無法被使用。

往上一層追，根因有五個疊在一起：

1. 字型點陣大小從 32 bytes 到 512 bytes 不等，卻共用同一個可變長度 heap。
2. 快取只做「用完就 free」，沒有 LRU，也沒有引用計數。
3. 語言選單上下移動時，每次預覽都整批 free 掉上一語言的字型，下一次進同一語言又全部重算。
4. DDC/CI 命令處理路徑與 OSD task 同時 alloc／free，free list 在臨界區外被改壞。
5. 沒有任何遙測，現場只能看到一句 `alloc failed`，看不出是總量不足還是碎片。

修正分兩段。第一段先把配置器換成固定 slot 池，外部碎片直接歸零；第二段補 LRU＋refcnt、把語言切換改成「只換字串表指標＋vblank 預載首屏」、DDC/CI 改成只投遞佇列。上線後同一個 72 小時 soak，`g_alloc_fail[*]` 維持 0，high-water 最高到 slot_count 的 6 成多，留給最壞情況的同一畫面多字型混排還有餘裕。

## 新人避坑指南

1. 先量「最大連續區塊」，不要只看總剩餘量。碎片化的現場長得就像本文案例：3 KB free、96 bytes contiguous、請求 288 bytes。只看總量會誤判成「記憶體不夠」，然後加大 heap，問題只會晚幾天發生。
2. slot size 要用實際字型資產決定，不是憑感覺。把所有語系、所有尺寸的最大 glyph 位元組數跑一次統計，取 8 bytes 對齊後向上取整，並用 `static_assert` 把 payload 與 slot size 的關係鎖在編譯期。
3. pool metadata 也要算預算。`next_free` 連結陣列、glyph entry 表、LRU 頭尾指標都會吃 RAM；只看 bitmap 大小會低估。
4. LRU 與引用計數兩件事都要有。只有 LRU 會在繪製中驅逐正在用的字形；只有 refcnt 會在快取滿了之後永遠失敗。
5. 配置器只能有一個擁有者。alloc／free 只給 OSD task 呼叫；DDC/CI、IR、按鍵 ISR 一律投遞佇列。臨界區要短，並且用 assert 檢查 `used > 0` 與 slot 範圍。
6. 配置失敗要 graceful degradation，不要 assert 當機。畫方塊字、截斷字串、記 log（語言、字元碼、類別、請求大小），量產機要能回報而不是變磚。
7. 壓力測試要包含語言掃描。在 5 個語系間隨機切換 10 萬次，同時用 DDC/CI 讀寫亮度與語言 VCP，背景持續開關 OSD，觀察 `pool_invariant_ok()` 與遙測。
8. 量產門檻先寫下來。以本文情境為例：72 小時 soak 的配置失敗次數為 0、high-water 不超過 slot_count 的 80%。門檻要依產品可靠度規範調整，不是抄來的。
9. 不要把 RAM 佈局寫進持久資料。slot 類別配置改變時，NVRAM 裡的 OSD 設定（語言、位置）要做版本 migration，只存語意欄位。
10. OSD 引擎的暫存器位址與 bitmap 對齊要求以 scaler 供應商 NDA 文件為準。本文的 `REG_OSD_*` 是示意位址，不是真實晶片規格。

## 思考題

如果某個語系的 24×24 抗鋸齒字型，實際最大 glyph 是 320 bytes，而表 1 的 slot size 也是 320 bytes，這樣還夠嗎？在不改對外行為的前提下，你會改哪一個參數，還是改配置策略？

<details>
<summary>參考思路</summary>

320 bytes 的 payload 放進 320 bytes 的 slot，帳面上剛好，但沒有留對齊與未來字型改版的餘裕；只要 rasterizer 多寫一個 padding byte 就越界。實務上會把 slot size 往上取到 8 bytes 對齊後的下一階（例如 328 或 336），並用 `static_assert` 鎖住；若 slot 數因此不夠，優先調整該類別的 slot 數，而不是回頭改成可變長度配置，因為那等於把外部碎片重新放回來。
</details>

## 常見問題

### 固定 slot 會不會很浪費記憶體？

浪費有上限，而且算得出來。表 1 最差的是類別 0 的 33.3%，其他類別都在 20% 以下；用一點可計算的內部碎片，換掉無法計算上界的外部碎片，對長期開機的 OSD 是划算的。真正要避免的是「所有字型都塞進同一個大 slot」，那會讓小字型浪費掉數倍空間。

### 快取滿了，應該加大 pool 還是調整 LRU？

先看遙測。如果 high-water 長期貼近 slot_count，代表容量真的不夠；如果 high-water 還低但配置失敗，個人經驗推論是 LRU 找不到 `refcnt == 0` 的節點，問題在繪製流程持有引用太久，或在同一畫面塞進太多不同字型。加大 pool 只能掩蓋後者。

### 為什麼語言切換不能整批 free 再重載？

因為那會製造大量 alloc／free 風暴，把 free list 切碎，也讓下一次進同一語言要全部重算。正確做法是保留快取，只切字串表指標，讓 LRU 自然淘汰，並在 vblank 前預載首屏。

### 這套做法可以直接套在 FreeRTOS 的 heap_4 上嗎？

不建議把 OSD 字型放進通用 heap。FreeRTOS 的 heap 管理文件這次只取得頁面標題、內文未取得，相關碎片行為的敘述待查證[^4]；但就算某個 heap 實作夠好，OSD 這種尺寸類別固定的場景，固定 slot 池還是更容易證明與回歸測試。

## 參考資料

[^1]: FreeType Project，〈FreeType 2 API Reference — Cache Sub-System〉，官方文件，https://freetype.org/freetype2/docs/reference/ft2-cache_subsystem.html ，查閱日期 2026-12-11。

[^2]: Linux Kernel Documentation，〈Memory Allocation Guide〉（kernel 7.4.0-rc6），官方文件，https://docs.kernel.org/core-api/memory-allocation.html ，查閱日期 2026-12-11。

[^3]: ddcutil，〈vcpinfo output〉，公開文件，https://www.ddcutil.com/vcpinfo_output/ ，查閱日期 2026-12-11。

[^4]: FreeRTOS，〈FreeRTOS heap memory management〉，官方文件，https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management ，查閱日期 2026-12-11（內文未取得，相關數值待查證）。

[^5]: M. Masmano、I. Ripoll、A. Crespo、J. Real，〈TLSF: a New Dynamic Memory Allocator for Real-Time Systems〉，ECRTS 2004；官方說明頁 https://www.gii.upv.es/tlsf/ ，查閱日期 2026-12-11（頁面連線失敗，細節待查證）。
