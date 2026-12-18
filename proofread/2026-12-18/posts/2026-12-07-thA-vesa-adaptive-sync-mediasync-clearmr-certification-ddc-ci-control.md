---
title: "VESA Adaptive-Sync / MediaSync / ClearMR CTS 測試自動化與 DDC/CI 控制實戰"
date: 2026-12-07
tags: [EDID, HPD, Adaptive-Sync, ClearMR, DDC/CI, CTS]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DisplayID 2.x 結構與 EDID 共存策略", "EDID/DisplayID Block 0 checksum 錯位與 HPD toggle 迫使 host 重讀"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-07
---

## 前置知識

想像 VESA Adaptive-Sync 是顯示器的「心跳調節器」，負責根據輸入訊號的變化動態調整更新率，避免畫面撕裂與閃爍。MediaSync 是 Adaptive-Sync 的變體，新增媒體播放場景的支援；ClearMR 是 VESA 的模糊消除認證，原文寫它要求更嚴的 CMR（清晰動作比）限值，沒有 PDF 頁碼（待查證），不要當成規格門檻。這三項認證在量產測試站會週期性重複跑 CTS，DDC/CI 遠端控制是量產線上與顯示器溝通的主要介面（個人經驗推論）。如果 DDC/CI 匯流排仲裁、G2G 矩陣選擇或 CMR 量測條件有誤，測試會誤判通過或失敗，導致認證過程延宕或量產品質問題。

英文術語第一次出現時括號解釋：G2G（Gray-to-Gray，灰階到灰階），CMR（Clear Motion Ratio，清晰動作比），DDC/CI（Display Data Channel / Command Interface），CTS（Compliance Test Specification）。

## 技術核心

### DDC/CI 匯流排仲裁與寫入後讀回驗證

在量產測試站中，多個被測單元（DUT）共用同一條 DDC/CI I2C 匯流排。當測試腳本對 DUT A 進行連續 VCP 寫入（如 VCP 0x10 亮度、VCP 0x62）時，若同時有其他 DUT B 也嘗試存取匯流排，會產生 I2C 衝突導致寫入失敗。0x62 在 MCCS 是喇叭音量；拿它當白平衡是廠商私有用法，待查證。位址不改。原文寫 VESA Adaptive-Sync Display CTS r1.1 §5.2 規定每次 DDC/CI 寫入後必須讀回驗證，沒有 PDF 頁碼（待查證），不要當成該 CTS 章節的規格門檻。

**根因分析**：
1. **忽略 50ms 等待時間**：原文把 DDC/CI 匯流排寫成需要這段等待才算寫入生效，忽略就會讀回舊值。後文血淚案例又寫 40–200ms，兩處對不上（待查證），不要當成規格門檻。
2. **未檢查 Null Message（0x00 0x00）回應**：原文把 Null Message 當成匯流排忙碌，沒有協定頁碼（待查證）。未檢查即繼續，可能把忙碌回應當成寫入成功。
3. **直接繼續下一項測試而未檢查寫入狀態**：測試流程缺乏狀態驗證環節。

**韌體修正原始碼（示意）**：
```c
/* 示意位址，非實際晶片規格。示意，回傳值未檢查，待查證，不可照抄。
 * 0x10 公開定義是亮度。0x62 不在這段程式裡；MCCS 的 0x62 是喇叭音量，不是白平衡。
 * 0x11 被定義成對比、0x7F 被定義成寫入讀回，本文沒有頁碼（待查證）。
 * VCP_WRITE 未定義。50ms 與後文 40–200ms 對不上（待查證）。 */
#define VCP_BRIGHTNESS          0x10
#define VCP_CONTRAST            0x11
#define VCP_READ_BACK           0x7F

ddcutil_i2c_write_byte(monitor_addr, VCP_WRITE, VCP_BRIGHTNESS, new_brightness);
/* 原文寫至少等 50ms 再讀回。50ms 與後文 40–200ms 對不上（待查證），不要當成規格門檻 */
udelay(50000); /* 50ms 等待 */
ddcutil_i2c_read_byte(monitor_addr, VCP_READ_BACK, &received_value);
/* 驗證：原文要讀回值等於寫入值，否則重試。讀的是 0x7F，不是剛寫的 0x10（待查證），不可照抄 */
if (received_value != new_brightness) {
    /* 重試計數最多 3 次，失敗則標記為 DDC/CI BUS ERROR。3 次是示意，不是規格 */
    for (retry = 0; retry < 3; retry++) {
        ddcutil_i2c_write_byte(monitor_addr, VCP_WRITE, VCP_BRIGHTNESS, new_brightness);
        udelay(50000); /* 50ms 等待，與後文 40–200ms 對不上（待查證） */
        ddcutil_i2c_read_byte(monitor_addr, VCP_READ_BACK, &received_value);
        if (received_value == new_brightness) break;
    }
}
```

