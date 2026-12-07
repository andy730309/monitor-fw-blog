# 校稿報告

日期：2026-12-07。對象是本包 9 篇，修正稿在 `proofread/2026-12-07/posts/`。這是草稿，沒有改 `_posts/`，沒有合併。`_config.yml` 的 `exclude:` 加了 `proofread/`，避免 Jekyll 把這批帶 front matter 的 Markdown 發成頁面。

7 篇是佇列新稿（12/05–12/06）。2 篇是 12/07 已寫出、尚未寫進 `proofread-queue.jsonl`：`2026-12-07-3d-lut-tetrahedral-interpolation-vrr-precision-performance.md`、`2026-12-07-thC-static-analysis-cppcheck-clang-tidy-ci.md`。

缺稿未校、本包也沒有：`2026-11-16-pwm-frequency-bit-depth-dithering-frc.md`。12/04 那份報告已經記過，同主題完整稿不在這次範圍。

## 怎麼校

用語依 glossary：禁用詞改成台灣用詞（韌體、解析度、更新率、頻寬、連結、訊號、暫存器、位元組、影片、螢幕、記憶體、預設、資訊、軟體、硬體、晶片、資料、網路、除錯、匯流排等）。「優化」保留。標點改全形，程式碼、URL、版本號、YAML 不動。六段式標題收成規定的六個名稱；`常見問題` 放在思考題和參考資料之間。

數字、十六進位位址、版本號、頁碼都沒有改，也沒有新編頁碼或新網址。關鍵規格說法若前後矛盾，或完全沒有出處，只在句末加「待查證」，不選一個數字來替換。有寫出處、但這次沒有逐頁對規格 PDF 的句子，沒有改成待查證。

P1 用這次任務的定義：會誤導讀者的技術錯誤、編造或無法查證的關鍵數據、規格引用錯誤。下表的「是否有 P1」指原稿裡有沒有這類問題。有的已改正文字（例如 VCP 全名、0x37 被寫成 VCP 碼），有的只標待查證、數字仍是原文。

圖：live mermaid 與框線字元圖都留在原稿位置，沒有轉 SVG，也沒有新畫。站台 SVG 路徑（`/monitor-fw-blog/assets/img/posts/...`）沒有改。這批沒有框線字元圖。

## 總數

- 修正稿：9 篇
- 修改量級：小 1、中 4、大 4
- 有 P1 的篇數：7
- P1 則數：38
- 待查證條數：53（與 P1 有重疊；同一件事可能兩邊都列）
- live mermaid：7 篇、8 個區塊
- 框線字元圖：無
- 依 level 常見對照補上的 `roadmap_stage`（非作者原值）：
  - `2026-12-06-hdcp23-dp21-uhbr-lttpr.md`：advanced → senior

## 總表

| 檔名 | 修改量級 | 主要問題 | 待查證項數 | 是否有 P1 |
|---|---|---|---:|---|
| 2026-12-05-automation-test-framework-plugin-architecture-instrument-driver-abstraction.md | 中 | 色度計、匯流排、行程；終止字元與 1 秒、0.002 無出處 | 5 | 是 |
| 2026-12-05-monitor-test-automation-plugin-architecture.md | 中 | 標題多一層井號；色度計、匯流排、程式碼、行程；參考資料改成註腳 | 0 | 否 |
| 2026-12-05-thC-plugin-architecture-instrument-driver-abstraction.md | 中 | VCP 全名寫錯；色度計、匯流排；加總鎖改互斥鎖 | 1 | 是 |
| 2026-12-06-cross-protocol-edid-displayid-cache-coherency.md | 大 | 100ms 與常見問題打架；0x30 標成 SCDC；HPD 電平；讀取沒拿鎖；整段頁碼 | 10 | 是 |
| 2026-12-06-hdcp23-dp21-uhbr-lttpr.md | 大 | LTTPR 全名與引入版本；2ms 與 RTT；3 秒對 200 ms；兩個 lane count 位址；0x0010 對 4 lanes | 10 | 是 |
| 2026-12-06-hdr-tone-mapping-curve-clip-rolloff-hgig.md | 中 | AVI、0x07、HF-VSDB 混成一件事；0x37 標成 VCP；cd/m² 除以 10000 當成 maxLum | 9 | 是 |
| 2026-12-06-misra-c-2025-deviation-management.md | 小 | 提示框標籤改成粗體「注意」 | 3 | 否 |
| 2026-12-07-3d-lut-tetrahedral-interpolation-vrr-precision-performance.md | 大 | 更新率用詞；33³ 對 32768；S15.16 對 16-bit；DP 案例用 SCDC 與 HF-VSDB；0x62 寫成白平衡 | 15 | 是 |
| 2026-12-07-thC-static-analysis-cppcheck-clang-tidy-ci.md | 大 | 思考題與常見問題是白平衡稿貼進來的，已換成本文範圍內的題，沒有新數字 | 0 | 是 |

