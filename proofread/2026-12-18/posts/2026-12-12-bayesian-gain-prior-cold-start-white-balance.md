---
title: "產線白平衡校正冷啟動太慢？用歷史資料的貝葉斯 Gain 先驗，讓 DDC/CI 閉式校正少跑幾輪"
date: 2026-12-12
tags: [DDC/CI, MCCS, 白平衡, 校正, Python, 自動化]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序", "CA-410 指令集遠端控制：色度 xyY、色溫、DeltaE 量測自動化"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: practitioner
sources_checked: 2026-12-12
---

## 前置知識

產線白平衡校正，簡單來說就是讓每台出廠的顯示器，白場的 xy 色度都落在目標白點（個人經驗推論：常取 D65，約 0.3127, 0.3290）[^1]。韌體透過 DDC/CI 把 R/G/B Gain 寫進 scaler（MCCS VCP 0x16/0x18/0x1A）[^2]，然後用色度計（這裡是 CA-410）量測實際 xyY，比對目標後再調 Gain，這是一個閉式迴圈 [^3]。

類比一下：就像廚師炒菜，先依經驗放鹽（初始 Gain），嘗一口（量測色度），太淡就再加（修正 Gain），重複直到剛好。冷啟動的問題是，新機種或新批次面板像換了新鍋，廚師的經驗不適用，只能從固定預設值（R=G=B=1.0）開始盲試，跑 8–12 輪才收斂到 ΔE00 < 2.0，每輪 DDC/CI 寫入＋CA-410 量測約 400–600 ms，單台 takt 被拉長，UPH 下降 [^4]。

本篇假設你已看過 DDC/CI 基礎與閉式解校正的前置文章，知道 VCP 碼、setvcp 時序與 CA-410 量測流程；重點在於如何用歷史校正資料，給冷啟動一個「更好的起跑點」。

## 技術核心

貝葉斯 Gain 先驗的核心想法：以歷史校正記錄（序號、panel lot、供應商、溫度、過去 N 台的最終 Gain）建立先驗分佈 P(Gain｜條件)，冷啟動時直接從先驗取初始 Gain，每完成一台校正，將實際最終 Gain 寫回歷史庫，後驗成為下一台的先驗。

校正迴流如下：

```mermaid
%% 圖：貝葉斯 Gain 先驗白平衡校正迴流
flowchart TD
    A[讀取歷史校正紀錄] --> B[依 panel_lot＋supplier＋溫度建立先驗]
    B --> C[冷啟動：取先驗 mu 作為初始 RGB Gain]
    C --> D[DDC/CI 寫 VCP 0x16/0x18/0x1A，等 scaler commit-done]
    D --> E[CA-410 量測 xyY]
    E --> F[計算 ΔE00 與目標 D65]
    F --> G{ΔE00 < 2.0？}
    G -->|是| H[儲存最終 Gain 寫回歷史庫]
    G -->|否| I[比例控制修正 Gain，限幅 0.5~1.5]
    I --> D
```

DDC/CI 與 MCCS 相關位址與碼（VCP 碼與 I2C 位址為 MCCS／DDC/CI 規格定義 [^2][^6]；VCP 0xD6 與 scaler register 為示意）：

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| DDC/CI 設備位址 | 7-bit | Slave Addr | 公開：DDC/CI 設備位址 [^2][^7] | 0x37 |
| VCP 0x10 | 1 byte | 亮度 | 公開：MCCS VCP 0x10 [^2][^6] | 待查證 |
| VCP 0x16 | 1 byte | R gain | 公開：MCCS VCP 0x16 紅色 gain [^2][^6] | 待查證 |
| VCP 0x18 | 1 byte | G gain | 公開：MCCS VCP 0x18 綠色 gain [^2][^6] | 待查證 |
| VCP 0x1A | 1 byte | B gain | 公開：MCCS VCP 0x1A 藍色 gain [^2][^6] | 待查證 |
| VCP 0xD6 | 1 byte | Save to NVRAM | 示意：廠商專屬 VCP，非 MCCS 標準 | 待查證 |
| REG_SCALER_RGB_GAIN | 示意 | RGB gain register | 示意位址，非實際晶片規格 | 0x02C0 |
| REG_SCALER_COMMIT | 示意 | Commit | 示意位址 | 0x02C4 |
| REG_SCALER_COMMIT_DONE | 示意 | Commit-done flag | 示意位址 | 0x02C8 |

