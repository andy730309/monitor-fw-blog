# 校稿報告

日期：2026-12-18。對象是本包 37 篇（2026-12-07 到 2026-12-17），修正稿在 `proofread/2026-12-18/posts/`。這是草稿，沒有改 `_posts/`，沒有合併。`_config.yml` 的 `exclude:` 本來就有 `proofread/`，這次沒有改設定。

缺稿未校、本包也沒有：`2026-11-16-pwm-frequency-bit-depth-dithering-frc.md`。12/04 與 12/07 那兩份報告已經記過，同主題完整稿不在這次範圍。

## 怎麼校

用語依 glossary：禁用詞改成台灣用詞（韌體、解析度、更新率、頻寬、連結、訊號、暫存器、位元組、影片、螢幕、記憶體、預設、資訊、軟體、硬體、晶片、資料、網路、除錯、匯流排等）。「優化」保留。標點改全形，程式碼、URL、版本號、YAML 的日期與標籤不動。六段式標題收成規定的六個名稱；`常見問題` 放在思考題和參考資料之間。

數字、十六進位位址、版本號、頁碼都沒有改，也沒有新編頁碼或新網址。關鍵規格說法若前後矛盾，或完全沒有出處，只在句末加「待查證」，不選一個數字來替換。有寫出處、但這次沒有逐頁對規格 PDF 的句子，沒有改成待查證。

P1 用這次任務的定義：規格或事實錯誤、疑似編造的數字或頁碼、正文／表格／程式碼／figspec 互相矛盾、可執行程式有嚴重錯誤或缺輸入驗證。下表的「原稿有 P1」指原稿裡有沒有這類問題。有的已改正文字（例如 LTTPR 全名、0x62 被寫成白平衡），有的只標待查證、數字仍是原文。「修正稿仍阻擋」指改完之後，讀者仍會照著一個已知錯誤或自相矛盾的步驟做。已改成「不要當成規格門檻」的句子不算仍阻擋。圖還是 mermaid 或 figspec 佔位，不算這欄的 P1。

圖：live mermaid、figspec 與框線字元圖都留在原稿位置，沒有轉 SVG，也沒有新畫。`2026-12-17-dp21-uhbr20-lttpr-exit-criteria.md` 的 fig-2 到 fig-4 路徑少了 `img/`，已改成 `/monitor-fw-blog/assets/img/posts/...`。其餘 figspec 路徑本來就是這個格式，沒有改字元。

## 總數

- 修正稿：37 篇
- 修改量級：小 5、中 12、大 20
- 原稿有 P1 的篇數：31
- 原稿 P1 則數：149
- 修正稿仍阻擋發布的 P1：1 篇、1 則
- 待查證條數：300（與 P1 有重疊；同一件事可能兩邊都列）
- live mermaid：30 篇、37 個區塊
- figspec 佔位圖：3 篇、12 張
- 框線字元圖：無
- 依 level 常見對照補上的 `roadmap_stage`（非作者原值）：
  - `2026-12-07-thA-vesa-adaptive-sync-mediasync-clearmr-certification-ddc-ci-control.md`：advanced → senior
  - `2026-12-16-thC-host-based-unit-test-unity-cmock-ceedling.md`：intermediate → practitioner
  - `2026-12-16-thb-osd-memory-pool-multilang-hot-switch-fragmentation-bound-oom-fallback.md`：advanced → senior

## 總表

| 檔名 | 修改量級 | 主要問題 | 待查證項數 | 原稿有 P1 | 修正稿仍阻擋 |
|---|---|---|---:|---|---|
| 2026-12-07-thA-vesa-adaptive-sync-mediasync-clearmr-certification-ddc-ci-control.md | 大 | 0x62當白平衡、CTS章節當讀回、等待時間矛盾、避坑貼EDID | 10 | 是 | 否 |
| 2026-12-08-hdcp23-hdmi-ake-reauth-rxstatus-state-machine.md | 小 | 示意位址、提示框標籤、拿掉唯一 | 4 | 否 | 否 |
| 2026-12-08-miniled-zone-duty-hdr-peak-halo-balance.md | 大 | HDR表編碼、30對31、1024對1000、思考題貼DSC | 10 | 是 | 否 |
| 2026-12-08-oled-per-pixel-aging-compensation-lut-dynamic-abl.md | 中 | 圖上30分鐘無正文、開機時數拿掉唯一 | 10 | 是 | 否 |
| 2026-12-08-python-async-ca410-multi-probe-sync-cross-station-aging-compensation.md | 中 | USB匯流排、提示框、±0.002無手冊頁碼 | 2 | 否 | 否 |
| 2026-12-08-thC-ddci-bus-arbitration-deadlock-priority-inversion-bus-reset.md | 中 | getvcp索引矛盾、watchdog重複恢復、標題改匯流排 | 7 | 是 | 否 |
| 2026-12-09-dp21-uhbr20-fec-lttpr-ber-monitoring.md | 大 | LTTPR全名、計數位寬矛盾、重試與時序無出處 | 7 | 是 | 否 |
| 2026-12-10-dp21-uhbr20-fec-negotiation-ber-monitoring-lttpr.md | 大 | LTTPR全名、RS參數對不上、圖與程式路徑不一致 | 5 | 是 | 否 |
| 2026-12-11-chroma-2238-command-queue-pattern-settle-deterministic-timing.md | 中 | 逾時檢查在讀取之後，30次與用語 | 9 | 是 | 否 |
| 2026-12-11-hdmi21b-qms-vrr-hfvsif-avi-coordination.md | 中 | HF-VSIF回退圖與程式不一致，三者未混寫 | 5 | 是 | 否 |
| 2026-12-11-osd-memory-pool-allocator-deterministic-fragmentation-multilang-font-cache.md | 小 | 位址、佇列、注意框，原有待查證保留 | 3 | 否 | 否 |
| 2026-12-11-real-time-3d-lut-interpolation-validation-crc-shadow-compare.md | 大 | 節點數、閃爍門檻、7.9倍與程式逾時對不上 | 11 | 是 | 否 |
| 2026-12-12-bayesian-gain-prior-cold-start-white-balance.md | 小 | 代碼改碼、位址匯流排，表補分隔，roadmap 不改 | 8 | 否 | 否 |
| 2026-12-13-3d-lut-vrr-dynamic-interpolation-jitter-compensation.md | 大 | vblank 矛盾、註解破損、位寬與容量、更新率門檻 | 15 | 是 | 否 |
| 2026-12-13-dp21-mst-lttpr-multi-stream-topology.md | 大 | HBR3 對不上 5.4、FEC 扣法、位元與文末橫線 | 16 | 是 | 否 |
| 2026-12-13-instrument-driver-api-level-hotplug-sandbox.md | 中 | gain 範圍寫法、色度計、提示框與圖題 | 8 | 是 | 否 |
| 2026-12-13-thC-instrument-driver-api-version-compat-hotplug-sandbox.md | 中 | 0x62 與 gain 範圍、色度計、測試程式碼 | 5 | 是 | 否 |
| 2026-12-14-ddcci-mccs-vcp-fuzz-state-machine-boundary.md | 小 | 位址、匯流排、程式碼，問句改完整標題 | 4 | 否 | 否 |
| 2026-12-14-edid-displayid-dynamic-reconstruction-multiport-cache-coherency.md | 大 | DDC 誤作 DDC/CI、LTTPR 全名、384 對 256、熱插百分比 | 15 | 是 | 否 |
| 2026-12-14-miniled-zone-duty-pwm-phase-alignment.md | 中 | 更新率與位址，4 組對 8 組，vblank 微秒無出處 | 8 | 是 | 否 |
| 2026-12-14-thA-edid-displayid-dynamic-reconstruction-hotplug.md | 大 | 640×480 對 1024×768，HPD≥與>，筆數未回寫 | 5 | 是 | 否 |
| 2026-12-15-chroma-ca410-subframe-sync-measurement-window.md | 大 | 0x16 誤寫非標準碼，0xB0 對 0xD6，16 對 16.67 | 10 | 是 | 否 |
| 2026-12-15-hdmi-21b-frl-lane-mapping-swap-detection.md | 大 | 0xA8 誤作 7-bit，lane map 的 0x50 對 0x3FA0 | 10 | 是 | 否 |
| 2026-12-15-oled-burnin-pixel-aging-abl-low-apl-convergence.md | 小 | 位址、驅動、冪次、快閃記憶體，roadmap 未改 | 5 | 否 | 否 |
| 2026-12-16-cross-protocol-edid-displayid-hpd-glitch.md | 大 | HPD脈寬與4ms去抖矛盾、A0h／A4h打架、匯流排用詞 | 8 | 是 | 否 |
| 2026-12-16-hdmi-21b-frl-training-handshake-scdc-initial-read-latency.md | 大 | SCDC同一從位址、tFLT起算、FLT旗標置位前後矛盾 | 11 | 是 | 否 |
| 2026-12-16-hdmi-21b-frl-training-scdc-latency.md | 中 | 正文鏈結改連結、FLT_ready時序與狀態圖矛盾 | 7 | 是 | 否 |
| 2026-12-16-thA-dp-21-uhbr20-exit-criteria-lttpr.md | 大 | LTTPR全名改正、0x102欄位與巨集矛盾、頻寬用詞 | 6 | 是 | 否 |
| 2026-12-16-thC-host-based-unit-test-unity-cmock-ceedling.md | 中 | 補practitioner、VCP全名與0x62白平衡、硬體錯字 | 2 | 是 | 否 |
| 2026-12-16-thb-osd-memory-pool-multilang-hot-switch-fragmentation-bound-oom-fallback.md | 中 | 補senior、補六段、256與128對不上 | 8 | 是 | 否 |
| 2026-12-17-3d-lut-tetrahedral-trilinear-precision-validation.md | 大 | 33³索引與位寬矛盾、ΔE與vblank無出處 | 15 | 是 | 否 |
| 2026-12-17-3dlut-mode-switch-atomic-commit-vrr.md | 中 | 常見問題搬位、圖的1D與20ms對不上 | 5 | 是 | 否 |
| 2026-12-17-dp21-uhbr20-lttpr-exit-criteria.md | 大 | 0x102寫成INTRAHOP、圖路徑缺img、未回讀狀態 | 8 | 是 | 是 |
| 2026-12-17-edid-displayid-version-mismatch-backward-compat.md | 大 | offset0與Tag矛盾、memset清輸入、監測器用詞 | 6 | 是 | 否 |
| 2026-12-17-rl-adaptive-white-balance-calibration.md | 大 | 0x14當紅增益、checksum與輸入未檢查、15對12 | 13 | 是 | 否 |
| 2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter.md | 大 | 脈衝門檻三處不合、checksum會寫壞、快取標題矛盾 | 10 | 是 | 否 |
| 2026-12-17-traceability-requirements-design-testcase.md | 大 | 測試名稱不合、覆蓋率會灌水、圖有表沒有的轉移 | 9 | 是 | 否 |

## 修正稿無阻擋 P1

下面這些修正稿沒有留下會擋發布的 P1。原稿有 P1、但已改正文字或改成不要當成規格門檻的，也列在這裡。等 SVG 補完後，可依圖形狀態再挑上架。標「原稿無 P1」的，原稿就沒有上述 P1。

