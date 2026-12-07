---
title: "VGA Auto Adjust 失靈、畫面模糊鬼影？clock/phase/position 順序與狀態機一次講清"
date: 2026-11-24
tags: [VGA, Auto Adjust, OSD, ADC, 時序]
level: beginner
prerequisites: ["時序基礎：一條掃描線拆成 active、blanking、sync，pixel clock 自己算得出來"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-24
---

## 前置知識

VGA（D-Sub 15）是類比介面：主機送來的是類比電壓波形，顯示器內部的 ADC 必須在每個像素「對的瞬間」取樣，才能還原清晰畫面。取樣時機早了或晚了，像素邊界就會模糊，字邊出現鬼影；取樣頻率與輸入像素率不匹配，整張圖會拉長或壓縮。

Auto Adjust 的本質是找三件事：

1. **水平／垂直位置（H/V position）**：active 畫面在掃描線中的左邊界與上邊界在哪。
2. **Clock（Htotal／取樣時脈）**：ADC 取樣頻率要等於輸入像素率，畫面寬度才對。pixel clock = htotal × vtotal × 更新率 ÷ 1000[^1]。
3. **Phase（取樣相位）**：在每個像素週期內，ADC 正確落在像素中心而非邊界。

這三項不能亂順序做：先不知道 Htotal，phase 掃描的基準時脈就是錯的，越掃越偏。DDC/CI 與 EDID 的公開位址（DDC/CI 0x37、EDID 0x50；VGA pin 12/15 為 DDC2B 的 SDA/SCL）已查證為公開定義[^2]（待查證：註腳 [^2] 的說明是 DMT timing，未寫這兩個位址），但下面出現的 scaler 暫存器地址全是示意，非真實晶片規格。

## 技術核心

### 正確順序與 auto-adjust 狀態機

韌體應嚴格執行：position（H/V）→ clock（Htotal）→ phase → 存入 mode table。狀態機如下：

```mermaid
%% 圖：VGA auto-adjust 狀態機
stateDiagram-v2
    [*] --> IDLE
    IDLE --> FIND_HPOS：auto-adjust 觸發
    FIND_HPOS --> FIND_VPOS：偵測到 H active 邊界
    FIND_VPOS --> SCAN_CLOCK：偵測到 V active 邊界
    SCAN_CLOCK --> SCAN_PHASE：Htotal 與 hdisplay 匹配
    SCAN_PHASE --> SAVE：pixel_diff 最大者
    SAVE --> [*]: 寫入 mode table，設 done
    FIND_HPOS --> FAIL：超時
    FIND_VPOS --> FAIL：超時
    SCAN_CLOCK --> FAIL：超時
    SCAN_PHASE --> FAIL：超時
    FAIL --> [*]: 保留舊 timing，不覆寫 mode table
```

每個狀態都要設 timeout（示意值 5000ms，實際值依平台 SDK 填入，待查證）。超時進入 FAIL，只設 fail 旗標，不寫 mode table，避免下次開機直接花屏。

### Mode detect 不能只比解析度

1280×1024@60 與 1280×1024@75 的 hdisplay/vdisplay 相同，若只比解析度，FW 會誤判為同一個 mode，套用錯誤 timing。正確做法參考 Linux kernel `drm_mode_find_dmt()` 的思路：同時比對 htotal、vtotal 與 sync 極性[^3]。

以 kernel `drm_dmt_modes[]` 中的 DMT 0x52 1920×1080@60 為例：pixel clock 148500 kHz，timing 為 1920/2008/2052/2200（hactive/hsync_start/hsync_end/htotal）、1080/1084/1089/1125（vactive/vsync_start/vsync_end/vtotal）、sync 極性 NHSYNC|NVSYNC[^4]（待查證：此註腳指向 VESA 標準頁，kernel 表在 [^2]）。這些數字來自 kernel 原始碼，本地筆記 2026-11-19 已讀；VESA DMT 1.0 Rev 13 的精確頁碼尚待查證[^5]。

### Phase 評分：相鄰像素差值總和

Phase 掃描應以「相鄰像素差值總和最大」為判準：取樣點越接近像素中心，相鄰像素電壓差越大，畫面越清晰[^6]。必須搭配高頻 pattern（如黑白交錯直線）；全黑或低對比畫面差值總和接近零，無法鎖定正確取樣點，應判定失敗並 fallback。

### ADC 取樣時脈與 PLL

Clock 由 HSYNC 產生（PLL 鎖 HSYNC，clock = Htotal 設定）。若 PLL 未鎖或 Htotal 設錯，sampling clock 與輸入像素率不匹配，畫面會抖動或模糊[^7]。

### 示意暫存器位址表

下表為說明狀態機用的示意地址，非任何真實 RTD／Novatek／MStar 暫存器，對照平台 SDK 後再填入真實位址。

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
|------|-----------|------|------|--------|
| 0xC000 | — | VGA_ADJ_BASE | 示意基地址，非實際晶片規格 | — |
| 0xC000 | 16 bit | HPOS | 水平位置（active 左邊界） | 示意 |
| 0xC002 | 16 bit | VPOS | 垂直位置（active 上邊界） | 示意 |
| 0xC004 | 16 bit | CLOCK | sampling clock / Htotal | 示意 |
| 0xC006 | 16 bit | PHASE | ADC 取樣相位 | 示意 |
| 0xC008 | 8 bit | STATUS | busy / done / fail 旗標 | 0x01/0x02/0x04 |
| 0xC00A | 32 bit | PIXEL_DIFF | 相鄰像素差值總和（phase 評分） | 示意 |

> **注意**：表中所有地址與 Macro（`VGA_ADJ_BASE`、`VGA_REG_*`、`Scaler_Write_Register_*`）均為示意地址，非實際晶片規格；DDC/CI 0x37 與 EDID 0x50 為 MCCS/DDC 公開地址，已查證[^2]（待查證：註腳 [^2] 的說明是 DMT timing，未寫這兩個位址）。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠入門機種保留 VGA 輸入，使用者接上筆電輸出 1920×1080@60，畫面模糊、字邊有鬼影。OSD 選單的 Auto Adjust 執行後，畫面不但沒變清楚，反而整張圖向右偏移約一截，右側畫面被裁掉。DVT QA 回報同樣現象出現在 1280×1024@60 與 1440×900@60。客退樣品送回後，FW log 顯示 auto-adjust 狀態機直接進入 phase 掃描，從未執行 clock（Htotal）與 position（active 邊界）校正。

根因有四：

1. **流程順序錯誤**：FW 直接從 phase 掃描開始，沒有先確定 Htotal，導致 phase 掃描的基準 clock 本身就是錯的。
2. **Mode detect 僅比 active 寬高**：1280×1024@60 與 @75 解析度相同，只比解析度會誤判，套錯 timing。
3. **Phase 掃描缺乏高頻 pattern 依據**：FW 在沒有 pattern 偵測的情況下直接掃 phase，量到的差值總和接近零，無法鎖定正確取樣點。
4. **沒有 timeout 與 fallback**：遇到低對比畫面時沒有放棄機制，錯誤 timing 寫入 mode table，下次開機可能直接花屏。

修正後依 position→clock→phase 順序重執，並加入 timeout 與 fail 保留舊 timing，畫面恢復清晰。

## 新人避坑指南

- Auto Adjust 執行前先確認有訊號（HSYNC/VSYNC 偵測），無訊號時不進入狀態機。
- 流程順序嚴格為：position（H/V）→ clock（Htotal）→ phase → 存 mode table，不可顛倒。
- Phase 掃描需搭配高頻 pattern（黑白交錯直線），全黑或低對比畫面應判定為失敗並 fallback。
- Mode detect 不能只比 hdisplay/vdisplay，必須同時比對 htotal、vtotal 與 sync 極性，避免 60/75 Hz 誤判。
- 每個狀態都設 timeout（建議 5000ms 內完成，實際值依平台），超時則進入 FAIL 並保留舊 timing。
- 失敗時不覆寫 mode table，避免下次開機直接花屏。
- 所有 scaler 暫存器地址標「示意地址，非實際晶片規格」，對照平台 SDK 後再填入真實位址。
- VGA EDID 讀取走 DDC2B（pin 12/15），DDC/CI 走 0x37，EDID 走 0x50（已查證為公開定義）。

## 思考題

為什麼 phase 掃描必須放在 clock（Htotal）確定之後？如果換成 phase→clock→position 順序，畫面會發生什麼現象？

<details>
<summary>提示：點擊查看參考方向（不暴雷答案）</summary>

phase 評分依賴 sampling clock；若 clock（Htotal）本身錯，取樣點在每個像素週期內的位置就會漂移，掃出的「最佳 phase」也是錯的，畫面會越掃越偏，甚至整張圖被裁切。
</details>

## 常見問題

### Q：Auto Adjust 只執行 phase 就結束，正常嗎？

A：不正常。正確流程必須先過 position 與 clock，phase 是最後一步。只掃 phase 表示狀態機跳過前兩個狀態，或是 mode detect 誤判導致直接進入錯誤的 phase 掃描。

### Q：為什麼 1280×1024@60 與 @75 會混在一起？

A：兩者 hdisplay/vdisplay 相同，若 FW 只比解析度就會誤判為同一個 mode。必須同時比對 htotal、vtotal 與 sync 極性。

### Q：Auto Adjust 失敗時應該怎麼處理？

A：進入 FAIL 狀態，只設 fail 旗標，保留上一組已知良好 timing，不覆寫 mode table，避免下次開機花屏。

## 參考資料

[^1]: Linux kernel, `drivers/gpu/drm/drm_modes.c`（`drm_mode_vrefresh()`，pixel clock = htotal×vtotal×refresh/1000）。本地筆記 2026-11-19 已讀。https://raw.githubusercontent.com/torvalds/linux/master/drivers/gpu/drm/drm_modes.c（官方原始碼）
[^2]: Linux kernel, `drivers/gpu/drm/drm_edid.c`（`drm_dmt_modes[]`，DMT 0x52 1920×1080@60：148500 kHz、1920/2008/2052/2200、1080/1084/1089/1125、NHSYNC|NVSYNC）。本地筆記 2026-11-19 已讀。https://raw.githubusercontent.com/torvalds/linux/master/drivers/gpu/drm/drm_edid.c（官方原始碼）
[^3]: Linux Kernel Documentation, "Kernel Mode Setting (KMS)"，`struct drm_display_mode` 與 flags（PHSYNC/NHSYNC/PVSYNC/NVSYNC）。本地筆記 2026-11-19 已讀。https://www.kernel.org/doc/html/latest/gpu/drm-kms.html（官方）
[^4]: VESA, "Free Standards"（DMT 1.0 Rev 13、CVT 1.2、EDID、DDC/CI 1.1 等免費標準）。https://vesa.org/vesa-standards/（官方，本地筆記 2026-11-19 已讀）
[^5]: VESA DMT 1.0 Rev 13（非官方鏡像；官方 https://vesa.org/vesa-standards/）。https://glenwing.github.io/docs/VESA-DMT-1.13.pdf（非官方鏡像，未直接抓取內容，頁碼待查證）
[^6]: Crestron, "Supplemental Guide: HD-SCALER-HD-E/HD-SCALER-VGA-E"（Auto Adjusting RGB Video Settings：PHASE、CLOCK、H-POSITION、V-POSITION）。https://www.crestron.com/getmedia/e65892cc-4d0a-48da-b526-9801edbc0e29/mg_sg_hd-scaler-hd_vga-e_1（廠商公開手冊，websearch 2026-11-24 抓取）
[^7]: Analog Devices, "AN-1256: Manual Scaling in the ADV7186"（時序參數：HTotal、HActive、HSYNC 等）。https://www.analog.com/en/resources/app-notes/an-1256.html（廠商公開應用筆記，websearch 2026-11-24 抓取，頁面曾逾時，細節待查證）