## 已在 `_posts/` 的同名檔

這 9 個檔名目前都不在 `main` 的 `_posts/`。沒有已發布版可對。

## 各篇

### 2026-12-05-automation-test-framework-plugin-architecture-instrument-driver-abstraction.md

修改量級：中。來源：佇列新稿。

修改要點：
- 彩度計改為色度計，總線改為匯流排，進程改為行程
- 測試碼改為測試程式碼
- 工務實務改為工程實務
- 問答半形冒號改為全形
- 正文補上既有參考資料的註腳
- 終止字元、1 秒／次、容差 0.002 標待查證，字元與數字未改

P1：
- 【無法查證的關鍵數據】「Chroma `\n`、CA-410 `\r`、Quantum Data Telnet 需處理 IAC `0xFF`」已標待查證。避坑表把終止字元寫成事實，同句沒有手冊頁碼。未改字元。
- 【無法查證的關鍵數據】「低亮度約 1 秒/次」已標待查證。常見問題用這個秒數推動非同步改寫，沒有手冊頁碼。未改數字。
- 【無法查證的關鍵數據】「tolerance = 0.002」已標待查證。範例把 0.002 當成 D65 通過門檻，全文沒有頁碼或 URL。未改數字。

P2／P3：
- P2：live mermaid 見圖節，發布前要轉 SVG
- P3：示意程式的量測回傳值已標模擬，維持原樣

待查證：
- Chroma 用換行、CA-410 用 CR、Quantum Data 要處理 IAC 0xFF，沒有手冊頁碼
- CA-410 低亮度約 1 秒／次
- D65 容差 0.002
- CA-410 通訊規格，原文已標 NDA、待查證
- Chroma 2238／2702 手冊，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid graph TB：自動化測試框架插件化架構

### 2026-12-05-monitor-test-automation-plugin-architecture.md

修改量級：中。來源：佇列新稿。

修改要點：
- `### ###` 收成 `###`，問句補上問號
- 彩度計改為色度計，總線改為匯流排，測試代碼改為測試程式碼，進程改為行程
- SCPI 協議改為 SCPI 協定
- 章節之間的水平線刪除
- 參考資料的編號清單與重複註腳收成四則 kramdown 註腳，URL 未改

P1：
- 無

P2／P3：
- P2：live mermaid 見圖節，發布前要轉 SVG
- P3：情境裡的 40 個檔、FPY 降 18% 留在已標示的情境模擬，沒有當成規格

待查證：
- 無

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid graph TD：自動化測試框架插件化架構與 IDAL 資料流

### 2026-12-05-thC-plugin-architecture-instrument-driver-abstraction.md

修改量級：中。來源：佇列新稿。

修改要點：
- VCP 全名改為 Virtual Control Panel（虛擬控制面板）
- 彩度計改為色度計，總線改為匯流排
- 加總鎖改為互斥鎖

P1：
- 【技術錯誤】「VCP（Video Control Program，視訊控制程式）」已改正文字。VCP 是 Virtual Control Panel。寫成視訊控制程式會讓人去找錯文件。

