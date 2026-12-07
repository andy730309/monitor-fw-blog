# 校稿報告

日期：2026-12-04。對象是待校稿原文 91 篇，修正稿在 `proofread/2026-12-04/posts/`。這是草稿，沒有改 `_posts/`，沒有合併，沒有動 GitHub Pages。

缺稿未校：`2026-11-16-pwm-frequency-bit-depth-dithering-frc.md`（字數 0，原文不在包內）。同主題完整稿 `2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md` 已校。

## 怎麼校

用語依 glossary：禁用詞改成台灣用詞（韌體、解析度、更新率、頻寬、連結、訊號、暫存器、位元組、影片、螢幕、記憶體、預設、資訊、軟體、硬體、晶片、資料、網路、除錯、匯流排等）。「優化」保留。標點改全形，程式碼、URL、版本號、YAML 不動。六段式標題收成規定的六個名稱；`常見問題` 放在思考題和參考資料之間。

數字、十六進位位址、版本號、頁碼都沒有改，也沒有新編頁碼或新網址。關鍵規格說法若前後矛盾，或完全沒有出處，只在句末加「待查證」，不選一個數字來替換。有寫出處、但這次沒有逐頁對規格 PDF 的句子，沒有改成待查證。

P1 用這次任務的定義：會誤導讀者的技術錯誤、編造或無法查證的關鍵數據、規格引用錯誤。下表的「是否有 P1」指原稿裡有沒有這類問題。有的已改正文字（例如上縮／下縮對調、錯字把意思寫反），有的只標待查證、數字仍是原文。

圖：live mermaid 與框線字元圖都留在原稿位置，沒有轉 SVG，也沒有新畫。站台 SVG 路徑（`/monitor-fw-blog/assets/img/posts/...`）沒有改。

## 總數

- 修正稿：91 篇
- 修改量級：小 17、中 57、大 17
- 有 P1 的篇數：65
- P1 則數：183
- 待查證條數：297（與 P1 有重疊；同一件事可能兩邊都列）
- live mermaid：54 篇、78 個區塊
- 框線字元圖：2 篇（`2026-11-22-python-async-chroma-ca410-ddcci-pipeline-backpressure.md`、`2026-12-03-gtg-mprt-strobing-overdrive-tuning.md`）
- 依 level 常見對照補上的 `roadmap_stage`（非作者原值）：
  - `2026-11-20-1-6-de-interlace-chroma-upsampling.md`：beginner → foundations；另缺 `prerequisites`，填「待作者補：原稿未填」
  - `2026-11-26-hpd-glitch-filter-adaptive-debounce.md`：intermediate → practitioner
  - `2026-11-26-miniled-zone-duty-temperature-compensation.md`：advanced → senior
  - `2026-12-03-thC-chroma-2238-command-queue-pattern-switch-latency.md`：advanced → senior

## 總表

| 檔名 | 修改量級 | 主要問題 | 待查證項數 | 是否有 P1 |
|---|---|---|---:|---|
| 2026-11-03-calibration-traceability-serial-mes-rework.md | 中 | VCP 代碼改為碼；內文裸 URL 改留文件名；導致句缺主詞；既有頁碼與格式待查證 | 5 | 否 |
| 2026-11-03-chroma-2238-scpi-test-pattern-automation.md | 中 | 把字句缺為；命令集與多模組語法待查證；回應位元組待實機確認 | 3 | 否 |
| 2026-11-03-dp-alt-mode-vdm-pin-assignment-hpd-attention.md | 中 | 數據改資料；SVID 誤標示意值；Enter Mode 方向無出處；Pin E 稱 SBU 變體；高速差分對數無出處 | 6 | 是 |
| 2026-11-03-overdrive-table-variable-overdrive-vrr.md | 中 | GtG 5×5 與 9×9 前後不一致；CTS 頁碼待查證；ClearMR 與 LFC 倍率待查證 | 5 | 是 |
| 2026-11-03-usb-if-pd-typec-compliance-integrators-list.md | 中 | 半形括號與逗號；取得 TID 列入句不通順；EPR 與測試項目待查證 | 4 | 否 |
| 2026-11-10-ddci-vcp62-whitebalance-vcp10-brightness-calibration-timing-retry.md | 中 | 英文直引號；02h/52h 回報無頁碼；背光碼支援度與指令表待查證 | 5 | 是 |
| 2026-11-10-edid-checksum-hpd-toggle-reread.md | 小 | 監視器應作顯示器 | 2 | 否 |
| 2026-11-11-3d-lut-dynamic-interpolation-mode-switch.md | 中 | 65³ 容量句把位元組說成節點；多處既有待查證 | 8 | 否 |
| 2026-11-12-ca410-command-set-xyy-cct-deltae-automation.md | 中 | 「至少…以上」語病；數據改資料；DDC/CI 位址 0x37 未附出處 | 9 | 是 |
| 2026-11-13-hdmi-frl-rate-mismatch-scdc-error-state-machine.md | 中 | CED_UPDATE 位元與所引 kernel 標頭不一致；兩處補逗號 | 4 | 是 |
| 2026-11-14-backlight-pwm-frequency-bit-depth-dithering-frc.md | 中 | FRC 誤寫成時序抖動；內文裸 URL 與參考資料重複；90 Hz 門檻未附出處 | 4 | 是 |
| 2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md | 小 | 無需修改 | 2 | 否 |
| 2026-11-16-dp-aux-edid-timing-error.md | 中 | EDID checksum 位址未附出處 | 2 | 是 |
| 2026-11-16-factory-calibration-station-dut-detection-edid-preflight-rework.md | 小 | 無需修改 | 7 | 否 |
| 2026-11-17-als-auto-brightness-cct-compensation-fw-integration.md | 小 | 無需修改 | 0 | 否 |
| 2026-11-17-calibration-script-fault-tolerance-ddci-bus-conflict-ca410-chroma-retry.md | 中 | 類比把會回覆的情況也稱作沉默 | 3 | 否 |
| 2026-11-17-fw-release-management-versioning-rollback.md | 小 | 監視器應作顯示器 | 0 | 否 |
| 2026-11-17-gamut-clamp-mapping-srgb-lock.md | 小 | 色度座標使用半形逗號 | 1 | 否 |
| 2026-11-17-hpd-short-pulse-debounce-state-machine.md | 中 | 監視器應作顯示器；「共用一根」語意不足 | 3 | 否 |
| 2026-11-18-advanced-edid-checksum-error-recovery-hpd-toggle-displayid-reread.md | 中 | 半形括號；高刷新應作高更新率；640×480 與前文矛盾；HDFury 句語病 | 6 | 是 |
| 2026-11-18-advanced-lttpr-uhbr20-failure-recovery-state-machine-dp21.md | 中 | 重試次數出處前後不一致；參考資料編號重複 | 2 | 是 |
| 2026-11-18-factory-isp-flash-mes-integration.md | 小 | 重點摘要句子黏連 | 0 | 否 |
| 2026-11-18-joystick-ir-key-input-debounce.md | 小 | 摘要少逗號；結一帳不通；共用一根語意不完整 | 3 | 否 |
| 2026-11-19-cvt-2-1-timing-formula-reduced-blanking.md | 中 | hperiod 分子前後不一致；148.5 MHz 與 67.5 kHz 對不上；腳註重複裸 URL | 3 | 是 |
| 2026-11-19-input-mode-detect-hv-frequency-timing-table.md | 中 | 垂直刷新頻率；±5% 與 64/80 kHz 打架；腳註重複裸 URL | 2 | 是 |
| 2026-11-19-scaler-block-diagram-data-flow.md | 中 | 八級順序與參考順序打架 | 3 | 是 |
| 2026-11-19-scaling-aspect-ratio-1-5.md | 大 | 上縮下縮對調；Crestron 連結是 hothardware；EDID 碼 00 無出處；full-screen 定義打架；黑邊與拉伸同時成立 | 4 | 是 |
| 2026-11-19-screen-power-on-sequence-boot-detect-lock-power-saving.md | 大 | DDC/CI 位址前後不一致；checksum 位元組前後不一致；HPD 與 EDID 順序不一致；省電 3–5 秒前後不一致；Header 長度與範例不一致 | 8 | 是 |
| 2026-11-19-timing-fundamentals-pixel-clock-blanking-sync.md | 中 | 類比句「回原位、貼下一批」接不起來 | 0 | 否 |
| 2026-11-20-1-6-de-interlace-chroma-upsampling.md | 大 | 次取樣比例誤寫成上採樣；HDMI 2.1 與 2.2 敘述不一致；去交錯位元歸屬互相矛盾；參考連結與文件名不符；示意位址寫成 DPCD／SCDC，並有多處錯字 | 8 | 是 |
| 2026-11-21-backlight-dimming-pwm-dc-flicker.md | 中 | 滑桿一句主詞接不上；調制／重覆／占空比用字；TÜV 測試條件原文已標待查證 | 1 | 否 |
| 2026-11-21-hdmi-frl-rate-mismatch-scdc-fallback-state-machine.md | 中 | 10 ms 時序沒有出處；HDMI 2.1 頁碼連結不是 PDF；「音視」不成詞 | 2 | 是 |
| 2026-11-21-osd-layering-table-driven-architecture.md | 中 | bpp 除法與註解不一致；問答使用半形冒號；vblank 那句主詞不清 | 1 | 是 |
| 2026-11-21-ota-update-design.md | 小 | 「任一一步」衍字；摘要連續兩個「才」缺逗號 | 0 | 否 |
| 2026-11-22-dp-aux-edid-read-timing-error-parse-offset.md | 中 | 每個 block 都驗證 base 固定標頭；extension count 讀錯緩衝區；AUX 通道與刷新率用詞 | 8 | 是 |
| 2026-11-22-miniled-zone-duty-gamma-consistency.md | 中 | duty 鏈路改為連結；zone 互相干擾的主詞與後文三點不合 | 0 | 否 |
| 2026-11-22-monitor-audio-path-hdmi-dp-arc-earc.md | 大 | eARC 寫成 HDMI 2.2 新增；Audio InfoFrame 發送方向前後矛盾；eARC 路由方向前後矛盾；InfoFrame 位元與範例值；監視… | 5 | 是 |
| 2026-11-22-python-async-chroma-ca410-ddcci-pipeline-backpressure.md | 大 | VCP 0x62 與 0x70 前後矛盾；DDC/CI 封包註解與常數不符；20 ms 寫入間隔無出處；結果佇列輸入輸出接在一起；總線、隊列、代碼、進程用詞 | 7 | 是 |
| 2026-11-22-white-balance-gauss-newton-hessian-pareto.md | 中 | VCP 代碼改為碼；getvcp 16 與 0x16 不一致；比對每個 gain 句讀不通 | 1 | 是 |
| 2026-11-23-advanced-hpd-short-pulse-debounce-noise-robust-state-machine.md | 小 | 無需修改 | 0 | 否 |
| 2026-11-23-ca410-sdk2-low-luminance-uncertainty-ccmx-ccss.md | 中 | 0x6C/0x6E/0x70 誤作擴展增益碼；低亮度 Δxy 與 50–100 ms 無出處；數據、代碼、總線用詞；寫入步驟編號重複 | 3 | 是 |
| 2026-11-23-oled-lifetime-prediction-dynamic-burnin-prevention.md | 大 | 10-bit 分箱與除以 1023 不一致；亮度歷史位元組數與結構不符；Q8.8 峰值裝不下 800 cd/m²；壽命公式與程式不一致；終身期、幂、數據、色… | 5 | 是 |
| 2026-11-23-osd-sram-fragmentation-buffer-overflow.md | 小 | VCP 編號的「代碼」改為「碼」 | 3 | 否 |
| 2026-11-24-calibration-station-mes-event-sourcing-cqrs.md | 中 | VCP 0x62 被寫成 RGB Gain；uuid 切片與 W3C hex 長度不符；create_task 與 copy_context 的版本說法；M… | 5 | 是 |
| 2026-11-24-ddci-protocol-state-machine-property-based-fuzz-testing.md | 中 | DDC/CI 與 MCCS 的定義關係；pytest 結束碼 5 被說成 shell 當成 0；interval_ms 與 sleep 單位不一致；註解把 … | 4 | 是 |
| 2026-11-24-dp21-lttpr-phy-adaptation-link-training-abort.md | 中 | 輪詢加總與註解的毫秒對不上；pattern 清 0 時中止清理到不了；簡體「症状」 | 3 | 是 |
| 2026-11-24-hdmi-21b-frl-training-timeout-recovery-scdc.md | 大 | SCDC 位址名稱與讀寫方向；FLT_Update 位址 0x20 與 0x21 不一致；FLT_Update 由誰置位；CED checksum 範圍；L… | 6 | 是 |
| 2026-11-24-vga-auto-adjust-clock-phase-position.md | 中 | DDC 位址的註腳指到 DMT 表；1080p timing 的註腳指到 VESA 列表頁 | 3 | 是 |
| 2026-11-25-dp21-lttpr-phy-adaptation-abort-handling.md | 中 | one-hot 例子與公開編碼相反；0x102 寫 0 被說成中止；4 秒逾時沒有出處；信號、監視器用詞 | 4 | 是 |
| 2026-11-25-dp21-lttpr-phy-adaptation-failure-link-training-abort.md | 中 | one-hot 顆數與公式矛盾；LANE0_1 寫成四 lane；0x2216 查表與換算式矛盾；監視器改顯示器；繼發器改中繼器 | 4 | 是 |
| 2026-11-25-edid-displayid-block-map-corruption-detection-reconstruction.md | 中 | 刷新率改更新率；這本身分證錯字；DisplayID checksum 位置前後不一；三重驗證卻列四項；不计入改不計入 | 2 | 是 |
| 2026-11-25-supplier-errata-tracking-pcn-workaround-matrix.md | 中 | EDID 位元組序敘述與程式相反；監視器改顯示器；回傳碼句語病 | 1 | 是 |
| 2026-11-25-vesa-dmt-cvt20-timing-calculation.md | 中 | CVT 2.0 標籤與 kernel 註解不符；同一張 host 改同一台 | 1 | 是 |
| 2026-11-26-3d-lut-real-time-recalculation-run-time-verification.md | 大 | vblank 公式缺 V_total；16.67ms 與案例 1.2ms 矛盾；60Hz 卻要求 vblank>20ms；17³ 位元組數與 57KB 不合… | 4 | 是 |
| 2026-11-26-hpd-glitch-filter-adaptive-debounce.md | 大 | 噪聲極佳改高噪聲；1500 與 1.5ms 單位不符；三節 ### 升為 ##；補 roadmap_stage；參考資料連結與書名不符 | 7 | 是 |
| 2026-11-26-miniled-zone-duty-temperature-compensation.md | 中 | 缺 roadmap_stage 已補 senior；監控器、芯片、全局用詞；DPCD 與 DLPC230 敘述不一致；真實血淚案例標題正規化；玩續與硬切-o… | 1 | 是 |
| 2026-11-26-python-automation-white-balance-recovery.md | 大 | 總線數據疊代；0x6C 寫成 16-bit Gain；800ms 與 frame 數不一致；內文裸 URL；多處時序與 VCP 無出處 | 7 | 是 |
| 2026-11-26-python-ddcci-white-balance-calibration.md | 大 | 常見問題順序；總線數據鏈結；复位幹擾疊代；0x62 被當成白平衡 Gain | 1 | 是 |
| 2026-11-26-thC-ddcci-mccs-vcp-multi-instrument-test-framework.md | 大 | 總線數據疊代；0x6C 寫成 16-bit Gain；800ms 與 frame 數不一致；內文裸 URL；多處時序與 VCP 無出處 | 7 | 是 |
| 2026-11-27-cross-protocol-edid-cache-invalidation.md | 中 | 4K144 與 4K60 前後不一致；Linux HPD 門檻與文末待查證打架；灰階誤作灰掉；問答冒號 | 2 | 是 |
| 2026-11-27-logic-analyzer-i2c-cec-uart-decoding.md | 中 | VCP 英文全名錯誤；NOSTART 與 repeated start 不一致 | 1 | 是 |
| 2026-11-27-osd-sram-overflow-dynamic-buffer-reconfiguration.md | 中 | VCP 0x02 被寫成輸入源；引用頁與連結內容不符 | 2 | 是 |
| 2026-11-27-production-line-white-balance-digital-twin-python-simulation-ci.md | 中 | VCP 英文全名錯誤；彩度計改色度計 | 0 | 是 |
| 2026-11-28-dp21-lttpr-discovery-sequence-aux-defer-nontransparent-uhbr.md | 中 | one-hot 解碼表與程式結果互相矛盾 | 1 | 是 |
| 2026-11-28-dpms-standby-power-energystar-erp.md | 小 | 無需修改 | 0 | 否 |
| 2026-11-28-jtag-swd-debug-arm-platform.md | 小 | 第 9 章註腳指到第 8 章；transport 前缺空格 | 0 | 是 |
| 2026-11-28-ml-white-balance-initial-gain-convergence-prediction.md | 中 | 「寫入先進 shadow register」語病；setvcp 三個 VCP 碼寫在同一列 | 0 | 是 |
| 2026-11-28-oscilloscope-power-sequence-hpd-pwm.md | 大 | HPD 高電平 <2 ms 與 glitch 0.25 ms 不一致；PWM 目標 1 kHz 與 >3000 Hz 互相矛盾；1.5V 被註成 3.3V … | 4 | 是 |
| 2026-11-28-usb-pd-protocol-analyzer-ellisys-totalphase-lecroy.md | 中 | 總線、固件、插桩；價格與免維護費無出處；Request 寫成 0x05 | 3 | 是 |
| 2026-11-29-dp21-link-training-fallback-policy-link-rate-before-lane-count.md | 大 | DPCD 位址前後不一致；HBR3 的 0x01 與 0x06 不一致；降級排序與常見問題互相矛盾；鏈路、總線用詞 | 4 | 是 |
| 2026-11-29-hdmi-21b-scdc-read-write-error-scrambler-tmds-bit-clock-ratio.md | 中 | character rate 門檻無出處；CED 位址範圍前後不一致；Update_0 欄說明不通 | 5 | 是 |
| 2026-11-29-mccs-ddcci-capabilities-vcp-implementation.md | 中 | VCP 代碼改為碼；能力字串表缺分隔列；getvcp 範例與長度判斷矛盾 | 4 | 是 |
| 2026-11-29-risk-register-ecr-ecn-ccb-change-control.md | 中 | 業實務缺字；同一根語意不完整 | 2 | 否 |
| 2026-11-29-thC-multi-station-parallel-calibration-resource-scheduling.md | 中 | 總線改匯流排；彩度計與 colorimeter 不符；Python 區塊用了 C 註解；VCP 長度單位與範例值矛盾；案例多出站 D | 4 | 是 |
| 2026-11-30-dp21-aux-defer-nack-retry-budget-lttr-edid-read.md | 中 | 總線改匯流排；0xA0／0xA4 位址無出處 | 4 | 是 |
| 2026-11-30-lcd-oled-mini-led-fw-architecture-diff.md | 中 | 刷新率改更新率；總線改匯流排；TÜV 3000 Hz 與 GtG 無出處；85°C 與 Vblank 70% 無出處 | 3 | 是 |
| 2026-11-30-lcd-oled-mini-led-fw-architecture.md | 中 | GtG 英文寫成 Gray-to-Graph；Mini-LED 介面誤寫 API；常見問題標題多一層井號；FAQ 的 3000 Hz 無出處 | 1 | 是 |
| 2026-11-30-tcon-panel-interface-edp-bringup-timing.md | 小 | 案例句「沒被接收端回應」語病 | 4 | 否 |
| 2026-11-30-thC-ca410-multi-probe-sync-consistency-verification.md | 中 | 總線改匯流排；VCP 0x62/64/66 與 FAQ 互相矛盾；DDC/CI 時序被接到 MCCS；說明字串以 */ 結尾 | 4 | 是 |
| 2026-12-01-ddci-bus-arbitration-multi-dut-deadlock-recovery.md | 小 | 總線改匯流排；監視器改顯示器；數據改資料 | 4 | 否 |
| 2026-12-01-thA-dp-21-ltpr-uhbr-link-training-recovery-state-machine.md | 大 | LTTPR 全名與功能無出處；DPCD 0x00000／0x0100 位址意義；debounce 12 ms 與 10–20 ms 矛盾；DSC 連結冒充 … | 6 | 是 |
| 2026-12-02-gtg-mprt-backlight-strobing-overdrive-tuning.md | 中 | 刷新率改更新率；60 Hz 輸下錯字；幀時間 4.16 ms 與 4.17 ms 不一致；TÜV 主張與註腳不符 | 4 | 是 |
| 2026-12-03-demura-panel-lut-uniformity.md | 大 | L_min 公式與四角 Gain > 1 矛盾；1395 通過與門檻 1400 矛盾；Demura 與 3D LUT 順序矛盾；損失百分比與插值誤差無出處；… | 8 | 是 |
| 2026-12-03-gtg-mprt-strobing-overdrive-tuning.md | 大 | 刷新率改更新率；低頻拖影與低頻 overdrive 過強矛盾；帶領改帶線；ClearMR 條件寫成事實；代碼改程式碼 | 9 | 是 |
| 2026-12-03-thC-chroma-2238-command-queue-pattern-switch-latency.md | 小 | 缺 roadmap_stage；案例標題含情境模擬；鏈路用詞；VPG 簡寫 | 0 | 否 |
| 2026-12-04-dp21a-uhbr20-phy-cts-patterns-lttpr-mode-transition-timing.md | 小 | 無需修改 | 0 | 否 |
| 2026-12-04-full-limited-range-csc-customer-complaints.md | 中 | 黑階量測與 Limited→Full 擴張前後不一致 | 1 | 是 |
| 2026-12-04-hdmi-22-frl-96gbps-ultra96-cable-detection.md | 中 | FRL rate 編碼 7–9 寫成事實；同文另稱該編碼為推測；監測器用詞 | 4 | 是 |
| 2026-12-04-picture-modes-parameter-locking-rules.md | 中 | VCP 0x62 紅增益標成已查證；0x64 黑電平與綠藍增益衝突；VCP 代碼用詞；監視器用詞 | 2 | 是 |
| 2026-12-04-production-line-white-balance-online-adaptive-gain-model.md | 中 | VCP 代碼用詞；Python 區塊用了 C 註解；CA-410 精度無出處 | 1 | 是 |
| 2026-12-04-scaler-polyphase-scaling-aspect-ratio.md | 中 | 簡體伪影；刷新率用詞；監測器用詞；縮放因子 16.16 與右移不一致 | 2 | 是 |

