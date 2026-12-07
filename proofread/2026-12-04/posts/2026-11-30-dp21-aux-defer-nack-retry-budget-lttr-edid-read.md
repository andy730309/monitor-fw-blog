---
title: "AUX 一直回 DEFER 就把重試調大？DP 2.1 探索與 EDID 讀取搶匯流排的真正解法"
date: 2026-11-30
tags: [DisplayPort, DP 2.1, AUX, DEFER, NACK, LTTPR, EDID, arbitration]
level: advanced
prerequisites:
  - "DP AUX channel 讀寫 EDID 時序錯誤與 EDID 解析錯位"
  - "DP 2.1 LTTPR 探索時序、AUX DEFER 與 UHBR 非透明模式"
  - "DP 2.1 連結訓練降級策略"
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-30
---

## 前置知識

把輔助通道（AUX，Auxiliary Channel）想成只有一條隊伍的售票窗口。來源端（source）是來問問題的人，接收端（sink，也就是顯示器這邊的 scaler）是售票員。問題有兩種：問 DPCD 暫存器（設定資料）跟問 EDID（螢幕身分證）。兩個問題都得排同一條隊。

售票員三種回答：ACK（「給你」）、DEFER（「我收到了，但資料還沒準備好，等下再問」）、NACK（「這問題我不懂或位址錯了」）。新手最常犯的錯，是把 DEFER 當成 NACK 直接放棄，或把 NACK 當成 DEFER 一直重問。這兩件事在韌體裡看起來都是「AUX 沒回應」，但處置完全相反。

還有一個更容易踩的坑：DEFER、NACK、ACK 不是三個獨立的 byte 值，而是一個 reply byte 裡的 2-bit 欄位。網路上（連一些舊筆記）會看到「DEFER=0x18、NACK=0x10」這種寫法，那不是 AUX reply 編碼，抄進程式碼就是錯的。後面技術核心會逐位拆給你看。

## 技術核心

AUX 是 DisplayPort 的雙向控制通道，用來讀寫 DPCD、透過 I2C-over-AUX 讀 EDID，以及跑 LTTPR（Link Training Tunable PHY Repeater，連結訓練可調式 PHY 中繼器）探索。這篇要處理的核心問題是：當 LTTPR 探索跟 EDID 讀取同時要問 AUX，怎麼不讓其中一條路徑把匯流排吃死，而且 DEFER 重試要有預算、NACK 不要瞎重試。

先看兩張圖。圖 1 是單筆 AUX 交易的三種 reply 路徑，圖 2 是兩條路徑搶匯流排時的仲裁狀態機。

```mermaid
%% 圖：AUX I2C-over-AUX 讀取與三種 reply
sequenceDiagram
    participant SRC as 來源端（source）
    participant SNK as 接收端（sink）
    SRC->>SNK: AUX 讀請求（I2C_READ @ 0xA0）
    alt 資料準備好了
        SNK-->>SRC: ACK（native ACK + I2C ACK）
    else 還沒準備好
        SNK-->>SRC: DEFER（native DEFER）
        SRC->>SNK: 退避後重試（至少 7 次）
    else 位址錯或不支援
        SNK-->>SRC: NACK（I2C NACK）
    end
```

圖 1．AUX 讀取的三種 reply 路徑（出處：Linux kernel drm_dp.h／drm_dp_helper.c）

```mermaid
%% 圖：AUX 事務仲裁狀態機
stateDiagram-v2
    [*] --> Idle
    Idle --> EDIDRead: EDID 請求入隊
    Idle --> LTTPRDisc: 探索請求入隊
    EDIDRead --> Backoff: 收到 DEFER
    LTTPRDisc --> Backoff: 收到 DEFER
    Backoff --> Idle: 退避到期重新排隊
    EDIDRead --> Done: ACK
    LTTPRDisc --> Done: ACK
    Done --> Idle: 釋出匯流排
    Idle --> [*]
```

圖 2．AUX 事務仲裁狀態機（出處：本文設計，arbitration 參數待查證）

### AUX reply 是 2-bit 欄位，不是一個 byte 一個值

Linux kernel 的公開原始碼 `include/drm/display/drm_dp.h` 把 reply byte 拆成兩組 2-bit 欄位：native reply 在 bit[1:0]，I2C reply 在 bit[3:2][^1]。I2C-over-AUX 讀 EDID 時，兩組都要看：native ACK 只代表 AUX 交易本身成功，還要 I2C ACK 才代表 EDID 真的讀到了。

