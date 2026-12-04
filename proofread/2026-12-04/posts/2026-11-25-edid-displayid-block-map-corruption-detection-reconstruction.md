---
title: "EDID/DisplayID Block Map Corruption 偵測與自動重建：從認證失敗到韌體修復"
date: 2026-11-25
tags: [EDID, DisplayID, Block Map, Corruption Detection, HPD, DP CTS, Checksum]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析 EDID 每個欄位", "DisplayID 2.x 結構與 EDID 共存策略", "EDID/DisplayID Block 0 checksum 錯位與 HPD toggle 迫使 host 重讀"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-25
---

## 前置知識

想像 EDID 是顯示器的「身分證」，host（GPU）每次插上線就會讀這張身分證來決定要送什麼解析度、更新率、色彩格式。身分證不只一頁——Block 0 是基本資料，後面可能跟著好幾頁 extension（CTA-861 的 timing、DisplayID 的 4K144 timing 等）。Block Map 就是這張身分證的「目錄頁」，告訴 host「第 2 頁是 CEA extension、第 3 頁是 DisplayID」。

如果目錄頁寫錯了（Block Map tag 與實際頁面不符），或某頁的 checksum 算錯，host 讀到的資料就是垃圾——輕則解析度降級，重則黑畫面。更糟的是，如果 FW 自己都沒發現 corruption，host 也不會知道，直接用錯誤資料跑。

本篇要教你的，是怎麼在 FW 端偵測這些 corruption，以及偵測到後怎麼自動重建 EDID，讓 host 重新讀到正確資料。

## 技術核心

### EDID Block Map 結構

EDID 1.4（VESA E-EDID A2）[^1] 定義了 Block Map 的結構：

- Block 0 byte 0x7E = Extension Block Count（N）。N = 0 表示無 extension；N ≥ 2 時 Block 1 必須是 Block Map（tag 0xF0）。
- Block Map byte 0 = 0xF0（tag），byte 1–126 = 各 extension block 的 tag（依儲存順序），byte 127 = checksum。
- 每個 128-byte block 的 checksum = 所有 byte 相加 mod 256 = 0。

```mermaid
%% 圖：EDID Block Map 結構
graph TD
    B0["Block 0 (Base EDID)<br/>byte 0x7E = N (extension count)"]
    BM["Block 1 (Block Map)<br/>byte 0 = 0xF0<br/>byte 1-126 = extension tags<br/>byte 127 = checksum"]
    E1["Block 2 (Extension)<br/>byte 0 = tag (e.g. 0x02 CEA)"]
    E2["Block 3 (Extension)<br/>byte 0 = tag (e.g. 0x70 DisplayID)"]
    B0 -->|"N >= 2"| BM
    BM -->|"tag[1] = 0x02"| E1
    BM -->|"tag[2] = 0x70"| E2
```

### Corruption 偵測：三重驗證

```c
/* 示意地址，非實際晶片規格 */

/* 1. Block 0 checksum */
static bool validate_block0(const uint8_t *blk) {
    uint8_t sum = 0;
    for (int i = 0; i < 128; i++) sum += blk[i];
    return (sum == 0);
}

/* 2. Extension count 與實際 block 數量一致 */
static bool validate_ext_count(const edid_mgr_t *m) {
    uint8_t actual = 0;
    for (int i = 1; i <= 255; i++) {
        if (m->blocks[i].valid) actual++;
        else break;  /* 必須連續 */
    }
    return (m->block_count == actual);
}

/* 3. Block Map tag 一致性 */
static bool validate_block_map(const edid_mgr_t *m) {
    if (m->block_count < 2) return true;
    const uint8_t *bm = m->blocks[1].data;
    if (bm[0] != 0xF0) return false;  /* tag 必須是 0xF0 */
    for (int i = 1; i <= 126; i++) {
        if (bm[i] == 0x00) continue;  /* padding */
        if (i + 1 > m->block_count) return false;
        if (m->blocks[i+1].data[0] != bm[i]) return false;  /* tag 不符 */
    }
    /* Block Map checksum */
    uint8_t sum = 0;
    for (int i = 0; i < 128; i++) sum += bm[i];
    return (sum == 0);
}
```

### DisplayID 2.0 Section 結構與驗證

DisplayID 2.0 section header（128-byte block）[^2][^3]：

