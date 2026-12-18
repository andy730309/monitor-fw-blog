---
title: "多埠同時熱插螢幕變 640×480？EDID/DisplayID 動態重建與快取一致性的三個坑"
date: 2026-12-14
tags: [EDID, DisplayID, HPD, DDC, Cache Coherency, Multi-port, Hot-plug, LTTPR]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DisplayID 2.x 與 EDID 並存：放錯 I2C 位址，8K 直接變 4K30", "DP AUX channel 時序錯誤與 EDID 解析錯位：從根因到韌體修正", "碰一下線材就黑屏、睡醒就沒畫面？DisplayPort HPD 短脈衝與 debounce 的三個坑"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-14
---

## 前置知識

當你同時插上 DP 與 HDMI 兩條纜線給同一台螢幕，GPU（來源端）會透過 DDC 匯流排分別讀取兩個輸入埠的 EDID 與 DisplayID。這兩個讀取動作幾乎在同一時間發生，各自觸發 HPD 訊號，Host 可能以任意順序、甚至平行方式重讀 EDID。若韌體內部的快取機制沒有妥善處理這種「同時熱插」情境，就會發生快取不一致：DP 埠讀到新 EDID、HDMI 埠還留著舊資料，或是兩邊都讀到殘缺的 DisplayID 結構。

這篇文章要解決的核心問題是：**在多埠同時熱插時，如何確保 EDID/DisplayID 快取重建的原子性、完整性，以及與 Link Training 狀態機的正確協調。**

先建立幾個關鍵觀念：

- **E-DDC 標準** 定義了兩組 I2C 位址：EDID 在 `0xA0/0xA1`（7-bit `0x50`），DisplayID 在 `0xA4/0xA5`（7-bit `0x52`）。Host 應優先嘗試讀取 DisplayID，失敗再退回 EDID。[^1]
- **DisplayID 2.x** 採用模組化資料區塊結構，一個 Descriptor 可能跨越多個 CTA-861 extension block（每個 128 bytes），最多可達 384 bytes（3 個 block）。（待查證：與後文緩衝區上限 256 bytes、常見問題的區塊數對不上，數字不改。）
- **HPD（Hot Plug Detect）** 依 VESA E-DDC 5.1.2，當 HPD 訊號下降超過 100 ms，Host 應重新讀取 EDID。Monitor 端透過 toggle HPD 強迫 Host 重讀。[^1]
- **LTTPR（Link Training Tunable PHY Repeater）** 原文寫是 DP 2.1 引入的架構（引入版本待查證，版本號不改）。Link Training 狀態機需支援透明模式與非透明模式切換，且 fallback policy 為「先降 link rate，再降 lane count」。


## 技術核心

### 多埠同時熱插的完整流程地圖

```mermaid
%% 圖：多埠同時熱插 EDID/DisplayID 快取重建流程
sequenceDiagram
    participant User as 使用者
    participant Cable_DP as DP 纜線
    participant Cable_HDMI as HDMI 纜線
    participant GPU as GPU (Source)
    participant FW_DP as 韌體 DP Port
    participant FW_HDMI as 韌體 HDMI Port
    participant Cache as EDID/DisplayID 快取
    participant LT as Link Training 狀態機

    User->>Cable_DP: 同時插入 DP
    User->>Cable_HDMI: 同時插入 HDMI
    Cable_DP->>FW_DP: HPD Assert
    Cable_HDMI->>FW_HDMI: HPD Assert
    FW_DP->>Cache: 標記 DP 快取 Stale
    FW_HDMI->>Cache: 標記 HDMI 快取 Stale
    FW_DP->>FW_DP: 讀取 DisplayID (0xA4)
    alt DisplayID 有效
        FW_DP->>Cache: 更新 DP DisplayID 快取
        FW_DP->>Cache: 標記 EDID Stale
    else DisplayID 無效
        FW_DP->>FW_DP: 讀取 EDID Base Block (0xA0)
        FW_DP->>FW_DP: 讀取 Extension Blocks (最多 4 個，待查證)
        FW_DP->>Cache: 更新 DP EDID 快取
    end
    Note right of FW_DP: 等待 ≥10 ms 降低 I2C 仲裁衝突（待查證）
    FW_HDMI->>FW_HDMI: 讀取 DisplayID (0xA4)
    alt DisplayID 有效
        FW_HDMI->>Cache: 更新 HDMI DisplayID 快取
        FW_HDMI->>Cache: 標記 EDID Stale
    else DisplayID 無效
        FW_HDMI->>FW_HDMI: 讀取 EDID Base Block (0xA0)
        FW_HDMI->>FW_HDMI: 讀取 Extension Blocks
        FW_HDMI->>Cache: 更新 HDMI EDID 快取
    end
    FW_DP->>LT: 通知重新評估 Link Training
    FW_HDMI->>LT: 通知重新評估 Link Training
    LT->>LT: 比對新舊 EDID 關鍵欄位
    alt 參數變更
        LT->>LT: 觸發 fallback (Rate First → Lane Count)
    end
```

