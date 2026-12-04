---
title: "UHBR20 訓練卡 4 秒就重來？DP 2.1 LTTPR 的逐跳狀態、中止與失敗分離三個坑"
date: 2026-11-24
tags: [DisplayPort, DP2.1, LTTPR, LinkTraining, DPCD, UHBR, VESA]
level: advanced
prerequisites:
  - "DPCD 入門與 sink capability 宣告（posts/2026-10-29-dpcd-sink-capability.md）"
  - "LTTPR one-hot 計數、模式切換與 fallback 階梯（posts/2026-11-18-advanced-lttpr-uhbr20-failure-recovery-state-machine-dp21.md）"
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-24
---

機種開機三成黑屏、客人客訴切輸入源要拔插 DP 線、認證實驗室說你某一跳的 equalization 從沒完成——這三個症狀的共通點，是韌體只盯著最靠近自己的那一段連結看。這篇把 DP 2.1 LTTPR（Link Training Tunable PHY Repeater，可調式中繼器）的「逐跳狀態」與「中止（abort）≠ 失敗（failure）」拆開講，每個位址與位元都對到公開規格與 kernel 公開原始碼。

## 前置知識

把一條 DP 連結想成「分段驗收的新路」：來源端（source，GPU 或 scaler 的 TX）是工程隊，路上每一個 LTTPR 都是施工中的補給站，最後一段才是顯示器自己的接收端（sink，DPRX）。每一段都要自己回報「我這段修平了」，整條路才算通；只要第一段沒修好，後面回報得再漂亮也是黑畫面。

幾個這篇會一直用到的詞：

- **DPCD**（DisplayPort Configuration Data）：接收端的暫存器空間，來源端透過輔助通道（AUX）讀寫。連結訓練的命令與回報全走這裡。
- **8b/10b 與 128b/132b**：兩種編碼，訓練流程不同。RBR／HBR／HBR2／HBR3 走 8b/10b；UHBR10／UHBR13.5／UHBR20 走 128b/132b。VESA 官網對兩者的 overhead 說法是 128/132b 3%、8/10b 20%[^3]。
- **TPS**（Training Pattern Sequence）：訓練圖樣。DPCD r1.4 在 8b/10b 下，`TRAINING_PATTERN_SET`（DPCD 0x102）的 bit 3:0 可寫 0h（訓練未進行）、1h（TPS1）、2h（TPS2）、3h（TPS3）、7h（TPS4）；同一頁對 128b/132b 只列 0h、1h（128b/132b_TPS1）、2h（128b/132b_TPS2）（DP 2.0 PDF p.470）。kernel 另有巨集 `DP_TRAINING_PATTERN_2_CDS` 值 3[^1]，本地這份 DP 2.0 沒有這個值，屬後續版本才加的定義，頁碼待查證（需對照 DP 2.1）。
- **逐跳（per-hop）**：有 LTTPR 的連結，每跳的訓練狀態各自佔一段 DPCD，不是只有 DPRX 那一組。

DP 2.1 的認證門檻也把 LTTPR 放在關鍵位置：VESA 只認證支援 HBR2 與 DSC、且 UHBR／AdaptiveSync SDP／LTTPR／Panel Replay 四者至少一項的 DP 2.1 裝置[^3]。所以 LTTPR 相關測項掛掉，等於認證排程直接往後推。

## 技術核心

**連結訓練的本質**：來源端用 AUX 把「送哪種圖樣、什麼驅動設定」寫進 DPCD，接收端把「我收到沒有」寫回 DPCD，兩邊照一個固定的讀寫節奏互相調整，直到每一跳都達到 symbol lock 與 inter-lane alignment。

### 先看全貌：三段連結的分工與 DPCD 地圖

```mermaid
%% 圖：三段連結與 DPCD 位址分工
flowchart LR
    SRC["來源端 source<br/>DPTX"] -->|"hop 1<br/>DPCD 0x102 / 0x108"| LT1["LTTPR1 機內 re-timer<br/>0xF0010–0xF003F"]
    LT1 -->|"hop 2<br/>0xF0010 寫入被 snooped"| RX["接收端 sink<br/>DPRX 0x102、0x202–0x207"]
    RX -.->|"AUX 讀寫<br/>輔助通道（AUX）"| SRC
```

圖 1．三段連結與 DPCD 位址分工（依 DP 2.0 §3.6.6 繪製）

來源端一次只把一跳訓練完，才會動下一跳：規格要求逐跳達成 `LANEx_CR_DONE`、`LANEx_SYMBOL_LOCKED`、`LANEx_CHANNEL_EQ_DONE`、`INTERLANE_ALIGN_DONE` 之後才訓練下一段，而且「除非最靠近 DPRX 的 LTTPR 已達成這四項，否則不得寫入 DPRX 的 `TRAINING_PATTERN_SET`（0x102）」（DP 2.0 PDF p.892）[^5]。這句話是本篇所有問題的源頭：**失敗發生在第一跳時，只讀 DPRX 永遠不會知道。**

典型的一輪 128b/132b 訓練長這樣：

```mermaid
%% 圖：128b/132b 逐跳連結訓練握手
sequenceDiagram
    participant S as 來源端 DPTX
    participant R1 as LTTPR1
    participant K as DPRX
    S->>S: 寫 0x108=02h（選 128b/132b）
    S->>R1: 寫 0xF0010 pattern=1h（128b/132b_TPS1）
    S->>S: 依 0xF0030 回報調整 0xF0011
    Note over S,R1: 跳 1 達成 CR/EQ 後才繼續
    S->>K: 寫 0x102 pattern=2h（跳 2）
    S->>K: 讀 0x202、0x206、0x204 輪詢
    S->>K: 全數達成後 寫 0x102=0h（訓練結束通知）
```

圖 2．128b/132b 逐跳連結訓練握手（依 DP 2.0 p.892、p.893 繪製）