| 位址 | 欄位 | 說明 |
|---|---|---|
| 0 | Version | 0x20（DisplayID 2.0） |
| 1 | Section Size | data block 的 byte 數（0–251） |
| 2 | Product Type + Ext Count | bits 2:0 = product type；bits 7:3 = extension count |
| 3 | Checksum | sum(bytes[1..checksum_pos]) mod 256 = 0（待查證：前後敘述不一致） |
| 4..(4+n-1) | Data Blocks | tag + revision/length + payload |
| 4+n | Checksum | section checksum（待查證：前後敘述不一致） |

```c
/* 示意地址，非實際晶片規格 */

/* DisplayID section checksum 驗證 */
static bool validate_displayid_section(const uint8_t *sec) {
    uint8_t size = sec[1];
    uint8_t cpos = 4 + size;
    if (cpos > 126) return false;  /* 超範圍 */
    uint8_t sum = 0;
    for (int i = 1; i <= cpos; i++) sum += sec[i];
    return (sum == 0);
}

/* Data block payload 範圍驗證 */
static bool validate_displayid_datablocks(const uint8_t *sec) {
    uint8_t size = sec[1];
    uint8_t off = 0;
    while (off < size) {
        if (sec[4 + off] == 0x00) {
            /* 零填充：剩餘必須全為 0 */
            for (uint8_t i = off; i < size; i++)
                if (sec[4 + i] != 0x00) return false;
            break;
        }
        uint8_t tag = sec[4 + off];
        uint8_t rl = sec[4 + off + 1];
        uint8_t plen = rl & 0x1F;
        uint8_t bsize = 2 + plen;
        if (off + bsize > size) return false;  /* 超出 section */
        off += bsize;
    }
    return true;
}
```

### 自動重建流程

```mermaid
%% 圖：EDID corruption 偵測與自動重建流程
flowchart TD
    A["edid_check_and_reconstruct()"] --> B{"Block 0 checksum OK?"}
    B -->|No| R["從 ROM 備份重建"]
    B -->|Yes| C{"Extension count 一致?"}
    C -->|No| R
    C -->|Yes| D{"Block Map tag 一致?"}
    D -->|No| R
    D -->|Yes| E{"所有 ext checksum OK?"}
    E -->|No| R
    E -->|Yes| OK["EDID_STATUS_OK"]
    R --> F["載入 ROM known-good EDID"]
    F --> G["重新計算所有 checksum"]
    G --> H["重新生成 Block Map"]
    H --> I{"驗證重建結果?"}
    I -->|Pass| J["HPD toggle (long pulse)"]
    I -->|Fail| K["EDID_STATUS_FAILED"]
    J --> L["EDID_STATUS_RECONSTRUCTED"]
```

```c
/* 示意地址，非實際晶片規格 */

/* 從 ROM 備份重建 */
static bool reconstruct_from_rom(edid_mgr_t *m) {
    /* 1. 載入 ROM known-good EDID */
    for (int i = 0; i <= m->block_count; i++)
        memcpy(m->blocks[i].data, m->backup_rom[i], 128);

    /* 2. 重新計算所有 checksum */
    for (int i = 0; i <= m->block_count; i++) {
        uint8_t sum = 0;
        for (int j = 0; j < 127; j++) sum += m->blocks[i].data[j];
        m->blocks[i].data[127] = (uint8_t)(-sum);
    }

    /* 3. 重新生成 Block Map */
    if (m->block_count >= 2) {
        m->blocks[1].data[0] = 0xF0;
        for (int i = 1; i <= 126; i++) {
            if (i + 1 <= m->block_count)
                m->blocks[1].data[i] = m->blocks[i+1].data[0];
            else
                m->blocks[1].data[i] = 0x00;
        }
        /* 重新計算 Block Map checksum */
        uint8_t sum = 0;
        for (int j = 0; j < 127; j++) sum += m->blocks[1].data[j];
        m->blocks[1].data[127] = (uint8_t)(-sum);
    }

    /* 4. 驗證 */
    if (!validate_block0(m->blocks[0].data)) return false;
    if (!validate_block_map(m)) return false;
    if (!validate_ext_count(m)) return false;
    return true;
}
```

### DP CTS 4.2.2.5：EDID Corruption Detection 測試

VESA DP CTS 要求[^6]：Reference Sink 故意寫錯 EDID checksum → toggle IRQ HPD → Source DUT 必須讀取完整 EDID block → 以 fail-safe mode（VGA 640×480@60Hz RGB 18bpp）輸出。

