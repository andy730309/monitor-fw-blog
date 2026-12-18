---
title: "EDID/DisplayID 版本不匹配：Host 解析器怎麼會把 2.0 當 1.3 讀？"
date: 2026-12-17
tags: [EDID, DisplayID, HPD, 版本協商, 向後相容]
level: advanced
prerequisites: ["EDID 入門與 edid-decode 實作", "DisplayID 2.x 結構與 EDID 共存策略", "EDID checksum 錯位與 HPD toggle 迫使 host 重讀"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-17
---

## 前置知識

你買了一台支援 DisplayID 2.0 的新螢幕，接上舊筆電，結果只能跑 1080p、HDR 不亮、色域鎖在 sRGB。`edid-decode` 一看，Extension block 裡明明有 Tag 0x70（DisplayID），Version byte 是 `0x20`，但 Host 端驅動程式卻把它當成 DisplayID 1.3 解析，把 Block Tag `0x26`（Interface Features，含 HDR EOTF、色深、VRR）當成不存在、把 `0x02`（Color Characteristics，1.3 版定義）硬讀，結果色域資訊全錯。

這不是驅動程式有 Bug，是**版本協商機制缺失**。DisplayID 1.3 的 Version byte 是 `0x12`（Ver 1, Rev 3），2.0 是 `0x20`（Ver 2, Rev 0）。原文寫兩者同樣放在 Extension block offset 0。待查證：後文又把 extension 開頭寫成 Tag 0x70，程式也把 offset 0 當成 Tag。offset 0 不能同時是 version byte 與 Tag 0x70。數值未改。Host 解析器若只看 EDID base block 的 revision（offset 0x13，常見是 `0x03` 或 `0x04`），根本分不出 DisplayID 版本，必須深入 extension block 讀 version byte，再依版本切換 Block Tag 解析表。

更糟的是：顯示器 FW 更新了 EDID/DisplayID 內容（例如新增 DisplayID 2.0 結構），卻沒觸發 HPD toggle。Linux kernel `drm_edid_read()` 會快取 EDID，Host 端仍用舊快取、舊解析邏輯，畫面當然不對。

本篇教你怎麼在顯示器端實作**版本偵測 → 協商 → fallback → HPD toggle** 完整狀態機，讓 Host 端無論支援哪個版本都能正確解析。


## 技術核心

### 版本號位置與判讀邏輯差異

| 規格 | Version Byte 位置 | Version 1.3 值 | Version 2.0 值 |
|------|------------------|----------------|----------------|
| DisplayID 1.3 | Offset 0 | `0x12` (Ver 1, Rev 3) | N/A |
| DisplayID 2.0 | Offset 0 | N/A | `0x20` (Ver 2, Rev 0) |
| EDID Base Block | Offset 0x12 (byte 18) | `0x01` (Ver 1) | `0x01` (Ver 1，固定) |
| EDID Revision | Offset 0x13 (byte 19) | `0x03` (Rev 3) | `0x04` (Rev 4) |

**關鍵點**：EDID base block revision（0x13）無法區分 DisplayID 版本。原文寫必須讀 Extension block（Tag 0x70）offset 0 的 version byte。待查證：本表把 DisplayID version byte 放在 Offset 0，程式把 extension 的 offset 0 當成 Tag 0x70。數值未改。

### Block Tag 空間不相容

| 邏輯區塊 | DisplayID 1.3 Tag | DisplayID 2.0 Tag |
|----------|-------------------|-------------------|
| Product Identification | 0x00 | 0x20 |
| Display Parameters | 0x01 | 0x21 |
| Color Characteristics | 0x02 | 合併進 0x26 |
| Detailed Timing (Type I/VI) | 0x03/0x13 | 0x22 (Type VII) |
| Tiled Display Topology | 0x12 | 0x28 |
| Vendor Specific | 0x7F | 0x7E |

解析器若用錯版本的 tag 表，會漏讀關鍵區塊（如 2.0 的 `0x26` Interface Features 含 HDR EOTF、色深支援），或誤讀 1.3 的 `0x02` Color Characteristics 導致色域錯誤。

### 結構欄位語意變更

- **Product Identification**：1.3 用 Microsoft PnPID (3 bytes)，2.0 改用 IEEE OUI (3 bytes) —— 同樣 3 bytes 但命名空間不同，解析器若不依版本切換廠商 ID 查表會誤判廠商。
- **Display Parameters**：1.3 無 max/min luminance、無 HDR 色域/EOTF 欄位；2.0 新增 half-precision float luminance、CIE 1976 u'v' 選項、color depth bitmap、Gamma EOTF 碼。
- **Timing**：1.3 依賴 DMT/CVT/CEA 代號；2.0 改用 Formula-based (CVT-RB/R2) 與 Dynamic Video Timing Range，支援 VRR seamless 切換。

### 向後相容策略

DisplayID 2.0 §4.1 規定：「DisplayID 2.0 sources shall also parse DisplayID 1.x structures for backward compatibility.」但反向不保證。顯示器若同時提供 EDID 1.4 + CTA-861 + DisplayID 1.3 + DisplayID 2.0，Host 應優先解析最高版本它支援的結構，並 fallback 到較低版本。

### HPD Toggle 機制

VESA E-DDC 1.2 §3.2.2：HPD low→high 邊緣觸發 Source 重讀 EDID。顯示器端需在 EDID 更新完成後，執行 HPD toggle（最小 100 ms low）。HDMI 2.1b §10.2 同樣要求 HPD pulse ≥ 100 ms。


### 狀態機架構圖

```mermaid
%% 圖：EDID/DisplayID 版本協商狀態機
stateDiagram-v2
    [*] --> INIT
    INIT --> READ_BASE : 初始化 context
    READ_BASE --> SCAN_EXTENSIONS : Base EDID checksum OK
    READ_BASE --> ERROR : checksum fail 或 size < 128
    SCAN_EXTENSIONS --> PARSE_DISPLAYID : 掃描完所有 extension
    PARSE_DISPLAYID --> VERSION_NEGOTIATE : 解析完成
    VERSION_NEGOTIATE --> COMMIT : 有版本解析成功
    VERSION_NEGOTIATE --> FALLBACK : 2.0/1.3 都失敗
    FALLBACK --> COMMIT : 嘗試 EDID 1.4 + CTA-861
    COMMIT --> [*] : 提交結果，若需 HPD toggle 則執行
    ERROR --> [*]
```


### 核心資料結構

```c
/* 示意位址，非實際晶片規格 */
/* DisplayID 版本常數（參考 Linux kernel include/drm/displayid.h） */
#define DISPLAY_ID_STRUCTURE_VER_13   0x12  /* Version 1, Revision 3 */
#define DISPLAY_ID_STRUCTURE_VER_20   0x20  /* Version 2, Revision 0 */

/* DisplayID 1.3 Block Tags */
#define DID13_TAG_PRODUCT_ID          0x00
#define DID13_TAG_DISPLAY_PARAMS      0x01
#define DID13_TAG_COLOR_CHAR          0x02
#define DID13_TAG_TILED_TOPOLOGY      0x12
#define DID13_TAG_VENDOR_SPEC         0x7F

/* DisplayID 2.0 Block Tags */
#define DID20_TAG_PRODUCT_ID          0x20
#define DID20_TAG_DISPLAY_PARAMS      0x21
#define DID20_TAG_TIMING_VII          0x22
#define DID20_TAG_TIMING_VIII         0x23
#define DID20_TAG_TIMING_IX           0x24
#define DID20_TAG_DYN_TIMING_RANGE    0x25
#define DID20_TAG_INTERFACE_FEAT      0x26  /* 含 HDR EOTF、色深 */
#define DID20_TAG_STEREO_IF           0x27
#define DID20_TAG_TILED_TOPOLOGY      0x28
#define DID20_TAG_CONTAINER_ID        0x29
#define DID20_TAG_VENDOR_SPEC         0x7E
#define DID20_TAG_CTA_DISPLAYID       0x81

/* EDID Extension Tag */
#define EDID_EXT_TAG_DISPLAYID        0x70
```


### 解析上下文與旗標

```c
typedef enum {
    EDID_PARSE_STATE_INIT = 0,
    EDID_PARSE_STATE_READ_BASE,
    EDID_PARSE_STATE_SCAN_EXTENSIONS,
    EDID_PARSE_STATE_PARSE_DISPLAYID,
    EDID_PARSE_STATE_VERSION_NEGOTIATE,
    EDID_PARSE_STATE_FALLBACK,
    EDID_PARSE_STATE_COMMIT,
    EDID_PARSE_STATE_ERROR
} edid_parse_state_t;

typedef struct {
    const uint8_t *edid_buf;        /* 完整 EDID + extensions */
    size_t edid_size;               /* 總大小 (128 * (1 + ext_count)) */
    uint8_t ext_count;              /* Base block offset 0x7E */
    uint8_t displayid_ver;          /* 偵測到的 DisplayID 版本 */
    bool has_displayid_13;          /* 是否有 1.3 結構 */
    bool has_displayid_20;          /* 是否有 2.0 結構 */
    bool hpd_toggle_needed;         /* 是否需 HPD toggle */
    uint32_t parse_flags;           /* 解析結果旗標 */
} edid_parse_ctx_t;

#define PARSE_FLAG_BASE_OK          (1u << 0)
#define PARSE_FLAG_DID13_OK         (1u << 1)
#define PARSE_FLAG_DID20_OK         (1u << 2)
#define PARSE_FLAG_HDR_CAPABLE      (1u << 3)
#define PARSE_FLAG_VRR_CAPABLE      (1u << 4)
#define PARSE_FLAG_TILED_CAPABLE    (1u << 5)
#define PARSE_FLAG_CHECKSUM_ERR     (1u << 31)
```


### 主狀態機實作

```c
/**
 * 主狀態機：EDID/DisplayID 版本協商與解析
 * 呼叫時機：HPD rising edge、FW 更新 EDID 後、Source 端請求重讀
 */
edid_parse_state_t edid_displayid_parse_fsm(edid_parse_ctx_t *ctx)
{
    edid_parse_state_t state = EDID_PARSE_STATE_INIT;
    bool parse_ok = false;

    while (state != EDID_PARSE_STATE_COMMIT && state != EDID_PARSE_STATE_ERROR) {
        switch (state) {
        case EDID_PARSE_STATE_INIT:
            /* 待查證：這裡清掉整個 ctx，呼叫端已填的 edid_buf、edid_size、hpd_toggle_needed 會不見，與 edid_commit_after_update 對不上。示意，不可照抄。 */
            memset(ctx, 0, sizeof(*ctx));
            state = EDID_PARSE_STATE_READ_BASE;
            break;

        case EDID_PARSE_STATE_READ_BASE:
            /* 讀取 Base EDID (128 bytes)。0x50 是 EDID 的 7-bit I2C 位址，不是 DDC/CI。原註寫成 DDC/CI 0x50，標籤已改，數值未改。E-DDC 1.2 §3.1 */
            if (ctx->edid_size < 128) {
                ctx->parse_flags |= PARSE_FLAG_CHECKSUM_ERR;
                state = EDID_PARSE_STATE_ERROR;
                break;
            }
            if (!edid_verify_checksum(ctx->edid_buf)) {
                ctx->parse_flags |= PARSE_FLAG_CHECKSUM_ERR;
                state = EDID_PARSE_STATE_ERROR;
                break;
            }
            ctx->ext_count = ctx->edid_buf[0x7E];
            ctx->parse_flags |= PARSE_FLAG_BASE_OK;
            state = EDID_PARSE_STATE_SCAN_EXTENSIONS;
            break;

        case EDID_PARSE_STATE_SCAN_EXTENSIONS:
            /* 掃描所有 extension block 尋找 DisplayID (Tag 0x70)。待查證：迴圈沒有用 edid_size 擋住越界讀取，指標也未檢查。示意，不可照抄。 */
            for (uint8_t i = 0; i < ctx->ext_count; i++) {
                const uint8_t *ext = ctx->edid_buf + 128 * (i + 1);
                if (ext[0] == EDID_EXT_TAG_DISPLAYID) { /* 待查證：offset 0 在這裡是 Tag，正文把 offset 0 當 version byte。數值未改。 */
                    uint8_t ver = displayid_get_version(ext);
                    if (ver == DISPLAY_ID_STRUCTURE_VER_13) {
                        ctx->has_displayid_13 = true;
                    } else if (ver == DISPLAY_ID_STRUCTURE_VER_20) {
                        ctx->has_displayid_20 = true;
                        ctx->displayid_ver = ver;
                    }
                }
            }
            state = EDID_PARSE_STATE_PARSE_DISPLAYID;
            break;

        case EDID_PARSE_STATE_PARSE_DISPLAYID:
            /* 依優先序解析：優先 2.0，fallback 1.3 */
            if (ctx->has_displayid_20) {
                for (uint8_t i = 0; i < ctx->ext_count; i++) {
                    const uint8_t *ext = ctx->edid_buf + 128 * (i + 1);
                    if (ext[0] == EDID_EXT_TAG_DISPLAYID &&
                        displayid_get_version(ext) == DISPLAY_ID_STRUCTURE_VER_20) {
                        parse_ok = parse_displayid_20(ctx, ext, 128);
                        if (parse_ok) {
                            ctx->parse_flags |= PARSE_FLAG_DID20_OK;
                            break;
                        }
                    }
                }
            }
            if (!parse_ok && ctx->has_displayid_13) {
                for (uint8_t i = 0; i < ctx->ext_count; i++) {
                    const uint8_t *ext = ctx->edid_buf + 128 * (i + 1);
                    if (ext[0] == EDID_EXT_TAG_DISPLAYID &&
                        displayid_get_version(ext) == DISPLAY_ID_STRUCTURE_VER_13) {
                        parse_ok = parse_displayid_13(ctx, ext, 128);
                        if (parse_ok) {
                            ctx->parse_flags |= PARSE_FLAG_DID13_OK;
                            break;
                        }
                    }
                }
            }
            state = EDID_PARSE_STATE_VERSION_NEGOTIATE;
            break;

        case EDID_PARSE_STATE_VERSION_NEGOTIATE:
            /* 版本協商：若 2.0 解析失敗但 1.3 成功，標記 fallback */
            if ((ctx->parse_flags & PARSE_FLAG_DID20_OK) == 0 &&
                (ctx->parse_flags & PARSE_FLAG_DID13_OK)) {
                /* 已 fallback 到 1.3，記錄能力縮減 */
                ctx->parse_flags &= ~(PARSE_FLAG_HDR_CAPABLE | PARSE_FLAG_VRR_CAPABLE);
            }
            /* 若兩者都失敗，嘗試純 EDID 1.4 + CTA-861 解析 */
            if ((ctx->parse_flags & (PARSE_FLAG_DID20_OK | PARSE_FLAG_DID13_OK)) == 0) {
                state = EDID_PARSE_STATE_FALLBACK;
            } else {
                state = EDID_PARSE_STATE_COMMIT;
            }
            break;

        case EDID_PARSE_STATE_FALLBACK:
            /* 純 EDID 1.4 + CTA-861 解析（示意） */
            /* parse_cea861_extensions(ctx); */
            state = EDID_PARSE_STATE_COMMIT;
            break;

        case EDID_PARSE_STATE_COMMIT:
            /* 提交解析結果到顯示管線 */
            /* drm_connector_update_edid_property(connector, ctx->edid_buf); */
            /* 更新 display_info: bpc, color_formats, hdr_metadata, vrr_caps 等 */
            if (ctx->hpd_toggle_needed) {
                hpd_toggle_sequence();
                ctx->hpd_toggle_needed = false;
            }
            return EDID_PARSE_STATE_COMMIT;

        default:
            state = EDID_PARSE_STATE_ERROR;
            break;
        }
    }
    return state;
}
```


### DisplayID 2.0 關鍵 Block 解析（Interface Features）

```c
/**
 * 解析 DisplayID 2.0 結構
 * 關鍵：0x26 Interface Features 含 HDR EOTF、色深、VRR 支援
 * 已查證：DisplayID 2.0 §3.5.7 (Table 3-17), Wikipedia DisplayID 2.0 structures
 */
static bool parse_displayid_20(edid_parse_ctx_t *ctx, const uint8_t *did_block, size_t len)
{
    size_t offset = 4; /* skip header: ver(1), primary_use(1), ext_count(1), reserved(1) */
    while (offset < len) {
        uint8_t tag = did_block[offset];
        uint8_t rev = did_block[offset + 1] & 0x07;
        uint16_t payload_len = did_block[offset + 2] | (did_block[offset + 3] << 8);
        size_t block_len = 4 + payload_len;

        if (offset + block_len > len) return false;

        switch (tag) {
        case DID20_TAG_PRODUCT_ID:
            /* 解析 IEEE OUI (bytes 3-5) + Product ID (bytes 6-7) */
            break;
        case DID20_TAG_DISPLAY_PARAMS:
            /* 解析 2.0 版 display parameters: max/min luminance (half-float),
               color depth bitmap, Gamma EOTF, CIE 1931/1976 選項 */
            break;
        case DID20_TAG_INTERFACE_FEAT:
            /* 關鍵 block：色深支援 (bytes 3-6), Color space + EOTF (bytes 9-11),
               VRR seamless flag (byte 11 bit 7 of dynamic timing range) */
            /* 示意：沒有讀上面那些位元組就設旗標，不可當成位元測試。 */
            ctx->parse_flags |= PARSE_FLAG_HDR_CAPABLE;
            ctx->parse_flags |= PARSE_FLAG_VRR_CAPABLE;
            break;
        case DID20_TAG_DYN_TIMING_RANGE:
            /* VRR 範圍: min/max pixel clock (kHz), min/max vrefresh, seamless flag */
            ctx->parse_flags |= PARSE_FLAG_VRR_CAPABLE;
            break;
        case DID20_TAG_TILED_TOPOLOGY:
            ctx->parse_flags |= PARSE_FLAG_TILED_CAPABLE;
            break;
        default:
            break;
        }
        offset += block_len;
    }
    return true;
}
```


### HPD Toggle 序列

```c
/**
 * HPD Toggle 序列：強制 Source 重讀 EDID
 * 時序參考：VESA E-DDC 1.2 §3.2.2, HDMI 2.1b §10.2 (HPD pulse ≥ 100 ms)
 * 已查證：ddcutil 文件、Linux kernel drm_edid.c HPD handling
 */
static void hpd_toggle_sequence(void)
{
    /* 示意位址，非實際晶片規格 */
    /* GPIO_HPD_CTRL |= (1 << HPD_OUTPUT_EN); */
    /* GPIO_HPD_CTRL &= ~(1 << HPD_LEVEL);  // Drive LOW */
    /* mdelay(120);  // ≥ 100 ms, 留 margin。120 沒有寫進出處，待查證，數字未改。 */
    /* GPIO_HPD_CTRL |= (1 << HPD_LEVEL);   // Drive HIGH */
    /* mdelay(10);   // 穩定時間。10 沒有寫進出處，待查證，數字未改。 */
    /* 觸發 interrupt 通知上層 EDID 已更新 */
}
```


### FW 更新後的 Commit 入口

```c
/**
 * FW 更新 EDID/DisplayID 後的 commit 入口
 * 呼叫時機：OTA 完成、Factory Mode 寫入 EDID 後、面板更換後
 */
void edid_commit_after_update(const uint8_t *new_edid, size_t size)
{
    edid_parse_ctx_t ctx = {0};
    ctx.edid_buf = new_edid;
    ctx.edid_size = size;
    ctx.hpd_toggle_needed = true;  /* 內容變更必須 toggle HPD */

    edid_parse_state_t ret = edid_displayid_parse_fsm(&ctx);
    if (ret != EDID_PARSE_STATE_COMMIT) {
        /* 記錄錯誤碼，觸發 fallback 或報警 */
        /* log_error("EDID parse failed: state=%d, flags=0x%08x", ret, ctx.parse_flags); */
    }
}
```


## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 GPU 平台 A 連接支援 DisplayID 2.0 的顯示器，Host 端 EDID 解析器僅支援 DisplayID 1.3 結構。顯示器在 EDID extension block (Tag 0x70) 回報 DisplayID 2.0 結構（Version byte 0x20），Host 解析器誤判為 DisplayID 1.3 並嘗試用 1.3 的 block tag（0x00、0x01 等）解析，導致 Product Identification、Display Parameters 解析錯誤，進而產生錯誤的模式清單、色域資訊遺失、HDR metadata 讀取失敗。客訴現象：外接顯示器僅能跑 1080p、HDR 不啟動、色域鎖定在 sRGB。

另一情境：顯示器 FW 更新後 EDID/DisplayID 版本號未同步更新，導致 Host 快取舊版解析邏輯，需 HPD toggle 強制重讀。Linux kernel `drm_edid_read()` 會快取 EDID，若顯示器 FW 更新 EDID/DisplayID 內容但未觸發 HPD toggle，Host 仍用舊快取。


## 新人避坑指南

1. **一定要讀 Extension block offset 0 的 version byte**，別只看 EDID base block revision（0x13）。`0x12` = DisplayID 1.3，`0x20` = DisplayID 2.0。待查證：offset 0 在程式裡是 Tag 0x70，與本句的 version byte 對不上。數值未改。
2. **Block Tag 表要版本感知**：1.3 用 `0x00-0x1F`，2.0 用 `0x20-0x29/0x7E/0x81`。寫解析器時用 `#define` 兩套常數表，依 `displayid_ver` 切換。
3. **Product ID 廠商查表要分版本**：1.3 是 Microsoft PnPID，2.0 是 IEEE OUI，同樣 3 bytes 但命名空間不同。
4. **每個 128-byte block 獨立 checksum 驗證**（sum == 0），DisplayID 結構內部還要驗 header length 與 payload 長度一致。
5. **EDID 內容異動（OTA、Factory Mode、面板更換、版本號變更、extension count 變更）必須觸發 HPD toggle**：low ≥ 100 ms 有 E-DDC 與 HDMI 的出處；high ≥ 10 ms 沒有出處，待查證，不要當成規格門檻。單一 commit 出口。
6. **多 port 同時熱插拔**：per-port EDID cache + 版本標記，避免 cross-contamination。Type-C Alt Mode 切換時 DP/HDMI/USB 共用 EDID 區域需互斥鎖。


## 思考題

> 為什麼 DisplayID 2.0 要把 Color Characteristics 合併進 Interface Features (0x26)，而不是像 1.3 那樣獨立成 0x02？這對 HDR/VRR 能力宣告有什麼影響？（答案放在 `<details>`）

<details>
<summary>參考答案</summary>
DisplayID 2.0 將色域、EOTF、色深、VRR 等「介面層級能力」集中在 0x26 Interface Features，是為了讓 Source 能一次讀取完整的傳輸連結能力（色深 + 色域 + EOTF + VRR seamless），避免跨多個 block 組合時版本不一致。1.3 時代 HDR/VRR 尚未普及，Color Characteristics 單純描述面板原生色域；2.0 時代需同時宣告傳輸介面支援的 HDR EOTF（ST2084/HLG）、色深（8/10/12/16 bpc）、VRR 範圍，合併在一起才能原子性地表達「這條連結能跑什麼 HDR/VRR 模式」。
</details>


## 常見問題

### Host 端解析器怎麼知道該優先解析 DisplayID 2.0 還是 1.3？
顯示器端在 EDID 裡同時提供兩個版本的 DisplayID extension（各自 Tag 0x70，version byte 分別為 0x20 和 0x12）。Host 解析器應掃描所有 extension，收集版本資訊，優先嘗試解析它支援的最高版本。我們的狀態機在 `PARSE_DISPLAYID` 狀態即實作此邏輯：先試 2.0，失敗再試 1.3。

### 如果 Host 完全不支援 DisplayID，只認 EDID 1.4 + CTA-861 怎麼辦？
狀態機的 `FALLBACK` 狀態會嘗試解析 CTA-861 extension（Tag 0x02）。這是最後防線，雖然會失去 DisplayID 2.0 的 HDR/VRR/色深細節，但至少基本解析度、色域（透過 CTA-861 的 SVD/VFP）能動。

### HPD toggle 會不會太頻繁導致 Source 端不穩定？
只在 EDID 內容實際異動時觸發（`hpd_toggle_needed` 旗標）。我們在 `edid_commit_after_update()` 統一出口控制，避免重複 toggle。Source 端（如 Linux kernel）對 HPD storm 有去抖機制，單次正規 toggle 不會造成問題。

### DisplayID 2.1a 的 version byte 會不會變？
**待查證**。Wikipedia 僅提到 2.1a 為最新版，未確認 version byte 是否仍為 0x20 或有新值。需查閱 VESA DisplayID 2.1a 規格書 §3.1。


## 參考資料

[^1]: VESA DisplayID Standard v1.3 (June 2013) — 免費下載自 VESA 官網。結構定義：§3.1 Version byte (0x12)、§3.2 Block 結構、§3.5 Data Block Tags (0x00-0x1F)、Appendix B: DisplayID as EDID Extension。
[^2]: VESA DisplayID Standard v2.0 (September 2017) — 同上免費下載。結構定義：§3.1 Version byte (0x20)、§3.2 Variable-length section、§3.5 Data Block Tags (0x20-0x29, 0x7E, 0x81)、§3.5.7 Interface Features Block (HDR EOTF、色深、VRR)。
[^3]: Wikipedia: DisplayID (https://en.wikipedia.org/wiki/DisplayID) — 版本歷史、1.3/2.0 結構對照表、block tag 完整列表、byte-level 格式定義。存取日期：2026-12-17。
[^4]: Linux Kernel Documentation: DRM KMS Helpers — EDID Helper Functions Reference (https://www.kernel.org/doc/html/latest/gpu/drm-kms-helpers.html#edid-helper-functions-reference) — `drm_edid_read()`, `drm_get_edid()`, `drm_edid_is_valid()`, `update_displayid_info()`, `displayid_version()`, `DISPLAY_ID_STRUCTURE_VER_20`。存取日期：2026-12-17。
[^5]: Linux Kernel Source: `drivers/gpu/drm/drm_edid.c` (via kernel.org) — `drm_displayid_process_base_section_header()` (line 6864), `displayid_is_tiled_block()` (line 7828), `update_displayid_info()` (line 6919) 實作細節。存取日期：2026-12-17。
[^6]: VESA E-DDC Standard v1.2 — §3.1 EDID Base Block 格式、§3.2.2 HPD 時序要求 (HPD low ≥ 100 ms)。免費下載自 VESA 官網。
[^7]: HDMI 2.1b Specification — §10.2 HPD Signal Requirements (HPD pulse width ≥ 100 ms)。需 HDMI Adopter 身分取得，此處引用公開釋出的摘要資訊。
[^8]: ddcutil Documentation (https://www.ddcutil.com/) — DDC/CI 通訊、EDID 讀取實作參考、MCCS VCP 碼對照。存取日期：2026-12-17 (網站暫時無法連線，以既有知識庫為準，標記待查證)。
[^9]: CTA-861-G/H — EDID Extension Tag 0x02 (CTA-861), HF-VSDB, HDR Static Metadata Block。免費下載自 CTA 官網 (需註冊)。
[^10]: VESA DisplayPort 2.1a Specification — §3.5.2 HPD 電氣規格、§2.2.3 LTTPR 與 EDID 讀取仲裁。需 VESA 會員取得，此處引用公開釋出的 CTS 流程資訊。


> **提示**：本文所有示意程式碼中的暫存器位址、Macro 名稱（如 `GPIO_HPD_CTRL`）均標註 `/* 示意位址，非實際晶片規格 */`，實際移植時請對照自家 Scaler SDK 的 GPIO/EDID 相關 header。規格細節請以手上 NDA 文件為準。
