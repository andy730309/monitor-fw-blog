---
title: "多源同時插拔螢幕變 640×480？EDID/DisplayID 動態重構與快取一致性的三個坑"
date: 2026-12-14
tags: [EDID, DisplayID, HPD, Hot-plug, Cache Coherency, DP, HDMI, USB-C]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DisplayID 2.x 與 EDID 並存：放錯 I2C 位址，8K 直接變 4K30", "碰一下線材就黑屏、睡醒就沒畫面？DisplayPort HPD 短脈衝與 debounce 的三個坑"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-12-14
---

## 前置知識

想像你在開發一台高階電競螢幕，支援 HDMI 2.1、DisplayPort 2.1 與 USB-C DP Alt Mode 三種輸入。測試人員拿自動化治具，在 50ms 內輪流拔插這三個埠：剛拔掉 DP，馬上插上 HDMI，Type-C 還在做 PD Alt Mode 切換。結果主機端 GPU 讀到壞掉的 EDID，Checksum 錯誤，Extension Block Map 對不上，畫面直接掉到 1024×768 或黑屏（待查證：標題寫 640×480，正文寫 1024×768，數字不改）。認證測試判 Fail，客戶端回報 RMA：「多源切換偶發無法點亮」。

這就是 **EDID/DisplayID 動態重構在多 Port 同時熱插拔下的快取一致性問題**。核心衝突在於：Scaler 內部通常用共享的 EEPROM / Shadow RAM 存各 Port 的 EDID 映像。當多個 Port 同時觸發 Hot-Plug（HPD Toggle），韌體的背景重構任務與 I2C-over-AUX / DDC/CI 讀取請求發生搶佔，導致緩衝區寫入不完整、Checksum 錯位、Extension Count 與實際載入的 Block 不符。

本篇從根因分析到韌體修正程式碼，帶你把這三個坑填平。


## 技術核心

### 多 Port 熱插拔的競態條件拆解

當 HDMI、DP、Type-C 三個 Port 幾乎同時觸發 HPD 事件，韌體內部會發生什麼事？我們用 mermaid 畫出關鍵流程與資料流：

```mermaid
%% 圖：多 Port 熱插拔與 EDID 快取競態
sequenceDiagram
    participant Host as Host GPU
    participant Scaler as Scaler FW
    participant EEPROM as Shared EDID RAM
    participant PortA as HDMI Port
    participant PortB as DP Port
    participant PortC as Type-C Port

    Note over Scaler: 同時觸發三個 Port HPD 事件
    PortA->>Scaler: HPD Low → High (Hot-plug)
    PortB->>Scaler: HPD Low → High (Hot-plug)
    PortC->>Scaler: HPD Low → High (Hot-plug)

    par 並行處理三個 Port 的 EDID 重構
        Scaler->>EEPROM: Port A 寫入 Base EDID Block 0
        Scaler->>EEPROM: Port B 寫入 Base EDID Block 0
        Scaler->>EEPROM: Port C 寫入 Base EDID Block 0
    and
        Scaler->>EEPROM: Port A 寫入 Extension Blocks (CTA-861/DisplayID)
        Scaler->>EEPROM: Port B 寫入 Extension Blocks
        Scaler->>EEPROM: Port C 寫入 Extension Blocks
    end

    Note over EEPROM: 競態發生：資料交錯寫入、Checksum 錯誤、Extension Count 不符

    Host->>Scaler: I2C 0x50 讀取 EDID (針對作用中 Port)
    Scaler-->>Host: 回傳損壞的 EDID (Checksum fail / Extension Map 錯位)
    Host->>Host: 掉回 1024×768 或黑屏（待查證）
```

### 根因三重奏

#### 1. 快取與多工衝突

Scaler 內部共享 EDID RAM，多 Port 同時進入動態重構流程時，若無互斥機制，會出現：
- Port A 寫 Block 0 寫到一半，Port B 插進來覆寫
- Extension Blocks 寫入順序錯亂，導致 Block 0 的 Extension Count（Byte 0x7E）與實際載入數量不符
- DDC/CI 或 AUX 讀取請求在重構過程中插入，讀到半新半舊的資料

#### 2. DisplayID 1.3/2.x Extension Block 錯位