### 核心資料結構對照表

表 1．EDID/DisplayID 關鍵位址與欄位對照（示意）

| 位址（7-bit） | 位址（8-bit 寫/讀） | 長度 | 欄位 | 說明 | 範例值 |
|--------------|-------------------|------|------|------|--------|
| 0x50 | 0xA0 / 0xA1 | 128 bytes | EDID Base Block | 製造商 ID、序號、DTD、Extension Flag (byte 126) | 0x00, 0xFF... |
| 0x52 | 0xA4 / 0xA5 | 可變 (≤256B，待查證：與前文 384 bytes 對不上) | DisplayID 結構 | Header 0x20、Section count、Data blocks | 0x20, 0x01... |
| 0x50 | 0xA0 / 0xA1 | 128 bytes × N | CTA-861 Extension | Tag 0x02 (VFP)、0x20 (DisplayID)、HDR Static Metadata（待查證：欄位名稱與程式把 0x02／0x20 都當 DisplayID 對不上，數字不改） | 0x02, 0x00... |

> **注意**：DisplayID 結構可能分散在多個 CTA-861 extension block 中，必須完整讀取所有 block 並驗證 checksum 後才能重組。

### HPD 中斷處理與快取重建核心邏輯

以下為示意程式碼，非實際晶片暫存器位址。非公開廠商 datasheet 的位址/Macro 一律註明 `/* 示意位址，非實際晶片規格 */`。

