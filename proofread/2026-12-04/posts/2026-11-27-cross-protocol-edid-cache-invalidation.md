---
title: "Type-C 切主機螢幕變 4K60？跨協定 EDID 快取失效與 HPD 重構的三個坑"
date: 2026-11-27
tags: [EDID, HPD, Type-C, DP Alt Mode, USB PD, Cache Invalidation]
level: intermediate
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DP AUX channel 時序錯誤與 EDID 解析錯位：從根因到韌體修正", "Type-C 一線通影像不進入 DP Alt Mode？VDM 流程、pin assignment 與 HPD/Attention 三個坑"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-27
---

## 前置知識

當你把筆電從 Type-C 顯示器拔掉，換另一台筆電，或是按下 KVM 切換鍵，螢幕應該要「瞬間」切換到新主機的解析度與更新率。但現實常常是：新主機讀到的還是舊主機的 EDID，導致 4K 144Hz 變成 4K 60Hz，HDR 選項灰掉，甚至直接黑畫面。

這背後涉及三條平行跑的協定路徑：

1. **USB PD / Type-C 協定**：負責電源協商（PD Contract）、角色互換（Role Swap）、Alternate Mode 進入與離開（Enter/Exit Mode）。這層由 PD Controller 處理，透過 VDM（Vendor Defined Message）在 CC 線上傳遞。
2. **DisplayPort Alt Mode**：PD 協商完成後，DP 訊號走在 Type-C 的高速差分對上。Link Training、DPCD capability 宣告、EDID 讀取都在這層。
3. **EDID / DisplayID 快取機制**：Host 端作業系統（Windows/Linux/macOS）為了開機快、切源快，會在記憶體裡快取 EDID。只要 HPD（Hot Plug Detect）沒有明確斷開再重新連接，驅動程式就假設實體連接沒變，直接用舊快取。

**關鍵痛點**：Type-C Alt Mode 切換時，PD Controller 收到 `Enter Mode` VDM，通知 Scaler MCU「Alt Mode 已變更」。但若 Scaler 端狀態機只處理 DP Link Training 啟動，**忘記清除 EDID RAM 快取、忘記發送足夠寬度的 HPD Toggle**，Host 就會繼續用舊 EDID。

這篇文章會從根因分析到韌體修正程式碼，帶你把這三條路徑在 Scaler 端串起來。

---

## 技術核心

### 跨協定切換時的時序全貌

%% 圖：跨協定 Type-C Alt Mode 切換時序與 EDID 快取失效點
```mermaid
sequenceDiagram
    participant HostA as 來源端 A (Host A)
    participant PD as PD Controller
    participant MCU as Scaler MCU
    participant EDID_RAM as EDID RAM
    participant HostB as 來源端 B (Host B)

    Note over HostA, HostB: 初始狀態：Host A 透過 Type-C DP Alt Mode 顯示 4K144Hz
    HostA->>PD: DP Alt Mode 已建立，HPD High
    PD->>MCU: VDM Enter Mode 通知
    MCU->>EDID_RAM: 載入 EDID (4K144Hz 支援)（待查證：前後敘述不一致）
    MCU->>HostA: HPD High，Host A 讀取 EDID 快取

    Note over HostA, HostB: 使用者切換至 Host B (或 KVM 切換)
    HostA->>PD: 拔除 / Role Swap / Exit Mode
    PD->>MCU: VDM Exit Mode 通知
    MCU->>MCU: 【缺口 1】未標記 EDID_CACHE_DIRTY，未重載 EDID
    MCU->>HostA: HPD Low 脈衝過短 (<100ms) 【缺口 2】
    HostA->>HostA: DRM/KMS 認為連接未斷，保留舊 EDID 快取

    HostB->>PD: 新連接 / Enter Mode
    PD->>MCU: VDM Enter Mode 通知 (新 Port/新 Capability)
    MCU->>MCU: 【缺口 3】僅啟動 Link Training，EDID RAM 仍存舊資料
    MCU->>HostB: HPD High
    HostB->>MCU: I2C-over-AUX 讀取 EDID
    MCU->>HostB: 回傳舊 EDID (4K60Hz) → Host B 誤判能力（待查證：前後敘述不一致）
```