整塊地圖（每跳 base = 0xF0010，第二跳起每顆間隔 0x50；kernel 巨集 `__DP_LTTPR1_BASE = 0xf0010`、`__DP_LTTPR2_BASE = 0xf0060`[^1]）：

**表 1．LTTPR 每跳 DPCD 位址與欄位（已查證：DP 2.0 Table 2-198，p.578–p.583；跳號 n 的位址 = 0xF0010 + 0x50×(n−1) + 相對位移，stride 依 kernel 巨集）**

| 位址（LTTPR1 為例） | 長度 | 欄位 | 說明 |
|---|---|---|---|
| 0xF0010（+0x00） | 1 byte | `TRAINING_PATTERN_SET_PHY_REPEATER1` | 該跳被要求送哪種圖樣，位元定義同 0x102；bit 3:0 |
| 0xF0011–0xF0014（+0x01～+0x04） | 各 1 byte | `TRAINING_LANEx_SET_PHY_REPEATER1` | 8b/10b：voltage swing（1:0）、MAX_SWING_REACHED（2）、pre-emphasis（4:3）、MAX_PRE_EMPHASIS_REACHED（5）；128b/132b：TX_FFE_PRESET_VALUE（3:0），其餘 RESERVED |
| 0xF0020（+0x10） | 1 byte | `TRAINING_AUX_RD_INTERVAL_PHY_REPEATER1` | 8b/10b 輪詢間隔，位元定義同 0x000Eh，bit7 RESERVED |
| 0xF0021（+0x11） | 1 byte | `TRANSMITTER_CAPABILITY_PHY_REPEATER1` | 8b/10b：bit0 VOLTAGE_SWING_LEVEL_3_SUPPORTED、bit1 PRE_EMPHASIS_LEVEL_3_SUPPORTED；128b/132b：全 0 RESERVED |
| 0xF0022（+0x12） | 1 byte | `128b/132b_TRAINING_AUX_RD_INTERVAL_PHY_REPEATER1` | 00h=400µs、01h=4ms、02h=8ms、03h=12ms、04h=16ms、05h=32ms、06h=64ms；bit7 RESERVED |
| 0xF0030（+0x20） | 1 byte | `LANE0_1_STATUS_PHY_REPEATER1` | 位元定義同 0x202：每 lane 的 CR_DONE（bit0）、CHANNEL_EQ_DONE（bit1）、SYMBOL_LOCKED（bit2） |
| 0xF0031（+0x21） | 1 byte | `LANE2_3_STATUS_PHY_REPEATER1` | 同上，Lane 2／3 |
| 0xF0032（+0x22） | 1 byte | `LANE_ALIGN_STATUS_UPDATED_PHY_REPEATER1` | 位元定義同 0x204 |
| 0xF0033／0xF0034（+0x23／+0x24） | 各 1 byte | `ADJUST_REQUEST_LANE0_1／LANE2_3_PHY_REPEATER1` | 該跳要求的設定；128b/132b 拆成每 lane 半個 byte 的 TX_FFE_PRESET |
| 0xF0035–0xF0038（+0x25～+0x28） | 各 1 byte，每 lane 佔 2 byte | `SYMBOL_ERROR_COUNT_LANEx_PHY_REPEATER1` | 0xF0035／0xF0036 = Lane0 計數與 valid bit，0xF0037／0xF0038 = Lane1；只在 8b/10b 有效，128b/132b 下規格要求清 0；用來判該跳餘裕 |

表 1 的每一列都能對到本地 DP 2.0 規格的 Table 2-198，kernel 那邊也有同位址的巨集可交叉比對[^1]。會踩坑的不是位址本身，而是下面三個根因。

### 根因一：只讀 DPRX，失敗點定位不到

DPRX 自己的狀態在 0x202–0x207（與 0x200C–0x200E 的 ESI 版），每一跳另有一組。只讀 0x202，會拿到「最後一跳看起來還行」的假象：DPRX 可能只完成 symbol lock，第一跳的 equalization 根本沒收斂。重試策略於是永遠套在同一組 voltage swing 與 pre-emphasis，時間一到來源端就收手。

規格給的失敗出口也很具體（DP 2.0 圖 3-12，p.745）：CR 階段只要命中「enable 的 lane 全部 MAX_SWING_REACHED」、「同一組 ADJ_REQUEST 五次都沒等到 `LANEx_CR_DONE`」、「AUX_ACK 十次都沒等到 `LANEx_CR_DONE`」其中一項，就往降 lane、降 link rate 走；EQ 階段（圖 3-13，p.750）則是 loop count 到頂、回到 CR 序列並清 `INTERLANE_ALIGN_DONE`。**這些判決都必須建立在「看對地方」的前提上**，而 per-hop 狀態正是「看對地方」的資料來源。

### 根因二：把「中止」當「失敗」，狀態沒歸零

先釐清 0x102 被寫成 0 這件事的語意：規格說「DPTX 在連結訓練完成時寫 00h 結束訓練」（DP 2.0 PDF p.469），128b/132b 的 LTTPR 區段也把「寫 0h 到 `TRAINING_PATTERN_SET` 的 8b/10b_TRAINING_PATTERN_SELECT 欄位」定義為「通知 LTTPR 與 DPRX 訓練已完成」（p.892）[^5]。也就是說，0x102 = 0 是**結束通知**，可能是成功收尾，也可能是來源端半路收手。

真正帶「中止」味道的是另一條：§3.6.6.5 寫明「若 DPTX 需要改變 link bandwidth 與 lane 數，DPTX shall abort and then re-initiate training，並把新的值寫進 0x100 `LINK_BW_SET` 與 0x101 `LANE_COUNT_SET`」（DP 2.0 PDF p.894）。所以韌體要偵測的中止訊號至少有兩種：0x102 被清 0（結束通知），以及 0x100／0x101 被改寫（abort 後重啟）。規格沒有在此定義「接收端須在幾 ms 內停送圖樣」，這個時限要對照 DP 2.1b 會員文件（待查證）。