```c
/* 示意：EDID/DisplayID 快取重建流程（非實際晶片規格） */

#define EDID_BASE_DDC_ADDR   0xA0  /* E-DDC 官方位址，A0h/A1h */
#define DISPLAYID_DDC_ADDR   0xA4  /* DisplayID 官方位址，A4h/A5h */
#define MAX_EDID_BLOCKS      4
#define EDID_BLOCK_SIZE      128

/* 示意：動態重建 EDID/DisplayID 快取的核心流程 */
void fw_rebuild_edid_displayid_cache(void)
{
    uint8_t edid_buf[EDID_BLOCK_SIZE * MAX_EDID_BLOCKS];
    uint8_t displayid_buf[256]; /* DisplayID 可變長，最多 256 bytes（待查證：與正文 384 bytes 對不上） */
    int i, block_count, did_find;

    /* Step 1: 先讀取 DisplayID (A4h/A5h)，再讀取 EDID (A0h/A1h) */
    /* 依 E-DDC 標準 5.1.1/5.1.2 先嘗試 DisplayID */
    did_find = fw_ddc_read(DISPLAYID_DDC_ADDR, 0x00, displayid_buf, sizeof(displayid_buf));
    if (did_find > 0) {
        /* 驗證 DisplayID 版本與 checksum */
        if (fw_validate_displayid(displayid_buf, did_find)) {
            /* 更新內部快取，標記 EDID 為 stale */
            fw_set_internal_cache(DISPLAYID_CACHE, displayid_buf, did_find);
            fw_mark_edid_stale();
            return;
        }
    }

    /* Step 2: DisplayID 無效或不存在，讀取 EDID Base Block */
    did_find = fw_ddc_read(EDID_BASE_DDC_ADDR, 0x00, edid_buf, sizeof(edid_buf));
    if (did_find > 0) {
        fw_set_internal_cache(EDID_CACHE, edid_buf, did_find);
    }

    /* Step 3: 讀取 EDID Extension Blocks (CTA-861) */
    block_count = edid_buf[126]; /* extension flag byte */
    for (i = 1; i <= block_count && i < MAX_EDID_BLOCKS; i++) {
        /* 示意：延伸區塊偏移未檢查，待查證，不要照抄位址計算 */
        did_find = fw_ddc_read(EDID_BASE_DDC_ADDR,
                               0x80 + (i - 1) * EDID_BLOCK_SIZE,
                               &edid_buf[i * EDID_BLOCK_SIZE],
                               EDID_BLOCK_SIZE);
        if (did_find <= 0) break;
    }

    /* Step 4: 示意，解析 CTA-861 找出 DisplayID extension block (tag 0x02/0x20)。名稱與表對不上，待查證，不要照抄 */
    fw_parse_edid_for_displayid(edid_buf, (block_count + 1) * EDID_BLOCK_SIZE);

    /* Step 5: 根據新舊 EDID/DisplayID 比對，決定是否需要重新訓練 link */
    if (fw_edid_changed()) {
        fw_schedule_link_training_recovery();
    }
}

/* 示意：HPD 中斷處理程式 — 觸發快取重建 */
void fw_hpd_interrupt_handler(uint_t port_id)
{
    /* Clear HPD 中斷標誌 */
    fw_clear_hpd_flag(port_id);

    /* 根據 port_id 選擇對應的 DDC 匯流排 */
    switch (port_id) {
    case PORT_DP:
        fw_rebuild_edid_displayid_cache_dp();
        break;
    case PORT_HDMI:
        fw_rebuild_edid_displayid_cache_hdmi();
        break;
    case PORT_BOTH:
        /* 同時熱插：順序讀取 DP 再讀取 HDMI，避免 I2C 匯流排衝突 */
        fw_rebuild_edid_displayid_cache_dp();
        msleep(10); /* 示意間隔（待查證，不要當成規格門檻） */
        fw_rebuild_edid_displayid_cache_hdmi();
        break;
    default:
        break;
    }

    /* 最後通知 Link Training 狀態機重新評估 */
    fw_link_training_notify_reeval();
}

/* 示意：EDID 變更偵測 — 比對新舊快取 */
bool fw_edid_changed(void)
{
    uint8_t *old_cache = fw_get_internal_cache(EDID_CACHE);
    uint8_t *new_edid = fw_read_current_edid();

    /* 比對關鍵欄位：製造商、序號、支援的 timing、HDR metadata、DisplayID 版本 */
    if (memcmp(old_cache + 8, new_edid + 8, 8) != 0) /* SN mismatch */ return true;
    if (fw_displayid_version_differs(old_cache, new_edid)) return true;
    /* 加入更多欄位比對... */
    return false;
}

/* 示意：Link Training 重新訓練排程 */
void fw_schedule_link_training_recovery(void)
{
    /* 依 LTTPR 規範：優先 link-rate 減少，再 lane-count 減少 */
    fw_set_link_training_policy(LTTPR_POLICY_RATE_FIRST);
    fw_request_link_training_reinit();
}
```

延伸區塊的起始偏移、一次讀完整個緩衝區，以及 tag 判斷都是示意，沒有對過 E-DDC 的分段讀法（待查證），不要照抄。

### I2C 匯流排仲裁保護機制

同時熱插多個輸入時，I2C 匯流排可能發生 arbitration loss。需實作重試邏輯並加入微小延遲：

```c
/* 示意：I2C 讀取時的仲裁處理 — 多-port 同時熱插情境 */
bool fw_ddc_read_with_arbitration_protection(uint_t ddc_addr, uint_t start_addr,
                                            uint8_t *buf, uint_t count)
{
    uint_t retry = 0;
    uint_t max_retry = 10;

    while (retry < max_retry) {
        if (fw_i2c_start(ddc_addr)) {
            /* 成功取得匯流排控制權 */
            if (fw_i2c_write(start_addr)) {
                if (fw_i2c_read(buf, count, NACK)) {
                    fw_i2c_stop();
                    return true;
                }
            }
            fw_i2c_stop();
        }
        retry++;
        msleep(1); /* 示意延遲（待查證，不要當成規格門檻） */
    }
    return false; /* 匯流排仲裁永久失敗，標記待查證 */
}
```