> **注意**：REG_SCALER_* 位址為示意，非實際晶片規格；實際位址須對照 scaler SDK（RTD/Novatek/MStar NDA 文件），不可直接用於量產。

Python 骨架（DDC/CI VCP 碼與 I2C 位址 0x37 為公開規格；Scaler register 為示意，i2c-dev ioctl 細節待查證 [^7]）：

```python
DDC_CI_SLAVE_ADDR = 0x37          # 公開：DDC/CI 設備位址（ddcutil、MCCS）
VCP_RED_GAIN   = 0x16             # 公開：MCCS VCP 0x16 R gain
VCP_GREEN_GAIN = 0x18             # 公開：MCCS VCP 0x18 G gain
VCP_BLUE_GAIN  = 0x1A             # 公開：MCCS VCP 0x1A B gain
VCP_SAVE       = 0xD6             # 示意：store 至 NVRAM（廠商專屬 VCP，非 MCCS 標準）
DDC_CI_RETRY_MAX = 3              # 業界慣例：至少重試 3 次（參考既有筆記 notes/2026-11-10，具體出處待查證）
DDC_CI_SETTLE_MS = 40             # 示意：setvcp 後等待，依 scaler vblank 週期標定（待查證）
```

關鍵修正點：
1. 冷啟動先驗：不再從固定 1.0 開始，依 panel_lot＋supplier＋溫度從歷史紀錄取 mu 作為初始 Gain。
2. 寫後讀回＋commit-done：DDC/CI setvcp 後要 verify（個人經驗推論），並等待 scaler commit-done 旗標，避免量測舊值。
3. Gain 限幅：避免閉式解在低灰階雜訊下產生極端 Gain。
4. 歷史回寫：每台校正完成後將最終 Gain 寫回 JSON 歷史庫，後驗成為下一台的先驗。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 顯示器產線白平衡校正站，DUT 連上 Chroma 2238 訊號產生器輸出固定白場圖案，CA-410 探頭量測 xyY，Python 腳本透過 DDC/CI 寫入 MCCS VCP 0x16/0x18/0x1A（R/G/B gain）做閉式解校正。冷啟動時，初始 Gain 設為出廠預設 1.0，校正腳本需要 8–12 次迭代才收斂到 ΔE00 < 2.0，每次迭代 DDC/CI 寫入＋CA-410 量測約 400–600 ms，單台 takt 被拉長，UPH 下降。客訴症狀：同一機種不同校正站首次通過率（FPY）不一致，低灰階白點偏移頻繁觸發 rework。

根因有四：
1. 初始 Gain 無歷史參考：每次從固定預設值開始，與實際面板白點偏差大，閉式解需要多次迭代才能收斂。冷啟動下，panel 光譜與上一批次不同，舊 NVRAM Gain 反而成為負向先驗。
2. DDC/CI 寫入與量測不同步：setvcp 回 ACK 不代表 gain 已生效到 panel（scaler 可能在下一個 vblank 才 commit）。腳本若立即量測，會讀到舊亮度/色度，導致誤判收斂、過早終止或震盪。
3. CA-410 低亮度量測不確定度：低灰階（< 20 cd/m²）光子散粒雜訊與暗電流導致 xyY 散佈大，作為閉式解輸入時會放大 Gain 修正量，造成校正震盪。
4. 多站共享 CA-410 探頭與 Chroma 訊號源：排序不當時，站 A 量測中站 B 已換圖案，量測值與圖案不匹配，校正結果雜亂。

## 新人避坑指南

- DDC/CI 的 ACK 只代表匯流排層收到指令，不代表 scaler 已把 Gain 套到面板；寫後讀回與 commit-done 是分開的兩道門檻，缺一不可。
- 低灰階量測雜訊大，收斂門檻要大於儀器精度（個人經驗推論）（CA-410 色度 ±0.002 @100 cd/m² [^5]），否則雜訊會被當成真實色差，觸發過度修正與震盪。
- 多 DUT 並行時，同一 I2C 匯流排不可同時交易；站級 flock 要包住整段 DDC/CI 交易，否則站 A 量測時站 B 已換圖案，資料對不上。
- Gain 寫入後要等 scaler commit-done（vblank 邊界），否則畫面可能出現半新半舊或撕裂。
- 歷史庫的 panel_lot／supplier 欄位必填，否則先驗退回冷啟動預設 1.0，加速效果歸零。
- Scaler register 位址若非出自公開 datasheet，一律當作示意，註明「非實際晶片規格」，不要直接燒進量產 FW。

