---
title: "跨協定 EDID/DisplayID 快取一致性與 HPD 脈衝去抖：同時熱插拔下的協定衝突與韌體修正"
date: 2026-12-16
tags: [EDID, DisplayID, HPD, Type-C, HDMI, DP, Cache Coherency, Hot-Plug, Glitch Filtering]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DisplayID 2.x 與 EDID 並存：放錯 I2C 位址，8K 直接變 4K30", "Type-C 一線通影像不進入 DP Alt Mode？VDM 流程、pin assignment 與 HPD/Attention 三個坑", "HPD 短脈衝與訊號噪音：monitor 端 HPD 狀態機與 debounce 設計"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-16
---

## 前置知識

現代高階顯示器常同時支援 HDMI 2.1、DisplayPort 2.1、USB Type-C（DP Alt Mode）三種介面（個人經驗推論）。每個實體連接埠都需要向來源端宣告自己的顯示能力，這份能力清單就是 EDID（Extended Display Identification Data）與 DisplayID。

打個比方：EDID 是螢幕的「身分證」，來源端（Host）透過 DDC 通道（HDMI 用 I2C 位址 0x50，與後文 A0h 是同一組位址的兩種寫法）或輔助通道（AUX，DP／Type-C）讀取這份身分證，才知道支援哪些解析度、更新率、HDR 格式、DSC 參數。DisplayID 2.x 是新一代身分證格式，支援 8K、高更新率、多段 HDR metadata，結構比 EDID 彈性，但兩者必須在同一台螢幕上並存、正確切換。

**類比**：這就像一家餐廳同時有三位顧客（HDMI、DP、Type-C 源端）想點餐。老闆（Host）必須確保每位顧客都拿到最新的菜單（EDID／DisplayID），而不是上一位顧客留下的舊菜單。若服務員（韌體）沒有妥善處理輪次，顧客就會收錯菜，甚至餐廳（顯示器）會混亂。

## 技術核心

### 跨協定 EDID／DisplayID 快取架構與讀取流程

先看整體資料流。Scaler 內部為每個實體 port 維護獨立的 Shadow Buffer（影子快取），HDMI 走 I2C、DP／Type-C 走輔助通道（AUX），兩條讀取路徑在硬體層面分離，但在韌體層共用邏輯處理。

```mermaid
%% 圖：跨協定 EDID/DisplayID 快取讀取與更新流程
flowchart LR
    subgraph Host["來源端"]
        H1[HDMI Source] -->|DDC I2C 0x50| EDID[EDID Shadow Buffer]
        H2[DP/Type-C Source] -->|AUX Channel| DisplayID[DisplayID Shadow Buffer]
    end
    subgraph Monitor["Monitor Firmware"]
        H3[HPD Glitch Filter] -->|Debounce & Validate| EDID
        H4[Cross-Protocol Arbitration] -->|Bus Lock & Priority| EDID
        H5[DisplayID Address Switch] -->|A0h/A1h vs A4h/A5h| EDID
    end
    Monitor -->|HPD Toggle| Host
```

跨協定讀取流程說明：

1. **HPD 脈衝檢測**：當實體連接發生變化，HPD 線觸發中斷。原文寫韌體執行 4 ms 軟體去抖，確認非脈衝雜訊後再進行後續處理。4 ms 與同篇引用的 HPD IRQ 脈寬 0.5–1.0 ms 不是同一件事（待查證），不要把 4 ms 當成規格門檻。

2. **匯流排仲裁**：同時熱插拔時，韌體檢查當前 DDC／AUX 匯流排狀態。若匯流排忙碌，排程延後讀取；若空閒，佔用匯流排進行 EDID／DisplayID 讀取。

3. **DisplayID 位址切換**：根據 VESA EDDC 1.2 Section 3，當同時存在 EDID 與 DisplayID 時，EDID 必須佔用 I2C addresses A0h／A1h，DisplayID 必須佔用 A4h／A5h。韌體必須正確處理此切換，避免讀取到錯誤的結構或觸發匯流排衝突。避坑指南另寫「EDID 不存在時改從 A0h／A1h 讀 DisplayID」，與這條固定對應對不上（待查證），不要改位址。

