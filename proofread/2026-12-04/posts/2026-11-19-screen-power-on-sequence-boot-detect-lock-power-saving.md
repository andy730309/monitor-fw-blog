---
title: "螢幕開機到出畫面：HPD、EDID、連結訓練、面板電源序與省電的完整時序"
date: 2026-11-19
tags: [HPD, EDID, Link Training, Panel Power Sequence, DPMS, DDC/CI]
level: beginner
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "顯示器系統方塊圖入門"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: foundations
sources_checked: 2026-11-19
blueprint_id: "0-4"
---

## 前置知識

把顯示器想像成一間會議室：主機（source）是要進來開會的人，顯示器（sink）是會議室本身。人進門前，門口有個感應器（HPD，Hot Plug Detect）會偵測有人來了；會議室需要先出示身分證（EDID，Extended Display Identification Data）告訴主機自己支援什麼解析度、更新率；雙方還要對好訊號語言（連結訓練，Link Training）才能開始傳畫面；最後燈光要打開（背光，Backlight）參與者才看得到東西。整個過程如果任何一步時序錯了，使用者看到的就是黑畫面。

本篇講的是顯示器韌體從「交流電接入」到「畫面穩定輸出」的完整上電流程，以及進入省電（DPMS）後如何判斷狀態。英文術語第一次出現時會在括號說明，後續直接保留英文。

讀完本篇你應該能回答：HPD 拉高後韌體該做什麼？EDID 該從哪個匯流排讀？面板背光什麼時候可以開？DPMS 四個狀態怎麼分？

## 技術核心

### 定義與整體流程

螢幕上電到出畫面是指：顯示器從斷電狀態恢復通電，經韌體初始化、偵測來源端連接、讀取 EDID 身分資訊、與主機建立訊號連結、啟動面板電源序、點亮背光，直到畫面可正常顯示的完整過程。DPMS（Display Power Management Signaling）則是顯示器在無訊號時分級進入省電狀態的機制。

整體流程可用下列狀態圖說明：

![圖 1．螢幕上電到出畫面完整狀態機（依 VESA DP 2.1、MCCS v2.2a、ENERGY STAR v8 推演，部分時序值為示意，待實測標定）](/monitor-fw-blog/assets/img/posts/screen-power-on-sequence-boot-detect-lock-power-saving/fig-1.svg)

圖 1．螢幕上電到出畫面完整狀態機（依 VESA DP 2.1、MCCS v2.2a、ENERGY STAR v8 推演，部分時序值為示意，待實測標定）


### HPD 偵測與 Debounce

HPD（Hot Plug Detect）是顯示器告訴主機「我已連接」的訊號線。DP 規格定義 HPD long pulse（≥1 ms）表示連接或斷開，short pulse（0.5–1 ms）作為 IRQ_HPD 事件通知[^1]。顯示器韌體不應把 HPD 當成普通 GPIO 準位讀取，否則雜訊脈衝會導致誤觸發。

韌體端應採用「ISR 僅記邊緣，輪詢任務執行 debounce」的模式：中斷服務常式只記錄上升/下降邊緣，由週期任務以 1 ms 取樣率連續確認，長脈衝穩定後才拉高 HPD 並啟動後續 EDID 讀取與連結訓練（待查證：前後敘述不一致）。若 HPD assert 發生在 EDID、AUX、連結訓練尚未就緒之前，主機會過早嘗試讀取 EDID，導致 AUX NAK 或 checksum 錯誤[^2]。

> **注意**：HPD assert 時機應延後至 EDID/AUX/連結訓練就緒之後，避免 source 過早讀 EDID（待查證：前後敘述不一致）。

### EDID 讀取與 Checksum 重算

EDID（Extended Display Identification Data）是顯示器的「身分證」，包含廠商碼、產品碼、支援的解析度與更新率等。Base EDID 為 128 位元組，透過 DDC/CI（I²C 位址 0x50）（待查證：前後敘述不一致）或 DP AUX channel（I²C-over-AUX）讀取[^3]。動態 EDID（多輸入源切換、MST、DisplayID 共存）需在 commit 出口統一重算 checksum（byte 126、extension flag byte 127）（待查證：前後敘述不一致），並 toggle HPD 迫使主機重讀[^4]。

韌體修正程式碼如下（示意地址，非實際晶片規格）：