## 已在 `_posts/` 的同名檔

比對的是本 repo `main` 的 `_posts/` 與待校稿原文，不是與修正稿。22 篇內文相同，已發布版只多了站台 front matter：`layout: post` 與 `difficulty`。沒有改這些已發布檔。

| 檔名 | 差異 |
|---|---|
| 2026-11-03-calibration-traceability-serial-mes-rework.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-03-chroma-2238-scpi-test-pattern-automation.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-03-overdrive-table-variable-overdrive-vrr.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-03-usb-if-pd-typec-compliance-integrators-list.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-10-ddci-vcp62-whitebalance-vcp10-brightness-calibration-timing-retry.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-10-edid-checksum-hpd-toggle-reread.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-11-3d-lut-dynamic-interpolation-mode-switch.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-12-ca410-command-set-xyy-cct-deltae-automation.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-13-hdmi-frl-rate-mismatch-scdc-error-state-machine.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-14-backlight-pwm-frequency-bit-depth-dithering-frc.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-16-dp-aux-edid-timing-error.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-16-factory-calibration-station-dut-detection-edid-preflight-rework.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-17-gamut-clamp-mapping-srgb-lock.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-17-calibration-script-fault-tolerance-ddci-bus-conflict-ca410-chroma-retry.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-17-hpd-short-pulse-debounce-state-machine.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-17-als-auto-brightness-cct-compensation-fw-integration.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-17-fw-release-management-versioning-rollback.md | 已發布版多了 layout: post ／ difficulty: advanced；正文相同 |
| 2026-11-18-advanced-lttpr-uhbr20-failure-recovery-state-machine-dp21.md | 已發布版多了 layout: post ／ difficulty: advanced；正文相同 |
| 2026-11-18-joystick-ir-key-input-debounce.md | 已發布版多了 layout: post ／ difficulty: intermediate；正文相同 |
| 2026-11-18-factory-isp-flash-mes-integration.md | 已發布版多了 layout: post ／ difficulty: advanced；正文相同 |
| 2026-11-18-advanced-edid-checksum-error-recovery-hpd-toggle-displayid-reread.md | 已發布版多了 layout: post ／ difficulty: advanced；正文相同 |
| 2026-11-26-3d-lut-real-time-recalculation-run-time-verification.md | `github-overlap.tsv` 標為已發布，但目前 `main` 的 `_posts/` 沒有這個檔名，無法對內文 |

## 各篇

### 2026-11-03-calibration-traceability-serial-mes-rework.md

修改量級：中。

修改要點：
- VCP 代碼（含程式註解）改為 VCP 碼
- 內文已列於參考資料的 ddcutil URL 刪除，保留文件名
- 「導致 rework」改為「因此 rework」，補上句間銜接
- 「只寫本地 log」改為「只寫進本地 log」
- 校正欄位列的半形逗號改為頓號

P1：
- 無

待查證：
- EDID Base Block 0 序號 byte 12-15 的頁碼待查證
- UART 讀取 DUT 序號的方式待查證
- ddcutil getvcp --terse 輸出欄位格式待實機確認
- 廠內 MES API 端點與認證待查證
- ArgyllCMS 版本號與 CA-410 支援待查證

### 2026-11-03-chroma-2238-scpi-test-pattern-automation.md

修改量級：中。

修改要點：
- 「把……統稱 SCPI」補為「統稱為」

P1：
- 無

待查證：
- 2238 手冊註明 RS232 commands are building，完整命令集待查證
- OK/NG 回應是否帶 CR/LF，待實機確認
- 多模組並行時命令落到哪一埠的語法待查證

### 2026-11-03-dp-alt-mode-vdm-pin-assignment-hpd-attention.md

修改量級：中。

修改要點：
- USB 數據模式改為 USB 資料模式
- 首次 AUX 輔助通道改為輔助通道（AUX）
- DP SVID 去掉「示意值」，保留待查證
- 五階段順序、Enter Mode 方向、4 條差分對與避坑同句補待查證
- 「螢幕黑畫面」改為「螢幕維持黑畫面」
- 參考資料英文標題的直引號改為「」

P1：
- 【技術錯誤】「0xFF01，示意值，具體命令碼待查證」已改正文字。0xFF01 被標成示意值，讀者會以為這組 SVID 不能用。同句沒有頁碼，改留待查證，並把命令碼與 SVID 分開；示意程式裡的命令碼維持原註。
- 【技術錯誤】「告訴 source「我要進入 DP 模式」，source 開始輸出 DP 訊號」已標待查證。Enter Mode 由哪一端送出是關鍵協定行為，同句沒有頁碼或規格 URL。不改寫狀態機，只在該句與避坑同一主張補待查證。
- 【無法查證的關鍵數據】「Type-C 線只有 4 條高速 TX/RX 差分對可供 DP 使用」已標待查證。差分對數量是關鍵規格斷言，同句沒有頁碼、URL 或待查證。
- 【技術錯誤】「Pin Assignment E：4 lanes DP（SBU 變體，細節待查證）」僅記錄未改。把 Pin Assignment E 稱為 SBU 變體，容易和 AUX 使用的 SBU 腳混在一起。正文已標細節待查證，未改用語。

待查證：
- DP Alt Mode 五階段順序待查證
- Enter Mode 由 sink 告訴 source、以及避坑要求本端送出 Enter Mode 與 DP Config，待查證
- DP SVID 0xFF01 無規格頁碼，待查證
- Type-C 可供 DP 的高速差分對數量寫成 4 條，待查證
- Pin Assignment E 被寫成 SBU 變體，細節待查證
- HPD 脈寬 0.5 ms 取自 DP MST sideband，Alt Mode 最小值待查證

### 2026-11-03-overdrive-table-variable-overdrive-vrr.md

修改量級：中。

修改要點：
- GtG 的 5×5 與 9×9 衝突處補上「待查證：前後敘述不一致」
- 表格 GtG 列同步標前後敘述不一致，數字未改

P1：
- 【規格引用錯誤】「Table 1 的 GtG 欄寫成「5 × 5 matrix」，與同頁 9×9 敘述不一致」已標待查證。同一來源對 GtG 矩陣尺寸有兩種說法。不改數字，段落與表格兩處都標前後敘述不一致。

待查證：
- adaptivesync.org 對 GtG 同時寫 5×5 matrix 與 9×9，前後敘述不一致
- CTS r1.1 PDF 頁碼待查證
- ClearMR 7000 的 65–75 倍與測試條件待查證
- LFC 重送倍率依平台實作，待查證
- VA 暗階 GtG 的低溫響應與補償係數待查證

### 2026-11-03-usb-if-pd-typec-compliance-integrators-list.md

修改量級：中。

修改要點：
- 散文裡的 Test ID、VDM、Product Type、EPR 括號改為全形
- Authorized Independent Test Lab 後的半形逗號改為全形逗號
- 「取得 Test ID 列入」補逗號，讓列入獨立成句

P1：
- 無

待查證：
- EPR Keep-Alive 逾時後如何離開 EPR，本文未逐條核對
- USB-IF PD 合規測試項目編號與名稱待查證
- 部分 PD 晶片 SDK 預設 VID/PID 與 Product Type，出處待查證
- 思考題所述拔除與過溫的確切時限、狀態轉移未逐條核對

### 2026-11-10-ddci-vcp62-whitebalance-vcp10-brightness-calibration-timing-retry.md

修改量級：中。

修改要點：
- 「White balance」的直引號改為「」
- 02h 與 52h 回報句末補待查證

P1：
- 【無法查證的關鍵數據】「這幾個碼的變化要透過 02h 與 52h 回報」已標待查證。02h／52h 是否用來回報 gain 變化是關鍵 VCP 行為，同句與參考資料都沒有頁碼。

待查證：
- 02h 與 52h 回報 gain 變化，同句無頁碼
- 6Bh／6Dh／6Fh／71h 背光位準的量產支援度待查證
- ddcutil getvcp --brief 欄位格式待實機確認
- CA-410 完整遠端指令表屬授權文件，待查證
- 腳註所引 ddcutil 網頁章節待查證

### 2026-11-10-edid-checksum-hpd-toggle-reread.md

修改量級：小。

修改要點：
- 「一般隨插即用監視器」改為「一般隨插即用顯示器」

P1：
- 無

待查證：
- Windows 與 macOS 的 GPU driver 對 checksum 失敗沒有公開文件，待查證
- 腳註 1、2 標為網頁文件，章節待查證

### 2026-11-11-3d-lut-dynamic-interpolation-mode-switch.md

修改量級：中。

修改要點：
- 把 65³ 容量那句改成先寫位元組、再對應節點數，數字未改
- 其餘用語、標題、出處與程式碼維持原文

P1：
- 無

待查證：
- scaler 硬體 LUT RAM 每個值存幾 bit 屬 NDA，待查證
- 飽和色區 trilinear 與 tetrahedral 誰誤差小，沒有可引用的公開量測，待查證
- 兩張 anchor LUT 線性混合差多少，要實測，待查證
- BT.2408 與 BT.2446 的頁碼待查證
- 33³ LUT 寫入時間為數百 ms 級，待實測標定
- scaler 有沒有可雙 buffer 的 1D tone curve、條目數多少，屬 NDA，待查證
- lcms 1.x 的檔案與行號待查證
- OpenColorIO Interpolation enum 網頁文件的章節待查證

### 2026-11-12-ca410-command-set-xyy-cct-deltae-automation.md

修改量級：中。

修改要點：
- 兩處「至少等 1 秒以上」改為「至少等 1 秒」
- 註解「實測數據」改為「實測資料」
- DDC/CI 位址 0x37 句末加待查證，數字未改

P1：
- 【無法查證的關鍵數據】「顯示器上的 I²C，位址 0x37，可用 ddcutil 操作」已標待查證。位址意義寫成事實，同一句沒有頁碼、URL 或既有待查證。

待查證：
- ΔE00 ≤ 1 約等於肉眼難以分辨，出處待查證
- D65 標稱約 6504 K 的 CIE 15 出處待查證
- CA-410 命令字串與回應格式待查證
- Sharma test data 筆數未逐行核對，待查證
- 本站 GR&R 的 grr_de00 實測資料待查證
- MCCS 的 Display Application 與廠商自訂範圍，版本與頁碼待查證
- 量測穩定模式的 VCP 碼實際值待查證
- 零校正耗時在使用手冊查無數字，待查證
- DDC/CI 的 I²C 位址 0x37 同句無出處，已標待查證

### 2026-11-13-hdmi-frl-rate-mismatch-scdc-error-state-machine.md

修改量級：中。

修改要點：
- CED_UPDATE 定義與兩處「與 kernel 一致」加前後敘述不一致，位元數字未改
- 「雪花雜訊然後黑畫面」「也就是說你」補上逗號