Sink FW 必須在偵測到 corruption 時，不將錯誤 EDID 送給 host，並觸發 HPD 重新協商。如果 FW 只驗證 Block 0 checksum 而忽略 extension block checksum，CTS 測試會失敗。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某機種 DVT 階段送 VESA DP CTS，測試項 4.2.2.5 反覆失敗：Reference Sink 將 EDID checksum 故意寫錯，Source DUT 讀完 EDID 後直接輸出 4K144 而非 fail-safe mode。工程師追查發現，sink FW 的 EDID commit 路徑只驗證 Block 0 checksum，未驗證 extension block checksum 與 block map 一致性。更糟的是，DisplayID 2.0 section 的 extension count 欄位被 OTA 寫入錯誤值，導致 host 讀到不完整的 timing 清單，MP 後黑畫面客訴大量湧入。

**量測現象**：DP CTS 測試中，Source DUT 在 EDID checksum 錯誤時仍輸出 4K144（應為 fail-safe mode）。edid-decode 顯示 Block 2 checksum 錯誤但 FW 未攔截。

**協定層分析**：Block 0 checksum 通過（FW 只驗這個），但 Block 2（CTA-861 extension）checksum 錯誤。FW 的 commit 路徑未驗證 extension block checksum，直接將錯誤 EDID 送給 host。Host 讀到錯誤的 CTA-861 extension，解析出錯誤的 timing，輸出 4K144 而非 fail-safe。

**修正**：加入三重驗證（Block 0 checksum + extension count + Block Map tag 一致性 + 所有 extension checksum），任一失敗即從 ROM 備份重建 EDID，並 HPD toggle 通知 host 重讀（待查證：前後敘述不一致）。

## 新人避坑指南

1. **不要只驗 Block 0 checksum**：Extension block 的 checksum 同樣重要。OTA 或 flash bit flip 可能只損壞 extension block，Block 0 仍合法。
2. **Block Map tag 必須與實際 extension block 一致**：動態重建 EDID 時，如果只更新 extension block 內容但忘記更新 Block Map 的 tag，host 會讀到錯誤的 extension 類型。
3. **Extension block 必須連續**：不可有 gap 或空 block。如果 Block 2 不存在但 Block 3 存在，host 的 block map 解析會錯位。
4. **DisplayID section checksum 從 byte 1 開始**：不是從 byte 0。byte 0 是 version（0x20），不計入 checksum。這是常見的 off-by-one 錯誤。
5. **DisplayID section byte count ≤ 122**：checksum_pos = 4 + size 必須 ≤ 126，否則 checksum 位置超出 128-byte block。
6. **Corruption 後必須 HPD toggle**：重建 EDID 後，如果沒有 HPD toggle，host 不會重新讀取，繼續用舊的（錯誤的）EDID。
7. **ROM 備份必須是唯讀的**：如果 ROM 備份也跟著被 OTA 覆寫，重建就失去意義。將 known-good EDID 存在 flash 的唯讀分區。

## 思考題

DP CTS 4.2.2.5 測試中，Reference Sink 故意寫錯 EDID checksum 後 toggle IRQ HPD。如果 sink FW 的 EDID commit 路徑在 corruption 偵測到時，不是從 ROM 重建，而是直接回傳「EDID 讀取失敗」給 host（不送任何 EDID），host 會怎麼反應？是輸出 fail-safe mode 還是黑畫面？這對 CTS 測試結果有什麼影響？

<details>
<summary>參考方向</summary>
VESA DP CTS 4.2.2.5 要求 Source DUT 在 EDID corruption 時輸出 fail-safe mode（VGA 640×480@60Hz RGB 18bpp）。如果 sink 不送任何 EDID，host 可能無法判斷 fail-safe mode，直接黑畫面或輸出預設 timing。CTS 測試會 fail，因為要求 Source DUT 必須讀取完整 EDID block 並輸出 fail-safe mode。因此 sink FW 必須在 corruption 偵測到時，仍然提供一個合法的（即使是 fail-safe 的）EDID 給 host，或至少確保 host 能進入 fail-safe mode。具體行為需對照 DP CTS 規格書（待查證）。
</details>

## 常見問題

### Q: EDID Block Map 和 DisplayID 的 extension count 有什麼不同？

EDID Block Map 的 extension count（Block 0 byte 0x7E）表示 EDID extension block 的總數（0–255），而 DisplayID 的 extension count（section byte 2 bits 7:3）表示 DisplayID continuation section 的數量（0–31）。兩者是不同層級的概念：EDID Block Map 管理 EDID 的 128-byte block，DisplayID extension count 管理 DisplayID 的 128-byte section。

