---
title: "1000+ 區域 Mini-LED 分區控光：Duty Cycle 調校如何在 HDR 峰值亮度與 Halo 抑制之間走鋼索"
date: 2026-12-08
tags: [Mini-LED, Local Dimming, HDR, Duty Cycle, DisplayHDR, VESA]
level: advanced
prerequisites: ["Mini-LED 分區控光 Duty 與跨區域 gamma 一致性修正", "Mini-LED 分區控光的溫度補償與熱節流整合", "HDR10 PQ tone mapping 與 MaxCLL/MaxFALL 處理", "DisplayHDR CTS 1.2 測試項目與 VESA 官方 test tool"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-08
---

## 前置知識

Mini-LED 背光把傳統單一背光模組拆成數百到上千個獨立可控的 LED 區域（zone），每個區域的亮度由 PWM duty cycle 決定。這就像把一盞大燈換成 1000 盞小燈，每盞都能單獨調亮度。區域越多，對比度與 HDR 峰值亮度表現越好，但也帶來三個硬問題：

1. **資料同步**：1000+ 區域的 duty cycle 要在單一幀內透過 I2C／輔助通道（AUX）寫完，頻寬極易不足。
2. **Halo 效應**：相鄰區域亮度差過大時，光線會向暗區擴散，形成「光暈」。這是 Mini-LED 物理特性決定的，演算法只能抑制、無法消除。
3. **熱保護**：區域溫度過高會觸發 OTP（Over Temperature Protection）強制關閉該區域，導致亮度突降，使用者會誤以為是控光演算法失效。

本篇對應 Curriculum P2 進階 topic 116：「Advanced: Mini-LED local dimming zone duty cycle optimization for HDR peak brightness vs halo suppression at 1000+ zones」。情境模擬（依公開規格推演）：系統廠正在開發一款 1000 區域 Mini-LED 背光的 4K/120Hz 顯示器，目標通過 VESA DisplayHDR 1000/1400 認證，同時將 halo/blooming 壓到使用者難以察覺的程度。

## 技術核心

### Mini-LED Duty Cycle 更新流程與雙 Bank Commit 時序

Mini-LED 控制器常被做成雙 bank 暫存器組（Bank A／Bank B，個人經驗推論），讓韌體在非作用中 bank 預寫入下一幀的 duty cycle，再在 vblank 瞬間切換 bank select 暫存器，達成原子性更新。若缺乏這機制，pipeline 會在同一幀內看到半新半舊的分區亮度，造成閃爍或色偏。

```mermaid
%% 圖：Mini-LED Duty Cycle 雙 Bank Vblank-Safe Commit 流程
sequenceDiagram
    participant FW as 韌體 Main Loop
    participant HW as Mini-LED 控制器
    participant Panel as 面板驅動
    Note over FW,HW: Frame N 開始
    FW->>HW: 預寫入 Bank B（非作用中）<br/>write_registers(BASE, new_duty, 1024)
    FW->>HW: 更新 bank_select = 1<br/>write_register_byte(BANK_SEL, 1)
    FW->>HW: 觸發 commit trigger<br/>set_bit(COMMIT_TRIGGER, 0x1000)
    Note over HW: 等待 vblank IRQ
    HW->>HW: vblank ISR 內自動切換<br/>Bank B 成為作用中
    HW->>Panel: 輸出新 duty cycle 給 LED 驅動
    Note over FW,HW: Frame N+1 開始，重複上述流程
```

圖中 `write_registers` 的筆數是 1024，正文寫的是 1000 區域與 1000+。1024 與 1000 對不上（待查證），不要改圖上的數字，也不要當成區域數規格。

**關鍵時序點**（個人經驗推論，不是某份 CTS 的條文）：
- 所有 duty cycle 資料要在 vblank 開始**前**完成寫入非作用中 bank
- `bank_select` 暫存器更新與 `COMMIT_TRIGGER` 觸發要在同一個 vblank window 內
- CRC16 檢查：原文寫每次 commit 都驗證資料完整性，避免半寫入。多項式與失敗處置沒有出處（待查證）

### Halo 抑制平滑演算法

當相鄰區域 duty cycle 變化幅度超過閾值（原文寫經驗值約 12%，對應 255 階約 30 階），若直接套用目標值，光線外擴會形成明顯 halo。下方程式註解寫 255 * 12% ≈ 31。30 與 31 對不上（待查證），不要選一個當成門檻。修正策略是向鄰近區域取平均，但**保留峰值亮度上限**，不犧牲 HDR 高光表現。

```c
/* 示意：Halo 抑制平滑演算法，非實際晶片規格 */
#define HALO_THRESHOLD_12_PERCENT  31  /* 255 * 12% ≈ 31 */

void miniled_optimize_duty_cycle_for_halo(uint16_t *duty, const uint16_t *prev_duty, int zones)
{
    for (int i = 0; i < zones; i++) {
        if (i > 0 && i < zones - 1) {
            int diff = abs((int)duty[i] - (int)prev_duty[i-1]);
            if (diff > HALO_THRESHOLD_12_PERCENT) {
                /* 向鄰近區域平滑：取平均值，但保留峰值亮度上限 */
                uint16_t avg = (duty[i] + prev_duty[i-1]) / 2;
                duty[i] = avg;
                duty[i-1] = avg;  /* 同時調整前一區域，維持相干性 */
            }
        }
    }
}
```

> **注意**
> 此演算法為示意實作，實際量產需考慮 2D 空間鄰域（上下左右）、PSF（Point Spread Function）核擴散模型、以及 percentile 混合統計策略。參考 `posts/2026-11-02-local-dimming-algorithm-halo-blooming-suppression.md` 的 2D local dimming 架構。正文約 30 階與程式註解 31 對不上（待查證）。

### HDR Static Metadata 動態同步

EDID 中的 HDR Static Metadata Data Block（正文寫 CTA-861-H Section 7.5.13）包含 `MaxLuminance` 與 `MaxFrameAverageLuminance` 兩個欄位。當 duty cycle 為了抑制 halo 而壓低峰值亮度時，原文要求這兩個值一起更新（個人經驗推論），否則來源端（source，GPU／播放器）會繼續發送超過面板實際能力的 HDR 訊號，導致畫面過暗或觸發來源端亮度上限保護。

> **待查證**
> 下表把三欄寫成各 2 bytes、線性 cd/m²，範例 0x03E8 等於 1000、0x01F4 等於 500、0x0001 等於 0.0001。正文說這是 CTA-861-H Section 7.5.13，註腳 [^2] 的 PDF 檔名是 CTA-861-G，頁碼 p.134 不改。表內長度、單位與範例值和所引章節對不上（待查證）。不要照這張表的長度、單位與範例值填 EDID。

HDR Static Metadata 欄位（原文表格，長度與單位待查證，不要照填）

| 欄位 | 位移 | 長度 | 說明 | 範例值（DisplayHDR 1000） |
|------|------|------|------|---------------------------|
| MaxLuminance | 3 | 2 bytes | 最大顯示亮度（cd/m²），單位 1 cd/m² | 0x03E8 (1000) |
| MaxFrameAverageLuminance | 5 | 2 bytes | 最大幀平均亮度（cd/m²） | 0x01F4 (500) |
| MinLuminance | 7 | 2 bytes | 最小顯示亮度（cd/m²），單位 0.0001 cd/m² | 0x0001 (0.0001) |

韌體需在 duty cycle commit 完成後、下一個 HPD toggle 或 EDID 重讀前，重算 checksum 並更新 EDID 陣列。參考 `posts/2026-11-01-edid-cta861-hf-vsdb-hdr-smdb-design.md` 的 HDR SMDB 設計細節。

### 溫度補償與熱節流優先級權衡

區域溫度監測常透過 OTP／ADC 實現（個人經驗推論）。當溫度逼近臨界值（如 85°C，程式裡的數字是示意）時，原文要動態降低 duty cycle，避免 OTP 觸發強制關閉。這與 HDR peak brightness 目標直接衝突。

```c
/* 示意：溫度補償與熱節流決策，非實際晶片規格 */
#define OTP_CRITICAL_TEMP_C    85
#define TEMP_THROTTLE_START_C  75
#define DUTY_REDUCTION_PER_DEGREE  2  /* 每度降 2% duty */

void miniled_thermal_throttle_duty(uint16_t *duty, const int16_t *zone_temp_c, int zones)
{
    for (int i = 0; i < zones; i++) {
        if (zone_temp_c[i] >= TEMP_THROTTLE_START_C) {
            int over = zone_temp_c[i] - TEMP_THROTTLE_START_C;
            int reduction = over * DUTY_REDUCTION_PER_DEGREE;
            if (reduction > 50) reduction = 50;  /* 上限 50% */
            duty[i] = (duty[i] * (100 - reduction)) / 100;
            /* 記錄熱節流事件供事後分析 */
            log_thermal_event(i, zone_temp_c[i], reduction);
        }
        if (zone_temp_c[i] >= OTP_CRITICAL_TEMP_C) {
            duty[i] = 0;  /* 緊急關閉，防 OTP 硬體強制斷電 */
            log_thermal_event(i, zone_temp_c[i], 100);  /* 100% 降級標記 */
        }
    }
}
```

**決策原則**：溫度優先（安全第一），亮度降幅有預算表。OTP 觸發會造成該區域瞬間熄滅，產生比 halo 更嚴重的視覺缺陷，且可能觸發面板保護模式導致整機重啟。

### I2C／AUX 匯流排頻寬試算

1000 區域 × 2 bytes／區域 = 2000 bytes。I2C 400 kHz 標準模式下，理論傳輸約 400 kbit/s ≈ 50 kB/s。原文接著寫扣除 overhead 實際約 30 kB/s，單幀 8.33 ms（120Hz）內可傳約 250 bytes，遠不足 2000 bytes。30 kB/s 與 250 bytes 沒有出處（待查證），不要當成規格門檻；就算只拿理論的 50 kB/s 來看，原文的結論仍是單幀傳不完 2000 bytes。實務上原文建議：

1. 使用 I2C 1 MHz Fast-mode Plus 或 3.4 MHz High-speed mode
2. 採用分批次 commit：將 1000 區域分 4–8 批，跨多個 vblank 完成
3. 只更新變化超過閾值的區域（dirty zone tracking）

> **待查證**
> 實際晶片支援的 I2C 速率上限、是否支援 DMA 批次傳輸、Mini-LED 控制器是否有內建 broadcast/write-all 指令。上文 30 kB/s 與約 250 bytes 也沒有出處。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

**客訴現象**：使用者在 SDR 模式下播放 HDR 內容（如 Netflix HDR 影片），畫面切換瞬間出現：
1. 亮部邊緣明顯的白色光暈（halo），特別是字幕區域
2. HDR 高光區域亮度明顯不足，規格宣稱 1000 nits，情境模擬寫量到 780 nits。這組數字留在情境裡，不是規格門檻
3. 長時間播放高亮度內容後，畫面亮度突然下降一大截，重開機才恢復

**量測現象**：
- CA-410 量測中心 10% 窗峰值亮度：780 cd/m²（目標 1000 cd/m²）
- 暗場 1% 窗對比度：只有 45,000:1（目標 100,000:1）
- 熱成像顯示：高亮區域 LED 溫度達 82°C，接近 OTP 臨界值

**協定層分析**：
1. EDID HDR SMDB 中 `MaxLuminance` 宣告 1000 cd/m²，但實際 duty cycle 受限於 halo 抑制演算法與熱節流，無法達標
2. I2C 匯流排在 HDR 切換瞬間塞車，部分需要即時提升亮度的區域 duty cycle 寫入延遲 2–3 幀，造成暫時性亮度不一致。這段是情境模擬，2–3 幀不是規格門檻
3. 溫度節流邏輯與 HDR peak brightness 目標無協調機制，溫度達 75°C 即開始降級，使用者感知為「HDR 亮度不穩」

**根因總結**：
- Duty cycle 更新非原子性 → pipeline 看到半新半舊資料
- 匯流排頻寬不足 → 區域相干性破壞 → halo
- HDR metadata 與實際能力脫鉤 → 來源端誤判
- 熱節流無優先級協調 → 亮度莫名其妙下降

## 新人避坑指南

| 關鍵點 | 避坑做法 | 常見錯誤 |
|--------|----------|----------|
| Duty cycle commit 時機 | 在 vblank IRQ 內完成 bank 切換，使用雙 bank 機制（個人經驗推論） | 在 main loop 直接寫作用中 bank，造成畫面撕裂 |
| Halo 抑制閾值 | 依面板 PSF 量測後再校準（個人經驗推論），非固定 12%。正文約 30 階與程式 31 對不上（待查證） | 硬編碼閾值，換面板就失效 |
| HDR metadata 同步 | 每次 duty cycle 策略變更後重算 EDID checksum 並更新。上表長度與單位不要照填（待查證） | 只在開機設定一次，動態調光時不同步 |
| 溫度補償曲線 | 建立「溫度-允許 duty 上限」查表，OTP 前 10°C 開始漸進降級（個人經驗推論，10°C 不是規格） | 到 OTP 才急剎車，造成亮度突降 |
| I2C 匯流排規劃 | 開發早期試算頻寬，預留 2x margin（個人經驗推論），評估 Fast-mode Plus 必要性。30 kB/s 與約 250 bytes 待查證 | 假設 400 kHz 夠用，量產才發現塞車 |
| CRC 機制 | 每次 commit 附加 CRC16，失敗時回退上一幀（個人經驗推論） | 無校驗，資料損毀直接顯示在畫面上 |

**看懂關鍵暫存器/訊號**：
- `MINILED_ZONE_DUTY_BASE`：分區 duty cycle 陣列基位址（示意 0x1800，**實際請對照晶片 datasheet**）。圖上的 commit 用的是 0x1000，與 0x1800 不是同一個欄位，不要混成一個位址
- `MINILED_ZONE_BANK_SEL`：Bank A/B 選擇暫存器
- `MINILED_COMMIT_TRIGGER`：觸發 vblank-safe commit 的觸發位
- `MINILED_ZONE_TEMP_ADC`：區域溫度 ADC 讀值暫存器（若控制器內建）
- 原文寫 EDID offset 0x80 起就是 HDR Static Metadata Data Block。本文沒有頁碼證明 SMDB 固定從 0x80 開始（待查證），不要把 0x80 當成 SMDB 的固定位址。上表也不要照填

## 思考題

某 1000 區域 Mini-LED 在 4K／120Hz 下，原文估算 1000 區域 × 2 bytes 約 2000 bytes，並寫 400 kHz 在單幀 8.33 ms 內傳不完。若 duty 仍要在 vblank 用雙 bank 一次切換，要怎麼用正文寫過的分批、dirty zone 與 CRC，避免同一幀半新半舊？圖上的 1024 與正文 1000 對不上（待查證），作答不要另造一個區域數。原稿這題寫的是 DSC PPS、`slice_height`、`num_slices` 與 DPCD，技術核心沒有這些內容，已改成上文的匯流排與雙 bank。

<details>
<summary>參考方向（非標準答案）</summary>

正文寫過：非作用中 bank 要在 vblank 前寫完，`bank_select` 與 `COMMIT_TRIGGER` 放在同一個 vblank window，失敗靠 CRC16 回退。1000 區域可以分 4–8 批，或只寫變化超過閾值的區域。30 kB/s 與約 250 bytes 沒有出處（待查證）。halo 閾值的 30 與程式註解的 31 對不上（待查證）。

</details>

## 常見問題

### 為什麼不直接用更高階的 I2C 速率（如 3.4 MHz）解決頻寬問題？

3.4 MHz High-speed mode 需要特殊的 I/O buffer 設計、較短的傳輸線長、更嚴格的 PCB 佈局。Mini-LED 控制器多半位於背光驅動板，與 scaler 主板透過排線連接（個人經驗推論），訊號完整性難以滿足 3.4 MHz。原文寫業界慣例多採 1 MHz Fast-mode Plus 搭配分批次 commit（待查證：各家 scaler IC 實際支援的 I2C 速率上限），不要把 1 MHz 當成規格門檻。

### Halo 抑制平滑會不會降低對比度？

會，但可控。關鍵在「保留峰值亮度上限」：只平滑相鄰區域的過渡帶，不降低高光區域核心的 duty cycle。原文寫實測對比度損失通常 < 5%，沒有出處（待查證），不要當成規格門檻。

### 溫度補償會不會造成畫面亮度忽明忽暗？

原文認為正確實作時不會。作法是用 EMA（指數移動平均）濾波溫度讀值，配合漸進式 duty 降級曲線（如每度 1–2%）。程式示意是每度 2%，落在這段範圍裡，仍是示意。人眼是否察覺不到緩慢變化，是個人經驗推論。只有 OTP 觸發瞬間關閉才會造成突變，這屬於保護機制，不是正常調光。

### EDID HDR metadata 更新後，來源端一定會重讀嗎？

不一定。原文寫要配合 HPD toggle（低脈衝 ≥ 1 ms）強制來源端重讀 EDID。1 ms 沒有規格頁碼（待查證），不要當成 HPD 時序門檻。參考 `posts/2026-11-10-edid-checksum-hpd-toggle-reread.md` 的 `edid_commit()` 單一出口設計。

### 1000 區域是否都需要獨立溫度感測？

成本考量下，原文寫常採樣感測（如每 16 區域 1 個熱敏電阻），再用插值估算其餘區域溫度。高階機種可能每區獨立感測。（待查證：實際量產機種的溫度感測佈局密度）

## 參考資料

[^1]: VESA DisplayHDR CTS 1.2 — Summary Spec Table（公開規格，含 2D local dimming 測試需求與峰值亮度門檻）— https://displayhdr.org/performance-criteria
[^2]: CTA-861-H — HDR Static Metadata Data Block（Section 7.5.13，HDR SMDB 結構與 MaxLuminance/MaxFrameAverageLuminance 定義）— https://ia600707.us.archive.org/27/items/CTA-861-G/CTA-861-G.pdf (PDF p.134)。正文寫 CTA-861-H，連結檔名是 CTA-861-G（待查證）；頁碼不改。上文的 2 bytes 與線性 cd/m² 不要照填。
[^3]: HDMI 2.1 Specification — Fixed Rate Link (FRL) & SCDC（Section 6.4.2, 6.5，link training 與 SCDC 狀態機，影響 Mini-LED 亮度宣告的時序）— https://docs.amd.com/r/en-US/pg351-v-hdmi-rxss1/Features (AMD RXSS1 product guide, FRL mode 定義)
[^4]: Mini-LED Local Dimming Algorithm Design — Industry application note（關於 zone duty cycle 優化 halo 抑制與溫度補償的實務指南，晶片廠公開應用筆記）— 待查證（廠商 NDA 文件，僅作參考）
[^5]: Linux kernel DRM/panel 適用於 Mini-LED 的 duty cycle 切換與 vblank commit 範例（參考 drm_panel_funcs 與 scaler 驅動的實作）— https://git.kernel.org/torvalds/linux.git/tree/drivers/gpu/drm (kernel 文件，示意用途)
[^6]: 本系列前序文章：Mini-LED 分區控光 Duty 與跨區域 gamma 一致性修正 — posts/2026-11-22-miniled-zone-duty-gamma-consistency.md
[^7]: 本系列前序文章：Mini-LED 分區控光的溫度補償與熱節流整合 — posts/2026-11-26-miniled-zone-duty-temperature-compensation.md
[^8]: 本系列前序文章：Local dimming 演算法與 halo/blooming 抑制 — posts/2026-11-02-local-dimming-algorithm-halo-blooming-suppression.md
[^9]: 本系列前序文章：DisplayHDR CTS 1.2 測試項目與 VESA 官方 test tool — posts/2026-11-01-displayhdr-cts-1-2-test-items-vesa-tool.md
[^10]: 本系列前序文章：HDR10 PQ tone mapping 與 MaxCLL/MaxFALL 處理 — posts/2026-11-01-hdr10-pq-tone-mapping-maxcll-maxfall.md
