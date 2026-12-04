---
title: "UHBR20 預測試一直 fail？PHY 合規測試圖樣與 LTTPR 模式切換時序的兩個坑"
date: 2026-12-04
tags: [DisplayPort, UHBR20, PHY CTS, LTTPR, DPCD, 認證]
level: advanced
prerequisites: ["DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告", "DP 2.1 LTTPR 探索時序、AUX DEFER 與 UHBR 非透明模式"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-04
---

## 前置知識

考駕照有兩種關卡：一種是封閉場地的場地考，考官指定你做哪個動作、在哪條線壓線就扣分；另一種是道路駕駛，重點是你能不能平安開到目的地。DisplayPort 的實體層（PHY）也分成這兩種情境。日常開機的連結訓練像道路駕駛，來源端與接收端依照 DPCD 的訓練參數一階一階調等化器；VESA 的 PHY 合規測試（compliance test）則像場地考，測試儀會要求受測裝置進入特定測試模式、送出或接收指定圖樣，並在指定的量測點看眼圖與抖動。兩者都會動到 PHY，但進入方式、圖樣與量測條件完全不同。

另一個常被忽略的角色是 LTTPR（Link Training Tunable PHY Repeater，可調式連結訓練實體層中繼器）。把連結想成一條有轉運站的長路：透明模式（transparent mode）像直達車，來源端看不到中間有幾站，DPCD 讀寫直接穿過去；非透明模式（non-transparent mode）則是每站都要登記，每個 repeater 有自己的 DPCD 位址空間，來源端必須一段一段完成訓練。DP 2.1 的 UHBR（Ultra High Bit Rate）改用 128b/132b 編碼，跟 HBR3 以前的 8b/10b 是兩套規則，訓練階段與降級順序都不一樣[^1]。

先把幾個數字釘住。UHBR10 是 10 Gbps/lane、UHBR13.5 是 13.5 Gbps/lane、UHBR20 是 20 Gbps/lane，四通道 UHBR20 的原始頻寬是 80 Gbps，對應 DP80 線材[^1]。DP 2.1 認證的最低要求是 HBR2 加 DSC，並且至少支援 UHBR、AdaptiveSync SDP、LTTPR、Panel Replay 其中一項[^2]。這代表「有 UHBR20」不等於「認證會過」，中間還卡著 PHY 測試與互操作矩陣。

## 技術核心

一句話定義：PHY 合規測試在驗證實體層送收圖樣與電氣裕度，LTTPR 模式切換則是 UHBR 連結訓練能否開始的前置狀態。兩件事平常分開看沒事，一旦產品同時有 UHBR20 與主動式纜線或 Dock，就會互相放大。

先看整體地圖。圖 1 是模式切換與訓練前置的狀態關係，失敗路徑沒有被藏起來。

```mermaid
%% 圖：LTTPR 模式切換與 UHBR 訓練前置狀態
stateDiagram-v2
    [*] --> Discover
    Discover --> NoRepeater: count = 0
    Discover --> ForceTransparent: count > 0
    ForceTransparent --> SetNonTransparent: 寫 0x55 成功
    SetNonTransparent --> VerifyMode: 寫 0xAA
    VerifyMode --> TrainUHBR: 讀回 0xAA
    VerifyMode --> Rollback: 讀回不符或 AUX 逾時
    Rollback --> TrainLowerRate: 回寫 0x55
    NoRepeater --> TrainUHBR
    TrainUHBR --> [*]
    TrainLowerRate --> [*]
```

圖 1．LTTPR 模式切換與 UHBR 訓練前置狀態（自製，依 Linux kernel 公開序列與 DP 2.1 公開說明整理）。

表 1 只列公開可查的 DPCD 欄位。這裡的「長度」是欄位寬度，不是整塊位址空間的大小；`DP_PHY_REPEATER_CNT` 的精確解碼規則本篇不展開。

表 1．LTTPR 相關 DPCD 欄位（公開定義）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0xF0002 | 1 byte | DP_PHY_REPEATER_CNT | LTTPR 數量／存在與否的欄位，精確解碼待查證 | 待查證 |
| 0xF0003 | 1 byte | DP_PHY_REPEATER_MODE | 模式控制欄位 | 0x55 或 0xAA |
| 同上 | 1 byte | DP_PHY_REPEATER_MODE_TRANSPARENT | 透明模式 | 0x55 |
| 同上 | 1 byte | DP_PHY_REPEATER_MODE_NON_TRANSPARENT | 非透明模式 | 0xAA |

表 1 的位址與數值來自 Linux kernel 的公開定義[^3]。實際寫入前要不要先確認上一輪殘留模式、寫完要等多久、AUX 回 DEFER 時重試幾次，這些屬於規格與 CTS 細節，本篇沒有會員文件就不填數字。

### 先把「正常訓練圖樣」與「合規測試圖樣」分開

正常連結訓練走的是 DPCD 的訓練參數：來源端設定 link rate、lane 數與電壓擺幅／預強調，再依訓練階段送 TPS1、TPS2、TPS2_CDS 之類的圖樣，接收端回報 CR／EQ 結果。這條路徑的圖樣是為了讓兩端調整等化器，不是為了讓測試儀量眼圖。

PHY 合規測試走的是另一條路。測試儀會要求受測裝置進入測試模式，指定要送出的圖樣、lane 對映、scrambler 與編碼狀態，然後在特定的量測點（例如 TP2、TP3_EQ）看波形。這些測試模式的進入方式通常透過 DPCD 測試請求或 AUX 控制，不是使用者插拔螢幕會碰到的流程。具體的圖樣名稱、PRBS 型別、量測遮罩與抖動門檻屬於 VESA 會員 CTS 文件，本篇不列數值，讀者要對照手上的 NDA 文件[^7]。

韌體最常見的誤解，是把「熱插拔後直連 GPU 可以穩定訓練」當成 PHY 沒問題。這兩件事只證明正常路徑可以走，沒有證明場地考會過。反過來說，預測試 fail 也不一定是 PHY 類比設計壞掉，有可能是韌體根本沒把測試模式實作完整，測試儀量到的其實是正常訓練圖樣。

### LTTPR 模式切換要當狀態機，不是一行暫存器寫入

Linux kernel 的 `drm_dp_lttpr_init()` 提供了一個公開可觀察的序列：依 DP v2.0 §3.6.6.1 的註解，先寫透明模式 `0x55`，再寫非透明模式 `0xAA`；如果非透明模式設定失敗，就回滾成透明模式[^4]。這段程式碼不是規格全文，但它點出一個關鍵：模式切換有先後，而且失敗要能退回去。

為什麼要先清成透明模式？因為 repeater 可能還停留在上一輪的狀態。尤其熱插拔、S3 喚醒或多顆 LTTPR 串接時，AUX 可能回 DEFER 或 NACK，部分 repeater 已經收到新值，部分還停在舊值。這時候如果來源端直接寫 `0xAA` 就開始送訓練圖樣，會出現「來源端以為大家都在非透明模式，實際上有一站還在透明模式」的鬼故事。表現在外就是 AUX 回應延遲、訓練逾時，或者訓練看起來過了但後續 DPCD 讀寫位置錯亂。

圖 2 把切換、AUX 重試與讀回確認畫成時序。注意圖中「等待模式穩定」沒有標數字，因為公開資料沒有給出可直接引用的最小時間，這個值必須用實測與規格標定。

```mermaid
%% 圖：non-transparent 模式切換與 AUX 互動
sequenceDiagram
    participant SRC as 來源端
    participant L as LTTPR
    participant SNK as 接收端
    SRC->>L: 寫 0xF0003 = 0x55
    L-->>SRC: AUX ACK
    SRC->>L: 等待模式穩定（時間待查證）
    SRC->>L: 寫 0xF0003 = 0xAA
    alt AUX DEFER 或 NACK
        L-->>SRC: DEFER
        SRC->>SRC: 依重試預算重送
    else ACK
        L-->>SRC: ACK
    end
    SRC->>L: 讀回 0xF0003
    alt 讀回 0xAA
        SRC->>SNK: 啟動分段訓練
    else 讀回 0x55 或讀取失敗
        SRC->>L: 回寫 0x55
    end
```

圖 2．非透明模式切換與 AUX 互動（自製，依公開序列推演；等待時間與重試預算待查證）。

還有一個容易漏掉的條件：UHBR 速率下 LTTPR 被要求使用非透明模式[^5]。也就是說，產品宣告 UHBR20 又掛著 LTTPR，就沒有「用透明模式硬上」這條路。切換失敗時正確的動作是降級或中止，不是把錯誤吞掉繼續訓練。

### UHBR 的降級順序與 LTTPR 狀態要一起重算

舊的 8b/10b 經驗容易讓人反射性先降 lane 數，但 128b/132b 的公開說明是採「下一個最高頻寬」規則，例如四通道 UHBR20 失敗先退四通道 UHBR13.5，而不是先砍成兩通道 UHBR20[^5]。表 2 是這個階梯的整理，實際能不能退到某一階，仍要看 DPCD 能力宣告、線材與 LTTPR 能力。

表 2．UHBR 降級階梯（示意整理）

| 目前組態 | 下一個候選 | 備註 |
|---|---|---|
| 4L UHBR20 | 4L UHBR13.5 | 先降 rate，不先降 lane |
| 4L UHBR13.5 | 4L UHBR10 | 同上 |
| 4L UHBR10 | HBR3 | 跨 128b/132b 與 8b/10b 邊界，訓練模式要重新選 |
| HBR3 以下 | 依產品策略 | 不在本篇範圍 |

表 2 的 rate 名稱與數值來自 VESA 公開資料[^1]；「先降 rate 再降 lane」的規則來自 VESA 公開簡報摘要[^5]。每次 fallback 後都要重新讀 LTTPR 模式與能力，不能沿用上一輪的 context。這一點聽起來像廢話，但實務上很常看到 fallback 函式只改一個 rate 變數，LTTPR 狀態與 training pattern 都還是舊的。

### 韌體修正骨架

下面的程式碼分兩塊：LTTPR 模式切換與 UHBR 降級。DPCD 位址與 `0x55`／`0xAA` 是公開定義；`aux_read_dpcd()`、`aux_write_dpcd()`、延遲與 log 都是示意 API，不是任何真實晶片的規格。等待時間與重試次數用平台參數傳入，不在程式裡寫死。

```c
/* 已查證：Linux kernel include/drm/display/drm_dp.h 公開定義 */
#define DP_PHY_REPEATER_CNT                  0xF0002u
#define DP_PHY_REPEATER_MODE                 0xF0003u
#define DP_PHY_REPEATER_MODE_TRANSPARENT     0x55u
#define DP_PHY_REPEATER_MODE_NON_TRANSPARENT 0xAAu

/* 示意 API：非實際晶片規格 */
/* bool aux_read_dpcd(uint32_t addr, uint8_t *buf, size_t len); */
/* bool aux_write_dpcd(uint32_t addr, uint8_t val); */
/* void scaler_delay_ms(uint32_t ms); */
/* void scaler_log(const char *tag, int code); */

typedef enum {
    LTTPR_MODE_UNKNOWN = 0,
    LTTPR_MODE_TRANSPARENT,
    LTTPR_MODE_NON_TRANSPARENT,
} lttpr_mode_t;

typedef struct {
    uint8_t  lttpr_count;    /* 0 表示無 LTTPR；精確解碼待查證 */
    uint32_t settle_ms;      /* 平台標定值，非規格常數 */
    uint8_t  retry_budget;   /* 平台標定值，非規格常數 */
    lttpr_mode_t mode;
    bool     uhbr_active;
} dp_lttpr_ctx_t;

static bool dp_lttpr_write_verified(dp_lttpr_ctx_t *ctx, uint8_t val)
{
    uint8_t readback = 0;
    uint8_t tries;

    for (tries = 0; tries < ctx->retry_budget; tries++) {
        if (aux_write_dpcd(DP_PHY_REPEATER_MODE, val)) {
            scaler_delay_ms(ctx->settle_ms);
            if (aux_read_dpcd(DP_PHY_REPEATER_MODE, &readback, 1) &&
                readback == val) {
                return true;
            }
        }
        /* AUX DEFER／NACK 的退避策略由平台層處理，這裡只計次 */
        scaler_log("LTTPR_RETRY", tries);
    }
    return false;
}

/* 依公開序列：先 transparent，再 non-transparent；失敗回滾 transparent。 */
static bool dp_lttpr_set_mode(dp_lttpr_ctx_t *ctx, lttpr_mode_t target)
{
    if (ctx == NULL || ctx->lttpr_count == 0) {
        return true;
    }

    if (target == LTTPR_MODE_NON_TRANSPARENT) {
        if (!dp_lttpr_write_verified(ctx, DP_PHY_REPEATER_MODE_TRANSPARENT)) {
            scaler_log("LTTPR_TP_FAIL", -1);
            return false;
        }
        if (!dp_lttpr_write_verified(ctx, DP_PHY_REPEATER_MODE_NON_TRANSPARENT)) {
            (void)aux_write_dpcd(DP_PHY_REPEATER_MODE,
                                 DP_PHY_REPEATER_MODE_TRANSPARENT);
            ctx->mode = LTTPR_MODE_TRANSPARENT;
            scaler_log("LTTPR_NTP_FAIL", -2);
            return false;
        }
        ctx->mode = LTTPR_MODE_NON_TRANSPARENT;
        return true;
    }

    if (!dp_lttpr_write_verified(ctx, DP_PHY_REPEATER_MODE_TRANSPARENT)) {
        scaler_log("LTTPR_TP_FAIL", -3);
        return false;
    }
    ctx->mode = LTTPR_MODE_TRANSPARENT;
    return true;
}

/* 示意：128b/132b 先降 rate。實際能力仍需 DPCD、線材、LTTPR 共同決定。 */
static uint16_t dp_uhbr_next_rate(uint16_t mbps_per_lane)
{
    switch (mbps_per_lane) {
    case 20000: return 13500; /* UHBR20 -> UHBR13.5 */
    case 13500: return 10000; /* UHBR13.5 -> UHBR10 */
    case 10000: return 8100;  /* UHBR10 -> HBR3，跨編碼邊界 */
    default:    return 0;
    }
}
```

模式切換的程式碼刻意做三件事：寫入後讀回、失敗回滾、把等待與重試變成平台參數。這三件事都不炫，但少了任何一件，長纜或 Dock 的間歇性失敗就會變成實驗室裡的幽靈。

PHY 測試模式的控制則是另一組狀態。下面只是一個骨架，用意是提醒「測試模式要有進入、確認、退出」三個動作；測試請求的 DPCD 位址與圖樣編號屬於 CTS 與晶片文件，不在這裡編造。

```c
/* 示意：PHY 合規測試模式入口骨架。
 * test_request_addr／test_status_addr／ready_mask 皆為平台定義，
 * 實際位址與圖樣編號依 VESA CTS 與晶片文件，待查證。 */
typedef struct {
    uint32_t test_request_addr;
    uint32_t test_status_addr;
    uint8_t  ready_mask;
} dp_cts_ctx_t;

static bool phy_cts_enter_pattern(dp_cts_ctx_t *c, uint8_t pattern_id)
{
    uint8_t status = 0;

    if (c == NULL) {
        return false;
    }
    if (!aux_write_dpcd(c->test_request_addr, pattern_id)) {
        return false;
    }
    if (!aux_read_dpcd(c->test_status_addr, &status, 1)) {
        return false;
    }
    return (status & c->ready_mask) != 0;
}
```

讀者如果手上的 scaler SDK 有現成的 test mode API，優先對照 SDK 與 CTS，不要拿這段骨架直接量產。合規測試的價值在於量測條件與流程正確，不在程式碼漂亮。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 在 DVT 階段送測一台支援 DP 2.1 UHBR20 的電競顯示器。實驗室直連 GPU 時，四通道 UHBR20 可以穩定完成連結訓練，工程師因此認為 PHY 沒問題。接上含 LTTPR 的主動式纜線與 Dock 後，VESA DP 2.1 PHY CTS 預測試出現兩類失敗：一是特定合規測試圖樣下眼圖或抖動裕度不足；二是 LTTPR 從透明模式切到非透明模式時，AUX 回應延遲、訓練逾時，甚至出現模式殘留。品牌客戶要求 PVT 前取得認證 logo 資格，工廠則擔心臨時改 PHY 參數會影響既有 HBR3／UHBR10 的良率。

把 AUX trace 與韌體 log 對起來看，問題不是單一暫存器。第一，團隊只驗證正常熱插拔與開機，沒有實作 CTS 要求的測試模式切換與狀態回報，預測試量到的其實是正常訓練圖樣。第二，LTTPR 切換只寫了 `0xAA`，沒有先清 `0x55`，也沒有讀回確認；log 裡只看得到「寫入成功」，看不到 repeater 實際停在哪個模式。第三，等待時間寫死一個很短的固定值，直連時剛好夠，掛上兩顆 LTTPR 與長纜就不夠。第四，UHBR20 失敗後先改成兩通道 UHBR20，而不是先降 rate，LTTPR 的訓練狀態還沿用舊的。

修正分成三層。韌體先把 LTTPR 切換改成「先透明、再非透明、讀回確認、失敗回滾」，等待與重試改成平台標定參數，並把 `0xF0003` 的寫入值、讀回值、DEFER 次數寫進 ring buffer。再來把 fallback 改成先降 rate，每一次 fallback 都重新讀 LTTPR 模式與能力。最後補一張測試矩陣，把 LTTPR 數量（0／1／2）、纜線型態（被動／主動／DP80）、UHBR rate、模式切換與 AUX DEFER 注入放在一起跑。預測試的失敗率明顯下降，但這不等於認證已經通過；正式結果仍要以 VESA 授權測試工具與 ATC 的報告為準[^7]。

## 新人避坑指南

第一，先分清「正常訓練」與「合規測試」。看到 CTS fail 時，不要直接改等化器係數。先確認測試儀要求的是哪一種測試模式、DUT 有沒有真的進入該模式、量測點對不對。這一步沒釐清，後面所有調整都是猜的。

第二，LTTPR 模式切換要看三個值，不是一個。寫入值、讀回值、AUX 回應碼都要進 log。只看寫入函式回傳 true，等於只證明命令送出去了，沒有證明 repeater 換過去了。

第三，不要把等待時間寫死。公開資料沒有給可以直接抄的最小等待時間，這個值要用 AUX analyzer 與不同纜線長度實測標定，還要留 margin。寫死 `10ms` 這種數字，在實驗室會過，在客戶端會死。

第四，UHBR 的 fallback 順序寫進設計文件。128b/132b 先降 rate 再降 lane，跨到 HBR3 時要重新選訓練模式；fallback 後 LTTPR 狀態要重讀，不要沿用。

第五，測試治具與工具要走官方管道。PHY CTS 需要 VESA 授權測試工具與合格治具，送 ATC 前先用同級設備跑 pre-compliance，波形、DPCD log、AUX trace 都留著[^7]。不要拿來源不明的 pattern generator 當正式證據。

## 思考題

假設你在 AUX log 看到 `0xF0003` 寫入 `0xAA` 成功，但讀回一直是 `0x55`，而且訓練在 UHBR20 一定逾時。你會先懷疑 AUX 寫入沒到 repeater、repeater 不支援非透明模式，還是來源端讀錯位址？請寫出你的驗證順序，以及每一步要看哪一個證據。

<details>
<summary>參考思路</summary>

先確認讀寫位址與 LTTPR 數量解碼是否正確，再看 AUX 回應碼是 ACK、DEFER 還是 NACK。ACK 但讀回舊值，代表寫入到了但 repeater 沒接受或還沒穩定；DEFER 代表匯流排忙，要依預算重試；NACK 則要懷疑位址或能力。接著用單一 LTTPR、短纜線重測，排除多站與線材因素。最後對照規格與 CTS 對非透明模式的必要條件，確認不是產品根本不支援。每一步都要有 log 或波形，不能只用「感覺」。
</details>

## 常見問題

### 非透明模式一定要先寫透明模式嗎？

依 Linux kernel 公開的 `drm_dp_lttpr_init()` 序列，是先寫透明模式再寫非透明模式，失敗時回滾透明模式[^4]。這段程式碼不是規格全文，但它反映了「先清殘留狀態、再切換、失敗可退」的工程需求。實務上建議照這個順序做，並用讀回確認，不要只依賴寫入函式的回傳值。

### 為什麼 UHBR 速率下 LTTPR 要用非透明模式？

VESA 公開簡報指出，UHBR rates 下 LTTPR 是 mandated non-transparent mode[^5]。具體的規格條文與例外條件屬會員文件，本篇不展開。對韌體的意義很直接：產品宣告 UHBR 又掛 LTTPR 時，切換失敗就不能假裝沒事繼續訓練，要降級或中止。

### PHY CTS fail 一定是硬體問題嗎？

不一定。常見情況是韌體沒有實作測試模式的進入、圖樣切換、lane 對映或狀態回報，測試儀量到的不是它要的圖樣。另一個常見情況是量測治具或校準有問題。先把「測試模式有沒有真的進去」與「量測點對不對」查清楚，再來談 PHY 參數。

### fallback 為什麼不先降 lane 數？

128b/132b 的公開說明是採「下一個最高頻寬」規則，例如四通道 UHBR20 先退四通道 UHBR13.5[^5]。先降 lane 數會讓頻寬掉得更多，也可能讓 LTTPR 的分段訓練與 capability 判斷更混亂。實際策略仍要依產品定義與 DPCD 能力宣告，不能只看一條通則。

## 參考資料

[^1]: VESA, "VESA Releases DisplayPort 2.1 Specification", 2022-10-17，官方新聞稿。https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/
[^2]: VESA Compliance, "Home"，官方合規頁。https://compliance.vesa.org/home
[^3]: Linux kernel, `include/drm/display/drm_dp.h`，LTTPR DPCD 欄位公開定義（`DP_PHY_REPEATER_CNT` 0xF0002、`DP_PHY_REPEATER_MODE` 0xF0003、TRANSPARENT 0x55、NON_TRANSPARENT 0xAA），官方原始碼。https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/drm/display/drm_dp.h
[^4]: Linux kernel, `drivers/gpu/drm/display/drm_dp_helper.c`，`drm_dp_lttpr_init()` 依 DP v2.0 §3.6.6.1 註解的 transparent→non-transparent 序列與失敗回滾，官方原始碼。https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/gpu/drm/display/drm_dp_helper.c
[^5]: VESA, "DisplayPort 2.1 PHY CTS and DP2.1 Updates"，Taipei Workshop Oct 2025，官方簡報 PDF；本回合依研究筆記摘要引用，UHBR 下 mandated non-transparent mode 與 128b/132b next-highest-BW fallback 的細節待查證。https://vesa.org/wp-content/uploads/2025/10/VESA-Taipei-Workshop_Oct-2025.pdf
[^6]: DisplayPort.org, "FAQ"，官方 FAQ。https://www.displayport.org/faq/
[^7]: VESA, "Authorized Test Tools"，官方頁面；具體工具能力與 CTS 覆蓋以廠商、MOI 與 CTS 文件為準。https://vesa.org/authorized-test-tools/