```c
/* 示意地址，非實際晶片規格 */
#define REG_EDID_BUF_BASE     0x2000
#define REG_DDC_CTRL          0x2100
#define REG_AUX_CTRL          0x2200

#define EDID_BLOCK_SIZE       128
#define EDID_MAX_BLOCKS       4

/* 已查證：DDC/CI 位址 0x50、EDID 區塊 128 bytes、checksum 算法（VESA E-EDID A2 §3.2）（待查證：前後敘述不一致） */
/* 示意：I²C-over-AUX 讀取 DPCD 0x200 起（VESA DP v2.1 §2.3.2） */

bool edid_read_block(uint8_t block_idx, uint8_t *buf)
{
    if (block_idx == 0) {
        /* Base EDID：走 DDC/CI (I²C 0x50)（待查證：前後敘述不一致） */
        return ddc_read_bytes(0x50, block_idx * EDID_BLOCK_SIZE, EDID_BLOCK_SIZE, buf);
    } else {
        /* Extension：走 DP AUX (I²C-over-AUX) 或 DDC/CI（待查證：前後敘述不一致） */
        return aux_i2c_read(0x50, block_idx * EDID_BLOCK_SIZE, EDID_BLOCK_SIZE, buf);
    }
}

uint8_t edid_checksum(const uint8_t *buf, uint16_t len)
{
    uint8_t sum = 0;
    for (uint16_t i = 0; i < len; i++) sum += buf[i];
    return (uint8_t)(-sum);  /* 使總和為 0 */
}

void edid_recalc_all_checksums(void)
{
    for (uint8_t b = 0; b < g_edid_block_count; b++) {
        uint8_t *blk = &g_edid_buf[b * EDID_BLOCK_SIZE];
        blk[127] = edid_checksum(blk, 127); /* 待查證：前後敘述不一致 */
    }
    g_edid_buf[126] = (g_edid_block_count > 1) ? (g_edid_block_count - 1) : 0; /* 待查證：前後敘述不一致 */
}

/* 單一 commit 出口：驗證 → 落位 → HPD toggle */
void edid_commit(void)
{
    for (uint8_t b = 0; b < g_edid_block_count; b++) {
        uint8_t *blk = &g_edid_buf[b * EDID_BLOCK_SIZE];
        uint8_t sum = 0;
        for (int i = 0; i < 128; i++) sum += blk[i];
        if (sum != 0) {
            edid_recalc_all_checksums();
            break;
        }
    }
    hw_edid_ram_write(g_edid_buf, g_edid_block_count * EDID_BLOCK_SIZE);  /* 示意函式 */
    hpd_drive_low();   /* 示意函式 */
    delay_ms(2);       /* ≥ 1 ms，依 DP 2.1b 待查證 */
    hpd_drive_high();  /* 示意函式 */
    hpd_state = HPD_STATE_DEBOUNCE_HIGH;
}
```

表 1．EDID Block 0 關鍵位址（示意，依 VESA E-EDID A2 推演）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
|:---:|:---:|---|---|---|
| 0x00–0x0F | 16 bytes | Header | EDID 開頭標記（待查證：前後敘述不一致） | 00 FF FF FF FF FF FF 00 |
| 0x12–0x13 | 2 bytes | 製造廠碼 | EISA ID | 示意 |
| 0x16–0x17 | 2 bytes | 產品碼 | 型號識別 | 示意 |
| 0x3C–0x3F | 4 bytes | DTD 1 | 詳細時序描述 1 | 示意 |
| 0x7E | 1 byte | Extension Flag | 延伸區塊數量（待查證：前後敘述不一致） | 0x01 |
| 0x7F | 1 byte | Checksum | 使全區塊位元組和為 0（待查證：前後敘述不一致） | 計算所得 |

### 連結訓練與時序鎖定

EDID 讀取完成後，顯示器與主機需建立訊號連結。DisplayPort 8b/10b 的連結訓練流程為：Clock Recovery (CR) → Channel Equalization (EQ) → Symbol Lock → Inter-lane Alignment[^1]。DP 128b/132b (UHBR) 則為 TPS1 → TPS2 (EQ loop) → TPS2_CDS (CDS) → Symbol Lock[^1]。HDMI 2.1 FRL 則依 LTP pattern 傳送與 SCDC 狀態機進行[^5]。

顯示器端需在面板訊號輸入穩定（VCC、LVDS/V-by-One/eDP 時序 T1–T7）後，才回報連結訓練完成；否則主機會判定 timing unlock 而 fallback 到低解析度或進入省電[^6]。

