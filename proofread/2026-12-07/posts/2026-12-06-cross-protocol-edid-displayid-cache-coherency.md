---
title: "多源同時插拔螢幕變 640×480？跨協定 EDID/DisplayID 快取一致性與 HPD 協同的三個坑"
date: 2026-12-06
tags: [EDID, DisplayID, HPD, Type-C, HDMI, DisplayPort, Cache Coherency, Hot-Plug]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DisplayID 2.x 與 EDID 並存：放錯 I2C 位址，8K 直接變 4K30", "Type-C 一線通影像不進入 DP Alt Mode？VDM 流程、pin assignment 與 HPD/Attention 三個坑", "碰一下線材就黑屏、睡醒就沒畫面？DisplayPort HPD 短脈衝與 debounce 的三個坑"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-06
---

## 前置知識

現代高階顯示器通常同時支援 HDMI 2.1、DisplayPort 2.1、USB Type-C（DP Alt Mode）三種介面。每個實體連接埠都需要向來源端宣告自己的顯示能力，這份能力清單就是 EDID（Extended Display Identification Data）與 DisplayID。

打個比方：EDID 是螢幕的「身分證」，Host 透過 DDC（HDMI 用 I2C 位址 0x50）或輔助通道（AUX，DP／Type-C）讀取這份身分證，才知道支援哪些解析度、更新率、HDR 格式、DSC 參數。DisplayID 2.x 是新一代身分證格式，支援 8K、高更新率、多段 HDR metadata，結構比 EDID 彈性，但兩者必須在同一台螢幕上並存、正確切換。

當使用者同時插 HDMI 和 Type-C，或在 KVM 切換瞬間拔插多條線材，Scaler 內部要在幾毫秒內完成：快取失效、重新載入對應 port 的 EDID/DisplayID、重算每個 128-byte block 的 checksum、發出 HPD 脈衝迫使 Host 重讀。這串動作若有競態、時序不對、或快取殘留舊資料，Host 就會讀到壞掉的 checksum，直接把螢幕降級成 640×480 Basic Display Timing —— 這就是今天要解的「跨協定快取一致性」問題。

## 技術核心

### 跨協定 EDID/DisplayID 快取架構與讀取流程

先看整體資料流。Scaler 內部為每個實體 port 維護獨立的 Shadow Buffer（影子快取），HDMI 走 I2C、DP/Type-C 走 AUX，兩條讀取路徑在硬體層面分離，但在韌體層共用邏輯處理。

```mermaid
%% 圖：跨協定 EDID/DisplayID 快取讀取與更新流程
flowchart LR
    subgraph Host["來源端"]
        H1[HDMI Host]
        H2[DP Host]
        H3[Type-C Host]
    end

    subgraph Scaler["Scaler 韌體"]
        direction TB
        I2C_ISR[I2C ISR<br/>HDMI DDC 0x50]
        AUX_ISR[AUX ISR<br/>DP/Type-C AUX CH]
        MUTEX[全域自旋鎖<br/>g_edid_lock]
        CACHE[Port 獨立 Shadow Buffer<br/>PortEdidCache_t[4]]
        COMMIT[edid_commit()<br/>驗證→落位→HPD Toggle]
    end

    H1 -->|I2C Read| I2C_ISR
    H2 -->|AUX Read| AUX_ISR
    H3 -->|AUX Read| AUX_ISR
    I2C_ISR --> MUTEX
    AUX_ISR --> MUTEX
    MUTEX --> CACHE
    CACHE --> COMMIT
    COMMIT -->|HPD Pulse| H1
    COMMIT -->|HPD Pulse| H2
    COMMIT -->|HPD Pulse| H3
```

表 1．Port EDID 快取結構定義（示意）