- `2026-12-07-thA-vesa-adaptive-sync-mediasync-clearmr-certification-ddc-ci-control.md` — 無圖 — 原稿有 P1，修正稿已解除
- `2026-12-08-hdcp23-hdmi-ake-reauth-rxstatus-state-machine.md` — 含 mermaid（2） — 原稿無 P1
- `2026-12-08-miniled-zone-duty-hdr-peak-halo-balance.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-08-oled-per-pixel-aging-compensation-lut-dynamic-abl.md` — 含 mermaid（2） — 原稿有 P1，修正稿已解除
- `2026-12-08-python-async-ca410-multi-probe-sync-cross-station-aging-compensation.md` — 含 mermaid（2） — 原稿無 P1
- `2026-12-08-thC-ddci-bus-arbitration-deadlock-priority-inversion-bus-reset.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-09-dp21-uhbr20-fec-lttpr-ber-monitoring.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-10-dp21-uhbr20-fec-negotiation-ber-monitoring-lttpr.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-11-chroma-2238-command-queue-pattern-settle-deterministic-timing.md` — 含 mermaid（2） — 原稿有 P1，修正稿已解除
- `2026-12-11-hdmi21b-qms-vrr-hfvsif-avi-coordination.md` — 含 mermaid（2） — 原稿有 P1，修正稿已解除
- `2026-12-11-osd-memory-pool-allocator-deterministic-fragmentation-multilang-font-cache.md` — 含 mermaid（2） — 原稿無 P1
- `2026-12-11-real-time-3d-lut-interpolation-validation-crc-shadow-compare.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-12-bayesian-gain-prior-cold-start-white-balance.md` — 含 mermaid（1） — 原稿無 P1
- `2026-12-13-3d-lut-vrr-dynamic-interpolation-jitter-compensation.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-13-dp21-mst-lttpr-multi-stream-topology.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-13-instrument-driver-api-level-hotplug-sandbox.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-13-thC-instrument-driver-api-version-compat-hotplug-sandbox.md` — 含 mermaid（2） — 原稿有 P1，修正稿已解除
- `2026-12-14-ddcci-mccs-vcp-fuzz-state-machine-boundary.md` — 含 mermaid（1） — 原稿無 P1
- `2026-12-14-edid-displayid-dynamic-reconstruction-multiport-cache-coherency.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-14-miniled-zone-duty-pwm-phase-alignment.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-14-thA-edid-displayid-dynamic-reconstruction-hotplug.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-15-chroma-ca410-subframe-sync-measurement-window.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-15-hdmi-21b-frl-lane-mapping-swap-detection.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-15-oled-burnin-pixel-aging-abl-low-apl-convergence.md` — 含 mermaid（1） — 原稿無 P1
- `2026-12-16-cross-protocol-edid-displayid-hpd-glitch.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-16-hdmi-21b-frl-training-handshake-scdc-initial-read-latency.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-16-hdmi-21b-frl-training-scdc-latency.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-16-thA-dp-21-uhbr20-exit-criteria-lttpr.md` — 無圖 — 原稿有 P1，修正稿已解除
- `2026-12-16-thC-host-based-unit-test-unity-cmock-ceedling.md` — 無圖 — 原稿有 P1，修正稿已解除
- `2026-12-16-thb-osd-memory-pool-multilang-hot-switch-fragmentation-bound-oom-fallback.md` — 無圖 — 原稿有 P1，修正稿已解除
- `2026-12-17-3d-lut-tetrahedral-trilinear-precision-validation.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-17-3dlut-mode-switch-atomic-commit-vrr.md` — 含 figspec 佔位圖（4） — 原稿有 P1，修正稿已解除
- `2026-12-17-edid-displayid-version-mismatch-backward-compat.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-17-rl-adaptive-white-balance-calibration.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除
- `2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter.md` — 含 figspec 佔位圖（4） — 原稿有 P1，修正稿已解除
- `2026-12-17-traceability-requirements-design-testcase.md` — 含 mermaid（1） — 原稿有 P1，修正稿已解除

仍阻擋、不在上面的清單：

- `2026-12-17-dp21-uhbr20-lttpr-exit-criteria.md` — 含 figspec 佔位圖（4）
  - 步驟與程式仍讀寫 DPCD 0x102h，並把欄位名叫成 INTRAHOP_AUX_REPLY_INDICATION。已標與 TRAINING_PATTERN_SET 衝突、不可照抄，但操作步驟還在。

## 已在 `_posts/` 的同名檔

這 37 個檔名目前都不在 `main` 的 `_posts/`。沒有已發布版可對。

## 各篇

### 2026-12-07-thA-vesa-adaptive-sync-mediasync-clearmr-certification-ddc-ci-control.md

修改量級：大。來源：本包新稿。

修改要點：
- roadmap_stage 由非法值 advanced 改為 senior，依 level 常見對照，非作者原值
- 監測器改為顯示器，總線改為匯流排，寄存器與地址改為暫存器位址，帧改為幀，規篋改為規範
- VCP 0x62 改寫為 MCCS 喇叭音量，白平衡僅能當廠商私有用法，位址不改
- Adaptive-Sync CTS r1.1 §5.2 被寫成 DDC/CI 必須讀回，改為無頁碼待查證，不要當成規格門檻
- 程式 50ms 與血淚案例 40–200ms 兩邊標待查證，數字不改
- 5×5 對 20 點、9×9 對 64 點，以及 20%／15% 與 Table 2，標待查證，數字不改
- ddcutil 選項被寫成已在 Linux i2c-mux 驗證，改為待查證
- ClearMR 量測條件與 jitter 的必須、符合規範，改為無頁碼待查證
- 避坑第 1、6、7 點原是 EDID、OTA、ROM，已改寫成本文寫過的 VCP、等待時間與 CTS 引用
- 示意程式加註回傳值未檢查、不可照抄；0x7F 當讀回、0x11 當對比不改數字
- 補上參考資料節，只寫原稿未列、沒有 PDF 頁碼

P1（原稿）：
- 【規格引用錯誤】「VCP 0x10 亮度、VCP 0x62 白平衡」已改正文字。MCCS 公開定義裡 0x62 是喇叭音量，不是白平衡。白平衡 gain 不在這則裡改寫成別的位址。修正稿保留 0x62，並寫明拿它當白平衡是廠商私有用法，待查證。
- 【規格引用錯誤】「根據 VESA Adaptive-Sync Display CTS r1.1 §5.2，必須在每次 DDC/CI 寫入後讀回驗證」已標待查證。Adaptive-Sync CTS 的章節被寫成 DDC/CI 寫入後必須讀回，全文沒有 PDF 頁碼。章節號不改。句子改成原文寫法，並寫不要當成該 CTS 章節的規格門檻。Null Message（0x00 0x00）被寫成匯流排忙碌，一併標待查證。
- 【技術錯誤】「至少 50ms 延遲」已標待查證。技術核心的程式把等待寫成 50ms，血淚案例又寫忽略 40–200ms。兩處對不上。兩邊都標待查證，50、40、200 都不改，並寫不要選一個當成規格。
- 【無法查證的關鍵數據】「5×5 G2G 測試矩陣（20 個測點）升級為 9×9 矩陣（64 個測點）」已標待查證。5×5 配 20 點、9×9 配 64 點，邊長與點數對不上，也沒有 PDF 頁碼。同段把 20% overshoot、15% undershoot 與 Table 2（Delta-PQ）寫成 CTS 限制，並稱實測 overshoot 略低於 20%。數字不改，改為不要當成規格門檻。
- 【規格引用錯誤】「--noverify 選項與 --bus 選項已在 Linux kernel i2c-mux 文件中驗證」已標待查證。ddcutil 的選項被寫成已經在 kernel i2c-mux 文件驗證，兩份不是同一份文件。同段又寫可用 ddcutil --get-vcp-version 確認 0x10 與 0x62。0x10 仍寫亮度，0x62 改回喇叭音量。指令名稱不另編。
- 【技術錯誤】「不要只驗 Block 0 checksum」已改正文字。避坑第 1、6、7 點講 Extension checksum、OTA、flash、HPD toggle 與 ROM 唯讀分區。技術核心沒有這些內容，是別篇貼進來的。已改寫成本文寫過的 0x62、50ms 對 40–200ms，以及 CTS 章節號不能當成讀回義務。沒有新數字、沒有新網址。
- 【無法查證的關鍵數據】「CMR 值將無法符合 VESA 1.1 tighter limits」已標待查證。ClearMR 1.1 的相機、光度計、default power-up、最大幀率、關閉 strobing、SuccessiveFrameDuration Tolerance 都被寫成必須符合規範。沒有 PDF 頁碼。條件文字保留，必須與符合規範改成不要當成規格門檻。
- 【程式錯誤】「ddcutil_i2c_read_byte(monitor_addr, VCP_READ_BACK, &received_value)」已標待查證。正文把這段當修正方案，但讀的是 0x7F，不是剛寫的 0x10，回傳值也沒有檢查。0x11 被定義成對比，沒有頁碼。已在註解寫示意、回傳值未檢查、待查證、不可照抄。位址與 50ms、重試 3 次都不改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：重試 3 次只在示意程式裡，已註明不是規格
- P3：情境模擬裡的 4K 240Hz 留著，不當成規格

待查證：
- Adaptive-Sync Display CTS r1.1 §5.2 被寫成 DDC/CI 必須讀回，沒有 PDF 頁碼
- 程式的 50ms 與血淚案例的 40–200ms 對不上
- Null Message（0x00 0x00）被寫成匯流排忙碌，沒有協定頁碼
- 5×5 對 20 點、9×9 對 64 點對不上；20%／15% 與 Table 2（Delta-PQ）沒有頁碼
- 原文稱 9×9 實測平均 overshoot 略低於 20%，沒有出處
- ddcutil 的 --noverify、--bus 被對上 Linux i2c-mux；--get-vcp-version 是否存在沒有頁碼
- 0x62 當白平衡只是廠商私有用法
- 0x11 被定義成對比、0x7F 被定義成寫入讀回，沒有頁碼
- ClearMR 1.1 的量測條件、更嚴限值、SuccessiveFrameDuration，沒有 PDF 頁碼
- 原稿未列參考資料，正文點名的文件沒有 PDF 頁碼

圖：
- 無圖

### 2026-12-08-hdcp23-hdmi-ake-reauth-rxstatus-state-machine.md

修改量級：小。來源：本包新稿。

修改要點：
- 程式註解的示意地址改為示意位址
- RxStatus 是接收端唯一對外窗口，拿掉唯一
- 注意與待查證改成引用區塊，標籤單獨成行
- Python 註解的已查證改成與註腳一致：Table 2.8 的 PDF 頁碼待查證，並註明回傳值未檢查、不可照抄

P1（原稿）：
- 無

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 兩個區塊，留在原位，發布前要轉 SVG
- P2：Python transport.read_word 與 C 的 port write 已標示意，回傳未檢查
- P3：情境模擬寫三個症狀一起消失，數字與時限維持原文

待查證：
- HDCP on HDMI Rev 2.3 Table 2.7／Table 2.8 的 PDF 頁碼
- 2021-07-01 Errata 刪除 Section 2.3 的 20 ms watchdog，PDF 頁碼
- Section 2.6 連續 50 個 data island ECC 錯誤，PDF 頁碼
- 平台 A 的 HDCP2 RX 暫存器位址、ECC 計數器寬度與中斷語義屬 NDA

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：HDCP 2.3 on HDMI 的 AKE 到 READY 握手
- mermaid stateDiagram-v2：Link integrity 失敗後的 REAUTH_REQ 決策

### 2026-12-08-miniled-zone-duty-hdr-peak-halo-balance.md

修改量級：大。來源：本包新稿。

修改要點：
- 總線改為匯流排，帶寬改為頻寬，寄存器改為暫存器，基地址改為基位址，第一次 AUX 寫成輔助通道（AUX）
- source 端改為來源端（source）
- 常見問題 Q1: 到 Q5: 改成三級完整問句，答案去掉 A:
- 注意與待查證改成引用區塊，標籤單獨成行
- mermaid 的圖題註解移進程式碼區塊第一行，節點數字不改
- HDR SMDB 表的 2 bytes、線性 cd/m² 與範例值標待查證，正文 CTA-861-H 與註腳 CTA-861-G 對不上，p.134 與數字不改，寫明不要照表填
- 經驗值約 30 階與程式註解 31 兩邊標待查證
- 圖上 1024 與正文 1000 區域標待查證，不改圖
- HPD 低脈衝 ≥ 1 ms、對比度損失 < 5%、overhead 約 30 kB/s 與約 250 bytes 標待查證
- EDID offset 0x80 被寫成 SMDB 起點，標待查證，不要當成固定位址
- 思考題原是 DSC、slice 與 DPCD，技術核心沒寫，已改成正文的雙 bank、分批與 dirty zone，沒有新數字
- 通常、必須、業界慣例、實測沒有出處的句子改為個人經驗推論或待查證

P1（原稿）：
- 【規格引用錯誤】「MaxLuminance | 3 | 2 bytes | 單位 1 cd/m² | 0x03E8 (1000)」已標待查證。表把三欄寫成各 2 bytes、線性 cd/m²，範例 0x03E8 等於 1000、0x01F4 等於 500、0x0001 等於 0.0001。正文說這是 CTA-861-H Section 7.5.13，註腳 PDF 檔名是 CTA-861-G，頁碼 p.134。長度、單位、範例值、頁碼與網址都不改。表前寫明不要照這張表填 EDID。
- 【技術錯誤】「經驗值約 12%，對應 255 階約 30 階」已標待查證。正文寫約 30 階，程式註解寫 255 * 12% ≈ 31。兩處對不上。30 與 31 都不改，並寫不要選一個當成門檻。
- 【技術錯誤】「write_registers(BASE, new_duty, 1024)」已標待查證。mermaid 的寫入筆數是 1024，正文是 1000 區域與 1000+。圖上數字不改。圖後加一句對不上，不要當成區域數規格。
- 【無法查證的關鍵數據】「需配合 HPD toggle（低脈衝 ≥ 1 ms）」已標待查證。1 ms 被寫成強制來源端重讀 EDID 的低脈衝下限，沒有規格頁碼。數字不改，並寫不要當成 HPD 時序門檻。
- 【無法查證的關鍵數據】「實測對比度損失通常 < 5%」已標待查證。常見問題把對比度損失通常小於 5% 寫成實測結果，沒有出處。5% 不改，並寫不要當成規格門檻。
- 【技術錯誤】「DSC PPS (Picture Parameter Set) 中的 slice_height 與 num_slices」已改正文字。思考題整段在問 DSC 1.2b、slice 與 DPCD，技術核心沒有這些內容，是別的主題貼進來。已改成正文寫過的 1000 區域、2000 bytes、400 kHz、8.33 ms、雙 bank、4–8 批與 dirty zone。沒有新數字，也沒有把 DPCD 位址留在題幹裡。
- 【無法查證的關鍵數據】「扣除 overhead 實際約 30 kB/s」已標待查證。400 kHz 換算約 50 kB/s 是原文的算術。扣 overhead 得到約 30 kB/s、單幀約 250 bytes，沒有出處，卻用來下遠不足 2000 bytes 的結論。數字不改，標待查證，不要當成規格門檻。
- 【規格引用錯誤】「EDID offset 0x80 起：HDR Static Metadata Data Block 位置」已標待查證。0x80 被寫成 HDR SMDB 的固定起點，本文沒有頁碼證明這件事。位址不改，並寫不要把 0x80 當成 SMDB 的固定位址，也不要照上表填。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 一個區塊，留在原位
- P2：CRC16 沒有多項式與失敗處置出處，已標待查證
- P3：情境模擬的 780 nits、45,000:1、82°C、2–3 幀留著，已註明不是規格門檻
- P3：溫度 85°C、75°C、每度 2%、上限 50% 在示意程式裡；常見問題的每度 1–2% 把 2% 含在範圍內，仍是示意

待查證：
- HDR SMDB 表的 2 bytes、線性 cd/m²、0x03E8／0x01F4／0x0001 與所引章節對不上；正文寫 CTA-861-H，註腳檔名是 CTA-861-G，p.134 不改
- halo 經驗值約 30 階與程式註解 31 對不上
- mermaid 寫入筆數 1024 與正文 1000 區域對不上
- HPD 低脈衝 ≥ 1 ms 被寫成重讀 EDID 的條件，沒有頁碼
- 實測對比度損失通常 < 5%，沒有出處
- I2C overhead 約 30 kB/s、單幀約 250 bytes，沒有出處
- EDID offset 0x80 被寫成 HDR SMDB 固定起點
- 晶片 I2C 速率上限、DMA、broadcast／write-all，以及業界慣例的 1 MHz
- 溫度感測是否每 16 區域 1 個，實際量產佈局
- CRC16 的多項式與失敗處置沒有出處

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：Mini-LED Duty Cycle 雙 Bank Vblank-Safe Commit 流程

### 2026-12-08-oled-per-pixel-aging-compensation-lut-dynamic-abl.md

修改量級：中。來源：本包新稿。

修改要點：
- 只拿開機時數當老化指標，拿掉唯一
- 通常要到量產後才被抓到，改為個人經驗推論
- 多數 scaler 沒有浮點單元，補上個人經驗推論
- 狀態圖每 30 分鐘重算，正文沒有這個週期，與 NVRAM 每 60 分鐘落盤不是同一個計時，標待查證，不改圖
- 示意程式每次 tick 都把 total_on_minutes 加一，註明呼叫週期未定義、不可照抄

P1（原稿）：
- 【無法查證的關鍵數據】「Idle --> BuildNext: 每 30 分鐘觸發重算」已標待查證。狀態圖把補償表重算週期寫成每 30 分鐘，正文沒有這個週期。NVRAM 落盤寫的是每 60 分鐘，兩件事不是同一個計時。30 與 60 都不改。圖後寫明不要把 30 分鐘當成規格。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 兩個區塊，留在原位
- P2：示意程式每次 tick 將 total_on_minutes 加一，呼叫週期未定義，已註明不可照抄
- P2：示意表寫 crc 涵蓋老化記錄，示意程式只對 gain_q10 算 CRC，兩邊都已標示意
- P3：案例的 300 小時、約 3%、十分鐘溫度與修完變淡，已標情境假設或情境推演

待查證：
- 補償表欄位與數值是示意，不是晶片真實格式
- 高於 35°C 的溫度因子，以及 55°C、65°C 警戒，是情境假設
- 各家 scaler 與 TCON 的 ABL 實作細節
- 目標面板的 NVRAM 容量與寫入壽命
- 案例約 300 小時、亮度下降約 3%、ABL 關閉後的溫度警戒區，是情境假設
- 量 burn-in 的實驗室 SOP
- DisplayHDR、ENERGY STAR、TCO 對動態亮度的條文
- P-234 全文、Lincoln 白皮書的獨立驗證、2005 LUT 論文細節
- 狀態圖每 30 分鐘重算在正文沒有對應週期，與每 60 分鐘落盤不是同一個計時
- 老化 tick 的呼叫週期未定義

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：OLED 老化補償與動態 ABL 資料流
- mermaid stateDiagram-v2：補償 LUT 雙緩衝 vblank 提交

### 2026-12-08-python-async-ca410-multi-probe-sync-cross-station-aging-compensation.md

修改量級：中。來源：本包新稿。

修改要點：
- USB 總線改為 USB 匯流排
- 提示與注意改成引用區塊，標籤單獨成行
- 十次有八次、通常不成立、藍通道通常衰減、asyncio 通常更好管、手冊通常要登入，改為個人經驗推論或拿掉通常
- ±0.002 沒有手冊頁碼，也沒說明是否與 ΔE*00 同一尺度，標待查證，數字不改
- reconnect 補上示意、回傳值未檢查、不可照抄
- 情境裡的內規 0.5 註明與表 2 一樣是示意門檻，不是驗收值

P1（原稿）：
- 無

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 兩個區塊，留在原位
- P2：條件句的 ±0.002 沒有手冊頁碼，已標待查證，不當成 CA-410 規格重複性
- P2：示意程式的 reconnect 與 measure_color 回傳未檢查，已註明不可照抄
- P3：表 2 的 ΔE*00 0.5、ΔCCT 50 K 已標示意門檻；情境模擬的 UPH、takt、0.8 到 1.5、150 到 300 K 留著

待查證：
- CA-410 完整通訊手冊需登入，骨架裡的指令字串是示意
- ±0.002 沒有手冊頁碼，原文也沒說它和 ΔE*00 是不是同一尺度

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：CA-410 多探頭校正站資料流
- mermaid sequenceDiagram：單站校正循環時序

### 2026-12-08-thC-ddci-bus-arbitration-deadlock-priority-inversion-bus-reset.md

修改量級：中。來源：本包新稿。

修改要點：
- 標題的總線改為匯流排
- 正文唯一改為只有 bus owner thread 會呼叫 ddcutil
- 示意地址改為示意位址，干脆改為乾脆
- 本站通常不會發生，改為本站拓樸下不會發生；不會自動報警與後者通常更便宜，改為個人經驗推論
- getvcp --brief 的 parts[2] 與註解格式對不上，加註不可照抄，索引不改
- watchdog 超時期間會重複呼叫 recover_bus，前三階示意會拋例外並繼續往下，加註不可照抄

P1（原稿）：
- 【程式錯誤】「ddcutil --brief 格式：VCP 10 C <current> <max>」已標待查證。同一函式的註解把 --brief 寫成 VCP、碼、C、current、max，程式卻 return int(parts[2])。依註解，parts[2] 對到的是 C，不是 current。這是修正骨架裡的解析錯誤。索引不改，註解寫明對不上、示意、回傳值未檢查、不可照抄。
- 【程式錯誤】「recover_bus(self.bus_id, reason=f"hold>{self.max_hold_s}s")」已標待查證。watchdog 在持有超時後每個輪詢都呼叫 recover_bus，沒有閂鎖。恢復階梯前三階直接拋例外，例外被接住後會繼續往下，示意程式可能一路走到斷電與重新列舉。已註明示意、不可照抄。輪詢間隔與 timeout 數字不改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 一個區塊，留在原位
- P3：四十分鐘卡死與 UPH 掉一半是情境模擬；max_hold 2.0 秒、deadline 5.0 秒、watchdog 0.2 秒已標示意

待查證：
- UM10204 §3.1.8 與 §3.1.16 的 PDF 頁碼，原文已標，並寫官方 PDF 這次抓取 404
- mux channel 復位要對現場硬體手冊，原文已標待查證
- DUT 端 DDC idle timeout 的 250 ms，原文已標待查證
- ddcutil 的 --maxtries 與 --sleep-multiplier 預設值，原文已標待查證
- 使用者空間能否對這顆橋接器做 9-clock bus clear，原文已標待查證
- getvcp --brief 的 parts[2] 與註解裡的欄位順序對不上
- watchdog 在超時期間重複呼叫恢復，沒有閂鎖

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：單 writer 匯流排排程器，worker 只遞交請求

### 2026-12-09-dp21-uhbr20-fec-lttpr-ber-monitoring.md

修改量級：大。來源：本包新稿。

修改要點：
- LTTPR 全名改為 Link Training Tunable PHY Repeater，鏈路改連結、刷新率改更新率
- 刪掉章節間水平線，常見問題改成完整問句
- 寄存器改暫存器、地址改位址、單比特改單位元，輔助通道第一次寫出 AUX
- 0xF0000、16383 與 0x7FFF、7 次重試、100ms／200ms、圖與程式的 0xF0291 只標待查證，數字未改
- BER 監測程式加註示意且不可照抄，回傳值未檢查

P1（原稿）：
- 【規格引用錯誤】「鏈路訓練中繼器（Link Training Phased Repeater, LTTPR）」已改正文字。LTTPR 公開全名是 Link Training Tunable PHY Repeater。原稿寫成 Link Training Phased Repeater。只改全名與對應中文，沒有改任何位址或次數。
- 【技術錯誤】「讀取 LTTPR 0xF0000 計數」已標待查證。圖把 0xF0000 寫成 LTTPR 計數，正文沒有頁碼。這是位址意義寫錯。mermaid 裡的位址未改，圖後寫明不要照圖把 0xF0000 當中繼器個數。
- 【技術錯誤】「計數器最大值為 16383（0x7FFF）」已標待查證。16383 與 0x7FFF 不是同一個數。表寫 14-bit、bit 15 為有效旗標，程式遮罩卻是 0x7FFF，而且 (1 << 15) 打在 8 位元的 msb 上，有效旗標判斷對不上。數字都保留，沒有改成另一邊。
- 【程式錯誤】「drm_dp_dpcd_readb(aux, DPCD_FEC_ERROR_COUNT_LSB, &lsb)」已標待查證。BER 輪詢寫入與讀取都沒有看回傳值，正文卻把它當修正方案。已在註解寫示意、回傳值未檢查、不可照抄。沒有加新的門檻數字。
- 【無法查證的關鍵數據】「韌體必須實作至少 7 次以上的重試機制」已標待查證。這句把至少 7 次寫成必須。註腳只指向 kernel helper 檔，沒有寫出這個次數的常數或頁碼。7 未改，並寫明不要當成規格門檻。
- 【無法查證的關鍵數據】「強制加入 100ms 內的 wait_fec_status()，並實作每 200ms」已標待查證。案例把 100ms 與 200ms 寫成強制修正，沒有頁碼。圖上的 ≦100ms 是同一件事。時間未改，句子改成不要當成規格門檻。
- 【技術錯誤】「週期性輪詢 0x0281-0x0282 與 LTTPR 0xF0291 BER」已標待查證。圖寫要輪詢 LTTPR 0xF0291，程式 dp_fec_ber_monitor() 只讀 0x0281 與 0x0282。兩處對不上。位址未改，並寫明不要當成同一條監測流程。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 1 個區塊，發布前要轉 SVG
- P2：任一 hop 不支援就必須關閉全連結 FEC，沒有頁碼，已標待查證
- P3：情境模擬的 5 到 10 分鐘、黑畫面 1 至 2 秒維持原樣
- P3：FEC_BER_THRESHOLD_PER_LANE 1000 原文已標示意值

待查證：
- 圖把 0xF0000 寫成 LTTPR 計數，沒有頁碼
- 圖輪詢 LTTPR 0xF0291，程式只讀 0x0281–0x0282
- FEC 等待 100ms、BER 輪詢 200ms，以及程式裡的 10 與 500，沒有頁碼
- 0x0281–0x0282 最大值寫成 16383（0x7FFF），與 14-bit、bit 15、遮罩 0x7FFF 對不上，清零也沒有頁碼
- AUX 至少 7 次重試，註腳沒有這個次數
- 任一 LTTPR 不支援就必須關閉全連結 FEC，沒有頁碼
- 0x091 的 bit 定義，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid graph TD：DP 2.1 FEC 啟用與 BER 監測資料流

### 2026-12-10-dp21-uhbr20-fec-negotiation-ber-monitoring-lttpr.md

修改量級：大。來源：本包新稿。

修改要點：
- LTTPR 全名改為 Link Training Tunable PHY Repeater，信號改訊號、鏈路改連結、芯片改晶片
- 刪掉本文將與血淋淋地，常見問題改成完整問句
- RS(254, 250)、2.4%、5 加 1 個 code，以及 8b/10b 與 UHBR 只標待查證，數字未改
- 0x090、0x282 的 bit7、LTTPR 0xF0294 與 BER 的 10 的負 9、負 18 前後一致，未改
- 圖與程式對 LTTPR 失敗後是否寫 0x120 標待查證
- DSC 必須搭配 FEC 補上既有註腳

P1（原稿）：
- 【規格引用錯誤】「LTTPR（Linear Time-Phase Equalizer）重複器」已改正文字。LTTPR 公開全名是 Link Training Tunable PHY Repeater，不是 Linear Time-Phase Equalizer。只改全名。0x090 與 0xF0294 的公式沒有改，也沒有用另一篇的位址來替。
- 【技術錯誤】「RS(254, 250)……整體 overhead 約為 2.4%」已標待查證。同一句同時寫 RS(254, 250) 的 4 個 parity、overhead 約 2.4%，以及另外 5 個 FEC parity code 加 1 個 CD_ADJ。這三組對不上。數字都保留，並寫明不要當成同一組規格參數。
- 【技術錯誤】「250 個 8b/10b 鏈路符號」已標待查證。技術核心用 8b/10b 描述 FEC block，避坑第 3 點則寫 UHBR 為 128b/132b。原文沒有說明 RS(254, 250) 是否原樣用於 UHBR。參數未改，並寫明不要直接套到 UHBR20。
- 【技術錯誤】「逐級讀取 0xF0294 + (n-1)*8 檢查 capability」已標待查證。圖上讀完 LTTPR 能力後一定寫 0x120。程式在任一中繼器不支援時直接返回，不寫 0x120。兩處對不上。位址與 BER 數字未改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 1 個區塊，發布前要轉 SVG
- P2：啟用狀態輪詢 10 次、每次 10ms，原文未標示意，已加註，數字未改

待查證：
- RS(254, 250) 的 4 個 parity、2.4%、5 加 1 個 code 對不上
- 8b/10b 的 FEC block 與 UHBR 128b/132b 是否同一套 RS(254, 250)
- 圖在讀完 LTTPR 後仍寫 0x120，程式失敗時不寫
- 0x091 欄位定義，原文已標待查證
- 啟用輪詢 10 次、每次 10ms，沒有頁碼

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid graph TD：DP FEC 啟用與位元錯誤監控流程

### 2026-12-11-chroma-2238-command-queue-pattern-settle-deterministic-timing.md

修改量級：中。來源：本包新稿。

修改要點：
- 刪掉唯一、完美假象
- 業界常歸類改成個人經驗推論，低亮度通常要放寬也改成個人經驗推論
- 連續量 30 次標待查證，數字未改
- 指令逾時在 read_until 返回後才檢查，加註示意不可照抄
- VCP 0x62 原本就寫成喇叭音量，位址未改

P1（原稿）：
- 【程式錯誤】「raw = self.ser.read_until(b";")」已標待查證。正文把 timeout 當完成上限，程式卻等 read_until 返回後才拿 timeout_s 比較。讀取會不會在期限內結束，取決於序列埠 timeout，函式裡沒有設定。已加註示意、不可照抄。沒有加新的秒數。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 2 個區塊，發布前要轉 SVG
- P2：連續量 30 次沒有手冊頁碼，已標待查證，不當成規定次數
- P3：情境模擬的重測率、sleep 0.4／0.8／1.2 與 takt 維持原樣

待查證：
- 換圖 settle、命令處理上限、地板時間與 timeout 2.0 秒，沒有手冊頁碼
- 公開手冊未見 IEEE 488.2、*IDN?、*OPC?
- 回應是否以分號結尾，實機格式待查證
- CA-410 重複性、容差、量測速度與官方文件，本地未有
- DDC/CI 回讀容差與套用延遲
- MCCS VCP 精確頁碼
- Chroma 2238 官方 PDF，頁碼來自非官方鏡像
- 連續量 30 次沒有手冊頁碼
- read_until 在 timeout_s 之前沒有設期限

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：ACK 對齊的單筆 outstanding 指令流與換圖後收斂 gate
- mermaid flowchart TD：換圖後的可觀測收斂 gate

### 2026-12-11-hdmi21b-qms-vrr-hfvsif-avi-coordination.md

修改量級：中。來源：本包新稿。

修改要點：
- 摊開改攤開，示意地址改位址，來源端第一次補上 source
- 待查證與注意改成獨立粗體標籤
- AVI InfoFrame、HF-VSIF、HF-VSDB 維持三種物件，未改 type 數字
- 圖 2、案例寫 HF-VSIF 停止宣告就回 STABLE，程式沒有做，標待查證
- 表 2 的 1 到 2 秒加註情境模擬，不是規格常數

P1（原稿）：
- 【程式錯誤】「VRR 一掉或 HF-VSIF 停止宣告就退回 STABLE」已標待查證。圖 2 與案例把 HF-VSIF 停止宣告寫成退回 STABLE。示意程式只讀 REG_HFVSIF_VALID 然後丟掉，沒有清 qms_active。已在程式與案例標待查證，並寫明不要照程式當成已經做了這一步。沒有改位址。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 2 個區塊，發布前要轉 SVG
- P2：表 2 的全畫面黑 1 到 2 秒是情境模擬，已加註非規格常數
- P2：示意暫存器位址已標非實際晶片規格
- P3：情境模擬的 24／30／50／60 切換矩陣維持原樣

待查證：
- QMS 允許的影格率範圍，24／50／60 Hz 不是上下限
- AVI InfoFrame 在 QMS／VRR 期間的更新規則與逐位元欄位
- HF-VSIF 的 VRR／QMS 欄位判讀
- HF-VSDB 的 QMS 支援 bit 與 QMS_TFR_min／max
- 圖 2、案例與程式對 HF-VSIF 停止宣告的回退不一致

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：QMS 切換時的三層協調
- mermaid stateDiagram-v2：Sink 端 QMS 狀態機

### 2026-12-11-osd-memory-pool-allocator-deterministic-fragmentation-multilang-font-cache.md

修改量級：小。來源：本包新稿。

修改要點：
- 示意地址改位址，程式註解與避坑的 queue 改佇列
- 注意框改成第一行粗體「注意」
- 快取滿了的「通常」改成個人經驗推論
- 0xCC、TLSF、FreeRTOS 維持原文待查證，表 1 數字未改

P1（原稿）：
- 無

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 2 個區塊，發布前要轉 SVG
- P2：示意程式呼叫未在本文定義的 lru_touch、lru_push_front，驅逐時也沒把節點從 LRU 鏈摘掉；已標示意架構
- P3：表 1、72 小時、1/300、80%、6 成多都是情境假設，維持原樣

待查證：
- MCCS OSD Language 常見說法為 0xCC，實際 code 待查證
- TLSF fragmentation bound，官方頁面連線失敗
- FreeRTOS heap 碎片行為，內文未取得

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：OSD 字形請求在固定 slot 池與 LRU 快取之間的路徑
- mermaid stateDiagram-v2：glyph entry 的狀態機與失敗回退

### 2026-12-11-real-time-3d-lut-interpolation-validation-crc-shadow-compare.md

修改量級：大。來源：本包新稿。

修改要點：
- 總線改匯流排、字節改位元組、示意地址改位址，刪掉章節間水平線
- 拿掉 100% 正確，雙 Bank 的通常改成個人經驗推論
- 約 10 萬節點、10%–13% 與 13%、CA-410 的 1 秒與第 1–2 幀、ΔE 2.1、65³ 與 7.9、SCDC、20%–30% 只標待查證，數字未改
- 程式逾時註解與被註解掉的 DMA 啟動加註示意不可照抄
- 常見問題改成完整問句，p. 28–31 標成整段頁碼待查證
- mermaid 圖註移回區塊內，圖號與表號改用 ．

P1（原稿）：
- 【技術錯誤】「33×33×33（約 10 萬個節點）」已標待查證。約 10 萬個節點與 33×33×33 對不上，也和後表約 108 KB、程式的 33×33×33×3 個位元組不是同一件事。數字未改，並寫明不要把約 10 萬當成節點數。
- 【技術錯誤】「Subtitle Flicker 差值 > 10%–13%」已標待查證。前置知識寫門檻大於 10%–13%，案例寫不得超過 13%，常見問題寫 DisplayHDR 1400 要求小於等於 13%。三處對不上。百分比未改，並寫明不要當成同一條 CTS 門檻。
- 【無法查證的關鍵數據】「PDF p. 28–31」已標待查證。Subtitle Flicker 的出處寫成整段頁碼 p. 28–31。頁碼未改，註腳與常見問題都標整段頁碼待查證，不要當成已逐頁核過。
- 【技術錯誤】「CA-410）連續擷取畫面發現：切換瞬間的第 1–2 幀」已標待查證。案例寫 CA-410 連續擷取第 1–2 幀。同篇參考資料寫 0.001 cd/m² 約 1 秒一筆。兩處對不上。秒數與幀次未改，並寫明不要當成 CA-410 量得到單幀。
- 【無法查證的關鍵數據】「ΔE00 切換瞬間最大 2.1，通過認證門檻」已標待查證。案例把 ΔE00 最大 2.1 寫成通過認證門檻，正文沒有寫出 ΔE 的 CTS 門檻。2.1 未改，並寫明不要把它當成規格上限。
- 【程式錯誤】「uint32_t timeout = 10000; /* 10ms timeout */」已標待查證。10000 次遞減被註解成 10ms，5000 次被註解成 5ms，迴圈沒有時基。DMA 啟動呼叫還被註解掉，後面卻在等完成旗標。避坑第 5 點又寫不要寫死 timeout。已加註示意、不可照抄。次數與毫秒都未改。
- 【技術錯誤】「65³ / 33³ ≈ 7.9 倍記憶體增加（約 856 KB vs 108 KB）」已標待查證。65³／33³ 與 7.9 倍對不上。856 KB 對 108 KB，以及 4.3 ms，是沿著 7.9 寫的。數字未改，並寫明不要當成記憶體倍數，也不要改成別的比值。
- 【規格引用錯誤】「可從 DPCD/HDMI SCDC 或內部 timing generator 取得」已標待查證。這句把 vblank 時間寫成可從 DPCD 或 HDMI SCDC 讀取，卻沒有指出位址。SCDC 是 HDMI 的暫存器區。參考資料的 0x54 未改，並寫明不要照這句去讀 SCDC。
- 【無法查證的關鍵數據】「預留 20%–30% 安全邊界作為 timeout」已標待查證。常見問題把 20%–30% 寫成 timeout 的安全邊界，沒有頁碼。百分比未改，並寫明不要當成規格門檻。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 1 個區塊，發布前要轉 SVG
- P2：表 2 的超時風險是整段 DMA 對 vblank，架構本身把 DMA 放在 active，已加一句讀表方式
- P2：尺寸不符卻回傳 DMA timeout，已加註示意
- P3：情境模擬的 6%–8%、22%、8.5、< 1.0 維持原樣，不當成規格

待查證：
- 約 10 萬個節點與 33×33×33、約 108 KB 對不上
- Subtitle Flicker 的 10%–13% 與不得超過 13%、小於等於 13% 對不上
- CTS §5.3 頁碼 p. 28–31 是整段頁碼
- CA-410 在 0.001 cd/m² 約 1 秒一筆，與連續擷取第 1–2 幀對不上
- ΔE00 最大 2.1 被寫成通過認證，沒有 ΔE 門檻
- 程式 10000 次對註解 10ms、5000 次對註解 5ms，且與不要寫死 timeout 矛盾
- 65³／33³ 與 7.9 倍對不上
- vblank 時間寫成可從 DPCD／HDMI SCDC 讀取，沒有位址
- 預留 20%–30% 安全邊界，沒有頁碼
- 表 2 實際 DMA 頻寬，原文已標待查證
- 特定 Scaler 的 CRC 多項式、中斷向量與雙 Bank 延遲，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：3D LUT 雙緩衝 vblank 安全切換時序

### 2026-12-12-bayesian-gain-prior-cold-start-white-balance.md

修改量級：小。來源：本包新稿。

修改要點：
- VCP 代碼、錯誤代碼改為碼；0x62 未出現，沒有被當成白平衡
- 地址改位址，數據改資料，I2C 總線改匯流排
- 通常改為個人經驗推論；兩處必須改成要，並標個人經驗推論
- 位址表補上分隔列；常見問題改成完整問句
- roadmap_stage practitioner 維持原值

P1（原稿）：
- 無

修正稿仍阻擋：
- 無

P2／P3：
- P2：level 是 advanced，roadmap_stage 是 practitioner，合法值不改
- P2：位址表缺 Markdown 分隔列，已補，沒有新數字
- P2：重試 3 次原文已寫業界慣例並標待查證，數字未改
- P3：8–12 輪、ΔE00 < 2.0、400–600 ms 的註腳已標情境模擬，數字未改

待查證：
- DDC/CI 至少重試 3 次，原文已標待查證
- setvcp 後等待 40 ms，原文標示意、待查證
- 空歷史庫的 sigma、一筆 0.10、零筆 0.15，以及溫度區間 ±5℃
- 低於 20 cd/m² 的 CCMX／CCSS 修正細節
- CA-410 通訊規格與型錄的頁碼，含色度 ±0.002
- ddcutil 網站抓取失敗
- Linux i2c-dev 文件路徑與 ioctl 細節
- MCCS VCP 章節頁碼，以及表內範例值未填

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：貝葉斯 Gain 先驗白平衡校正迴流

### 2026-12-13-3d-lut-vrr-dynamic-interpolation-jitter-compensation.md

修改量級：大。來源：本包新稿。

修改要點：
- 刷新率、高刷改更新率，信號改訊號，地址改位址，數據改資料
- 48Hz 的 20ms 與表上 vblank 寬度、週期對不上，兩處標待查證，數字未改
- 33×33×33 與 35,937 保留；10/12-bit 與 72–86 KB 標待查證
- 三處巢狀註解修好；600us 與 650、未等 DMA Done 標不可照抄
- 47Hz、48Hz 與程式小於 60 標待查證；常見問題改成完整問句

P1（原稿）：
- 【技術錯誤】「48Hz 時長達 20ms」已標待查證。前置知識把 48Hz 的 vblank 寫成 20ms，表上同時期是 20.8 ms、vblank 寬度約 2–3 ms。20ms 對得上週期量級，對不上寬度。兩處都標待查證，數字未改。
- 【無法查證的關鍵數據】「35,937 節點（10-bit/12-bit，約 72–86 KB）」已標待查證。33×33×33 等於 35,937，節點數算術正確，未改。10-bit 或 12-bit 的三通道容量和 72–86 KB，以及後文 72 KB，對不上。容量數字未改，並寫明不要拿來當 DMA 預算。
- 【程式錯誤】「歷時（微秒）/* 示意地址，非實際晶片規格 */ */」已改正文字。三處註解在已開啟的 /* 裡再寫 /*，第一個 */ 會提前結束，多出來的 */ 不能編譯。已收成單一註解。位址與數字未改，示意位址的意思保留。
- 【程式錯誤】「約需 600us） */ 與 required_dma_time_us = 650」已標待查證。同一段註解寫 32-bit DMA 約 600us，下一行常數是 650。正文另寫估算 600–650 µs。三個寫法對不上。數字都留著，註明不要當成傳輸時間。
- 【程式錯誤】「完整實作示範」已標待查證。正文把這段程式當修正方案，避坑表又要求 DMA Done 之後才切 bank。程式只比較 vblank 寬度就切 bank，沒有等 DMA Done。已改標示意、不可照抄，沒有加新的門檻。
- 【技術錯誤】「47Hz 以下啟用 2× 倍頻」已標待查證。正文寫 47Hz 以下，常見問題寫 48Hz 以下，程式用小於 60 當低更新率分支。三處門檻對不上。47、48、60 都未改，並寫明不要挑一個當成 LFC 門檻。
- 【無法查證的關鍵數據】「ΔE00 < 0.2」已標待查證。常見問題把係數自適應的影響寫成 ΔE00 < 0.2，幅度寫成 ±15%，沒有出處。數字未改，並寫明不要當成色彩誤差規格。
- 【無法查證的關鍵數據】「通常 1 cycle/byte，72 KB 只需約 72k cycles」已標待查證。CRC 時程用通常 1 cycle/byte、72 KB、72k cycles、約 0.3ms、240MHz，沒有出處。72 KB 又和前文 72–86 KB 是同一組未核對容量。數字未改。
- 【無法查證的關鍵數據】「建議 ≥800µs」已標待查證。800 微秒、160Hz、47Hz 切 94Hz 的 3 幀與 0.125 步進、35,937 節點拆成 3–4 段，都沒有出處，原文卻寫成做法。數字未改，並寫明不要當成規格門檻。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 留在原位，發布前要轉 SVG
- P2：思考題把 4 通道改成 4 個頂點；22 bits 是假設 8 bits 權重的推導，已標待查證，算式未改
- P2：情境裡把 MCCS VCP 0xDC 寫成 Color Mode，已標待查證，碼未改
- P3：案例的 420 µs、630 µs、ΔE00 1.2 到 8.5、改善 60% 在情境模擬內，數字未改

待查證：
- 48Hz 的 20ms 與表上週期 20.8 ms、vblank 寬度約 2–3 ms 對不上
- 10-bit／12-bit 與 72–86 KB、後文 72 KB 對不上 35,937 節點
- DMA 傳輸時間：正文 600–650 µs、註解 600us、常數 650
- LFC 門檻 47Hz、48Hz 與程式小於 60
- 安全裕度 800 微秒
- 更新率高於 160Hz 才延遲載入
- 47Hz 到 94Hz 的連續 3 幀與係數 0.125 步進
- bank 切換未等 DMA Done
- 情境裡的 VCP 0xDC 是否為 Color Mode
- 思考題累加器 22 bits（假設 8 bits 權重）
- 35,937 節點拆成 3–4 段
- 係數調整的 ΔE00 < 0.2 與 ±15%
- CRC 1 cycle/byte、72k cycles、約 0.3ms、240MHz
- 240Hz VRR 下 DMA 中斷延遲極限，原文註腳已標待查證
- 12-bit 插值暫存器切換的延遲週期數，原文註腳已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：VRR 下 3D LUT 雙緩衝區 commit 時序與競態風險

### 2026-12-13-dp21-mst-lttpr-multi-stream-topology.md

修改量級：大。來源：本包新稿。

修改要點：
- 帶寬改頻寬，總線改匯流排，地址改位址，系數改係數；AUX 第一次寫成輔助通道（AUX）
- 刪除參考資料後多餘的水平線；待查證提示框改成粗體「待查證」
- HBR3 與 5.4 Gbps 標待查證，兩個數字都未改
- FEC 的 2%、102/100 與約 78 Gbps 的扣法標待查證；0x00A0h、0x00A1h 位址未改
- MSTM bit 與 0x04 遮罩、整數除法、計數加一標不可照抄；常見問題改成完整問句

P1（原稿）：
- 【技術錯誤】「用 HBR3 的 5.4 Gbps 而非 UHBR20 的 20 Gbps」已標待查證。HBR3 這個速率名稱和 5.4 Gbps 對不上。5.4 與 20 都未改，句子改成不要把 5.4 Gbps 當成 HBR3。
- 【技術錯誤】「RS(198,194) 約 2% overhead」已標待查證。技術核心把 FEC 加成約 2%，公式乘 102/100，避坑寫乘 1.02。常見問題卻寫編碼效率約 97% 之後得到約 78 Gbps，沒有再扣一層 2%。兩套算法對不上。RS(198,194) 與這些數字都未改。
- 【技術錯誤】「實際傳輸會發生 FEC 錯誤重傳」已標待查證。FEC 是前向訂正。原文把狀態不一致寫成錯誤重傳並降低有效頻寬，沒有頁碼。已標待查證，不要當成頻寬算法。沒有改百分比。
- 【規格引用錯誤】「DPCD 0x00A0h bit 3 = FEC_CAPABLE、0x00A1h bit 0 = FEC_ENABLE」已標待查證。這組位址和位元被寫成分配 payload 前必須確認的 FEC 狀態，沒有頁碼。位址未改，句子改成不要照 0x00A0h、0x00A1h 去寫暫存器。
- 【規格引用錯誤】「Bit 2 = MST_EN」已標待查證。常見問題把 Bit 2 寫成 MST_EN、Bit 0 寫成 UPSTREAM_IS_SRC，程式用 0x04 當 MST_EN。另把 DPCD 0x111h 的 MSTM_CTRL 稱作 MST Capability。位址與遮罩未改，並寫明不要照這組 bit 寫。
- 【程式錯誤】「((pixel_rate * bpp / 8) / vc_bandwidth) * 64」已標待查證。時間槽先做整數除法再乘 64，結果會被截斷，單位也沒寫明。正文卻要讀者背這條公式。算式未改，只加示意、不可照抄。
- 【程式錯誤】「update_lttpr_count(lttpr_count + 1)」已標待查證。正文說 0xF0000 是 one-hot 計數，程式卻把讀值加 1，還寫成參考 Linux kernel 的正確做法。函式不是 kernel 原文。位址未改，已標不可照抄。
- 【技術錯誤】「UHBR 速率下強制要求 LTTPR 參與連結訓練」已標待查證。開頭把 UHBR 寫成強制要有 LTTPR 參與訓練。常見問題又寫 UHBR 強制進入非透明模式，並給出 F0000h 的探索順序，都沒有頁碼。已標待查證，不要照這條順序實作。
- 【無法查證的關鍵數據】「約 78 Gbps 有效。單路 4K60 24bpp 約需 12.5 Gbps」已標待查證。常見問題用約 78 Gbps 和 12.5 Gbps 推出可支援 6 路，並寫最多 7 層、31 裝置，都沒有頁碼。數字未改，並寫明不要拿 6 路當規格門檻。
- 【無法查證的關鍵數據】「CSN（DPCD 0x2000h 區段）」已標待查證。PBN 變化後要處理的 CSN 被放在 DPCD 0x2000h，沒有頁碼。位址未改，並寫明不要照這個位址實作。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 留在原位，發布前要轉 SVG
- P2：VC payload 公式沒有寫出 PBN 換算，已標待查證，未新增公式
- P2：思考題的降 link rate 順序原文已要求查 CTS PDF，已再標待查證，階梯數字未改
- P3：三台 4K60 的花屏案例標了情境模擬，數字未改

待查證：
- UHBR 是否在沒有 repeater 時仍強制 LTTPR 參與連結訓練
- FEC 約 2%、102/100、1.02 與常見問題約 78 Gbps 的扣法
- FEC 狀態不一致是否造成錯誤重傳
- DPCD 0x00A0h bit 3、0x00A1h bit 0 是否為 FEC 狀態
- DPCD 0x111h 的 MSTM_CTRL 是否就是 MST Capability
- MSTM_CTRL 的 bit 2、bit 1、bit 0 配置，以及遮罩 0x04
- 時間槽算式的整數截斷與單位，以及 PBN 本身怎麼換算
- 0xF0000 讀值再加 1 與 one-hot 計數對不上
- HBR3 與 5.4 Gbps 對不上
- 約 78 Gbps、12.5 Gbps、6 路、7 層、31 裝置
- UHBR 非透明模式與 F0000h、00000h 的探索順序
- CSN 是否在 DPCD 0x2000h
- MST payload 重新分配後是否要強制 HPD 脈衝
- CTS 4.10.1.10 到 4.10.1.11 的降級順序
- Branch Device 回覆 Enum Path Resources 時 PBN 如何更新
- DP 2.1b 裡 LTTPR 透明與非透明模式的切換時序

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：MST 拓樸探索與 Payload 分配流程

### 2026-12-13-instrument-driver-api-level-hotplug-sandbox.md

修改量級：中。來源：本包新稿。

修改要點：
- 彩度計改色度計，測試碼改測試程式碼
- 0x62 改寫成喇叭音量；0x16 到 0x18 的範圍標待查證，未新增位址
- 注意與待查證提示框改成第一行粗體
- 圖題三道與正文四段標待查證，兩個數字都未改
- 業界慣例改為個人經驗推論；五分鐘與一小時十次標成個人經驗

P1（原稿）：
- 【技術錯誤】「RGB gain 多落在 0x16 到 0x18」已標待查證。0x62 原文已說是 Audio Speaker Volume，不是白平衡，這點改成喇叭音量，位址未改。0x16 到 0x18 是範圍寫法，不能當成 gain 碼清單。未新增位址，並寫明不要照這個範圍寫腳本。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 留在原位，發布前要轉 SVG
- P2：圖題寫三道關卡，正文寫四段，已標待查證，數字未改
- P3：案例的 300 台在情境模擬內；一小時插拔十次與五分鐘已標個人經驗推論，數字未改

待查證：
- 圖題三道關卡與正文四段對不上
- SCPI-99 對 *IDN? 的強制性與回傳格式
- VISA resource string 在 USB 重插後的行為
- MCCS 原文未核對：0x62 的私有用法，以及 0x16 到 0x18 的範圍寫法
- ddcutil detect 的輸出欄位與 --brief 解析
- 不受信任 binary 用 container 或 VM 隔離，沒有可引用規格
- PEP 684 子解譯器是否足以隔離外掛
- 原廠儀器 SDK 的 ABI 相容政策

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：儀器驅動載入與對帳的三道關卡

### 2026-12-13-thC-instrument-driver-api-version-compat-hotplug-sandbox.md

修改量級：中。來源：本包新稿。

修改要點：
- 彩度計改色度計，測試碼改測試程式碼，bus 改匯流排
- 0x62 改寫成喇叭音量；0x16–0x18 的範圍標待查證，未新增位址
- 注意提示框改成第一行粗體；唯一改寫掉
- 工程慣例與幾處通常改成個人經驗推論
- mermaid 節點裡的半形逗號改全形

P1（原稿）：
- 【技術錯誤】「RGB gain 多落在 0x16–0x18」已標待查證。原文已指出 0x62 不是白平衡，改寫成喇叭音量，並標廠商私有用法待查證，位址未改。0x16–0x18 仍是範圍寫法。未新增位址，並寫明不要照這個範圍當 gain 碼清單。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid 兩個區塊留在原位，發布前要轉 SVG
- P3：案例的 300 台與量測值 0.3 附近在情境模擬內；五分鐘與一小時十次已標個人經驗推論，數字未改

待查證：
- 公開索引不收 local version 的說法，原文已標未取得 PyPI 政策
- 不受信任 binary 用 container 或 VM 隔離，沒有可引用規格
- 0x62 當白平衡是廠商私有用法，以及 0x16–0x18 的範圍寫法；MCCS 原文未取得
- ddcutil detect 的輸出欄位與 --brief 解析
- PEP 684 子解譯器是否足以隔離插件

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：校正循環的驅動載入與儀器對帳
- mermaid sequenceDiagram：一個校正循環的對帳與量測

### 2026-12-14-ddcci-mccs-vcp-fuzz-state-machine-boundary.md

修改量級：小。來源：本包新稿。

修改要點：
- 示意地址改位址，總線改匯流排，代碼改程式碼
- 常見問題改成完整問句
- 程式註解裡的 ddcutil 網址改留文件名，連結留在參考資料

P1（原稿）：
- 無

修正稿仍阻擋：
- 無

P2／P3：
- P2：重試常數有定義，掃描函式沒有用到，程式已標示意
- P2：live mermaid，發布前要轉 SVG
- P3：超時 2.0 秒、重試 3 次、退避 0.5 秒已標示意經驗值，不是規格

待查證：
- 表 1 的 0x16、0x18、0x1A、0x62、0xDF 範例值，原文已標待查證
- sleep 0.05 秒，註解已寫數值未查證
- ddcutil --brief 輸出解析，註解已寫未查證
- VESA DDC/CI 1.1 鏡像 PDF 文字擷取失敗，正式規格細節原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：DDC/CI VCP 模糊測試與邊界驗證流程

### 2026-12-14-edid-displayid-dynamic-reconstruction-multiport-cache-coherency.md

修改量級：大。來源：本包新稿。

修改要點：
- 讀 EDID 的 DDC/CI 匯流排改成 DDC 匯流排，總線改匯流排，信號改訊號，Firmware 改韌體
- LTTPR 全名改為 Link Training Tunable PHY Repeater；DP 2.1 引入版本標待查證，版本號不改
- DisplayID 384 bytes 與 256 bytes、4 個 block 與 5 個 block 兩邊標待查證，數字不改
- 10 ms、1 ms、200／500 ms、3–5 次與 1–2 ms，以及 15–20%、30%、2–3 秒標待查證，不改數字
- HF-VSDB 改回 HDMI EDID 資料區塊；tag 0x02／0x20 與延伸區塊偏移標待查證，不改位址
- DPCD 0x00100／0x00101 補上公開欄位名 LINK_BW_SET、LANE_COUNT_SET，位址不改
- 整段頁碼標待查證；章節間水平線刪除；常見問題改完整問句；mermaid 留在原節

P1（原稿）：
- 【技術錯誤】「透過 DDC/CI 總線分別讀取兩個輸入埠的 EDID」已改正文字。EDID 讀取走 DDC，7-bit 是 0x50，不是 DDC/CI。原文把這條匯流排叫成 DDC/CI，讀者會去打 0x37。已改成 DDC 匯流排，位址沒有改。
- 【規格引用錯誤】「LTTPR（Linear Time-Phase Equalizer）是 DP 2.1 引入」已改正文字。LTTPR 公開全名是 Link Training Tunable PHY Repeater。錯的全名已改掉。原文寫 DP 2.1 引入，版本號沒有改，句末標引入版本待查證。
- 【無法查證的關鍵數據】「最多可達 384 bytes（3 個 block）」已標待查證。正文與常見問題寫 DisplayID 最多 384 bytes，程式與表寫 256 bytes。檢查清單寫最多 4 個 128-byte block，常見問題又寫含 Base Block 共 5 個。兩邊都標待查證，數字不改。約 380 bytes 沒有頁碼，一併標待查證。
- 【無法查證的關鍵數據】「仲裁失敗率在同時熱插情境下約 15–20%」已標待查證。15–20%、HF-VSDB 遺失率約 30%、重新訓練延遲 2–3 秒都寫成實驗室結果，沒有報告或頁碼。常見問題沒有這些百分比，沒有另一組數字可對。數字留著，句末標不要當成規格門檻。
- 【無法查證的關鍵數據】「每個 DDC 讀取間隔建議 ≥ 10 ms」已標待查證。10 ms、重試 1 ms、HPD assert 200 ms 與 deassert 500 ms、checksum 重試 3–5 次與 1–2 ms 都沒有頁碼。200／500 ms 是建議脈寬，和 E-DDC 5.1.2 的 100 ms 重讀條件不是同一個門檻，沒有改成同一個數字。640×480 只出現在標題和情境模擬，常見問題沒有另一個解析度。
- 【技術錯誤】「包含 EDID 無法表達的資訊（如 8K 解析度、HDR metadata、HF-VSDB 等）」已改正文字。HF-VSDB 是 HDMI EDID 的資料區塊，不是 DisplayID 裡 EDID 表達不了的內容。案例把 HF-EEODB 寫進 DisplayID 結構，同樣標待查證。沒有改區塊個數。
- 【規格引用錯誤】「Tag 0x02 (VFP)、0x20 (DisplayID)」已標待查證。表把 0x02 叫 VFP、0x20 叫 DisplayID，程式又把 tag 0x02／0x20 都當成 DisplayID。兩處對不上。位址與 tag 數字不改，句末標待查證，並寫不要照抄。
- 【程式錯誤】「start addr 80h + (i-1)*128」已標待查證。延伸區塊偏移被寫成固定從 80h 往後加，而且一次讀完整個緩衝區。這段是正文裡的修正流程，但位址算法沒有出處。數字不改，註解與段後都寫示意、不要照抄。
- 【無法查證的關鍵數據】「標準 PDF p.12–15, p.22–24」已標待查證。E-DDC 與 DisplayID 2.0 的註腳是整段頁碼。頁碼不改，句末標整段頁碼待查證。I2C 0xA0／0x50 與 0xA4／0x52 仍保留章節出處，沒有因為這次沒對 PDF 就改掉位址。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid，發布前要轉 SVG
- P3：640×480@60Hz 在已標示的情境模擬，常見問題沒有另一個解析度，未改標題
- P2：示意程式的仲裁重試與 edid 變更比對已標示意，不是唯一實作

待查證：
- DisplayID 384 bytes 與緩衝區 256 bytes 對不上
- 延伸區塊 4 個與常見問題含 Base Block 共 5 個對不上；約 380 bytes 沒有頁碼
- LTTPR 原文寫 DP 2.1 引入，版本待查證
- 同時熱插讀取間隔 ≥10 ms、重試延遲 1 ms 沒有頁碼
- 仲裁失敗率 15–20%、遺失率約 30%、重新訓練 2–3 秒沒有出處
- HPD assert 200 ms、deassert 500 ms 沒有頁碼，與 100 ms 重讀條件不是同一門檻
- EDID checksum 重試 3–5 次、間隔 1–2 ms 沒有頁碼
- tag 0x02／0x20 的欄位名稱與程式判斷對不上
- HF-VSDB、HF-EEODB 被寫進 DisplayID 結構
- 延伸區塊起始偏移是示意，不要照抄
- E-DDC 註腳整段頁碼 p.12–15、p.22–24
- DisplayID 2.0 註腳整段頁碼 p.18–35、p.42–58
- DP 2.1a 註腳頁碼原文已標待查證
- HDMI CTS 的 HPD 門檻可能與 E-DDC 100 ms 不同，原文已標待查證
- 文末：DisplayID 2.1a 跨 block 定義、scaler 快取架構、LTTPR 要不要從 F0000h 重新 discovery

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：多埠同時熱插 EDID/DisplayID 快取重建流程

### 2026-12-14-miniled-zone-duty-pwm-phase-alignment.md

修改量級：中。來源：本包新稿。

修改要點：
- 高電準改為高電平
- 刷新率改更新率，示意地址改位址
- 補上表格分隔列，把落在程式碼區塊外的 sequenceDiagram 收進 mermaid，內容與數字不改
- 4 組相位與 8 組示例兩邊標待查證；240Hz 的 400–500µs、每 128 區標待查證
- 提示與注意改成粗體標籤；常見問題改完整問句

P1（原稿）：
- 【無法查證的關鍵數據】「例如以 8 組相位將週期等分」已標待查證。正文和程式用 8 組相位，資料表引用與思考題又寫 TLC696x1 支援 4 組。兩處對不上。8 和 4 都留著，句末標待查證，沒有改成同一組數。
- 【無法查證的關鍵數據】「在 240Hz VRR 下 vblank 僅約 400–500µs」已標待查證。這個 vblank 寬度沒有手冊或量測出處，卻寫成思考題的已知條件。數字不改，標不要當成規格門檻。
- 【無法查證的關鍵數據】「例如每 128 區一批」已標待查證。128 區一批只出現在思考題提示，前文沒有這個批量，也沒有出處。數字不改，標為示意待查證。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid，發布前要轉 SVG
- P2：commit 完成旗標的等待迴圈註明超時處理待補，已標示意
- P2：Subtitle Flicker 認證名稱沒有出處，已標待查證
- P3：1152 區在開頭比喻與已標示的情境模擬，未當成規格

待查證：
- 4 組相位偏移與 8 組示例對不上
- 240Hz 下 vblank 約 400–500µs 沒有出處
- 每 128 區一批是示意
- 相位偏移量與 EMI 的平衡，原文已標待查證
- daisy-chain 總更新延遲的實際數字待標定
- Subtitle Flicker 認證名稱沒有出處
- 示意暫存器位址須對照 NDA
- DisplayHDR 公開頁細節，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：Mini-LED 分區 duty 與相位對齊的 vblank 單一 commit 流程

### 2026-12-14-thA-edid-displayid-dynamic-reconstruction-hotplug.md

修改量級：大。來源：本包新稿。

修改要點：
- level advanced、roadmap_stage practitioner 合法，未改
- 標題 640×480 不改；正文 1024×768 標待查證，寫明兩邊對不上
- HPD 正文 ≥100ms 與程式註解通常 > 100ms 兩邊標待查證，數字不改
- checksum 通過後 ext_count 不回寫 byte 0x7E、不重算 checksum，標示意不要照抄
- DPCD 0x00200、0x00400 的欄位名標待查證，並寫不要照欄位名寫程式，位址與範例值不改
- 章節間水平線刪除；總線改匯流排，地址改位址；常見問題改完整問句；AUX 第一次寫輔助通道

P1（原稿）：
- 【無法查證的關鍵數據】「畫面直接掉到 1024×768 或黑屏」已標待查證。標題寫螢幕變 640×480，前置知識、圖和案例寫 1024×768。YAML 標題不改。正文兩處標待查證，數字不改。這不是 HPD 門檻，和 ≥100ms 沒有互相抵銷。
- 【無法查證的關鍵數據】「通常 > 100ms」已標待查證。正文、避坑、常見問題和案例寫 HPD low pulse ≥100ms，程式註解寫通常 > 100ms。大於和大於等於對不上，又用了通常。兩邊標待查證，100 不改。章節出處仍留著，沒有因為這次沒對 PDF 就刪掉。
- 【程式錯誤】「ext_count = (ext_count > 4) ? 4 : ext_count」已標待查證。函式先驗證 block 0 的 checksum 必須為 0，通過後卻用參數另存 ext_count，不回寫 byte 0x7E，不載入 extension_blocks，也不重算 checksum。案例說的就是 Extension Count 和實際塊數、checksum 對不上。註解與避坑都寫示意、不要照抄，數字不改。
- 【規格引用錯誤】「DPCD 0x00200 | DPCD_REV」已標待查證。同一張表把 0x00200 寫成 DPCD_REV、0x00400 寫成 SINK_COUNT。位址和範例值 0x14、0x21 不改。說明改成不要照這列欄位名寫程式。
- 【無法查證的關鍵數據】「若頻繁 Toggle（如 <1 秒一次）」已標待查證。小於 1 秒會讓 Host 抑制重新枚舉，沒有出處。數字不改，標不要當成規格門檻。

修正稿仍阻擋：
- 無

P2／P3：
- P2：level 是 advanced，roadmap_stage 是 practitioner。兩者都是合法值，和常見對照不一致，依規則不改
- P2：live mermaid，發布前要轉 SVG
- P2：表內 SCDC 0x50–0x55 是偏移，下一列 I2C 0x50 是 EDID 從位址，標籤不同，未改數字
- P3：50ms 拔插間隔、60ms 脈寬、黑屏 3–5 秒、10,000 輪在已標示的情境，未當成規格

待查證：
- 標題 640×480 與正文 1024×768 對不上
- HPD 正文 ≥100ms 與程式註解通常 > 100ms 對不上
- Extension Count 未回寫 byte 0x7E，checksum 沒有重算
- DPCD 0x00200、0x00400 的欄位名，不要照寫
- HPD 頻繁 Toggle 小於 1 秒沒有出處

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：多 Port 熱插拔與 EDID 快取競態

### 2026-12-15-chroma-ca410-subframe-sync-measurement-window.md

修改量級：大。來源：本包新稿。

修改要點：
- 彩度計改色度計，地址改位址，總線改匯流排，小于改小於
- 0x16／0x18／0x1A 改回 MCCS Video gain，不再寫成非標準碼；0x62 仍是喇叭音量
- 0xB0h 與 0xD6 都標成 Save Current Settings，兩邊標待查證，數字不改
- 正文 16.67 ms 與程式 16 標待查證；事件標題改與表 1 對齊
- 增益迴圈不更新、commit 旗標恆失敗，改寫成示意不可照抄
- 重複的編號參考清單收進既有註腳，URL 字串不改；提示與待查證改粗體標籤

P1（原稿）：
- 【規格引用錯誤】「0x16/0x18/0x1A 為 RGB gain 代號，此處為廠商定義 VCP 範例，非 MCCS 標準碼」已改正文字。MCCS 的白平衡 gain 就是 0x16、0x18、0x1A。原文把它們寫成廠商自訂、非標準碼，和 0x62 是喇叭音量的更正方向相反。位址不改，說法改回 Video gain。
- 【規格引用錯誤】「0xB0h store（Save Current Settings）」已標待查證。說明寫 Save Current Settings 是 0xB0h，程式常數卻是 0xD6，註解也寫 MCCS SCS。兩個位址都留著，兩邊標待查證，並寫不要照抄。
- 【無法查證的關鍵數據】「60 Hz 一張是 1000 ÷ 60 ≈ 16.67 ms」已標待查證。正文用計算值 16.67 ms，程式 MEASUREMENT_WINDOW_MS 是 16。沒有改成同一個數，兩處標待查證。
- 【技術錯誤】「### 事件三：setvcp ACK 不等於 gain 已生效」已改正文字。表 1 的事件三是 xyY，事件四才是 setvcp ACK。小節標題把量測窗口叫成事件二、把 setvcp 叫成事件三，程式又叫成事件四。標題改成與表一致，沒有改表內數字。
- 【程式錯誤】「gain_r, gain_g, gain_b = 128, 128, 128」已標待查證。正文把這段程式當四個 gate 的修正骨架，但迴圈裡增益沒有更新，commit 旗標函式固定回傳失敗，setvcp 的 timeout 例外也沒接。已在段前寫示意、不可照抄。沒有加新的門檻數字。
- 【無法查證的關鍵數據】「例如回 `READY`」已標待查證。2238 的 SCPI 與狀態字，原文已說手冊沒解析完。READY 被寫成可以拿來當穩定判準。狀態字不改，標沒有手冊頁碼。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid，發布前要轉 SVG
- P3：commit-done 暫存器 0x2F0 已標示意位址，維持原樣

待查證：
- 16.67 ms 與程式常數 16 對不上
- 0xB0h 與 0xD6 都寫成 Save Current Settings
- 2238 遠端 SCPI、埠號與 READY 狀態字
- 圖案穩定的 commit 時序，表內已標待查證
- CA-410 低亮度積分可到秒級，以及 SDK 積分設定
- D65 色度 0.3127、0.3290
- 收斂門檻 0.002 與儀器精度 ±0.002／±0.003
- 2238 與 CA-410 有沒有硬體觸發腳
- 2238 手冊、2238 資料表、CA-410 目錄的 PDF 頁碼
- 示意校正程式增益沒有更新，不可照抄

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：校正迴圈的四個完成事件與量測窗口

### 2026-12-15-hdmi-21b-frl-lane-mapping-swap-detection.md

修改量級：大。來源：本包新稿。

修改要點：
- 總線改匯流排，地址改位址；常見問題改完整問句
- 0xA8 不是 DDC/CI 0x37 這句保留。0xA8 被寫成 7-bit 並左移成 0x50／0x51，改成不要左移；沒有新增另一個位址
- 表內 LANE_MAP 0x50 與程式寫入 0x3FA0 標待查證，程式註明不要照抄
- 0x20 在表是 STATUS_FLAGS、在思考題是 CONFIGURATION_0，兩邊標待查證
- ERR_DET 的 2B 與 16-bit per lane、輪詢與 500 ms 標待查證，數字不改

P1（原稿）：
- 【規格引用錯誤】「SCDC 位址 0xA8 為 7-bit I2C 位址，實際寫入時左移 1 位（0x50 寫、0x51 讀）」已標待查證。0xA8 不是 7-bit，左移也不會得到 0x50／0x51。程式又直接把 0xA8 當 I2C 位址來讀，和左移算法對不上。避坑寫 0xA8 不是 DDC/CI 0x37，這句區分是對的，保留。沒有新增另一個十六進位。已寫不要照左移去寫。
- 【規格引用錯誤】「0x50 / 1B | LANE_MAP_CTRL」已標待查證。位址表說 lane mapping 在 SCDC 0x50，範例 0xE4 對預設 0-1-2-3。程式定義了 0x50 卻沒讀寫，實際寫進 0x3FA0。0xE4 正好是程式把 0、1、2、3 打包後的值，但位址不同。數字不改，寫不要照抄。
- 【規格引用錯誤】「並在 SCDC 0x20 CONFIGURATION_0 設定」已標待查證。技術核心的表把 0x20 寫成 STATUS_FLAGS，思考題答案把同一個 0x20 寫成 CONFIGURATION_0。兩邊標待查證，位址不改。
- 【無法查證的關鍵數據】「0x30 / 2B | ERR_DET_0 | Lane 0-1 Character Error 計數（16-bit per lane）」已標待查證。長度寫 2B，說明又寫 16-bit per lane 的 lane 0-1，兩個長度對不上。0x32 同樣是 2B。數字不改，標待查證。
- 【無法查證的關鍵數據】「5 次循環交換通常足以覆蓋常見 Swap 情況」已標待查證。表內建議值沒有頁碼：訓練輪詢 5 ms、5 次對 24 種排列、1000／秒（程式比的是累積計數大於 1000）、500 ms 寫成 HDMI CTS。10 ms 原文已標業界慣例待查證。數字不改，並寫不要當成充分條件或規格門檻。
- 【規格引用錯誤】「SCDC 為 HDMI 2.1 新增，專門處理 FRL 狀態」已標待查證。這句把 SCDC 和 DDC/CI 0x37 分開是對的。後面寫 SCDC 為 HDMI 2.1 新增、只處理 FRL，沒有頁碼。版本號 2.1 不改，標待查證。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid，發布前要轉 SVG
- P2：重試判斷是大於 5，和「5 次」差一次，示意不改數字
- P3：情境裡約 30%、閃爍 2–3 秒、ERR_DET 5000+、1000 次熱插拔，已標情境模擬

待查證：
- 0xA8 被寫成 7-bit，並左移成 0x50 寫、0x51 讀
- LANE_MAP 的 0x50 與程式寫入的 0x3FA0 對不上
- 0x20 是 STATUS_FLAGS 還是 CONFIGURATION_0
- ERR_DET 長度 2B 與 16-bit per lane 對不上
- 輪詢 5 ms，以及 10 ms 的業界慣例
- 5 次循環交換與 24 種排列對不上
- 錯誤門檻 1000／秒與程式的累積計數 1000 對不上
- FRL training timeout 500 ms 沒有 CTS 頁碼
- SCDC 被寫成 HDMI 2.1 才新增
- HDMI 2.1b SCDC 與 DP 2.1a 註腳頁碼，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：FRL Link Training 狀態機與 SCDC 輪詢流程

### 2026-12-15-oled-burnin-pixel-aging-abl-low-apl-convergence.md

修改量級：小。來源：本包新稿。

修改要點：
- 示意地址改位址，駆動改驅動，幂次律改冪次律，閃存改快閃記憶體
- 中畫面切換改成在畫面途中切換
- 常見問題改成完整問句
- level advanced、roadmap_stage practitioner 合法，未改

P1（原稿）：
- 無

修正稿仍阻擋：
- 無

P2／P3：
- P2：level 是 advanced，roadmap_stage 是 practitioner。兩者都是合法值，和常見對照不一致，依規則不改
- P2：live mermaid，發布前要轉 SVG
- P2：示意程式未定義 oled_age_table，低／高 APL 門檻巨集沒被計算函式使用，輸入指標未檢查；已多次標示意，不當成唯一實作

待查證：
- Arrhenius 參數與冪次律係數，原文已標待查證
- ABL 三段曲線的 knee、gain 與低 APL 收斂 epsilon，原文已標待查證
- VCP 0x10 在 OLED 上的執行時序與 settle time，原文已標待查證
- pixel refresh 約 6 分鐘的條件與斷電細節，原文已標待查證
- 示意暫存器位址不是實際晶片規格

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：OLED 防燒屏三層防線與老化風險分數調度

### 2026-12-16-cross-protocol-edid-displayid-hpd-glitch.md

修改量級：大。來源：本包新稿。

修改要點：
- 總線改匯流排，監視器改顯示器，協議改協定，簡體与改與，地址改位址
- 輔助通道第一次寫成輔助通道（AUX），0x50 與 A0h 註明是同一組位址的兩種寫法
- 常見問題改成完整問句，注意改成引用區塊，圖註移進 mermaid
- HPD IRQ 脈寬與 4 ms 去抖、0.8 ms 被寫成雜訊，兩邊標待查證，數字未改
- 去抖程式註解與分支相反，只加不可照抄，邏輯與數字未改
- 並存時 DisplayID 固定 A4h／A5h，與否則改讀 A0h／A1h 兩邊標待查證，位址未改

P1（原稿）：
- 【技術錯誤】「HPD IRQ 脈衝寬度為 0.5–1.0 ms……建議……4 ms」已標待查證。同篇把 0.5–1.0 ms 寫成 IRQ 脈寬，又用 4 ms 去抖去壓短於 1 ms 的脈衝，案例還把 0.8 ms 叫成雜訊。0.8 ms 落在所引的 IRQ 範圍裡。兩邊都標待查證，並寫明不要把 4 ms 當成規格門檻。數字沒有改。
- 【程式錯誤】「若 HPD 在 4 ms 內重新觸發，視為脈衝而非實際熱插拔」已標待查證。註解說 4 ms 內重新觸發就當脈衝、不要讀 EDID。迴圈卻在讀到 HIGH 時把 is_glitch_free 設為 true，接著繼續讀。這是修正方案裡的邏輯相反。只加不可照抄，分支與數字都沒改。
- 【規格引用錯誤】「否則讀取自 A0h/A1h」已標待查證。技術核心寫兩者並存時 EDID 佔 A0h／A1h、DisplayID 佔 A4h／A5h。避坑寫 EDID 不存在就改從 A0h／A1h 讀 DisplayID，常見問題又寫要先看 EDID 在不在。固定對應與條件位址對不上。位址沒有改，並寫明不要照否則去改讀。
- 【無法查證的關鍵數據】「checksum（ byte 126 計算）」已標待查證。checksum 的算法被寫成依 byte 126，全文沒有頁碼。這會被讀成 checksum 所在位元組。已改成不要把 byte 126 當成位置，數字沒有改。
- 【無法查證的關鍵數據】「LTTPR 期間是否可以讀取 EDID？不可以。」已標待查證。常見問題與避坑把連結訓練期間禁止讀 EDID／DisplayID 寫成硬性禁令，沒有對到頁碼。已改成不要當成規格禁令。沒有新增時序或位址。

修正稿仍阻擋：
- 無

P2／P3：
- P2：寫三大根因，下文條目數對不上，已標待查證，數字未改
- P2：匯流排忙時延後 10 ms 沒有出處，已標不要當成規格門檻
- P2：live mermaid 1 個區塊，發布前要轉 SVG
- P3：思考題答案的 640×480 留著，已標沒有頁碼，不要當成規格後果

待查證：
- 4 ms 去抖與短於 1 ms 的濾波，同篇 HPD IRQ 脈寬 0.5–1.0 ms 對不上，案例把 0.8 ms 寫成雜訊
- 去抖函式註解寫 4 ms 內重新觸發視為脈衝，程式讀到 HIGH 卻繼續讀 EDID
- 並存時 DisplayID 固定 A4h／A5h，避坑與常見問題寫成否則改讀 A0h／A1h
- checksum 依 byte 126 計算，沒有頁碼
- 匯流排忙時延後 10 ms，沒有出處
- 寫三大根因，下文條目數對不上
- LTTPR 期間禁止讀 EDID／DisplayID，沒有頁碼
- 思考題答案的 640×480，沒有頁碼

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart LR：跨協定 EDID/DisplayID 快取讀取與更新流程

### 2026-12-16-hdmi-21b-frl-training-handshake-scdc-initial-read-latency.md

修改量級：大。來源：本包新稿。

修改要點：
- 刷新率改更新率，監看器改顯示器，传输改傳輸，地址改位址，優化保留
- SCDC 的 0x54、0xA8、0xA9 註明是同一從位址的不同寫法，數字未改
- tFLT 起算點，以及 FLT_ready、FLT_update 由誰置位，前後矛盾只標待查證
- 刪章節之間的水平線，問答改成完整問句，提示與注意改成引用區塊
- 正文裸 URL 改留文件名與既有註腳，網址字串留在參考資料

P1（原稿）：
- 【技術錯誤】「進入 LTS:2 寫入 FRL_Rate=6，但 Sink 端 FLT_ready 拉高時機不穩，導致 Source 輪詢 FLT_update」已標待查證。狀態圖是 FLT_ready 為 1 之後才寫 FRL_Rate。情境寫進入 LTS:2 就寫入，並把 FLT_ready 不穩寫成 FLT_update 的 tFLT 逾時。案例又寫已進入 LTS:3，同時仍在 LTS:2 等 FLT_ready。FLT_ready 由 Sink 置位；FLT_update 由 Sink 置位、Source 清除。兩旗標被混成同一個逾時。數字與狀態名沒有改。
- 【技術錯誤】「Source 寫入後啟動 tFLT=200 ms……進入 LTS:P 後 tFLT 內拉高」已標待查證。旗標表一處寫 tFLT 在寫入 FRL_Rate 後啟動，另一處寫進入 LTS:P 後在 tFLT 內拉高 FRL_start。狀態圖把 FRL_start 放在 LTS4。同一計時器的起算狀態對不上。200 ms 沒有改。
- 【無法查證的關鍵數據】「有時 30 ms、有時 80 ms……內部 deadline（建議 50 ms）……30–100 ms」已標待查證。案例的 FLT_ready 可到 80 ms，修正方案把上限訂在 50 ms，80 ms 會先被自己的上限判失敗。風險表寫 50–100 ms，常見問題寫 30–100 ms。這些都標待查證，並寫明 50 ms 不是規格門檻。數字沒有改。
- 【技術錯誤】「every 2 ms or less……延遲 3 ms 首次輪詢」已標待查證。規格輪詢間隔被寫成 2 ms 以內，程式與常見問題卻把首次輪詢延後 3 ms，避坑又寫 2–3 ms。3 與 2 對不上。已寫明不要把 3 ms 當成規格允許的間隔。數字沒有改。
- 【無法查證的關鍵數據】「實測單次 SCDC 讀取約 0.5–2 ms……成功率從 85% 提升至 99.2%」已標待查證。0.5–2 ms、20–50 ms、省下的 10–20 ms，以及 85% 到 99.2%，都沒有頁碼。成功率寫在情境模擬裡卻用了實測。已改成不要當成規格或量測結果。數字沒有改。HPD low 100 ms 同樣沒有頁碼，一併標了。
- 【程式錯誤】「update_flags[0] |= 0x20」已標待查證。修正方案把讀回的 Update Flags 整顆寫回，其他為 1 的位元會一起被清掉。flt_ready_deadline_ms 在片段裡沒有賦值。Read Request 處理沒有檢查讀取回傳值。0x41–0x42 的註解寫 lane lock，參考資料寫 LTP_req。只加不可照抄，位址與遮罩沒有改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：SCDC 7-bit 與 8-bit 寫法並列，已註明是同一從位址，數字未改
- P2：live mermaid 1 個區塊，發布前要轉 SVG
- P3：案例裡的 35 ms、0.5 ms 留在已標示的情境模擬，不要當成規格

待查證：
- tFLT 從寫入 FRL_Rate、進入 LTS:P，或狀態圖的 LTS4 起算，三處對不上
- 情境把 LTS:2 寫入 FRL_Rate、FLT_ready 不穩，寫成 FLT_update 的 tFLT 逾時；案例已進入 LTS:3 仍在 LTS:2 等 FLT_ready
- FLT_update 由 Sink 置位、Source 清除，原文又寫輪詢過晚會錯過 10 ms 窗口
- 實測單次 SCDC 讀取 0.5–2 ms、初始化 20–50 ms，沒有頁碼
- FLT_ready 自訂 50 ms 與案例 80 ms 對不上；風險表 50–100 ms 與常見問題 30–100 ms 對不上
- 輪詢間隔 2 ms 以內，與首次延遲 3 ms、避坑的 2–3 ms 對不上
- Status Flags 0x40–0x42 註解寫 lane lock，參考資料把 0x41–0x42 寫成 LTP_req
- 省下 10–20 ms，以及成功率 85% 到 99.2%，沒有出處
- HPD low 100 ms 才重設 SCDC，沒有頁碼
- I2C 100 kHz 下那串動作要 1–2 ms，沒有頁碼
- 示意程式的 deadline 未賦值、Update Flags 整顆寫回、Read Request 回傳未檢查

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：HDMI 2.1b FRL 連結訓練狀態機時序關鍵路徑

### 2026-12-16-hdmi-21b-frl-training-scdc-latency.md

修改量級：中。來源：本包新稿。

修改要點：
- 標題與正文的鏈結改為連結，刷新率改更新率，總線改匯流排，地址改位址
- 監看器指匯流排觀測儀器，改成匯流排觀測器；刪掉本文將與徹底杜絕
- level advanced、roadmap_stage principal 是合法值，與常見對照不一致，不改
- FLT_ready 與寫入 FRL_Rate 的順序、50 ms 與 30 ms 只標待查證，數字未改
- 常見問題改成完整問句，章節之間的水平線刪掉

P1（原稿）：
- 【技術錯誤】「當主機寫入 FRL_Rate=6 後……在 LTS:2 階段的輪詢逾時設定過短（僅設 30 ms）」已標待查證。狀態圖是先輪詢 FLT_ready，接收端設為 1 之後才寫 FRL_Rate。案例把 35–45 ms 的鎖定寫在寫入 FRL_Rate 之後，逾時卻放在 LTS:2。兩邊對不上。數字與圖上的位址沒有改。
- 【無法查證的關鍵數據】「韌體設計必須確保在 50 ms 內給出明確狀態，否則極易在相容性測試中被判 Fail」已標待查證。50 ms 被寫成必須遵守、否則相容性測試會判 Fail，沒有頁碼。案例的 Source 逾時是 30 ms，50 ms 仍長於 30 ms。已改成不要當成 CTS 門檻。數字沒有改。
- 【技術錯誤】「寫入後 Source 首次輪詢應延遲 2–3 ms……每隔 ≤2 ms 輪詢」已標待查證。狀態圖寫輪詢間隔不大於 2 ms，實務欄又寫首次延遲 2–3 ms。兩數對不上。已寫明不要把 2–3 ms 當成規格間隔。數字沒有改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：YAML 標題仍為鏈結，正文已改連結，標題依規則未改
- P2：Sink Version 寫通常為 1，NACK 寫通常有三個原因，已標待查證
- P2：示意程式未檢查回傳值，已註明不可照抄
- P2：live mermaid 1 個區塊，發布前要轉 SVG
- P3：情境裡的 15%、40 ms、100% 留著，已標不要當成實測

待查證：
- 狀態圖先 FLT_ready 再寫 FRL_Rate，案例把鎖定寫在寫入之後，逾時放在 LTS:2
- FLT_ready 自訂 50 ms 被寫成會判 Fail，且長於案例的 30 ms Source 逾時
- 首次輪詢延遲 2–3 ms，與狀態圖輪詢間隔不大於 2 ms 對不上
- Sink Version 通常為 1，沒有單獨頁碼
- SCDC 讀寫 NACK 或全 0，原文寫通常有三個原因
- 情境裡的鎖定時間 35–45 ms、20 ms，以及成功率 100%，不要當成實測
- 示意程式回傳值未檢查

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：HDMI 2.1b FRL 連結訓練與 SCDC 互動時序

### 2026-12-16-thA-dp-21-uhbr20-exit-criteria-lttpr.md

修改量級：大。來源：本包新稿。

修改要點：
- LTTPR 全名改成 Link Training Tunable PHY Repeater，後文原本就是這個全名
- DPCD 0x102h 被寫成 INTRAHOP，標待查證，位址不改，並寫明不要照這段讀寫
- 巨集是 (1 << 0) 卻當 0x102h 的位址，只加不可照抄，數字未改
- 帶寬改頻寬，鏈路改連結，開銳、耗盈、具体、歸檔等錯字改正
- level advanced、roadmap_stage practitioner 是合法值，不改；原稿沒有常見問題，不補

P1（原稿）：
- 【技術錯誤】「LTTPR（Linear Time-Phase Equalizer，線性時間-相位均衡器）」已改正文字。LTTPR 是 Link Training Tunable PHY Repeater。寫成線性時間-相位均衡器會找錯文件。開頭已改成正確全名。案例原本就是這個全名。沒有改位址或版本號。
- 【規格引用錯誤】「DPCD 0x102h bit 0（INTRAHOP_AUX_REPLY_INDICATION）」已標待查證。公開 DPCD 常見對照裡 0x102 是 TRAINING_PATTERN_SET，不是 INTRAHOP。原文多處要求對 0x102h bit 0 做檢查與清除。已標待查證，並寫明不要照這段讀寫，位址沒有改。
- 【程式錯誤】「#define DP_INTRA_HOP_AUX_REPLY_INDICATION  (1 << 0)」已標待查證。註解寫 DPCD 0x102h，巨集卻是 (1 << 0)，呼叫時把巨集當位址來讀寫。0x102 與 1 對不上。只加不可照抄，巨集沒有改。
- 【程式錯誤】「DP_128b_132b_ENCODING, /* UHBR20 */」已標待查證。註解把三筆分成 UHBR20、UHBR13.5、UHBR10，程式卻是同一個列舉，降頻階梯沒有分開。只加不可照抄，列舉與註解數字都沒有改。
- 【無法查證的關鍵數據】「DP_SINK_STATUS 0x08h bit 7（DP_EQ_DONE）」已標待查證。避坑把 DP_EQ_DONE 寫在 0x08h bit 7，沒有頁碼。程式用了 DP_SINK_STATUS 與 DP_EQ_DONE，沒有把 0x08h 寫進片段。已標不要當成暫存器規格。位址沒有改，也沒有補另一個位址。
- 【無法查證的關鍵數據】「typically 20-100ms 視負載而定」已標待查證。輔助通道讀寫的 20-100ms 沒有頁碼，程式裡的逾時常數也沒有定義。已標不要當成規格門檻，也不可把正文的區間填進那個常數。數字沒有改。
- 【技術錯誤】「LTTPR……是 DP 2.1 專屬的新功能」已標待查證。開頭寫 LTTPR 是 DP 2.1 專屬的新功能。同篇參考資料的對照表含 DP1.4x，與 2.1 專屬對不上。版本號沒有改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：原稿沒有常見問題。此節選用，不補，不是 P1
- P3：產線逾時與 HPD 後讀到舊 EDID 留在已標示的情境模擬

待查證：
- LTTPR 被寫成 DP 2.1 專屬，參考資料對照表含 DP1.4x
- DPCD 0x102h 被寫成 INTRAHOP_AUX_REPLY_INDICATION，公開常見對照是 TRAINING_PATTERN_SET
- 巨集是 (1 << 0)，註解寫位址 0x102h，呼叫時把巨集當位址
- fallback 陣列三筆都是同一個列舉，註解分成三級速率
- DP_SINK_STATUS 0x08h bit 7 被寫成 DP_EQ_DONE，沒有頁碼
- 輔助通道讀寫回報 20-100ms 沒有頁碼，逾時常數未定義

圖：
- 無圖

### 2026-12-16-thC-host-based-unit-test-unity-cmock-ceedling.md

修改量級：中。來源：本包新稿。

修改要點：
- 依 level 常見對照補 roadmap_stage，非作者原值
- 硬件改硬體，テスティング與テスト改測試，捕換、SCaler、烧錄、区段、安裂、撰寬改正
- 總線改匯流排，地址改位址，本文探討改寫
- VCP 全名改成 Virtual Control Panel（虛擬控制面板）
- 0x62 改寫成 MCCS 喇叭音量，當白平衡是廠商私有用法，位址未改
- 真實血淚案例標題收成規定名稱，常見問題改成完整問句

P1（原稿）：
- 【技術錯誤】「VCP (VESA Control Panel)」已改正文字。VCP 是 Virtual Control Panel（虛擬控制面板），不是 VESA Control Panel。寫錯全名會找錯文件。已改正。沒有改 VCP 碼。
- 【規格引用錯誤】「VCP 0x62 白平衡」已標待查證。MCCS 公開定義裡 0x62 是喇叭音量，不是白平衡。原文多處拿它當白平衡來做 mock。已改寫成廠商私有用法、待查證，並寫明不要照白平衡去操作。0x62 與 0x10 都沒有改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：語句覆蓋率舉 80%，沒有出處，已標不要當成規格門檻
- P2：ADC_BASE_ADDR 0x0000 已標示意位址，不是唯一實作
- P3：亮度 50 與 0x32 的測試例留在思考題，兩邊原本就對得上

待查證：
- 0x62 拿來當白平衡是廠商私有用法
- 語句覆蓋率門檻舉 80%，沒有出處

圖：
- 無圖

### 2026-12-16-thb-osd-memory-pool-multilang-hot-switch-fragmentation-bound-oom-fallback.md

修改量級：中。來源：本包新稿。

修改要點：
- 依 level 常見對照補 roadmap_stage，非作者原值
- 本文將改寫，示意地址改位址，鏈結操作改成摘掛
- 情境、checklist、來源分別收成真實血淚案例、新人避坑指南、參考資料，思考題用本文已寫的證明，沒有新數字
- 256 bytes 與 GLYPH_SLOT_SIZE 128、以及 32×32 含 header，只標待查證
- 回收函式只累加 freed、沒有放回 free list，只加不可照抄；原稿沒有常見問題，不補

P1（原稿）：
- 【技術錯誤】「導致 256 bytes 的 glyph slot 配置失敗」已標待查證。案例的 glyph slot 是 256 bytes，程式常數是 128，註解還寫含 header 與 bitmap。前置知識又寫 CJK 可能要 32×32。三處對不上。已標待查證，數字沒有改，也沒有把 32×32 換算成新的位元組數寫進正文。
- 【程式錯誤】「reclaim_lru_non_pinned」已標待查證。這段被當成 OOM 回退。函式只累加 freed，沒有把 slot 放回 free list，預檢卻把 reclaimed 當成可用數量。只加不可照抄。沒有改配置邏輯，也沒有新的門檻數字。

修正稿仍阻擋：
- 無

P2／P3：
- P2：原稿沒有常見問題。此節選用，不補，不是 P1
- P3：18 種語言、熱切換 30 次、剩餘 12 KB、最大連續塊 96 bytes 留在已標示的情境模擬

待查證：
- 案例 glyph slot 256 bytes，程式 GLYPH_SLOT_SIZE 為 128，前置知識又寫 CJK 可能要 32×32 且 slot 含 header
- reclaim 只累加 freed，沒有把 slot 放回 free list
- 壓測腳本的 1000 次沒有出處
- 目標 Scaler OSD SRAM 容量、bank 與 DMA 對齊，原文標 NDA
- 字型引擎 glyph 最大尺寸與是否壓縮
- 語言熱切換是否允許跨執行緒釋放舊節點
- 安全 fallback 語系要退回哪一種，需產品確認
- free list 會不會成環，要不要加靜態分析

圖：
- 無圖

### 2026-12-17-3d-lut-tetrahedral-trilinear-precision-validation.md

修改量級：大。來源：本包新稿。

修改要點：
- 示意地址、VCP code 改為位址、VCP 碼
- 33³ 索引、暫存器位寬、ΔE 換算、40Hz vblank 約 25ms 標待查證，數字未改
- sizeof 與 VCP 0xDF 當 Capabilities string 加註，不可照抄
- 常見問題改成完整問句；文末提示框標籤改成待查證；刪章節間水平線

P1（原稿）：
- 【技術錯誤】「將 10-bit 輸入映射到 33³ 晶格索引 (0-32)」已標待查證。註解同時寫索引 0-32 與 5-bit。10-bit 右移得不到 32，測試點 32 左移後也超出 10-bit 欄位。節點數 33³＝35937 本身與程式巨集一致，沒有改數字。
- 【技術錯誤】「0x1A10 / 4B … 0x3FF3FF3FF；0x1A14 / 4B … bit[35:0]」已標待查證。0x1A10 的 4B、bit[29:0] 與範例上界對不上。0x1A14 的 4B 放不下 bit[35:0]，程式又用左移 24 位把 12-bit 結果塞進 32 位元容器。表、註解、比較式都標了，數字未改。
- 【程式錯誤】「crc32_calc(new_lut, sizeof(new_lut))」已標待查證。new_lut 是函式參數，C 的 sizeof 會變成指標大小，CRC 長度與 LUT 對不上。只加註示意、不可照抄，沒有改算式。
- 【無法查證的關鍵數據】「5–6 LSB（10-bit）誤差，對應 ΔE00 約 3–5」已標待查證。LSB 對 ΔE00、以及 gamma 擴大 3–4 倍，都沒有出處。DisplayHDR 400 的 ΔE00 max < 2.0 仍留 [^4]，沒有改門檻。句子已寫不要當成規格換算。
- 【無法查證的關鍵數據】「40Hz 時 vblank 約 25ms，驗證 200μs 通常夠」已標待查證。25ms 與 200μs 都沒有出處。文末本來就把最小 vblank 列為待實測。數字未改，並寫明不要當成時序規格。
- 【規格引用錯誤】「MCCS VCP code 0xDF (Capabilities string)」已標待查證。Capabilities string 被寫成 VCP 碼 0xDF，與常見 DDC/CI 能力字串的取法對不上。碼未改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：live mermaid flowchart，發布前要轉 SVG
- P2：測試樣本 {0,0,0} 在中性軸與頂點各列一次，陣列長度仍是 25，沒有改陣列
- P2：needs_interp_validation 與 current_lut 未宣告，屬示意
- P3：血淚案例的 ΔE00 2.8／6.5 已標情境模擬

待查證：
- LSB 對 ΔE00、以及 gamma 擴大 3–4 倍，沒有出處
- 0x1A10 的 4B、bit[29:0] 與範例上界 0x3FF3FF3FF 對不上
- 0x1A14 的 4B 與 bit[35:0]、程式打包對不上
- 10-bit 索引 0–32 與 5-bit 註解、樣本 32 左移對不上
- sizeof(new_lut) 在參數上不是 LUT 長度
- 插值驗證的暫存器讀寫回傳未檢查
- VCP 0xDF 被寫成 Capabilities string
- MCCS 3.0 是否有 3D LUT 插值模式的標準 VCP
- 40Hz 的 vblank 約 25ms 沒有出處，最小 vblank 仍待實測
- 驗證約 200 微秒沒有出處
- 65³ 與 33³ 的 SRAM 成本是否可接受，屬個人經驗
- 各家 scaler 3D LUT 累加器位寬與截尾策略
- OCIO Lut3DOp 用 5-tetra 還是 6-tetra
- 硬體 CRC 使用何種多項式
- DisplayHDR CTS 1.2 是否有 3D LUT 插值誤差專項

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：3D LUT 雙 Bank 載入與驗證流程

### 2026-12-17-3dlut-mode-switch-atomic-commit-vrr.md

修改量級：中。來源：本包新稿。

修改要點：
- 常見問題原樣搬到思考題與參考資料之間
- fig-1 的 1D、3x3 與混合狀態，fig-3 的分三次，fig-4 的 20 ms 與分三次，兩處標待查證
- sleep 20 ms 在前置知識與 fig-1 一致，沒有改數字
- 唯一 hook 改寫；注意與待查證改成粗體標籤；程式註解的地址改為位址

P1（原稿）：
- 【技術錯誤】「degamma 1D LUT；3x3 CTM」已標待查證。fig-1 在前置知識。show 的 1D、3x3，以及 error 的「新 degamma＋舊 CTM＋舊 gamma」，該節正文都沒寫。sleep 20 ms 與該節一致。數字未改。
- 【技術錯誤】「韌體分三次寫入 degamma／CTM／gamma」已標待查證。fig-3 寫分三次寫入。案例正文寫的是寫入同一組暫存器，以及第一幀的混合狀態。兩處都標了，沒有改成同一種說法。
- 【技術錯誤】「固定 sleep 20 ms 等 vblank、分三次獨立切換」已標待查證。fig-4 在新人避坑指南。該節只寫不要用固定 sleep、禁止用固定毫秒數，沒有 20 ms，也沒有分三次。20 ms 在別節出現過，但與這張圖所在的節對不上。數字未改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：四張 figspec 佔位圖，發布前要補 SVG
- P2：lut_set_is_coherent 的模式組合檢查是空的，註解已標示意
- P3：案例的 48–160 Hz、1–2 幀已標情境模擬

待查證：
- fig-1 show 的 1D、3x3 不在前置知識；sleep 20 ms 與該節一致
- fig-1 error 的新舊色彩搭配不在前置知識
- fig-3 寫分三次寫入，案例正文寫同一組暫存器
- fig-4 的 20 ms 與分三次不在新人避坑指南
- 目標 Scaler 是否有三段獨立 bank 與單一 commit 暫存器

圖：
- 仍有 figspec 佔位圖 4 張，未畫 SVG、未刪
- figspec 方塊圖：三段色彩管線與 vblank
- figspec 流程圖：模式切換的 atomic commit
- figspec 時序圖：VRR 下模式切換失敗
- figspec 對照圖：正確與錯誤的模式切換寫法

### 2026-12-17-dp21-uhbr20-lttpr-exit-criteria.md

修改量級：大。來源：本包新稿。

修改要點：
- fig-2、fig-3、fig-4 路徑補上 img/，fig-1 路徑未動
- 0x102h 被寫成 INTRAHOP 標待查證，位址未改
- 程式未回讀連結狀態、未使用 DP_LT_FAILED，與第 6 步對不上
- fig-2、fig-3 的 AUX DEFER／NACK 不在該節正文；0xF0000h 等示意位址未改

P1（原稿）：
- 【規格引用錯誤】「讀取 DPCD 0x102h 的 INTRAHOP_AUX_REPLY_INDICATION」已標待查證。公開 DPCD 常見對照裡 0x102 是 TRAINING_PATTERN_SET，不是 INTRAHOP。步驟、表、巨集與避坑都標了衝突。位址未改，也沒有改成另一個位址。
- 【程式錯誤】「讀回連結狀態，確認沒有訓練失敗旗標」已標待查證。正文第 6 步與狀態表要求回讀並確認沒有失敗旗標。程式在 video idle 之後直接回 0，DP_LT_FAILED 沒有被用到。只加註不可照抄，沒有補新的判斷。
- 【技術錯誤】「AUX DEFER／NACK」已標待查證。fig-2、fig-3 的 error 寫了 AUX DEFER／NACK。這兩個名稱不在該節正文；避坑第 7 點才有，所以 fig-4 沒有加這條。show 裡的 UHBR 速率與 0x102h 跟各節正文一致。

修正稿仍阻擋：
- 步驟與程式仍讀寫 DPCD 0x102h，並把欄位名叫成 INTRAHOP_AUX_REPLY_INDICATION。已標與 TRAINING_PATTERN_SET 衝突、不可照抄，但操作步驟還在。

P2／P3：
- P2：四張 figspec 佔位圖，發布前要補 SVG
- P2：0xF0000h、0xF0001h、0xF0002h 已標示意，位址未改
- P2：DP_EQ_DONE 與 DP_LT_FAILED 都是同一個 bit，後者未被使用
- P3：血淚案例已標情境模擬

待查證：
- 0x102h 被寫成 INTRAHOP，與公開常見對照 TRAINING_PATTERN_SET 衝突
- 程式沒有回讀連結狀態，也沒有用 DP_LT_FAILED
- fig-2、fig-3 的 error 寫了該節正文沒有的 AUX DEFER／NACK
- 0xF0001h、0xF0002h 正式語意待對照 CTS
- 50 次與 10ms 只是示意 watchdog，不是 CTS 時限
- AUX 回報逾時約 20–100ms 待核對
- 同一個 Link Config 最多重試 2 次的 CTS 版本與適用範圍
- DP 2.1 LTTPR／CTS 正式條文與頁碼待核對

圖：
- 仍有 figspec 佔位圖 4 張，未畫 SVG、未刪
- 路徑：fig-2：/monitor-fw-blog/assets/posts/... 改為 /monitor-fw-blog/assets/img/posts/...
- 路徑：fig-3：/monitor-fw-blog/assets/posts/... 改為 /monitor-fw-blog/assets/img/posts/...
- 路徑：fig-4：/monitor-fw-blog/assets/posts/... 改為 /monitor-fw-blog/assets/img/posts/...
- figspec 對照圖：LTTPR 逐跳交接
- figspec 狀態機：UHBR20 退出條件
- figspec 狀態機：訓練逾時與 EDID 舊值
- figspec 對照圖：可觀察欄位與失敗路徑

### 2026-12-17-edid-displayid-version-mismatch-backward-compat.md

修改量級：大。來源：本包新稿。

修改要點：
- 監測器改為顯示器，鏈路改為連結，代碼改為代號或碼，地址改為位址
- offset 0 同時被寫成 version byte 與 Tag 0x70，兩處標待查證
- INIT 的 memset 會清掉呼叫端已填的資料，extension 讀取沒有邊界檢查
- 註解裡的 DDC/CI 0x50 改標成 EDID 位址；high 10 ms 與 120 標待查證
- 常見問題去掉 Q／A 前綴；mermaid 標題放進區塊；刪章節間水平線

P1（原稿）：
- 【技術錯誤】「兩者同樣放在 Extension block offset 0」已標待查證。正文與表把 DisplayID version byte 放在 extension offset 0，程式卻用 ext[0] 比對 Tag 0x70。同一個 offset 0 不能同時是 0x70 與 0x12／0x20。數值未改。
- 【程式錯誤】「memset(ctx, 0, sizeof(*ctx))」已標待查證。狀態機一進 INIT 就把整個 context 清掉，呼叫端已填的 edid_buf、edid_size、hpd_toggle_needed 會不見。只加註不可照抄，沒有改流程。
- 【程式錯誤】「掃描所有 extension block 尋找 DisplayID (Tag 0x70)」已標待查證。迴圈依 ext_count 往後讀 128 位元組，沒有用 edid_size 擋住越界，指標也沒檢查。已註明示意、不可照抄。
- 【規格引用錯誤】「已查證：DDC/CI 0x50」已改正文字。0x50 是 EDID 的 7-bit I2C 位址，不是 DDC/CI。註解已改標籤，0x50 未改。
- 【無法查證的關鍵數據】「low ≥ 100 ms，high ≥ 10 ms」已標待查證。low ≥ 100 ms 有 E-DDC 與 HDMI 出處，保留。high ≥ 10 ms，以及程式註解的 120 與 10，沒有出處。數字未改，並寫明不要當成規格門檻。

修正稿仍阻擋：
- 無

P2／P3：
- P2：看到 Interface Features 就同時設 HDR 與 VRR，沒有讀欄位，已標示意
- P2：live mermaid stateDiagram，發布前要轉 SVG
- P2：常見問題裡的 SVD/VFP，VFP 沒有在正文定義
- P3：血淚案例已標情境模擬

待查證：
- Extension offset 0 同時被寫成 version byte 與 Tag 0x70
- INIT 的 memset 清掉呼叫端已填的 buffer 與 HPD 旗標
- extension 迴圈沒有用 edid_size 做邊界檢查
- HPD high ≥ 10 ms，以及程式註解的 120 與 10，沒有出處
- DisplayID 2.1a 的 version byte 是否仍為 0x20
- ddcutil 網站當時無法連線，VCP 對照標記待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：EDID/DisplayID 版本協商狀態機

### 2026-12-17-rl-adaptive-white-balance-calibration.md

修改量級：大。來源：本包新稿。

修改要點：
- 0x14／0x16／0x18 的紅／綠／藍標籤標待查證，位址與巨集名未改；全文沒有 0x62
- Checksum 取反加一、封包欄位與 Set VCP 未檢查，加註不可照抄
- 迭代上限 15 與 12、連續 3 步與程式取樣對不上
- 沒有出處的 ΔE、亮度、秒數標待查證；代碼、總線、支持、地址改台灣用詞
- 常見問題改成完整問句；mermaid 標題放進區塊；刪章節間水平線

P1（原稿）：
- 【規格引用錯誤】「MCCS VCP 0x14/0x16/0x18」已標待查證。原文把 0x14／0x16／0x18 標成紅／綠／藍增益，並寫已查證。公開 MCCS 裡 0x14 不是紅色增益。全文沒有把 0x62 當成白平衡。位址與英文巨集名未改，並寫明不要照這個標籤寫入。
- 【規格引用錯誤】「Checksum = 所有位元組 XOR 後取反 + 1」已標待查證。原文註記 MCCS V2.2a Section 3.2 與已查證。常見 DDC/CI 校驗是 XOR 到整包為 0，與取反加一對不上。算式未改，並寫不可照抄。
- 【程式錯誤】「if (rx_len < 5) return false」已標待查證。函式只檢查長度，VCP、邊界、封包 checksum、指標都沒查，仍回成功。rx_buf[2] 被當成 VCP，與常見在命令前還有長度位元組的寫法對不上。索引未改，已註不可照抄。
- 【技術錯誤】「上限 15」已標待查證。狀態表寫迭代上限 15，主流程寫最多 12 迭代。收斂條件寫 ΔE，開頭寫 ΔE00。兩處都標了，數字與符號都沒改。
- 【程式錯誤】「連續 3 步 ΔE00 改善 < 0.1」已標待查證。註解寫連續 3 步，程式只取最後 3 筆做相鄰比較。數字未改。
- 【無法查證的關鍵數據】「ΔE00 < 1.0、亮度準確度在 ±2% 內、色溫一致性在 ±100 K 內」已標待查證。開頭門檻、低亮度與色域範圍、冷啟動偏移、warmup 500 ms、settle 200 ms、CA-410 分檔秒數、單步 ≤10，以及常見問題的 5% 與 ΔE00 2.0，都沒有出處。已寫不要當成規格門檻。情境模擬裡的良率與秒數沒有改。

修正稿仍阻擋：
- 無

P2／P3：
- P2：全文沒有出現 VCP 0x62，沒有把它當成白平衡
- P2：live mermaid flowchart，發布前要轉 SVG
- P3：血淚案例的良率、迭代次數與秒數已標情境模擬

待查證：
- ΔE00 < 1.0、亮度 ±2%、色溫 ±100 K 沒有出處；收斂條件又寫成 ΔE
- 0x14／0x16／0x18 的紅／綠／藍標籤與公開 MCCS 對不上
- 低亮度 < 10 cd/m²、DCI-P3 > 95% 沒有出處
- Δx／Δy ±0.015 與冷啟動 3–5 次沒有出處
- Checksum 取反 + 1，以及封包欄位順序，與常見 DDC/CI 對不上
- Set VCP 未檢查 VCP、邊界、checksum、指標，仍回成功
- 迭代上限 15 與最多 12 次對不上
- 註解寫連續 3 步，程式只取最後 3 筆
- Warmup ≥500 ms、settle ≥200 ms、CA-410 分檔秒數、單步 ≤10 沒有出處
- 常見問題裡 luminance_err > 5% 與灰階 ΔE00 > 2.0 沒有出處
- Linux i2c-dev 在 RTD2885、NT72668 上的行為
- CA-410 SCPI 語法與回傳格式
- Chroma 2238 程式設計手冊的圖案與觸發時序

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart TD：RL 自適應白平衡校正系統架構

### 2026-12-17-thA-cross-protocol-edid-displayid-cache-coherency-hpd-glitch-filter.md

修改量級：大。來源：本包新稿。

修改要點：
- 總線改為匯流排，地址改為位址，電平改為準位，第一次 AUX 寫成輔助通道（AUX）
- 正文 0.5–1 ms／超過 2 ms、fig-2 的 <2 ms／≥2 ms、程式兩個門檻都是 2，三處標待查證
- fig-1 共用一組與每埠一份對不上；checksum 與落位順序標待查證
- 註解把 EDID 讀取寫成 0x37 或 0x50，已改成 0x50 才是 EDID；路徑未動

P1（原稿）：
- 【技術錯誤】「0.5–1 ms 為 IRQ_HPD，超過 2 ms 視為 hot plug」已標待查證。正文是 0.5–1 ms 與超過 2 ms。fig-2 show 是短脈衝 <2 ms、長脈衝 ≥2 ms。程式兩個門檻都是 2，長脈衝用大於等於先判斷，短脈衝分支走不到。三處都標了，數字未改。
- 【技術錯誤】「三個輸入埠共用一組 scaler EDID/DisplayID 快取」已標待查證。fig-1 標題寫共用一組。前置知識寫每個輸入埠各維護一份。兩邊都標了，沒有改成同一種說法。
- 【程式錯誤】「重算並寫回 checksum（位元組 7Fh）」已標待查證。重算函式把檢查碼位元組自己加進去再寫回，已通過的區塊會被改掉。提示寫先重算再落位，流程、fig-4 與程式是先落位再重算。7Eh 也沒有跟實際 extension 數比對。算式與順序未改，已註不可照抄。
- 【規格引用錯誤】「讀取 EDID（DDC/CI 0x37 或 DP AUX I2C-over-AUX 0x50）」已改正文字。0x37 是 DDC/CI，0x50 是 EDID，不能當成可互換的 EDID 讀取位址。註解已改說明，兩個位址都沒改。正文原本就已經把兩者分開。
- 【程式錯誤】「HPD_DEBOUNCE_MS」已標待查證。狀態機用了沒有定義的 HPD_DEBOUNCE_MS 與 HPD_GLITCH_BURST_MAX。HPD_STATE_HIGH 在列舉與 fig-2 有，switch 沒有分支。已註示意、不可照抄，沒有補新的毫秒數。

修正稿仍阻擋：
- 無

P2／P3：
- P2：四張 figspec 佔位圖，路徑已是 /monitor-fw-blog/assets/img/posts/，未改字元
- P3：血淚案例的 640×480 與短於 2 ms 已標情境模擬

待查證：
- fig-1 寫共用一組快取，正文寫每埠一份
- 脈衝寬度在正文、fig-2 與程式三處對不上，短脈衝分支走不到
- HPD_STATE_HIGH 沒有狀態分支
- HPD_DEBOUNCE_MS、HPD_GLITCH_BURST_MAX 未定義；去抖時間屬個人經驗
- checksum 把檢查碼位元組算進去再寫回；提示的順序與程式、fig-4 對不上
- 7Eh 沒有與實際 extension 數比對
- edid_commit 的 new_block 指標未檢查
- HPD toggle 的時序常數待實測
- DisplayID 2.x header 與區塊 checksum 驗證細節
- AUX 重試 7 次是示意值

圖：
- 仍有 figspec 佔位圖 4 張，未畫 SVG、未刪
- figspec 方塊圖：三個埠與 EDID 快取
- figspec 狀態機：HPD 去抖與短長脈衝
- figspec 時序圖：同時熱插拔與 640×480
- figspec 流程圖：edid_commit 單一出口

### 2026-12-17-traceability-requirements-design-testcase.md

修改量級：大。來源：本包新稿。

修改要點：
- 鏈路改為連結，彩度計改為色度計，地址改為位址，VCP code 改為 VCP 碼，唯一 ID 改為不重複
- 狀態圖的 FAILED 回 IDLE 與轉移表、以及四處測試名稱，標待查證
- 覆蓋率分子含孤兒 ID、讀檔失敗被吞掉，加註不可照抄
- 30 分鐘標待查證；常見問題改成完整問句；正文裸 URL 改指向既有參考資料
- 0x62 原文已正確寫成喇叭音量，沒有改位址

P1（原稿）：
- 【技術錯誤】「test_lt_cr_pass、test_rate_reduction、test_dp_lt_cr_eq_pass」已標待查證。標頭、轉移表、pytest 函式與案例用的測試名稱對不上，例如 test_lt_cr_timeout_fallback 與 test_dp_lt_cr_timeout_fallback。名稱未改。
- 【技術錯誤】「FAILED --> IDLE : fallback retry」已標待查證。狀態圖有 FAILED 回到 IDLE。下方轉移表沒有這一列。圖與表都沒改。
- 【程式錯誤】「coverage = len(covered_reqs) / len(all_reqs)」已標待查證。分子用 RTM 裡出現過的 ID，含需求清單沒有的孤兒 ID，缺漏需求仍可能過門檻。失敗的測試也算覆蓋。算式未改，已註不可照抄。
- 【無法查證的關鍵數據】「能不能在 30 分鐘內定位根因」已標待查證。30 分鐘沒有出處。已寫不要當成時限規格。數字未改。
- 【程式錯誤】「except Exception: pass」已標待查證。掃描讀檔失敗會被吞掉，該檔被當成沒有需求 ID。JUnit 解析也沒有檢查開檔失敗。已註示意、不可照抄，沒有加新的重試次數。

修正稿仍阻擋：
- 無

P2／P3：
- P2：0x62 已正確標成喇叭音量，白平衡 gain 寫的是 0x16／0x18／0x1A，位址未改
- P2：JUnit 只把沒有 failure 元素當成 PASS，沒有看 error 元素
- P2：pytest 匯入了用不到的 Chroma、CA-410 類別
- P2：live mermaid stateDiagram，發布前要轉 SVG
- P3：案例的兩週、三天、黑屏 2 秒與測試項目 7-18 已標情境模擬

待查證：
- 30 分鐘沒有出處
- 狀態圖有 FAILED 回到 IDLE，轉移表沒有這一列
- 標頭、轉移表、pytest 與案例的測試名稱對不上
- traceability marker 是否為社群標準 plugin
- JUnit XML 解析與開檔失敗未檢查
- 覆蓋率分子含孤兒 ID，失敗測試也算覆蓋
- 掃描時讀檔失敗被吞掉
- MCCS／DDC/CI 沒有標準化需求追溯；VCP 0x02 的用法是個人經驗
- IEC 62304／ISO 26262 是否適用於本專案

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：DP Link Training 狀態機與需求追溯