P1：
- 【技術錯誤】「SCDC_CED_UPDATE          (1u << 0)  /* 0x10 */」已標待查證。同篇寫與 kernel drm_scdc.h 一致，該公開標頭的 CED_UPDATE 不是這個位元。數字未改。

待查證：
- HDMI 2.1b 是否規定超過 Max_FRL_Rate 的寫入要怎麼處理，待查證
- PHY 內部錯誤計數是否不受 source 讀取 SCDC 影響，依晶片待查證
- HDMI 2.1a／2.1b 增修未核對，待查證
- 程式裡 CED_UPDATE 的位元與所引 kernel drm_scdc.h 不一致，待查證

### 2026-11-14-backlight-pwm-frequency-bit-depth-dithering-frc.md

修改量級：中。

修改要點：
- FRC 括注「時序抖動」改為「時間抖動」
- 90 Hz 門檻句末加待查證，數字未改
- 刪除內文兩則已列於參考資料的 URL，參考資料的 URL 保留

P1：
- 【技術錯誤】「FRC（Frame Rate Control，時序抖動）」已改正文字。時序抖動在工程語境指 timing jitter；此處 FRC 是時間抖動，沿用後文「時間雜訊」。
- 【無法查證的關鍵數據】「IEEE 1789 認為容易看見閃爍的低頻區（90 Hz 以下）」已標待查證。門檻寫成規格事實，同一句沒有頁碼或 URL。

待查證：
- IEEE 1789 以 90 Hz 以下為容易看見閃爍的低頻區，同句無出處，已標待查證
- IEEE 1789 原文條文頁碼待查證
- spatial-temporal dithering 的 ΔE00 改善幅度本文未給數值，待查證
- DC/PWM 混合方向取決於 LED driver datasheet，待查證

### 2026-11-16-backlight-pwm-frequency-bit-depth-dithering-frc.md

修改量級：小。

修改要點：
- 未改內容，照原文輸出

P1：
- 無

待查證：
- CA-410 低灰階實際積分時間，型錄文字版沒有列出，待查證
- dithering 低頻成分若落進 0–3000 Hz 仍可能不過 TÜV，待查證

### 2026-11-16-dp-aux-edid-timing-error.md

修改量級：中。

修改要點：
- EDID checksum 定義句末加待查證，offset 與加總規則的數字未改

P1：
- 【無法查證的關鍵數據】「最後一個 byte（offset 127，0x7F）是 checksum」已標待查證。位址意義寫成事實，同一句沒有頁碼或 URL，參考資料也未列 E-EDID。

待查證：
- DP 1.1a 是否有更嚴的 0.04 UI cycle-to-cycle jitter 限制，待查證
- EDID Base Block 的 checksum 位於 offset 127，同句無出處，已標待查證

### 2026-11-16-factory-calibration-station-dut-detection-edid-preflight-rework.md

修改量級：小。

修改要點：
- 未改內容，照原文輸出

P1：
- 無

待查證：
- CTA-861 的 HDR Static Metadata 與 HF-VSDB 條文頁碼待查證
- 電源穩定等待時間要看 panel 與 scaler datasheet，待查證
- HPD 電阻值依介面規格與電路設計，待查證
- 部分螢幕不支援或出錯時回傳固定值，依機種待查證
- OSD 關閉 DDC/CI 時的讀取行為依機種，待查證
- E-EDID 結構與 checksum 的條文頁碼待查證
- CTA-861-G/H 條文頁碼待查證

### 2026-11-17-als-auto-brightness-cct-compensation-fw-integration.md

修改量級：小。

修改要點：
- 無需修改

P1：
- 無

待查證：
- 無

### 2026-11-17-calibration-script-fault-tolerance-ddci-bus-conflict-ca410-chroma-retry.md

修改量級：中。

修改要點：
- 「這三種沉默」改為「這三種情況」，與前文收到、沉默、沒空三種反應對得上

P1：
- 無

待查證：
- KM 自有指令的實際字串，原文已標待查證
- 2238 回 OK 的時間點，原文已標待查證
- CA-410 重複性數值，原文已標待查證

### 2026-11-17-fw-release-management-versioning-rollback.md

修改量級：小。

修改要點：
- 「遊戲監視器」改為「遊戲顯示器」
- 「暫存器/訊號線」改為全形斜線

P1：
- 無

待查證：
- 無

### 2026-11-17-gamut-clamp-mapping-srgb-lock.md

修改量級：小。

修改要點：
- 正文色度座標的半形逗號改為頓號
- 「灰色（Y, Y, Y）」改為「灰色（Y、Y、Y）」

P1：
- 無

待查證：
- sRGB 文件 simple clipping 的章節，原文註腳已標待查證

### 2026-11-17-hpd-short-pulse-debounce-state-machine.md

修改量級：中。

修改要點：
- 「裝置管理員的監視器項目」改為「顯示器項目」
- 「三個症狀共用一根」改為「三個症狀共用一個根因」

P1：
- 無

待查證：
- source detect 腳位依 scaler 而定，原文已標待查證
- DP 2.1b 與本文引用的 DP 2.0 頁碼差異，原文已標待查證
- wait_hpd_asserted 的文件出處，原文註腳已標待查證

### 2026-11-18-advanced-edid-checksum-error-recovery-hpd-toggle-displayid-reread.md

修改量級：中。

修改要點：
- 散文半形括號改為全形，程式碼與行內程式不變
- 參考條目的半形連字號分隔改為破折號
- 「高刷新」「高刷」改為「高更新率」
- 「取代/補充」改為全形斜線
- 640×480 與開頭待查證兩處加前後敘述不一致
- HDFury 條目「電壓上升源偵測到」改為「電壓上升，source 偵測到」

P1：
- 【技術錯誤】「Windows 實際會落到哪個解析度，待查證。」已標待查證。開頭說 Windows 解析度待查證，且 DP 損壞 EDID 的 fallback timing 由 source 自選；後文卻把 host 退回 640×480 寫成事實。
- 【技術錯誤】「host 退回 640×480 fallback。」已標待查證。與開頭的待查證及「自選 fallback timing」互相打架。未改 640×480。

待查證：
- EDID 損壞時 Windows 解析度，與後文 host 退回 640×480 前後不一致
- CTA-861 壞 checksum 在 Windows、TV box、KVM 的處理，原文已標待查證
- DP 拔插脈衝實際取多長，原文已標待查證
- DisplayID section header byte 3 的定義，原文已標待查證
- HDMI 低電位是否留 150 ms 餘裕，原文已標待查證
- VESA E-EDID、DisplayID v2.0 與 Errata E9 未對照原文，原文已標待查證

### 2026-11-18-advanced-lttpr-uhbr20-failure-recovery-state-machine-dp21.md

修改量級：中。

修改要點：
- 正文、程式註解與 May 2025 參考條目加上前後敘述不一致
- 參考資料兩個「1.」改為 1 到 8 連續編號，註腳所指的 VESA 規格仍是第 1 條

P1：
- 【規格引用錯誤】「次數受 CDF（Capability Declare File，認證宣告檔）控制（VESA Taipei Workshop Oct 2025 公開簡報）」已標待查證。正文把同 Link Config 重試 1–2 次與 CDF 控制歸給 2025 年 10 月台北簡報，參考資料卻把同一規則寫在 5 月 SF 簡報條目。未改次數、未改出處。
- 【規格引用錯誤】「同 Link Config 重試 1–2 次受 CDF 控制」已標待查證。此句在 May 2025 簡報條目，與正文歸給 Taipei Workshop 的說法不一致。

待查證：
- 同 Link Config 重試 1–2 次與 CDF 控制出自 May 2025 或 Oct 2025 簡報，前後不一致
- DP 2.1／2.1b 與本文 DP 2.0 頁碼的差異，原文已標待查證

圖：
- 圖 1 SVG：DPTX 的 LTTPR／UHBR20 失敗回復狀態機（/monitor-fw-blog/assets/img/posts/advanced-lttpr-uhbr20-failure-recovery-state-machine-dp21/fig-1.svg）

### 2026-11-18-factory-isp-flash-mes-integration.md

修改量級：小。

修改要點：
- 重點摘要補逗號，分開「ACK 不代表內容正確」與後句

P1：
- 無

待查證：
- 無

### 2026-11-18-joystick-ir-key-input-debounce.md

修改量級：小。

修改要點：
- 重點摘要「整包丟掉」後補逗號
- 「結一帳」改為「結一次帳」
- 「追下去共用一根」改為「追下去是同一根因」

P1：
- 無

待查證：
- 程式註解已把 NEC 容差 20% 標為示意、待查證，數值未改
- repeat rate 具體數字文中已寫 kernel 沒給、標待查證
- 三則 kernel 腳註已標章節待查證

### 2026-11-19-cvt-2-1-timing-formula-reduced-blanking.md

修改量級：中。

修改要點：
- hperiod 正文公式與程式 tmp1 各標前後敘述不一致
- DMT 對照句、案例理論 67.5 kHz、修正後 67.5 kHz 各標前後敘述不一致
- 刪除與參考資料重複的腳註裸 URL，保留文件名
- 未改任何時序數字、URL 與頁碼

P1：
- 【技術錯誤】「hperiod = (1000000 - 460 × 1000 × vrefresh)」已標待查證。同一條 hperiod，正文分子是 1000000，程式是 1000 * 1000000。不改數字，兩處標前後敘述不一致。
- 【技術錯誤】「HSYNC 頻率量測 67.2 kHz（理論 67.5 kHz）」已標待查證。表列 1920×1080@60 的 H_TOTAL 2000 與 pixel clock 148.5 MHz，案例卻把 67.5 kHz 寫成理論值與修正後結果。不改數字，兩處標前後敘述不一致。

待查證：
- hperiod 正文分子 1000000 與程式 1000 * 1000000 不一致
- DMT 0x52 表列 H_TOTAL 2000、pixel clock 148.5 MHz，與案例理論 HSYNC 67.5 kHz 不一致
- V_BLANKING 與 V_TOTAL 原文已標本地無 PDF、待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：CVT-RBv2 時序計算流程

### 2026-11-19-input-mode-detect-hv-frequency-timing-table.md

修改量級：中。

修改要點：
- 「垂直刷新頻率」改為「垂直更新率」
- 案例 ±5% 誤判句與避坑指南「差距大」各標前後敘述不一致
- 刪除與參考資料重複的腳註裸 URL，保留文件名
- 未改 timing 表數字與容差數字

P1：
- 【技術錯誤】「量測容差設為 ±5%，把 1280×1024@75 的 80.0 kHz 與 1280×1024@60 的 64.0 kHz 誤判」已標待查證。同文避坑指南寫這兩個水平頻率差距大，±5% 的窗口對不上這個差距。不改數字，兩處標前後敘述不一致。

待查證：
- 案例用 ±5% 解釋 64.0 kHz 與 80.0 kHz 互相誤判，與「差距大」不一致
- 示意程式 SCALER_REF_CLK_HZ 註解已標示意常數、待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：Mode detect 流程

### 2026-11-19-scaler-block-diagram-data-flow.md

修改量級：中。

修改要點：
- 八級順序導語與參考 [^5] 各標前後敘述不一致
- 保留 SVG 路徑與既有待查證標示
- 未改暫存器位址與色度數字

P1：
- 【技術錯誤】「而是八個功能級串起來的資料流」已標待查證。正文順序是 scaling 之後才 CSC，參考 [^5] 的典型順序是 CSC/range 之後才 scaling。不選邊改順序，兩處標前後敘述不一致。

待查證：
- 八級資料流把 scaling 排在 CSC 前，參考 [^5] 把 CSC/range 排在 scaling 前
- 圖 1、scaling 與 OSD 列原文已標業界慣例、待查證
- 案例色度 xy 約 0.01 原文已標示意、待實測

圖：
- SVG 圖 1：/monitor-fw-blog/assets/img/posts/scaler-block-diagram-data-flow/fig-1.svg

### 2026-11-19-scaling-aspect-ratio-1-5.md

修改量級：大。

修改要點：
- 上縮／下縮只改中文標籤以對上 Downscale／Upscale
- 監視器改顯示器、寄存器改暫存器、閃爽改閃爍
- 案例節標題改為真實血淚案例，正文首行補情境模擬
- Crestron 參考列句末標出處與連結不一致，URL 未改
- EDID 碼 00 的版本定義句末加待查證
- full-screen 定義與後文用法、案例黑邊與拉伸各標前後敘述不一致
- 0x1000 已有示意地址，未再加註、未改位址與模式值

P1：
- 【技術錯誤】「上縮（Downscale，例如 4K → 1080p）、下縮（Upscale」已改正文字。中文標籤與括號英文對調。只把上縮改下縮、下縮改上縮，英文與解析度例子未動。
- 【規格引用錯誤】「http://hothardware.com/reviews/display-basics-monitor-specs-guide」已標待查證。說明是 Crestron DM-RMC-4K-SCALER-C，URL 主機是 hothardware。不改 URL，句末標出處與連結不一致。
- 【無法查證的關鍵數據】「EDID 1.0-1.2 的 `00` 表示 1:1，EDID 1.3+ 表示 16:10」已標待查證。這是 EDID 版本行為的規格斷言，同句沒有頁碼、URL、待查證或示意。不改 00、1:1、16:10。
- 【技術錯誤】「full-screen（維持長寬比）」已標待查證。前文把 full-screen 定義成填滿螢幕且可能變形或裁切，後文把 full-screen 寫成維持長寬比。不選邊改定義。
- 【技術錯誤】「強制拉伸，結果畫面變形且四周留下黑邊」已標待查證。同一段先寫 letterbox 與四周黑邊，又寫誤判後強制拉伸。不改情節，標前後敘述不一致。

待查證：
- Crestron 文件說明與 hothardware 連結不一致
- EDID 1.0-1.2 與 1.3+ 對碼 00 的定義沒有頁碼或 URL
- full-screen 前文為填滿且可能變形，後文寫成維持長寬比
- 案例同時寫 letterbox 黑邊與強制拉伸變形

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：polyphase 讀取流程

### 2026-11-19-screen-power-on-sequence-boot-detect-lock-power-saving.md

修改量級：大。

修改要點：
- 刷新率改更新率、訊號源改來源端、廠商／產品／製造廠代碼改碼
- DDC/CI 0x50 與 0x37 的正文和註解標前後敘述不一致
- checksum 的 byte 126／127、表 1 與程式賦值標前後敘述不一致
- HPD 後讀 EDID、EDID 就緒後才 assert、思考題答案三處標前後敘述不一致
- 3–5 秒與文末超時待查證標前後敘述不一致
- 表 1 Header 長度與範例標前後敘述不一致
- 常見問題三處句末半形句號改全形
- 未改位址、時序、VCP 值、URL 與 SVG 路徑

P1：
- 【技術錯誤】「透過 DDC/CI（I²C 位址 0x50）」已標待查證。同文又寫 DDC/CI 位址為 0x37，且註解把 0x50 標成已查證。不改位址，兩處標前後敘述不一致。
- 【技術錯誤】「checksum（byte 126、extension flag byte 127）」已標待查證。正文把 checksum 放 byte 126、extension flag 放 byte 127；表 1 與程式把 0x7E／126 當 extension、0x7F／127 當 checksum。不改數字。
- 【技術錯誤】「長脈衝穩定後才拉高 HPD 並啟動後續 EDID 讀取」已標待查證。同段注意框寫 HPD assert 要等 EDID／AUX／連結訓練就緒之後，思考題答案又寫先確認 HPD 再讀 EDID。不選邊改順序。
- 【無法查證的關鍵數據】「典型 3–5 秒，依 ENERGY STAR/ErP Lot 5 要求」已標待查證。此句把無訊號超時寫成規範要求，後文又說超時建議值需查最新規範。不改秒數。
- 【技術錯誤】「16 bytes ／ Header ／ EDID 開頭標記 ／ 00 FF FF FF FF FF FF 00」已標待查證。同一列寫 16 bytes，範例只有 8 個位元組。表雖標示意，長度與範例仍互相不一致。不改位址與範例。

待查證：
- DDC/CI 位址一處寫 0x50、一處寫 0x37
- checksum 與 extension flag 的 byte 126、127 前後對不上
- HPD assert 與 EDID 就緒的先後，正文、注意框與思考題答案不一致
- 無訊號 3–5 秒寫成 ENERGY STAR／ErP 要求，後文又說超時值待查證
- 表 1 Header 列寫 16 bytes，範例為 8 bytes
- HPD toggle 的 delay 2 ms 註解已標依 DP 2.1b 待查證
- 表 2 面板 T1–T7 原文已標示意值、待查證
- ENERGY STAR 功耗限值原文已標待查證