| 欄位 | 型別 | 說明 | 範例值 |
|------|------|------|--------|
| port_id | uint8_t | 實體 port 識別碼 0–3 | 0 |
| type | PortType_t | PORT_TYPE_HDMI / DP / TYPEC | 1 (DP) |
| is_active | bool | 該 port 目前是否有訊號 | true |
| cache_valid | bool | 快取內容是否有效 | true |
| edid_buffer | uint8_t[512] | Base + CTA-861 + DisplayID 共 4 個 block | — |
| total_size | uint16_t | 實際資料長度 | 384 |
| checksum | uint8_t | 最後一個 block 的 checksum | 0x3A |

### 根因一：共用 EDID SRAM 缺乏互斥保護

Scaler 內部通常配置一塊共享 EDID SRAM 區域。當 HDMI 的 I2C ISR 與 DP/Type-C 的 AUX ISR 同時接收讀取請求，若韌體直接從同一個全域指標讀取資料，資料指標會發生錯位，回傳給 Host 的 128-byte block 發生交錯，破壞 Block 0 checksum。

程式碼示範修正策略：引入全域自旋鎖 `g_edid_lock`，ISR 進入讀取前必須取得鎖，更新快取時同樣持有鎖，確保讀寫不會交錯。

```c
/* 示意地址，非實際晶片規格 */
static volatile bool g_edid_lock = false;

bool EDID_Read_Request_Handler(uint8_t port_id, uint16_t offset, uint8_t *dest, uint8_t length) {
    if (port_id >= MAX_PORTS || !g_port_caches[port_id].cache_valid) {
        return false;
    }
    if (offset + length > g_port_caches[port_id].total_size) {
        return false;
    }

    /* 待查證：這裡只等鎖，沒有把 g_edid_lock 設成 true，讀取路徑實際上沒取得鎖，與上文「必須取得鎖」不一致。示意，未改控制流程。 */
    while (g_edid_lock) { /* wait */ }
    
    memcpy(dest, &g_port_caches[port_id].edid_buffer[offset], length);
    return true;
}
```

> **注意**
>
> 實際量產程式碼應使用硬體支援的互斥機制（如 RTOS mutex、硬體 spinlock）。純軟體自旋鎖在多核心或高中斷負載下可能造成優先權反轉，視 Scaler 架構評估。

### 根因二：Type-C Alt Mode 切換時 Cache Stale 與 HPD 脈衝過短

Type-C 從 USB 3.2 Data Only 模式切換進入 DP Alt Mode 時，Scaler 必須切換內部 Mux 並重新載入該 port 的 EDID 組合。若韌體未實作「全域快取一致性檢核」，舊的 EDID 快取殘留在記憶體中，且 HPD Low Pulse 寬度不足（建議 ≥ 100ms，此毫秒數待查證，見常見問題，數字未改），作業系統驅動會認為裝置未拔出，跳過重新讀取 EDID 程序，導致 4K144Hz 或 DSC 功能無法啟動。

修正重點在於 Atomic Invalidation：切換前先將目標 port 標記 `cache_valid = false`，禁止響應 Host 讀取；載入新 EDID、重算所有 block checksum 後，再標記 `cache_valid = true`，最後發出 HPD Toggle。

```c
bool EDID_Cache_Invalidate_And_Reload(uint8_t port_id, PortType_t type, const uint8_t *new_edid, uint16_t size) {
    if (port_id >= MAX_PORTS || size > sizeof(g_port_caches[0].edid_buffer)) {
        return false;
    }

    /* 進入臨界區 */
    while (g_edid_lock) { /* wait with timeout */ }
    g_edid_lock = true;

    /* 1. 標記舊快取失效 —— Host 讀取時會回傳失敗，強制等待 */
    g_port_caches[port_id].cache_valid = false;

    /* 2. 載入新 EDID 內容 */
    memcpy(g_port_caches[port_id].edid_buffer, new_edid, size);
    g_port_caches[port_id].total_size = size;
    g_port_caches[port_id].type = type;

    /* 3. 逐 block 重算 checksum（每 128 bytes 最後一 byte） */
    for (uint16_t offset = 0; offset < size; offset += EDID_BLOCK_SIZE) {
        uint8_t cs = calculate_edid_checksum(&g_port_caches[port_id].edid_buffer[offset], EDID_BLOCK_SIZE - 1);
        g_port_caches[port_id].edid_buffer[offset + EDID_BLOCK_SIZE - 1] = (uint8_t)(256 - cs);
    }

    g_port_caches[port_id].cache_valid = true;
    g_edid_lock = false;

    /* 4. 觸發 HPD Toggle（≥100ms Low Pulse） */
    /* 示意地址，非實際晶片規格 */ HW_Write_Register(0x3B20, 0x01);
    
    return true;
}
```