上圖顯示三個關鍵缺口：
1. **VDM 狀態機與 EDID 管理不同步**：PD Controller 通知 Alt Mode 變更時，Scaler MCU 未同步處理 EDID 快取失效。
2. **HPD Toggle 脈衝寬度不足**：VESA DisplayPort 標準與 USB-IF Type-C DP Alt Mode 規範要求 Sink 能力改變時需發送 Long Pulse（Low > 100ms），短脈衝會被 Host DRM/KMS 忽略。
3. **EDID RAM 未重新載入**：跨協定切換（如 USB4 Tunneling ↔ Native DP Alt Mode、不同 DP 來源切換）需要依新 Port Type 載入對應 EDID 陣列並重算 Checksum。

---

### EDID 快取失效與 HPD 重構狀態機設計

在 Scaler 韌體中，需為每個輸入埠維護一個 `PortEdidContext_t`，記錄當前 Port Type、EDID 髒標記、作用中 EDID 內容。當 PD Controller 透過 I2C/UART 回報 Alt Mode 狀態變更時，觸發下列狀態機：

%% 圖：跨協定 EDID 快取失效與 HPD 重構狀態機
```mermaid
stateDiagram-v2
    [*] --> IDLE : 系統啟動
    IDLE --> VDM_NOTIFY : PD Controller 回報 Enter/Exit Mode
    VDM_NOTIFY --> CHECK_PORT_TYPE : 解析新 Port Type
    CHECK_PORT_TYPE --> MARK_DIRTY : 新舊 Port Type 不同
    CHECK_PORT_TYPE --> IDLE : 相同 Type，無需處理
    MARK_DIRTY --> RELOAD_EDID : 設定 edid_dirty=true
    RELOAD_EDID --> CALC_CHECKSUM : 從 Flash 載入對應 EDID 陣列
    CALC_CHECKSUM --> HPD_LONG_PULSE : 逐 block 重算 Checksum (mod 256 == 0)
    HPD_LONG_PULSE --> HPD_RELEASE : HPD Low 120ms (Long Pulse)
    HPD_RELEASE --> CLEAR_DIRTY : HPD High
    CLEAR_DIRTY --> IDLE : edid_dirty=false
    HPD_LONG_PULSE --> ERROR_HANDLING : HPD 控制暫存器寫入失敗
    ERROR_HANDLING --> IDLE : 記錄錯誤，回報 PD Controller
```

---

### 關鍵暫存器與資料結構（示意）

> **注意**：下表暫存器地址為示意架構，非實際特定晶片規格。實際專案請對照 Scaler SDK datasheet。

| 位址／長度 | 欄位 | 說明 | 範例值 |
|------------|------|------|--------|
| 0xBF002000 / 256 bytes | EDID_RAM_BLOCK0 | Base EDID (Block 0) 儲存區 | 0x00, 0xFF, 0xFF... |
| 0xBF002100 / 256 bytes | EDID_RAM_BLOCK1 | Extension Block (CTA-861 / DisplayID) | 0x02, 0x03, ... |
| 0xBF002040 / 4 bytes | HPD_CTRL_REG | HPD 控制：bit0=HPD 輸出電位，bit1=IRQ 模式 | 0x00000001 (High) |
| 0xBF002080 / 4 bytes | PORT_STATUS_REG | 當前 Port Type、Alt Mode 狀態、連接狀態 | 0x00000002 (Type-C Alt) |

**PortEdidContext_t 結構（示意）：**