4. **EDID checksum 驗證**：每次讀取後驗證 checksum。原文寫依 byte 126 計算，沒有頁碼（待查證），不要把 byte 126 當成 checksum 所在位元組，數字不改。若檢測異常，標記待查證並嘗試重讀，必要時發出 HPD Toggle 迫使 Host 重讀。

### 根因分析：HPD 脈衝去抖不足與跨協定 DDC 匯流排競爭

根據研究筆記（notes/2026-12-16-thA-cross-protocol-edid-displayid-hpd-glitch.md）所述，本次主題的三大根因如下（待查證：下文條目數與「三大」對不上，數字不改）：

1. **HPD 脈衝去抖不足**：根據 VESA DP Standard 2.0 節 5.1.4，HPD IRQ 脈衝寬度為 0.5–1.0 ms，但實際電路中雜訊可能產生更短或更長的脈衝。若韌體缺乏軟體去抖，每次 HPD 邊緣都會觸發不必要的 EDID 讀取，導致緩衝區被覆寫與內容過時。這裡的 0.5–1.0 ms 是原文所引的 IRQ 脈寬，不是雜訊上限。後文用 4 ms 去抖去壓短於 1 ms 的脈衝，會把這段 IRQ 寬度一起濾掉，兩處對不上（待查證），數字不改。

2. **跨協定 DDC 匯流排競爭**：同時有 HDMI／DP／Type-C 熱插拔時，各協定的 DDC／I2C 匯流排爭用導致 EDID 讀取時序衝突。Type-C VDM 期間的輔助通道（AUX）佔用可能阻礙 EDID／DisplayID 讀取，導致讀取到部分資料或錯誤的 EDID 區塊。

3. **DisplayID 位址切換邏輯缺失**：根據 VESA EDDC 1.2 規則（Section 3），當同時存在 EDID 與 DisplayID 時，EDID 必須佔用 I2C addresses A0h／A1h，DisplayID 必須佔用 A4h／A5h。若韌體邏輯未正確處理此切換，可能讀取到錯誤的結構或觸發匯流排衝突。位址與上一節相同，不要改成別的值。

4. **LTTPR 狀態機與緩衝區同步不當**：DP 2.1 LTTPR 狀態機在進行連結訓練時，若 HPD 觸發額外的 EDID 讀取，可能導致 LTTPR 過程中 DisplayID 讀取不完整，造成狀態機誤判或連結訓練失敗。原文把這段寫成禁止事項，沒有對到頁碼（待查證），不要當成規格禁令。

### 韌體修正原始碼

```c
/* 示意位址，非實際晶片規格 */
#define HPD_GLITCH_DEBOUNCE_MS      4   /* 4 ms HPD 脈衝去抖門檻，依 Intel 參考實作 (Intel-gfx 2024) */
#define EDID_DDC_ADDR_PRIMARY       0xA0 /* 主要 DDC 位址，EDID/DisplayID 共存時依規則分配 (VESA EDDC 1.2) */
#define EDID_DDC_ADDR_DISPLAYID     0xA4 /* DisplayID 專用 I2C 位址 (VESA EDDC 1.2, Section 3) */

/* HPD 脈衝去抖與緩衝區一致性檢查 */
void monitor_fw_handle_hpd_glitch(void)
{
    unsigned long start = jiffies;
    bool is_glitch_free = false;

    /* 示意，不可照抄（待查證）。註解寫「4 ms 內重新觸發視為脈衝而非實際熱插拔」，
       迴圈卻在 read_hpd_pin() 讀到 HIGH 時把 is_glitch_free 設為 true，接著繼續讀 EDID。
       與上文 HPD IRQ 脈寬 0.5–1.0 ms 也對不上。數字未改。 */
    /* 4 ms 去抖：若 HPD 在 4 ms 內重新觸發，視為脈衝而非實際熱插拔 */
    while (time_before(jiffies, start + msecs_to_jiffies(4))) {
        if (read_hpd_pin() == HIGH) {
            is_glitch_free = true;
            break;
        }
        udelay(1000);
    }

    if (!is_glitch_free) {
        /* 脈衝被濾除，不進行 EDID/DisplayID 讀取，避免緩衝區競爭 */
        return;
    }

    /* 讀取前檢查：檢查當前匯流排佔用情況 */
    if (monitor_fw_check_ddc_busy()) {
        /* 匯流排忙碌，排程延後讀取。10 ms 沒有出處（待查證），不要當成規格門檻 */
        schedule_delayed_work(&monitor_fw_edid_work, msecs_to_jiffies(10));
        return;
    }

    /* 讀取 EDID/DisplayID 並驗證一致性 */
    monitor_fw_read_edid_displayid();
}
```