> **待查證**
>
> HPD Low Pulse 寬度要 ≥ 100ms 才能可靠觸發 Windows、macOS、Linux 的熱插拔偵測。同篇常見問題寫規格沒有強制毫秒數（待查證，數字未改）。實測時用示波器量 HPD 腳位，不要把建議值當成規格。

### 根因三：DisplayID 2.x 與 CTA-861 混合架構的動態更新 Race Condition

支援 4K 240Hz 以上的螢幕，EDID 通常包含：Base Block（128B）+ CTA-861 Extension（128B）+ DisplayID 2.1 Extension（128B 或更多）。當輸入源動態切換時，若韌體在背景執行緒進行 Color Space 或 DSC capability 的動態重構，未能在 VBlank 期間原子性切換雙緩衝區，Host 就會讀到舊的 Block Map 配上新的 Payload，造成解析度錯誤或 HDR metadata 錯位。

解法：Double Buffer + vblank commit。準備兩組完整快取，背景執行緒寫入非作用中 buffer，VBlank 到來時原子切換 `active_buffer` 指標，並同步發出 HPD Toggle（如需強制重讀）。

```c
/* 雙緩衝區結構 */
typedef struct {
    uint8_t buffer[EDID_BLOCK_SIZE * 4];
    uint16_t total_size;
    bool ready;
} EdidDoubleBuffer_t;

static EdidDoubleBuffer_t g_edid_db[2];
static volatile uint8_t g_active_db = 0;

/* 背景執行緒：重構新 EDID 寫入非作用中 buffer */
void EDID_Background_Reconstruct(uint8_t port_id, const uint8_t *new_edid, uint16_t size) {
    uint8_t next = 1 - g_active_db;
    memcpy(g_edid_db[next].buffer, new_edid, size);
    g_edid_db[next].total_size = size;
    /* 重算 checksum */
    for (uint16_t off = 0; off < size; off += EDID_BLOCK_SIZE) {
        uint8_t cs = calculate_edid_checksum(&g_edid_db[next].buffer[off], EDID_BLOCK_SIZE - 1);
        g_edid_db[next].buffer[off + EDID_BLOCK_SIZE - 1] = (uint8_t)(256 - cs);
    }
    g_edid_db[next].ready = true;
}

/* VBlank ISR：原子切換 */
void VBlank_Handler(void) {
    if (g_edid_db[1 - g_active_db].ready) {
        g_active_db = 1 - g_active_db;
        g_edid_db[1 - g_active_db].ready = false;
        /* 如需強制 Host 重讀，這裡觸發 HPD Toggle */
    }
}
```

### 實務 Checklist 總表

表 2．跨協定 EDID/DisplayID 快取一致性驗收清單

| 編號 | 檢查項目 | 驗收標準 | 備註 |
|------|----------|----------|------|
| 1 | Port 獨立 Shadow Buffer | HDMI/DP/Type-C 各自擁有 256–512 bytes 獨立快取 | 避免共用單一 Buffer |
| 2 | Atomic Invalidation | 切換 Port 時 `cache_valid=false` 禁止響應讀取 | 含 Type-C Alt Mode 切換 |
| 3 | HPD Low-Pulse 寬度 | ≥ 100ms，確保 OS 偵測到拔插（待查證，見常見問題） | 示波器實測確認 |
| 4 | Checksum 即時校驗 | 每次更新快取後自動重算每個 128B block | Base + CTA + DisplayID 全覆蓋 |
| 5 | Double Buffer + vblank commit | 動態重構時背景寫入、VBlank 原子切換 | 適用 DisplayID/CTA 混合架構 |
| 6 | 壓力測試 | 三路同時熱插拔 100 迴圈無 No-Signal / 640×480 降級 | HIL 自動化台驗證 |

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某高階電競螢幕（HDMI 2.1×2、DP 2.1×1、Type-C×1）在 DVT 階段出現以下客訴：