P2／P3：
- P2：live mermaid 見圖節，發布前要轉 SVG
- P3：示意程式回傳的 xyY 已標模擬範例

待查證：
- DDC/CI 0x37 是否每一機種都固定，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：儀器熱插拔與 DDC/CI 讀寫流程

### 2026-12-06-cross-protocol-edid-displayid-cache-coherency.md

修改量級：大。來源：佇列新稿。

修改要點：
- mermaid 標題列移進程式碼區塊
- 輔助通道（AUX）第一次出現改成規定寫法，總線改為匯流排
- 提示框改成規定的標籤
- 100ms、0x30／0x31、HPD 電平、讀取鎖、整段頁碼、兩種 fallback 模式標待查證，數字與位址未改
- 問答半形冒號改為全形，答案前的 A1：刪除
- 點名 Realtek 的讀取鎖改成某 Scaler 廠，不把行為寫成該廠規格

P1：
- 【無法查證的關鍵數據】「HPD Low Pulse 寬度需 ≥ 100ms 才能可靠觸發」已標待查證。技術核心與驗收表把 100ms 寫成必要條件，常見問題寫規格沒有強制毫秒數。未改數字。
- 【規格引用錯誤】「0x30/0x31（SCDC）」已標待查證。這兩個位址被標成 SCDC。未改位址。
- 【技術錯誤】「電平邏輯相反（DP HPD High = 插入，HDMI 視實作而定）」已標待查證。前半說電平相反，後半又說 HDMI 視實作而定。未改電平定義。
- 【技術錯誤】「while (g_edid_lock) 之後直接 memcpy」已標待查證。上文要求取得鎖，讀取函式只等待、沒有把鎖設上。未改控制流程。
- 【規格引用錯誤】「標準 PDF p.1–45、p.1–68、p.1–300」已標待查證。三則註腳用整段頁碼充當單一主張的頁序。未改頁碼。
- 【無法查證的關鍵數據】「通常是 640×480@60Hz 或 1024×768@60Hz」已標待查證。同一句給兩種預設模式，出處只有檔名。未改數字。

P2／P3：
- P2：live mermaid 見圖節，發布前要轉 SVG
- P2：思考題點名 DP §2.2.3.1 與 HDMI §10.2，沒有 PDF 頁碼。那是要讀者去查，沒有改成待查證
- P3：表 1 是結構欄位，不是位址表

待查證：
- HPD Low Pulse ≥ 100ms 被寫成必要條件，常見問題又說規格沒有強制毫秒數
- 0x30／0x31 被標成 SCDC
- HDMI 與 DP 的 HPD 電平被寫成相反
- 讀取函式只等鎖，沒有取得鎖
- E-EDID 註腳標成 PDF p.1–45
- DisplayID 註腳標成 PDF p.1–68
- DP 2.1 註腳標成 PDF p.1–300
- checksum 失敗後的預設模式同時寫 640×480@60Hz 與 1024×768@60Hz
- HDMI 2.1b PDF，原文已標待查證
- DP 2.1 CTS，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：跨協定 EDID/DisplayID 快取讀取與更新流程

### 2026-12-06-hdcp23-dp21-uhbr-lttpr.md

修改量級：大。來源：佇列新稿。

修改要點：
- 依 level 常見對照補 `roadmap_stage: senior`，非作者原值
- 案例標題收成 `## 真實血淚案例`
- LTTPR 全名改為 Link Training Tunable PHY Repeater
- 連結、頻寬、匯流排、認證；調證改為認證
- 多一個 `</details>` 刪掉
- 參考資料改成 kramdown 註腳，URL 未改（含網址裡的 Comppliance）
- 2ms、3 秒、200 ms、0x0010、兩個 lane count 位址、錯誤碼名稱標待查證，數字與位址未改