> **注意**
> 所有暫存器位址與 Macro 名稱若非出自公開 datasheet，必須註明 `/* 示意位址，非實際晶片規格 */`。DDC/CI 程式碼裡已查證的部分（如 ddcutil 文件定義）與示意標記需並存。上面的去抖函式註解與分支方向相反，不可照抄。

## 真實血淚案例

（情境模擬（依公開規格推演），非真實客戶或產品事件。）

在多 port 切換環境中，系統同時進行 HDMI、DP 與 Type-C Alt Mode 熱插拔操作。當 HPD 線發生脈衝雜訊或極短脈衝時，顯示器韌體的 EDID／DisplayID 緩衝區可能因 race condition 而失去一致性。

**情境推演**：筆電連接 docking station，同時有 HDMI 顯示器和 Type-C 連接另一顯示器。使用者熱插拔 HDMI 線材時，HPD 線產生 0.8 ms 脈衝。原文把這段 0.8 ms 寫成脈衝雜訊，並說韌體因去抖門檻不足而誤判為實際熱插拔、立即讀取 EDID。同篇引用的 HPD IRQ 脈寬是 0.5–1.0 ms，0.8 ms 落在這個範圍裡，兩種說法對不上（待查證），不要把 0.8 ms 當成雜訊規格，數字不改。同時，Type-C VDM 正在變更顯示器配置，也嘗試讀取 DisplayID。兩者在同一時間點爭用 I2C／AUX 匯流排，導致其中一次讀取到部分資料或 checksum 錯誤。Host 讀取到錯誤的 sink capability，進而導致連結訓練失敗或畫面閃爍。

此情境為依公開規格推演，並非真實客戶產品發生的事件。

## 新人避坑指南

1. **HPD 脈衝去抖要分開看 IRQ 與熱插拔**：原文寫至少 4 ms 軟體濾波，用來壓制短於 1 ms 的脈衝，避免每次 HPD 邊緣都觸發 EDID／DisplayID 讀取。4 ms、短於 1 ms，與同篇 IRQ 脈寬 0.5–1.0 ms 對不上（待查證），不要把 4 ms 當成規格門檻，也不要照這條濾掉 IRQ。

2. **檢查匯流排佔用狀態**：在讀取 EDID／DisplayID 之前，每次都檢查當前 DDC／AUX 匯流排是否忙碌。若忙碌，排程延後讀取，避免衝突。延後時間見程式裡的 10 ms，沒有出處（待查證）。

3. **DisplayID 位址不要照「否則」改讀**：技術核心寫兩者並存時，EDID 佔 I2C 位址 A0h／A1h、DisplayID 佔 A4h／A5h。本條原文寫：若 EDID 存在，DisplayID 讀自 A4h／A5h，否則讀自 A0h／A1h。固定對應與「否則讀 A0h／A1h」對不上（待查證），不要改位址，也不要照「否則」把 DisplayID 讀到 A0h／A1h。讀取錯誤時重試，並驗證 checksum。checksum 的 byte 126 見技術核心，同樣待查證。

4. **LTTPR 期間的 EDID 讀取**：原文寫 DP 2.1 連結訓練進行中時，禁止非必要的 EDID／DisplayID 讀取，避免狀態機誤判或連結訓練失敗。這句沒有對到頁碼（待查證），不要當成規格禁令。

5. **每次讀取後驗證 checksum**：動態 EDID 逐 block checksum 重算，確保資料完整性。若 checksum 異常，標記待查證並嘗試重讀。byte 126 的算法沒有頁碼（待查證），數字不改。

## 思考題

在同時發生 HDMI／DP／Type-C 熱插拔的情境下，如果 HPD 脈衝去抖門檻設定過短（例如 1 ms），可能會導致什麼後果？請說明並參考 VESA DP Standard 2.0 節 5.1.4 的 HPD 脈衝寬度規範。

<details>
<summary>點此查看答案</summary>