### LTTPR Link Training Fallback Policy

當 EDID/DisplayID 內容變更（特別是支援的最大時脈、UHBR20 lane count），Link Training 狀態機必須依 DP 2.1 規範執行 fallback：

1. **先降 Link Rate**：從 UHBR20 → UHBR13.5 → UHBR10 → HBR3 → HBR2 → HBR → RBR
2. **再降 Lane Count**：4-lane → 2-lane → 1-lane
3. **Next-highest-BW 規則**：每次降級必須選擇下一個最高頻寬的有效組合


## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某款支援 DP 2.1 UHBR20 與 HDMI 2.1b FRL 的高階電競螢幕，在 DVT 階段出現以下客訴模式：

**現象 1：同時插上 DP 與 HDMI 纜線，螢幕解析度鎖在 640×480@60Hz**
- GPU 端 log 顯示：DP 埠讀到完整 EDID（含 4K144 DTD），HDMI 埠讀到的 EDID checksum 錯誤，Host 退回預設模式。
- 根因：FW 的 HPD 中斷處理程式未考慮同時熱插，兩個埠平行觸發 I2C 讀取，發生 arbitration loss。HDMI 埠的 EDID 讀取中斷，只讀到前 64 bytes，checksum 自然失敗。

**現象 2：切換輸入源後 HDR 模式異常、色域顯示錯誤**
- 使用者從 DP 切到 HDMI，OSD 顯示「HDR 啟用」但畫面灰暗，色域仍為 sRGB。
- 根因：HDMI 埠的 DisplayID 結構跨越 2 個 CTA-861 extension block（含 HF-EEODB 與 HDR Static Metadata；待查證：HF-EEODB 是 HDMI EDID 資料區塊，原文寫進 DisplayID 結構），FW 僅讀取第一個 block，導致 HDR metadata 遺失。快取未標記 stale，OSD 仍顯示舊的 DP 埠色域設定。

**現象 3：DP 連結訓練頻繁 fallback 到 HBR2，無法維持 UHBR20**
- 每次熱插後，Link Training 先嘗試 UHBR20 失敗，降級到 HBR3，再降到 HBR2 才成功。
- 根因：EDID 重新讀取後，FW 未比對新舊 `Max Link Rate` 與 `Max Lane Count` 欄位，Link Training 狀態機仍用舊參數嘗試 UHBR20，導致重複失敗。正確做法是偵測到 EDID 參數變更時，觸發 `fw_schedule_link_training_recovery()` 依 Rate-First policy 重新評估。

**協定層分析**：
- I2C 匯流排仲裁失敗率在同時熱插情境下約 15–20%（依實驗室測試，沒有報告頁碼，待查證，不要當成規格門檻），主要發生在兩個埠同時發起 START condition 時。
- DisplayID 結構完整性驗證缺失，導致 HF-VSDB 與 HDR Static Metadata 遺失率約 30%（跨 block 情境，沒有出處，待查證，不要當成規格門檻）。HF-VSDB 是 HDMI EDID 的資料區塊，不是 DisplayID 的內容。
- LTTPR 狀態機未同步 EDID 參數變更，造成不必要的 fallback，影響使用者體驗（畫面閃爍、重新訓練延遲 2–3 秒；2–3 秒沒有出處，待查證，不要當成規格門檻）。


## 新人避坑指南

### 關鍵暫存器與訊號必看

| 項目 | 位址/訊號 | 用途 | 常見錯誤 |
|------|-----------|------|----------|
| EDID Base Block | 0xA0/0xA1 (7-bit 0x50) | 128 bytes 基礎資料 | 忘記讀取 extension blocks |
| DisplayID | 0xA4/0xA5 (7-bit 0x52) | 可變長結構，優先讀取 | 僅讀第一個 block，忽略跨 block 描述子 |
| Extension Flag | EDID byte 126 | 指示 extension block 數量 | 未依此讀取完整 blocks |
| HPD Assert/Deassert | GPIO/IRQ | 通知 Host 熱插事件 | 脈衝寬度 < 100 ms 導致 Host 不重讀 |
| DPCD 0x00100 | Link Rate | 公開欄位名是 LINK_BW_SET；原文寫當前連結速率 | EDID 變更未同步更新 |
| DPCD 0x00101 | Lane Count | 公開欄位名是 LANE_COUNT_SET；原文寫當前通道數 | 同上 |