中止本身不是錯誤，但狀態沒歸零就是錯誤。接收端在失去同步時有明文義務：清掉 0x204 的 `INTERLANE_ALIGN_DONE`，並發一個可區分的 IRQ_HPD（DP 2.0 PDF p.756）。若韌體在訓練中被打斷卻停在 TRAINING 狀態，下一輪就會帶著上一輪的等化器係數與 lane 對映重新進場——第一跳還沒收斂就先回報 symbol lock，或者把還掛著的失敗旗標直接交給來源端讀。

```mermaid
%% 圖：接收端訓練狀態機（含中止與降級回退）
stateDiagram-v2
    [*] --> IDLE
    IDLE --> TRAINING: 寫入新 pattern（0x102 或 0xF0010）
    TRAINING --> IDLE: 逐跳全數完成 + 0x102 寫 0（結束通知）
    TRAINING --> ABORTED: 0x102 寫 0 但尚未完成 / 0x100、0x101 被改寫
    ABORTED --> TRAINING: 新 pattern 進來（清本端狀態後重入）
    TRAINING --> FAILED: 逐跳 LT_FAILED 或 timeout
    FAILED --> TRAINING: 降 link rate 後重試
    FAILED --> [*]: 降到 RBR 仍失敗 → 拉 HPD long pulse
```

圖 3．接收端訓練狀態機：中止可重入、失敗才降級（狀態分類依 DP 2.0 p.894、p.756 的行為要求繪製）

關鍵在 `ABORTED` 與 `FAILED` 是兩條路：中止只清本端狀態、記 log、等下一輪；失敗才進降頻階梯，而且降之前先確認該跳宣告的速率能力（0xF0007 `PHY_REPEATER_128b/132b_RATES`：bit0 10Gbps、bit1 13.5Gbps、bit2 20Gbps，DP 2.0 PDF p.578），別降到連每一跳都不支援的組合。

> **注意**：中止流程不要拉 HPD。HPD long pulse 等於要求來源端重新列舉（重讀 EDID、重新訓練），會把一次可恢復的重試放大成整個連結重新開始，現場看到的就是「拔插才會好」。只有降頻到底仍失敗、或 AUX 連續無回應達門檻時才拉，而且用 long pulse。

### 根因三：能力裁決沒先分流 8b/10b 與 128b/132b

來源端依 `ADJUST_REQUEST` 要求驅動設定，接收端（或機內 repeater 的韌體）要照自己的能力回報。這一步最常見的寫法是「照單全收」，於是 clock recovery 永遠不會 done。

問題是，能力欄位的語意兩種編碼根本不一樣：

- 8b/10b：DPTX 應讀該跳的 0xF0021，用 bit0/bit1（`VOLTAGE_SWING_LEVEL_3_SUPPORTED`／`PRE_EMPHASIS_LEVEL_3_SUPPORTED`）判斷 `MAX_SWING_REACHED` 要不要置位（DP 2.0 §3.6.6.2，p.890）。
- 128b/132b：同一個 0xF0021 規格直接寫「Read all 0s，RESERVED」（DP 2.0 PDF p.581）；此編碼下的請求是 `ADJUST_REQUEST` 每 lane 半個 byte 的 `TX_FFE_PRESET_VALUE`（p.582）。

所以，**寫死「讀 0xF0021 bit0 為 0 就把 swing 壓回 level 2」的裁決函式，在 UHBR 下會永遠判定為不支援 level 3**，把每次請求都壓住，訓練卡死在 CR。正確做法是先看 0x108 `MAIN_LINK_CHANNEL_CODING_SET`（01h = 8b/10b、02h = 128b/132b）分流，再決定用 swing/pre-emphasis 的語意還是 FFE preset 的語意，並在「已達能力上限仍沒 CR_DONE」時提早進降頻，而不是等來源端逾時收手。

### 根因四：輪詢間隔寫死，把 AUX 打爆

訓練的讀狀態節奏不是常數：

**表 2．訓練狀態輪詢間隔（已查證：DP 2.0 p.438、p.542、p.750；單位為最小值）**

| 編碼 | 位址 | 欄位 | CR 階段最小等待 | EQ 階段最小等待 |
|---|---|---|---|---|
| 8b/10b | 0x000Eh（bit6:0） | `8b/10b_TRAINING_AUX_RD_INTERVAL` | 00h～04h 皆 100µs | 00h=400µs、01h=4ms、02h=8ms、03h=12ms、04h=16ms |
| 128b/132b | 0x02216h（bit6:0） | `128b/132b_TRAINING_AUX_RD_INTERVAL` | 00h～06h 皆 100µs | 00h=400µs、01h=4ms、02h=8ms、03h=12ms、04h=16ms、05h=32ms、06h=64ms |
| 每跳（8b/10b） | 0xF0020（bit6:0） | `TRAINING_AUX_RD_INTERVAL_PHY_REPEATER1` | 同 0x000Eh | 同 0x000Eh |
| 每跳（128b/132b） | 0xF0022（bit6:0） | `128b/132b_TRAINING_AUX_RD_INTERVAL_PHY_REPEATER1` | 100µs | 00h=400µs～06h=64ms |

EQ 階段要「wait for delay specified in the TRAINING_AUX_RD_INTERVAL」（DP 2.0 圖 3-13，p.750），每跳的間隔也由該跳宣告、由 DPTX 讀取（p.893 §3.6.6.4）。韌體若固定每 100µs 讀一次 0x202 與 0xF0030，多跳拓樸下 AUX 交易量會暴增，撞上 DEFER／NACK 的重試就吃掉訓練預算，來源端看到的是「sink 反應很慢」而不是「sink 很忙」。kernel 對此的實作是 CR 固定短等、EQ 才查表（`drm_dp_lttpr_link_train_clock_recovery_delay()`、`drm_dp_128b132b_read_aux_rd_interval()`）[^2]。