### 面板電源序 (T1–T7) 與背光啟用

面板規格定義電源序時序參數：T1（VCC 到訊號）、T2（訊號到背光）、T3（背光到亮度穩定）、T4（關機反向順序）等，典型值需查特定面板 datasheet[^7]。Scaler 韌體需依序執行：

1. Panel VCC 上電
2. 等待 T1 後，啟用面板訊號（LVDS/V-by-One/eDP）
3. 等待 T2 後，啟用背光 PWM 與啟用腳位
4. 等待 T3 後，亮度穩定，畫面可輸出

若背光過早啟動（T2 未滿），面板可能閃爍、殘影甚至永久損壞；若過晚，使用者感知開機時間過長[^7]。

表 2．面板電源序時序參數（示意值，實際需查面板 datasheet，待查證）

| 參數 | 意義 | 示意值 | 說明 |
|:---|---|---:|---|
| T1 | VCC 穩定到訊號輸出 | 10 ms | 依面板規格 |
| T2 | 訊號穩定到背光啟用 | 50 ms | 背光不可過早開啟 |
| T3 | 背光啟用到亮度穩定 | 200 ms | 畫面輸出就緒 |
| T4 | 關機：背光關到訊號停 | 10 ms | 反向順序 |
| T5 | 關機：訊號停到 VCC 切斷 | 10 ms | 反向順序 |

### DPMS 狀態機與省電判讀

DPMS（Display Power Management Signaling）定義四個省電狀態：On、Standby、Suspend、Off[^8]。顯示器韌體透過 DDC/CI MCCS VCP 0xD6 (Power Mode) 讀寫狀態：0x01=On、0x02=Standby、0x03=Suspend、0x04=Off（MCCS v2.2a Table 8-15，已查證）[^9]。DDC/CI 位址為 0x37（VESA DDC/CI 1.1 §3.1）[^9]（待查證：前後敘述不一致）。

判讀邏輯：無訊號超過 N 秒（典型 3–5 秒，依 ENERGY STAR/ErP Lot 5 要求）（待查證：前後敘述不一致）→ 進入 Standby → 再超過 M 秒 → Suspend/Off。需配合 HPD 狀態機：進入省電時可選擇保持 HPD high（讓主機知裝置仍在）或 toggle HPD low（強制主機重新偵測）[^10]。

表 3．DPMS 四狀態與 VCP 0xD6 對應（已查證 MCCS v2.2a Table 8-15）

| DPMS 狀態 | VCP 0xD6 值 | 說明 |
|---|---:|---|
| On | 0x01 | 正常顯示 |
| Standby | 0x02 | 輕度省電，喚醒快 |
| Suspend | 0x03 | 深度省電，喚醒較慢 |
| Off | 0x04 | 最深省電，近似關機 |

Linux kernel DRM 以 `dpms_property`（legacy）或 `ACTIVE` property（atomic）控制 connector 狀態[^2]。顯示器韌體端應與主機側 DPMS 狀態保持同步，避免雙方狀態不一致導致黑畫面或喚醒失敗。

> **待查證**：ENERGY STAR Displays v8.0 / EU ErP Lot 5 中 Standby/Suspend/Off 的具體功耗限值與無訊號進入超時建議值，需查最新規範[^11]（待查證：前後敘述不一致）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 GPU 平台 A 連接某 monitor 產品，用戶回報：冷開機時螢幕長時間黑畫面，約 8–12 秒才出畫面；有時需拔插訊號線才能正常顯示。客訴歸類為「開機無畫面」。經現場複現，發現 HPD 拉高後，sink 端讀 EDID、執行連結訓練、面板電源序、背光啟動的時序未收斂，導致 source 端判定 link 不穩而 fallback 到低解析度或進入省電。

根因分析：
1. HPD 時序與 debounce 未收斂：顯示器在 EDID、AUX、連結訓練尚未就緒前就拉高 HPD，source 過早嘗試讀 EDID，導致 AUX NAK 或 checksum 錯誤。
2. EDID 讀取與 checksum 重算時機錯誤：EDID 讀取在面板電源序完成前就被觸發，source 拿到不完整 EDID。
3. 連結訓練狀態機與時序鎖定順序錯誤：面板訊號未穩定前就回報連結訓練完成，source 判定 timing unlock 而 fallback。
4. 面板電源序與背光啟用時序錯誤：背光過早或過晚啟動，造成閃爍或開機時間過長。