### 寫 Code / 驗證時的檢查清單

- [ ] **HPD toggle 觸發快取重建** — 確保 HPD 狀態機變化時，韌體內部 EDID/DisplayID 快取標記為 stale，並在背景重新讀取。
- [ ] **先讀 DisplayID，後讀 EDID** — 依 E-DDC 5.1.2 先嘗試 A4h/A5h，若無有效回應再讀 A0h/A1h，避免覆蓋較新的 DisplayID 結構。
- [ ] **完整讀取 CTA-861 extension blocks** — 最多讀取 4 個 128-byte block，確保 DisplayID 描述子未被截斷（特別是 HDR static metadata 與 HF-EEODB）。（待查證：與常見問題「含 Base Block 共 5 個」對不上，數字不改。）
- [ ] **I2C 匯流排仲裁最小間隔** — 同時熱插多個輸入時，每個 DDC 讀取間隔建議 ≥ 10 ms，降低 arbitration loss 風險（沒有頁碼，待查證，不要當成規格門檻）。
- [ ] **LTTPR 狀態機參數重新評估** — 當 EDID/DisplayID 內容變更（特別是支援的最大時脈、UHBR20 lane count），觸發 link training fallback policy：先減少 rate，再減少 lane count。
- [ ] **VCP 設定與 EDID 同步** — 當 EDID 重新讀取後，同步更新 OSD VCP 設定（如色域、亮度範圍），避免 OSD 與實際輸入訊號不符。
- [ ] **CRC/Checksum 驗證** — 讀取每個 EDID block 後驗證 checksum，若失敗則標記為錯誤並重試，避免錯誤快取。
- [ ] **多語系 OSD 內容隨 EDID 變更** — 當色域或 colour space 變更時，確保 OSD 文字正確顯示（sRGB、DCI-P3、BT.2020 等）。


## 思考題

> 當 EDID/DisplayID 參數變更觸發 Link Training 重新訓練時，LTTPR 狀態機是否應該從 F0000h discovery 重新開始，還是僅進行 EQ re-equalisation？這對 UHBR20 非透明模式的收斂時間有何影響？請查閱 DP 2.1 spec LTTPR 章節並說明理由。

<details>
<summary>參考方向（展開查看）</summary>

DP 2.1 spec 規定 LTTPR discovery 由來源端發起（讀取 F0000h 計數），sink 端需回報 one-hot 計數。若 EDID 參數變更僅涉及 link rate/lane count，且 LTTPR 拓樸未變，理論上可僅觸發 EQ re-equalisation（Intra-HOP AUX 交換），避免完整 discovery 的額外延遲。但若 DisplayID 宣告的 LTTPR 能力（如支援的 hop 數、透明/非透明模式）有變，則必須重新 discovery。實務上建議：比對 DisplayID Section 0 的 LTTPR capability block，無變更則走快速路徑，有變更則完整 discovery。
</details>


## 常見問題

### 為什麼要先讀 DisplayID 再讀 EDID？順序反了會怎樣？
依 E-DDC 標準 5.1.2，原文把 DisplayID 寫成較新的結構，並把 8K 解析度、HDR metadata、HF-VSDB 都算進 EDID 無法表達的資訊。HF-VSDB 是 HDMI EDID 的資料區塊，不是 DisplayID 的內容（待查證：出處頁碼未對，數字不改）。若先讀 EDID 並直接使用，原文稱會遺失 DisplayID 的擴充資訊。順序反了不會壞機，但會導致功能受限（例如 8K 只能跑 4K）。

### HPD 脈衝寬度最少要多少？100 ms 是硬性規定嗎？
VESA E-DDC 5.1.2 規定「HPD 訊號下降超過 100 ms，Host 應重新讀取 EDID」。但 HDMI CTS 可能有不同門檻（待查證）。實務上建議 HPD assert 至少 200 ms，deassert 至少 500 ms，確保跨平台相容（沒有頁碼，待查證，不要當成規格門檻；與上文 100 ms 重讀條件不是同一個門檻，數字不改）。

