---
title: "HDCP 2.3 一斷就黑屏、重插才活？HDMI AKE 狀態機與 RxStatus 輪詢逾時的三個坑"
date: 2026-12-08
tags: [HDCP, HDMI, AKE, RxStatus, REAUTH_REQ, 認證]
level: advanced
prerequisites: ["HDMI 2.1 FRL link training 與 SCDC", "HDCP 2.3 授權、key 管理、repeater 與 CTS"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-08
---

## 前置知識

HDCP 2.3 在 HDMI 上做的事，用一句話講：來源端（source）與接收端（sink）在送加密內容之前，先對一組暗號，建立一把只有兩邊知道的共用密鑰；之後再持續確認「暗號沒被中途打斷」。對暗號的過程叫 AKE（Authentication and Key Exchange），持續確認的過程叫 link integrity check。只要中間有一段沒接好，接收端就要主動通知來源端「我們重對一次暗號」，否則來源端會繼續送加了密、但接收端解不開的內容，畫面就是黑的。

把這件事想成社區大門的門禁。AKE 是第一次核對身分、發臨時通行碼；link integrity 是門禁系統每隔一段時間確認通行碼沒被複製或干擾。接收端門口掛一塊公告板，叫 RxStatus，上面寫著「要不要重新認證（REAUTH_REQ）」、「repeater 準備好了沒（READY）」、「有沒有訊息要給來源端讀（Message_Size）」。來源端在認證完成後至少每秒來看一次公告板。公告板沒更新，來源端就不知道要重對暗號，只能一直送黑畫面。

幾個英文術語先交代清楚。Locality check 是確認對方真的在附近、不是遠端重放攻擊的步驟；repeater 是中間會轉送訊號的裝置（例如帶 HDMI 輸出的擴大機或串接盒）；HDCP_HPD 是接收端用來通知來源端「這條連結的 HDCP 狀態變了」的硬體訊號線。新手最常混淆的是：RxStatus 是協定層的軟體公告板，HDCP_HPD 是電氣層的實體訊號，兩者都可以用來觸發重新認證，但規格要求你選一條路走，不要兩條一起亂拉。

## 技術核心

HDCP 2.3 接收端的核心，是一個由 AKE_Init 驅動、以 RxStatus 對外回報的狀態機。整個流程如下：來源端送 AKE_Init 開始認證，接收端回 AKE_Send_Cert；來源端驗證憑證後送 AKE_No_Stored_km，接收端回 AKE_Send_H_prime 與 pairing 資料；接著來源端送 AKE_Stored_km 或走 Locality check；最後送 SKE_Send_Eks 完成密鑰交換，接收端在時限內 assert READY。repeater 還要多一段：READY 之後等 RepeaterAuth_Send_Ack，並把下游拓樸的 ReceiverID_List 準備好。

```mermaid
%% 圖：HDCP 2.3 on HDMI 的 AKE 到 READY 握手
sequenceDiagram
    participant TX as 來源端（source）
    participant RX as 接收端（sink）
    TX->>RX: AKE_Init
    RX-->>TX: AKE_Send_Cert（100 ms 內可讀）
    TX->>RX: AKE_No_Stored_km
    RX-->>TX: AKE_Send_H_prime（1 s 內可讀）
    TX->>RX: SKE_Send_Eks
    RX-->>TX: assert READY（3 s watchdog 內）
    TX->>RX: 輪詢 RxStatus（至少每秒一次）
```

圖 1．HDCP 2.3 on HDMI 的 AKE 到 READY 握手與時間窗（依 DCP LLC 公開規格重繪）。

先把整張地圖記住：RxStatus 是接收端對外回報認證狀態的窗口，所有「來源端該不該重來」的判斷都收斂在這裡。下面這張表是 RxStatus 的關鍵欄位，位址 0x70 是規格定義的 HDCP port offset，屬於公開資訊。

表 1．HDCP 2.3 RxStatus 關鍵欄位（依 DCP LLC 公開規格整理）

| 位址 | 位元 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| 0x70 | bit 11 | REAUTH_REQ | 接收端要求來源端重新認證 | 1 = 要求重認證 |
| 0x70 | bit 10 | READY | repeater 已完成下游準備 | 1 = 就緒 |
| 0x70 | bit 9:0 | Message_Size | 待來源端讀取的訊息長度 | 0 = 無訊息 |

表 1 的位元位置與語義取自 HDCP on HDMI Specification Rev 2.3 的 Table 2.8[^1]。要注意 Message_Size 是「待讀訊息長度」，不是固定常數；來源端讀完 Read_Message（0x80）之後，這個欄位會被接收端重置。

### 三個時間窗別混用

認證過程有幾個常被寫死的數字，每一個都有各自的用途，混用就會在實驗室邊界測試翻車。表 2 把規格明訂的時間窗整理出來，寫進韌體時建議每個都給一個具名常數，不要用魔術數字。

表 2．HDCP 2.3 on HDMI 認證關鍵時間窗（依 DCP LLC 公開規格整理）

| 事件 | 時限 | 出處 | 韌體常數建議 |
| --- | --- | --- | --- |
| AKE_Send_Cert 可被讀取 | 100 ms | Spec Section 2.2 | `HDCP2_AKE_SEND_CERT_MS` |
| AKE_Send_H_prime 可被讀取 | 1 s | Spec Section 2.2 | `HDCP2_AKE_SEND_HPRIME_MS` |
| READY assert（SKE_Send_Eks 後） | 3 s | Spec Section 2.5.1.1／Table 2.8 | `HDCP2_READY_WATCHDOG_MS` |
| RepeaterAuth_Send_Ack 收到 | 2 s | Spec Section 2.5.1.1 | `HDCP2_SEND_ACK_MS` |
| 來源端輪詢 RxStatus | 至少每秒一次 | Spec Section 2.6／2.10.3 | 接收端需隨時可讀 |

> **注意**
> 100 ms 是「Send_Cert 可被讀取」，不是整段 AKE 的時間；3 s 是 READY watchdog，不是 Ack 逾時。把 2 s 和 3 s 對調，repeater 拓樸就會出現「來源端已放棄、接收端還卡在等待」的錯位。

還有一個歷史遺毒：HDCP 2.3 on HDMI 的 Errata（2021-07-01）明確要求刪除 Section 2.3 的 20 ms watchdog timer 參照[^2]。早期實作如果還留著這個 20 ms 計時器，會在合法但較慢的回應下提前中止認證，症狀就是「大部分機器會過、慢一點的來源端偶發黑屏」。

### Link integrity 失敗：50 個連續 ECC 錯誤

認證完成後，接收端要持續檢查 data island packet 的 ECC。規格要求：當接收端偵測到連續 50 個帶 ECC 錯誤的 data island packet 時，最遲必須判定 cipher synchronization 遺失[^3]。判定遺失後，接收端可以二選一：assert RxStatus 的 REAUTH_REQ，或對上游 de-assert HDCP_HPD。重點是「選一個」，而且要真的做，不能只計數不動作。

這裡最常見的 bug 是計數器與觸發條件脫鉤。例如中斷服務常式（ISR）只把錯誤次數加一，卻在另一個工作佇列才判斷門檻，結果門檻到了、REAUTH_REQ 卻被後面的正常封包把計數清零，永遠觸發不了。比較穩的做法是把「連續錯誤計數」與「觸發重認證」放在同一條路徑，並在觸發後把計數歸零，等下一次 AKE_Init 再重新開始。

```mermaid
%% 圖：Link integrity 失敗後的 REAUTH_REQ 決策
stateDiagram-v2
    [*] --> Authenticated
    Authenticated --> EccCounting: 收到 ECC 錯誤封包
    EccCounting --> Authenticated: 收到正常封包（計數歸零）
    EccCounting --> ReauthRequested: 連續錯誤達 50
    ReauthRequested --> Unauth: assert REAUTH_REQ 或 de-assert HDCP_HPD
    Unauth --> Authenticated: 收到 AKE_Init 並完成認證
```

圖 2．Link integrity 失敗後的 REAUTH_REQ 決策與回退路徑（依 DCP LLC 公開規格重繪）。

### AKE_Init 必須把 RxStatus 清乾淨

規格 Table 2.8 寫得很清楚：REAUTH_REQ 必須在每一次由 AKE_Init 發起的新認證時被接收端重置；READY 必須在每一次 AKE_Init 指示的新認證請求時被 repeater 重置；Message_Size 則在來源端開始讀 Read_Message（0x80）時被重置為 0[^1]。如果 ISR 或工作佇列只清一部分欄位，就會留下舊狀態：READY 殘留 1，來源端以為 repeater 早就好了；Message_Size 非零，來源端誤判有訊息可讀，結果讀到舊資料。

把重置做成單一入口，是避免這類殘留最便宜的方法。下面的修正骨架把「AKE_Init 重置」、「ECC 連續錯誤」、「Message_Size 歸零」與「timeout 常數」集中管理，暫存器位址以示意名稱表示。

```c
#include <stdint.h>
#include <stdbool.h>

/* 示意位址，非實際晶片規格：HDCP2 RX 狀態由 SoC/HDCP block 暴露 */
#define REG_HDCP2_RX_STATUS   /* 示意位址，非實際晶片規格 */ 0x0000u
#define REG_HDCP2_ECC_ERR_CNT /* 示意位址，非實際晶片規格 */ 0x0008u

/* Table 2.8（公開規格）：RxStatus bit 11 REAUTH_REQ、bit 10 READY、bit 9:0 Message_Size */
#define RXSTATUS_REAUTH_REQ_BIT (1u << 11)
#define RXSTATUS_READY_BIT      (1u << 10)
#define RXSTATUS_MSG_SIZE_MASK  0x03FFu

/* Spec 定義的時間窗（公開） */
#define HDCP2_ECC_LOSS_SYNC_CONSECUTIVE 50u   /* Section 2.6 */
#define HDCP2_AKE_SEND_CERT_MS          100u  /* Section 2.2 */
#define HDCP2_AKE_SEND_HPRIME_MS        1000u /* Section 2.2 */
#define HDCP2_READY_WATCHDOG_MS         3000u /* Section 2.5.1.1／Table 2.8 */
#define HDCP2_SEND_ACK_MS               2000u /* Section 2.5.1.1 */

/* Errata（2021-07-01）已刪除 Section 2.3 的 20 ms watchdog，不得再使用 */
#define HDCP2_LEGACY_20MS_WATCHDOG_MS   0u

typedef enum {
    HDCP2_ST_UNAUTH = 0,
    HDCP2_ST_AKE,
    HDCP2_ST_AUTHENTICATED,
    HDCP2_ST_REPEATER_WAIT_READY,
} hdcp2_state_t;

typedef struct {
    hdcp2_state_t st;
    uint16_t rxstatus;          /* mirror HDCP port offset 0x70 的公開欄位佈局 */
    uint32_t consecutive_ecc_err;
    bool hpd_low_requested;
} hdcp2_ctx_t;

static void hdcp2_port_write_rxstatus(hdcp2_ctx_t *ctx)
{
    /* 示意：實際透過 HDCP2 RX block 的 port register window 更新 0x70 */
    (void)ctx;
}

static void hdcp2_clear_on_ake_init(hdcp2_ctx_t *ctx)
{
    /* Table 2.8：AKE_Init 發起新認證時重置 REAUTH_REQ、READY、Message_Size */
    ctx->rxstatus &= (uint16_t)~(RXSTATUS_REAUTH_REQ_BIT |
                                 RXSTATUS_READY_BIT |
                                 RXSTATUS_MSG_SIZE_MASK);
    ctx->consecutive_ecc_err = 0u;
    ctx->hpd_low_requested = false;
    ctx->st = HDCP2_ST_AKE;
    hdcp2_port_write_rxstatus(ctx);
}

static void hdcp2_request_reauth(hdcp2_ctx_t *ctx, bool use_hpd)
{
    /* Section 2.6：REAUTH_REQ 或 HDCP_HPD 二選一，不要同時亂觸發 */
    if (use_hpd) {
        ctx->hpd_low_requested = true;
        /* 示意：呼叫 HDMI HPD 控制路徑，另需遵守 HPD 脈寬與 debounce */
    } else {
        ctx->rxstatus |= RXSTATUS_REAUTH_REQ_BIT;
        hdcp2_port_write_rxstatus(ctx);
    }
    ctx->st = HDCP2_ST_UNAUTH;
}

void hdcp2_on_ake_init(hdcp2_ctx_t *ctx) { hdcp2_clear_on_ake_init(ctx); }

void hdcp2_on_data_island_ecc(bool ecc_error, hdcp2_ctx_t *ctx)
{
    if (ctx->st != HDCP2_ST_AUTHENTICATED) {
        return;
    }
    if (ecc_error) {
        if (ctx->consecutive_ecc_err < 0xFFFFFFFFu) {
            ctx->consecutive_ecc_err++;
        }
        if (ctx->consecutive_ecc_err >= HDCP2_ECC_LOSS_SYNC_CONSECUTIVE) {
            /* Section 2.6：連續 50 個帶 ECC 錯誤即判定同步遺失 */
            hdcp2_request_reauth(ctx, false);
        }
    } else {
        ctx->consecutive_ecc_err = 0u;
    }
}

void hdcp2_on_read_message_start(hdcp2_ctx_t *ctx)
{
    /* Table 2.8：來源端開始讀 Read_Message（0x80）時 Message_Size 歸零 */
    ctx->rxstatus &= (uint16_t)~RXSTATUS_MSG_SIZE_MASK;
    hdcp2_port_write_rxstatus(ctx);
}

bool hdcp2_ready_watchdog_expired(uint32_t ms_since_ske_send_eks)
{
    return ms_since_ske_send_eks > HDCP2_READY_WATCHDOG_MS;
}

bool hdcp2_ack_timeout(uint32_t ms_since_ready_asserted)
{
    return ms_since_ready_asserted > HDCP2_SEND_ACK_MS;
}
```

上面的常數與欄位都對齊公開規格；`REG_HDCP2_RX_STATUS`、`REG_HDCP2_ECC_ERR_CNT` 這類位址是示意名稱，實際值要查手上 SoC／HDCP IP 的 NDA 文件，不能當成 RTD／Novatek／MStar 的真實位址。

### 測試端怎麼觀測

驗證時最好從來源端角色去輪詢 RxStatus，觀察 REAUTH_REQ 何時被 assert、READY 何時到位、Message_Size 有沒有殘留。下面的 Python 片段只是解碼示意，實際讀取方式依測試設備 SDK 而異，不宣稱任何儀器私有 API。

```python
# 示意：HDCP 2.3 RxStatus 觀測腳本
# RxStatus 欄位語義原文指到 DCP LLC HDCP on HDMI Spec Rev 2.3 Table 2.8；PDF 頁碼見註腳（待查證）
# 未查證：transport.read_word 屬抽象介面，非特定儀器 SDK。示意，回傳值未檢查，待查證，不可照抄
from dataclasses import dataclass

RXSTATUS_REAUTH_REQ = 1 << 11
RXSTATUS_READY = 1 << 10
RXSTATUS_MSG_SIZE_MASK = 0x03FF

@dataclass
class RxStatus:
    raw: int
    reauth_req: bool
    ready: bool
    message_size: int

    @classmethod
    def decode(cls, raw: int) -> "RxStatus":
        return cls(
            raw=raw & 0xFFFF,
            reauth_req=bool(raw & RXSTATUS_REAUTH_REQ),
            ready=bool(raw & RXSTATUS_READY),
            message_size=raw & RXSTATUS_MSG_SIZE_MASK,
        )

def poll_rxstatus(transport, addr_0x70: int = 0x70, polls: int = 5) -> list[RxStatus]:
    """示意：輪詢頻率至少要能覆蓋來源端每秒一次的讀取節奏。"""
    out = []
    for _ in range(polls):
        out.append(RxStatus.decode(transport.read_word(addr_0x70)))
    return out
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某顯示器平台 A 在 DVT 階段送測 HDMI HDCP 2.3 相容性，測試設備扮演來源端。實驗室回報三個症狀：第一，完成 AKE 進入 authenticated 狀態後，測試刻意製造 link integrity 失敗，接收端卻沒有在預期時間內 assert REAUTH_REQ，來源端持續送加密內容，畫面黑屏；第二，repeater 拓樸下 READY 逾時處理不一致，來源端 watchdog 到期後放棄認證，接收端卻卡在等待；第三，來源端重試 AKE 時，接收端沒清乾淨 RxStatus，留下舊的 REAUTH_REQ／READY／Message_Size。

量測端的現象很典型：黑屏時段裡，來源端 log 顯示它仍在送加密影格，但沒有收到 REAUTH_REQ；用測試工具週期性讀 0x70，可以看到 authenticated 後的 REAUTH_REQ 一直是 0，即使 ECC 錯誤已經連續出現超過門檻。另一條線索是重認證時 READY 已經先亮，來源端卻讀不到對應訊息，因為 Message_Size 還停在上一輪的值。

協定層分析把三個症狀收斂到同一條狀態機：ECC 計數只在 ISR 累加、門檻判斷在別的工作佇列，兩者被正常封包插隊清零；AKE_Init 只清了 REAUTH_REQ，漏掉 READY 與 Message_Size；加上早期 20 ms watchdog 殘留，讓合法的慢回應被提前中止。把重置、計數、觸發全部收斂到單一出口，並把 20 ms 計時器移除後，三個症狀一起消失。對終端使用者來說，這就是「接某台串流盒偶發黑屏、重插 HDMI 才恢復」的那種客訴；根因不在線材，而在接收端公告板沒有即時更新。

## 新人避坑指南

看懂三個地方，就能避掉大半的 HDCP 2.3 黑屏問題。

第一，先確認你清的是哪幾個欄位。AKE_Init 進來時，REAUTH_REQ、READY、Message_Size 三個都要處理，不要只清最顯眼的 REAUTH_REQ。把重置寫成單一函式，所有進入點都呼叫它。

第二，把 ECC 連續錯誤的計數與觸發放在同一條路徑。連續的意思是中間只要出現一個正常封包就歸零；不要讓不同優先權的工作佇列各自維護一份計數，否則門檻永遠對不齊。

第三，REAUTH_REQ 與 HDCP_HPD 是二選一的策略。選 REAUTH_REQ 就別同時拉 HPD；選 HPD 就別忘了 HPD 的脈寬與 debounce 要另外回歸。兩種訊號同時亂跳，來源端狀態機反而會走進非預期路徑。

> **提示**：把 100 ms、1 s、2 s、3 s 寫成四個具名常數，並在 code review 時確認沒有人把 2 s 與 3 s 對調。這種低級錯誤在實驗室最難重現，因為它只在特定來源端的重試節奏下才會踩到。

> **待查證**
> 平台 A 的 HDCP2 RX block 實際暫存器位址、ECC 錯誤計數器寬度與中斷語義屬 SoC／SDK NDA 資料；本文的位址皆為示意，需以手上授權文件確認。

## 思考題

規格允許接收端在判定 cipher synchronization 遺失後，選擇 assert REAUTH_REQ 或 de-assert HDCP_HPD。請你查 HDCP 2.3 on HDMI 的 CTS，找出這兩條路徑各自對應的測試案例，並說明為什麼「同一台機器兩種都做」反而可能讓來源端狀態機卡住。

<details>
<summary>提示（先自己想再看）</summary>

關鍵在於來源端對兩種訊號的處理路徑不同：REAUTH_REQ 走 RxStatus 輪詢，HDCP_HPD 走熱插拔事件。兩者同時發生時，來源端可能一邊準備重讀 EDID、一邊準備重啟 AKE，兩個狀態機互相等待。先確認你的產品政策只選一條路，再去看 CTS 對應案例。
</details>

## 常見問題

### REAUTH_REQ 一直亮著，是不是代表接收端壞了？

不一定。REAUTH_REQ 是「要求重新認證」的旗標，來源端完成新一輪 AKE 時，接收端應該在 AKE_Init 時把它清掉。如果它一直亮著、來源端也不重認證，先檢查來源端是否真的每秒輪詢 RxStatus，以及接收端是否在 AKE_Init 有正確重置。旗標本身不是錯誤碼，狀態機沒收斂才是。

### 為什麼規格說 50 個連續 ECC 錯誤，我寫 50 卻還是偶發不觸發？

常見原因是「連續」的定義沒落實。中間只要出現一個正常封包就該歸零；如果你的計數器放在 ISR、判斷放在另一個 task，正常封包可能先把計數清了，task 永遠看不到 50。把計數與判斷放在同一條路徑，並在觸發後歸零，會穩定很多。

### 20 ms watchdog 為什麼不能留？

HDCP 2.3 on HDMI 的 Errata（2021-07-01）已要求刪除 Section 2.3 的 20 ms watchdog 參照[^2]。留著它，會在合法但較慢的回應下提前中止認證，症狀是「大部分來源端會過、慢一點的偶發黑屏」。移除後改用規格明訂的 3 s READY watchdog 與 2 s Ack 逾時。

### 我可以用 HDCP_HPD 取代 REAUTH_REQ 嗎？

可以，規格允許二選一，但要把 HPD 的電氣時序與 debounce 一起做完。用 HPD 的好處是來源端會走熱插拔重讀路徑，壞處是它會連帶影響 EDID 重讀與整個連結重建，代價比單純 assert REAUTH_REQ 高。產品政策選定一條路後，就要在回歸測試固定住，不要讓兩條路徑互相觸發。

## 參考資料

- DCP LLC, HDCP on HDMI Specification Rev 2.3, February 28, 2018（官方公開下載）。<https://www.digital-cp.com/sites/default/files/specifications/HDCP%20on%20HDMI%20Specification%20Rev2_3.pdf>
- DCP LLC, Errata to HDCP on HDMI Specification Revision 2.3, July 1, 2021（官方公開下載）。<https://www.digital-cp.com/sites/default/files/specifications/HDCP%202_3_HDMI_Errata_v1_0.pdf>
- DCP LLC, HDCP 2.3 on HDMI Compliance Test Specification Rev 1.0, October 20, 2018（官方公開下載）。<https://www.digital-cp.com/sites/default/files/specifications/HDCP%202.3%20on%20HDMI%20Compliance%20Test%20Sepcification%20Rev%201.0.pdf>
- DCP LLC, Errata to HDCP 2.3 on HDMI Compliance Test Specification 1.0, March 10, 2022（官方公開下載）。<https://www.digital-cp.com/sites/default/files/specifications/Errata%20to%20HDCP%202.3%20on%20HDMI%20Compliance%20Test%20Specification%201.0.pdf>
- HDMI Licensing Administrator, HDMI 2.1 Specification Overview（官方公開頁面，僅作背景）。<https://www.hdmi.org/spec/hdmi2_1>

[^1]: DCP LLC, HDCP on HDMI Specification Rev 2.3（2018-02-28），Table 2.7／Table 2.8（RxStatus 欄位與重置要求）；PDF 頁碼待查證。
[^2]: DCP LLC, Errata to HDCP on HDMI Specification Revision 2.3（2021-07-01），刪除 Section 2.3 之 20 ms watchdog timer 參照；PDF 頁碼待查證。
[^3]: DCP LLC, HDCP on HDMI Specification Rev 2.3（2018-02-28），Section 2.6 Link Integrity Check（連續 50 個 data island packet ECC 錯誤即判定同步遺失）；PDF 頁碼待查證。