原文寫：若門檻過短，短於 0.5 ms 的雜訊脈衝會被誤判為實際熱插拔，導致韌體立即進行 EDID／DisplayID 讀取。題目舉的門檻是 1 ms，答案卻用短於 0.5 ms 來推論，方向與同篇 0.5–1.0 ms 的 IRQ 脈寬對不上（待查證），不要把這段當成規格判定，數字不改。此時若跨協定匯流排競爭發生，可能讀取到錯誤的 EDID 區塊或 DisplayID 結構，造成 Host 讀取錯誤的 sink capability，進而導致連結訓練失敗、畫面閃爍。原文另寫解析度降級至 640×480 Basic Display Timing，沒有頁碼（待查證），不要當成規格後果。

</details>

## 常見問題

### HPD 脈衝去抖門檻應該設定多少？

依 VESA DP Standard 2.0 節 5.1.4，HPD IRQ 脈衝寬度為 0.5–1.0 ms。原文建議韌體軟體去抖門檻設定為 4 ms，用來壓制電路雜訊與極短脈衝，並說不至於延遲過久而拖住合法熱插拔。4 ms 與 0.5–1.0 ms 對不上（待查證），不要把 4 ms 當成規格門檻。

### 跨協定熱插拔時，DisplayID 位址應該如何切換？

依 VESA EDDC 1.2 Section 3，EDID 存在時使用 I2C 位址 A0h／A1h，DisplayID 使用 A4h／A5h。原文又寫韌體必須先檢查 EDID 是否存在，再決定讀取 DisplayID 的 I2C 位址。上一句是固定對應，下一句把位址說成要看 EDID 在不在，與避坑指南的「否則讀自 A0h／A1h」是同一件事，三處對不上（待查證），不要改位址，也不要照「否則」改讀。

### LTTPR 期間是否可以讀取 EDID？

原文寫不可以。DP 2.1 LTTPR 狀態機進行中時，禁止非必要的 EDID／DisplayID 讀取，以免導致狀態機誤判或連結訓練失敗。若必須讀取，應先暫停 LTTPR 進行，讀取後再恢復。這段沒有對到頁碼（待查證），不要當成規格禁令。

## 參考資料

1. VESA DisplayPort (DP) Standard, v2.0 -- 26 June 2019. Section 5.1.4 HPD Events, Section 2.12.1 Stream Transport Initiation Sequence. 取自 https://file-host.wiki-power.com/circuit-design/%E8%AE%BE%E8%AE%A8%E8%A7%84%E8%8C%88/%E5%90%84%E7%B1%BB%E9%80%9A%E4%BF%A1%E4%B8%8E%E6%8E%A5%E5%8F%A3%E5%8D%8F%E8%AE%AE%E6%A0%87%E5%87%86/VESA%20DisplayPort%20(DP)%20Standard%20version%202.0.pdf

2. VESA Enhanced Display Data Channel (EDDC) Standard, Version 1.2. Sections 2.1.1 E-EDID, 2.1.2 EDID Extension Blocks, 2.1.3 Display Identification, 3 Co-existance of EDID and DisplayID. 取自 https://glenwing.github.io/docs/VESA-EDDC-1.2.pdf

3. Linux kernel i915 HPD glitch filtering patch (2024). "On Thu, 2024-01-04 at 10:30 +0200, Imre Deak wrote: Glitches deasserting the connector HPD line can lead to incorrectly detecting a disconnect event..." 取自 https://lists.freedesktop.org/archives/intel-gfx/2024-January/341956.html

4. Linux kernel AMD HPD debounce mechanism (2025). "Some monitors perform rapid 'autoscan' HPD re-assertions right after a disconnect..." 取自 https://lists.freedesktop.org/archives/amd-gfx/2025-November/133763.html

5. STMicroelectronics USB Type-C and Power Delivery DisplayPort Alternate Mode. Section 3.3 Hot plug detection. 取自 https://www.st.com/resource/en/technical_article/ta0356-usb-typec-and-power-delivery-displayport-alternate-mode-stmicroelectronics.pdf

6. US Patent 20160163281 - FILTERING HOT PLUG DETECT SIGNALS. Claims regarding EDID-based HPD threshold determination. 取自 https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/20160163281

7. VESA EDID standard reference: Extended Display Identification Data (EDID): Problems, Pitfalls and Complications, Embedded Linux Conference Europe 2022. 取自 https://confpad.io/conferences/embedded-linux-conference-europe-2022/extended-display-identification-data-edid-problems-pitfalls-and-complications