> **待查證**：0x02216h 與 0xF0022 的 bit7，本地 DP 2.0 都寫 RESERVED（p.542、p.581），kernel 卻有「bit7 = 1 ms 單位旗標」的換算分支[^2]。這類差異通常來自 errata 或後續版本，請對照手上 DP 2.0 errata／DP 2.1 文件再實作。

### 根因五：能力宣告的 one-hot 解碼與模式殘留

`0xF0002 PHY_REPEATER_CNT` 是**編碼值不是線性數量**：80h = 1 顆、40h = 2 顆、20h = 3 顆、10h = 4 顆、08h = 5 顆、04h = 6 顆、02h = 7 顆、01h = 8 顆、FFh = 9 顆以上，其餘 RESERVED（DP 2.0 PDF p.575）[^5]。

**表 3．`0xF0002` 解碼對照（已查證：DP 2.0 p.575；kernel `drm_dp_lttpr_count()` 的實作值[^2]）**

| 寫入值 | 規格語意 | 直讀（錯） | 正確解法 |
|---|---|---|---|
| 80h | 1 顆 LTTPR | 128 | `8 - ilog2(值)` |
| 40h | 2 顆 | 64 | 同上 |
| 08h | 5 顆 | 8 | 同上 |
| 01h | 8 顆 | 1 | 同上 |
| 00h | 0 顆（資料回應為 0 時的預設） | 0 | 直接回 0 |
| FFh | 9 顆以上 | 255 | kernel 回 `-ERANGE`，視為不支援 |
| 其他（如 0Ch） | RESERVED | — | kernel 回 `-EINVAL` |

> **注意**：過去流傳的「0x08 就是 1 顆、0x04 就是 2 顆」是把編碼讀反了——0x08 是 5 顆。這種錯在只有 1 顆機內 re-timer 的機種上，會讓 per-hop 陣列索引整個錯位，症狀是最後一跳讀到別人的狀態。

另外兩個常見殘留：

- 模式切換要先設 Transparent（0xF0003 = 55h）再設 Non-Transparent（AAh），設失敗回滾 Transparent；kernel `drm_dp_lttpr_init()` 就是這個順序，註解引用 DP v2.0 §3.6.6.1[^2]（規格 p.889 提到未啟用 Non-transparent 的上游裝置應把 0xF0003 設為 55h 預設值）。若在 Non-transparent 訓練中途被中止，每跳的 pattern 可能還是舊值，下一輪就帶著過期的完成旗標。
- 0xF0004 在這份 DP 2.0 是 `MAX_LANE_COUNT` 類欄位，kernel 巨集把它與 FEC capability 並列[^1]；讀欄位時要看 DPCD revision 與用途，別拿錯位元當 lane count。

### 韌體修正程式碼