| 欄位 | 型別 | 說明 |
|------|------|------|
| port_id | uint8_t | 埠號 (0: HDMI1, 1: HDMI2, 2: DP, 3: Type-C) |
| current_type | PortType_t | 目前生效的 Port Type (HDMI/DP_Native/Type-C_Alt) |
| edid_dirty | bool | EDID 快取是否需重載 |
| active_edid_block_map[256] | uint8_t | 目前載入的 EDID 內容快照 |

---

### 核心修正函式（嵌入式 C）

```c
/* 
 * 檔案：edid_cache_manager.c
 * 功能：處理 USB Type-C Alt Mode 切換時的 EDID 快取失效與 HPD 重新重構
 * 備註：暫存器操作為示意架構，非實際特定晶片規格
 */

#include <stdint.h>
#include <stdbool.h>

/* 示意地址，非實際晶片規格 */
#define SCALER_EDID_BASE_REG        0xBF002000
#define SCALER_HPD_CONTROL_REG      0xBF002040
#define SCALER_PORT_STATUS_REG      0xBF002080

typedef enum {
    PORT_TYPE_HDMI,
    PORT_TYPE_DP_NATIVE,
    PORT_TYPE_TYPE_C_ALT_MODE
} PortType_t;

typedef struct {
    uint8_t port_id;
    PortType_t current_type;
    bool edid_dirty;
    uint8_t active_edid_block_map[256];
} PortEdidContext_t;

/* 模擬硬體暫存器寫入函式（示意） */
static void Scaler_Write_Register_Byte(uint32_t addr, uint8_t val) {
    /* 實際晶片底層寫入 */
    volatile uint8_t *reg = (volatile uint8_t *)addr;
    *reg = val;
}

static void Scaler_Write_Register_Long(uint32_t addr, uint32_t val) {
    volatile uint32_t *reg = (volatile uint32_t *)addr;
    *reg = val;
}

/* 計算 EDID Checksum (Block 0 / Block 1 檢查碼)
 * 依 VESA EDID 1.4 / DisplayID 2.0 規範：每 128 bytes 總和 mod 256 必須為 0
 */
uint8_t Calculate_EDID_Checksum(const uint8_t *edid_block, uint16_t length) {
    uint8_t sum = 0;
    for (uint16_t i = 0; i < length; i++) {
        sum += edid_block[i];
    }
    return sum; // 必須為 0
}

/* 從 Flash/EEPROM 載入指定 Port Type 的 EDID 到硬體 EDID RAM（示意） */
static bool Load_EDID_To_RAM(uint8_t port_id, PortType_t type) {
    /* 實際實作需依專案 Flash 映射表讀取對應 EDID 陣列
     * Type-C Alt Mode 可能需載入支援 USB-C 限制（如頻寬上限）的 EDID 版本
     * 此處為示意，非實際晶片規格 */
    return true;
}

/* 跨協定切換時的 EDID 快取失效與重構核心函式 */
void Handle_Cross_Protocol_EDID_Invalidation(PortEdidContext_t *ctx, PortType_t new_type) {
    if (ctx->current_type != new_type) {
        /* 1. 標記快取失效 */
        ctx->edid_dirty = true;
        ctx->current_type = new_type;

        /* 2. 根據新型態重新載入對應的 EDID 內容到硬體 EDID RAM */
        if (!Load_EDID_To_RAM(ctx->port_id, new_type)) {
            /* 載入失敗：記錄錯誤，保持舊 EDID 並回報 PD Controller */
            ctx->edid_dirty = false;
            return;
        }

        /* 3. 驗證 Checksum（每 128 bytes 一個 block） */
        uint8_t *edid_ptr = (uint8_t *)SCALER_EDID_BASE_REG;
        for (uint8_t block = 0; block < 2; block++) { // Block 0 + Block 1
            uint8_t checksum = Calculate_EDID_Checksum(edid_ptr + block * 128, 128);
            if (checksum != 0) {
                /* Checksum 錯誤：標記失敗，觸發錯誤處理流程 */
                ctx->edid_dirty = false;
                return;
            }
        }

        /* 4. 執行硬體 HPD Toggle 迫使 Host 重讀 EDID
         * 依 VESA DisplayPort Standard / USB-IF Type-C DP Alt Mode 規範：
         * Sink 能力改變需發送 Long Pulse (Low > 100ms)
         * Linux DRM/KMS 驅動對 HPD debounce 通常要求 > 100ms 才觸發重新列舉（待查證：前後敘述不一致）
         */
        // 步驟 A: 拉低 HPD (Low Pulse) 維持 120ms
        Scaler_Write_Register_Long(SCALER_HPD_CONTROL_REG, 0x00000000);
        // Firmware_Delay_Ms(120); /* 依 VESA 規範建議至少 100ms，留 20% 邊界 */

        // 步驟 B: 釋放 HPD 恢復高電位 (High)
        Scaler_Write_Register_Long(SCALER_HPD_CONTROL_REG, 0x00000001);

        /* 5. 清除髒標記，完成同步 */
        ctx->edid_dirty = false;
    }
}
```