表 1．AUX reply 編碼對照（出處：Linux kernel drm_dp.h，官方公開原始碼）

| reply 類型 | native（bit[1:0]） | I2C（bit[3:2]） | 語意 |
|---|---|---|---|
| ACK | `0x0 << 0` = 0x0 | `0x0 << 2` = 0x0 | 收到且成功 |
| NACK | `0x1 << 0` = 0x1 | `0x1 << 2` = 0x4 | 不支援或位址錯 |
| DEFER | `0x2 << 0` = 0x2 | `0x2 << 2` = 0x8 | 收到了但還沒準備好 |
| MASK | `0x3 << 0` = 0x3 | `0x3 << 2` = 0xC | 用來遮出欄位 |

所以「DEFER=0x18」是錯的：0x18 = 0b00011000，bit[3:2] 剛好是 0b10（I2C DEFER），但 bit[4] 也設了，不是合法編碼。正確的 I2C DEFER 是 `0x2 << 2` = 0x8。

### DEFER 至少重試 7 次，NACK 不要重試

kernel 的 `drm_dp_i2c_do_msg()` 寫得很清楚：DP 1.2 §2.7.7.1.5.6.1 與 §2.7.7.1.6.6.1 要求來源端收到 AUX_DEFER 後至少重試 7 次才能放棄；CTS 4.2.2.5 也用「至少 7 次 I2C defer 重試」當通過條件[^2]。收到 I2C NACK 則直接回 `-EREMOTEIO`，不在 AUX 層重試；I2C adapter 層另有 `aux->ddc.retries = 3` 的重試，那是上一層的事，別混在一起。

表 2．retry budget 設計值（示意；DEFER 7 次有公開依據，其餘為設計值待查證）

| 事件 | 上限 | 退避 | 依據 |
|---|---|---|---|
| native DEFER | 至少 7 次 | `usleep_range(interval, interval+100)` | DP 1.2 §2.7.7.1.5.6.1／CTS 4.2.2.5[^2] |
| I2C DEFER | 至少 7 次 | 同上 | CTS 4.2.2.5[^2] |
| I2C NACK | 0（AUX 層直接回錯） | 無 | kernel `drm_dp_i2c_do_msg()`[^2] |
| I2C adapter 重試 | 3 次 | 由上層決定 | `aux->ddc.retries = 3`[^2] |
| arbitration quantum | 5 ms（設計值） | — | 待查證，需對照 DP 2.1b／CTS |

### LTTPR discovery 與 EDID read 的仲裁

LTTPR 探索由來源端讀 DPCD `0xF0000` 的 one-hot count 推進，kernel 用 `hweight8()` 把 one-hot 轉成顆數[^3]。探索跟 EDID 讀取共用同一條 AUX，如果沒有優先級，探索長時間佔線會讓 EDID 讀取超時；反過來 EDID 連續重試也會讓探索卡住。修正方式是讓兩條路徑都走同一個優先級佇列，EDID read 優先於 LTTPR discovery，兩筆之間留一個 arbitration quantum 防止單一路徑飢餓。

### 修正程式碼

以下為示意程式碼。AUX reply 常數出自 kernel 公開定義，可直接用；`REG_AUX_*` 是示意地址，不是任何具名晶片的真實暫存器。

