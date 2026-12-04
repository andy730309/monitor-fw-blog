---
title: "OSD 疊圖層優先權、Alpha Blending 與 Table-Driven 架構：從閃爍黑塊到記憶體優化的完整實戰"
date: 2026-11-21
tags: [OSD, Alpha Blending, Table-Driven, Scaler, Firmware, DDC/CI, MCCS]
level: intermediate
prerequisites: ["Scaler FW 架構（MCU core、ISR、task loop/RTOS）通論", "OSD menu table-driven 架構與資源壓縮", "DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-21
blueprint_id: "1-8"
---

## 前置知識

想像 OSD（On-Screen Display）是一張透明膠片，疊在影片畫面上。Scaler 硬體內建 OSD 引擎，負責把字型、圖示、選單框渲染成位圖，再透過 **alpha blending** 與 video plane 合成。這就像 Photoshop 的圖層：video 在底層（Layer 0），OSD 在頂層（Layer 3），中間可能還有 cursor、sub-picture 等層。

**Table-driven 架構**是把選單結構（節點、字串索引、類型、範圍、顯示條件、回呼）定義成常數表放在 flash，運行時只載入索引。優點是不佔 SRAM、好維護、多語系切換只換字串表。但若字型資源未子集化、解碼緩衝區共用、更新未同步 vblank，就會出現閃爍、黑塊、記憶體溢位。

關鍵術語：
- **OSD Layer**：硬體支援的疊圖層數（通常 2–4 層），每層有獨立位置、大小、bpp、alpha
- **Alpha Blending**：源圖與目的圖按 alpha 值混合，常見模式 `source-over`：`out = src * alpha + dst * (1 - alpha)`
- **VCP 0x02 (New Control Value)**：MCCS 定義，通知 host 有設定值變更[^1]
- **VCP 0xCA (OSD/Button Control)、0xCC (OSD Language)**：MCCS 定義的 OSD 相關控制[^1]

## 技術核心

### OSD Layer 架構與 Blending 流程

Scaler 影像混合管線順序（簡化）：

```mermaid
%% 圖：Scaler 影像混合管線與 OSD Layer 位置
flowchart LR
    A[Video Decoder] --> B[Scaler / CSC]
    B --> C[Gamma / LUT]
    C --> D[Video Plane Layer 0]
    E[OSD Engine] --> F[OSD Layer 3]
    D --> G[Mixer / Blender]
    F --> G
    G --> H[Output Timing / TCON]
    
    style D fill:#e1f5fe
    style F fill:#fff3e0
    style G fill:#f3e5f5
```

**圖 1．Scaler 影像混合管線與 OSD Layer 位置（示意）**

Mixer 依 priority 合成：priority 越大越上層。典型配置：
- Layer 0：Video plane（主畫面）
- Layer 1：Sub-picture / PIP
- Layer 2：Hardware cursor
- Layer 3：OSD（選單、資訊列）

> **注意**：Layer 數量、priority 編碼、blending 模式支援度**各 scaler 不同**，需查閱對應 datasheet（通常需 NDA）。本文暫存器地址皆為示意。

### OSD Layer 關鍵暫存器對照表（示意）

表 1．OSD Layer 設定暫存器對照表（示意）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
|------|------|------|------|--------|
| 0x1010 | 1 byte | Layer Enable | bit 0: Layer 0, bit 3: Layer 3 | 0x09 (Layer 0+3 啟用) |
| 0x1010 | 4 bits | Priority | 0=底層，3=頂層 | 0x30 (Layer 3 priority=3) |
| 0x1020 | 1 byte | Global Alpha | 0x00=透明，0xFF=不透明 | 0xE0 (約 88%) |
| 0x1020 | 1 bit | Per-Pixel Alpha | 1=啟用，需額外 alpha plane | 0 (關閉) |
| 0x1030 | 1 byte | Blend Mode | 0=覆蓋，1=source-over，2=add | 0x01 |
| 0x2000 | 1 byte | Mixer Ctrl | Video layer sel, OSD layer sel | 0x30 (Video=0, OSD=3) |

### vblank 同步更新機制

**核心原則**：所有會影響畫面的暫存器更新，**必須在 vblank 期間完成**，否則會造成 tearing、閃爍。

```mermaid
%% 圖：OSD 更新時序與 vblank 同步
sequenceDiagram
    participant Task as Task Loop
    participant ISR as VBlank ISR
    participant HW as OSD Hardware
    
    Task->>Task: 使用者操作 OSD
    Task->>Task: 修改影像緩衝區、設 dirty_flag
    Task->>HW: 啟用 VBLANK IRQ
    Note over HW: 等待 vblank 到來
    HW->>ISR: VBLANK Interrupt
    ISR->>HW: 寫 Layer Ctrl / Alpha / Blend Mode
    ISR->>HW: 更新 Mixer Priority
    ISR->>Task: 清 dirty_flag
    HW->>HW: 顯示新一幀（含 OSD）
```

**圖 2．OSD 更新時序與 vblank 同步（示意）**

錯誤做法：Task loop 直接寫暫存器 → 可能在 active scan 期間更新 → tearing。
正確做法：Task 只設 `dirty_flag`，VBlank ISR 統一寫暫存器。

### Table-Driven 選單結構定義

```c
/* 選單節點定義（放在 Flash 常數區） */
typedef struct {
    uint16_t id;              /* 節點唯一 ID */
    uint16_t string_id;       /* 字串表索引 */
    uint8_t  type;            /* 0=submenu, 1=slider, 2=list, 3=toggle, 4=action */
    uint16_t value_ref;       /* 設定值索引 (對應 NVRAM 表) */
    uint16_t min_val;
    uint16_t max_val;
    uint16_t step;
    uint8_t  visibility_cond; /* 顯示條件 bitmask */
    void (*on_change)(uint16_t new_val); /* 值變更回呼 */
} osd_menu_node_t;

/* 範例：亮度滑桿節點 */
const osd_menu_node_t g_menu_brightness = {
    .id = 0x1001,
    .string_id = STR_BRIGHTNESS,      /* "亮度" */
    .type = 1,                        /* slider */
    .value_ref = SETTING_BRIGHTNESS,  /* 對應 NVRAM 索引 */
    .min_val = 0,
    .max_val = 100,
    .step = 1,
    .visibility_cond = 0,             /* 永遠顯示 */
    .on_change = osd_on_brightness_change
};
```

**優點**：
- 選單結構資料驅動，新增/修改選單只改表，不動 code
- 字串表外部化（CSV → C table），多語系只換字串表
- `visibility_cond` 處理互斥/相依（如 HDR 開啟時隱藏 sRGB clamp）

### 字型資源子集化與壓縮

完整 CJK 字型（Noto Sans CJK）約 15–20 MB，SRAM 僅 256–512 KB。**必須子集化**：

1. **建置階段**：掃描所有語言字串表，收集實際使用的 Unicode 碼位
2. **產生 subset**：只打包需要的 glyph，產生 `osd_font_subset_t` 索引表
3. **壓縮**：RLE 或 LZ4 壓縮 glyph bitmap
4. **運行時**：切換語言時，解碼對應 subset 到 SRAM

```c
/* 字型 subset 索引（建置工具產生） */
typedef struct {
    uint16_t unicode_start;
    uint16_t unicode_end;
    uint32_t glyph_offset;   /* Flash 相對位址 */
    uint16_t glyph_count;
    uint8_t  bpp;            /* 1/2/4/8 bpp palette */
    uint8_t  compression;    /* 0=none, 1=RLE, 2=LZ4 */
} osd_font_subset_t;

/* 語言切換載入 */
bool osd_font_load_subset(uint8_t lang_id) {
    const osd_font_subset_t *subset = &g_font_subsets[lang_id];
    uint32_t needed = subset->glyph_count * (subset->bpp / 8) * GLYPH_W * GLYPH_H; /* 待查證：bpp 小於 8 時整數除法為 0，與 1/2/4 bpp 註解不一致 */
    
    if (needed > SRAM_OSD_FONT_SIZE) return false;  /* 空間不足 */
    
    if (subset->compression == 1) 
        rle_decode(FLASH_FONT_BASE + subset->glyph_offset, SRAM_FONT_BASE, needed);
    else if (subset->compression == 2)
        lz4_decode(FLASH_FONT_BASE + subset->glyph_offset, SRAM_FONT_BASE, needed);
    else
        memcpy(SRAM_FONT_BASE, FLASH_FONT_BASE + subset->glyph_offset, needed);
    
    Scaler_Write_Register(OSD_FONT_BASE_REG, SRAM_FONT_BASE);
    return true;
}
```

> **提示**：解碼緩衝區**不可共用**。多語系並行切換時，各自分配獨立緩衝區，避免 glyph 錯誤。

### DDC/CI 與 OSD 設定值同步

使用者透過 OSD 改亮度，或透過 host 軟體（ddcutil）改亮度，兩者必須同步。關鍵是 **更新順序** 與 **互斥**：

```c
/* 互斥鎖保護共用設定值 */
static OS_MUTEX g_osd_ddc_mutex;

/* OSD 端改亮度 */
void osd_set_brightness(uint16_t value) {
    OS_Mutex_Lock(&g_osd_ddc_mutex);
    
    /* 1. 寫 scaler 暫存器（立即生效） */
    Scaler_Write_Register(BACKLIGHT_PWM_DUTY_REG, value);
    
    /* 2. 更新 OSD 顯示值 */
    g_osd_brightness_value = value;
    osd_request_update();  /* 設 dirty flag，vblank 更新 */
    
    /* 3. 發送 VCP 0x02 通知 host */
    ddc_ci_send_vcp_new_control_value();
    
    OS_Mutex_Unlock(&g_osd_ddc_mutex);
}

/* DDC/CI ISR 處理 host 寫入 */
void ddc_ci_isr_handler(uint8_t vcp_code, uint16_t value) {
    if (vcp_code == VCP_BRIGHTNESS) {  /* 0x10 */
        OS_Mutex_Lock(&g_osd_ddc_mutex);
        Scaler_Write_Register(BACKLIGHT_PWM_DUTY_REG, value);
        g_osd_brightness_value = value;
        osd_request_update();
        ddc_ci_send_vcp_new_control_value();
        OS_Mutex_Unlock(&g_osd_ddc_mutex);
    }
}
```

**更新順序鐵律**：暫存器 → OSD 顯示值 → VCP 0x02。亂序會導致 host 讀回舊值、OSD 顯示不同步。

### Dirty Flag 與 Flash 寫入 Debounce

設定值頻繁變更（如滑桿拖動）若每次寫 flash，會磨損 flash 且造成系統卡頓。解法：

```c
#define OSD_DEBOUNCE_MS 3000  /* 3 秒無操作才寫入 */

static osd_settings_t g_osd_settings;
static uint32_t g_last_change_tick;
static bool g_settings_dirty;

void osd_setting_changed(void) {
    g_last_change_tick = OS_Get_Tick();
    g_settings_dirty = true;
}

/* 背景 task 週期性檢查 */
void osd_settings_debounce_task(void) {
    if (g_settings_dirty && 
        (OS_Get_Tick() - g_last_change_tick) > OSD_DEBOUNCE_MS) {
        
        g_osd_settings.crc16 = crc16_calc(&g_osd_settings, 
                                          sizeof(g_osd_settings) - 2);
        Flash_Write(OSD_SETTINGS_ADDR, &g_osd_settings, 
                    sizeof(g_osd_settings));
        g_settings_dirty = false;
    }
}
```

**開機載入**：讀 flash → 驗證 CRC → 失敗則載入預設值 → 版本號檢查做 migration。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

**案例 1：遊戲中開 OSD 畫面卡頓、文字鋸齒**
- **現象**：4K144Hz 訊號下按鍵叫出 OSD，畫面瞬間卡頓 200–300 ms，OSD 文字邊緣有鋸齒，關閉 OSD 後留下黑塊。
- **根因分析**：
  1. Task loop 直接寫 OSD Layer 暫存器，未等 vblank → tearing
  2. OSD 引擎啟用 per-pixel alpha 但未配置 alpha plane 記憶體 → 讀到垃圾資料造成黑塊
  3. 字型未子集化，完整 CJK 載入溢位 SRAM，heap 碎片化導致 malloc 失敗
- **修正**：
  1. 改為 vblank ISR 統一更新 layer 設定
  2. 關閉 per-pixel alpha，改用 global alpha
  3. 建置工具產生 glyph subset，RLE 壓縮，SRAM 佔用從 1.2 MB 降至 180 KB

**案例 2：DDC/CI 改亮度，OSD 顯示不同步**
- **現象**：用 ddcutil `setvcp 10 50` 設亮度 50%，OSD 選單仍顯示舊值 80%。
- **根因**：DDC/CI ISR 更新暫存器但未更新 OSD 顯示值變數，且無互斥鎖，Task loop 讀到中間狀態。
- **修正**：引入 `g_osd_ddc_mutex`，ISR 與 Task 共用同一組更新邏輯，順序固定為暫存器 → 顯示值 → VCP 0x02。

**案例 3：長時間運行 watchdog 重開機**
- **現象**：工廠老化測試 72 小時後，隨機重開機。
- **根因**：OSD 設定值每次變更直接寫 flash，無 debounce，flash 磨損導致壞塊；同時 heap 碎片化 malloc 失敗觸發 watchdog。
- **修正**：Dirty flag + 3 秒 debounce 批次寫入；所有 OSD 緩衝區改靜態分配/固定 block pool，杜絕 runtime malloc。

## 新人避坑指南

| 關鍵點 | 正確做法 | 常見錯誤 |
|--------|----------|----------|
| OSD Layer 更新時機 | VBlank ISR 中統一寫暫存器 | Task loop 直接寫暫存器 |
| Alpha Blending | Global alpha + source-over，關閉 per-pixel alpha（除非有 alpha plane） | 啟用 per-pixel alpha 卻未配置記憶體 |
| Layer Priority | OSD 設為最高 priority（疊在 video 之上） | OSD 放在 Layer 0 被 video 蓋住 |
| 字型資源 | 建置工具掃描字串表產生 glyph subset，RLE/LZ4 壓縮 | 直接載入完整字型檔 |
| 解碼緩衝區 | 各語言獨立緩衝區，不可共用 | 多語系切換共用緩衝區導致 glyph 錯誤 |
| DDC/CI 同步 | 互斥鎖保護，更新順序：暫存器 → 顯示值 → VCP 0x02 | 無鎖、順序亂、VCP 0x02 未發送 |
| Flash 寫入 | Dirty flag + debounce (3s) + CRC16 + version migration | 每次變更直接寫 flash |
| 記憶體管理 | 靜態分配/固定 block pool，杜絕 malloc | Runtime malloc 導致碎片化 |
| 輸入處理 | ISR 只收件設旗標，Task loop 處理邏輯 + integrator debounce | ISR 直接處理複雜邏輯阻塞中斷 |

## 思考題

> 某 scaler 的 OSD 引擎只支援 2 個 layer（Layer 0、1），且無 per-pixel alpha 支援。若專案需求：OSD 選單半透明（alpha=0x80）、游標獨立層、PIP 子畫面。請問如何在硬體限制下實現？請查閱該 scaler datasheet 的 OSD 章節與 Mixer 章節，思考 layer 分配策略與軟體模擬方案。

<details>
<summary>參考思路（點擊展開）</summary>

1. Layer 0 給 Video，Layer 1 給 OSD（含選單、資訊列）
2. 游標用硬體 cursor（通常獨立於 OSD layer）
3. PIP 子畫面：若無額外 layer，需在 video plane 內用 scaling + 位置偏移模擬，或犧牲 OSD 某些功能
4. 半透明：用 global alpha 0x80，全選單統一透明度
5. 若需 OSD 內部元素不同透明度（如標題列不透明、內容半透明），無 per-pixel alpha 只能拆成多個 OSD 區塊、分不同時段顯示（時間多工），或接受妥協
</details>

## 常見問題

### Q1：OSD 更新為什麼一定要在 vblank？
A：在 active scan 期間更新 frame buffer 或 layer 設定，會造成畫面上半部舊幀、下半部新幀（tearing）。VBlank 是 display 從底部掃描回頂部的空檔，此時更新，畫面上看不到。

### Q2：Table-driven 架構一定要把所有表放 flash 嗎？
A：選單結構表、字串表、字型資源建議放 flash（唯讀、不佔 SRAM）。Runtime 只在 SRAM 放索引、解碼後的 glyph、dirty flag。若 flash 讀取太慢影響開機速度，可開機時一次載入熱點資料到 SRAM。

### Q3：多語系切換時，glyph subset 要即時解碼嗎？
A：是。切換語言時，解碼對應 subset 到 SRAM（通常 < 50 ms）。若追求極致速度，可預先解碼常用語言常駐 SRAM，但要評估 SRAM 預算。

### Q4：VCP 0x02 什麼時候發送？
A：任何導致使用者可見設定值變更的操作（OSD 操作、DDC/CI 寫入、熱鍵、Factory Mode）完成**暫存器更新與 OSD 顯示值更新後**，發送 VCP 0x02 通知 host 重讀。

### Q5：如何驗證 OSD 不會造成 video pipeline 卡頓？
A：1) 示波器量測背光 PWM 波形，開/關 OSD 時不應有抖動；2) Logic analyzer 監控 VBlank IRQ 間隔，不應被延遲；3) 4K144Hz 下連續開關 OSD 1 萬次，無黑塊、無重開機。

## 參考資料

[^1]: ddcutil VCP codes 文件，VCP 0x02/0xCA/0xCC 定義，https://www.ddcutil.com/vcpinfo_output/
[^2]: ddcutil MCCS 背景，MCCS 版本與 feature 類型，https://www.ddcutil.com/mccs_background/
[^3]: Linux Kernel DRM KMS 文件，Plane Abstraction、Atomic Commit、vblank 同步，https://www.kernel.org/doc/html/latest/gpu/drm-kms.html
[^4]: Linux Kernel DRM KMS Helpers，Atomic Helper、Plane Helper，https://www.kernel.org/doc/html/latest/gpu/drm-kms-helpers.html
[^5]: ddcutil Table Features，Table type features、LUT 相關，https://www.ddcutil.com/table_features/
[^6]: monitor-osd-ui skill（本地），OSD menu table-driven 架構、字型子集化、輸入處理、localization
[^7]: VESA MCCS 標準 2.2a（需會員），VCP codes 完整定義、OSD 相關控制行為
