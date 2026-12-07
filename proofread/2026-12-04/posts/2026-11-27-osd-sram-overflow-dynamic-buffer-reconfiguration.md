---
title: "OSD 選單用久變亂碼、按鍵沒反應？SRAM 記憶體溢出與動態緩衝區快速回退一次講清"
date: 2026-11-27
tags: [OSD, SRAM, 記憶體溢出, guard byte, DDC/CI, VCP 0x02]
level: advanced
prerequisites: ["Scaler FW 架構（MCU core、ISR、task loop/RTOS）通論", "OSD menu table-driven 架構與資源壓縮"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-27
---

## 前置知識

顯示器的 OSD（On-Screen Display，螢幕顯示選單）選單表與字串表原本儲存在 flash，執行期才複製到 scaler 內部 SRAM 工作區當緩衝區。你可以把 SRAM 想像成廚房檯面：flash 是冰箱，選單資料是食材，FW 廚師每次開選單就把食材搬到檯面上擺盤。如果檯面太小、食材不斷堆疊又不清理，很快就擺不下，連旁邊的爐具（相鄰變數）與電源開關（堆疊指標）都被推翻，整機就當機重開。

本篇假設你已讀過「Scaler FW 架構（MCU core、ISR、task loop/RTOS）通論」與「OSD menu table-driven 架構與資源壓縮」，知道 ISR 只做記錄與通知、渲染交給 task，以及選單表應放 flash 不佔 SRAM。這篇要講的是：即使選單表已在 flash，執行期 SRAM 工作區仍可能因 malloc 碎片化、無邊界檢查、DDC/CI 與按鍵並發寫入而溢出，以及如何加 guard byte、固定 block pool 與 80% 水位快速回退來防護。

## 技術核心

OSD SRAM 記憶體溢出偵測與動態緩衝區重新配置，是指 FW 在執行期監控 OSD 工作 SRAM 的使用量，當使用率超過臨界水位（建議 80%，實務值需依 panel 解析度與字型大小實測標定，待查證）時，拒絕新配置並執行快速回退：釋放非鎖定 block、退回根選單，避免越界寫入覆寫相鄰變數或堆疊導致看門狗重開機。

%% 圖：OSD SRAM block 分配與快速回退流程
```mermaid
flowchart TD
    A[OSD 選單/字串寫入請求] --> B{used_size 超過 80% 水位？}
    B -- 是 --> C[拒絕新配置，osd_overflow_events++]
    C --> D[osd_emergency_reclaim() 釋放非鎖定 block]
    D --> E[OSD 狀態機退回根選單]
    B -- 否 --> F[block pool 找 free block]
    F -- 無可用 --> G[回傳 NULL，呼叫者降級]
    F -- 有可用 --> H[寫入前檢查 guard 與 offset+len 邊界]
    H -- 違規 --> I[拒絕寫入，記錄 overflow]
    H -- 通過 --> J[寫入 data，更新 used_size 與 peak_used]
```

圖 1．OSD SRAM block 分配與快速回退流程（示意，非實際晶片規格）

表 1．OSD SRAM 工作區示意位址表（示意地址，非實際晶片規格，實際專案請對照 NDA datasheet）

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| 0x20000000 | 4 位元組 | magic | OSD SRAM header 魔數，"OSDR" | 0x4F534452 |
| 0x20000004 | 4 位元組 | total_size | OSD 工作 SRAM 總大小 | 0x4000（16 KB） |
| 0x20000008 | 4 位元組 | used_size | 已使用位元組數 | 待查證 |
| 0x2000000C | 4 位元組 | free_blocks | 可用 block 數 | 64 |
| 0x20000010 | 4 位元組 | peak_used | 峰值使用量 | 待查證 |
| 0x20000014 | 4 位元組 | guard | header guard bytes，0xDE 填充 | 0xDEDEDEDE |

以上位址皆為示意，非出自公開 datasheet，實際專案請對照手上的 scaler NDA 文件[^1]。DDC/CI I2C 位址 0x37 與 VCP 0x02（輸入源）已查證自 ddcutil 與 MCCS 公開定義[^2][^3]。（待查證）

### 根因分析：為什麼 SRAM 會溢出

1. 執行期 malloc 碎片化：選單表、字串表、圖標資料在 SRAM 用 malloc/free 動態配置，長期運行後產生外部碎片，連續大區塊配置失敗。
2. 無邊界檢查（guard bytes）：緩衝區寫入沒有上界檢查，字串長度超過預分配大小時直接越界，覆寫相鄰變數或堆疊。
3. DDC/CI 與按鍵並發競態：DDC/CI VCP 0x02（輸入源）與本機 joystick/IR 同時改寫 OSD 選單狀態，兩路寫入同一個 SRAM 緩衝區，沒有鎖保護，造成資料毀損[^2]。（待查證）
4. 無快速回退：緩衝區使用率超過臨界值時，FW 沒有降級或清除機制，繼續嘗試配置直到耗盡 SRAM 並觸發硬體例外（bus error / memory protection fault），看門狗隨後重開機。

### 修正：固定 block pool 與 guard byte

用固定 block pool 取代執行期 malloc/free，杜絕碎片化。每個 block 尾端加 guard bytes（0xDE），寫入前驗證 guard 完整性，寫入後再次檢查，偵測越界寫入[^4]。以下為示意程式碼，暫存器地址與 Macro 名稱非出自公開 datasheet，均標註 `/* 示意地址，非實際晶片規格 */`；DDC/CI 部分（VCP 0x02、I2C 位址 0x37）已查證自 ddcutil 文件與 MCCS 公開定義（待查證），其餘 scaler 專屬暫存器為示意。

```c
/* OSD SRAM 記憶體溢出偵測與動態緩衝區重新配置
 * 示意程式碼，非實際 scaler SDK。暫存器地址與 Macro 均為示意，
 * 非出自公開 datasheet，實際專案請對照手上的 NDA 文件。
 */

/* 示意地址，非實際晶片規格 */
#define OSD_SRAM_BASE        0x20000000
#define OSD_SRAM_SIZE        0x00004000      /* 16 KB OSD 工作 SRAM */
#define OSD_SRAM_WATERMARK   (OSD_SRAM_SIZE * 80 / 100)  /* 80% 臨界水位，實務值待查證 */
#define OSD_GUARD_BYTE       0xDE
#define OSD_GUARD_SIZE       4

typedef struct {
    uint32_t magic;          /* 0x4F534452 "OSDR" */
    uint32_t total_size;
    uint32_t used_size;
    uint32_t free_blocks;
    uint32_t peak_used;
    uint8_t  guard[OSD_GUARD_SIZE];
} osd_sram_header_t;

/* 固定 block pool，避免執行期 malloc 碎片化 */
#define OSD_BLOCK_COUNT      64
#define OSD_BLOCK_SIZE       128

typedef struct {
    uint8_t  data[OSD_BLOCK_SIZE - OSD_GUARD_SIZE];
    uint8_t  guard[OSD_GUARD_SIZE];
    uint32_t magic;
    uint16_t owner_id;       /* 0 = free, 1 = menu table, 2 = string table, ... */
    uint16_t ref_count;
} osd_block_t;
```

配置時先檢查臨界水位，超過 80% 即拒絕新配置並回傳 NULL，不阻塞呼叫者；寫入前檢查 offset + len 不得超過 data 區大小，並驗證 guard 未被破壞：

```c
osd_block_t *osd_block_alloc(uint16_t owner_id)
{
    if (osd_hdr->used_size > OSD_SRAM_WATERMARK) {
        osd_overflow_events++;
        return NULL;
    }
    for (int i = 0; i < OSD_BLOCK_COUNT; i++) {
        if (osd_pool[i].owner_id == 0) {
            osd_pool[i].owner_id = owner_id;
            osd_pool[i].ref_count = 1;
            osd_hdr->used_size += OSD_BLOCK_SIZE;
            osd_hdr->free_blocks--;
            return &osd_pool[i];
        }
    }
    return NULL;
}

int osd_block_write(osd_block_t *blk, uint32_t offset, const uint8_t *src, uint32_t len)
{
    if (offset + len > OSD_BLOCK_SIZE - OSD_GUARD_SIZE)
        return -2; /* 越界，拒絕寫入 */
    for (int i = 0; i < OSD_GUARD_SIZE; i++) {
        if (blk->guard[i] != OSD_GUARD_BYTE)
            return -3; /* guard 被破壞，前一次寫入已越界 */
    }
    memcpy(blk->data + offset, src, len);
    return 0;
}
```

### 臨界水位與快速回退

週期性監控（osd_sram_monitor）檢查所有 block guard 與 SRAM 使用率。當 used_size 超過 OSD_SRAM_WATERMARK（80% 示意值，待查證）時，呼叫 osd_emergency_reclaim()：釋放所有非鎖定 block（owner_id != 0 且 != 0xFFFF，0xFFFF 為鎖定、當前顯示選單不釋放），並通知 OSD 狀態機退回根選單，避免顯示毀損畫面給使用者。

```c
void osd_emergency_reclaim(void)
{
    for (int i = 0; i < OSD_BLOCK_COUNT; i++) {
        if (osd_pool[i].owner_id != 0 && osd_pool[i].owner_id != 0xFFFF) {
            osd_pool[i].owner_id = 0;
            osd_pool[i].ref_count = 0;
            osd_hdr->used_size -= OSD_BLOCK_SIZE;
            osd_hdr->free_blocks++;
        }
    }
    osd_state_return_to_root();
}
```

### DDC/CI 與按鍵共用 OSD 鎖（示意）

DDC/CI VCP 0x02（輸入源）與本機 joystick/IR 可能同時改寫 OSD 選單狀態，兩路必須串行化（待查證）。以下為示意 scaler 專屬 mutex 暫存器（示意地址，非實際晶片規格）：

```c
#define OSD_LOCK_REG   0x40001000  /* 示意地址，非實際晶片規格 */

void osd_lock(void)
{
    while (*(volatile uint32_t *)OSD_LOCK_REG & 0x1)
        ; /* 自旋，實務上應加 timeout */
    *(volatile uint32_t *)OSD_LOCK_REG = 0x1;
}

void osd_unlock(void)
{
    *(volatile uint32_t *)OSD_LOCK_REG = 0x0;
}
```

> **注意**：OSD_LOCK_REG 與 SRAM 位址皆為示意，非實際 RTD/Novatek/MStar 規格；實際專案請對照 scaler SDK 與 NDA datasheet。DDC/CI I2C 位址 0x37、VCP 0x02 輸入源已查證自 ddcutil 與 MCCS 公開定義[^2][^3]。（待查證）

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某機種在 DVT 階段發生間歇性 OSD 卡頓與黑塊，嚴重時整機重開機。客訴描述為「開啟 OSD 選單後畫面凍結，幾秒後恢復，偶爾直接黑畫面重開」。FW 端 UART log 顯示 OSD task 在寫入選單字串時觸發硬體例外（bus error / memory protection fault），隨後看門狗重啟。

根因指向 OSD SRAM 緩衝區：table-driven OSD 架構下，選單表與字串表原本放在 flash，執行期複製到 SRAM 工作區。當使用者快速連續切換輸入源或開啟子選單時，新選單資料尚未釋放舊緩衝區，SRAM 可用區塊被耗盡；FW 繼續強行寫入，越界覆寫相鄰變數或堆疊，導致失控。

量測現象：UART log 出現 bus error / memory protection fault，看門狗重開機；OSD 選單開啟後畫面凍結數秒，偶爾黑畫面。協定層分析：DDC/CI VCP 0x02 輸入源切換與本機 joystick 並發寫入同一 SRAM 緩衝區，無鎖保護造成資料毀損；malloc 碎片化導致連續大區塊配置失敗後 FW 仍強行寫入越界。（待查證）

## 新人避坑指南

1. 選單表與字串表放在 flash，執行期只複製到固定 block pool SRAM，不要在 OSD 路徑用 malloc/free。
2. 每個 block 加 guard bytes，週期性檢查 guard 完整性，偵測越界寫入；guard 被破壞代表前一次寫入已越界，不要只記 log 要立即回退。
3. 設定 SRAM 使用率臨界水位（建議 80%），超過即拒絕新配置並觸發快速回退；水位百分比與回退恢復時序需實測標定（待查證）。
4. DDC/CI 與本機輸入（joystick/IR/鍵盤）共用同一把 OSD 鎖，避免並發寫入 SRAM 造成資料毀損；VCP 0x02 輸入源已查證自 MCCS 公開定義[^3]。（待查證）
5. 快速回退後 OSD 狀態機退回根選單，避免顯示毀損畫面給使用者。
6. 記錄 overflow 事件計數與 peak_used，供 DVT/PVT 量產線分析與 traceability。
7. FW 升級時 OSD SRAM 版面配置若變更，需同步更新 NVRAM 遷移邏輯與 checksum。
8. 認證送測前，以 DDC/CI 連續 setvcp VCP 0x02 切換輸入源並同步按 joystick，壓測 OSD SRAM 邊界。（待查證）

## 思考題

OSD SRAM 工作區只有 16 KB（示意值），若選單語系從英文擴充到 CJK（中日韓）字型，字串表與 glyph 佔用會顯著增加，你會怎麼調整 block pool 大小、guard byte 策略與 80% 水位，才不讓快速回退頻繁觸發影響使用者？答案請查 scaler SDK 與 panel 字型規格（NDA，待查證）。

<details>
<summary>參考方向（展開閱讀）</summary>
增加 block 數或改用可變長度 block 與 guard；將不常用子選單字串保留在 flash 只讀取所需片段；水位依實際 peak_used 統計後調整，並把 osd_emergency_reclaim 的觸發條件從單一 80% 改為「水位超過臨界值且連續 N 次配置失敗」才回退，避免誤傷。
</details>

## 常見問題

### Q：為什麼不用 malloc/free，改固定 block pool？

A：執行期 malloc/free 長期運行會產生外部碎片，連續大區塊配置可能失敗；固定 block pool 配置與釋放都是 O(1) 且不產生碎片，適合 OSD 這種決定性響應的韌體路徑。參考 Linux kernel slab 分配概念（非 scaler 專屬，僅供架構參考）[^4]。

### Q：guard byte 真的能防止越界嗎？

A：guard byte 只能「偵測」越界，不能「防止」寫入發生；真正防止越界的是 osd_block_write 中的 `offset + len > OSD_BLOCK_SIZE - OSD_GUARD_SIZE` 邊界檢查，拒絕違規寫入。guard byte 的價值在於事後發現「前一次寫入已越界」，觸發快速回退。

### Q：80% 水位是規格規定嗎？

A：不是。80% 是 FW 設計建議值（示意），實務值需依 panel 解析度、字型大小與 OSD 複雜度實測標定，屬待查證項目。

## 參考資料

[^1]: scaler 晶片（Realtek RTD、Novatek、MStar/Sigmastar）OSD SRAM 暫存器與 SDK API 為 NDA 內容；本文暫存器地址與 Macro 均為示意，實際專案請對照手上的 NDA datasheet（待查證）。
[^2]: ddcutil 文件（ddcutil 3.0.2，2026-09-23 公告）：DDC/CI 與 MCCS 監控指令集，VCP feature 編號與類型，I2C 位址 0x37，VCP 0x02 輸入源。https://www.ddcutil.com/ddcutil/ 及 https://www.ddcutil.com/mccs_background/（非官方社群工具文件）（待查證）
[^3]: MCCS 版本歷史（ddcutil 文件）：MCCS 1.0/2.0/2.1/2.2/2.2a 版本與 VCP feature 定義。https://www.ddcutil.com/mccs_background/（非官方社群工具文件）
[^4]: Linux Kernel Memory Management Documentation（kernel 7.4.0-rc4）：記憶體配置、slab 分配、頁框管理概念，作為固定 block pool 設計的參考（非 scaler 專屬，僅供架構參考）。https://www.kernel.org/doc/html/latest/mm/index.html（官方 Linux kernel 文件）