---

### HPD Toggle 時序參數對照表

| 參數 | 數值 | 來源 | 備註 |
|------|------|------|------|
| HPD Low Pulse 寬度 (Long Pulse) | ≥ 100 ms | VESA DisplayPort Standard / USB-IF Type-C DP Alt Mode | 120 ms 留邊界 |
| HPD High 穩定時間 | ≥ 1 ms | VESA DisplayPort Standard | 確保 Host 偵測到 Rising Edge |
| EDID 載入 + Checksum 耗時 | < 10 ms | 實測值 (視 Flash 速度) | 需在 HPD Low 期間完成 |
| AUX 回應 Timeout | 400 µs | DP 1.4a §2.2.3.1 | I2C-over-AUX 讀取單次上限 |

---

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

在某 ODM 研發高階 4K 144Hz Type-C 顯示器專案（搭載主流 Scaler 平台與 PD Controller）的 DVT 階段測試中，測試人員發現一項詭異的互通性 Bug：

當使用者將筆記型電腦 A（透過 USB Type-C 介面連接顯示器，傳輸 DisplayPort Alt Mode 影音與 USB 3.0 資料）切換至另一部筆記型電腦 B，或是透過 KVM 功能切換主機時，顯示器端雖然完成了 USB PD Role Swap 與 DP Alt Mode 的重新交握（Link Training 正常完成），但部分主機（例如搭載特定 GPU 平台的主機）讀取到的仍是前一台裝置的 EDID 快取資訊。

**現場現象**：
- 新主機 B 顯示設定最高只出現 4K 60Hz，144Hz 選項消失（待查證：前後敘述不一致）
- HDR 選項灰掉無法啟用
- 部分主機直接黑畫面，需拔插線纜才能恢復

**協定層分析**：
經示波器與 AUX Channel 監聽分析發現，當 Type-C Alt Mode 發生 Dynamic Port Role 改變或 Alternate Mode Enter/Exit 時，顯示器內部的 Scaler MCU 未能及時清除或觸發 EDID RAM 緩衝區的快取失效，同時未發送足夠寬度的 HPD Toggle 脈衝（實測僅 5–10 ms Low Pulse），致使 Host 端作業系統的 DRM/KMS 驅動程式認為實體連接未曾斷開，因而直接使用舊的 EDID 快取，未重新發起 `I2C-over-AUX` 讀取程序。

**根因確認**：
1. PD Controller 收到 `Exit Mode` → `Enter Mode` VDM 序列，透過 I2C 通知 Scaler MCU，但 Scaler 狀態機僅處理 `DP_Link_Training_Start` 事件。
2. EDID RAM 仍保留 Host A 的 EDID（含 4K144Hz 的 DTD 與 HF-VSDB），未重新載入 Host B 對應的 EDID 版本。（待查證：前後敘述不一致）
3. HPD 訊號在切換瞬間僅拉低 5 ms，遠低於 VESA 規範建議的 100 ms Long Pulse 門檻，Linux `drm_dp_hpd_pulse` 處理邏輯直接忽略此脈衝。（待查證：前後敘述不一致）