修正措施：重新設計 HPD 狀態機（ISR 僅記邊緣，輪詢 debounce，HPD assert 延後至就緒後）、建立 EDID 單一 commit 出口（驗證→落位→HPD toggle）、將面板電源序狀態機化（嚴格 T1–T7 時序）、實作 DPMS 四狀態機並結合 VCP 0xD6。

## 新人避坑指南

1. **不要把 HPD 當 GPIO 準位讀**：HPD 有 long/short pulse 語義，需 debounce 後才判定連接。
2. **EDID 讀取時機很重要**：在面板電源序完成前讀 EDID，source 可能拿到不完整資料。
3. **背光不可過早開啟**：必須等待面板訊號穩定（T2 滿足），否則可能損壞面板。
4. **DPMS 狀態要與主機同步**：顯示器端 VCP 0xD6 要正確反映實際省電狀態，否則主機可能誤判。
5. **所有暫存器地址若非公開規格，都要標註「示意地址，非實際晶片規格」**：別把示意碼當成真實 RTD/Novatek/MStar 暫存器。

## 思考題

顯示器從冷開機到畫面出來，HPD assert 與 EDID 讀取的正確順序是什麼？如果反過來（先讀 EDID 再 assert HPD）會發生什麼問題？

<details>
<summary>答案（點擊展開）</summary>
正確順序是：先完成 HPD debounce 確認連接，再讀取 EDID，然後進行連結訓練、面板電源序、背光啟用。若先讀 EDID 再 assert HPD，source 可能尚未偵測到顯示器連接，不會啟動訊號輸出，導致 EDID 讀取失敗或顯示器長時間黑畫面（待查證：前後敘述不一致）。
</details>

## 常見問題

### Q1：DPMS 的四個狀態分別是什麼？它們與 VCP 0xD6 如何對應？

A：DPMS 四個狀態為 On、Standby、Suspend、Off。對應 VCP 0xD6 值分別為 0x01、0x02、0x03、0x04（MCCS v2.2a Table 8-15）[^9]。

### Q2：面板背光什麼時候可以開？

A：背光應在面板訊號穩定後啟用，即滿足 T2 時序（訊號穩定到背光啟用的延遲）。過早開啟可能造成閃爍或面板損壞[^7]。

### Q3：HPD long pulse 與 short pulse 的差別？

A：HPD long pulse（≥1 ms）表示連接或斷開；short pulse（0.5–1 ms）作為 IRQ_HPD 事件通知（VESA DP 2.1 §2.2.3）[^1]。
## 參考資料

[^1]: VESA DisplayPort Standard v2.1，§2.2.3 HPD、§3.5.2 Link Training。（本地規格庫無，公開摘要頁面）
[^2]: Linux Kernel Documentation: DRM KMS、DRM KMS Helpers — Connector Helper enable_hpd/disable_hpd、DPMS property。（kernel.org 公開文件）
[^3]: VESA E-EDID Standard Release A, Version 2，§3.2 EDID Structure、Checksum。（VESA 免費標準下載頁面 vesa.org/vesa-standards/）
[^4]: 參考本筆記系列前文：EDID/DisplayID Block 0 checksum 錯位與 HPD toggle 迫使 host 重讀（情境模擬，依公開規格推演）
[^5]: HDMI 2.1b Specification，§6.3 FRL Link Training、SCDC。（需 NDA 會員，僅引用公開章節標題）
[^6]: VESA DisplayPort Standard v2.1，§3.5.2 Link Training。（同上，會員規格）
[^7]: 面板廠公開應用手冊（AUO、BOE、Innolux），T1–T7 時序參數。（廠商公開文件，待查證具體頁碼）
[^8]: VESA DPMS Standard Release A。（VESA 免費標準下載頁面 vesa.org/vesa-standards/）
[^9]: VESA MCCS Standard v2.2a，Table 8-15 VCP Codes (0xD6 Power Mode)。（VESA 免費標準下載頁面 vesa.org/vesa-standards/）
[^10]: 依 VESA DP 2.1 與 MCCS v2.2a 公開規格推演，HPD 進入省電時的行為策略為個人經驗推論，待查證。
[^11]: ENERGY STAR Program Requirements for Displays Version 8.0。（美國 EPA 官方網頁 energystar.gov/products/monitors/key-product-criteria）