### Q: 為什麼 DisplayID section checksum 從 byte 1 開始，不包括 byte 0？

byte 0 是 DisplayID version（0x20），這是固定值，不參與 checksum 計算。Checksum 的目的是驗證 data 的完整性，version 欄位是 metadata，不屬於 data。這是 DisplayID 規格的設計選擇（待查證 VESA DisplayID 2.0 規格書原文）。

### Q: ROM 備份的 EDID 和執行時的 EDID 有什麼差異？

ROM 備份是出廠時寫入的 known-good EDID，唯讀，不被 OTA 或 runtime 修改。執行時的 EDID 可能被 OTA 更新或動態重建。當 corruption 偵測到時，從 ROM 備份重建，確保 host 讀到的是出廠驗證過的正確資料。

## 參考資料

1. VESA E-EDID Standard Release A, Rev. 2 (EDID 1.4), September 25, 2006 — https://glenwing.github.io/docs/VESA-EEDID-A2.pdf（非官方鏡像）；官方：https://vesa.org/vesa-standards/。Block Map 結構：Table 2.4（E-EDID High Level Layout）、Table 2.6（Block Map Extension）、Section 2.2.3（EDID Block Map Extension）、byte 0x7E Extension Block Count 定義。
2. VESA DisplayID 2.0 — https://vesa.org/featured-articles/vesa-rolls-out-displayid-version-2-0-standard-to-optimize-plug-and-play-connectivity-for-leading-edge-displays/（VESA 官方公告，2017-11-14）。
3. DisplayID — Wikipedia — https://en.m.wikipedia.org/wiki/DisplayID。DisplayID 2.0 section structure（byte 0 = 0x20、byte 1 = section size、byte 2 = product type + extension count、byte 3 = checksum）、data block types table。（待查證：前後敘述不一致）
4. DisplayID section checksum 驗證 — Rust piaf crate — https://docs.rs/piaf/latest/src/piaf/capabilities/displayid/mod.rs.html。`check_displayid_section()` 函式：checksum_pos = 4 + n，sum(block[1..=checksum_pos]) == 0 mod 256。（待查證：前後敘述不一致）
5. NVIDIA open-gpu-kernel-modules DisplayID 2.0 parser — https://fossies.org/dox/NVIDIA-open-gpu-kernel-modules-610.43.02/nvt__displayid20_8c_source.html。`computeDisplayId20SectionCheckSum()`：sum of all bytes in section mod 256。（待查證：前後敘述不一致）
6. VESA DP CTS EDID Corruption Detection (4.2.2.5) — https://glenwing.github.io/docs/DP-CTS-Link-Layer-1.0.pdf（非官方鏡像）。Test procedure：Reference Sink 設定 incorrect checksum → toggle IRQ HPD → Source DUT 必須讀取完整 EDID block → fail-safe mode（VGA 640×480@60Hz RGB 18bpp）。
7. edid-decode DisplayID sanity checks — https://www.mail-archive.com/linuxtv-commits@linuxtv.org/msg48509.html。DisplayID data block validation（Tag 0x20 Product ID payload length/week range、Tag 0x21 chromaticity range、Tag 0x22 pixel clock max、Tag 0x24 image dimensions/refresh rate max、Tag 0x25 pixel clock/refresh rate range）。
8. VESA DisplayPort CTS Tools for UCD-500 — https://www.unigraf.fi/app/uploads/2023/05/DP-CTS-Tool-Options-for-Unigraf-UCD-500-ver-05-JE.pdf。DisplayID/EDID CTS test references（5.7.1.5 Valid Extension Flag and Checksum、5.7.3.x DisplayID Extension Block Framework Validation）。
9. HDMI Hacking Displays Made Interesting (NCC Group) — https://www.nccgroup.com/media/4dfancrq/_hdmi_-_hacking_displays_made_interesting.pdf。Block Map 規則：VESA block (Block 0) 必要、至少一個 CEA extension block、超過兩個 block 需要 Block Map。
[^1]: VESA E-EDID Standard Release A, Rev. 2 (EDID 1.4), September 25, 2006, Table 2.4 & Table 2.6.
[^2]: VESA DisplayID 2.0, VESA official announcement, November 14, 2017.
[^3]: DisplayID — Wikipedia, https://en.m.wikipedia.org/wiki/DisplayID.
[^6]: VESA DP CTS, EDID Corruption Detection (4.2.2.5), https://glenwing.github.io/docs/DP-CTS-Link-Layer-1.0.pdf.