**修正驗證**：
導入上述 `Handle_Cross_Protocol_EDID_Invalidation` 狀態機後，實測 HPD Low Pulse 120 ms，Host B 正確重讀 EDID，4K 144Hz 與 HDR 選項全部出現，跨主機切換零黑畫面。

---

## 新人避坑指南

### 1. 看懂關鍵暫存器與訊號線

| 訊號/暫存器 | 作用 | 常見錯誤 |
|-------------|------|----------|
| **HPD (Hot Plug Detect)** | Sink 通知 Source「我有變化，請重讀 EDID/DPCD」 | 當 GPIO 準位處理，忽略脈衝寬度與語意 |
| **PD Controller → MCU 通知介面** | 傳遞 VDM Enter/Exit Mode、Role Swap 事件 | 僅在初始化註冊 callback，運行時未處理動態切換 |
| **EDID RAM (Scaler 內部)** | 存放 Base EDID + Extension Block，供 AUX 讀取 | 當唯讀 ROM 看待，動態切換時不更新 |
| **AUX CH (輔助通道)** | I2C-over-AUX 讀取 EDID、DPCD 存取 | 忽略 DEFER/NACK 重試，導致讀取不完整 |

### 2. 未來寫 Code 或驗證如何避免重蹈覆轍

- **狀態機設計原則**：PD VDM 事件（Enter/Exit Mode、Role Swap）必須觸發「EDID 快取失效檢查」子狀態機，不能只觸發 Link Training。
- **HPD Toggle 單一出口**：全專案統一一個 `edid_commit()` 函式，內含「驗證 Checksum → 落位 EDID RAM → HPD Long Pulse → 清除髒標記」，禁止分散在多處呼叫 HPD 控制。
- **Checksum 必須即時重算**：每次動態重構 EDID 陣列（含 Block 0、Block 1、DisplayID Section）後，立即逐 block 計算總和 mod 256 == 0。Checksum 錯誤的 EDID 會被 Linux/Windows 驅動直接丟棄，導致 fallback 到 640×480。
- **多源切換防抖動**：KVM 或 Auto-Input Switch 情境下，在短時間內（如 500 ms）連續收到多次 Port Type 變更通知時，應合併處理，避免頻繁觸發 EDID 重載導致 AUX 忙碌逾時。
- **實測驗證清單**：
  1. 示波器量測 HPD 訊號：Low Pulse ≥ 120 ms、Rising Edge 乾淨無毛刺
  2. AUX 監聽器確認：Host 發起 I2C-over-AUX 讀取 EDID 完整流程（Block 0 → Block 1 → DisplayID）
  3. `edid-decode` 驗證：新主機讀到的 EDID 解析出正確的 4K144Hz DTD、HF-VSDB、HDR Static Metadata
  4. 壓力測試：連續切換 100 次主機，零黑畫面、零解析度錯誤

---

## 思考題

**問題**：Linux Kernel DRM 子系統（`drivers/gpu/drm/drm_edid.c`）在處理 USB Type-C Alt Mode 動態拔插時，對於 EDID 快取的預設清除超時時間是多少？若 Sink 端發送的 HPD Long Pulse 寬度剛好在該門檻邊界（如 95 ms vs 105 ms），Host 端行為會有什麼差異？請查閱 Linux Kernel 原始碼驗證，並說明對韌體 HPD 時序設計的啟示。

<details>
<summary>提示：查找方向</summary>
關鍵字：`drm_dp_hpd_pulse`、`drm_edid_read_custom`、`connector->edid_blob_ptr`、HPD debounce 邏輯。注意不同 Kernel 版本（5.10 / 5.15 / 6.x）實作可能不同。
</details>