```c
/* AUX reply 欄位（公開定義，來源：Linux kernel drm_dp.h） */
#define DP_AUX_NATIVE_REPLY_ACK   (0x0 << 0)
#define DP_AUX_NATIVE_REPLY_NACK  (0x1 << 0)
#define DP_AUX_NATIVE_REPLY_DEFER (0x2 << 0)
#define DP_AUX_NATIVE_REPLY_MASK  (0x3 << 0)
#define DP_AUX_I2C_REPLY_ACK      (0x0 << 2)
#define DP_AUX_I2C_REPLY_NACK     (0x1 << 2)
#define DP_AUX_I2C_REPLY_DEFER    (0x2 << 2)
#define DP_AUX_I2C_REPLY_MASK     (0x3 << 2)

/* 示意地址，非實際晶片規格 */
#define REG_AUX_CTRL      0x2F00u
#define REG_AUX_REPLY     0x2F04u
#define REG_AUX_RETRY_CNT 0x2F08u

/* DEFER 至少 7 次（DP 1.2 §2.7.7.1.5.6.1／CTS 4.2.2.5） */
#define AUX_DEFER_MIN_RETRY 7
/* 以下為設計值，待查證 */
#define AUX_NACK_RETRY      0
#define AUX_BACKOFF_BASE_MS 2

typedef enum {
    AUX_PRI_EDID_READ = 0,   /* EDID 讀取：最高 */
    AUX_PRI_LTTPR_DISC = 1,  /* LTTPR 探索：次高 */
    AUX_PRI_DPCD_RW    = 2,  /* 一般 DPCD 讀寫 */
} aux_priority_t;

/* 回傳：0 成功；1 要退避重排；-1 NACK 回錯 */
static int aux_send(aux_txn_t *txn)
{
    u8 reply;
    int rc = scaler_aux_write_read(txn->addr, txn->buf, txn->len, &reply);
    /* scaler_aux_write_read：示意函數，需依 scaler SDK 實作 */

    if (rc < 0)
        return -1;

    if ((reply & DP_AUX_NATIVE_REPLY_MASK) == DP_AUX_NATIVE_REPLY_DEFER) {
        if (txn->defer_cnt < AUX_DEFER_MIN_RETRY) {
            txn->defer_cnt++;
            txn->backoff_until_ms = get_tick_ms() +
                                    (AUX_BACKOFF_BASE_MS << (txn->defer_cnt - 1));
            return 1;                    /* 退避後重排 */
        }
        return -1;                       /* 預算耗盡，回保守能力讓來源端降頻 */
    }

    if ((reply & DP_AUX_I2C_REPLY_MASK) == DP_AUX_I2C_REPLY_NACK)
        return -1;                       /* NACK 不在 AUX 層重試 */

    if ((reply & DP_AUX_I2C_REPLY_MASK) == DP_AUX_I2C_REPLY_DEFER) {
        if (txn->defer_cnt < AUX_DEFER_MIN_RETRY) {
            txn->defer_cnt++;
            return 1;
        }
        return -1;
    }

    txn->defer_cnt = 0;                  /* ACK：收斂 */
    return 0;
}
```

搭配的判定原則：DEFER 與 NACK 分開計數；DEFER 集中在 discovery 就是能力沒備好，不是線路問題；探索失敗先回保守能力讓來源端降頻，不要直接中止連結訓練。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠 ODM 在 DP 2.1 UHBR 機種的 DVT 認證預測試遇到開機偶爾黑畫面、EDID 讀不到、連結訓練卡在 LTTPR 探索。客退（RMA）分析抓 AUX analyzer log，看到來源端讀 `F0000h` 時接收端連回 DEFER，重試幾次就放棄；同一時間 EDID 讀取也被拖住。FW 端本來只有一個「AUX 沒回應就重試三次」的粗暴邏輯，DEFER 跟 NACK 混在一起算，log 上完全看不出差別。

把 DEFER 與 NACK 分開計數、DEFER 改成至少 7 次退避重試、兩條路徑走優先級佇列之後，黑畫面消失。真正的根因不是「重試次數不夠」，而是「把 DEFER 當成 NACK 處理，又讓探索跟 EDID 搶同一條匯流排」。只調重試次數，永遠修不好。

## 新人避坑指南

- 看到「AUX 沒回應」先問是 DEFER 還是 NACK。DEFER 要重試，NACK 不要。
- reply 是 2-bit 欄位，用 MASK 遮出來再比對，不要拿整個 byte 跟常數相等比較。
- 別抄「DEFER=0x18、NACK=0x10」這種寫法，那不是 AUX reply 編碼。
- DEFER 至少 7 次有公開依據；退避時間、arbitration quantum 是設計值，要對照手上的 DP 2.1b／CTS 會員文件。
- LTTPR one-hot count 用 `hweight8()` 概念解，不要自己寫迴圈數 1 的個數還漏掉 0x00／0xFF 錯誤案例。
- 探索失敗先回保守能力讓來源端降頻，不要直接中止連結訓練。
- 所有非公開 datasheet 的暫存器地址與 Macro 在註解標 `/* 示意地址，非實際晶片規格 */`。
- 睡眠喚醒、熱插拔、輸入切換都要跑一輪，確認 DEFER 行為與 EDID 讀取穩定性。

## 思考題