P1：
- 【技術錯誤】「LTTPR（Linear Time-Phase Equalizer）」已改正文字。公開名稱是 Link Training Tunable PHY Repeater。
- 【規格引用錯誤】「是 DP 2.1 規範引入的功能」已標待查證。同篇參考資料 4 談的是 DP 1.4a。未改版本號。
- 【規格引用錯誤】「先讀取 F0000h 計數，確認上一次 discovery 完成（計數歸零）」已標待查證。第 4.3 節沒有 PDF 頁碼，計數歸零的語意也沒有頁碼。未改位址。
- 【無法查證的關鍵數據】「HPD 脈衝寬度必須大於 locality check RTT 的最小門檻 2ms」已標待查證。HPD 脈寬與 locality check RTT 被寫成同一個門檻。未改 2ms。
- 【無法查證的關鍵數據】「超過 CTS 規範的 3 秒上限……無法在 200 ms 內完成」已標待查證。3 秒與 200 ms 寫在同一主張裡，沒有頁碼，也沒說明是不是兩個計時。未改數字。
- 【技術錯誤】「DPCD 0xF028Fh (UHBR Main Link Lane Count)」已標待查證。示意程式把 lane count 寫在 F0000h＋0x02，這一節又放在 0xF028Fh。未改位址。
- 【技術錯誤】「UHBR20 設為 0x0010 (4 lanes)」已標待查證。0x0010 被寫成 4 lanes，沒有頁碼。未改數字。
- 【規格引用錯誤】「錯誤碼為 HDCP_ERROR_AUTH_REPEATER_TIMEOUT」已標待查證。這個識別字沒有出處。未改名稱。
- 【規格引用錯誤】「VSF TR-10-5」已標待查證。文件標題是 ST 2110／IPMX，本文拿它支撐 DP Repeater 時序。URL 未改。

P2／P3：
- P2：篇名是英文，這輪沒有改寫
- P2：沒有常見問題。規格把它當建議節，不是六段式缺節
- P2：DP 2.1 Specification Release 2.0 這個版本稱呼沒有逐頁核對，數字未改
- P3：情境裡的 3%、80us、3.2 秒、0.1%、2.8 秒留在已標示的情境模擬

待查證：
- LTTPR 是否 DP 2.1 才引入，同篇參考資料談 DP 1.4a
- F0000h 計數歸零是否代表 discovery 完成，以及 AKE 是否因此被截斷
- `HDCP_ERROR_AUTH_REPEATER_TIMEOUT` 沒有出處
- HPD 2ms 與 locality check RTT 被寫成同一個門檻
- CTS 3 秒上限與 200 ms 傳輸時間
- F0002h 與 0xF028Fh 都被寫成 lane count
- 0x0010 被寫成 4 lanes
- Repeater ID List 安全幅 2.5 秒
- VSF TR-10-5 用來支撐 DP UHBR 的 Repeater 時序
- 五則規格註腳的 PDF 頁碼

### 2026-12-06-hdr-tone-mapping-curve-clip-rolloff-hgig.md

修改量級：中。來源：佇列新稿。

修改要點：
- 0x37 的欄位從「VCP 位址」改成「DDC/CI I2C 位址」，0x37 未改
- 註解裡的「DDC/CI 0x50」改成 EDID I2C 0x50，不是 DDC/CI 0x37
- AVI InfoFrame、type 0x07、HF-VSDB 標成三種結構，0x07 未改
- `panel_peak / 10000` 標待查證，係數 1.5 與 0.5 未改
- 註腳「約第 12 頁」「約第 23 頁」標成非整頁核對

P1：
- 【技術錯誤】「HDMI AVI InfoFrame 0x07（HF-VSDB）也需同步寫入 MaxCLL/MaxFALL」已標待查證。AVI InfoFrame、InfoFrame type 0x07、HF-VSDB 被寫成同一件事。未改 0x07。
- 【技術錯誤】「DDC/CI 0x37」欄位寫成「VCP 位址」已改正文字。0x37 是 I2C 位址，不是 VCP 碼。同段註解把 EDID 0x50 寫成 DDC/CI，一併改了稱呼，位址未改。
- 【無法查證的關鍵數據】「ks = 1.5f * panel_peak / 10000.0f - 0.5f」已標待查證。把 cd/m² 除以 10000 當成 BT.2390 的 maxLum。係數未改。
- 【規格引用錯誤】「約第 12 頁」「約第 23 頁」已標待查證。頁碼是搜尋摘錄的約數，不是 PDF 頁序。未改頁碼。