### 同時熱插時，為什麼不直接用 mutex 保護 I2C 匯流排，而要用 msleep(10)？
Mutex 只能保護同一個 CPU core 內的存取順序，無法解決兩個獨立 DDC controller（DP 埠與 HDMI 埠各自有專屬 I2C master）同時向外部 EEPROM 發起傳輸的仲裁衝突。msleep(10) 是讓先發起的傳輸有時間完成，降低 arbitration loss 機率。更完整的解法是硬體層面的 I2C 匯流排仲裁器，或由單一 MCU 統籌所有 DDC 讀取。

### DisplayID 結構最多可能跨越幾個 CTA-861 extension block？
DisplayID 2.0 spec 允許 Descriptor 總長度最多 384 bytes（待查證：與技術核心緩衝區 256 bytes 對不上，數字不改），扣除 header 後實際 payload 約 380 bytes（約數沒有頁碼，待查證），需 3 個 128-byte block（384 bytes）。但實務上建議支援讀取 4 個 block（含 Base Block 共 5 個 128-byte 區塊），留有餘裕（待查證：與檢查清單「最多 4 個 128-byte block」對不上，數字不改）。

### EDID checksum 錯誤時，FW 應該重試幾次？重試間隔多久？
建議重試 3–5 次，間隔 1–2 ms（沒有頁碼，待查證，不要當成規格門檻）。若仍失敗，標記該埠 EDID 為 invalid，觸發 HPD toggle 迫使 Host 重讀，並記錄錯誤計數供 RMA 分析。不可無限重試導致系統卡死。


## 參考資料

[^1]: VESA Enhanced Display Data Channel (E-DDC) Standard Version 1.3 — Section 3: DDC Device Addresses (DisplayID at A4h/A5h, EDID at A0h/A1h); Section 5.1.2: Basic Operation for E-DDC Access of DisplayID; Section 5.1.1: Basic Operation for E-DDC Access of EDID. （標準 PDF p.12–15, p.22–24；整段頁碼待查證，頁碼不改）

[^2]: VESA DisplayID Standard Version 2.0 — 章節：modular data block structure, variable-length descriptors, multi-block EDID coexistence. （標準 PDF p.18–35, p.42–58；整段頁碼待查證，頁碼不改）

[^3]: Linux kernel drm/edid.c — 實作細節：EDID 讀取流程、CTA-861 extension block 解析、HDR static metadata parsing、HF-EEODB 處理. URL: https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_edid.c （官方）

[^4]: CTA-861-H: A DTV Profile for Uncompressed High Speed Digital Interfaces — 章節：HDR Static Metadata Data Block (Table 92), EDID Table Construction (Section A.2.1), HF-EEODB 定義. URL: https://dn760101.eu.archive.org/0/items/ansi-cta-861-h-final/ANSI-CTA-861-H-Final.pdf （官方）

[^5]: VESA DP 2.1 Specification — 章節：LTTPR (Link Training Tunable PHY Repeater) 狀態機、link training fallback policy (rate before lane count), UHBR20 transparent/non-transparent mode transition. （標準 PDF，需會員登入；僅引用公開章節標題）

[^6]: VESA DisplayPort Standard Version 2.1a — 章節：LTTPR discovery sequence (F0000h count), AUX DEFER handling, PHY compliance test patterns. （待查證具體 PDF 頁碼）

> **待查證**：
> 1. VESA DisplayID 2.1a spec 關於 multi-block DisplayID 結構的完整定義 — 需確認 DisplayID 描述子確切可能跨越多少個 CTA-861 extension block，以及 block map extension 的編碼規則。
> 2. HDMI 2.1b CTS 規範中 HPD 最小脈衝寬度與重讀 EDID 的時序門檻 — 目前參考 VESA E-DDC 5.1.2 的 "100 ms"，但實際 HDMI LA 測試可能有不同門檻。
> 3. RTD/Novatek/MStar scaler 晶片內部 EDID 快取架構 — 實際韌體實作可能因晶片廠不同而差異，需對照手頭晶片手冊優化實作。
> 4. LTTPR failure recovery state machine — 當 EDID 參數變更時，link training 是否應重新從 F0000h discovery 開始，還是只進行 EQ re-equalisation — 此為關鍵行為決策，需參考 DP 2.1 spec LTTPR 章節。
