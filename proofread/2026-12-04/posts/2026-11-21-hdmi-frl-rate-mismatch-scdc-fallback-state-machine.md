---
title: "訓練成功不是終點：HDMI 2.1b FRL rate mismatch 與 SCDC fallback 的狀態機設計"
date: 2026-11-21
tags: [HDMI, FRL, SCDC, Link Training, EDID, Monitor Firmware]
level: intermediate
prerequisites: ["posts/2026-11-13-hdmi-frl-rate-mismatch-scdc-error-state-machine.md"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-21
description: "HDMI 2.1b FRL rate mismatch 的 sink rate guard 與 SCDC fallback 狀態機設計：超標 rate 該怎麼回，訓練成功不是終點。"
seo_title: "HDMI 2.1b FRL rate mismatch 與 SCDC fallback 狀態機"
---

> **重點摘要**：FRL 訓練成功不是終點。source 寫 SCDC 的 Config_1（0x31）FRL_Rate 超過 EDID Max_FRL_Rate 時，sink 要有 rate guard；超標時走 SCDC fallback（LTP 0xF 請 source 換低 rate），沒有更低 rate 就回退 TMDS。

## 前置知識

想像一台車的儀表板。引擎（link）一開動，轉速、水溫、故障燈都要即時回報。你可以把儀表板拆掉只留引擎，開到一半水溫爆表你也不知道，直到引擎縮缸。

HDMI 的世界裡，EDID 是螢幕的身分證，插上線讀一次就完事；SCDC 通道（Status and Control Data Channel，狀態與控制資料通道）比較像儀表板，FRL 訓練開始之後，狀態與錯誤就要靠它來管。

來源端（source）就是 GPU、遊戲機、機上盒；接收端（sink）就是你的螢幕。

SCDC 是 HDMI 2.0 引入的通道，source 與 sink 用同一條讀 EDID 的 I2C 匯流排交換狀態與控制資料，slave address 是 0x54。EDID 對 source 是唯讀，SCDC 則雙向。

## 技術核心

### FRL rate mismatch 是什麼

source 決定要訓練哪個 rate，依據是 EDID HF-VSDB 宣告的 Max_FRL_Rate。守規矩的 source 會照表；但交叉測試就是會遇到不守規矩或 buggy 的 source，直接把大於宣告值的 rate 寫進 SCDC 的 Config_1（0x31）的 FRL_Rate（bit[3:0]）與 FFE_LEVELS（bit[7:4]）。

sink 沒有 rate guard，PHY 就被設到硬體根本不支援的 rate，結果就是黑畫面。訓練流程被污染，重試也不一定救得回來。

### LTS 狀態機

HDMI 2.1 的 FRL link training 狀態共有六個：

| 狀態 | 名稱 | Source 行為 | Sink 行為 |
| --- | --- | --- | --- |
| LTS:1 | Read EDID | 讀 Sink EDID 驗 FRL 支援 | 提供 EDID，設定 SCDC |
| LTS:2 | Prepare for FRL | 輪詢 FLT_READY | 準備好時把 FLT_READY 設 1 |
| LTS:3 | Training in Progress | 發起訓練，按 LTP pattern 與 FFE 調整 | 評估訊號，請求 pattern |
| LTS:P | Pass | 開始 FRL 傳輸 | 準備接收影音 |
| LTS:4 | Sink requests new rate | 用新 FRL rate 重訓 | 請求新 rate |
| LTS:L | Fail | 回退 TMDS | 進入 TMDS |

Source 在 LTS:3 內完成訓練：所有 lane 回傳 LTP 0x0，sink 就把 FLT_UPDATE 設 1，source 讀完清 1；source 開始傳 FRL，sink 才把 FRL_START 設 1，進入 LTS:P。

### Sink rate guard 與 SCDC fallback

以下程式碼為示意，非實際晶片規格。

```c
/* scdc_frl_rate_guard.c — HDMI 2.1b FRL rate guard + SCDC fallback（sink 端） */
#include <stdint.h>

#define SCDC_CONFIG_1       0x31
#define SCDC_FRL_RATE_MASK   0x0f
#define SCDC_FFE_LEVELS_MASK 0xf0
#define SCDC_UPDATE_0        0x10
#define SCDC_FLT_UPDATE      (1u << 5)
#define SCDC_FRL_START       (1u << 4)
#define SCDC_CED_UPDATE      (1u << 1)
#define LTP_NONE             0x0u
#define LTP_RATE_CHANGE     0xFu

/* 示意：scaler 內部介面，非實際晶片規格 */
extern void     scdc_local_set_ltp_req(uint8_t lane, uint8_t code);
extern void     scdc_local_set_update(uint8_t bits);
extern void     scdc_local_set_flt_ready(void);
extern void     scdc_local_reset_status_flags(void);
extern void     phy_frl_config(uint8_t rate);
extern uint8_t  phy_active_lanes(void);

static uint8_t  g_max_frl_rate;

void scdc_on_frl_rate_write(uint8_t reg_val)
{
    uint8_t rate = reg_val & SCDC_FRL_RATE_MASK;

    if (rate == 0u) {
        phy_frl_config(0u);
        return;
    }
    if (rate > g_max_frl_rate) {
        /* 超過 EDID Max_FRL_Rate：不讓 PHY 切到這個 rate，
         * 所有 active lane 寫 LTP_RATE_CHANGE，請 source 換低 rate。 */
        phy_frl_config(0u);
        uint8_t n = phy_active_lanes();
        for (uint8_t i = 0; i < n; i++)
            scdc_local_set_ltp_req(i, LTP_RATE_CHANGE);
        scdc_local_set_update(SCDC_FLT_UPDATE);
        return;
    }
    phy_frl_config(rate);
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

DVT 階段，一台 27 吋 4K 120 Hz 顯示器，HDMI 2.1 input，bring-up 中。實驗室交叉測試兩個 GPU 平台：

平台 A：source 依 EDID HF-VSDB 宣告的 Max_FRL_Rate 做 FRL 訓練，6 Gbit/s 加 4 lanes 成功，畫面正常。約 40 分鐘後，雪花狀雜訊，再幾秒黑畫面，source 重訓練後恢復正常。

平台 B：HDMI 2.1b 環境下，source 送出訓練請求，sink 端 rate guard 與 fallback 路徑決定結果。source 寫入 SCDC Config_1（0x31）的 FRL_Rate 大於 EDID 宣告的 Max_FRL_Rate，sink 端沒有正確 fallback，結果黑畫面。

客訴（Claim）從平台 A 開始爆，客退（Return）率被系統廠壓在 DVT gate 線下方。

## 新人避坑指南

- EDID HF-VSDB 的 Max_FRL_Rate 解析結果存成全域，SCDC 的 Config_1（0x31）寫入 callback 逐筆交叉驗證。
- source 寫 FRL_Rate 後 10 ms 內要寫好 LTP 並 set FLT_UPDATE（待查證）。
- 超標 rate：所有 active lane 的 LTP 寫 0xF，請 source 換低 rate；沒有更低 rate 就 fallback 到 TMDS。
- LTS:P 後 sink set FRL_START；FLT_READY 不用清。
- fallback 後要清 Status Flags；錯誤計數器只在 +5V 消失時清。

## 思考題

如果 sink 收到 source 寫入的 FRL_Rate 超過 Max_FRL_Rate，卻沒有任何 fallback 路徑，會發生什麼事？

## 常見問題

### Q：SCDC 的 Config_1（0x31）是 source 還是 sink 寫？

A：source 寫。sink 主要透過 Status Flags（0x40）與 Update Flags（0x10）回報。

### Q：訓練失敗要不要重試？

A：要。但要有上限，重試超過就走 fallback 到 TMDS。

## 參考資料

- HDMI 2.1（標準 2.1 PDF p.97、p.361、p.364–366）：FRL Link Training、FRL_Rate 編碼、Status Flags、Character Error Detection。https://www.hdmi.org/spec （出處與連結不一致，待查證）
- Linux kernel，`include/drm/display/drm_scdc.h`（官方上游原始碼）：SCDC 暫存器 offset 與 bit 定義。https://raw.githubusercontent.com/torvalds/linux/master/include/drm/display/drm_scdc.h
- Texas Instruments，Precision Labs「Overview of DDC bus in HDMI systems」：SCDC 0x31、0x40、LTP。https://www.ti.com/content/dam/videos/external-videos/en-us/11/3816841626001/overview-ddc-bus-hdmi-systems-presentation.pdf
- HDMI Forum / HDMI LA，「The HDMI Forum Releases Version 2.1b of the HDMI Specification」（官方公告）：https://www.hdmi.org/announce/detail/159