```c
/* =====================================================================
 * DPCD 位址與位元：已查證，出自 VESA DisplayPort (DP) Standard version 2.0
 * （本地規格庫 Table 2-183／2-192／2-198）與 Linux kernel drm_dp.h（公開原始碼）。
 * scaler 內部暫存器與 Scaler_* API 皆為示意，非實際晶片規格。
 * ===================================================================== */
#define DPCD_LINK_BW_SET                        0x100
#define DPCD_LANE_COUNT_SET                     0x101   /* bits 4:0 */
#define DPCD_TRAINING_PATTERN_SET               0x102   /* bits 3:0 */
#define DPCD_MAIN_LINK_CHANNEL_CODING_SET       0x108   /* 01h=8b/10b, 02h=128b/132b */
#define DPCD_LANE0_1_STATUS                     0x202
#define DPCD_LANE_ALIGN_STATUS_UPDATED          0x204
#define DPCD_ADJUST_REQUEST_LANE0_1             0x206
#define DPCD_TRAINING_AUX_RD_INTERVAL           0x000E  /* bits 6:0；bit7 = EXT cap present */
#define DPCD_128B132B_TRAINING_AUX_RD_INTERVAL  0x02216 /* bits 6:0 */

#define DP_TRAINING_PATTERN_DISABLE             0x0u
#define DP_TRAINING_PATTERN_1                   0x1u
#define DP_TRAINING_PATTERN_2_CDS               0x3u    /* kernel 巨集；本地 DP 2.0 未定義，見待查證 */
#define DP_TRAINING_PATTERN_MASK                0x0fu   /* DPCD r1.4 起 4 bits */
#define DP_INTERLANE_ALIGN_DONE                 (1u << 0)
#define DP_128B132B_LT_FAILED                   (1u << 4) /* kernel 巨集；本地 DP 2.0 p.490 該位元為 RESERVED，見待查證 */

/* LTTPR（已查證：DP 2.0 Table 2-198 p.575–583） */
#define DPCD_LTTPR_REPEATER_CNT                 0xF0002 /* one-hot，非線性數量 */
#define DPCD_LTTPR_REPEATER_MODE                0xF0003 /* 55h=Transparent, AAh=Non-Transparent */
#define DPCD_LTTPR_128B132B_RATES               0xF0007 /* bit0=10G, bit1=13.5G, bit2=20G */
#define DPCD_LTTPR1_BASE                        0xF0010
#define DP_LTTPR_STRIDE                         0x50
#define LTTPR_PATTERN(p)   (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x00)
#define LTTPR_LANE_SET(p)  (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x01)
#define LTTPR_RD_INT_8B(p) (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x10)
#define LTTPR_TX_CAP(p)    (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x11)
#define LTTPR_RD_INT_128(p)(DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x12)
#define LTTPR_LANE0_1(p)   (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x20)
#define LTTPR_ALIGN(p)     (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x22)
#define LTTPR_ADJ_REQ(p)   (DPCD_LTTPR1_BASE + DP_LTTPR_STRIDE * ((p) - 1) + 0x23)

/* ---------------------------------------------------------------------
 * 以下 Scaler_* 與 REG_* 皆為示意：scaler SDK 的 DPCD shadow、AUX 控制器
 * 與 PHY 控制 API，非公開 datasheet 規格。
 * --------------------------------------------------------------------- */
extern bool Scaler_Aux_Read(uint32_t addr, uint8_t *buf, uint8_t len);   /* 示意 */
extern bool Scaler_Aux_Write(uint32_t addr, const uint8_t *buf, uint8_t len); /* 示意 */
extern void Scaler_Local_DpcdUpdate(uint32_t addr, uint8_t val);         /* 示意：更新本機 DPCD 鏡射 */
extern void Scaler_Phy_ResetEqualizer(uint8_t hop);                       /* 示意 */
extern void Scaler_Log(const char *fmt, ...);                            /* 示意 */

#define REG_DP_CODING_MODE 0x39F0  /* 示意地址，非實際晶片規格：鏡射 0x108 */

typedef enum {
    LT_IDLE = 0,
    LT_TRAINING,
    LT_ABORTED,   /* 來源端中止：清狀態後可重入，不拉 HPD */
    LT_FAILED,    /* 本端判定失敗：進降頻階梯 */
} lt_state_t;

typedef struct {
    lt_state_t state;
    uint8_t    hop_count;       /* 由 0xF0002 one-hot 解碼，0..8 */
    uint8_t    pattern;         /* 上一輪看到的 0x102 */
    uint8_t    last_bw, last_lane;  /* 0x100／0x101 快照，用來抓 abort */
    uint32_t   next_poll_ms, deadline_ms;
} lt_ctx_t;

static lt_ctx_t g_lt;

/* 0xF0002 one-hot 解碼：80h=1 … 01h=8、FFh=9+（DP 2.0 p.575）。
 * 回傳 0..8；-1 = RESERVED 型樣；-2 = 9 顆以上。 */
static int lttpr_count_decode(uint8_t cnt)
{
    uint8_t bits = 0; int ilog = -1, i;

    if (cnt == 0x00) return 0;
    if (cnt == 0xFF) return -2;                 /* 9 或更多：超出 8 顆上限 */
    for (i = 0; i < 8; i++) {
        if (cnt & (1u << i)) { if (bits == 0) ilog = i; bits++; }
    }
    if (bits != 1) return -1;                   /* 非單一位元 = RESERVED */
    return 8 - ilog;                            /* 80h→1、40h→2 … 01h→8 */
}

/* 模式切換：先 Transparent 再 Non-Transparent，失敗回滾（kernel 同序，
 * 註解引用 DP v2.0 §3.6.6.1；規格 p.889）。 */
static bool lttpr_enter_non_transparent(void)
{
    uint8_t m = 0x55;
    if (!Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1)) return false;
    m = 0xAA;
    if (!Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1)) {
        m = 0x55;
        (void)Scaler_Aux_Write(DPCD_LTTPR_REPEATER_MODE, &m, 1); /* 回滾 */
        return false;
    }
    return true;
}

/* 逐跳輪詢：一次讀 LANE0_1(0x20)、LANE2_3(0x21)、ALIGN(0x22) 三格。
 * 回傳 -1 = 該跳 LT_FAILED，0 = 還沒好，1 = 該跳完成。 */
static int lttpr_hop_poll(uint8_t hop, uint8_t *align_out)
{
    uint8_t s[3];
    int lane, done = 0;

    if (!Scaler_Aux_Read(LTTPR_LANE0_1(hop), s, sizeof(s))) return 0;
    *align_out = s[2];
    if ((s[2] & DP_128B132B_LT_FAILED) != 0) return -1;

    for (lane = 0; lane < 4; lane++) {
        uint8_t v = (lane < 2) ? ((s[0] >> (lane * 4)) & 0xF)
                               : ((s[1] >> ((lane - 2) * 4)) & 0xF);
        if ((v & 0x7) == 0x7) done++;           /* CR|EQ|SYMBOL 全到位 */
    }
    return (done == 4 && (s[2] & DP_INTERLANE_ALIGN_DONE)) ? 1 : 0;
}

/* 能力裁決：先分流 8b/10b 與 128b/132b。
 * 8b/10b 用 0xF0021 bit0/bit1（DP 2.0 §3.6.6.2 p.890）；
 * 128b/132b 的 0xF0021 是全 0 RESERVED（p.581），改看 FFE preset 是否已到 0xF。 */
static bool lttpr_arbitrate(uint8_t hop, uint8_t *lane_set)
{
    uint8_t coding = 0, cap = 0;

    if (!Scaler_Aux_Read(DPCD_MAIN_LINK_CHANNEL_CODING_SET, &coding, 1)) return false;
    if (coding == 0x01) {                        /* 8b/10b：swing / pre-emphasis */
        if (!Scaler_Aux_Read(LTTPR_TX_CAP(hop), &cap, 1)) return false;
        if (((*lane_set & 0x3u) == 0x3u) && !(cap & 0x1u)) {
            *lane_set = (uint8_t)((*lane_set & ~0x3u) | 0x4u /* MAX_SWING_REACHED */ | 0x2u);
            return true;                         /* 已達上限：上層可提早降頻 */
        }
        if ((((*lane_set >> 3) & 0x3u) == 0x3u) && !(cap & 0x2u)) {
            *lane_set = (uint8_t)((*lane_set & ~0x18u) | 0x20u /* MAX_PRE_EMPHASIS */ | (0x2u << 3));
            return true;
        }
    } else if (coding == 0x02) {                 /* 128b/132b：只有 TX FFE preset */
        uint8_t adj[2] = {0, 0};
        if (!Scaler_Aux_Read(LTTPR_ADJ_REQ(hop), adj, 2)) return false;
        /* preset 4 bits／lane（p.580、p.582）：已到 0xF 就視為到頂 */
        return ((adj[0] & 0x0Fu) == 0x0Fu) || (((adj[0] >> 4) & 0x0Fu) == 0x0Fu);
    }
    return false;
}

/* 中止處理：清本端狀態、不偽造成功、不拉 HPD。
 * 0x204 的完成旗標由接收端內部維護，這裡更新鏡射而非 AUX 寫入；
 * 失去同步時清 INTERLANE_ALIGN_DONE 並發 IRQ_HPD 是規格義務（DP 2.0 p.756），
 * 中止（尚未失去同步）只清狀態、等下一輪 pattern。 */
static void lt_abort_cleanup(const char *why)
{
    uint8_t hop;

    Scaler_Local_DpcdUpdate(DPCD_LANE_ALIGN_STATUS_UPDATED, 0x00);
    for (hop = 1; hop <= g_lt.hop_count; hop++)
        Scaler_Phy_ResetEqualizer(hop);          /* 示意 API：等化器打回 IDLE */

    Scaler_Log("DP LT abort (%s): pattern=0x%02x coding=%u hops=%u",
               why, g_lt.pattern, /* 示意讀回 */ 0u, g_lt.hop_count);
    g_lt.state = LT_ABORTED;
}

/* 1 ms tick 主體：辨識「結束通知」與「abort 後重啟」，再逐跳檢查。 */
void dp_lt_tick_1ms(void)
{
    uint8_t bw = 0, lc = 0, pat = 0, coding = 0, align = 0;
    static uint32_t s_now;
    uint32_t now = ++s_now;
    int worst = 1;                               /* 預設：全部完成 */
    uint8_t hop;

    if (!Scaler_Aux_Read(DPCD_LINK_BW_SET, &bw, 1) ||
        !Scaler_Aux_Read(DPCD_LANE_COUNT_SET, &lc, 1) ||
        !Scaler_Aux_Read(DPCD_TRAINING_PATTERN_SET, &pat, 1))
        return;
    pat &= DP_TRAINING_PATTERN_MASK;

    /* 1) 0x102 = 0：訓練結束通知（p.469、p.892）。
     *    已完成就收斂到 IDLE；還沒完成當作中止，清狀態等下一輪。
     *    待查證：進入此分支時 worst 仍是初值，尚未逐跳檢查，中止清理到不了。 */
    if (pat == DP_TRAINING_PATTERN_DISABLE) {
        if (g_lt.state == LT_TRAINING) {
            if (worst == 1) { g_lt.state = LT_IDLE; }
            else { lt_abort_cleanup("pattern cleared before done"); }
        }
        g_lt.pattern = 0;
        g_lt.last_bw = bw;
        g_lt.last_lane = lc;
        return;
    }

    /* 2) 0x100／0x101 改寫：§3.6.6.5 的 abort and re-initiate（p.894）。 */
    if (g_lt.state == LT_TRAINING &&
        (bw != g_lt.last_bw || lc != g_lt.last_lane)) {
        lt_abort_cleanup("link config rewritten");
    }

    /* 3) 新 pattern 或新編碼進場：重置本端狀態再開始。 */
    if (pat != g_lt.pattern || g_lt.state != LT_TRAINING) {
        uint8_t cnt = 0;
        g_lt.pattern = pat;
        g_lt.last_bw = bw;
        g_lt.last_lane = lc;
        g_lt.state = LT_TRAINING;
        g_lt.deadline_ms = now + 500;            /* 設計值，非規格；見待查證 */
        g_lt.next_poll_ms = now;
        if (Scaler_Aux_Read(0xF0002, &cnt, 1))   /* one-hot */
            g_lt.hop_count = (uint8_t)((lttpr_count_decode(cnt) > 0)
                                     ? lttpr_count_decode(cnt) : 0);
        if (!Scaler_Aux_Read(DPCD_MAIN_LINK_CHANNEL_CODING_SET, &coding, 1))
            coding = 0x01;
        (void)lttpr_enter_non_transparent();      /* 示意：依專案需要切模式 */
    }

    if (now < g_lt.next_poll_ms) return;

    /* 4) 逐跳檢查：第一跳沒好，就不會有「最後一跳成功」這回事。 */
    for (hop = 1; hop <= g_lt.hop_count; hop++) {
        int r = lttpr_hop_poll(hop, &align);
        if (r < 0) {
            Scaler_Log("LT hop %u failed: align=0x%02x", hop, align);
            g_lt.state = LT_FAILED;              /* 走降頻，不重試同一組設定 */
            return;
        }
        if (r == 0) { worst = 0; break; }
    }

    /* 5) 最後一跳（DPRX 本機狀態）確認。 */
    if (worst == 1) {
        uint8_t s = 0;
        if (Scaler_Aux_Read(DPCD_LANE0_1_STATUS, &s, 1) && (s & 0x77) == 0x77) {
            g_lt.state = LT_IDLE;                /* 逐跳 + DPRX 皆完成 */
            return;
        }
        worst = 0;
    }

    /* 6) 輪詢節奏依該編碼／該跳宣告的間隔排程，不寫死 100µs（表 2）。 */
    {
        uint8_t rd = 0;
        uint32_t addr = (coding == 0x02) ? DPCD_128B132B_TRAINING_AUX_RD_INTERVAL
                                         : DPCD_TRAINING_AUX_RD_INTERVAL;
        if (Scaler_Aux_Read(addr, &rd, 1)) {
            rd &= 0x7F;
            /* 00h→0.4ms、01h→4ms … 06h→64ms；8b/10b 的 00h 為 0.4ms（表 2） */
            g_lt.next_poll_ms = now + ((rd == 0) ? 1U : ((uint32_t)rd * 4U));
        } else {
            g_lt.next_poll_ms = now + 1U;
        }
    }

    /* 7) 能力裁決：已到上限仍不收斂就提早降頻，不等來源端逾時。 */
    {
        uint8_t lane0 = 0;
        if (Scaler_Aux_Read(LTTPR_LANE_SET(1), &lane0, 1) &&
            lttpr_arbitrate(1, &lane0) && now >= g_lt.deadline_ms) {
            g_lt.state = LT_FAILED;
            return;
        }
    }

    if (now >= g_lt.deadline_ms) {
        Scaler_Log("LT timeout: pattern=0x%02x", pat);
        g_lt.state = LT_FAILED;
    }
}
```