1. **多源並發插拔導致 EDID 讀取錯亂**：測試工程師同時將筆電（HDMI）與主機板（Type-C Alt Mode）插入螢幕，Windows 裝置管理員顯示「Generic PnP Monitor」，解析度鎖定在 640×480。Logic analyzer 抓到 DDC 通道回傳的 Block 0 checksum 錯誤，且資料內容呈現 HDMI 與 DP 的 EDID 片段交錯。

2. **Type-C Alt Mode 切換時 Cache Stale**：使用者從 USB-C 資料模式切換到 DP Alt Mode，螢幕雖然亮畫面，但 OS 顯示設定頁面只有 4K60Hz 選項，4K144Hz 與 DSC 選項消失。追蹤發現韌體在 VDM 協商完成後未無效化舊 EDID 快取，且 HPD 僅發出 20ms Low Pulse，Windows 驅動判定裝置未重新插拔，繼續使用舊快取。

3. **DisplayID Block Map 錯位**：支援 4K240Hz 的機種，EDID 包含 Base + CTA-861 + DisplayID 2.1。切換輸入源時，背景執行緒更新 DSC slice capability，Host 在 AUX 讀取時抓到半寫入的 DisplayID Extension Block（Block Map 宣告 3 個 section，實際只寫入 2 個），導致 `edid-decode` 解析失敗，螢幕進入保護模式黑畫面。

根因分析確認三者共用核心問題：快取保護機制不完整、HPD 觸發時序不符合 OS 預期、動態更新缺乏原子性保證。

## 新人避坑指南

1. **看懂關鍵暫存器與訊號線**
   - HDMI DDC：I2C 位址 0x50（EDID）、0x30/0x31（標成 SCDC，待查證，位址未改）、0x37（DDC/CI）
   - DP/Type-C AUX：DPCD 0x00000–0x000FF（Receiver Cap）、0x00200–0x002FF（Link Config）、0xF0000（LTTPR）
   - HPD：HDMI 專用腳位、DP／Type-C 共用 HPD／IRQ_HPD。把兩者寫成電平邏輯相反，又說 HDMI 視實作而定，兩句互相打架（待查證，未改電平定義）。DP HPD High 為插入

2. **未來寫 Code 或驗證如何避免重蹈覆轍**
   - 所有 EDID 快取讀寫路徑統一走 `edid_commit()` 單一出口：驗證 checksum → 落位 Shadow Buffer → 觸發 HPD Toggle
   - Type-C Alt Mode 狀態機加入 `EDID_CACHE_INVALIDATE` 狀態，VDM 協商完成後必須經過此狀態才能進入 `ALT_MODE_ACTIVE`
   - 壓力測試腳本要覆蓋「三路同時插拔、快速切換 100 次、斷電重測」三大場景，納入 nightly regression

3. **常見誤區**
   - 以為 HPD 只要拉高就好 → 實際上 Low Pulse 寬度、上升沿時機、與 EDID 落位順序都有嚴格要求
   - 以為 checksum 只算 Base Block → CTA-861 Extension、DisplayID 每個 128B block 都要獨立 checksum
   - 以為 Type-C 切 Alt Mode 只要改 Mux → 還要重載 EDID、重發 HPD、通知 OS 重新枚舉

## 思考題

> 某 Scaler 晶片內建硬體 EDID DMA 控制器，可直接從 Flash 讀取 EDID 到各 Port 專用 SRAM，無需 CPU 介入。若要利用這個硬體功能簡化韌體，韌體端仍需處理哪些邏輯？請查閱 VESA DisplayPort 2.1 規格 §2.2.3.1（HPD 偵測與 EDID 讀取時序）與 HDMI 2.1b 規格 §10.2（DDC 匯流排時序），思考硬體 DMA 觸發時機與 CPU 介入的邊界。

