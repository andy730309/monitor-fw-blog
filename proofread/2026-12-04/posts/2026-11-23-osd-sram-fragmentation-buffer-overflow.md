---
title: "選單用久變亂碼、按鍵沒反應？OSD 的 SRAM 碎片化與字串溢位"
date: 2026-11-23
tags: [OSD, SRAM, 記憶體碎片化, FreeRTOS, DDC-CI, MCCS]
level: advanced
prerequisites: ["OSD menu table-driven 架構與資源壓縮", "FreeRTOS 記憶體管理基礎", "DDC/CI 與 MCCS VCP code 入門"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-23
---

## 前置知識

先想像一個停車場。總共有五十個空位，聽起來很夠，但每個空位都被一台小車佔掉一半，只剩零碎空間。今天來了一台遊覽車，它要的是一塊完整的連續車位，結果一台都停不進去。停車場管理員看著報表說「明明還有很多空位」，但遊覽車就是進不來。

OSD 的記憶體問題，多數時候長這樣。選單每次展開子選單，就向 heap 要一塊 buffer 放解壓後的字型或圖示，離開時還回去。反覆要不同大小的區塊，heap 被切成一堆不連續的小洞。總空閒位元組還夠，但找不到一塊夠大的連續空間，配置就失敗。這叫碎片化（fragmentation）。

OSD 還有一條會跟它搶設定的路徑：DDC/CI（Display Data Channel Command Interface，主機透過 I2C 讀寫顯示器設定的通道）。後面會看到按鍵與 DDC/CI 同時改值時，如果沒有互斥會發生什麼事。

先把幾個名詞釘住，後面才不會混在一起。

表 1．本文會用到的記憶體名詞

| 名詞 | 意思 | 類比 |
| --- | --- | --- |
| 碎片化（fragmentation） | 空閒記憶體被切成不連續小塊，總量夠但無法滿足較大的連續配置 | 停車場只剩零散空位 |
| heap metadata | 配置器在每塊記憶體旁留下的管理欄位，記錄大小與使用狀態 | 每個車位的編號牌與感應器 |
| 固定大小 block pool | 開機就切好固定數量、固定大小的區塊，配置只是把「使用中」旗標設起來 | 一整排同尺寸置物櫃 |
| guard byte（canary） | 在 buffer 尾端放一個已知值，定期檢查有沒有被改寫 | 在牆角放一張紙，看有沒有被風吹走 |

OSD 會用到的記憶體大致分三塊。第一塊是 flash 或 code 區，放選單節點表、字串表、壓縮過的字型與圖示，這塊在開機後就是唯讀。第二塊是 SRAM，放解壓後的字型 tile、OSD 引擎的合成 buffer，這塊是碎片化的主戰場。第三塊是 NVRAM，放使用者設定值，例如亮度、語言、輸入源。三塊各有各的限制，實際大小與配置方式屬於 scaler 原廠 NDA 文件，本文不宣稱任何真實晶片的數字。

## 技術核心

一句話定義：OSD 的記憶體問題，多數不是「RAM 不夠」，而是「配置策略讓 RAM 用不到」。

下面把常見的失敗模式拆成四條根因，整理自本回合的研究筆記[^5]，再逐條對照公開文件。

### 1. 先看全貌：一條字串從事件到螢幕

圖 1．OSD 字串從事件到輸出的記憶體路徑

```mermaid
%% 圖：OSD 字串從事件到輸出的記憶體路徑
flowchart LR
    A["按鍵或 DDC/CI 事件"] --> B["OSD 狀態機決定節點"]
    B --> C["用 string_id 查字串表（flash）"]
    C --> D["字型子集解壓到暫存 buffer"]
    D --> E["OSD 引擎合成"]
    E --> F["vblank 輸出"]
    D -.-> G["buffer 從哪裡來"]
    G --> H["固定大小 block pool"]
    G -.-> I["heap 的 malloc/free（碎片風險）"]
```

這條路徑裡，真正會出事的是「buffer 從哪裡來」與「buffer 什麼時候還」。按鍵與 DDC/CI 兩條路徑都可能同時踩進來，選單狀態機負責決定要顯示哪個節點，字串表只負責提供 ID 對應的文字，字型解壓需要一塊暫存區，OSD 引擎再把結果疊到畫面上。

### 2. 根因一：malloc/free 把 heap 切碎

FreeRTOS 官方文件把幾種 heap 實作的行為講得很清楚，先看表。

表 2．FreeRTOS heap 實作的行為差異（已查證出處見註腳）

| 實作 | 可否釋放 | 是否合併相鄰空閒區塊 | 碎片風險 | 常見用途 |
| --- | --- | --- | --- | --- |
| heap_1 | 不可 | 不適用 | 無（根本不能還） | 開機後只配置、不釋放的系統 |
| heap_2 | 可 | 不合併 | 高 | 舊專案，不建議新設計使用 |
| heap_3 | 可 | 由標準 C 的 malloc/free 決定 | 依工具鏈實作 | 需要標準 C 行為時 |
| heap_4 | 可 | 會合併 | 較低 | 多數需要動態配置的專案 |
| heap_5 | 可 | 會合併，且可跨多個 RAM 區域 | 較低 | 記憶體分散在不同區域 |

`heap_1` 不允許釋放，所以不會有碎片；`heap_2` 允許釋放但不會合併相鄰空閒區塊，碎片會累積；`heap_4` 會合併相鄰空閒區塊來避免碎片；`heap_5` 更進一步支援多個不連續的 RAM 區域[^1][^2]。很多 OSD 的悲劇就是用了 `heap_2` 或自己包一層 `malloc`，然後以為「有 free 就沒問題」。

標準 C 的 `malloc`／`free` 在嵌入式系統還有四個現實問題：不一定可用、佔用 code space、不是 thread safe、執行時間不具決定性。這也是 FreeRTOS 另外提供 `pvPortMalloc`／`vPortFree` 的原因[^2]。你如果只看「總空閒位元組」，很容易得到錯誤的安全感；真正該看的是「最大的一塊連續空閒區塊還有多大」。`xPortGetFreeHeapSize()` 回傳的是剩餘 heap 空間總量，不是最大連續區塊[^2]，這兩個數字在碎片化之後會分道揚鑣。

配置失敗的處理方式也是根因。`pvPortMalloc` 回傳 `NULL` 之後，如果渲染路徑沒有檢查就直接解參考，畫面就是亂碼或直接當機。OSD 這種「使用者一按就要立刻有反應」的路徑，最不該把正確性賭在配置成功上。

### 3. 根因二：字串 buffer 沒有邊界檢查

table-driven 的選單節點通常用固定長度 buffer 存翻譯後的字串。英文的「Brightness」放得下，德文的「Helligkeit」、俄文的「Яркость」不一定；CJK（中日韓）又牽涉字型子集與多位元組編碼。只要有一處用 `strcpy` 或 `sprintf` 而沒有長度檢查，寫超過 buffer 就會踩到相鄰的 menu table，或是 heap 的管理欄位。

這種 bug 最惡毒的地方是延遲發作。你今天改的是語言字串，明天壞的是選單項目順序，後天變成 heap 結構損毀。因為被踩到的不是自己的資料，而是隔壁鄰居的門牌。

修正方向很單純：所有字串複製都走同一個有邊界檢查的包裝，超長就拒絕並記 log，不要默默截斷後繼續用。

```c
/* 示意實作：snprintf 的邊界語意屬 C 標準；guard 位置與檢查方式為說明用 */
bool osd_str_copy(char *dst, size_t dst_sz, const char *src)
{
    if (dst == NULL || src == NULL || dst_sz < 2u) {
        return false;
    }

    int n = snprintf(dst, dst_sz, "%s", src);
    if (n < 0 || (size_t)n >= dst_sz) {
        return false;   /* 翻譯字串超過 buffer：記 log 並拒絕，不要硬塞 */
    }
    return true;
}
```

`snprintf` 會告訴你「原本想寫多長」，回傳值大於等於 `dst_sz` 就代表被截斷。把這個檢查放在共用函式裡，比在每個選單節點前面複製貼上可靠。至於字串儲存空間必須保留 null 字元這件事，SEI CERT C 的 STR31-C 有專門條文，本次抓取未取得內文，列為待查證[^4]。

### 4. 修正一：選單結構放 flash，字串用 ID

最有效的優化往往不是「把配置寫得更聰明」，而是「根本不要配置」。選單節點表、字串表、圖示索引都宣告成 `static const`，編譯器會把它們放進唯讀區，開機後不佔 SRAM，也不參與 heap 配置。

```c
/* 示意：節點與 Macro 皆為說明用，不是任何真實 scaler 的規格 */
typedef struct {
    uint16_t string_id;   /* 指向字串表的 ID，不是 SRAM 指標 */
    uint8_t  type;        /* SUBMENU / SLIDER / TOGGLE / ACTION */
    uint8_t  value_ref;   /* 指向設定陣列的索引 */
} osd_node_t;

static const osd_node_t osd_menu[] = {
    { STR_BRIGHTNESS, OSD_TYPE_SLIDER, VCP_BRIGHTNESS },
    { STR_LANGUAGE,   OSD_TYPE_LIST,   VCP_OSD_LANGUAGE },
    /* ... */
};
```

為什麼用 ID 或 offset，而不是直接存指標？因為指標是絕對位址，SRAM 重定位、雙 bank 切換、或把同一份選單表拿給不同 SKU 使用時，指標就可能失效。ID 只是一個索引，實際位址由字串表在編譯期決定，穩定得多。

### 5. 修正二：固定大小 block pool

如果 OSD 真的需要暫時 buffer，例如解壓字型或組字串，就用固定大小的 block pool。開機時靜態切好 N 塊，配置時掃旗標，歸還時清旗標。沒有合併問題，沒有碎片，配置時間固定。

```c
/* 示意地址與數值，非實際晶片規格：block 大小須依最長字串與字型 tile 實測決定 */
#define OSD_POOL_BLOCKS  8u
#define OSD_POOL_BLK_SZ  64u   /* 示意值，須 ≥ 最長字串 + null + guard */

static uint8_t osd_pool[OSD_POOL_BLOCKS][OSD_POOL_BLK_SZ];
static uint8_t osd_pool_used[OSD_POOL_BLOCKS];

void *osd_pool_alloc(void)
{
    for (uint8_t i = 0; i < OSD_POOL_BLOCKS; i++) {
        if (!osd_pool_used[i]) {
            osd_pool_used[i] = 1u;
            return osd_pool[i];
        }
    }
    return NULL;   /* 池滿：明確失敗，不要退回 malloc 造成碎片 */
}

void osd_pool_free(void *p)
{
    /* 示意：實務上要做指標範圍檢查，避免誤釋放非 pool 記憶體 */
    uint8_t *q = (uint8_t *)p;
    if (q >= osd_pool[0] && q < osd_pool[0] + sizeof(osd_pool)) {
        uint8_t i = (uint8_t)((q - osd_pool[0]) / OSD_POOL_BLK_SZ);
        osd_pool_used[i] = 0u;
    }
}
```

池滿的時候要讓上層知道，而不是偷偷改用 `malloc`。上層可以選擇延後解壓、關閉預覽、或顯示比較單純的畫面，這些都是可控的降級；偷偷 `malloc` 只是把問題丟回碎片化的迴圈。

`OSD_POOL_BLOCKS`、`OSD_POOL_BLK_SZ` 這些數值不是規格，是示意。真正要開多少塊、一塊多大，得看你的字串表最長值、字型 tile 尺寸、以及同時最多有幾層選單需要暫存，這些要在實際平台上量。

### 6. 修正三：DDC/CI 與按鍵共用一把鎖

host 透過 MCCS（Monitor Control Command Set，顯示器控制命令集）定義的 VCP code（Virtual Control Panel code，虛擬控制面板碼）改亮度，使用者同時按 OSD 改同一個值，兩邊都寫同一個 `value_ref`，沒有互斥就會出現「OSD 顯示 50，實際暫存值 40」這種鬼故事。修正方式是把兩條路徑收斂到同一把鎖，改完再依規定通知 host。

圖 2．DDC/CI 與 OSD 按鍵同時改值的互斥順序

```mermaid
%% 圖：DDC/CI 與 OSD 按鍵同時改值的互斥順序
sequenceDiagram
    participant H as Host DDC/CI
    participant F as Monitor FW
    participant U as OSD 按鍵路徑
    H->>F: Set VCP 0x10（亮度）
    F->>F: osd_value_lock()
    U->>F: 按鍵改同一個值
    F-->>U: 等鎖或重試
    F->>F: 寫入設定陣列
    F->>F: 設 VCP 0x02 狀態
    F->>F: osd_value_unlock()
    F-->>H: 回 Get VCP Reply
    Note over F,H: 通知封包時序與格式需對照 MCCS 原文（待查證）
```

跟 OSD 同步有關的 VCP code，先整理成表。

表 3．OSD 與改值同步相關的 VCP code（定義已查證，見註腳）

| VCP code | 名稱 | 本文相關用途 |
| --- | --- | --- |
| 0x02 | New control value | 使用者改了一個或多個控制值並已儲存，通知 host 重讀 |
| 0xC9 | Display firmware level | 顯示器韌體版本 |
| 0xCA | OSD/Button Control | OSD 或按鍵控制狀態 |
| 0xCC | OSD Language | OSD 語言設定 |
| 0xDF | VCP Version | 支援的 MCCS 版本 |

這幾個碼的定義可以在 ddcutil 的 `vcpinfo` 範例輸出查到[^3]。要注意的是，本文只引用「碼叫什麼、語意是什麼」，至於 VCP 0x02 的通知時序、DDC/CI 封包格式與 timeout，屬於 MCCS 規格原文的範圍，本地規格庫是否有副本仍待查，本文標待查證。

```c
/* 已查證：0x02 = New control value（一或多個控制值已儲存）；
   示意：osd_value_lock()/unlock() 與設定寫入函式為說明用 */
static volatile uint8_t vcp_new_control_value;

void osd_apply_value(uint8_t vcp_code, uint16_t value)
{
    osd_value_lock();                 /* 遮罩 DDC/CI 與按鍵兩條路徑 */
    set_setting(vcp_code, value);     /* 寫入設定陣列 */
    vcp_new_control_value = 0x02u;    /* 通知 host：值已變更並儲存 */
    osd_value_unlock();
    /* 實際送出 DDC/CI 通知的時序屬示意，需對照 MCCS 規格原文 */
}
```

### 7. 修正四：debounce 寫入不要留 pool 指標

設定保存用 dirty flag 加 debounce 是對的，可以降低 flash 磨耗。但如果 debounce 期間只記了一個指向 pool block 的指標，而那個 block 已經被下一個選單畫面回收重用，時間到寫進 NVRAM 的就是被踩過的資料。等於把錯誤值固化，重開機也救不回來。

做法是把「值的所有權」在改值當下就複製進設定結構，不要讓 NVRAM 寫入路徑持有暫存 buffer 的指標。

```c
/* 示意：設定結構與 CRC 欄位為說明用，實際格式依平台 NVRAM 設計 */
typedef struct {
    uint16_t value;
    uint8_t  dirty;
    uint32_t crc;
} setting_t;

static setting_t settings[SETTING_COUNT];

void settings_mark_dirty(uint8_t idx, uint16_t v)
{
    settings[idx].value = v;   /* 值立刻複製，不保留外部 buffer 指標 */
    settings[idx].dirty = 1u;
}
```

commit 時再算 CRC、寫入、回讀驗證。這樣就算 pool block 早就被別人用走，也不影響要保存的值。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某個不具名的 scaler 平台在 DVT 階段跑 OSD 壓力測試。測試腳本反覆進出選單、切換多語系（含 CJK 字型子集）、同時用 DDC/CI 與實體按鍵改亮度。連續操作數千次之後，出現三種怪象：選單文字變成亂碼、按鍵偶爾沒反應、OSD 關閉後畫面上留一塊殘影。

第一時間的判斷很容易歪掉，因為三個症狀看起來像三個 bug。量測之後才發現是同一條記憶體所有權鏈。UART log 裡看到 `pvPortMalloc` 回傳 `NULL`，但 `xPortGetFreeHeapSize()` 顯示還有空閒；把 pool 的最大 block 大小印出來，才發現最大連續區塊已經小於一個 block。另一個 log 顯示某個字串 buffer 尾端的 guard byte 被改掉，代表有翻譯字串寫超過長度，踩到隔壁的資料。

把時間軸排出來就清楚了。字串超長先踩壞 heap metadata，配置器之後回傳了重疊的區塊，兩個選單項目共用同一塊記憶體，於是亂碼。配置失敗沒有被檢查，按鍵事件處理路徑拿到無效指標後提早返回，使用者感覺按鍵沒反應。OSD 關閉時 buffer 已還給 pool，但 mixer 還在做最後一次合成，讀到已被下一個畫面改寫的內容，於是留下殘影。重開機把 heap 清乾淨，三個症狀同時消失，這也是客訴最難抓的地方：客戶只會說「用一陣子選單就壞掉，重開機又好」。

修正分四步。選單結構與字串表改成 `static const`，不再對結構本身做動態配置；暫存 buffer 改走固定大小 block pool，池滿明確失敗並記 log；所有字串複製走邊界檢查包裝，超長拒絕；DDC/CI 與按鍵改值共用一把鎖，改完設 VCP 0x02 狀態。驗證時把「最大連續空閒區塊」加入監控，跑數千次循環、多語系切換、DDC/CI 並發改值，再加上隨機斷電，確認 NVRAM 裡的值沒有被半寫入的資料污染。

量產的現實是：這種 bug 在產線短測幾乎抓不到，一定要排進可靠性或老化測試。短測只證明「現在會亮」，不證明「用久了不會壞」。

## 新人避坑指南

1. 選單節點表、字串表、圖示索引都宣告 `static const`。開機後不要對選單結構本身做動態配置，這是 CP 值最高的一步。
2. 字串用 ID 或 offset 定址，不要在 SRAM 裡存指向字串的指標。指標會隨重定位與 bank 切換失效，ID 不會。
3. 需要暫時 buffer 就用固定大小 block pool。池滿就回傳失敗、記 log、讓上層降級，不要偷偷退回 `malloc`。
4. 如果平台非用 heap 不可，優先選會合併相鄰空閒區塊的實作，概念上就是 FreeRTOS 的 `heap_4`；避開不合併的 `heap_2`。
5. 建立語系字串長度表，德文、俄文、CJK 逐語系量最長值。不要用英文長度當所有語系的上限。
6. 每個 buffer 加 guard byte，定期掃描。溢出第一時間抓到，不要等它踩到 heap metadata 才追。
7. DDC/CI 與 OSD 改值走同一條互斥路徑，改完依 VCP 0x02 的語意通知 host。VCP 0xCA、0xCC 的狀態也要一起對。
8. 壓力測試要看「最大連續空閒區塊」，不是只看總空閒量。這兩個數字在碎片化之後會差很多。
9. 量產風險要寫進測試計畫：碎片化是「用一陣子才壞」，短測抓不到，排入可靠性與老化測試。

## 思考題

**問題**：`xPortGetFreeHeapSize()` 只能告訴你還剩多少 heap，不能告訴你最大的一塊連續區塊有多大。如果平台沒有現成的「最大連續區塊」API，你要怎麼在不大改配置器的前提下，做一個夠用的監控？

<details>
<summary>提示方向</summary>
可以從配置器的 free list 結構下手，或用「刻意配置」的方式探測：在測試模式下嘗試配置不同大小的區塊，記錄最大的成功值，配置完立刻歸還。這不是完美的量測，會干擾 heap 狀態，所以只適合在壓力測試或工廠模式跑，不適合放在正常使用者路徑。另一個方向是靜態分析：把所有配置大小列出來，人工檢查最大需求是否遠小於 pool 能提供的最大連續區塊。
</details>

## 常見問題

### Q1：直接把 heap 加大不就好了？
加大只是把問題延後。碎片化還在，配置失敗還是會發生，而且 SRAM 不是免費的。真正該做的是降低動態配置需求，把選單結構與字串表搬到 flash，暫存區改用固定 pool。

### Q2：固定 block pool 池滿怎麼辦？
明確失敗，讓上層決定怎麼降級。例如延後字型解壓、先顯示純文字、關閉選單預覽，或縮短同時開啟的層數。最糟的處理是池滿後偷偷 `malloc`，那等於把碎片化迴圈重新啟動。

### Q3：為什麼 table-driven 的節點一定要 `static const`？
因為它本來就不該變。放 flash 不佔 SRAM，開機不配置，也不參與 heap。用 ID 或 offset 定址也避開重定位問題。唯一會變的是使用者設定值，那應該放獨立的設定陣列與 NVRAM，而不是跟選單結構綁在一起。

### Q4：只送 VCP 0x02 就夠了嗎？
不夠。VCP 0x02 的語意是「一個或多個控制值已改變並儲存」，用來通知 host 重讀；但 OSD 本身的狀態、語言、按鍵控制還牽涉 0xCA、0xCC 等碼。實作時要把「哪些值變了、何時變、有沒有存」這三件事分清楚，通知時序則要對照 MCCS 原文，本文沒有引用原文頁碼，標待查證。

### Q5：這種 bug 要怎麼在實驗室重現？
把「進出選單次數」、「語系切換次數」、「DDC/CI 與按鍵並發」三個變因拆開，逐一加壓，同時記錄最大連續空閒區塊與 guard byte 狀態。重開機會清掉 heap，所以測試腳本要能在不清機的前提下連續跑數千次，才抓得到。

## 參考資料

[^1]: FreeRTOS 官方文件，〈Static Vs Dynamic Memory Allocation〉（Updated Nov 2026）：靜態配置在 link time 決定最大 RAM footprint、不需處理配置失敗；動態配置可重複使用記憶體但需選 heap 實作；`heap_1.c` 決定性且無碎片、`heap_4.c` 合併相鄰空閒區塊避免碎片、`heap_5.c` 跨多個 RAM 區域。https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/03-Static-vs-Dynamic-memory-allocation

[^2]: FreeRTOS 官方文件，〈FreeRTOS heap memory management〉：標準 C `malloc`／`free` 在嵌入式系統的四個缺點（不一定可用、耗 code space、非 thread safe、非決定性）；`heap_1` 不釋放、`heap_2` 釋放但不合併相鄰空閒區塊、`heap_3` 包 `malloc`／`free`、`heap_4` 合併避免碎片、`heap_5` 跨多區域；`xPortGetFreeHeapSize()` 回傳剩餘 heap 空間。https://docs.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management

[^3]: ddcutil 官方文件，〈ddcutil vcpinfo example〉：MCCS VCP code 定義，0x02 New control value（「一或多個新控制值已儲存」）、0xC9 Display firmware level、0xCA OSD/Button Control、0xCC OSD Language、0xDF VCP Version；MCCS versions 2.0／2.1／3.0／2.2。https://www.ddcutil.com/vcpinfo_output/

[^4]: SEI CERT C，STR31-C（Guarantee that storage for strings has space for the null character）。本次抓取失敗（transport error），未取得內文，僅列為待查證目標，不作為已查證來源。https://wiki.sei.cmu.edu/confluence/display/c/STR31-C.+Guarantee+that+storage+for+strings+has+space+for+the+null+character

[^5]: 研究筆記：notes/2026-11-23-thB-osd-sram-fragmentation-buffer-overflow.md（本文技術核心與情境推演來源）。

> **待查證項目**：
> - MCCS 規格（VESA Monitor Control Command Set）對 VCP 0x02 通知時序、DDC/CI 封包格式與 timeout 的原文規定；本地規格庫是否有副本待查。
> - 各 scaler 平台實際 SRAM 大小、OSD 引擎 buffer 限制、暫存器配置屬 NDA，需對照手上原廠 SDK 與 datasheet。
> - `OSD_POOL_BLOCKS`、`OSD_POOL_BLK_SZ` 的具體數值需依實際語系字串表與字型子集量測後決定，本文標示為示意值。