## 思考題

如果歷史庫是空的（全新機種、第一台），貝葉斯先驗該怎麼處理？答案：退回全域先驗（出廠預設 1.0，較大 sigma），先跑幾台建立基準，再漸進收斂；這個 sigma 初始值與溫度區間（±5℃）為個人經驗推論，非規格規定，產線導入前需以歷史資料驗證（待查證）。

<details>
<summary>參考做法（點擊展開）</summary>
先用出廠預設 1.0 做首台校正，把結果寫回歷史庫；第二台起才有匹配的 panel_lot＋supplier 先驗可用。溫度若超過 ±5℃ 區間，也視為無匹配，退回全域先驗。
</details>

## 常見問題

### DDC/CI setvcp 回 ACK 後，可以立刻讓 CA-410 量測嗎？

不可以。ACK 只到匯流排層，scaler 可能在下一個 vblank 才 commit Gain；應寫後讀回驗證，並等待 commit-done 旗標或 vblank 邊界後再量測，否則會讀到舊色度。

### 貝葉斯先驗的 sigma 怎麼來？

來自歷史紀錄的樣本標準差；只有一筆時用預設 0.10，零筆時退回全域先驗 sigma 0.15。這些數值為腳本預設，非規格規定（待查證）。

### CA-410 低於 20 cd/m² 量測該怎麼辦？

低亮度光子散粒雜訊與暗電流大，xyY 散佈大；建議分檔 timeout、提高量測門檻大於儀器精度，避免雜訊觸發過度修正（待查證具體 CCMX/CCSS 修正細節）。

## 參考資料

[^1]: Konica Minolta, "CA-410 Communication Specifications", Version 1.08, KMSE AA1J-CS.08E，CA-410 通訊協定（USB CDC／RS-232C）、COM/SCS/ETR/MMS 指令、量測流程、錯誤碼。URL: https://www.konicaminolta.com.cn/instruments/download/software/driver/ca-410a_cs0108e_eng.pdf（頁碼待查證）
[^2]: ddcutil，DDC/CI 控制工具，DDC/CI 設備位址 0x37、VCP 0x10/0x16/0x18/0x1A、getvcp/setvcp 語義。URL: https://ddcutil.freedesktop.org/（webfetch 抓取失敗，URL 待驗證；資訊來自既有筆記，標示待查證）
[^3]: Konica Minolta, "Display Color Analyzer CA-410" catalogue，CA-410 主要規格（輝度 0.001–5,000 cd/m²、色度 ±0.002 @100 cd/m²、USB2.0／RS-232C）。URL: https://www.konicaminolta.com/instruments/download/catalog/display/pdf/ca410_catalog_eng.pdf（頁碼待查證）
[^4]: 情境模擬數字（8–12 次迭代、ΔE00 < 2.0、400–600 ms／輪）來自本工作區研究筆記 notes/2026-12-12-thC-bayesian-gain-prior-cold-start-calibration.md，屬情境模擬（依公開規格推演），非真實產線資料。
[^5]: Konica Minolta CA-410 規格，色度 ±0.002 @100 cd/m²；出處同 [^3]，頁碼待查證。
[^6]: MCCS (Monitor Control Command Set)／DDC/CI 規格，VCP 碼定義。來源：VESA／MCCS 公開規格（會員規格，全文需 NDA）；VCP 0x16/0x18/0x1A 為 R/G/B gain 的說法來自既有筆記 notes/2026-11-10、notes/2026-11-02，具體章節與頁碼待查證。
[^7]: Linux kernel i2c-dev 文件（I2C 介面用戶空間 API）。URL: https://www.kernel.org/doc/html/latest/i2c/i2c-dev.html（webfetch 回傳 404，正確路徑待查證；資訊來自既有筆記，標示待查證）