DP 1.2 §2.7.7.1.5.6.1 與 CTS 4.2.2.5 都要求 DEFER 至少重試 7 次。請去查這兩份文件，回答：這個 7 次是「來源端義務」還是「接收端可以無限回 DEFER 的權利」？如果接收端一直回 DEFER 超過 7 次，規格預期來源端怎麼做？

<details>
<summary>提示</summary>

去看 kernel `drm_dp_i2c_do_msg()` 在 `defer_i2c` 到達上限後的行為，再對照 CTS 4.2.2.5 的測試條件。
</details>

## 常見問題

### DEFER 跟 NACK 差在哪？

DEFER 是「收到了但還沒準備好」，來源端要退避後重試；NACK 是「不支援或位址錯」，重試也不會對。kernel 對 I2C NACK 直接回 `-EREMOTEIO`，對 DEFER 才做退避重試。

### 為什麼 DEFER 至少 7 次，不是 3 次？

7 次是 DP 1.2 §2.7.7.1.5.6.1 與 CTS 4.2.2.5 的要求[^2]。3 次是 I2C adapter 層的 `aux->ddc.retries` 預設值，兩個不同層，別混。

### arbitration quantum 設 5 ms 是規格值嗎？

不是，是設計值。DP 2.1b／CTS 會員文件才有精確時序，本地未持有，標待查證。上線前要對照手上的文件並用 AUX analyzer 實測標定。

### 0xA0 跟 0xA4 是什麼？

0xA0 是 E-DDC 標準 EDID 的 I2C 位址；0xA4 常用來放 DisplayID 2.x，跟 EDID 並存（待查證）。I2C-over-AUX 的封裝時序屬 DP 規格會員章節，標待查證。

## 參考資料

1. Linux kernel，`include/drm/display/drm_dp.h`（官方公開原始碼）：AUX request 與 native／I2C reply 的 2-bit 欄位定義。https://raw.githubusercontent.com/torvalds/linux/master/include/drm/display/drm_dp.h
2. Linux kernel，`drivers/gpu/drm/display/drm_dp_helper.c`（官方公開原始碼）：`drm_dp_i2c_do_msg()` 的 DEFER ≥7 次、NACK 不重試、`aux->ddc.retries = 3`，以及 `drm_dp_lttpr_count()` 的 `hweight8()` 解碼。https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c
3. VESA，"VESA Releases DisplayPort 2.1 Specification"（press release，2022-10-17）：UHBR10／13.5／20、DSC、Panel Replay、DP40／DP80 線材規範。https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
4. displayport-edid-dsc-mst skill（本地 skill）：AUX channel、I2C-over-AUX 讀 EDID、HPD long／short pulse、link training 速查。
5. VESA DisplayPort 2.1 規格全文與 CTS（會員／NDA，本地未持有）：DEFER 等待時間、arbitration 時序、LTTPR discovery 精確時序，標待查證。

[^1]: Linux kernel，include/drm/display/drm_dp.h，DP_AUX_NATIVE_REPLY_* 與 DP_AUX_I2C_REPLY_* 定義（官方公開原始碼；本文對照 master，值隨版本）
[^2]: Linux kernel，drivers/gpu/drm/display/drm_dp_helper.c，drm_dp_i2c_do_msg()；註解引 DP 1.2 §2.7.7.1.5.6.1／§2.7.7.1.6.6.1 與 CTS 4.2.2.5
[^3]: Linux kernel，drm_dp_helper.c，drm_dp_lttpr_count() 以 hweight8() 解 one-hot count；行號隨版本變動，待查證
[^4]: 待查證：DEFER 退避時間、arbitration quantum、LTTPR discovery 精確時序屬 DP 2.1b／CTS 會員文件，本地未持有

> 誠信聲明：情境為「情境模擬（依公開規格推演）」，非真實客戶、機種或認證失敗事件；「某系統廠 ODM」為匿名化描述。AUX reply 編碼、DEFER ≥7 次與 one-hot 解碼出自上述 Linux kernel 公開原始碼；scaler 內部暫存器（`0x2F00` 系列）與 `scaler_aux_write_read()` 為示意，非 RTD／Novatek／MStar 等具名晶片真實規格。退避與 arbitration 參數為設計值，不是規格條文。DP 2.1 全文與 CTS 需 VESA 會員或 NDA，請對照手上文件。
