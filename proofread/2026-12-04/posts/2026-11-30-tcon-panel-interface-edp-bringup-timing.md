---
title: "換 eDP 面板冷開機黑屏、喚醒白閃？把 HPD、AUX、連結訓練與背光當成一條時序鏈"
date: 2026-11-30
tags: [eDP, panel, T-CON, HPD, AUX, link training, backlight, bring-up]
level: intermediate
prerequisites: ["換個面板就黑屏？LVDS、V-by-One HS 與 eDP 的腳位和 power sequence 地雷", "DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-30
---

## 前置知識

先想像一家店早上開門的順序：先開總電源，門口感應器亮起來，櫃台連上網路，收銀系統跟總公司對完帳，貨架補好、商品排整齊，最後才開招牌燈和室內燈。如果你一開門就把燈全開，客人看到的卻是空貨架，這就是「白畫面 flash」：背光比畫面先亮。

eDP（Embedded DisplayPort，嵌入式 DisplayPort）面板的 bring-up 也是同一回事。T-CON（Timing Controller，時序控制器）收到 scaler 送來的影像資料後，把它轉成面板 source driver 與 gate driver 要的掃描時序。電源、HPD（Hot Plug Detect，熱插拔偵測）、AUX（輔助通道，Auxiliary Channel）、連結訓練（link training）、有效 video、背光，這五件事不是五個獨立開關，而是一條有先後關係的時序鏈[^2]。

這篇不重談 LVDS、V-by-One HS 與 eDP 的電氣差異，那部分在另一篇講過了。本篇只鑽 bring-up：時序怎麼量、失敗點怎麼分段、DPCD 要怎麼照順序寫才不會讀到舊值。

> 提示：本文的時序參數是公開文件能查到的框架，真正的 T1–T18 數值寫在各面板 datasheet 裡，多數要 NDA。不要拿別顆面板的數字直接套。

## 技術核心

一句話定義：eDP bring-up 是一條狀態機，從 panel 上電到背光點亮，每一步都有前置條件，任何一步提前做，就會拿到黑屏或白畫面。

eDP 從一開始就是以 DP 為基礎，Main Link 帶影像、AUX 帶控制[^5]。後續版本一路加頻寬與省電：1.4 版把 HBR3 四條 lane 的頻寬推到 25.92 Gbps，1.5 版加入 Panel Replay、VBLANK 期間關閉介面等機制[^4][^1]。這些演進不影響本文的時序骨架，但會影響你在 DPCD 與訓練流程裡看到的欄位。

整條鏈長這樣：

```mermaid
%% 圖：eDP panel bring-up 時序鏈
sequenceDiagram
    participant FW as Scaler FW
    participant P as Panel／T-CON
    FW->>P: Vdd 上電
    P-->>FW: HPD assert（上電初期可能 glitch）
    FW->>FW: 兩段式等待（reliable delay → T3）
    FW->>P: AUX 讀 sink capability
    P-->>FW: DPCD 回應（可能 DEFER／NACK）
    FW->>P: 設 link BW／lane、training pattern
    P-->>FW: link status（需等 RD_INTERVAL）
    FW->>P: video 開始輸出
    FW->>P: 最後才 enable 背光
```

圖 1．eDP panel bring-up 時序鏈（依 Linux `panel-edp.yaml` 的 T1–T18 框架與 Intel DP IP 文件整理）[^2][^7]

把這條鏈拆成幾個可量測的節點，對應的 DPCD 與欄位如下。

表 1．eDP 連結訓練相關 DPCD 位址（依 Intel 公開文件）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| 0x00000–0x0000D | 14 bytes | Sink capability | 讀接收端能力，決定可用頻寬與 lane 數 | 依面板而異 |
| 0x00100–0x00101 | 2 bytes | Link bandwidth／lane count | 寫入本次要用的連結設定 | 依 capability 決定 |
| 0x00102 | 1 byte | Training pattern set | 選 pattern，並控制 scrambling | pattern 1 關 scrambling |
| 0x00103–0x00106 | 4 bytes | Lane control | 每條 lane 的訓練控制 | 依 lane 數 |
| 0x0000E | 1 byte | TRAINING_AUX_RD_INTERVAL | 讀 link status 前必須等待的時間 | 依接收端回報 |
| 0x00202–0x00207 | 6 bytes | Link status | 各 lane 的 CR／EQ 完成狀態 | 訓練後讀 |
| 0x00206–0x00207 | 2 bytes | Adjust request | CR 失敗時讀電壓擺幅／預強調調整請求 | 失敗才讀 |

### HPD 是時序鏈的第一環，不是一個開關

很多 FW 把 HPD 當成「面板活了」的單一事件，看到第一次 assert 就開始寫 DPCD。問題是面板電源剛起來時，HPD 可能會抖動（glitch）。Linux kernel 的 `panel-edp.yaml` 直接為這件事留了屬性：`hpd-reliable-delay-ms` 定義「panel 電源起來後要等多久，HPD 才是判斷 AUX 是否 ready 的可靠訊號」，特別針對 power-on 初期會 glitch HPD 的面板；`hpd-absent-delay-ms` 對應時序圖的 T3，也就是 panel 從 power on 到 HPD assert 的時間，可當等待 HPD 的 timeout[^2]。

文件還講清楚一件事：`hpd-absent-delay` 不含 reliable delay。它給的算法範例是——若 reliable delay 是 80 ms、absent delay 是 200 ms，就先等 80 ms，再等剩下的 120 ms[^2]。注意這 80 ms／200 ms 只是說明算法的範例，不是任何面板的規格值。

所以正確做法是兩段式：先吃 reliable delay 避開 power-on 初期的抖動，再在 absent delay 窗口內等 HPD assert。逾時就不要往下寫 DPCD，直接回報 bring-up 失敗。

### AUX 是半雙工 Manchester-II，失敗點要分段

AUX 是一條半雙工通道，資料傳輸遵循 Manchester-II 訊框格式。TI 的公開應用報告 sdaa295 說明，SYNC pattern 是 16 到 32 個連續 logical 0（經 Manchester-II 編碼），接著是 SYNC END／START（兩個 HIGH clock cycle 加兩個 LOW clock cycle），再來是 4-bit Manchester-II 編碼的 CMD 欄位[^3]。

同一份報告把連結訓練的失敗點分成四個階段：clock recovery、channel equalization、symbol lock、inter-lane alignment，並建議用 AUX 訊號分析去定位[^3]。這很重要，因為 FW 最常見的錯誤處理只有一條路：CR 沒過就降頻寬。當失敗其實發生在 symbol lock 或 inter-lane alignment 時，降頻寬不但沒用，還會把真正的問題蓋掉。

AUX 交易本身也會回 DEFER 或 NACK，讀寫要帶重試預算，不能寫一次沒回就當失敗。

### 寫完 pattern 要等 TRAINING_AUX_RD_INTERVAL

Intel 公開的 DisplayPort IP User Guide（章節 4.3.5）給了 HPD 之後的訓練流程：來源端先讀 DPCD 0x00000–0x0000D 判斷接收端能力，寫 0x00100–0x00101 設連結頻寬與 lane 數，寫 0x00102 選 training pattern 1 並關掉 scrambling，寫 0x00103–0x00106 設每條 lane 的控制，再讀 0x0000E 取得 TRAINING_AUX_RD_INTERVAL。來源端必須等這段時間後，才能讀 0x00202–0x00207 的 link status；若 CR_DONE 失敗，就讀 0x00206–0x00207 的 adjust request 調整，同一設定重試 5 次就降連結頻寬[^7]。

這裡的坑是：寫完 training pattern 立刻讀 link status，讀到的是上一輪的舊值，於是誤判訓練狀態。看起來像「訓練沒過」，其實只是讀太早。

### 背光是最後一個動作

`panel-edp.yaml` 的時序圖把 eDP panel 從上電到背光拆成 T1–T18：Vdd 上升（T1、T2）→ HPD assert（T3）→ AUX operational（T4）→ link training（T5）→ idle（T6）→ 有效 video（T7、T8）→ LED_EN／PWM／背光電源（T9、T13–T18），中間還有 black video → src video → blk video 的切換（T10–T12）[^2]。Linux `drm_panel` 的語意則是 `prepare()` 在送 video 前呼叫、`enable()` 在開始送 video 後呼叫[^8]。

對應到 FW，就是背光 enable 必須排在 video 有效之後。T3+T4+T5+T6+T8 還沒走完就亮背光，就會出現 standby 喚醒的白畫面 flash。

### eDP 2.0 的 UHBR 面板不能照 8b/10b 跑

VESA 2025 Taipei Workshop 的公開簡報列出 eDP 2.0 的關鍵差異：eDP 2.0 v1.0 於 2024 年 9 月發布，以 DP 2.1 為基礎，支援 128b/132b 編碼與 UHBR10／UHBR13.5／UHBR20；required 內容包含 eDP 的 DPCD registers、reduced AUX timing、enhanced framing、接收端 fast link training、eDP 專屬的 sink noise／jitter budget 與 reference EQ；來源端的 fast link training 則列為 optional。簡報也給了 BER = 10⁻⁹ 與 TP3_EQ 的 jitter budget，以及 AUX 在接收端沒有 AC 耦合電容、沒有 pull-up／pull-down 電阻的差異[^6]。

如果 FW 的訓練狀態機是為 8b/10b 寫的，遇到 128b/132b 的 UHBR 面板，就會缺 fast link training 與 reduced AUX timing 的處理，自然卡在 symbol lock／alignment。這時候工程師直覺「面板壞了」，通常是錯的。

下面的程式碼把 bring-up 拆成可量測的狀態機。DPCD offset 是公開規格定義、已查證；所有 `Scaler_*` Macro 與 `PANEL_*` 常數都是示意，不是任何真實 Scaler 晶片或 T-CON 的規格。

```c
/* ========================================================================== */
/* 示意程式碼：eDP panel bring-up 時序狀態機                                     */
/* 暫存器地址與 Macro 皆為示意，非實際晶片規格                                    */
/* DPCD offset 為公開規格定義（見參考資料 Intel DP IP User Guide 4.3.5），已查證   */
/* ========================================================================== */

#include <stdint.h>
#include <stdbool.h>

/* ---- 已查證：DPCD offset（Intel DisplayPort IP User Guide 4.3.5） ---- */
#define DPCD_SINK_CAP_BASE        0x00000u  /* 0x00000–0x0000D */
#define DPCD_LINK_BW_LANE_COUNT   0x00100u  /* 0x00100–0x00101 */
#define DPCD_TRAINING_PATTERN     0x00102u
#define DPCD_LANE_CTRL_BASE       0x00103u  /* 0x00103–0x00106 */
#define DPCD_TRAINING_AUX_RD_INT  0x0000Eu
#define DPCD_LINK_STATUS_BASE     0x00202u  /* 0x00202–0x00207 */
#define DPCD_ADJUST_REQUEST_BASE  0x00206u  /* 0x00206–0x00207 */

/* ---- 示意地址，非實際晶片規格 ---- */
#define PANEL_PWR_CTRL            0x0000u
#define PANEL_RESET_N_BIT         (1u << 1)
#define VIDEO_TX_ENABLE           0x0204u
#define BACKLIGHT_CTRL           0x0300u
#define AUX_STATUS_REG            0x0400u
#define AUX_DEFER_BIT             (1u << 0)
#define AUX_NACK_BIT              (1u << 1)

/* ---- 示意 Macro，非實際晶片 SDK ---- */
#define Scaler_Read_Register_Byte(a)    示意_讀取(a)
#define Scaler_Write_Register_Byte(a, v) 示意_寫入((a), (v))
#define AUX_Read_DPCD(offset, buf, len) 示意_AUX讀((offset), (buf), (len))
#define AUX_Write_DPCD(offset, v)       示意_AUX寫((offset), (v))
#define delay_ms(ms)                    示意_延遲(ms)

/* 失敗點分段：對應 TI sdaa295 的四個訓練階段 */
typedef enum {
    LT_STAGE_CLOCK_RECOVERY = 0,
    LT_STAGE_CHANNEL_EQ,
    LT_STAGE_SYMBOL_LOCK,
    LT_STAGE_INTER_LANE_ALIGN,
    LT_STAGE_DONE
} link_train_stage_t;

typedef struct {
    uint16_t hpd_reliable_delay_ms;  /* 示意：對應 panel-edp.yaml 的 property */
    uint16_t hpd_absent_delay_ms;    /* 示意：對應 T3，不含 reliable delay */
    uint8_t  aux_retry_budget;       /* 示意：DEFER／NACK 重試上限，待實測標定 */
} panel_timing_t;

/* 步驟 1–2：兩段式 HPD 等待，先吃 reliable delay，再等 HPD assert */
static bool panel_wait_hpd_ready(const panel_timing_t *t)
{
    delay_ms(t->hpd_reliable_delay_ms);          /* 先避開 power-on 初期 glitch */

    uint16_t remaining = t->hpd_absent_delay_ms; /* T3 不含 reliable delay */
    while (remaining--) {
        /* 示意：讀 HPD 狀態；真實平台可能是 GPIO 或 eDP controller 狀態 */
        if (Scaler_Read_Register_Byte(AUX_STATUS_REG) & 0x80u)
            return true;
        delay_ms(1);
    }
    return false;                                /* 逾時：不要往下寫 DPCD */
}

/* 步驟 3：AUX 讀寫帶 DEFER／NACK 重試（Manchester-II 交易，失敗要重來） */
static bool aux_read_with_retry(uint32_t offset, uint8_t *buf, uint8_t len,
                                uint8_t budget)
{
    while (budget--) {
        if (!(Scaler_Read_Register_Byte(AUX_STATUS_REG) &
              (AUX_DEFER_BIT | AUX_NACK_BIT))) {
            AUX_Read_DPCD(offset, buf, len);
            return true;
        }
        delay_ms(1);                             /* 示意：DEFER 重試間隔待查證 */
    }
    return false;
}

/* 步驟 4：照 DPCD 時序寫訓練，並等 TRAINING_AUX_RD_INTERVAL 再讀狀態 */
static bool edp_link_train(const panel_timing_t *t)
{
    uint8_t cap[14];
    if (!aux_read_with_retry(DPCD_SINK_CAP_BASE, cap, sizeof(cap),
                             t->aux_retry_budget))
        return false;

    AUX_Write_DPCD(DPCD_LINK_BW_LANE_COUNT, 0x0Au); /* 示意值：實際依 cap 決定 */
    AUX_Write_DPCD(DPCD_TRAINING_PATTERN, 0x01u);   /* pattern 1 + 關 scrambling */

    uint8_t rd_interval;
    if (!aux_read_with_retry(DPCD_TRAINING_AUX_RD_INT, &rd_interval, 1,
                             t->aux_retry_budget))
        return false;

    delay_ms(rd_interval);                       /* 關鍵：沒等就讀會拿到舊值 */

    uint8_t status[6];
    if (!aux_read_with_retry(DPCD_LINK_STATUS_BASE, status, sizeof(status),
                             t->aux_retry_budget))
        return false;

    /* 示意：依 status 判定落在哪個失敗點，再決定降頻寬或換 pattern */
    if (!(status[0] & 0x01u)) {                  /* CR_DONE 失敗 */
        uint8_t adj[2];
        aux_read_with_retry(DPCD_ADJUST_REQUEST_BASE, adj, 2,
                            t->aux_retry_budget);
        return false;                            /* 依 adjust request 調整後重試 */
    }
    return true;
}

/* 步驟 5：video 穩定後才 enable 背光，避免白畫面 flash */
static int panel_bring_up(const panel_timing_t *t)
{
    /* prepare：開電源、解除 reset */
    Scaler_Write_Register_Byte(PANEL_PWR_CTRL, PANEL_RESET_N_BIT);

    if (!panel_wait_hpd_ready(t))  return -1;    /* HPD 沒 ready，不寫 DPCD */
    if (!edp_link_train(t))        return -2;    /* 訓練失敗，分段回報 */

    Scaler_Write_Register_Byte(VIDEO_TX_ENABLE, 1u);
    /* 示意：等 T3+T4+T5+T6+T8 走完（實際值查面板 datasheet，待查證） */
    delay_ms(t->hpd_absent_delay_ms);

    Scaler_Write_Register_Byte(BACKLIGHT_CTRL, 1u); /* enable：最後才亮背光 */
    return 0;
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 monitor 平台從 EVT 轉 DVT，面板導入第二來源。A 料走 LVDS，B 料改走 eDP；兩顆面板解析度與更新率相同。FW 團隊只換了輸出介面設定，其餘照抄，結果在 DVT 的 cold boot 與 standby resume 循環踩到三個問題。

第一個是冷機約兩成黑屏。B 料在 panel 電源剛起來時 HPD 會抖動，FW 把第一次 HPD assert 當成「AUX 已 ready」，立刻寫 DPCD 做連結訓練，結果拿到 DEFER／NACK，訓練沒起來就送黑畫面。用邏輯分析儀掛 AUX，才看到前幾筆交易根本沒有得到接收端回應。

第二個是 standby 喚醒白畫面 flash。FW 在 video 還沒穩定就開背光。用示波器對照才發現，從 panel 上電到可開背光之間還有一段 T3+T4+T5+T6+T8 的鏈沒走完，背光 PWM 早就先拉起來。

第三個是另一顆送樣面板訓練卡住。那顆走 eDP 2.0 候選方案，FW 只照 8b/10b 的 clock recovery／equalization 流程跑，卡在 symbol lock 與 inter-lane alignment，現場工程師的第一反應是「面板壞了」。實際上把訓練失敗點分段印出來，才發現是編碼與時序框架不同，不是硬體故障。

三件事指向同一個盲點：FW 把 HPD、AUX、連結訓練、video、背光當成五個獨立開關，但實際上它們是一條有先後關係的時序鏈。修法不是每個症狀各打一個補丁，而是把這條鏈畫出來、在每個節點量測、讓狀態機照順序走。

## 新人避坑指南

- 把 HPD 當兩段式處理：先等 reliable delay，再等 HPD assert（absent delay／T3）。不要看到第一次 assert 就寫 DPCD[^2]。
- power-on 初期會 glitch HPD 的面板，FW 要有 debounce，而且 reliable delay 與 absent delay 分開計時，後者不含前者[^2]。
- AUX 讀寫要處理 DEFER／NACK 重試；SYNC pattern 與 Manchester-II 訊框格式可以當 logic analyzer 解碼依據[^3]。
- 連結訓練失敗要分段回報（clock recovery／channel equalization／symbol lock／inter-lane alignment），不要一律降頻寬[^3]。
- 寫完 training pattern 後，先讀 0x0000E 的 TRAINING_AUX_RD_INTERVAL 並等待，再讀 link status 0x00202–0x00207[^7]。
- CR_DONE 失敗時讀 0x00206–0x00207 的 adjust request；同設定重試上限可參考公開流程的 5 次範例[^7]。
- 背光 enable 排在 video 有效之後，確認 T3+T4+T5+T6+T8 走完才亮，避免 standby 喚醒白畫面[^2]。
- 用示波器同時量 Vdd、HPD、AUX、main link 與背光 PWM，對照 T1–T18 找偏差點，不要只靠 FW log[^2][^3]。
- 送樣面板若走 eDP 2.0／UHBR，確認 FW 有 fast link training 與 reduced AUX timing 處理；8b/10b 流程不能直接套用[^6]。
- 不同面板供應商 A／B／C 各跑 cold boot 與 standby resume 循環，確認時序在兩料號都穩。

## 思考題

如果一顆面板的 `hpd-reliable-delay-ms` 設得比實際 glitch 時間短，會發生什麼事？你要用什麼量測證據去判斷這個值是設錯，而不是面板損壞？

<details>
<summary>提示</summary>

先想「HPD assert 之後 FW 立刻做什麼」。如果 reliable delay 不夠長，FW 會在 HPD 仍抖動時就開始 AUX 交易，表現會是 DEFER／NACK 或訓練失敗，而不是完全沒反應。量測上要同時抓 HPD 波形與 AUX 交易，對照第一次 AUX 讀的時刻是否落在 glitch 區間。判錯的話很容易把良品判成壞品。

</details>

## 常見問題

### HPD 抖動一定要用 debounce 嗎，不能直接多等幾毫秒？

多等幾毫秒是 debounce 的一種簡化版，但只解決「抖動」，沒解決「等多久才可靠」。`panel-edp.yaml` 把 reliable delay 與 absent delay 分開，就是因為兩者意義不同：前者是「HPD 訊號可信的時間點」，後者是「HPD 應該出現的窗口」。分開設才能對不同面板調參；混成一個固定 delay，換料就要重猜。

### AUX 回 DEFER 是不是代表面板壞了？

不是。DEFER 是「我現在忙，稍後再試」的意思，屬於正常流量控制。真正要區分的是 DEFER（可重試）與 NACK（這次交易不被接受）。把兩者都當成失敗直接放棄，會讓本來可恢復的狀況變成黑屏。

### 為什麼背光不能早一點開，反正畫面馬上就來？

因為「畫面馬上來」是 FW 的假設，不是面板的保證。video 從 scaler 開始送，到 panel 真正顯示有效內容，中間還有 T7、T8 等階段。背光提前開，panel 還沒準備好，就會看到白畫面或雜訊閃一下。對使用者來說，這就是「螢幕壞了」的第一印象。

### eDP 2.0 面板可以沿用 DP 1.4 的訓練程式嗎？

不行直接套。eDP 2.0 以 DP 2.1 為基礎，改用 128b/132b 編碼與 UHBR 速率，訓練流程與 8b/10b 不同；required 內容還包含 reduced AUX timing、enhanced framing 與接收端 fast link training[^6]。沿用舊流程常見的結果就是卡在 symbol lock 或 inter-lane alignment。

### 量時序一定要用示波器嗎，FW log 不夠嗎？

FW log 只能告訴你「程式認為發生了什麼」，不能告訴你「電氣上實際發生了什麼」。HPD glitch、AUX 交易時序、背光 PWM 與 video 的相對位置，都要靠示波器或邏輯分析儀才看得到。兩者要一起看，才能把「FW 判斷錯」與「硬體真的沒起來」分開。

## 參考資料

[^1]: VESA, "VESA Publishes Embedded DisplayPort Standard Version 1.5", 2021-10-27, https://vesa.org/featured-articles/vesa-publishes-embedded-displayport-standard-version-1-5 （官方新聞稿，公開）
[^2]: The Linux Kernel documentation, "Documentation/devicetree/bindings/display/panel/panel-edp.yaml — Probeable (via DP AUX / EDID) eDP Panels with simple poweron sequences", https://www.kernel.org/doc/Documentation/devicetree/bindings/display/panel/panel-edp.yaml （官方，公開；T1–T18 時序圖、`hpd-reliable-delay-ms`、`hpd-absent-delay-ms` 與 80 ms／200 ms 算法範例）
[^3]: Texas Instruments, "Debugging Methodology for DisplayPort/embedded DisplayPort Link Training Utilizing the Auxiliary Channel", sdaa295, https://www.ti.com/lit/an/sdaa295/sdaa295.pdf （儀器／晶片廠公開應用報告；AUX 半雙工 Manchester-II、SYNC pattern 16–32 個 logical 0、SYNC END／START、4-bit CMD、四個訓練失敗階段；頁碼待查證）
[^4]: VESA, "VESA Rolls Out Production-Ready Embedded DisplayPort Standard 1.4 for Mobile Personal Computing Devices", 2015-10-27, https://vesa.org/featured-articles/vesa-rolls-out-production-ready-embedded-displayport-standard-1-4-for-mobile-personal-computing-devices/ （官方新聞稿，公開）
[^5]: VESA / Parade Technologies, "Embedded DisplayPort (eDP) — DisplayPort Developer Conference", 2010-12-06, https://www.vesa.org/wp-content/uploads/2010/12/DisplayPort-DevCon-Presentation-eDP-Dec-2010-v3.pdf （官方簡報，公開）
[^6]: VESA, "VESA Taipei Workshop — October 2025", https://vesa.org/wp-content/uploads/2025/10/VESA-Taipei-Workshop_Oct-2025.pdf （官方簡報，公開；eDP 2.0 v1.0 於 2024-09 發布、以 DP 2.1 為基礎、128b/132b、UHBR10／13.5／20、fast link training、reduced AUX timing、enhanced framing、BER 10⁻⁹、AUX 無 AC 耦合電容／無 pull-up-down；頁碼以投影片可見號碼為準，需對照原檔）
[^7]: Intel, "DisplayPort IP User Guide — 4.3.5 DisplayPort Link Training Flow", https://www.intel.com/content/www/us/en/docs/programmable/683273/25-1/displayport-link-training-flow.html （晶片廠公開文件，公開；DPCD 0x00000–0x0000D、0x00100–0x00101、0x00102、0x00103–0x00106、0x0000E、0x00202–0x00207、0x00206–0x00207、TRAINING_AUX_RD_INTERVAL、重試 5 次降頻寬）
[^8]: The Linux Kernel documentation, "Mode Setting Helper Functions — Panel Helper Reference / drm_panel_funcs", https://www.kernel.org/doc/html/latest/gpu/drm-kms-helpers.html （官方，公開；prepare／enable／disable／unprepare 語意）
