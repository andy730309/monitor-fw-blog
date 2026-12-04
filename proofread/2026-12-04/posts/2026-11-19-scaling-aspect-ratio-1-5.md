---
title: "Polyphase Scaler 與 Aspect Ratio 實作：從 1:1 pixel mapping 到 full-screen 切換"
date: 2026-11-19
tags: [scaling, aspect-ratio, polyphase, 1:1, full-screen]
level: beginner
prerequisites: ["基本 EDID 閱讀與 DDC/CI 控制", "熟悉 scaler 方塊圖與 data flow"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: foundations
sources_checked: 2026-11-19
blueprint_id: "1-5"
---
## 前置知識
在顯示器韌體中，縮放是指將輸入訊號的解析度轉換為面板原生解析度的過程。常見的縮放情境包括：下縮（Downscale，例如 4K → 1080p）、上縮（Upscale，例如 1080p → 4K）與 1:1 pixel mapping（無縮放，直接對應）。Aspect ratio（長寬比）則是描述影像寬度與高度的比例關係，常見的有 16:9、16:10 與 4:3。當輸入訊號的 aspect ratio 與面板原生 aspect ratio 不同時，必須決定是「維持長寬比（可能留下黑邊）」還是「填滿螢幕（可能產生變形或裁切）」。本文將介紹 polyphase filter 的實作要點、1:1 pixel mapping 設定與 aspect ratio 判斷邏輯。

**關鍵術語**：
- **Polyphase filter**：以多相 FIR 濾波器實現任意縮放因子的技術，64 相位可支援連續縮放範圍。
- **Aspect ratio**：寬度與高度的比例，由 active pixel dimension 計算（寬 ÷ 高）。
- **1:1 pixel mapping**：每個輸入 pixel 直接對應一個輸出 pixel，無插值，適合需要精確畫素對齊的情境。
- **Full-screen mode**：將圖像擴展至填滿整個螢幕，可能發生 overscan（邊緣裁切）或長寬比變形（待查證：前後敘述不一致）。

## 技術核心
### Polyphase filter 實作要點
Polyphase filter 透過將 FIR 濾波器拆解為多個相位，每個相位對應一個子畫素位置，從而支援任意縮放因子。根據 10xEngineers IP 文件，主要參數如下：

- **Tap number**：4 / 6 / 8 / 10 / 12。tap 數越多，濾波器頻率響應越平滑，抗鋸齒效果越好，但資源消耗也越大。實務上常以 8 taps 為平衡點。
- **Phase count**：64 個相位對應 0.0 ~ 1.0 的連續縮放範圍。相位索引計算公式為 `phase_index = scaling_ratio × 64`。
- **Coefficient 組**：每個相位對應一組濾波器 coefficient。 coefficient 產生必須符合輸入/輸出 pixel clock 關係，否則會引入 aliasing 或畫質軟化。

**讀取流程示意（mermaid）**：
```mermaid
stateDiagram-v2
    [*] --> Read_Input_Size
    Read_Input_Size --> Calculate_Ratio
    Calculate_Ratio --> Select_Phase
    Select_Phase --> Load_Coefficients
    Load_Coefficients --> Apply_Filter
    Apply_Filter --> Output_Pixel
```

### 1:1 pixel mapping 設定
當縮放因子為 1.0（即輸入解析度等於面板原生解析度）時，應直接進行 1:1 pixel mapping，跳過 polyphase filter 以減少延遲與資源使用。根據 Crestron DM-RMC-4K-SCALER-C 文件，可透過暫存器設定：

- 暫存器位址：`0x1000`（示意地址，非實際晶片規格）
- 顯示模式暫存器：`SCALER_DISPLAY_MODE_REG`
- 1:1 mapping 設定值：`0x02`
- full-screen 設定值：`0x00`

```c
#define SCALER_DISPLAY_MODE_REG 0x1000
#define SCALER_DISPLAY_MODE_1TO1 0x02  /* 1:1 pixel mapping */
#define SCALER_DISPLAY_MODE_FULL 0x00   /* full-screen fill */

void scaler_set_display_mode(uint8_t mode)
{
    write_register_byte(SCALER_DISPLAY_MODE_REG, mode);
}
```

**重要**：若縮放因子不等於 1.0，必須啟用 polyphase filter 並計算相位索引，否則畫面會出現鋸齒與畸變。

### Aspect ratio 判斷邏輯
顯示器內部必須從輸入訊號的 active pixel dimension 計算 aspect ratio。根據 laptopjudge.com 文章，EDID/DisplayID 僅報告 active pixel dimension（例如 1920 × 1080），不直接控制 scaling 行為。計算公式為：

```
aspect_ratio = active_width / active_height
```

常見情境：
- 輸入 1920 × 1080 → aspect_ratio = 16:9
- 輸入 1920 × 1200 → aspect_ratio = 16:10
- 輸入 1440 × 900 → aspect_ratio = 8:5（相當於 16:10 的簡化形式）

**避坑**：切勿僅依 EDID/DisplayID 中的 aspect ratio 位元作為最終決策，因為不同 EDID 版本對同一碼位的定義不同（EDID 1.0-1.2 的 `00` 表示 1:1，EDID 1.3+ 表示 16:10）（待查證）。必須結合 active pixel dimension 重新計算，作為 aspect ratio 判斷的主要依據。

**顯示模式選擇流程**：
1. 讀取輸入訊號 active width 與 active height
2. 計算 aspect_ratio = width / height
3. 判斷使用者選擇：1:1、aspect-preserving、full-screen
4. 依選擇設定 scaler display mode 暫存器（1:1 mapping 或 full-screen）
5. 依 aspect_ratio 選擇 polyphase filter tap 數與相位索引

## 真實血淚案例

情境模擬（依公開規格推演）。

新人工程師在 bring-up 一款 4K144Hz 顯示器時，輸入 1080p 訊號顯示時出現邊框（letterbox），客戶投訴「畫面太小、四周有黑邊」。經分析發現根本原因是：韌體預設 full-screen 模式，卻未正確計算 aspect ratio，導致 16:9 訊號被誤判為 16:10 並強制拉伸，結果畫面變形且四周留下黑邊（待查證：前後敘述不一致）。

**修正手段**：
1. 修改韌體邏輯，優先從 active pixel dimension 重新計算 aspect ratio，而非依賴 EDID 位元。
2. 在 OSD 中提供「1:1 pixel mapping」與「full-screen（維持長寬比）」（待查證：前後敘述不一致）兩個獨立選項，讓使用者根據需求切換。
3. 加入量測點，在 vblank 期間記錄當前縮放因子與 aspect ratio，便於除錯與回溯。

## 新人避坑指南
- **切勿只看 EDID aspect ratio 位元**：EDID 版本不同，同一碼位意義不同，必須結合 active pixel dimension 重新計算。
- **1:1 mapping 時跳過濾波器**：若縮放因子接近 1.0，直接進行 pixel mapping 而非啟用 polyphase filter，可減少延遲與資源消耗。
- **注意 tap number 取捨**：tap 數過少會產生明顯 aliasing（鋸齒），過多則浪費 BRAM/URAM 資源。實務建議從 8 taps 起步，視畫質需求調整。
- **相位索引計算必須檢查邊界**：相位索引範圍 0-63，計算時必須檢查是否溢出，避免存取錯誤的 coefficient 組。
- **vblank commit 時機**：縮放參數變更必須在 vblank 期間提交，否則會產生畫面閃爍或部分畫面未生效。

## 思考題
1. 輸入 1080p (1920×1080) 到一款 4K (3840×2160) 面板，polyphase filter 的 scaling ratio 是多少？每個維度的相位索引是多少？
2. 如果使用者在 OSD 中切換從「full-screen」到「1:1」，scaler 暫存器與 filter 設定必須如何變更？請列出關鍵步驟。
3. 為什麼 EDID/DisplayID 中的 aspect ratio 位元不能單獨作為縮放模式的決定依據？請舉例說明 EDID 1.0 與 1.3+ 的差異。

## 參考資料
- 10xEngineers Polyphase Video Scaler：https://wp.10xengineers.ai/polyphase-video-scaler（polyphase algorithm、tap number、64 phases 參考）
- Atlona KB01051 - Aspect Ratios Explained：https://support.atlona.com/hc/en-us/articles/115003912807-KB01051-HDVS-Aspect-Ratios-Explained（aspect ratio 概念、1:1、dot-by-dot 設定參考）
- LaptopJudge - What Is EDID Aspect Ratio Signaling in Monitors (DisplayID)：https://laptopjudge.com/what-is-edid-aspect-ratio-signaling-in-monitors/（EDID/DisplayID 僅報告 active dimension，不直接控制 scaling；active pixel 除以 vertical pixel 計算 aspect ratio）
- Crestron DM-RMC-4K-SCALER-C DSP Scaler 文件：http://hothardware.com/reviews/display-basics-monitor-specs-guide（1:1 pixel mapping 設定與 display mode 暫存器參考）（出處與連結不一致，待查證）
- Nvidia Control Panel Display Scaling：https://www.nvidia.com/content/Control-Panel-Help/vLatest/en-us/mergedProjects/nvdsp/CS_Display_Scaling.htm（aspect ratio 設定：expand while maintaining proportions vs. full-screen）
---
[^1]: 10xEngineers Polyphase Video Scaler 文件，說明 64 相位與 tap number 選擇。
[^2]: Atlona KB01051，aspect ratio 調整與 1:1 pixel mapping 實作建議。
[^3]: laptopjudge.com，EDID/DisplayID 僅報告能力，不強制 scaling 行為。