配套原則四條：

1. `LT_ABORTED` 與 `LT_FAILED` 分開。中止可重入、只清狀態記 log；失敗才降頻，降頻前先讀 0xF0007 與 0xF0001 確認每一跳支援的速率。
2. 每跳狀態讀取排進同一輪 AUX 排程，間隔照該跳宣告（表 2），不要用單一固定值。
3. 0x102 被清 0 的當下，把本機與每跳的完成旗標一起歸零；規格對「失去同步」的清位元義務在 p.756，中止雖未明文，但不清就會出現下一輪帶著舊旗標的死結。
4. 逐跳 dump（每跳 pattern、LANE0_1、ALIGN、ADJUST_REQUEST、symbol error count）從 bring-up 第一天就做成 debug 指令，沒有它，LTTPR 問題只能猜。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 4K 240 Hz 機種在 DVT 階段導入內建 re-timer 的設計，連結變成「來源端 → LTTPR1（機內）→ DPRX」三段，同時排 VESA DP 2.1 認證預測試與內部 interop matrix。三個症狀互相掩蓋：

1. 搭 GPU 平台 A 與被動 DP80 纜線（1 m），開機約三成黑屏，平台 B 正常。AUX 紀錄顯示來源端在 UHBR20 的訓練圖樣階段停留約 4 秒後，把 0x102 寫成 0 並重新開始；重插可恢復。
2. 客訴（模擬）「切輸入源再切回來黑畫面，要拔插 DP 線」。log 顯示 0x204 的失敗旗標在第二次進入訓練時一直掛著，來源端讀一次就放棄，形成「黑屏 → 重試 → 再失敗」迴圈。
3. 認證預測試要逐一驗證每一跳的訓練狀態，實驗室讀 LTTPR1 的 0xF0030 發現該跳 channel equalization 從未回報完成，但 DPRX 已回報 symbol locked——失敗在第一跳，而韌體只盯 DPRX，重試永遠調錯地方。