<details>
<summary>參考方向（非標準答案）</summary>

硬體 DMA 只能處理「資料搬移」，韌體仍需負責：(1) 判斷何時觸發 DMA（HPD assert 後、Link Training 前、Alt Mode 切換後）；(2) 來源資料選擇（不同 port 對應不同 EDID 組合、動態重構後的新 EDID）；(3) DMA 完成後的 checksum 驗證與 HPD Toggle 發出；(4) 多 port 同時觸發 DMA 時的仲裁與優先權；(5) 錯誤處理（DMA 失敗、checksum 錯誤、Host 讀取 timeout）。關鍵在於「硬體搬資料、韌體管時序與邏輯」。
</details>

## 常見問題

### Q1：為什麼 HPD Low Pulse 要 ≥ 100ms？規格有明文規定嗎？

VESA DisplayPort 規格雖未強制規定具體毫秒數，但 Windows、macOS、Linux 核心的熱插拔偵測邏輯普遍要求 ≥ 100ms 才會觸發重新枚舉。業界慣例（待查證：需對照 Windows WDDM 顯示器驅動模型文件、Linux DRM `drm_kms_helper_hotplug_event` 實作）設定 100–200ms。實務上建議 150ms 以上留有裕度。

### Q2：EDID checksum 錯誤時，Host 端具體會有什麼行為？

Linux DRM `drm_edid_block_valid()` 會檢查每個 block 的 checksum，失敗時丟棄整份 EDID 並回退到預設模式（通常是 640×480@60Hz 或 1024×768@60Hz，待查證：同一句給了兩種模式，引用只有檔名，數字未改）。Windows 則會在裝置管理員顯示「Generic PnP Monitor」並限制解析度。macOS 類似。參考：Linux kernel `drivers/gpu/drm/drm_edid.c`。

### Q3：Type-C Alt Mode 切換時，是先切 Mux 還是先無效化 EDID 快取？

先無效化 EDID 快取（`cache_valid = false`），再切 Mux，載入新 EDID，重算 checksum，標記有效，最後發 HPD Toggle。順序錯誤會導致 Host 在 Mux 切換過渡期讀到舊資料或壞資料。

### Q4：Double Buffer 切換一定要在 VBlank 嗎？

強烈建議在 VBlank 切換，避免畫面撕裂或 Host 讀取到半新半舊的 EDID。若硬體支援 EDID 讀取鎖定機制（某 Scaler 廠的讀取鎖，不要寫成特定廠牌的公開行為），可在非 VBlank 切換，但需經實測驗證。

## 參考資料

[^1]: VESA E-EDID Standard Release A, Revision 2 — Extended Display Identification Data Implementation Guide（標成標準 PDF p.1–45。這是整段頁碼，不是單一主張的頁序，待查證，頁碼未改）
[^2]: VESA DisplayID Standard Version 2.1 — Structure and Block Map specifications（標成標準 PDF p.1–68。這是整段頁碼，不是單一主張的頁序，待查證，頁碼未改）
[^3]: VESA DisplayPort Standard v2.1 — Link Layer、輔助通道（AUX）transaction、Hot-Plug Detect（HPD）（標成標準 PDF p.1–300，待查證具體頁碼，頁碼未改）
[^4]: HDMI Specification Version 2.1b — DDC bus, EDID structure, and HF-VSDB requirements（標準 PDF 待查證）
[^5]: Linux Kernel DRM Subsystem Documentation — `drivers/gpu/drm/drm_edid.c`, `drm_connector.c`（公開原始碼，官方）
[^6]: VESA DisplayPort 2.1 CTS Test Specification — LTTPR discovery sequence and AUX DEFER handling（需會員，待查證）
[^7]: USB-IF USB Power Delivery Specification Revision 3.2 — VDM 命令與 Alt Mode 進入流程（公開規格，官方）