圖：
- SVG 圖 1：/monitor-fw-blog/assets/img/posts/screen-power-on-sequence-boot-detect-lock-power-saving/fig-1.svg

### 2026-11-19-timing-fundamentals-pixel-clock-blanking-sync.md

修改量級：中。

修改要點：
- 工廠類比改為「留一段空檔，讓治具回原位再貼下一批」

P1：
- 無

待查證：
- 無

### 2026-11-20-1-6-de-interlace-chroma-upsampling.md

修改量級：大。

修改要點：
- 依 level 常見對照補必填，非作者原值（beginner → foundations）
- 標題改為「真實血淚案例」
- 帶寬→頻寬、兼容→相容、寄存器→暫存器、實務項目→實案
- 錯字與語病：proper、1080i 重複、閃爽、鎂定、釘對、与、系數、語序
- 4:4:4「無壓縮」與次取樣比例裡的「上採樣」已改正
- HDMI 版本、去交錯位元、DPCD 0x1E0、CTA 取樣位置標待查證
- 參考資料三則標出處與連結不一致
- 「以確保」殘句併入上一句
- 原稿缺 prerequisites，補成「待作者補：原稿未填」，沒有另編先備知識

P1：
- 【技術錯誤】「4:4:4（無壓縮、每個像素都有完整色彩）、4:2:2（水平上採樣一半）」已改正文字。4:4:4 不是無壓縮；這句在講次取樣比例，卻寫成上採樣，會把 subsampling 與 upsampling 教反。
- 【規格引用錯誤】「因為它能在 HDMI 2.1 的 48Gbps 帶寬內順利傳輸」已標待查證。正文把 4K@60 8-bit 色度次取樣歸因於 HDMI 2.1 48Gbps，參考資料改稱 HDMI 2.2，版本互相矛盾，且該句沒有頁碼。
- 【規格引用錯誤】「EDID Bit 0 為 0」已標待查證。同篇另寫 DisplayID block 0x01 與 CTA-861，去交錯旗標歸在哪一份規格互相矛盾。
- 【技術錯誤】「通常在 scaler DPCD 0x1E0 區段或 HDMI SCDC 狀態寄存器」已標待查證。上文已把 0x1E0 標成示意地址，避坑指南卻寫成 DPCD 或 SCDC 的公開暫存器。
- 【規格引用錯誤】「CTA-861 EDID Standard - Deinterlacing flag in display parameters」已標待查證。說明寫 CTA-861，連結是 Wikipedia 的 DisplayID 頁，出處與連結不一致。
- 【無法查證的關鍵數據】「sample location 設定為 co-sited（1）以符合 CTA-861 4:2:0 定義」已標待查證。把示意列舉值 1 寫成 CTA-861 的 4:2:0 定義，該句沒有頁碼或 URL。
- 【技術錯誤】「強制設定 4:4:4 會讓帶寬超標，導致畫面異常或自動降級」已標待查證。把 scaler 色彩模式寫成連結頻寬超標，沒有出處。
- 【規格引用錯誤】「VESA DisplayID 1.3 Standard - Deinterlacing support in Display parameters block」已標待查證。說明是 DisplayID 1.3 標準本文，連結是 VESA 新聞稿，出處與連結不一致。

待查證：
- HDMI 2.1 48Gbps 與參考資料 HDMI 2.2 對 4K@60 8-bit 色度次取樣的版本敘述不一致。
- EDID Bit 0、DisplayID block 0x01 與 CTA-861 對 deinterlacing 旗標的歸屬不一致。
- 參考資料 1 的連結是 VESA 新聞稿，不是 DisplayID 1.3 標準本文。
- 參考資料 2 的連結與 HDMI 2.2 規格章節說明不一致。
- 參考資料 3 的連結是 Wikipedia DisplayID，不是 CTA-861。
- DPCD 0x1E0 或 SCDC 被寫成 de-interlace 控制暫存器，缺出處。
- co-sited（1）被寫成 CTA-861 4:2:0 定義，缺出處。
- 強制設定 4:4:4 會讓頻寬超標，技術核心與思考題都沒有出處。

### 2026-11-21-backlight-dimming-pwm-dc-flicker.md

修改量級：中。

修改要點：
- 脈波寬度調制改為調變，與後文「調變深度」一致
- 占空比改為佔空比
- 重覆改為重複
- 「滑桿就會覺得」改為「使用者會覺得滑桿」

P1：
- 無

待查證：
- TÜV Flicker Free 完整測試規範（測試距離、攝影機規格、亮度階數）keyword 頁沒寫，正文已標待查證。

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：亮度指令到背光輸出的調光流程

### 2026-11-21-hdmi-frl-rate-mismatch-scdc-fallback-state-machine.md

修改量級：中。

修改要點：
- 「準備接收音視」改為「準備接收影音」
- 10 ms 時序句末標待查證
- HDMI 2.1 PDF 頁碼那一列標出處與連結不一致

P1：
- 【無法查證的關鍵數據】「source 寫 FRL_Rate 後 10 ms 內要寫好 LTP 並 set FLT_UPDATE。」已標待查證。這是時序門檻，參考資料沒有寫 10 ms，該句也沒有頁碼或 URL。
- 【規格引用錯誤】「標準 2.1 PDF p.97、p.361、p.364–366」已標待查證。說明引用 HDMI 2.1 PDF 頁碼，連結卻是 https://www.hdmi.org/spec，不是該 PDF。

待查證：
- source 寫 FRL_Rate 後 10 ms 內要寫好 LTP 並 set FLT_UPDATE，沒有頁碼或 URL。
- 參考資料把 HDMI 2.1 PDF 頁碼指到 https://www.hdmi.org/spec，連結不是該 PDF。

### 2026-11-21-osd-layering-table-driven-architecture.md

修改量級：中。

修改要點：
- 記憶體溢出改為溢位
- 表格裡中文並列的半形逗號改為全形
- 常見問題的 Q、A 冒號改為全形
- 「此時更新硬體看不見」改為「此時更新，畫面上看不到」
- bpp 除法那一行加待查證註解，算式未改

P1：
- 【技術錯誤】「glyph_count * (subset->bpp / 8) * GLYPH_W * GLYPH_H」已標待查證。欄位註解允許 1/2/4/8 bpp，整數除以 8 在 bpp 小於 8 時得到 0，計算和註解對不上。未改算式。

待查證：
- 字型 subset 位元組數以 bpp/8 整數除法計算，與 1/2/4/8 bpp 註解不一致。

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart：Scaler 影像混合管線與 OSD Layer 位置
- mermaid sequenceDiagram：OSD 更新時序與 vblank 同步

### 2026-11-21-ota-update-design.md

修改量級：小。

修改要點：
- 「任一一步」改為「任一步」
- 摘要「才把 image OK 寫成 0x01 才永久換位」補上逗號

P1：
- 無

待查證：
- 無

### 2026-11-22-dp-aux-edid-read-timing-error-parse-offset.md

修改量級：中。

修改要點：
- 第一次「AUX 通道」改為「輔助通道（AUX）」，其後改為「輔助通道」
- 高刷新率改為高更新率
- 「EDID 讀取位址 0x50 讀取」刪掉重複的讀取
- 每個 block 驗證固定標頭的句子與程式註解標前後敘述不一致
- extension count 取自 edid_buf 的那一行標待查證，算式未改

P1：
- 【技術錯誤】「每個 128 位元組 block 先驗證固定標頭與 checksum」已標待查證。前文與參考資料把 00 FF 固定標頭、byte 126 extension count 放在 base block；這裡改成每個 block 都驗證固定標頭，前後不一致。未改檢查邏輯。
- 【技術錯誤】「*ext_count_out = edid_buf[EDID_EXT_COUNT_OFFSET];」已標待查證。讀回的 block 寫進 shadow，extension count 卻取自未在此函式寫入的 edid_buf。未改讀哪個緩衝區。

待查證：
- 每個 128 位元組 block 都驗證固定標頭，與 base block 才描述 00 FF 標頭的敘述不一致。
- edid_commit() 的 extension count 取自 edid_buf，讀回資料寫在 block 與 shadow。
- 參考資料 1 已標頁碼待查證。
- 參考資料 2 已標頁碼待查證。
- 參考資料 3 已標頁碼待查證。
- 參考資料 4 已標頁碼待查證。
- 參考資料 5 已標頁碼待查證。
- 參考資料 6 已標頁碼待查證。

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram：I2C-over-AUX EDID 讀取狀態機

### 2026-11-22-miniled-zone-duty-gamma-consistency.md

修改量級：中。

修改要點：
- 鏈路改為連結，共 4 處
- 「三個 zone 之間互相干擾」改為 zone 之間會互相干擾，後文仍是三個機制

P1：
- 無

待查證：
- 無

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：Mini-LED 分區控光 per-frame 處理流程

### 2026-11-22-monitor-audio-path-hdmi-dp-arc-earc.md

修改量級：大。

修改要點：
- 監視器改為顯示器，VCP 代碼改為 VCP 碼
- HDMI 2.2 新增 eARC 句末標待查證，版本號未改
- InfoFrame 發送方向矛盾的兩側標前後敘述不一致
- eARC 路由方向矛盾的兩側標前後敘述不一致
- HPD assert 時序標待查證
- InfoFrame 位元說明與 0x31、0x83 範例標待查證，數字未改

P1：
- 【技術錯誤】「eARC（Enhanced Audio Return Channel）則是 HDMI 2.2 新增的回程頻道」已標待查證。eARC 不是 HDMI 2.2 才新增。版本號依規定不改，只在句末標待查證。
- 【技術錯誤】「來源端先發一小包「宣告訊息」告訴顯示器音訊參數」已標待查證。前文說來源端發送 InfoFrame，圖 1 與後文又寫成顯示器韌體封裝並發送。兩側都標前後敘述不一致，不改圖。
- 【技術錯誤】「音響條不會將音訊路由到顯示器，音訊只能從 TV 輸出」已標待查證。與同篇「顯示器把接收到的音訊送回音響條」方向相反。兩側都標前後敘述不一致。
- 【無法查證的關鍵數據】「HPD 要在音訊路徑就緒後才 assert」已標待查證。時序寫成事實，同句沒有頁碼、URL、示意或出處。
- 【規格引用錯誤】「高 4 位元 coding_type + 低 3 位元 channels-1」已標待查證。表雖標示意，但位元說明與 0x31（PCM，2 聲道）、0x83（48kHz，24 位元）和所引 pack_payload 對不上。十六進位不改。

待查證：
- eARC 是否為 HDMI 2.2 新增，原文版本號未改
- Audio InfoFrame 與 DP SDP 由來源端送出，還是由顯示器韌體送出
- eARC 是顯示器把音訊送回音響條，還是音響條把音訊路由到顯示器
- HPD 是否必須在音訊路徑就緒後才 assert
- Audio InfoFrame 第 0、1 位元組的位元配置，以及 0x31、0x83 的解讀

圖：
- 仍有 live mermaid 3 個區塊，未轉 SVG、未刪
- mermaid sequence：HDMI 音訊握手流程
- mermaid state：顯示器音訊路徑狀態機
- mermaid sequence：eARC HPD assert 時序

### 2026-11-22-python-async-chroma-ca410-ddcci-pipeline-backpressure.md

修改量級：大。

修改要點：
- 總線改匯流排、隊列改佇列、進程改行程、代碼改碼
- 背壓句改為下游跟不上時才阻塞；重複的第 4 點改為第 5 點
- 延避改為延遲
- 常見問題的半形冒號改為全形
- 0x62／0x70 的已查證句與後文音量定義都標前後敘述不一致
- 0x84、0x82 的註解標常數與註解不一致
- Get VCP 回覆與 xyY／XYZ 標待查證
- 20 ms 寫入間隔與 q_result 雙接標待查證，數字與接線未改