協定層的拆解對到前一節的三個根因：症狀 1 是根因二（0x102 被清 0 當中止卻沒清狀態，加上根因四的固定輪詢把訓練預算吃掉）；症狀 2 是根因二的直接後果（完成／失敗旗標沒在中止時歸零）；症狀 3 是根因一（沒有逐跳狀態，失敗點定位不到）。三個症狀共用一條所有權鏈：**誰負責在哪個事件清哪個旗標，沒有寫成狀態機。**

修正後的驗收方式：0x102 被清 0 後 10 ms 內量測本機進入 IDLE 的時間（設計值，非規格），確認下一次 pattern 進來時每跳 ALIGN 的完成旗標不再殘留；同一台機器做「輸入源來回切換 50 次」與「冷開機 100 次」的壓力測試，abort counter 不得累積上揚。

## 新人避坑指南

要看得懂的暫存器與訊號：

- **0x102**：命令與結束通知共用。寫 0 是「訓練結束」，不是失敗判決；失敗與否要看 0x202／0x204 與每一跳的 0xF0030／0xF0032。
- **0x108**：8b/10b（01h）與 128b/132b（02h）的分流開關，所有驅動設定的語意都由它決定。
- **0xF0002**：one-hot，不是數量；解錯會讓 per-hop 索引錯位。
- **0xF0003**：Transparent（55h）／Non-Transparent（AAh），切錯整條連結的 snooping 行為就錯了。
- **0x204**：`INTERLANE_ALIGN_DONE` 在接收端失去同步時必須清（p.756），並配一個可區分的 IRQ_HPD。
- **HPD**：只有降頻到底仍失敗或 AUX 長期無回應才拉 long pulse；中止流程拉 HPD 等於把重試放大成重新列舉。

實作與驗證的建議：

1. 連結訓練 log 記下 0x100／0x101／0x102／0x108 的每次變化與時間戳，才能事後區分「結束通知」「abort 後重啟」「真失敗」。
2. 建 per-hop 能力表：每顆 LTTPR 的 0xF0021、0xF0022 值寫進 factory log，量產換料時可直接比對，也能避免不同批號 re-timer 行為不一致。
3. interop matrix 至少涵蓋平台 A／B／C × 被動 1 m／主動 2 m DP80 纜線 × 冷開機／熱插拔／輸入源來回切換。
4. 認證預測試用 AUX analyzer 抓 log，不要只看畫面；abort counter 列入 DVT 每日統計，某平台特別高就是纜線或等化設定的訊號，別當偶發。

> **待查證**：本篇有四個版本差異要對照手上文件——（1）0x204 bit4 的 128b/132b 失敗旗標，本地 DP 2.0 p.490 把 bit5:2 標 RESERVED，kernel 巨集有定義[^1]；（2）0x02216h 與 0xF0022 的 bit7 單位旗標；（3）0xF0008 的 EQ_DONE 定義，本地 DP 2.0 p.578 寫「RESERVED for LTTPR Capability and ID-related registers」；（4）128b/132b 圖樣值 3（TPS2_CDS）。這四項都要以 DP 2.1／2.1a 與 errata 為準。

## 思考題

規格要求來源端「除非最靠近 DPRX 的 LTTPR 已達成 `LANEx_CR_DONE`、`LANEx_SYMBOL_LOCKED`、`LANEx_CHANNEL_EQ_DONE`、`INTERLANE_ALIGN_DONE`，否則不得寫入 DPRX 的 0x102」。請你想像自己是這台機內 re-timer 的韌體負責人：