DisplayID 2.x 使用 Section 結構（Header 0x20、Use Case、Block Tag），與傳統 CTA-861 Extension 不同。若在 HPD 斷開/重接交界處未**原子性**更新 Extension Block Map，Host 端解析時會：
- 依 Block 0 的 Extension Count 讀取錯誤數量的 Block
- 解析 DisplayID Section 時 Offset 計算錯誤，導致解析度、HDR Metadata 全錯

#### 3. HPD Pulse Timing 與 Debounce 競態

VESA DP / HDMI 規範要求 Host 偵測 **≥100ms Low Pulse** 才觸發 EDID 重讀（待查證：程式註解寫通常 > 100ms，與 ≥100ms 對不上，數字不改）。[^2][^3] Monitor 端若在多 Port 切換時計數器重置錯誤，HPD Toggle 過短（<100ms）或過長，Host 就不會發起 I2C／輔助通道（AUX）讀取，畫面維持舊模式或黑屏。


### 韌體修正：多 Port 狀態機與 EDID 動態重構快取保護

以下提供具備快取一致性與互斥保護的 C 語言實作（Scaler 內部架構，非特定廠商專屬暫存器）：

```c
#include <stdint.h>
#include <stdbool.h>

/* 示意位址，非實際晶片規格 */
#define SCALER_EDID_RAM_BASE       0x80000000UL
#define SCALER_HPD_CONTROL_REG     0x80000040UL
#define SCALER_MUTEX_LOCK_REG      0x80000080UL

typedef enum {
    PORT_HDMI_1 = 0,
    PORT_DP_1,
    PORT_TYPEC_ALT,
    PORT_MAX
} port_id_t;

typedef struct {
    uint8_t block0[128];
    uint8_t extension_blocks[4][128];
    uint8_t ext_count;
    bool is_valid;
    uint32_t checksum_error_count;
} edid_cache_t;

static edid_cache_t g_port_edid_cache[PORT_MAX];
static bool g_edid_lock = false;

/* 具備快取一致性與互斥保護的 EDID 重構函式 */
bool scaler_edid_dynamic_reconstruct(port_id_t port, const uint8_t *new_base, uint8_t ext_count) {
    if (port >= PORT_MAX || new_base == ((void*)0)) {
        return false;
    }

    /* 取得韌體互斥鎖，防範同時多 Port 熱插拔競態 */
    if (g_edid_lock) {
        /* 若正在更新，延遲或拒絕以保護快取一致性 */
        return false;
    }
    g_edid_lock = true;

    /* 1. 複製並驗證 Base EDID Block 0 */
    for (int i = 0; i < 128; i++) {
        g_port_edid_cache[port].block0[i] = new_base[i];
    }

    /* 計算 Checksum (Byte 0 到 Byte 127 加總必須為 0) */
    uint8_t sum = 0;
    for (int i = 0; i < 128; i++) {
        sum += g_port_edid_cache[port].block0[i];
    }
    if (sum != 0) {
        g_port_edid_cache[port].checksum_error_count++;
        g_port_edid_cache[port].is_valid = false;
        g_edid_lock = false;
        return false;
    }

    /* 2. 更新 Extension Blocks (CTA-861 / DisplayID) */
    /* 示意：ext_count 取自參數，未回寫 byte 0x7E，也未載入 extension_blocks。Checksum 只驗證原始 block。與「Extension Count 必須等於實際載入數」對不上，待查證，不要照抄。 */
    g_port_edid_cache[port].ext_count = (ext_count > 4) ? 4 : ext_count;
    g_port_edid_cache[port].is_valid = true;

    /* 3. 釋放互斥鎖 */
    g_edid_lock = false;
    return true;
}

/* 模擬 HPD Toggle 迫使 Host 重讀 EDID */
void scaler_trigger_hpd_toggle_for_port(port_id_t port, uint32_t low_duration_ms) {
    /* 示意操作：將指定 Port 的 HPD 降為 Low 以通知 Host */
    /* 註：DDC/CI 通訊協定（如 ddcutil getvcp/detect）依賴穩定 I2C 0x50/0x37 通道 */
    /* 實際硬體暫存器操作請對照 Scaler SDK 與規格書 */
    volatile uint32_t *hpd_reg = (volatile uint32_t *)(SCALER_HPD_CONTROL_REG + (port * 4));
    *hpd_reg = 0; // Drive HPD Low
    
    // 延遲指定時間（原文寫符合 VESA / HDMI 規範，通常 > 100ms；正文寫 ≥100ms，兩邊待查證，數字不改）
    // delay_ms(low_duration_ms);
    
    *hpd_reg = 1; // Release HPD High
}
```