P1：
- 【規格引用錯誤】「0x62 (RGB Gain)、0x70/0x71 (Gamma LUT) 為 MCCS 標準代碼」已標待查證。同篇後文與參考資料寫 0x62 是 Speaker Volume，白平衡是 0x16/0x18/0x1A。0x70 亦非 Gamma LUT。代碼數字不改，兩側標前後敘述不一致。
- 【技術錯誤】「length(0x84=with reply), payload len=3」已標待查證。常數 0x84 的長度欄是 4，註解卻寫 payload len=3。數字不改，註解末標常數與單位註解不一致。
- 【技術錯誤】「Get VCP Feature (0x51, length=1, payload=VCP code)」已標待查證。旁邊常數是 0x82，長度欄為 2，註解卻寫 length=1。數字不改。
- 【規格引用錯誤】「已查證：MCCS v2.2a Get VCP Feature Reply 格式」已標待查證。回覆以 resp[3]、resp[5] 取最大／現值，與所引 MCCS reply 的欄位順序不一致。偏移不改，只標待查證。
- 【技術錯誤】「設定量測模式：xyY + CCT」已標待查證。上一行註解寫 xyY，下一行指令是 CONF:COLOR:MODE XYZ。指令字串不改。
- 【技術錯誤】「stage_ddcci_writer(self.ddc, self.q_result, self.q_result」已標待查證。色度計輸出、DDC/CI 輸入與輸出、結果收集都接 q_result，與三級串接管線圖不一致。接線不改寫。
- 【無法查證的關鍵數據】「MCCS v2.2a 規範要求連續寫入間隔 ≥ 20 ms」已標待查證。同篇引用的 MCCS 時序是回覆上限 40 ms 與 250 ms，沒有 20 ms 寫入間隔的出處。20 ms 不改。

待查證：
- VCP 0x62 是 RGB Gain 還是 Audio Speaker Volume，同篇兩說
- VCP 0x70/0x71 是否為 Gamma LUT
- Set VCP 註解 payload len=3 與常數 0x84 不一致
- Get VCP 註解 length=1 與常數 0x82 不一致，回覆欄位偏移也待核對
- CA-410 模式註解 xyY 與指令 CONF:COLOR:MODE XYZ 不一致
- stage_ddcci_writer 的輸入、輸出都接 q_result
- 連續寫入間隔 ≥ 20 ms 是否為 MCCS v2.2a 要求

圖：
- 仍有框線字元圖 7 行，未改畫、未刪
- 框線字元圖：Pattern、Colorimeter、DDC/CI 三路管線

### 2026-11-22-white-balance-gauss-newton-hessian-pareto.md

修改量級：中。

修改要點：
- VCP 代碼改為 VCP 碼
- 「比對每個 gain」改為「比對每個 gain 分別擾動」的比較句
- getvcp 16 旁標前後敘述不一致，數值未改

P1：
- 【技術錯誤】「"getvcp", "16"」已標待查證。ddcutil 不帶 0x 的 16 是十進位，等於 0x10 亮度，與同函式 VCP_GAIN_R 0x16 紅增益不一致。數字不改。

待查證：
- getvcp 參數 16 依 ddcutil 為十進位，對應 0x10，與 VCP_GAIN_R 0x16 不一致

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：白平衡高斯-牛頓＋LM＋Pareto 迴圈

### 2026-11-23-advanced-hpd-short-pulse-debounce-noise-robust-state-machine.md

修改量級：小。

修改要點：
- 未改原文

P1：
- 無

待查證：
- 無

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid state：HPD long/short pulse 狀態機
- mermaid sequence：short pulse 正確處理時序

### 2026-11-23-ca410-sdk2-low-luminance-uncertainty-ccmx-ccss.md

修改量級：中。

修改要點：
- 數據改資料、代碼改碼、總線改匯流排
- 0x6C/0x6E/0x70 句末標待查證，代碼未改
- 低亮度 Δxy 與 50–100 ms 等待標待查證
- 重複的第 4 步改為第 5 步
- 常見問題半形冒號改為全形

P1：
- 【規格引用錯誤】「或廠商擴展碼 0x6C/0x6E/0x70，需查對應 Scaler SDK」已標待查證。這三碼在 MCCS 是 RGB Black Level，不是白平衡擴展增益。代碼不改，句末標待查證。
- 【無法查證的關鍵數據】「隨機跳動（$\Delta xy > 0.005$）」已標待查證。把快速模式下 Δxy > 0.005 寫成事實，同句沒有頁碼、URL 或示意。
- 【無法查證的關鍵數據】「強制等待 50–100 ms」已標待查證。寫入後等待時間寫成要求，同句沒有規格出處。時間數字不改。

待查證：
- 0x6C/0x6E/0x70 是廠商白平衡擴展碼，還是 MCCS 黑階碼
- 快速模式在 0.01 cd/m² 以下是否造成 Δxy > 0.005
- DDC/CI 寫入 Gain 後是否必須等 50–100 ms

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：CA-410 量測模式動態切換

### 2026-11-23-oled-lifetime-prediction-dynamic-burnin-prevention.md

修改量級：大。

修改要點：
- 終身期改為壽命，幂改為冪，數據改為資料，色座改為色座標
- mermaid 註解移入程式區塊
- 10-bit 分箱與除以 1023 標前後敘述不一致
- 4+4+2 bytes 與 last_update_tick 標前後敘述不一致
- Q8.8 與 800 cd/m² 標前後敘述不一致，數字未改
- 壽命公式與重複 luma 加權標前後敘述不一致
- 常見問題半形冒號改為全形

P1：
- 【技術錯誤】「0–31, 32–63, ..., 224–255（10-bit 對應）」已標待查證。8 箱、箱寬 32 只覆蓋 0–255，卻標 10-bit；程式又以 1023 當滿刻度。數字不改，兩側標前後敘述不一致。
- 【技術錯誤】「每區塊 4+4+2 bytes」已標待查證。表說每區 10 bytes，結構還有 last_update_tick 4 bytes。數字不改。
- 【技術錯誤】「16-bit Q8.8」已標待查證。Q8.8 的整數部分放不下策略表的 800 cd/m²，賦值又直接轉成 uint16_t。亮度數字不改。
- 【技術錯誤】「L_0 \times \left(\frac{L_{ref}}{L}\right)^\beta」已標待查證。公式兩邊都用 L，並含 Arrhenius 項；下方程式只用參考亮度除平均亮度的冪次，沒有溫度項。公式不改。
- 【技術錯誤】「luma_rep * cd_per_luma_step * time_hr * 1000.0f」已標待查證。累計時已乘 luma_rep，風險分數與壽命預測讀回時又乘 luma_weight。算式不改。

待查證：
- 8 個寬度 32 的灰階箱是否對應 10-bit，以及為何除以 1023
- 每區亮度歷史是 4+4+2 bytes，還是含 last_update_tick 的 14 bytes
- 16-bit Q8.8 能否記錄 800 cd/m² 這類峰值
- 壽命公式的 L 與 Arrhenius 項，是否與下方程式同一模型
- 已存劑量再乘 luma_weight 是否重複加權

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：OLED 自適應保護閉環

### 2026-11-23-osd-sram-fragmentation-buffer-overflow.md

修改量級：小。

修改要點：
- 虛擬控制面板代碼、這幾個代碼、等代碼，改為「碼」
- 六段標題、情境模擬、roadmap_stage 原本已齊，未改

P1：
- 無

待查證：
- MCCS 對 VCP 0x02 通知時序、DDC/CI 封包格式與 timeout 未引用原文
- SEI CERT STR31-C 本次未取得內文
- OSD pool 大小與各 scaler SRAM 屬示意或 NDA

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart：OSD 字串從事件到輸出的記憶體路徑
- mermaid sequenceDiagram：DDC/CI 與 OSD 按鍵同時改值的互斥順序

### 2026-11-24-calibration-station-mes-event-sourcing-cqrs.md

修改量級：中。

修改要點：
- VCP 0x62／0x60 的語意與 MCCS 公開性標待查證，數字未改
- uuid 切片與 create_task context 說法標待查證
- Python 裡無效的 /* */ 改成 # 註解
- 註解「10 疊代」改為「10 迭代」
- I2C 總線、事件總線改為匯流排
- 常見問題的半形冒號改為全形

P1：
- 【技術錯誤】「寫 VCP 0x62（RGB Gain）」已標待查證。ddcutil 公開表把 0x62 列為喇叭音量、0x60 列為輸入源，RGB gain 是 0x16／0x18／0x1A。位址未改。
- 【規格引用錯誤】「VESA MCCS 標準 V3.0（公開）」已標待查證。驅動註解寫公開，參考資料 [^7] 寫會員限定，前後不一致。
- 【技術錯誤】「16 hex chars 符合 W3C span-id 格式」已標待查證。uuid4() 的字串含連字號，[:16] 達不到 span-id 的十六進位長度。程式未改。
- 【技術錯誤】「預設**不**繼承父 task 的 context」已標待查證。Python 3.7 起 Task 建立時就複製 context，copy_context 也自 3.7 就有。版號未改。

待查證：
- VCP 0x62 是否為 RGB Gain、0x60 是否為 RGB Offset
- MCCS V3.0 一文寫公開、參考資料寫會員限定
- uuid4 字串切片是否符合 W3C trace-id／span-id 的 hex 長度
- create_task 是否預設不複製 context，以及 copy_context 是否自 3.11 才有
- CA-410 與 Chroma 2238 指令集、ISA-95 交易細節，原文已列待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：事件溯源與 CQRS 架構總覽

### 2026-11-24-ddci-protocol-state-machine-property-based-fuzz-testing.md

修改量級：中。

修改要點：
- DDC/CI 與 MCCS 的關係、shell if 的說法標待查證
- sleep 單位與變數名不一致，註解標待查證，數值未改
- 「bus 1」改為「display 1」
- 不支援的代碼改為碼
- 「或artifact」補上空格

P1：
- 【技術錯誤】「DDC/CI 是 MCCS 定義、跑在 I2C 上的主從命令集」已標待查證。DDC/CI 與 MCCS 是兩份標準：命令集是 MCCS，承載它的是 DDC/CI。結論未改。
- 【技術錯誤】「被 shell 的 `if` 當成 0」已標待查證。shell 的 if 只把結束碼 0 當成功。結束碼 0 到 5 的意義有 pytest 出處，數字未改。
- 【技術錯誤】「interval_ms=st.floats(min_value=0.001, max_value=0.1)」已標待查證。time.sleep 的單位是秒，變數名卻寫 ms。數值未改。
- 【技術錯誤】「bus 1 為示意」已改正文字。ddc() 第一參數是 display，匯流排是全域 BUS。數字 1 未改。

待查證：
- DDC/CI 是否由 MCCS 定義
- shell 的 if 是否會把 pytest 結束碼 5 當成 0
- interval_ms 的數值單位是毫秒還是秒
- ACK 逾時、重試與狀態機轉移，原文已標示意

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：DDC/CI Get VCP Feature 的請求與回應
- mermaid stateDiagram：DDC/CI 命令處理狀態機

### 2026-11-24-dp21-lttpr-phy-adaptation-link-training-abort.md

修改量級：中。

修改要點：
- 輪詢註解末尾加常數與單位不一致
- 0x102 清 0 的註解補上 worst 仍是初值、中止清理到不了
- 「症状」改為「症狀」
- 有頁碼的 DP 2.0 敘述未改成待查證

P1：
- 【技術錯誤】「00h→0.4ms、01h→4ms … 06h→64ms」已標待查證。同一段程式 rd 為 0 時加 1，其餘乘 4；與註解的 0.4ms 以及 06h 的 64ms 對不上。常數未改。
- 【技術錯誤】「還沒完成當作中止，清狀態等下一輪」已標待查證。進入 0x102 為 0 的分支時 worst 仍是初值，尚未逐跳檢查，中止清理分支到不了。流程未改。

待查證：
- 輪詢程式的加總與旁邊毫秒註解不一致
- pattern 清 0 時是否真的會走進中止清理
- 0x204 bit4、0x02216h bit7、TPS2_CDS，原文已標待查證

圖：
- 仍有 live mermaid 3 個區塊，未轉 SVG、未刪
- mermaid flowchart：三段連結與 DPCD 位址分工
- mermaid sequenceDiagram：128b/132b 逐跳連結訓練握手
- mermaid stateDiagram：接收端訓練狀態機

### 2026-11-24-hdmi-21b-frl-training-timeout-recovery-scdc.md

修改量級：大。

修改要點：
- SCDC 表、時序表、FLT_Update 方向與 checksum 範圍標待查證，位址與數字未改
- 0x20 與 0x21 的 FLT_Update 兩處標前後不一致
- CED 逐位元組相加的迴圈標待查證
- 10ms 符合 CTS、500 對應 BER 標待查證
- LTTPR 英文全名改正
- 鏈結改為連結，DDC 總線改為匯流排
- 常見問題標題的半形冒號改為全形

P1：
- 【規格引用錯誤】「Sink 宣告目標 FRL Rate」已標待查證。公開 HDMI 2.1 SCDC：0x10 是 Update Flags，FRL rate 在 0x31 且由 Source 寫入。位址未改。
- 【技術錯誤】「Bit 1：`FLT_Update`（Source 完成參數更新後置位）」已標待查證。暫存器表寫 0x20 bit1，後文、時序表與程式寫 0x21 bit1。兩處都標前後不一致，未選邊改位址。
- 【規格引用錯誤】「FLT_Update 由 Source 置位、Sink 僅讀取」已標待查證。公開規格是 Sink 把 0x10 bit5 FLT_update 置 1，Source 寫 1 清除。方向未改。
- 【技術錯誤】「0x50–0x5A 共 11 bytes 總和不為 0」已標待查證。0x56 才是 checksum；0x57–0x58 是 Lane 3 計數，0x59–0x5A 是 RS 訂正計數。範圍未改。
- 【技術錯誤】「符合 HDMI CTS 互操作測試的典型回應窗口」已標待查證。10ms 被寫成符合 CTS，同句沒有頁碼或 URL。數字未改。
- 【技術錯誤】「LTTPR（Linear Time-Phase Equalizer）」已改正文字。LTTPR 是 Link Training Tunable PHY Repeater，不是 Linear Time-Phase Equalizer。

待查證：
- SCDC 0x10／0x20／0x21／0x31 的名稱、位元與讀寫方向
- FLT_Update 在 0x20 bit1 還是 0x21 bit1，以及由 Source 還是 Sink 置位
- 0x56–0x5A 是否為 5 byte checksum，11 byte 總和是否須為 0
- CED 六個位元組直接相加是否等於錯誤數
- 10ms 輪詢與 500 次錯誤對 10⁻⁹ BER 是否有 CTS 出處
- FRL training timeout 的毫秒數，原文參考資料已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram：HDMI 2.1b FRL Link Training 狀態機與逾時保護點

### 2026-11-24-vga-auto-adjust-clock-phase-position.md

修改量級：中。

修改要點：
- DDC/CI 0x37、EDID 0x50 的註腳標出處不一致，位址未改
- DMT 0x52 timing 句末註腳標出處不一致，時序數字未改

P1：
- 【規格引用錯誤】「已查證為公開定義[^2]」已標待查證。註腳 [^2] 的說明是 drm_edid.c 的 DMT timing，沒有寫 0x37 與 0x50。位址未改。
- 【規格引用錯誤】「NHSYNC／NVSYNC[^4]」已標待查證。這組數字出現在註腳 [^2] 的 kernel 表；[^4] 是 VESA 標準列表頁。數字未改，與 kernel DMT 表一致。

待查證：
- 0x37 與 0x50 的「已查證」是否該指向註腳 [^2]
- 1920×1080 timing 句末的註腳 [^4] 是否指錯文件
- VESA DMT 1.0 Rev 13 頁碼，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram：VGA auto-adjust 狀態機

### 2026-11-25-dp21-lttpr-phy-adaptation-abort-handling.md

修改量級：中。

修改要點：
- one-hot 例子、0x102 寫 0、4 秒逾時標待查證，數字未改
- 信號改為訊號
- 監視器 scaler 改為顯示器 scaler

P1：
- 【技術錯誤】「0x01 代表 1 顆、0x02 代表 2 顆、0x04 代表 4 顆」已標待查證。公開 DP 與 kernel 是 0x80=1、0x40=2，直到 0x01=8。hweight8 只判斷設了幾位，顆數是 8 減 ilog2。例子數字未改。
- 【技術錯誤】「寫成 0 代表中止」已標待查證。0x102 寫 0 也是訓練結束通知，成功收尾同樣會寫 0。位址未改。
- 【技術錯誤】「避免主機 4 秒逾時」已標待查證。4 秒被寫成主機逾時，同句沒有頁碼或 URL。數字未改。

待查證：
- 0xF0002 的 0x01／0x02／0x04 是否分別代表 1、2、4 顆
- 0x102 寫 0 是否只代表中止
- 主機連結訓練逾時是否為 4 秒
- 0x204 bit4 在 DP 2.0 正文是否仍為 RESERVED，本文依 kernel 巨集書寫

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid graph：DP 2.1 LTTPR 逐跳連結訓練拓樸

### 2026-11-25-dp21-lttpr-phy-adaptation-failure-link-training-abort.md

修改量級：中。

修改要點：
- 監視器改為顯示器
- PHY 繼發器改為中繼器
- one-hot 對照與公式兩處標前後不一致，數字未改
- LANE0_1 的四 lane 敘述標前後不一致
- 0x2216 查表與換算式標前後不一致
- long pulse ≥2ms 句末標待查證

P1：
- 【技術錯誤】「0x08 → 1 顆、0x04 → 2 顆、0x02 → 4 顆、0x01 → 8 顆」已標待查證。同文又寫 kernel 公式 8-ilog2(count)。0x08、0x04、0x02 對不上該公式。數字未改，表、避坑第 3 點與常見問題已一併標註。
- 【技術錯誤】「0x77=四 lane 全部 CR+EQ+SYMBOL」已標待查證。同一格寫的是 LANE0_1，一個位元組只含 lane 0 與 lane 1。
- 【規格引用錯誤】「0x00=400µs、0x01=4ms、0x02=8ms…0x06=64ms」已標待查證。同句又說 kernel 以 (val+1)×unit 換算，與所列查表值不能同時成立。
- 【無法查證的關鍵數據】「且走 long pulse（≥2ms）」已標待查證。同句沒有頁碼、URL、示意或經驗推論，屬 HPD 時序門檻。

待查證：
- PHY_REPEATER_CNT 的 0x08／0x04／0x02 顆數與同文 8-ilog2 公式不一致
- LANE0_1 狀態位元組的 0x77 被寫成四 lane
- 0x2216 的 400µs 至 64ms 查表與 (val+1)×unit 不一致
- long pulse 下限寫成 ≥2ms，同句無出處

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：DP 2.1 128b/132b 連結訓練階段與逐跳輪詢

### 2026-11-25-edid-displayid-block-map-corruption-detection-reconstruction.md

修改量級：中。

修改要點：
- 刷新率改為更新率
- 這本身分證改為這張身分證，與與改為與
- 不计入改為不計入
- checksum 的 byte 3 與 4+n 兩說標前後不一致
- 三重驗證括號四項標前後不一致，未改數字

P1：
- 【技術錯誤】「byte 3 = checksum」已標待查證。表內 byte 3 與 4+n 都標成 checksum；程式把 checksum 放在 4+size，且從 byte 1 起算。參考資料 3、4、5 的位置與加總範圍也不一致。
- 【技術錯誤】「加入三重驗證（Block 0 checksum + extension count + Block Map tag」已標待查證。稱三重，括號卻列到所有 extension checksum，共四項；前文程式只有三個檢查函式，流程圖另有 extension checksum。未改「三」。

待查證：
- DisplayID checksum 同時寫在 byte 3 與 4+n，參考資料 3、4、5 的加總範圍也不一致
- 案例把四項檢查稱為三重驗證，與前文三個函式及流程圖不一致

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid：EDID Block Map 結構
- mermaid：EDID corruption 偵測與自動重建流程

### 2026-11-25-supplier-errata-tracking-pcn-workaround-matrix.md

修改量級：中。

修改要點：
- 監視器改為顯示器
- 位元組序敘述與程式標前後不一致，位移未改
- 回傳碼正確，不等於內容正確

P1：
- 【技術錯誤】「manufacturer ID 是 big-endian，product code 是 little-endian」已標待查證。同段程式把 byte 8 當低位元組、byte 10 當高位元組，組合順序與這句相反。位移數字未改。

待查證：
- manufacturer ID／product code 的位元組序與 panel_select_table 的移位方向相反

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid：供應商 errata 從 PCN 到產線的資料流
- mermaid：errata 條目的狀態流轉

### 2026-11-25-vesa-dmt-cvt20-timing-calculation.md

修改量級：中。

修改要點：
- 同一張 host 改為同一台 host
- CVT 2.0 常數註解標待查證，版本號未改

P1：
- 【規格引用錯誤】「CVT 2.0 常數，取自 kernel drm_cvt_mode()」已標待查證。kernel 註解把演算法溯到 2003 年 CVT 試算表，RB 的 H_BLANK 為 160，並未標成 CVT 2.0。版本號未改。

待查證：
- 註解把 drm_cvt_mode 的常數標成 CVT 2.0，與該函式註解所溯的 CVT 來源不一致

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid：mode detect 到 timing 提交的決策流程
- mermaid：CVT 兩條 blanking 路徑分流

### 2026-11-26-3d-lut-real-time-recalculation-run-time-verification.md

修改量級：大。

修改要點：
- 刷新率改為更新率
- vblank 公式標待查證，算式未改
- 16.67 ms／20.83 ms 與案例 1.2 ms／2.1 ms 標前後不一致
- 60 Hz 要求 vblank 大於 20 ms 標前後不一致
- 17³ 換算 57 KB 標前後不一致

P1：
- 【技術錯誤】「vblank_us = (V_total - V_active) × (1 / refresh_rate) × 1_000_000」已標待查證。式子少除 V_total，單位不是 vblank 時間。公式未改。
- 【技術錯誤】「60 Hz 約 16.67 ms、48 Hz 約 20.83 ms」已標待查證。這兩個數是幀週期，同篇案例又把 60 Hz 的 vblank 理論值寫成 1.2 ms。數字未改。
- 【技術錯誤】「須證實 vblank > 20 ms（以 60 Hz 為例）」已標待查證。同文 60 Hz 幀週期約 16.67 ms，vblank 不可能大於 20 ms。避坑表同一說法已一併標註。
- 【技術錯誤】「4,913 entries × 3 ch × 2 bytes ≈ 57 KB」已標待查證。括號內三數相乘並不是 57 KB。數字未改。

待查證：
- vblank 公式未除以 V_total
- 前置把 60 Hz vblank 寫成約 16.67 ms，案例理論值卻是 1.2 ms
- 以 60 Hz 為例要求 vblank 大於 20 ms，與同文時長矛盾
- 17³ 的 4913×3×2 與約 57 KB 不一致

### 2026-11-26-hpd-glitch-filter-adaptive-debounce.md

修改量級：大。

修改要點：
- 噪聲極佳改為高噪聲
- 真實血淚案例、新人避坑指南、思考題由 ### 升為 ##，標題改成規定用字，正文未改寫
- 依 level 常見對照補必填，非作者原值
- 1500 的 1.5ms 註解標單位不一致，數字未改；5ms 與 5000 標前後不一致
- 信號改訊號、總線改匯流排、監控器改顯示器、中斷處理程序改程式、寄存器改暫存器、VCP 代碼改 VCP 碼
- 読取、去抓、訓練狀機、晶體管廠等錯字
- 四則參考資料標出處與連結不一致，URL 未改
- 補上未閉合的 details，並補上摘要括號

P1：
- 【技術錯誤】「噪聲極佳」已改正文字。全文在講 EMI 高的連接環境，極佳把意思說反，改為高噪聲。標題與案例標題都改了。
- 【技術錯誤】「預設去抖期間：1.5ms，符合 HDMI 1.4b chap 8.5 建議」已標待查證。常數是 1500，巨集名為 _MS，註解卻寫 1.5ms。數字未改。正文上限 5ms 對 HPD_DEBOUNCE_MAX_MS 5000 亦已標前後不一致。
- 【規格引用錯誤】「VESA DisplayPort Standard Version 1.4a, Chapter 3.3」已標待查證。[^1] 連結是 AMD PG299。[^3] 指向 drm_helper.c，函式在 drm_probe_helper.c。[^4] 標題寫 AMD firmware，連結是 lkml 的 dw_hdmi。[^5] 標題寫 CTA-861-G，連結是 EDID 部落格。URL 未改。
- 【規格引用錯誤】「VCP 0x37 讀取 HPD 狀態 - 已查證自 ddcutil 文件」已標待查證。0x37 在 DDC/CI 是 I2C 位址，不是讀 HPD 的 VCP 碼。位址未改。
- 【技術錯誤】「if (!hpd_level && /* 檢測到下降沿 */)」僅記錄未改。此分支包在 if (hpd_level) 裡，條件恆假。不改演算法。

待查證：
- HPD_DEBOUNCE_DEFAULT_MS 為 1500，註解寫 1.5ms
- 正文上限 5ms 與 HPD_DEBOUNCE_MAX_MS 5000 不一致
- 參考資料 [^1] 的 URL 是 AMD PG299，不是 VESA DP 1.4a
- [^3] 的 URL 檔案是 drm_helper.c，函式實際在 drm_probe_helper.c
- [^4] 標題寫 AMD GPU firmware，URL 是 lkml 的 dw_hdmi
- [^5] 標題寫 CTA-861-G，URL 是 Granite River Labs 的 EDID 文章
- 註解稱 VCP 0x37 讀 HPD 已由 ddcutil 查證

### 2026-11-26-miniled-zone-duty-temperature-compensation.md

修改量級：中。

修改要點：
- 依 level 常見對照補必填，非作者原值
- 真實血淚案例標題去掉括號，正文已有情境模擬
- 監控器改顯示器、芯片改晶片、全局改全域、与改與、註冊（暫存器義）改暫存器
- 標籤地區溫度改區域溫度
- 玩續、abruptly dim、硬切-off 改通順
- DPCD 0x35／0x37 與 DLPC230 註解標前後不一致，位址未改

P1：
- 【技術錯誤】「透過 DPCD 0x35/0x37 統一提交」已標待查證。同文程式註解把 0x35／0x37 寫成 DLPC230/Q1 暫存器，不是 DPCD。位址未改。

待查證：
- 正文把 0x35／0x37 稱為 DPCD，程式註解卻寫 DLPC230/Q1

### 2026-11-26-python-automation-white-balance-recovery.md

修改量級：大。

修改要點：
- 總線改匯流排、數據改資料、疊代改迭代，含程式註解
- 問答的 Q／A 冒號改全形
- 內文重複的 ddcutil 與 CA-410 URL 刪除，參考資料保留
- mermaid 圖註移入程式區塊
- 0x6C/0x6E/0x70 的 16-bit 主張句末加待查證
- 800ms 對 5 frame，與 16.7ms/frame、30 frame 兩側加前後不一致
- CA-410 ±0.002、實測時序、VCP 0x00、0xDF/0xE0、settle 200ms 加待查證

P1：
- 【規格引用錯誤】「0x6C/0x6E/0x70 為對應的 16-bit 高精度版本（視 Scaler 支援）」已標待查證。把這三個 VCP 寫成 16-bit RGB Gain，同句沒有頁碼或 URL；常見問題再述一次。未改位址。
- 【技術錯誤】「800ms (≥5 個 Frame @ 60Hz)」已標待查證。同篇寫 60Hz 約 16.7ms/Frame，以及 500ms 約 30 個 Frame。800ms 對 5 frame 與這兩處打架。未改數字。
- 【編造或無法查證的關鍵數據】「CA-410 重複性 ±0.002 (xy)」已標待查證。儀器重複性門檻寫成事實，同句沒有頁碼或 URL。
- 【編造或無法查證的關鍵數據】「實測數據顯示：Scaler PLL 鎖定約 100–200ms」已標待查證。關鍵時序以實測數據陳述，沒有出處。同句的 300–500ms 一并標了。
- 【規格引用錯誤】「VCP 0x00 (Capabilities String)」已標待查證。把 VCP 0x00 定義成 Capabilities String，同句沒有出處。未改位址。
- 【規格引用錯誤】「如 0xDF/0xE0 廠商擴展碼」已標待查證。位址意義沒有出處。已開啟的 ddcutil MCCS 頁把 DF 寫成 VCP Version，不是廠商擴展碼。未改位址。
- 【編造或無法查證的關鍵數據】「Scaler 內部 double-buffer commit 至下一 VBLANK」已標待查證。寫後 settle ≥200ms 放在時序表當依據，沒有頁碼、URL 或示意。未改數字。

待查證：
- 0x6C/0x6E/0x70 是否為 16-bit RGB Gain，正文與常見問題都沒有頁碼。
- 800ms 被寫成 ≥5 個 60Hz frame，同篇又寫 16.7ms/frame 與 500ms 約 30 frame。
- CA-410 重複性 ±0.002 沒有頁碼。
- Scaler PLL 100–200ms 與色彩管線 300–500ms 的實測沒有出處。
- VCP 0x00 是否為 Capabilities String。
- 0xDF/0xE0 是否為廠商擴展碼；已開啟的 ddcutil 頁把 DF 寫成 VCP Version。
- 寫後 settle ≥200ms 沒有規格出處。

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：產線白平衡校正站自動化架構

### 2026-11-26-python-ddcci-white-balance-calibration.md

修改量級：大。

修改要點：
- 常見問題整節移到思考題與參考資料之間，該節不改寫
- 總線改匯流排、數據改資料、鏈結改連結，含程式註解與該節禁用詞
- 复位改復位、幹擾改干擾、疊代改迭代
- VCP 0x62 當 Gain 的句子與程式行加待查證

P1：
- 【技術錯誤】「if not self.send_ddc_set_vcp(0x62, target_gain_r):」已標待查證。白平衡寫入用 0x62，前文又稱 VCP 碼遵循 MCCS，同句沒有出處。禁止改十六進位，只在該句與該行加待查證。常見問題整節只搬移，未改寫。

待查證：
- 程式把 VCP 0x62 當成白平衡 Gain 寫入，並稱遵循 MCCS，沒有出處。

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：白平衡自動化閉迴圈架構

### 2026-11-26-thC-ddcci-mccs-vcp-multi-instrument-test-framework.md

修改量級：大。

修改要點：
- 總線改匯流排、數據改資料、疊代改迭代，含程式註解
- 問答的 Q／A 冒號改全形
- 內文重複的 ddcutil 與 CA-410 URL 刪除，參考資料保留
- mermaid 圖註移入程式區塊
- 0x6C/0x6E/0x70 的 16-bit 主張句末加待查證
- 800ms 對 5 frame，與 16.7ms/frame、30 frame 兩側加前後不一致
- CA-410 ±0.002、實測時序、VCP 0x00、0xDF/0xE0、settle 200ms 加待查證

P1：
- 【規格引用錯誤】「0x6C/0x6E/0x70 為對應的 16-bit 高精度版本（視 Scaler 支援）」已標待查證。把這三個 VCP 寫成 16-bit RGB Gain，同句沒有頁碼或 URL；常見問題再述一次。未改位址。
- 【技術錯誤】「800ms (≥5 個 Frame @ 60Hz)」已標待查證。同篇寫 60Hz 約 16.7ms/Frame，以及 500ms 約 30 個 Frame。800ms 對 5 frame 與這兩處打架。未改數字。
- 【編造或無法查證的關鍵數據】「CA-410 重複性 ±0.002 (xy)」已標待查證。儀器重複性門檻寫成事實，同句沒有頁碼或 URL。
- 【編造或無法查證的關鍵數據】「實測數據顯示：Scaler PLL 鎖定約 100–200ms」已標待查證。關鍵時序以實測數據陳述，沒有出處。同句的 300–500ms 一并標了。
- 【規格引用錯誤】「VCP 0x00 (Capabilities String)」已標待查證。把 VCP 0x00 定義成 Capabilities String，同句沒有出處。未改位址。
- 【規格引用錯誤】「如 0xDF/0xE0 廠商擴展碼」已標待查證。位址意義沒有出處。已開啟的 ddcutil MCCS 頁把 DF 寫成 VCP Version，不是廠商擴展碼。未改位址。
- 【編造或無法查證的關鍵數據】「Scaler 內部 double-buffer commit 至下一 VBLANK」已標待查證。寫後 settle ≥200ms 放在時序表當依據，沒有頁碼、URL 或示意。未改數字。

待查證：
- 0x6C/0x6E/0x70 是否為 16-bit RGB Gain，正文與常見問題都沒有頁碼。
- 800ms 被寫成 ≥5 個 60Hz frame，同篇又寫 16.7ms/frame 與 500ms 約 30 frame。
- CA-410 重複性 ±0.002 沒有頁碼。
- Scaler PLL 100–200ms 與色彩管線 300–500ms 的實測沒有出處。
- VCP 0x00 是否為 Capabilities String。
- 0xDF/0xE0 是否為廠商擴展碼；已開啟的 ddcutil 頁把 DF 寫成 VCP Version。
- 寫後 settle ≥200ms 沒有規格出處。

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：產線白平衡校正站自動化架構

### 2026-11-27-cross-protocol-edid-cache-invalidation.md

修改量級：中。

修改要點：
- HDR 選項灰階改為灰掉，與篇首用詞一致
- 問答標題冒號改全形
- 4K144 載入與 4K60 回傳、現象與根因兩側加前後不一致
- Linux 100ms 門檻與參考資料 [^7] 兩側加前後不一致

P1：
- 【技術錯誤】「回傳舊 EDID (4K60Hz)」已標待查證。時序圖先載入 4K144Hz EDID，後又寫回傳舊 EDID 為 4K60；案例根因又說快取含 4K144Hz DTD，現象卻是最高 4K60。未改數字。
- 【技術錯誤】「Linux `drm_dp_hpd_pulse` 處理邏輯直接忽略此脈衝」已標待查證。正文把 Linux 忽略短脈衝的門檻寫成 100ms，參考資料 [^7] 與思考題又把該逾時列為待查證。未改數字。

待查證：
- 快取 EDID 同時被寫成含 4K144Hz，以及回傳或只顯示 4K60。
- Linux HPD／EDID 逾時在正文按 100ms，參考資料與思考題標待查證。

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：跨協定 Type-C Alt Mode 切換時序與 EDID 快取失效點
- mermaid stateDiagram-v2：跨協定 EDID 快取失效與 HPD 重構狀態機

### 2026-11-27-logic-analyzer-i2c-cec-uart-decoding.md

修改量級：中。

修改要點：
- VCP 全名由 Video Parameter Control 改為 Virtual Control Panel
- 接續 Start 的敘述與 I2C_M_NOSTART 省略 Start 的敘述、程式註解兩側加前後不一致

P1：
- 【技術錯誤】「VCP（Video Parameter Control）」已改正文字。已開啟 ddcutil MCCS 頁，VCP 全名是 Virtual Control Panel。
- 【技術錯誤】「`I2C_M_NOSTART`（0x4000）標註第二段省略 Start」已標待查證。同篇寫 combined transaction 要改送接續 Start（Sr），程式卻用 I2C_M_NOSTART 省略第二段 Start。已對照 kernel I2C protocol，兩者不是同一種交易。未改旗標值。

待查證：
- DDC/CI 讀取被寫成 combined transaction 的接續 Start，程式第二段卻用 I2C_M_NOSTART 省略 Start。

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart：量測端從波形到協定語句的四個關卡
- mermaid sequenceDiagram：DDC/CI 讀 VCP 的 combined transaction

### 2026-11-27-osd-sram-overflow-dynamic-buffer-reconfiguration.md

修改量級：中。

修改要點：
- 把 VCP 0x02 說成輸入源的句子句末加待查證
- 參考資料 [^2] 句末加待查證
- 未改十六進位位址，也未改 URL

P1：
- 【規格引用錯誤】「VCP 0x02（輸入源）已查證自 ddcutil 與 MCCS 公開定義」已標待查證。已開啟 https://www.ddcutil.com/mccs_background/ ，該頁把 02 寫成 Restore Factory Defaults，且為 write-only，不是輸入源。另一連結 /ddcutil/ 回 404。未改位址、未改 URL。

待查證：
- VCP 0x02 被寫成輸入源；已開啟的 ddcutil MCCS 頁把 02 寫成 Restore Factory Defaults（write-only）。
- 參考資料裡的 https://www.ddcutil.com/ddcutil/ 開啟為 404，URL 未改。

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：OSD SRAM block 分配與快速回退流程

### 2026-11-27-production-line-white-balance-digital-twin-python-simulation-ci.md

修改量級：中。

修改要點：
- VCP 全名由 Video Control Command 改為 Virtual Control Panel
- 彩度計改為色度計

P1：
- 【技術錯誤】「VCP（Video Control Command）」已改正文字。已開啟 ddcutil MCCS 頁，VCP 全名是 Virtual Control Panel。

待查證：
- 無

圖：
- 仍有 live mermaid 3 個區塊，未轉 SVG、未刪
- mermaid flowchart：白平衡校正站數位孿生架構
- mermaid sequenceDiagram：setvcp 寫入與 getvcp 回讀驗證握手
- mermaid stateDiagram-v2：故障注入與重試恢復狀態

### 2026-11-28-dp21-lttpr-discovery-sequence-aux-defer-nontransparent-uhbr.md

修改量級：中。

修改要點：
- 表 2、解說、lttpr_count_decode 與避坑清單第 2 點標前後敘述不一致
- 未改 one-hot 數值、DPCD 位址與模式值

P1：
- 【技術錯誤】「把 `0x08` 直讀成「8 顆」會在 1 顆與 2 顆時就判斷顛倒」已標待查證。表 2 把 0x08 解成 1 顆、0x04 解成 2 顆、0x02 解成 4 顆，但同篇 lttpr_count_decode 在單一 bit 時回傳 8-ilog。未改任何暫存器值，表、程式與避坑清單都標前後敘述不一致。

待查證：
- 表 2 的 0x08→1、0x04→2、0x02→4、0x01→8 與程式 8-ilog 解碼結果不一致

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：LTTPR 探索三階段的 AUX 交易順序
- mermaid stateDiagram-v2：LTTPR 模式切換與拔線寬限狀態機

### 2026-11-28-dpms-standby-power-energystar-erp.md

修改量級：小。

修改要點：
- 輸出原文，未改字

P1：
- 無

待查證：
- 無

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：DPMS 四階電源狀態機與觸發事件

### 2026-11-28-jtag-swd-debug-arm-platform.md

修改量級：小。

修改要點：
- 「選對transport」補上空格
- 圖 1、表 1 的 8、9 章出處由 [^1][^2] 改為 [^1][^3]

P1：
- 【規格引用錯誤】「OpenOCD User's Guide 8、9 章[^1][^2]」已改正文字。註腳 [^2] 的定義是 User's Guide 第 8 章，第 9 章在 [^3]。圖 1 與表 1 改為 [^1][^3]。

待查證：
- 無

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart：JTAG/SWD 連線鏈與三個常見卡點
- mermaid sequenceDiagram：reset halt 的 SRST／TRST 順序

### 2026-11-28-ml-white-balance-initial-gain-convergence-prediction.md

修改量級：中。

修改要點：
- 「VCP 寫入先進 shadow register」改為「VCP 寫入先進入 shadow register」
- setvcp 示意圖僅記錄，未改指令

P1：
- 【技術錯誤】「setvcp 0x16 0x18 0x1A」僅記錄未改。ddcutil 的 setvcp 一次是一個 VCP 碼加一個值。示意圖把 0x16、0x18、0x1A 寫在同一列，可能被讀成把 0x18 當成 0x16 的設定值。屬自製時序圖，未改寫、未加數值。

待查證：
- 無

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart：ML 初始 gain 預測與閉環護欄
- mermaid sequenceDiagram：DDC/CI 寫入到量測的時序

### 2026-11-28-oscilloscope-power-sequence-hpd-pwm.md

修改量級：大。

修改要點：
- 要么改要麼，帶寬改頻寬
- 兩段 mermaid 註解移入程式區塊
- HPD glitch、PWM 1 kHz 與 3000 Hz、1.5V 註解標待查證，數字未改
- 180 Hz 那句改成低於 3000 Hz 門檻、落入可感閃爍範圍
- 閃爍融合頻率 60~90 Hz 標待查證

P1：
- 【技術錯誤】「HPD 高電平持續時間過短（< 2 ms），被 Source 判定為 glitch 而忽略」已標待查證。同表寫 IRQ glitch 門檻是 0.25 ms、超過 2.0 ms 才是熱插拔。未改 2 ms 與 0.25 ms。
- 【技術錯誤】「低亮度（< 30%）額外檢查頻率 > 3000 Hz」已標待查證。程式目標頻率是 1000 Hz，案例卻寫 1 kHz 通過 TÜV，常見問題又把 1 kHz 當成理論上不可見。未改 1000 與 3000。
- 【技術錯誤】「rising edge @ 1.5V（3.3V rail 50%）」已標待查證。3.3V 的 50% 不是 1.5V；同篇量測閾值另用 1.65V 並註明是 50%。未改 1.5 與 1.65。
- 【無法查證的關鍵數據】「人眼閃爍融合頻率約 60~90 Hz」已標待查證。這句把融合頻率寫成事實，同一句沒有頁碼、URL 或既有待查證。
- 【技術錯誤】「get_tick_ms() - hpd_assert_time_ms >= PANEL_T_AVDD_TO_HPD_MS」僅記錄未改。hpd_assert_time_ms 要等 assert 之後才賦值，EDID_LOADED 用它計 T3 時起點仍是 0。示意狀態機未改邏輯。

待查證：
- HPD 高電平短於 2 ms 被寫成 glitch，與同表 0.25 ms glitch 門檻、2.0 ms 熱插拔門檻不一致
- PWM 設計目標 1 kHz、低亮度須大於 3000 Hz、以及 1 kHz 通過 TÜV 前後不一致
- 觸發準位 1.5V 被註為 3.3V 的 50%，與後文 1.65V 的 50% 註解不一致
- 人眼閃爍融合頻率約 60~90 Hz 沒有出處

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：DP HPD 狀態機
- mermaid sequenceDiagram：HDMI HPD 低脈衝時序

### 2026-11-28-usb-pd-protocol-analyzer-ellisys-totalphase-lecroy.md

修改量級：中。

修改要點：
- 總線供電改匯流排供電，固件版本改韌體版本，插桩改插樁
- 價格帶、採購時程與免維護費標待查證，金額未改
- Request (0x05) 標待查證，未改編號

P1：
- 【無法查證的關鍵數據】「Ellisys ~$15k-25k 現貨較易取得；LeCroy Voyager ~$80k-150k」已標待查證。價格帶沒有對應到參考資料的文件。未改金額。
- 【無法查證的關鍵數據】「袖珍、總線供電、免維護費」已標待查證。免維護費沒有出處。總線已改匯流排。
- 【無法查證的關鍵數據】「Message Type == Request (0x05)」已標待查證。把 Request 的 Message Type 寫成 0x05，該列沒有頁碼或 URL。未改 0x05。

待查證：
- Ellisys、Total Phase、LeCroy 的價格帶沒有出處
- Ellisys Type-C Tracker 免維護費沒有出處
- PD Request 的 Message Type 寫成 0x05，沒有頁碼或 URL

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：DP Alt Mode 進入流程與多協定時序

### 2026-11-29-dp21-link-training-fallback-policy-link-rate-before-lane-count.md

修改量級：大。

修改要點：
- 鏈路特性改連結特性，AUX 總線改 AUX 匯流排
- 0x00101／0x00102 與 0x00002／0x00003 兩側都標前後敘述不一致
- HBR3 的 0x01 與 0x06 都標前後敘述不一致
- UHBR10 x4 先於 UHBR20 x2 的表與常見問題都標前後敘述不一致
- 0x00108 的 TPS 對照標待查證，數值未改

P1：
- 【技術錯誤】「DPCD `0x00002` (MAX_LINK_RATE) 與 `0x00003` (MAX_LANE_COUNT)」已標待查證。程式與時序圖把 MAX_LINK_RATE／MAX_LANE_COUNT 寫在 0x00101／0x00102，避坑指南寫在 0x00002／0x00003。未改位址。
- 【技術錯誤】「最大支援 HBR3（0x06）」已標待查證。列舉 DP_HBR3 的值是 0x01，常見問題寫 HBR3 為 0x06。未改兩個值。
- 【技術錯誤】「UHBR10 x4 排在 UHBR20 x2 之前」已標待查證。常見問題把這個順序當成排序錯誤的例子，降級表本身就是 UHBR10 x4 在 UHBR20 x2 前面。未改順序。
- 【無法查證的關鍵數據】「TPS1=1, TPS2=2, TPS2_CDS=3」已標待查證。0x00108 的 TRAINING_PATTERN_SET 對照寫成事實，同一句沒有頁碼或 URL。未改對照值。

待查證：
- MAX_LINK_RATE／MAX_LANE_COUNT 同時寫成 0x00101／0x00102 與 0x00002／0x00003
- HBR3 編碼同時是列舉 0x01 與正文 0x06
- 降級表把 UHBR10 x4 排在 UHBR20 x2 之前，常見問題把這個順序當成錯誤範例
- 0x00108 的 TPS1=1、TPS2=2、TPS2_CDS=3 沒有出處

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：降級後更新 DPCD 並送 HPD short pulse

### 2026-11-29-hdmi-21b-scdc-read-write-error-scrambler-tmds-bit-clock-ratio.md

修改量級：中。

修改要點：
- Update_0 說明改成通順中文
- character rate 門檻句末加待查證
- 0x50 區間兩種說法都標前後敘述不一致

P1：
- 【無法查證的關鍵數據】「要注意這是 character rate 門檻」已標待查證。把 340 MHz 說成 character rate 門檻，同一句沒有頁碼、URL 或示意
- 【規格引用錯誤】「UltraSemi 寫 0x50–0x57，HDMI 2.0 規格 Table 10-15 列 0x50–0x53」已標待查證。同一段兩個位址範圍互相打架，不改數字，兩處標前後敘述不一致

待查證：
- 340 MHz 是否即 character rate 門檻，以及 deep color 換算
- CED／RS 計數器範圍是 0x50–0x57 或 0x50–0x53
- 表 1 除 0x20／0x21 外各 offset 的範例值
- 各家來源端 SCDC NACK 重試次數沒有公開統一值
- HDMI 2.1b 對 FRL 與 TMDS 切換的 SCDC 時序

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：來源端與接收端 SCDC 讀寫握手

### 2026-11-29-mccs-ddcci-capabilities-vcp-implementation.md

修改量級：中。

修改要點：
- VCP／特徵編號的「代碼」改為「碼」
- 補上能力字串對照表的 Markdown 分隔列
- getvcp 範例註解標上長度判斷與輸出不一致

P1：
- 【技術錯誤】「if len(parts) == 4 and parts[2] == "C":」已標待查證。註解範例是 VCP 10 C 50 100，程式卻判斷長度為 4 又讀取下一欄；不改數字，只標矛盾

待查證：
- getvcp --terse 範例欄位數與 len 判斷不一致
- MCCS 規格章節與頁碼（作者已標，VESA 會員文件）
- setvcp settle 40–200ms 的規格出處
- 表內 VCP 0xDF 版本查詢的範例值

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：DDC/CI capabilities 與 getvcp／setvcp

### 2026-11-29-risk-register-ecr-ecn-ccb-change-control.md

修改量級：中。

修改要點：
- 「業實務」補成「產業實務」
- 「其實同一根」改成「其實同一根源」

P1：
- 無

待查證：
- ISO 9001:2015／ISO 13485:2016／EIA-649C 原文條款未引用
- ECR、ECO、ECN 在各組織的精確對應

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid flowchart：ECR 變更控制流程與異常路徑
- mermaid stateDiagram：ECR 核准狀態機

### 2026-11-29-thC-multi-station-parallel-calibration-resource-scheduling.md

修改量級：中。

修改要點：
- 總線改為匯流排，含標題與程式註解
- OS process 的「程序」改為「行程」
- 彩度計改為色度計
- Python 示意位址註解改成合法的 # 註解
- VCP 表標題加常數與單位不一致
- 案例裡多出來的站 D 改為另一站

P1：
- 【技術錯誤】「CA-410 彩度計（colorimeter，量測色度 xyY 與色溫的儀器）」已改正文字。彩度是 chroma，與括號內 colorimeter、量測色度不符，改為色度計
- 【技術錯誤】「SCALER_DDC_CI_CTRL_REG = 0x1F40   /* 示意地址，非實際晶片規格 */」已改正文字。Python 範例使用 C 區塊註解會直接語法錯誤，改為 # 註解並保留示意地址聲明
- 【技術錯誤】「／ 0x10 ／ 1 ／ Luminance ／ 亮度控制 ／ 0x00–0xFF ／」已標待查證。長度欄單位寫位元，範例值卻是整個位元組範圍，不改數字

待查證：
- VCP 表長度欄寫位元，範例卻是 0x00–0xFF
- VCP 0x62／0x64／0x66 是否為 RGB gain
- MCCS 白平衡碼 16h／18h／1Ah 的章節
- CA-410 與 Chroma 2238 的 SCPI 指令集

### 2026-11-30-dp21-aux-defer-nack-retry-budget-lttr-edid-read.md

修改量級：中。

修改要點：
- 總線改為匯流排，含標題與 mermaid 標籤
- 0xA0／0xA4 那句末加待查證

P1：
- 【無法查證的關鍵數據】「0xA4 常用來放 DisplayID 2.x，跟 EDID 並存」已標待查證。位址意義寫成事實，同一句沒有頁碼、URL 或示意

待查證：
- 0xA0 與 0xA4 是否分別為 EDID、DisplayID 位址
- arbitration quantum 5 ms 與 DEFER 退避時間
- LTTPR discovery 精確時序
- drm_dp_lttpr_count() 行號隨版本變動

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：AUX 讀取的三種 reply
- mermaid stateDiagram：AUX 事務仲裁狀態機

### 2026-11-30-lcd-oled-mini-led-fw-architecture-diff.md

修改量級：中。

修改要點：
- 刷新率改為更新率
- SPI 總線改為匯流排
- 未用代碼改為未用程式碼
- 三處無出處門檻加待查證
- mermaid 圖註移入程式區塊

P1：
- 【無法查證的關鍵數據】「高頻 PWM（>3000 Hz）過 TÜV Flicker Free」已標待查證。GtG 1–10 ms 與 3000 Hz 門檻寫成事實，同一句沒有頁碼或 URL
- 【無法查證的關鍵數據】「超過 85°C 觸發 Thermal Throttling，分區 duty 漸進降低 1–2%/°C」已標待查證。溫度與降載斜率是門檻，同一句沒有出處
- 【無法查證的關鍵數據】「必須 < Vblank 寬度的 70%」已標待查證。Vblank 預算比例寫成必須遵守的門檻，同一句沒有出處

待查證：
- GtG 1–10 ms 與 TÜV Flicker Free 的 PWM >3000 Hz
- 超過 85°C 後分區 duty 降 1–2%/°C
- Vblank handler 必須小於 Vblank 寬度的 70%

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：Vblank 內三種面板處理流程

### 2026-11-30-lcd-oled-mini-led-fw-architecture.md

修改量級：中。

修改要點：
- Gray-to-Graph 改為 Gray-to-Gray
- 表格 API/I2C 改為 SPI/I2C
- I2C 總線改為匯流排，PWM 數據改為資料
- 常見問題兩個 ### ### 收成 ###
- FAQ 的 3000 Hz 句末加待查證

P1：
- 【技術錯誤】「灰階反應時間（GtG，Gray-to-Graph）」已改正文字。GtG 是 Gray-to-Gray，原文英文寫成 Graph，中文灰階反應時間保留
- 【技術錯誤】「API/I2C DMA 雙緩衝區更新」已改正文字。同篇 Mini-LED 更新路徑都是 SPI 或 I2C，表格寫成 API 會指錯介面
- 【無法查證的關鍵數據】「高頻 PWM（> 3000 Hz）」已標待查證。FAQ 把 >3000 Hz 寫成 Flicker Free 做法，該句沒有頁碼或 URL

待查證：
- FAQ 所寫高頻 PWM 大於 3000 Hz 的認證門檻

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid graph：多面板韌體控制架構與資料流

### 2026-11-30-tcon-panel-interface-edp-bringup-timing.md

修改量級：小。

修改要點：
- 「沒被接收端回應」改為「沒有得到接收端回應」

P1：
- 無

待查證：
- 示意程式的 DEFER 重試間隔，原文已標待查證
- video 穩定後的等待時間，原文寫明要查面板 datasheet
- TI sdaa295 頁碼，原文已標待查證
- VESA Taipei Workshop 簡報頁碼，原文要求對照原檔

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：eDP panel bring-up 時序鏈

### 2026-11-30-thC-ca410-multi-probe-sync-consistency-verification.md

修改量級：中。

修改要點：
- 總線改為匯流排，共 14 處
- 共享資源那句補「在」，讓「不互相搶」有主詞位置
- VCP 0x62/64/66 當 RGB gain 的正文、流程圖、案例，以及 FAQ 的相反說法，都標前後不一致
- 參考資料 DDC/CI 與 MCCS 混寫處加註
- Python 說明字串結尾由 */ 改為三引號；程式裡原有的示意地址註解保留

P1：
- 【技術錯誤】「寫入 VCP 0x62/0x64/0x66 調 RGB gain」已標待查證。正文、流程圖與案例把 0x62/64/66 寫成 RGB gain；FAQ 寫 MCCS 2.2a 為 speaker volume，並另列 16h/18h/1Ah。未改碼值。FAQ 用的 [^11] 標題仍寫 VCP 0x62 白平衡。
- 【規格引用錯誤】「DDC/CI 1.1 規格（40ms 等待、重試、null message 時序）：VESA MCCS 規格」已標待查證。DDC/CI 與 MCCS 不是同一份規格，這條把 DDC/CI 時序直接接到 MCCS。

待查證：
- VCP 0x62/64/66 是 RGB gain 還是 speaker volume，與 16h/18h/1Ah、6Ch/6Eh/70h 的對應
- 簡化 DeltaE 與閾值 2.0，原文已標待查證
- CA-410 與 Chroma 2238 的 SCPI 指令，原文已標待查證
- 參考資料把 DDC/CI 1.1 的等待時序寫成 VESA MCCS

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：單站白平衡校正流程

### 2026-12-01-ddci-bus-arbitration-multi-dut-deadlock-recovery.md

修改量級：小。

修改要點：
- 總線改為匯流排，共 3 處
- 監視器改為顯示器
- 統計數據改為統計資料

P1：
- 無

待查證：
- DDC/CI 通道持有時間，原文已標待查證
- ddcutil 重試等待需依 --maxtries 與 --sleep-multiplier 計算，原文已標待查證
- PCA9548A 位址 0x70 與控制暫存器 0x00，原文標為示意並待查證
- Clock stretching 45 ms，原文標為示意值，需依實機標定

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid graph TD：多 DUT 並行測試資源爭用架構
- mermaid sequenceDiagram：DDC/CI 匯流排仲裁與 MUX 切換流程

### 2026-12-01-thA-dp-21-ltpr-uhbr-link-training-recovery-state-machine.md

修改量級：大。

修改要點：
- 開銳改為開銷，比較句改成「8b/10b 的 20% 預留幅大得多」
- 總線改為匯流排，共 4 處
- 「真實血淚案例（情境模擬）」改為「真實血淚案例」；正文原有情境模擬
- 「DP 2.1 with UHBR」補「下」
- LTTPR 定義、DPCD 位址意義、重試次數標待查證
- debounce 的 10–20 ms 與案例 12 ms 兩邊標前後不一致
- 參考資料 DSC 連結標出處不一致
- 去掉「失敗， sink」的多餘空白

P1：
- 【技術錯誤】「LTTPR（Linear Time-Phase Equalizer，線性時間-相位均衡器）」已標待查證。全名與「DP 2.1 專屬、補償纜線相位」寫成事實，同一句沒有頁碼或 URL。未改英文全名。
- 【技術錯誤】「DPCD 0x00000h（sink capability count）」已標待查證。正文、程式註解、避坑與思考題都把 0x00000h 寫成 sink count、0x0100h 寫成 sink capability。未改位址。
- 【技術錯誤】「HPD debounce 時間過短（12 ms、雜訊誤觸發）」已標待查證。案例把 12 ms 寫成過短，技術核心與避坑卻建議 10–20 ms，程式預設也是 12 ms。未改數字。
- 【規格引用錯誤】「vesa-display-compression-codecs/dsc/（DSC 頁面」已標待查證。條目說明是 DisplayPort 規格摘要（含 LTTPR、AUX），URL 是 DSC 頁面。未改 URL。
- 【無法查證的關鍵數據】「重試預算從業界慣例的 3 次提升至 8 次以上」已標待查證。8 次與 500 us 在正文寫成應遵守的門檻。程式註解原已寫示意、待查證。未改數字。
- 【規格引用錯誤】「VESA MCCS 1.1，ddcutil 文件」已標待查證。0x37 的規格名稱寫成 MCCS 1.1。同段把 EDID 讀取寫成 I2C-over-AUX 或 DDC/CI。未改位址。

待查證：
- LTTPR 英文全名、是否為 DP 2.1 專屬，以及是否用來補償纜線相位
- DPCD 0x00000h 與 0x0100h 在發現流程裡的位址意義
- HPD debounce 建議 10–20 ms，但案例把 12 ms 寫成過短
- AUX 重試 8 次與 DEFER 後 500 us 的門檻無出處
- 參考資料第 5 項的 DisplayPort 說明與 DSC 連結不一致
- 註解中的 VESA MCCS 1.1，以及 EDID 是否經 DDC/CI 讀取

### 2026-12-02-gtg-mprt-backlight-strobing-overdrive-tuning.md

修改量級：中。

修改要點：
- 刷新率改為更新率，共 5 處
- 「60 Hz 輸下」改為「60 Hz 輸入下」
- 開啓改為開啟
- 4.16 ms 與約 4.17 ms 標前後不一致，數字未改
- TÜV 句子標註腳與主張不一致
- PWM 門檻與 VCP 0xDC 註解標待查證

P1：
- 【技術錯誤】「例如 240 Hz 下約 4.17 ms」已標待查證。同篇把 240 Hz 影格間隔寫成約 4.17 ms，又寫成 4.16 ms。未改數字。
- 【規格引用錯誤】「TÜV Flicker Free 規範（0–3000 Hz 範圍內無可見閃爍），並在低亮度區採用 Hybrid 調光[^5]」已標待查證。這句的註腳指向色彩校正內部參考，TÜV 與 PWM 的說明在另一條內部參考。未改註腳編號。
- 【無法查證的關鍵數據】「PWM 頻率必須高於 3 kHz（業界常追求 10 kHz 以上）」已標待查證。問答把 3 kHz、10 kHz 寫成認證要求，該句沒有頁碼或 URL。
- 【無法查證的關鍵數據】「DDC/CI VCP 0xDC 為 MCCS 標準定義」已標待查證。註解寫已查證，全文參考資料沒有這個 VCP 碼的出處。未改碼值，程式也沒有使用它。

待查證：
- 240 Hz 影格間隔同時寫約 4.17 ms 與 4.16 ms
- TÜV Flicker Free 那句的註腳與主張的文件不一致
- PWM 必須高於 3 kHz、常追求 10 kHz 以上
- 註解宣稱 VCP 0xDC 已查證，但參考資料未列出處

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid sequenceDiagram：GtG 與 Backlight Strobing 時序協同

### 2026-12-03-demura-panel-lut-uniformity.md

修改量級：大。

修改要點：
- 舊 Gain 公式與「四角 Gain > 1」兩邊標前後不一致
- 只壓不拉與「四角只壓暗」標前後不一致
- 1395 cd/m² 通過與門檻 1400 cd/m² 兩邊標前後不一致
- 流程圖與程式註解的 3D LUT 順序標前後不一致
- 無出處的損失百分比、插值誤差與四角亮度標待查證
- 常見問題 Q1 到 Q5 的半形冒號改為全形

P1：
- 【技術錯誤】「Gain[x,y] = L_min / L_measured[x,y]」已標待查證。公式以最暗角落為分母時，四角 Gain 為 1；下一段卻寫四角 Gain 會大於 1。未改公式。
- 【技術錯誤】「四角只壓暗不拉亮」已標待查證。案例的中心比四角亮。Gain 取 min(1, L_center/L_measured) 時，較暗四角的 Gain 會停在 1，不會被壓暗。未改公式。
- 【技術錯誤】「1395 cd/m²，通過 DisplayHDR 1400 Center Patch」已標待查證。同文把 Center Patch 門檻寫成 1400 cd/m²，又寫 1395 cd/m² 通過。未改數字。
- 【技術錯誤】「De-gamma 後、3D LUT / Gamma 前」已標待查證。程式註解把 Demura 放在 3D LUT 之前，流程圖把 Demura 放在 3D LUT 之後。
- 【無法查證的關鍵數據】「插值誤差通常 < 2%」已標待查證。同篇還有 Push/Pull 表的 -18% 與 <5%，以及四角亮度通常 > 1000 cd/m²，句子都沒有出處。未改數字。

待查證：
- 舊公式用 L_min 正規化，正文卻說四角 Gain 會大於 1
- 中心較亮時，只壓不拉的公式與「四角只壓暗」不一致
- 1395 cd/m² 被寫成通過，同文門檻為 1400 cd/m²
- 流程圖的 Demura 在 3D LUT 之後，程式註解寫在 3D LUT 之前
- Push/Pull 表的亮度損失約 -18% 與 <5% 無出處
- 9×9 插值誤差通常 < 2% 無出處
- Mini-LED 四角原始亮度通常 > 1000 cd/m² 無出處
- Local dimming 與 Demura 協同文件，原文已標待查證

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：Scaler 顯示管線與 Demura 補償位置

### 2026-12-03-gtg-mprt-strobing-overdrive-tuning.md

修改量級：大。

修改要點：
- 刷新率改為更新率，共 24 處，含程式註解與待查證節
- 低頻拖影與低頻 overdrive 過強兩邊標前後不一致
- 帶領改為帶線，共 2 處
- 代碼改為程式碼
- ClearMR 測試條件、2–3 倍、ddcutil 溫感註解標待查證
- 追蹤相機括號裡的重複用詞刪去

P1：
- 【技術錯誤】「低頻段 overdrive 過強（逆向鬼影）、高頻段不足（拖影）」已標待查證。技術核心寫低頻過強、高頻不足；情境與案例寫低頻拖影、高頻逆向鬼影，60 Hz 還寫電壓不足。未改結論。
- 【無法查證的關鍵數據】「SDR、關閉 strobing、最大刷新率、室溫、預熱後」已標待查證。正文把 ClearMR 測試條件寫成事實。文末待查證寫完整 CTS 未取得。未改條件。
- 【無法查證的關鍵數據】「0°C 時液晶轉態比 25°C 慢 2–3 倍」已標待查證。倍數寫成事實，同一句沒有出處。程式裡的每度補償原文已標示意。
- 【規格引用錯誤】「ddcutil / I2C 讀取溫感 IC，參考 Linux kernel hwmon 驅動」已標待查證。註解把 ddcutil 寫成面板溫感的查證來源。未改位址 0x4C。

待查證：
- VESA GtG 10–90% 所引文件是否為公開規格，見文末待查證第 1 項
- MPRT 論文與 VESA 採用版本是否一致，見文末待查證第 2 項
- ClearMR 完整 CTS 未取得，但正文已把測試條件寫成事實
- 面板 GtG 溫度係數需實測；避坑表另寫 0°C 比 25°C 慢 2–3 倍
- Scaler OD LUT 容量與雙 bank 時序，見文末待查證第 5 項
- 背光 PWM 時間解析度，見文末待查證第 6 項
- VRR 下 strobe 的非公開實作，見文末待查證第 7 項
- 低頻段是拖影還是 overdrive 過強，前後敘述相反
- 註解以 ddcutil 支撐面板溫感的 I2C 讀取

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- 仍有框線字元圖 3 行，未改畫、未刪
- mermaid flowchart：OD LUT 多錨點插值流程
- 框線字元圖：Backlight Strobing 暗態窗口與 pulse 時序
- mermaid flowchart：Strobe timing 計算與 vblank 更新流程

### 2026-12-03-thC-chroma-2238-command-queue-pattern-switch-latency.md

修改量級：小。

修改要點：
- 依 level 常見對照補必填，非作者原值
- roadmap_stage 補 senior
- 案例標題改為 ## 真實血淚案例
- 完整鏈路改為完整連結
- VG Pattern Generator 改為 VPG

P1：
- 無

待查證：
- 無

### 2026-12-04-dp21a-uhbr20-phy-cts-patterns-lttpr-mode-transition-timing.md

修改量級：小。

修改要點：
- 無需修改

P1：
- 無

待查證：
- 無

圖：
- 仍有 live mermaid 2 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：圖 1 LTTPR 模式切換與 UHBR 訓練前置狀態
- mermaid sequenceDiagram：圖 2 非透明模式切換與 AUX 互動

### 2026-12-04-full-limited-range-csc-customer-complaints.md

修改量級：中。

修改要點：
- 黑階量測句末加前後敘述不一致
- Limited→Full 擴張句末加前後敘述不一致

P1：
- 【技術錯誤】「原本應接近 0 的碼值被抬高；白階沒有乾淨到 255」已標待查證。黑碼被抬高、白階不到 255，與同節 Limited→Full 擴張會把低碼壓向 0、高碼夾到 255 的說法相反
- 【技術錯誤】「又再做一次 Limited→Full 擴張，黑白準位被錯誤拉伸」已標待查證。擴張方向與同節黑階量測互相打架，未改數字、未改結論

待查證：
- 客訴一黑階碼值被抬高、白階不到 255，與同節 Limited→Full 擴張敘述不一致

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：圖 1 HDMI 輸入色彩範圍與 CSC 決策流程

### 2026-12-04-hdmi-22-frl-96gbps-ultra96-cable-detection.md

修改量級：中。

修改要點：
- 將無頁碼的 FRL rate 編碼斷言標為待查證，未改編碼值
- 推測與待查證句補上前後敘述不一致
- 監測器改為顯示器
- 參考資料兩處中文後的半形逗號改為全形

P1：
- 【規格引用錯誤】「現在得擴展到 9（24X4）甚至更高」已標待查證。把 HDMI 2.2 FRL rate 編碼 9 寫成事實，同文稱 0x7–0x9 為推測，未改編碼值
- 【規格引用錯誤】「HDMI 2.1b 只用到 6，HDMI 2.2 擴展到 9」已標待查證。避坑指南將編碼 9 寫成 HDMI 2.2 事實，與 FAQ 不確定待查證不一致，未改編碼值
- 【規格引用錯誤】「HF-VSDB Max_FRL_Rate ≥ 7」已標待查證。以編碼 7 作為 96 Gbps 宣稱門檻，同文稱擴展編碼 7–9 待查證，未改編碼值
- 【規格引用錯誤】「遇到 source 寫入 7–9（96 Gbps 速率）」已標待查證。情境把 7–9 等同 96 Gbps 寫成事實，與前文推測編碼不一致，未改編碼值

待查證：
- SCDC FRL_RATE 擴展到 9（24X4）被寫成 HDMI 2.2 事實，同文另稱 0x7–0x9 為推測
- 避坑指南寫 HDMI 2.2 擴展到 9，與 FAQ 不確定待查證不一致
- HF-VSDB Max_FRL_Rate ≥ 7 被當成 96 Gbps 宣稱門檻
- 情境將 source 寫入 7–9 等同 96 Gbps 速率

### 2026-12-04-picture-modes-parameter-locking-rules.md

修改量級：中。

修改要點：
- VCP／拒絕用的代碼改為碼
- 0x62 紅增益與 0x64 黑電平標待查證，未改位址
- 0x64 綠／藍增益註解標前後敘述不一致
- 監視器改為顯示器

P1：
- 【規格引用錯誤】「已查證：MCCS VCP 紅增益（白平衡）」已標待查證。0x62 被寫成已查證紅增益，同篇稱 ddcutil 抓取失敗且頁碼待查證；公開 MCCS 此碼為喇叭音量。未改位址
- 【技術錯誤】「case 0x64: /* VCP_GREEN_GAIN / VCP_BLUE_GAIN 類推，示意 */」已標待查證。同一 0x64 既定義為黑電平又註成綠／藍增益，前後敘述不一致，未改位址

待查證：
- VCP 0x62 被標成已查證的紅增益，頁碼未核到，且與公開 MCCS 音量碼衝突
- VCP 0x64 同時被寫成黑電平與綠／藍增益

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid stateDiagram-v2：畫面模式切換與參數鎖定狀態機

### 2026-12-04-production-line-white-balance-online-adaptive-gain-model.md

修改量級：中。

修改要點：
- VCP 代碼改為 VCP 碼
- Python 示意位址註解由 C 註解改為 #
- CA-410 ±0.002 級標待查證，未改數字

P1：
- 【編造或無法查證的關鍵數據】「收斂門檻仍須大於 CA-410 儀器精度（±0.002 級）」已標待查證。把 CA-410 精度寫成應遵守的門檻，全文無頁碼或 URL，未改數字

待查證：
- CA-410 儀器精度 ±0.002 級沒有頁碼或 URL

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：產線白平衡閉式校正與線上自適應初始 Gain 預測流程

### 2026-12-04-scaler-polyphase-scaling-aspect-ratio.md

修改量級：中。

修改要點：
- 簡體伪影改為偽影
- 高刷新率改為高更新率
- 監測器改為顯示器
- 16.16 回傳、向下取整與 1:1 比較三處標前後敘述不一致，未改算式

P1：
- 【技術錯誤】「回傳 16.16 fixed point，若超出硬體限制回傳 -ERANGE」已標待查證。註解稱回傳 16.16，函式內卻右移 16，呼叫端又以 1<<16 當 1.0，前後不一致，未改算式
- 【技術錯誤】「scale < 1.0 向下取整，scale > 1.0 向上取整」已標待查證。兩分支使用同一 (scale + 0xFFFF) >> 16，註解卻寫不同取整方向，未改算式

待查證：
- scaler_calc_scale_factor 註解稱回傳 16.16，實作卻右移 16，且向下與向上取整用同一公式
- 1:1 bypass 以 1<<16 比較，與右移後的回傳值不一致

圖：
- 仍有 live mermaid 1 個區塊，未轉 SVG、未刪
- mermaid flowchart：Scaler Polyphase 縮放資料流