**如果某個來源端平台不照這個順序，直接對 DPRX 寫入新的 training pattern，你的韌體要怎麼在不看來源端 log 的情況下發現這件事？要動哪些暫存器、發什麼事件？**

<details>
<summary>提示</summary>

比對「每跳 0xF0010 的 pattern 值」與「DPRX 0x102 的 pattern 值」是否在同一輪 AUX 排程內一致；不一致就代表來源端跳號。可以再交叉檢查 0xF0030 是否已達成 CR_DONE 卻沒有對應的 pattern 推進。答案要查 DP 2.0 §3.6.6.3（p.892）與 §3.6.6.4（p.893）。

</details>

## 常見問題

### 為什麼不能只看 DPRX 的 0x202 就判定訓練成功？

因為有 LTTPR 的連結是逐跳訓練的，規格明定要每一跳都達成四項狀態才輪得到下一段，最後才碰 DPRX 的 0x102（DP 2.0 p.892）。只看 DPRX 會得到「最後一跳還行」的假象，第一跳的 equalization 沒收斂時，重試就會一直調錯地方。

### 0x102 被寫成 0，到底算中止還是成功？

規格把它定義為「訓練結束通知」：完成時由來源端寫 0（p.469、p.892）。所以它本身不分成功或中止。要判斷是哪一種，得搭配「當時每一跳與 DPRX 的狀態是否已全部完成」，以及 0x100／0x101 有沒有被改寫——後者才是 §3.6.6.5（p.894）寫的 abort and re-initiate。

### 為什麼 UHBR 模式下不能沿用 8b/10b 的 voltage swing 裁決？

因為 128b/132b 下 0xF0021 是全 0 的 RESERVED（DP 2.0 p.581），而 FFE preset 才是此編碼的驅動設定單位（p.580、p.582）。沿用舊邏輯會把每次請求都判定成「不支援 level 3」並壓住設定，訓練卡在 clock recovery。

### 認證實驗室說某一跳 equalization 沒完成，我該先看哪裡？

先請對方提供 AUX analyzer 的 per-hop dump（至少 0xF0010、0xF0030、0xF0032、0xF0033），把失敗定位到具體跳號，再回頭看該跳的輪詢間隔（0xF0020／0xF0022）與能力宣告（0xF0021）。沒有逐跳資料就只能猜，猜錯就是重測一輪。

## 參考資料

- VESA DisplayPort (DP) Standard version 2.0（本地規格庫存檔，**官方**）：關鍵頁 p.438（0x000Eh 輪詢間隔表）、p.469–p.470（0x102 各 DPCD revision 的圖樣值）、p.490（0x204 位元）、p.542（0x02216h）、p.575（0xF0002 one-hot）、p.576（0xF0003 模式）、p.578–p.583（0xF0010–0xF0038 每跳欄位）、p.745 圖 3-12、p.750 圖 3-13、p.756（失去同步的清位元與 IRQ_HPD）、p.889 §3.6.6.1、p.890 §3.6.6.2、p.892 §3.6.6.3、p.893 §3.6.6.4、p.894 §3.6.6.5。該檔頁尾標示禁止非會員散發，請對照自己手上取得的版本。
- Linux kernel `include/drm/display/drm_dp.h`（**官方**，kernel 主要 repository 的公開原始碼）：LTTPR 區塊巨集、`__DP_LTTPR1_BASE = 0xf0010`、`DP_LTTPR_REG()`、`DP_TRAINING_PATTERN_2_CDS`、`DP_128B132B_*`。https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h
- Linux kernel `drivers/gpu/drm/display/drm_dp_helper.c`（**官方**）：`drm_dp_lttpr_count()`、`drm_dp_lttpr_init()`、`drm_dp_lttpr_link_train_*_delay()`、`drm_dp_128b132b_read_aux_rd_interval()`。https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c
- VESA Compliance 官網「DisplayPort 2.1 Support」（**官方**）：DP 2.1 認證最低需求與四選一功能。https://compliance.vesa.org/home （2026-11-24 存取）
- VESA 新聞稿「VESA Releases DisplayPort 2.1 Specification」（**官方**，2022-10-17）：DP40／DP80 纜線與 UHBR 頻寬。https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
- DP 2.1、DP 2.1a 全文與 CTS（含 LTTPR device test 項目）需 VESA 會員資格或 NDA，本篇只依公開資訊與本地存檔撰寫，請對照手上文件。

[^1]: Linux kernel `include/drm/display/drm_dp.h`，LTTPR 區塊巨集與 `DP_TRAINING_PATTERN_2_CDS`、`DP_128B132B_LT_FAILED` 定義（公開原始碼；本回合以 raw 內容核對）。https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h
[^2]: Linux kernel `drivers/gpu/drm/display/drm_dp_helper.c`，`drm_dp_lttpr_count()` 的 one-hot 解碼、`drm_dp_lttpr_init()` 的模式切換順序、`drm_dp_lttpr_link_train_clock_recovery_delay()` 與 `drm_dp_128b132b_read_aux_rd_interval()` 的等待時間實作（章節待查證）。https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c
[^3]: VESA Compliance，「DisplayPort 2.1 Support」段落：HBR2＋DSC 為最低要求，並須支援 UHBR（128/132b，overhead 3%）／AdaptiveSync SDP／LTTPR／Panel Replay 其一，8/10b overhead 20%（2026-11-24 存取）。https://compliance.vesa.org/home
[^4]: VESA 新聞稿「VESA Releases DisplayPort 2.1 Specification」，2022-10-17：DP40 纜線 UHBR10 10 Gbps/lane、四通道 40 Gbps；DP80 纜線 UHBR20 20 Gbps/lane、四通道 80 Gbps。https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
[^5]: VESA DisplayPort (DP) Standard version 2.0，§3.6.6.3 與 Table 2-198，PDF p.892、p.575（本地規格庫存檔）。