> **提示**：程式碼中的 `SCALER_EDID_RAM_BASE`、`SCALER_HPD_CONTROL_REG` 等暫存器位址為**示意位址，非實際晶片規格**。實際開發請對照對應 Scaler（Realtek RTD、Novatek、MediaTek 等）的 SDK 與 Datasheet。DDC/CI 通訊部分（I2C 0x50 EDID、0x37 DDC/CI）已查證對應 ddcutil 文件與 MCCS 公開定義；Scaler 內部暫存器操作屬示意。


### 關鍵暫存器與欄位對照表

| 位址／長度 | 位元／欄位 | 說明 | 範例值 |
|------------|------------|------|--------|
| EDID Block 0 Byte 0x7E | Extension Count | 標示後續 Extension Block 數量 | 0x02（含 CTA-861 + DisplayID） |
| EDID Block 0 Byte 0x7F | Checksum | Block 0 所有 Byte 加總必為 0 | 0xXX（動態計算） |
| DPCD 0x00200 | DPCD_REV | 原文寫 DisplayPort 版本（待查證，不要照這列欄位名寫程式，數字不改） | 0x14 (DP 1.4), 0x21 (DP 2.1) |
| DPCD 0x00400 | SINK_COUNT / CP_CAPABLE | 原文寫 MST Sink 數量與 Content Protection（待查證，不要照這列欄位名寫程式，數字不改） | 依實際拓樸 |
| HDMI SCDC 0x50-0x55 | CED / Error Count | Character Error Detection 計數器 | 唯讀，供診斷 |
| I2C 0x50 | EDID Slave Address | EDID 讀取位址 (7-bit) | 0x50 |
| I2C 0x37 | DDC/CI Slave Address | MCCS 命令通道 | 0x37 |


## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

在某高階多輸入源顯示器的系統整合測試（SIT）與認證壓力測試中，測試治具以 <50ms 間隔交替觸發 HDMI 2.1、DP 2.1、Type-C DP Alt Mode 熱插拔。現象如下：

1. **認證測試 Fail**：VESA DP CTS 測項 `EDID Read` 失敗，Host 端 `edid-decode` 回報 `Checksum failure on block 0`、`Extension block count mismatch`。
2. **客戶端 RMA**：用戶在切換遊戲主機（HDMI）與筆電（Type-C）時，螢幕偶發黑屏 3–5 秒才恢復，或直接停在 1024×768（待查證：與標題 640×480 對不上，數字不改）。
3. **協定層分析**：邏輯分析儀抓到 I2C 0x50 匯流排上，Host 發送 Read Request 後，Monitor 回傳的資料中 Block 0 Byte 0x7E (Extension Count) = 0x03，但實際只有 2 個 Extension Block 載入完成；Byte 0x7F Checksum 非零。HPD Low Pulse 寬度僅 60ms，不符 ≥100ms 規範（≥100ms 與程式註解的 > 100ms 對不上，待查證，數字不改）。

根因確認：韌體背景任務 `edid_reconstruct_task()` 無互斥保護，三個 Port 同時進入導致 Shadow RAM 寫入交錯；HPD Toggle 由各 Port 獨立觸發，無統一的 Debounce 與最小脈寬保證。

修正後：引入全域 `g_edid_lock` 互斥、統一 `edid_commit()` 出口（驗證→落位→HPD Toggle）、HPD 狀態機加入 100ms 最小 Low Pulse 計時器。壓力測試 10,000 輪零失敗。


## 新人避坑指南