**DDC/CI 程式碼被原文寫成已查證的部分**：原文寫 `ddcutil` 的 `--noverify` 與 `--bus` 已在 Linux kernel `i2c-mux` 文件驗證，並可在匯流排衝突時強制重試。ddcutil 選項與 kernel `i2c-mux` 不是同一份文件（待查證），不要當成已查證。原文又寫 `MCCS VCP code 0x10/0x62` 為 VESA 公開定義，可用 `ddcutil --get-vcp-version` 確認。0x10 公開定義是亮度；0x62 公開定義是喇叭音量，不是白平衡。`--get-vcp-version` 是否為 ddcutil 指令，本文沒有頁碼（待查證）。

**DDC/CI 程式碼示意部分**：`/* 示意位址，非實際晶片規格 */` 註解標記的部分為示意性暫存器位址，非實際 RTD/Novatek/MStar 晶片暫存器。實際專案中請對照手頭 NDA 文件與晶片 datasheet 替換真實暫存器位址。示意，回傳值未檢查，待查證，不可照抄。

### G2G 灰階到灰階測試矩陣 9×9 更新

原文寫 VESA Adaptive-Sync Display CTS v1.1 把 5×5 G2G 測試矩陣（20 個測點）改成 9×9 矩陣（64 個測點），並把固定的 20% overshoot／15% undershoot 改成依 Delta-PQ 查表。5×5 與 20、9×9 與 64 對不上，也沒有 PDF 頁碼（待查證），不要當成規格門檻。若測試腳本仍用舊版矩陣比較，範圍可能不夠，這是測試設計上的風險（個人經驗推論），不是已核對的 CTS 結論。

**根因分析**：
- 原文寫 5×5 矩陣只覆蓋 20 個測點，無法捕捉高亮度與低亮度區段的 Delta-PQ 限制。點數與邊長對不上（待查證）。
- 原文稱實測使用 9×9 矩陣時，平均 overshoot 略低於 20%，個別測點的 Delta-PQ 更嚴。沒有出處（待查證），不要當成規格門檻。

**修正**：
- 原文建議改用 9×9 測試矩陣，並寫依 VESA Adaptive-Sync Display CTS r1.1 更新測試套件。章節沒有 PDF 頁碼（待查證）。
- 原文寫依 Table 2（Delta-PQ）判定 overshoot／undershoot，不要用固定百分比。Table 2 沒有頁碼（待查證），不要把 20%／15% 或查表寫成已核對的 CTS 門檻。

### ClearMR CMR 量測條件確認

原文寫 ClearMR 1.1 規範要求使用數位高速相機捕捉移動測試圖案，並使用光度計驗證圖案亮度；又寫若未關閉背光 strobing，或未在 default power-up configuration 與 native-screen resolution、最大幀率下測試，CMR 值無法與 VESA ATC 實驗室相符。原文還寫 ClearMR 1.1 引入 Improved Jitter Methodology，未做 SuccessiveFrameDuration Increase／Decrease Tolerance 就不符合規範。以上都沒有 PDF 頁碼（待查證），不要當成規格門檻。

**根因分析**：
1. **背光 strobing 未關閉**：原文寫 strobing 會引入額外的運動模糊，降低 CMR 測量結果（待查證）。
2. **未在 maximum frame rate 下測試**：原文寫低幀率會使 CMR 值對不上 1.1 的更嚴限值（待查證）。
3. **未實作 SuccessiveFrameDuration Tolerance**：原文寫 ClearMR 1.1 的 Improved Jitter Methodology 要檢查 frame duration 的變化幅度（待查證）。

**修正**：
- 原文的作法是在 ClearMR CMR 量測前關閉 backlight strobing。這不是已核對的 CTS 義務（待查證）。
- 原文的作法是設定 native-screen resolution 並使用 maximum frame rate（待查證）。
- 原文的作法是做 SuccessiveFrameDuration Increase／Decrease Tolerance 檢查，並寫依 ClearMR 1.1 jitter methodology 判定（待查證）。

## 真實血淚案例

> **注意**
> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠／ODM 顯示器韌體團隊正準備將新款 4K 240Hz 面板送審 VESA Adaptive-Sync Display 1.1 CTS 與 ClearMR 1.1。測試自動化工程師要撰寫 DDC/CI 遠端控制腳本，在量產線上週期性重複執行 Adaptive-Sync Display CTS 中的 G2G（灰階到灰階）測試與 Flicker 測試，並處理 ClearMR CMR（清晰動作比）量測。原文寫量測必須符合 VESA 1.1 的更嚴限值，沒有 PDF 頁碼（待查證），不要當成規格門檻。

**量測現象**：
- 量產測試站中，DDC/CI 匯流排衝突導致亮度寫入失敗。原文同時寫「讀回值與寫入值不符」和「測試腳本未執行讀回驗證，直接宣稱失敗」，兩句對不上（待查證）。
- G2G 測試使用舊版 5×5 矩陣，雖然顯示通過，但原文寫實際面板在 9×9 矩陣下會因 Delta-PQ 限制在高亮度區段失效，導致客訴「高亮度下有拖影」。5×5 與 20 點、9×9 與 64 點對不上（待查證），此段是情境模擬，不要當成 CTS 結論。
- ClearMR CMR 量測值始終無法達標。原文寫背光 strobing 未關閉，且未設定 maximum frame rate，導致 CMR 值偏高，對不上 VESA 1.1 更嚴限值（待查證）。