P2／P3：
- P2：live mermaid 見圖節，發布前要轉 SVG。圖內仍寫 KS = 1.5 × maxLum − 0.5，未改公式
- P3：HGIG、MaxCLL 位元定義、PQ 係數，原文已經標待查證

待查證：
- AVI InfoFrame、InfoFrame type 0x07、HF-VSDB 被寫成同一結構，寫入方向沒有頁碼
- 程式把 panel 峰值 cd/m² 除以 10000 當成 BT.2390 的 maxLum
- BT.2408 約第 12 頁
- BT.2390 約第 23 頁
- MaxCLL／MaxFALL 位元定義，原文已標待查證
- HGIG 參數，原文已標待查證
- PQ 逆 EOTF 係數，原文已標待查證
- BT.2100 頁碼，原文已標待查證
- BBC HLG 文件頁碼，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：HDR tone mapping 參數讀取與 vblank 原子 commit 流程

### 2026-12-06-misra-c-2025-deviation-management.md

修改量級：小。來源：佇列新稿。

修改要點：
- 提示框改成第一行粗體「注意」

P1：
- 無

P2／P3：
- P2：`level` 是 intermediate，`roadmap_stage` 是 senior。這是作者原值，沒有改
- P2：live mermaid 見圖節，發布前要轉 SVG
- P3：參考資料同時有條列 URL 與註腳，URL 未刪

待查證：
- Rule 11.4 條號，原文已標待查證
- MISRA C:2025 相對 C:2023 的規則條號差異，原文已標待查證
- MISRA Compliance:2020 各節 PDF 頁碼，註腳已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：MISRA 合規與 deviation 流程

### 2026-12-07-3d-lut-tetrahedral-interpolation-vrr-precision-performance.md

修改量級：大。來源：今日新寫，尚未入隊。

修改要點：
- 刷新率改為更新率，資料、程式碼用詞一併改，含篇名、表格與 mermaid 節點
- 問答半形冒號改為全形
- 33³ 與 32768、20-bit／22-bit、60%、S15.16、SCDC、HF-VSDB、0x62、低更新率結論、ΔE00 門檻、DSC 1–2 幀標待查證，數字未改
- 具名廠牌的累加器位寬改成不指定廠牌

P1：
- 【技術錯誤】「33³……32768 個頂點」已標待查證。33³ 與 32768 對不上。未改任一數字。
- 【技術錯誤】「drm_color_lut32 為 16-bit per channel (S15.16)」已標待查證。S15.16 不是 16-bit。287 KB 依 16-bit×4 通道估算，元素大小前後不一致。未改算式。
- 【無法查證的關鍵數據】「10-bit 至少 20-bit，12-bit 至少 22-bit，才能保證 <0.5 LSB」已標待查證。理論表、避坑與 mermaid 都把它寫成該做的配置。未改位數。
- 【無法查證的關鍵數據】「Realtek RTD、Novatek、MStar……16-bit 或 18-bit 累加器」已標待查證。廠牌與位寬沒有公開頁碼。已拿掉具名廠牌，位數未改。
- 【技術錯誤】「DP 2.1 UHBR10 link training 正常，SCDC 無錯誤計數」已標待查證。SCDC 是 HDMI 的通道。未改寫法裡的縮寫。
- 【技術錯誤】「HF-VSDB 宣告 VRRmin=48, VRRmax=144」已標待查證。案例走的是 DP UHBR，HF-VSDB 是 HDMI EDID。數字未改。
- 【規格引用錯誤】「VCP 0x62 (白平衡)」已標待查證。公開 MCCS 這個碼是喇叭音量。未改位址。
- 【技術錯誤】「插值精度在低更新率（48Hz）時明顯劣化」已標待查證。選型表寫低更新率改走 tetrahedral 換精度。未改結論。
- 【無法查證的關鍵數據】「ΔE00 < 1.0」「ΔE00 < 0.5」已標待查證。DisplayHDR 與 BT.2390 的門檻沒有頁碼。未改數字。
- 【規格引用錯誤】「https://www.itu.int/rec/T-REC-BT.2390/en」已標待查證。路徑是 ITU-T，BT.2390 是 ITU-R Report。網址未改。
- 【無法查證的關鍵數據】「DMA 搬運佔 vblank 比例可能超過 60%」已標待查證。沒有出處。未改數字。
- 【無法查證的關鍵數據】「DSC 有 prefill 期間（通常 1–2 幀）」已標待查證。「通常」沒有頁碼。未改數字。