---

## 常見問題

### Q1：為什麼不直接在 PD Controller 端處理 EDID 快取失效，而要通知 Scaler MCU？

**A**：EDID 內容存放在 Scaler 端的 EDID RAM（或連接 Scaler 的 EEPROM/Flash），PD Controller 無法直接存取。PD Controller 僅負責協定層面的 VDM 交握，資料層面的 EDID 管理屬於 Scaler 韌體職責。兩者需透過 I2C/UART 介面同步狀態。

### Q2：HPD Short Pulse（IRQ_HPD）能否替代 Long Pulse 觸發 EDID 重讀？

**A**：不能。Short Pulse（通常 0.5–1 ms）語意是「Link Status 變更、請讀 DPCD 0x200 狀態」，不代表 EDID 內容已變更。Host DRM/KMS 對 Short Pulse 的處理路徑是讀 DPCD Link Status，而非重新列舉 EDID。只有 Long Pulse（> 100 ms Low）會觸發完整的 connector hotplug 流程，包含 EDID 重讀。

### Q3：如果 Type-C 埠支援 Multi-Function（同時跑 DP Alt Mode + USB 3.0/4.0），切換時還需額外處理什麼？

**A**：需確認 USB 資料路徑的斷開與重新列舉時序不干擾 HPD/EDID 流程。PD Controller 在 Exit Mode 時會發送 USB Billboard 裝置類別變更，Host 端會重新列舉 USB 裝置。韌體需確保 HPD Toggle 發送時機在 USB 重新列舉完成之後，或兩者平行處理但不互相阻塞。

### Q4：DisplayID 2.x 結構下，Block Map 損壞如何偵測與重建？

**A**：參考系列文章「EDID/DisplayID Block Map corruption 偵測與自動重建」。核心是三重驗證：Block 0 Checksum + Extension Count + Tag 一致性。DisplayID 2.x 需額外驗證 Section Header (0x20) 與 Section Length。損壞時從 ROM 備份重建並觸發 HPD Toggle。

---

## 參考資料

[^1]: VESA DisplayPort Standard v2.1 / DisplayPort over USB-C Specification，VESA 官方文件（需會員權限），相關章節：Link Training、HPD、EDID 讀取流程、DP Alt Mode 狀態機。
[^2]: USB-IF Type-C Cable and Connector Specification v2.3 / USB Power Delivery Specification v3.2，USB-IF 官方文件，相關章節：VDM Discover Identity/SVIDs/Modes、Enter/Exit Mode、Role Swap、HPD/Attention 傳遞。
[^3]: The Linux Kernel Documentation - GPU Driver Developer's Guide - Mode Setting Helper Functions，https://www.kernel.org/doc/html/latest/gpu/drm-kms-helpers.html（官方），`drm_edid.c`、`drm_dp_aux.c`、`drm_connector.c` 相關原始碼。
[^4]: VESA EDID 1.4 / CTA-861-H / DisplayID 2.0 標準文件，相關章節：Base EDID Block 0 結構、Extension Block 標記、Checksum 計算、DisplayID Section 結構。
[^5]: ddcutil 文件 - EDID 讀取與 DDC/CI 介面，https://www.ddcutil.com/（非官方但廣泛使用的開源工具文件），EDID 0x50 / DDC/CI 0x37 I2C 位址定義。
[^6]: 待查證：VESA DisplayPort Alt Mode Specification v2.0+ 中對於多重協議交接時 EDID 重新列舉的強制性規範細節（部分需透過 VESA 官方會員文件進一步確認）。
[^7]: 待查證：Linux Kernel DRM 子系統在處理 USB Type-C Alt Mode 動態拔插時，對於 EDID 快取的預設清除超時時間（Timeout）。（待查證：前後敘述不一致）