**協定層分析**：
- DDC/CI 匯流排仲裁：原文再寫一次 VESA Adaptive-Sync Display CTS r1.1 §5.2，稱每次 DDC/CI 寫入後必須讀回驗證。沒有 PDF 頁碼（待查證），不要當成該章節的規格門檻。原文列的失效根因是：(a) 忽略 40–200ms 等待時間，(b) 未檢查 Null Message（0x00 0x00）回應，(c) 直接繼續下一項測試而未檢查寫入狀態。40–200ms 與前文程式的 50ms 對不上（待查證）。Null Message 的語意沒有頁碼（待查證）。
- G2G 矩陣：原文寫 CTS v1.1 將 5×5 升級為 9×9，並改為 Delta-PQ 查表。點數對不上，也沒有頁碼（待查證）。
- ClearMR CMR 條件：原文寫 ClearMR 1.1 規範特定量測條件（default power-up configuration、native-resolution、maximum frame rate、strobing 關閉），沒有 PDF 頁碼（待查證）。

**修正**：
1. 原文的作法是加入 DDC/CI 寫入後讀回，最多重試 3 次，超過則標記為 DDC/CI BUS ERROR。3 次是示意。讀回義務不要寫成 Adaptive-Sync CTS §5.2 已規定的事（待查證）。
2. 原文的作法是把 G2G 測試矩陣更新為 9×9，並依 Delta-PQ 查表。查表與百分比都沒有頁碼（待查證）。
3. 原文的作法是在 ClearMR CMR 量測前關閉 backlight strobing，並設定 maximum frame rate（待查證）。
4. 原文的作法是做 SuccessiveFrameDuration Increase／Decrease Tolerance 檢查（待查證）。

## 新人避坑指南

1. **不要把 VCP 0x62 當成白平衡**：0x62 在 MCCS 是喇叭音量；拿它當白平衡是廠商私有用法，待查證。亮度的公開碼是 0x10。原稿這一點寫的是 EDID Block 0 checksum、extension 與 OTA，技術核心沒有這些內容，已改成本文寫過的 VCP 標籤。
2. **寫入後讀回不要靠單一等待時間**：原文要求每次 VCP 寫入後讀回，間隔不少於 50ms，並檢查 Null Message（0x00 0x00）。50ms 與血淚案例的 40–200ms 對不上；Null Message 被寫成匯流排忙碌，沒有頁碼（待查證），不要當成規格門檻，也不要直接當成寫入成功。
3. **9×9 與 5×5 的點數先對過再改腳本**：原文寫依 VESA Adaptive-Sync Display CTS r1.1 改用 9×9，並依 Table 2（Delta-PQ）判定，不要用固定的 20%／15%。5×5 與 20、9×9 與 64 對不上，Table 2 沒有頁碼（待查證）。
4. **ClearMR 條件不要寫成已核對的義務**：原文列出 default power-up configuration、native-screen resolution、maximum frame rate，以及關閉 backlight strobing，並寫未遵循就無法符合 VESA 1.1 更嚴限值。沒有 PDF 頁碼（待查證），不要當成規格門檻。
5. **SuccessiveFrameDuration 沒有頁碼**：原文寫 ClearMR 1.1 引入 Improved Jitter Methodology，要檢查 frame duration 變化幅度，否則不符合規範（待查證）。
6. **不要把兩種等待時間合成一個規格**：前文程式寫 50ms，血淚案例寫 40–200ms（待查證）。讀回若得到 Null Message（0x00 0x00），原文把它當成匯流排忙碌，沒有頁碼（待查證）。原稿這一點寫的是 EDID 重建後的 HPD toggle，技術核心沒有這段，已改成本文的等待時間矛盾。
7. **不要把 Adaptive-Sync CTS 的章節號當成 DDC/CI 讀回義務**：原文點名 r1.1 §5.2，沒有 PDF 頁碼（待查證）。原稿這一點寫的是 ROM 備份、OTA 與 flash 唯讀分區，技術核心沒有這些內容，已改成本文的 CTS 引用問題。

## 思考題

原文寫 VESA Adaptive-Sync Display CTS r1.1 §5.2 規定每次 DDC/CI 寫入後必須讀回，沒有 PDF 頁碼（待查證），不要當成該章節的規格門檻。若量產站有 4 個 DUT 共用同一條 I2C 匯流排，輪流寫入時要處理哪些失敗？題幹若只靠等待，前文程式寫 50ms、血淚案例寫 40–200ms，兩處對不上（待查證），作答不要選一個當成規格。

<details>
<summary>提示方向</summary>

從正文已寫的三件事想：多個 DUT 共用匯流排時，連續 VCP 寫入可能衝突；讀回若是 Null Message（0x00 0x00），原文把它當成忙碌，但沒有頁碼（待查證）；只拉長等待並不能取代讀回。0x62 在 MCCS 是喇叭音量，不要把它當成白平衡。不要假設 Adaptive-Sync CTS 的章節號已經規定 DDC/CI 讀回。

</details>

## 參考資料

原稿未列參考資料。正文點名的文件沒有 PDF 頁碼，待作者補。