P2／P3：
- P2：live mermaid 見圖節。選型圖仍把 10-bit 畫成設定 20-bit、12-bit 畫成 22-bit，未改圖內數字
- P3：vblank 10% 的表已標假設。情境裡的 ΔE00 1.8／3.2／0.6／1.1 原文已標待查證

待查證：
- 33³ 與 32768 個頂點不一致
- 10-bit 要 20-bit、12-bit 要 22-bit，以及 <0.5 LSB
- 情境模擬的 ΔE00 1.8／3.2／0.6／1.1，原文已標待查證
- DMA 佔 vblank 可能超過 60%
- 累加器 16-bit 或 18-bit 的廠牌與位寬
- `drm_color_lut32` 同時寫 16-bit 與 S15.16，287 KB 的元素大小跟著不穩
- DP 案例用 SCDC 表示沒有錯誤計數
- DP 案例用 HF-VSDB 宣告 VRRmin＝48、VRRmax＝144
- 低更新率精度變差，與選型表相反
- VCP 0x62 被寫成白平衡
- DisplayHDR 的 ΔE00 < 1.0
- BT.2390 的 ΔE00 < 0.5，連結走 ITU-T 路徑
- DSC prefill 通常 1–2 幀
- scaler 如何取得即時更新率，原文已標待查證
- 累加器位寬能否由 FW 配置，原文已標待查證

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：VRR 更新率感知的 LUT 動態選型決策樹
- mermaid sequenceDiagram：雙 Bank LUT 更新時序圖

### 2026-12-07-thC-static-analysis-cppcheck-clang-tidy-ci.md

修改量級：大。來源：今日新寫，尚未入隊。

修改要點：
- 思考題與常見問題整段是白平衡、Chroma、CA-410、DDC/CI，與靜態分析無關。已改成只重述本文第 1 到第 5 節，沒有新數字
- 技術核心第 7 節標明與真實血淚案例是同一則情境
- 正文補上 cppcheck、clang-tidy、compile_commands 的既有註腳
- 無關的 MCCS、NIST、CA-410、DDC/CI 註腳刪除，URL 沒有改寫進新題
- 章節前的水平線刪除
- 流程面括號裡的多餘空白刪除

P1：
- 【技術錯誤】「同一台 DUT，在校正站 A 通過 (Δxy=0.0015)」已整節替換。思考題是校正站色差題，不是靜態分析。數字沒有改寫進新題。
- 【技術錯誤】「為什麼不直接用 ddcutil setvcp 0x62 做白平衡」已整節替換。常見問題五題都是白平衡與儀器操作，其中 500 ms 與註腳的 DDC/CI 40–200 ms 也不在同一套計時裡。新題只談 suppress、baseline 與 compile database。
- 【規格引用錯誤】「參考資料貼了 MCCS、NIST、CA-410、DDC/CI，正文沒有呼叫」已刪除這些註腳。它們只支撐被換掉的那一節。

P2／P3：
- P2：技術核心第 7 節與真實血淚案例仍是同一則故事，留著，只加了一句說明
- P3：沒有 live mermaid，也沒有框線字元圖

待查證：
- 無。原稿離題段落裡的 Δxy、500 ms、PLL 100–200 ms、管線 300–500 ms、CA-410 DRAIN、VCP 0xDF／0xE0 沒有留在修正稿，也沒有另編數字。