1. **EDID 動態重構一定要有「單一 Commit 出口」**：驗證 Checksum、更新 Extension Count、落位 Shadow RAM、觸發 HPD Toggle，四步合一、不可中斷。分散在多處的寫入是禍根。示意程式沒有把 Extension Count 回寫進 block，也沒有重算 checksum（待查證，不要照抄）。
2. **多 Port 共用 EDID RAM 必須加互斥**：哪怕是簡單的 Boolean Flag（如範例 `g_edid_lock`），也比完全沒保護強。正式專案請用 RTOS Mutex 或硬體 Spinlock。
3. **HPD Toggle 時序要查規格，別憑感覺**：DP 2.1 §3.5.2、HDMI 2.1b §10.2 都要求 ≥100ms Low Pulse（待查證：程式註解寫通常 > 100ms，數字不改）。Monitor 端若自己產生 HPD 事件，必須保證脈寬。
4. **DisplayID 2.x 的 Block Map 比 EDID 複雜**：Section Header (0x20)、Use Case、Block Tag、Payload Length 都要對齊。Extension Count 只算「有效載入的 Block 數」，別把預留空間算進去。
5. **DDC/CI 讀取 EDID 時別忘了檢查 Reply Code**：MCCS 定義的 `ACK`/`NACK`/`NOT_READY` 要處理。`ddcutil detect` 失敗時先看 I2C ACK/NACK，再怪 EDID 內容。


## 思考題

**問題**：在 DP 2.1 MST 環境下，單一 Physical Port 對應多個 Logical Port（VC Payload），每個 Logical Port 可能需要不同的 EDID/DisplayID 內容（例如不同解析度支援）。此時 Monitor 端的 EDID 快取架構該如何設計，才能在 HPD 事件觸發時，正確回應各 Logical Port 的 EDID 讀取請求？

<details>
<summary>提示方向（不給完整答案）</summary>
查閱 VESA DisplayPort 2.1 規格 §3.5.3 MST EDID Handling、DPCD 0x00200-0x0020F Sink Capability 宣告、以及 Linux DRM `drm_dp_mst_topology_mgr` 如何管理每個 Port 的 EDID。關鍵在於：MST 下 EDID 讀取走輔助通道（AUX）而非 DDC，且每個 Virtual Channel 有獨立的 DPCD 位址空間。
</details>


## 常見問題

### 為什麼不直接用硬體雙緩衝（Double Buffering）解決競態？
部分高階 Scaler 確實支援硬體雙緩衝 EDID RAM（Bank A/B 切換），但非所有平台都有。韌體層面的互斥鎖是通用解法；有硬體支援時，韌體仍需管理 Bank 切換時序與 Commit 觸發，本質上同樣需要「單一 Commit 出口」邏輯。

### HPD Toggle 會不會觸發 Host 端過度重新枚舉？
會。Windows/Linux/macOS 對 HPD 事件的反應不同。最小脈寬 ≥100ms 是為了讓 Host 確認是真實熱插拔而非雜訊（與程式註解 > 100ms 對不上，待查證，數字不改）。若頻繁 Toggle（如 <1 秒一次，沒有出處，待查證，不要當成規格門檻），Host 可能進入「抑制重新枚舉」狀態。實務上建議：只有 EDID 內容真正改變時才 Toggle，且加入去抖節流。

### Type-C Alt Mode 切換時，EDID 快取失效的最佳時機點是哪裡？
在 **VDM Enter Mode 完成、DP Configure 送出後、HPD Assert 之前**。參考《Type-C 切主機螢幕變 4K60？跨協定 EDID 快取失效與 HPD 重構的三個坑》（posts/2026-11-27-cross-protocol-edid-cache-invalidation.md）。


## 參考資料

[^1]: VESA Enhanced Extended Display Identification Data Standard (E-EDID) Implementation Guide, VESA.org
[^2]: VESA DisplayPort Standard v2.1, §3.5.2 HPD Specification, §3.5.3 MST EDID Handling, §3.6.6 LTTPR Discovery
[^3]: HDMI 2.1b Specification, §10.2 Hot Plug Detect, §10.3 SCDC Registers
[^4]: CTA-861-G/H, Extension Block Structure, HF-VSDB, HDR Static Metadata Block
[^5]: DisplayID Standard v2.0, Section Structure (Header 0x20, Use Case, Block Tag)
[^6]: The Linux Kernel Documentation - Kernel Mode Setting (KMS) & DRM Connector/EDID, kernel.org
[^7]: ddcutil Documentation - Command detect & display detection, ddcutil.com
[^8]: MCCS (Monitor Control Command Set) Standard v2.2a, VESA.org
[^9]: USB Power Delivery Specification 3.1, §6.4 Alternate Mode, §6.5 VDM
[^10]: VESA DP 2.1 CTS Test Specification, EDID Read Test Items

> **注意**：VESA/HDMI/USB-IF 完整規格多需會員或 NDA 取得。本文僅依公開資訊撰寫，實作時請對照手上 NDA 文件與官方標準 PDF。
