---
title: "reset halt 連不上、IDCODE 報錯、SWD 沒 ACK？ARM scaler bring-up 的 JTAG/SWD 三個坑"
date: 2026-11-28
tags: [JTAG, SWD, CMSIS-DAP, OpenOCD, CoreSight, bring-up, 除錯工具]
level: intermediate
prerequisites: ["Scaler FW 架構（MCU core、ISR、task loop/RTOS）通論", "示波器量 power sequence、HPD、PWM 實戰"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-28
---

## 前置知識

除錯器接不上晶片，新手第一反應通常是「板子壞了」或「韌體掛了」。先別急著換料。JTAG／SWD 連線是一條從除錯器到 CPU 核心的鏈，任何一環沒對齊，上層看到的都是同一句「連不上」。

用個類比。除錯器（debug probe）像一支萬用鑰匙，目標板上的 CoreSight DAP（Debug Access Port，除錯存取埠）像門鎖。萬用鑰匙有兩組齒：一組是 5 線的 JTAG（Joint Test Action Group），一組是 2 線的 SWD（Serial Wire Debug）。同一把鎖通常只認其中一組，不是兩組同時插[^1]。你拿 JTAG 的齒去轉只認 SWD 的鎖，鎖不會動，也不會告訴你「你插錯孔」，它只是沒反應。

CMSIS-DAP 是這把鑰匙的韌體協定：跑在除錯器裡，一頭經 USB 連到主機，一頭進到目標的 DAP[^1]。OpenOCD 則是主機上的指揮，用 `adapter driver` 選除錯器、用 `transport` 決定走 JTAG 還是 SWD[^2]。所以「連不上」要先問三件事：指揮選對 transport 了嗎？重置訊號有沒有把門鎖一起關掉？SWDIO 這條雙向線的方向控制對不對？

這三件事，剛好對應三種最常見的失敗長相。

## 技術核心

一句話定義：**JTAG／SWD 連線失敗，多數不是目標晶片壞，而是除錯器端設定與板級接法沒對齊。** 排除順序永遠是 transport → reset → 訊號準位，由軟體層往硬體層走，不要一上來就量波形。

先看整條鏈與三個卡點（圖 1）。除錯器設定、transport、reset 訊號、SWDIO 方向，任何一層錯，上層都只看到「沒有 ACK」或「IDCODE 不符」。

```mermaid
%% 圖：JTAG/SWD 連線鏈與三個常見卡點
flowchart LR
    A[OpenOCD 主機端] --> B[adapter driver]
    B --> C{transport select}
    C -->|JTAG| D[jtag arp_init 掃描 IDCODE]
    C -->|SWD| E[SWD 讀 IDCODE]
    D --> F[CoreSight DAP]
    E --> F
    F --> G[reset halt 停在 reset vector]
    B -.卡點1: transport 選錯.-> C
    F -.卡點2: SRST gating.-> G
    E -.卡點3: SWDIO 方向/電壓.-> F
```

圖 1．JTAG/SWD 連線鏈與三個常見卡點（資料來源：OpenOCD User's Guide 8、9 章[^1][^3]）

三個卡點的症狀與對應手段先給一張地圖（表 1），後面再逐欄拆。

表 1．三種連線失敗症狀與對應根因、手段（資料來源：OpenOCD User's Guide 8、9 章[^1][^3]）

| 症狀 | 卡點 | 根因 | 手段 |
|---|---|---|---|
| `jtag arp_init` 報 IDCODE 不符 | 1 | 板子接 2-pin SWD，設定還停在 JTAG scan chain | `transport select swd` |
| `reset halt` 失敗、CPU 不停 | 2 | `srst_gates_jtag` 預設值 gate 住通訊，或 debounce 讓脈衝太短 | `reset_config` 照接法宣告＋時序標定 |
| SWD 完全沒有 ACK | 3 | SWDIO 方向／I/O 電壓錯，或多送 clock edge | `adapter gpio` 方向控制＋電壓對齊 |

### 卡點一：transport 選錯，拿 JTAG 的鑰匙開 SWD 的鎖

CMSIS-DAP 存取 CoreSight DAP 時，一個 device 的 DAP 通常是 5-pin JTAG 或 2-pin SWD 二選一[^1]。OpenOCD 用 `adapter driver` 選除錯器，`adapter list` 會列出該 driver 支援的 transport；例如 `ftdi { jtag swd }` 代表 FTDI driver 同時支援兩種[^2]。

根因很單純：設定檔宣告的 transport 跟硬體實際接法不一致。板子接的是 2-pin SWD，OpenOCD 卻還在跑 `jtag arp_init`，用 TMS／TCK／TDI／TDO 四線驗證 IDCODE 與指令暫存器長度，找不到 TAP 是理所當然的[^3]。

> 提示：`adapter list` 是第一步，不是最後一步。先確認 driver 支援你要的 transport，再改 `transport select`。CMSIS-DAP v2 走 `usb_bulk`，v1 的 HID 路徑已淘汰[^1]。

### 卡點二：SRST／TRST gating 與 reset 時序

OpenOCD 把 reset 分成三類：SRST（系統重置，硬體訊號，效果等同按 RESET 鈕）、TRST（只重置 JTAG TAP controller）、emulation reset（經 JTAG 指令重置）[^3]。`reset halt` 要的是「先壓住 SRST，再經 TRST 重置 TAP，然後在 reset vector 第一指令前 halt CPU」。

```mermaid
%% 圖：reset halt 的 SRST／TRST 順序
sequenceDiagram
    participant O as OpenOCD
    participant P as 除錯器
    participant T as 目標 TAP/CPU
    O->>P: assert SRST
    P->>T: 系統重置壓住
    O->>P: assert TRST
    P->>T: TAP controller 重置
    O->>P: deassert SRST
    P->>T: CPU 從 reset vector 啟動
    O->>T: halt 在第一指令前
    T-->>O: halt ACK
```

圖 2．`reset halt` 的 SRST／TRST 順序（資料來源：OpenOCD User's Guide 9.1、9.4[^3]）

根因二：`reset_config` 沒照實際接法宣告。預設 `srst_gates_jtag` 表示 SRST assert 期間 JTAG 通訊被 gate；若 reset 電路有 RC delay 或 reset supervisor 讓 SRST 遲遲不放，或按鈕 debounce 讓脈衝太短，`reset halt` 就會失敗。OpenOCD 文件列出幾種常見問題：訊號沒接、SRST 與 TRST 被短路在一起、時序需要額外延遲、drive type（open-drain vs push-pull）不符[^4]。對應手段是 `reset_config` 的 signals／combination／gates／connect_type 參數，加上 `adapter srst pulse_width`、`adapter srst delay`、`jtag_ntrst_assert_width`、`jtag_ntrst_delay`[^5]。

### 卡點三：SWDIO 雙向控制與 I/O 電壓

SWD 的 SWDIO 是雙向訊號，這是它跟 JTAG 單向線最不一樣的地方。OpenOCD 的 `adapter gpio` 可定義 `swdio`、`swclk`、`swdio_dir`（緩衝器方向控制），並設定 push-pull／open-drain／open-source 驅動模式與 pull-up／pull-down；`swdio_dir` 的初始狀態由 `swdio` 推導而來，不能單獨設[^2]。FTDI driver 要支援 SWD 必須定義 `SWD_EN` 訊號，選 SWD 時設為 1，把 SWDIO 導到資料輸入；`SWDIO_OE` 則控制何時驅動 SWDIO、何時保持 Hi-Z[^6]。

根因三：方向控制或電壓準位錯。用 `linuxspidev` 以全雙工 SPI 模擬 SWD 時，官方文件要求 MOSI 與 MISO 之間串 1K 電阻、MISO 接目標 SWDIO，且 host 與 target 用相同 I/O 電壓；SPI idle 不是 low 會多送一個 clock edge，讓 host 與 target 差一個 clock；目標若把 SWDIO／SWCLK 拉高，還要加 10K 下拉電阻[^6]。CMSIS-DAP 另有 `cmsis-dap quirk`，處理「切換序列前先斷線重連」與「抑制 packet pipelining」兩種已知 adapter 怪癖[^2]。

### 把三個卡點收斂成設定檔

下面是除錯器端的 OpenOCD 設定（Tcl，公開工具設定，不是晶片暫存器）。語法出自 OpenOCD User's Guide 8、9 章；GPIO 編號與 reset 接法要照實際 schematic 調整。`transport select` 的確切語法隨版本差異（待查證，對照手上 OpenOCD 版本的 User's Guide）。

```tcl
# interface：CMSIS-DAP v2，走 USB bulk（v1 HID 已淘汰）
adapter driver cmsis-dap
cmsis-dap backend usb_bulk
adapter speed 2000

# transport 必須與硬體接法一致；此板接 2-pin SWD
transport select swd

# SWDIO／SWCLK GPIO 映射（依實際 schematic 調整編號）
adapter gpio swdio 2 -pull-up
adapter gpio swclk 3

# 板子只接 SRST、沒接 TRST；SRST 有按鈕 debounce，通訊期間不 gate
reset_config srst_only srst_nogate
adapter srst pulse_width 10
adapter srst delay 100
```

scaler 端的 debug pin mux 屬廠商專屬暫存器，需對照手上的 NDA datasheet。下列位址與 Macro 全是示意，不可當成真實 RTD／Novatek／MStar 規格。

```c
/* 示意地址，非實際晶片規格；需對照 scaler NDA datasheet 的 pin mux / debug 章節 */
#define DBG_PINMUX_CTRL   ((volatile uint32_t *)0x4000A000u)  /* 示意地址 */
#define DBG_SWCLK_SEL     (1u << 0)  /* 示意欄位 */
#define DBG_SWDIO_SEL     (1u << 1)  /* 示意欄位 */
#define DBG_PULLUP_EN     (1u << 4)  /* 示意欄位 */

/* 示意 Macro，非實際晶片規格 */
static inline void dbg_reg_rmw(volatile uint32_t *reg, uint32_t clr, uint32_t set)
{
    uint32_t v = *reg;
    v &= ~clr;
    v |= set;
    *reg = v;
}

void dbg_swd_pin_init(void)
{
    /* SWCLK／SWDIO 切到 debug 功能並啟用 pull-up */
    dbg_reg_rmw(DBG_PINMUX_CTRL,
                (uint32_t)(DBG_SWCLK_SEL | DBG_SWDIO_SEL),
                (uint32_t)(DBG_SWCLK_SEL | DBG_SWDIO_SEL | DBG_PULLUP_EN));
}
```

JTAG→SWD 切換序列由 CMSIS-DAP 的 Common SWD/JTAG 群 SWJ 命令送出；未實作的命令回 0xFF[^7]。下面的 Command-ID 與位元樣式都是概念示意，精確值待查證（對照 CMSIS-DAP v2.1.1「Common SWD/JTAG Commands」與 ARM ADIv5／ADIv6 規格）。

```c
/* 概念示意：CMSIS-DAP DAP_SWJ_SEQUENCE 命令格式與 Command-ID 待查證
 * 需對照 CMSIS-DAP v2.1.1「Common SWD/JTAG Commands」與 ARM ADIv5/ADIv6 規格 */
/* 示意 Macro，非實際晶片規格 */
#define DAP_SWJ_SEQUENCE_CMD  0x00u  /* 示意 Command-ID，待查證 */

void dap_switch_jtag_to_swd(void)
{
    /* 送出 JTAG→SWD 切換位元序列（精確位元樣式待查證 ADIv5/ADIv6） */
    uint8_t tx[] = { DAP_SWJ_SEQUENCE_CMD, /* sequence_len, data ... */ };
    (void)tx;
    /* dap_xfer(tx, sizeof(tx));  示意，非實際 API */
}
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

DVT 階段，一款含 ARM core 的 scaler SoC monitor 正在 bring-up。除錯板用 CMSIS-DAP v2 除錯器接上 10-pin SWD header，OpenOCD 下 `reset halt` 連不上 CoreSight DAP，`jtag arp_init` 報 IDCODE 不符，運氣好一點時 SWD 完全沒有 ACK。產線只能靠 UART log 間接推測，bring-up 卡住，UPH 被拖慢。

ME 說是 reset 電路，PE 說是韌體把 debug port 關了，兩邊各執一詞。這種時候別猜，照圖 1 的鏈一層一層往下砍。

第一層先砍 transport。拿示波器看接腳，板上實際只接了 SWCLK／SWDIO 兩線，但設定檔還留著上一版 JTAG 板的 `jtag arp_init`。光改這一行，`jtag arp_init` 的 IDCODE 錯誤就消失一半。

第二層砍 reset。改完 transport 後 `reset halt` 還是偶發失敗，尤其冷開機第一次。量 SRST 才發現按鈕 debounce 讓脈衝太短，加上預設 `srst_gates_jtag` 在 SRST assert 期間把通訊 gate 住。改成 `reset_config srst_only srst_nogate`，再用 `adapter srst pulse_width`／`adapter srst delay` 把實測值填進去，冷開機第一次也穩了。

第三層砍訊號準位。換到另一批除錯板後 SWD 又沒 ACK。這批用 `linuxspidev` 以 SPI 模擬 SWD，MOSI／MISO 之間少了 1K 串阻，SPI idle 不是 low 多送一個 clock edge，host 與 target 的 I/O 電壓還差一階。補料、改 idle、對齊電壓，ACK 才回來[^6]。

三層砍完，bring-up 從「靠 UART log 猜」變成「除錯器直接停在第一指令」。教訓很便宜：連不上先砍設定，再砍 reset，最後才砍硬體，順序反了就是白忙。

## 新人避坑指南

1. 先確認 transport：板子接 JTAG 還是 SWD？`adapter list` 看 driver 是否支援該 transport，設定檔 `transport select` 跟著改。
2. 選對 adapter driver 與 backend：CMSIS-DAP v2 用 `usb_bulk`（v1 HID 已淘汰）；J-Link 同時支援 JTAG／SWD，可用 `jlink hwstatus` 讀目標電壓與接腳狀態交叉驗證[^2]。
3. 照 schematic 宣告 reset：`reset_config` 的 signals／combination／gates／connect_type 逐項對；SRST 沒接就寫 `srst_only` 或 `none`，別讓預設 `srst_gates_jtag` 卡住通訊[^4]。
4. 調整 reset 時序：`adapter srst pulse_width`、`adapter srst delay`、`jtag_ntrst_assert_width`、`jtag_ntrst_delay` 依 reset 電路 RC／debounce 實測值設定[^5]。
5. 檢查 SWDIO 方向與電壓：`adapter gpio swdio/swclk/swdio_dir` 的 drive mode 與 pull 是否正確；host 與 target I/O 電壓要一致。用 SPI 模擬 SWD 時確認 1K 串阻、SPI mode 與 10K 下拉[^6]。
6. 遇到怪癖先開 `cmsis-dap quirk`，再考慮換 driver（例如 ST-LINK 新 API 直接存取 ADIv5 DAP）[^2]。
7. 用示波器或 logic analyzer 量 SWCLK／SWDIO／SRST，確認沒有額外 clock edge、SWDIO 沒有被拉死、SRST 脈寬符合規格。
8. 量產板保留 UART log 備援，debug 連不上時仍能讀取開機狀態，避免 bring-up 完全盲測。

> 注意：scaler 的 debug pin mux 暫存器是廠商專屬，屬 NDA 範圍。上面的 C 程式碼全是示意，千萬不要拿去當真實暫存器用；要寫進 FW 前，先跟手上那版的 datasheet 逐位核對。

## 思考題

你的板子接的是 2-pin SWD，但 OpenOCD log 出現 `jtag arp_init failed`。請查 OpenOCD User's Guide 8.1 與 9.4，回答：為什麼 `transport select` 要改成 `swd`？又為什麼 `reset_config` 的 `srst_gates_jtag` 可能讓 `reset halt` 失敗？把兩個答案各自寫成一句話，再對照本文圖 1 檢查你有沒有漏掉中間那一層。

## 常見問題

### CMSIS-DAP v1 跟 v2 差在哪？一定要用 v2 嗎？

CMSIS-DAP v1 走 HID，v2 走 USB bulk，官方已把 v1 標為淘汰[^1]。新設計直接用 v2，設定上把 backend 指定成 `usb_bulk` 即可。舊板子若只剩 v1，先確認 OpenOCD 版本還支不支援那條路徑。

### `jtag arp_init` 報 IDCODE 不符，一定是 transport 選錯嗎？

不一定，但 transport 是最先該排除的。先確認板子實際接 JTAG 還是 SWD，再跑 `adapter list` 看 driver 支援哪些 transport。若 transport 對了還報錯，才往 IDCODE 本身、TAP 狀態、時脈速度往下查[^2][^3]。

### `reset halt` 跟 `reset init` 有什麼差別？

兩者都要先把 CPU 停在 reset vector 第一指令前，差別在 `reset init` 會再多跑一段使用者定義的 init script（例如初始化外部 SDRAM 或 clock）。bring-up 早期先用 `reset halt` 確認連線，需要初始化序列時再換 `reset init`[^3]。

### CoreSight ROM table 的 AP 數量有上限嗎？

有，而且隨 adapter firmware 版本不同。ST-LINK 文件提到 V2J29 上限 3、V2J32 上限 8；其他 adapter 要個別查證（待查證，對照各 adapter 文件）。多核心 scaler 若 AP 數超過上限，會出現「部分核心看不到」的現象，別急著判定晶片壞掉。

## 參考資料

1. OpenOCD User's Guide, Chapter 8「Debug Adapter Configuration」— https://openocd.org/doc/html/Debug-Adapter-Configuration.html （官方；8.1 Adapter Configuration、8.2 Interface Drivers：cmsis-dap、ftdi、jlink、linuxspidev、st-link 等）
2. OpenOCD User's Guide, Chapter 9「Reset Configuration」— https://openocd.org/doc/html/Reset-Configuration.html （官方；9.1 Types of Reset、9.2 SRST and TRST Issues、9.3 Commands、9.4 Custom Reset Handling）
3. ARM CMSIS-DAP v2.1.1, Main Page「Firmware for CoreSight Debug Access Port」— https://arm-software.github.io/CMSIS_5/DAP/html/index.html （官方；JTAG 5-pin／SWD 2-pin、v1 淘汰、multi-core、SWO）
4. ARM CMSIS-DAP v2.1.1,「CMSIS-DAP Commands」— https://arm-software.github.io/CMSIS_5/DAP/html/group__DAP__Commands__gr.html （官方；命令群組、0xFF 回應、DAP_PACKET_SIZE）

[^1]: OpenOCD User's Guide, Chapter 8, 8.1 Adapter Configuration、8.2 Interface Drivers；ARM CMSIS-DAP v2.1.1, Main Page（網址見參考資料 1、3）。
[^2]: OpenOCD User's Guide, Chapter 8, 8.1 Adapter Configuration、8.2 Interface Drivers（cmsis-dap、jlink、st-link）（網址見參考資料 1）。
[^3]: OpenOCD User's Guide, Chapter 9, 9.1 Types of Reset、9.4 Custom Reset Handling（網址見參考資料 2）。
[^4]: OpenOCD User's Guide, Chapter 9, 9.2 SRST and TRST Issues（網址見參考資料 2）。
[^5]: OpenOCD User's Guide, Chapter 9, 9.3 Commands（網址見參考資料 2）。
[^6]: OpenOCD User's Guide, Chapter 8, 8.2 Interface Drivers（linuxspidev、ftdi）（網址見參考資料 1）。
[^7]: ARM CMSIS-DAP v2.1.1, CMSIS-DAP Commands（網址見參考資料 4）。
