---
title: "睡醒就黑畫面、插個塢站就閃掉？HPD 短脈衝 debounce 與抗噪狀態機的三個坑"
date: 2026-11-23
tags: [HPD, IRQ_HPD, debounce, DisplayPort, Alt Mode, DPCD, 狀態機]
level: advanced
prerequisites: ["碰一下線材就黑屏、睡醒就沒畫面？DisplayPort HPD 短脈衝與 debounce 的三個坑", "DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-23
---

## 前置知識

把 HPD（Hot Plug Detect，熱插拔偵測）想成顯示器門口的門鈴。來源端（source，也就是電腦或 host）和接收端（sink，就是螢幕）靠這條線互相通知「我來了」「我走了」「我有事跟你說」。

門鈴有兩種按法。一種是長按，代表真的有人上門或離開，規格叫 long pulse（長脈衝），意思是連接狀態變了。另一種是短短按一下，代表屋裡的人想提醒外面「我有事要報告」，規格叫 short pulse（短脈衝），也叫 IRQ_HPD（中斷請求熱插拔）。最典型的用途是 MST（Multi-Stream Transport，多串流傳輸）的 sideband 事件通知。[^1]

新手最常犯的錯，就是把這兩種按法當成同一件事。short pulse 一來就當成「有人拔線了」，二話不說把連結（link）拆掉重訓，畫面自然閃一下。host 只是禮貌問一句「你有事嗎」，你卻直接把門摔上，這不是敬業，是沒聽懂對方在講什麼。

第二個坑是 debounce（去抖動）。收到門鈴不要立刻衝去開門，先等一下確認不是有人惡作劇亂按。但「等一下」不是全部。等完還要比對：狀態到底有沒有真的變？只等不比對，等於把判斷權交給運氣。

第三個坑更隱晦。USB-C 的 DP Alt Mode（交替模式）根本沒有實體 HPD 脈衝，事件是藏在 VDO（Vendor Defined Object，廠商定義物件）的位元裡傳過來的。你只盯著實體 HPD 腳，這一路事件永遠接不到。[^2]

這篇要講的，就是把 HPD 狀態機拆成「事件分類、debounce 判據、事件來源」三條線，一條一條修好。

## 技術核心

HPD 狀態機是接收端（sink）韌體用來分類、過濾、回報熱插拔事件的狀態機制。它要做三件事：分清楚 long pulse 和 short pulse、debounce 等完還要比對 capabilities（能力）、把 Alt Mode 的 VDO 事件也接進來。

先看整個狀態機長什麼樣子。

```mermaid
%% 圖：HPD 狀態機（long/short pulse 分流與 debounce 比對）
stateDiagram-v2
    [*] --> IDLE
    IDLE --> DEBOUNCE: long pulse（replug）
    IDLE --> IDLE: short pulse（IRQ，記密度計數）
    DEBOUNCE --> ASSERTED: delay 到期且 capabilities 改變
    DEBOUNCE --> DEASSERTED: delay 到期但狀態不變
    ASSERTED --> IDLE: host 處理完
    DEASSERTED --> IDLE: 回到 IDLE
```

圖 1．HPD 狀態機（依公開 hotplug 文件與 AMD patch 推演）

再看 short pulse 的正確處理時序。關鍵是最後那行：不拆 link、不重訓。

```mermaid
%% 圖：short pulse（IRQ_HPD）正確處理時序
sequenceDiagram
    participant Host as 來源端（host）
    participant Sink as 接收端（sink）
    Host->>Sink: AUX 讀 DPCD（問：有事嗎）
    Sink-->>Host: short pulse（IRQ_HPD，我有事）
    Host->>Sink: AUX 讀 IRQ 狀態與 MST sideband
    Sink-->>Host: 回報事件內容
    Note over Sink: 不拆 link、不重訓
```

圖 2．short pulse 正確處理時序（依公開 hotplug 文件推演）

表 1 把三種事件和該有的動作整理在一起，這是整篇文章的地圖。

表 1．HPD 事件分類與處理對照（依公開規格推演）

| 事件 | 語意 | sink 端動作 | 是否拆 link |
|---|---|---|---|
| long pulse | 連接狀態改變（插入／拔出） | 進入 debounce，到期比對 capabilities | 比對有變才放行 |
| short pulse（IRQ_HPD） | sink 有事件通知 source（常見為 MST） | 記事件與密度計數，通知上層 | 否 |
| Alt Mode VDO IRQ | Alt Mode 路徑的事件（無實體 pulse） | 依 replug／IRQ flag 導回狀態機 | 看 flag |

### 事件分類：long pulse 進 debounce，short pulse 只記事件

Linux kernel 官方 hotplug 文件寫得很清楚：short pulse 和 MST device 混在一起會讓 hotplug 處理變複雜，driver 用 `intel_dp_hpd_pulse()` 分開處理 DP short pulses 和 DP MST long pulses，非 MST 的 long pulse 才走一般 hotplug 流程。[^1]

sink 端 FW 如果把 short pulse 也當成 replug，就會在 host 只是問「你有事嗎」的時候拆 link 重訓。修正原則很簡單：long pulse 才進 debounce，short pulse 只記事件和密度計數，不碰 link。

### debounce 判據：等完還要比對 capabilities

AMD 公開的 driver patch（`hpd_debounce_delay_ms`）講到一個關鍵：有些 DP SST（Single-Stream Transport，單串流傳輸）sink 在進出省電時會產生短暫的 disconnect→reconnect HPD toggle，用 debounce delay 過濾；delay 內的 toggle，driver 會比較 sink capabilities，只有改變了才允許 hotplug event。[^3]

這句話是重點。debounce 不是單純「等多久」，而是「等完之後確認狀態真的變了」。只做固定 delay、不做比對，等於擲骰子：delay 設 1500 ms（patch 提到的常見值）會讓真插拔慢 1.5 秒，設太短又擋不住省電 toggle。[^3]

實作上，我們讀 DPCD（DisplayPort Configuration Data，DisplayPort 設定資料）的 revision 當作 capabilities 指紋。DPCD 0x00000 起是 DPCD Revision，屬公開定義的 offset。[^4]

表 2．DPCD capabilities 指紋讀取（公開定義部分）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0x00000 | 1 byte | DPCD Revision | 當作 capabilities 指紋的一環 | 讀失敗回 0xFF |

> **待查證**：DPCD revision 與 Link/Bandwidth capability 的精確 byte offset 與逐位元定義，需對照 VESA DisplayPort Standard 2.1b 全文（會員／NDA）。此處只引用公開可得的 offset 描述，逐位元定義待查證。

### storm 自我節流：別把 host 的計數推過 threshold

Linux kernel 的 storm 偵測規則是：在 `HPD_STORM_DETECT_PERIOD` 內，long IRQ 計 +10、short IRQ 計 +1，超過 `hpd_storm_threshold`（預設 `HPD_STORM_DEFAULT_THRESHOLD`）就標成 `HPD_MARK_DISABLED`，先關掉 IRQ 再重新啟用。官方文件還特別說：short IRQ storm 自然會由 DP MST 的 sideband 互動造成，所以 short IRQ 偵測只在「不支援 DP MST 的系統」才啟用。[^1]

sink 端如果因為 debounce 沒做好而不斷發 short pulse，等於自己把 host 的 storm 計數往上推，最後被 host 關掉 HPD，形成「越想通知、越被靜音」的死循環。所以 sink 端要自我節流：觀測窗口內的 short pulse 密度要封頂。

> **注意**：下面程式碼的 `HPD_STORM_WINDOW_MS = 100`、`HPD_SHORT_STORM_LIMIT = 10` 是本文示意參數，不是任何公開規格定義，需依實際 host 行為調整。

### Alt Mode VDO 事件補線

公開的 Qualcomm patch 指出：DP 標準定義 IRQ 事件用來通知 source 關於 sink 端事件，MST 事件就是走這條；而在 USB-C DP Alt Mode 沒有實際 HPD pulse，事件是透過 Alt Mode VDO 的位元承載（patch 新增 `DRM_CONNECTOR_OOB_DP_IRQ_HPD`、`DRM_CONNECTOR_OOB_DP_REPLUG` 兩個 flag）。[^2]

sink 端 FW 若只接實體 HPD GPIO 中斷，Alt Mode 路徑的事件就整路漏掉。修正方式是把 VDO 的 replug／IRQ flag 導回同一個狀態機。

### 狀態機骨架（示意）

以下程式碼是狀態機骨架。Scaler 暫存器地址與 Macro 名稱為示意，非實際晶片規格；DPCD offset 屬公開規格定義，附來源。[^4]

```c
/* HPD 狀態機：short pulse（IRQ）與 long pulse（replug）分開處理 */
/* 注意：以下 Scaler_Read/Write_Register_Byte 與 REG_HPD_* 均為
 * 示意 Macro 與示意地址，非實際晶片規格，需對照手上 NDA SDK。 */

#define HPD_DEBOUNCE_MS        1500  /* 常見值，來自公開 AMD driver patch 討論 */
#define HPD_STORM_WINDOW_MS    100   /* 示意：觀測窗口，非規格強制值 */
#define HPD_SHORT_STORM_LIMIT  10    /* 示意：short pulse 密度上限 */

/* 公開規格定義：DPCD 0x00000 為 DPCD Revision（VESA DP 標準，見來源）。
 * 此處只讀 revision 當作 capabilities 指紋的一環。 */
#define DPCD_REVISION          0x00000UL

typedef enum {
    HPD_ST_IDLE = 0,
    HPD_ST_DEBOUNCE,
    HPD_ST_ASSERTED,
    HPD_ST_DEASSERTED,
} hpd_state_t;

typedef struct {
    hpd_state_t state;
    uint32_t    debounce_start_ms;
    uint8_t     last_dpcd_rev;      /* capabilities 指紋：DPCD revision */
    uint8_t     short_count;
    uint32_t    storm_start_ms;
    bool        vdo_irq_pending;    /* USB-C Alt Mode VDO Attention */
} hpd_ctx_t;

static hpd_ctx_t g_hpd;

/* 示意：讀 DPCD revision，公開 offset 0x00000，走 AUX channel */
static uint8_t hpd_read_dpcd_rev(void)
{
    uint8_t rev = 0;

    /* AUX read：DPCD_REVISION，1 byte。AUX 交易時序屬公開規格，
     * 但此處封裝函式為示意，需對照 scaler SDK 的 AUX 引擎操作。 */
    if (scaler_aux_read_byte(DPCD_REVISION, &rev) != 0)
        return 0xFF;   /* 讀失敗當作「指紋未知」，不放行 hotplug */
    return rev;
}

/* long pulse：連接狀態真的改變，立即進入 debounce */
void hpd_on_long_pulse(uint32_t now_ms)
{
    g_hpd.state = HPD_ST_DEBOUNCE;
    g_hpd.debounce_start_ms = now_ms;
}

/* short pulse：IRQ_HPD，不拆 link，只記事件並做 storm 計數 */
void hpd_on_short_pulse(uint32_t now_ms)
{
    if ((now_ms - g_hpd.storm_start_ms) > HPD_STORM_WINDOW_MS) {
        g_hpd.storm_start_ms = now_ms;
        g_hpd.short_count = 0;
    }
    if (++g_hpd.short_count > HPD_SHORT_STORM_LIMIT) {
        /* 密度過高：標記為疑似 storm，回報 host 前先過濾，
         * 避免自己把 host 的 storm 計數推過 threshold。 */
        g_hpd.short_count = HPD_SHORT_STORM_LIMIT;
        return;
    }
    g_hpd.vdo_irq_pending = true;   /* 通知上層去處理 MST/Alt Mode 事件 */
}

/* USB-C Alt Mode：事件走 VDO 位元，不是實體 HPD 腳 */
void hpd_on_altmode_vdo_irq(uint8_t replug_flag)
{
    if (replug_flag)
        hpd_on_long_pulse(get_tick_ms());
    else
        hpd_on_short_pulse(get_tick_ms());
}

/* 主迴圈週期呼叫：debounce 到期後「比對 capabilities」才放行 */
void hpd_task(uint32_t now_ms)
{
    uint8_t cur_rev;

    if (g_hpd.state != HPD_ST_DEBOUNCE)
        return;
    if ((now_ms - g_hpd.debounce_start_ms) < HPD_DEBOUNCE_MS)
        return;

    cur_rev = hpd_read_dpcd_rev();
    if (cur_rev == 0xFF)
        return;   /* 讀失敗，繼續等，不放行 */

    if (cur_rev != g_hpd.last_dpcd_rev) {
        /* capabilities 真的變了，才發 hotplug 給 host */
        g_hpd.last_dpcd_rev = cur_rev;
        g_hpd.state = HPD_ST_ASSERTED;
        scaler_assert_hpd_irq();   /* 示意 Macro：觸發 HPD 中斷 */
    } else {
        /* 只是省電 toggle，狀態沒變，回到 idle，不驚動 host */
        g_hpd.state = HPD_ST_DEASSERTED;
    }
}
```

### DDC/CI 除錯：已查證與示意要分開

除錯時常會順手用 DDC/CI 讀 MCCS VCP 確認 sink 還活著。這段要分清楚哪些是公開定義、哪些是示意。

- 已查證：DDC/CI 的主機位址 `0x37`、EDID 透過 `0x50` 讀取，屬公開定義（ddcutil 官方文件）。MCCS VCP code 也屬公開定義。[^5]
- 示意：下面 `ddcci_read_vcp()` 的封裝、超時值、重試次數都是示意，不是公開規格強制值。

```c
/* 已查證：DDC/CI slave address 0x37（公開定義） */
#define DDCI_SLAVE_ADDR  0x37
/* 示意：超時與重試為實作選擇，非規格值 */
#define DDCI_RETRY       3

/* 示意函式：讀 MCCS VCP，封裝方式依 scaler SDK，非公開規格 */
int ddcci_read_vcp(uint8_t vcp_code, uint16_t *out)
{
    int retry;

    for (retry = 0; retry < DDCI_RETRY; retry++) {
        if (scaler_i2c_xfer(DDCI_SLAVE_ADDR, vcp_code, out) == 0)
            return 0;
    }
    return -1;   /* 讀失敗：可能是 HPD storm 期間 host 已停止通訊 */
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠 ODM 機種在 DVT 階段跑 DP 輸入的 sleep/wake 與 hot-plug 壓力測試，出現間歇性黑畫面：host 進入省電再喚醒時，螢幕約有 1/20 機率不復畫，OS 顯示「無訊號」，但實體線沒動過。產線端也回報少數客退（RMA）機台在插上某個擴充塢（dock）後，畫面會閃一下再黑掉，拔掉重插才恢復。

除錯方向不是先怪面板，而是先看 HPD 腳的波形。用示波器量到的現象是：黑畫面當下，HPD 腳出現一連串寬度很短的脈衝（short pulse，IRQ_HPD），而不是一個乾淨的 long pulse（replug）。host 端 driver 把這串短脈衝當成 sink 端事件，反覆去讀 DPCD 與重訓連結；某 GPU 平台 A 的 host driver 甚至因為短脈衝密度過高，觸發了 IRQ storm 抑制機制，直接把這條 HPD pin 關掉一段時間，結果真正插拔事件也被吃掉，看起來就像「畫面死掉」。

另一台某 GPU 平台 B 走 USB-C DP Alt Mode，問題更隱晦：Alt Mode 路徑上沒有實體 HPD pulse，事件是透過 Alt Mode VDO 的位元傳遞，sink 端 FW 只監控實體 HPD 腳，根本沒處理 VDO Attention，所以 host 發來的 IRQ 事件永遠得不到回應。

三個痛點整理：

1. short pulse（IRQ_HPD）與 long pulse（replug）在 sink 端沒有分開處理，全部當成同一種「拔插」。
2. debounce 用固定 delay，短了擋不住噪音，長了讓真插拔反應遲鈍；而且沒有「比較 sink capabilities 是否真的改變」這個條件。
3. USB-C Alt Mode 的事件走 VDO 位元，不是實體 HPD 腳，狀態機漏了這一路。

協定層分析很直接：不是硬體壞，是 sink 端 HPD 狀態機的「事件分類＋debounce 判據＋事件來源」三件事都沒做對。把 IRQ 當 replug、debounce 只等不比對、只認 GPIO 不認 VDO，三個都踩到，難怪 sleep/wake 壓力測試一跑就出事。

## 新人避坑指南

第一，先分波形再改程式。示波器量 HPD 腳，確認 short pulse（IRQ）與 long pulse（replug）的寬度與密度，不要看到抖動就當拔插。這是除錯的第一步，跳過這步後面都是猜。

第二，debounce 一定要「等完再比對」。delay 到期後讀 DPCD revision 或其他 capabilities 指紋，狀態沒變就不要發 hotplug。只等不比對是常見錯誤，而且是最容易在省電 toggle 場景翻車的錯誤。

第三，short pulse 做密度計數，不要讓它無上限往上送。host 端 storm 閾值（long +10、short +1）是公開行為，sink 端要自我節流。[^1]

第四，USB-C Alt Mode 單獨測。確認 VDO Attention／IRQ 事件有被 FW 處理，不能只測實體 HPD GPIO。很多機種是在塢站場景才出事，實驗室裡用普通 DP 線測一輩子也測不到。

第五，interop matrix 要含 dock。某 GPU 平台 A/B/C 各測一輪，加上不同 cable 與 dock，sleep/wake 至少 100 次循環。100 次是這次的測試規劃數字，不是規格要求。

第六，壓力測試加「省電 toggle 注入」。用訊號產生器或 FW hook 模擬短 disconnect→reconnect，驗證 debounce 不會誤放行也不會漏掉真插拔。

第七，量產端把 HPD 狀態機的 short_count、storm 旗標、VDO IRQ 計數放進 debug log，客退分析才有 traceability。沒有 log 的客退分析，就是大家坐在會議室裡互相猜。

> **提示**：DDC/CI 的 `0x37`、EDID 的 `0x50` 是公開定義的 I2C 位址，可以放心用；但 scaler 的 AUX 引擎封裝、`scaler_assert_hpd_irq()` 這種 Macro 是示意，要對照手上的 NDA SDK，不要直接抄到正式程式。[^5]

## 思考題

某個 sink 在 host 完全不支援 MST 的系統上，把 short pulse 的密度計數關掉了，理由是「short IRQ storm 只在非 MST 系統才偵測，我們是 MST sink，所以不用管」。這個推論哪裡錯了？提示：回去看 storm 偵測是 host 端還是 sink 端的行為，以及「不支援 DP MST 的系統」這句話的主詞是誰。[^1]

<details>
<summary>參考思路</summary>

storm 偵測是 host 端 driver 的行為，不是 sink 端。「short IRQ storm 只在非 MST 系統才啟用」講的是 host 端系統是否支援 DP MST，不是 sink 自己是不是 MST sink。sink 端無上限發 short pulse，照樣會把 host 的 storm 計數推過 threshold，被 host 關掉 HPD。所以 sink 端的自我節流不能省。

</details>

## 常見問題

### short pulse 和 long pulse 到底差在哪？一定要分開嗎？

long pulse 代表連接狀態真的變了（插入或拔出），short pulse（IRQ_HPD）只是 sink 通知 source「我有事」，最常見是 MST sideband 事件。一定要分開。把 short pulse 當 replug，host 只是問一句話你就拆 link 重訓，畫面會閃；反過來把 long pulse 當 short pulse，真插拔反而沒處理。[^1]

### debounce delay 設 1500 ms 就對了嗎？

不對。1500 ms 是公開 patch 討論提到的常見值，不是規格強制值。[^3] 重點不是 delay 數字，而是 delay 到期後要比對 capabilities：狀態真的變了才放行。只等不比對，delay 設多少都是在賭。最佳值要實測決定。

### 我們是 USB-C Alt Mode 機種，只測實體 HPD GPIO 夠不夠？

不夠。Alt Mode 沒有實體 HPD pulse，事件走 VDO 位元。FW 若只接 GPIO 中斷，這一路事件整路漏掉。[^2] 要把 VDO 的 replug／IRQ flag 導回同一個狀態機，並且在塢站場景單獨驗證。

### DPCD revision 當 capabilities 指紋可靠嗎？

它是指紋的一環，不是全部。DPCD 0x00000 的 revision 是公開定義的 offset，讀得到、比對快，但真正的 Link/Bandwidth capability 定義在別的欄位，精確 offset 與逐位元定義要對照 VESA DP 2.1b 全文（會員／NDA）。[^4] 量產前建議把關鍵 capability 一起納入比對，別只靠 revision。

## 參考資料

1. VESA / DisplayPort 官方 FAQ — DP 2.1b（2025 年 1 月發布）、HPD/Attention、LTTPR、128b/132b 與 8b/10b overhead、DP 2.1b 最低需求：https://www.displayport.org/faq/ （官方）
2. The Linux Kernel Documentation — Hotplug：HPD long/short pulse 語意、`intel_dp_hpd_pulse()` 分流、IRQ storm 偵測機制：https://docs.kernel.org/gpu/intel-display/hotplug.html （官方）
3. Linux kernel 原始碼 — `drivers/gpu/drm/i915/display/intel_hotplug.c`：`long_hpd_pin_mask`／`short_hpd_pin_mask` 分流、`intel_hpd_irq_storm_detect()`：https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/i915/display/intel_hotplug.c （官方原始碼）
4. AMD graphics mailing list — `[PATCH v3] drm/amd/display: unify HDMI/DVI/DP SST HPD debounce delay`：`hpd_debounce_delay_ms`、1500 ms 常見值、debounce 內比較 sink capabilities：https://lists.freedesktop.org/archives/amd-gfx/2026-July/148697.html （公開 mailing list）
5. Qualcomm / Linux kernel patch — `[v1] drm: handle IRQ_HPD events correctly`：USB-C DP Alt Mode 無實體 HPD pulse、事件走 VDO 位元、`DRM_CONNECTOR_OOB_DP_IRQ_HPD`／`DRM_CONNECTOR_OOB_DP_REPLUG`：https://patchew.org/linux/20260416-hpd-irq-events-v1-0-1ab1f1cfb2b2@oss.qualcomm.com/20260416-hpd-irq-events-v1-1-1ab1f1cfb2b2@oss.qualcomm.com/ （公開 mailing list）
6. ddcutil 官方文件 — DDC/CI 0x37、EDID 0x50、MCCS VCP 公開定義：https://www.ddcutil.com/ （官方）

[^1]: The Linux Kernel Documentation, Hotplug, HPD long/short pulse 與 IRQ storm 偵測章節, https://docs.kernel.org/gpu/intel-display/hotplug.html （官方；公開網頁，PDF 頁碼：待查證）
[^2]: Qualcomm, `[v1] drm: handle IRQ_HPD events correctly`, patch 說明與 flag 定義, https://patchew.org/linux/20260416-hpd-irq-events-v1-0-1ab1f1cfb2b2@oss.qualcomm.com/20260416-hpd-irq-events-v1-1-1ab1f1cfb2b2@oss.qualcomm.com/ （公開 mailing list；PDF 頁碼：待查證）
[^3]: AMD graphics mailing list, `[PATCH v3] drm/amd/display: unify HDMI/DVI/DP SST HPD debounce delay`, commit message, https://lists.freedesktop.org/archives/amd-gfx/2026-July/148697.html （公開 mailing list；PDF 頁碼：待查證）
[^4]: VESA, DisplayPort Standard 2.1b, DPCD Revision 定義（會員／NDA）；公開 offset 描述見 https://www.displayport.org/faq/ （官方；PDF 頁碼：待查證）
[^5]: ddcutil, 官方文件, DDC/CI 0x37 與 EDID 0x50 定義, https://www.ddcutil.com/ （官方；公開網頁，PDF 頁碼：待查證）
