---
title: "QMS 切換還是黑屏、顏色還跑掉？HDMI 2.1b VRR 轉換與 HF-VSIF／AVI InfoFrame 協調的三個坑"
date: 2026-12-11
tags: [HDMI, QMS, VRR, HF-VSIF, AVI InfoFrame, EDID, HF-VSDB]
level: advanced
prerequisites: ["HDMI 2.1 FRL 連結訓練與 SCDC", "HDMI VRR／ALLM／QMS 在 monitor 端的實作", "EDID 1.4 + CTA-861 extension 設計"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-11
---

## 前置知識

先講一個畫面感：你在看一支預告片，前段是 24 Hz 的電影感，切到後段變成 60 Hz 的流暢畫面。傳統播放器遇到這種影格率改變，會先把輸出停掉、重新對時脈、再重新同步，中間就是那一下黑屏；有些播放器比較聰明，會複製影格硬撐，但動作看起來會抖。HDMI 的 QMS（Quick Media Switching，快速媒體切換）想做的事，就是讓這一段「換影格率」像自排車換檔一樣，車子不用停、乘客也不用下車。

要理解 QMS，得先分清楚三個名稱：

- **VRR（Variable Refresh Rate，可變更新率）**：讓輸出更新率跟著來源端（source）送影格的節奏走，不必死守固定值[^vrr]。
- **QMS**：建立在 VRR 機制上的一種「內容切換」用法。公開說明的情境是解析度不變、只有影格率改變時，QMS 可以在影格率之間即時切換，消除黑屏期間[^qms]。
- **InfoFrame（資訊封包）**：跟著影像一起送的旁路資料。AVI InfoFrame 帶影像格式（色彩空間、RGB／YCC、量化範圍等），其欄位定義源自 CTA-861 系列[^cta]；HF-VSIF（HDMI Forum Vendor Specific InfoFrame）帶廠商自訂的遊戲與媒體資訊。封包本身不畫在畫面上，但它決定 scaler 要用哪一組色彩與時序參數。

HDMI 2.1 把 VRR、QMS、ALLM、QFT 這類遊戲與媒體功能納入規格[^hdmi21]，這也是為什麼 QMS 的實作會跟 VRR 綁在一起。

換句話說，QMS 不是「換一條新的影像管線」，而是「同一條管線、只調轉速」。韌體最常犯的錯，就是把「調轉速」當成「整台機器重開」。

## 技術核心

一句話定義：QMS 是在解析度維持不變、只有影格率改變時，透過 VRR 機制讓接收端（sink）不必重建整條顯示管線就能切換影格率的流程[^qms]。

先把切換流程與三層狀態面攤開來看（圖 1）。你會發現黑屏與色偏其實發生在不同層，如果只看其中一層，就會出現「連結沒斷但畫面黑了」或「畫面沒黑但顏色錯了」的矛盾。

```mermaid
%% 圖：QMS 切換時的三層協調
sequenceDiagram
    participant SRC as 來源端 Source
    participant RX as HDMI RX
    participant SC as Scaler／CSC
    participant PN as Panel
    SRC->>RX: 影格率改變（解析度不變）
    SRC->>RX: HF-VSIF／VRR 參數更新
    SRC->>RX: AVI InfoFrame（色彩／量化欄位）
    RX->>RX: 比對解析度是否改變
    alt 解析度不變且 VRR active
        RX->>SC: 只更新 VRR timing
        Note over SC: 不重建 scaler 管線
        SC->>PN: 面板 timing 微調（目標：無黑屏）
    else 解析度改變或 VRR 關閉
        RX->>SC: 完整 mode-set
        SC->>PN: 重建 timing（可能短暫黑屏）
    end
```

圖 1．QMS 切換時，連結層、封包層與顯示管線層的協調順序（依公開規格推演）。

### QMS 在規格上到底允許什麼

公開頁面講得很克制：QMS 用 HDMI VRR 機制，在解析度不變、只換影格率時消除黑屏[^qms]。沒有 QMS 時，系統可能重複影格補償影格率差異（造成 motion judder），或在影格率改變時重新鎖定時脈並重新同步（造成 A/V blackout）[^qms]。這段描述就是韌體必須守住的邊界，見表 1。

表 1．QMS 的公開邊界條件與對應韌體檢查點

| 條件 | 公開描述 | 韌體檢查點 | 來源 |
|---|---|---|---|
| 解析度 | 解析度維持不變 | 比對 hactive／vactive，改變就走一般 mode-set | [^qms] |
| 影格率 | 只有影格率改變 | 只更新 VRR timing，不重建 scaler／面板管線 | [^qms] |
| 機制 | 使用 VRR | 確認 VRR active，關閉就退回一般路徑 | [^qms] |
| 影格率舉例 | 串流或 Blu-ray 預告片可能 24／50／60 Hz | 測試矩陣要涵蓋這些切換點，不可外推為規格上下限 | [^qms] |

注意：24／50／60 Hz 只是公開頁面的舉例，不是規格的最小／最大值。把舉例當成規格上限寫進宣告或測試門檻，是很常見的誤讀（待查證：QMS 允許的影格率範圍需對照 HDMI 2.1b Specification）。

### 三層狀態面：連結、封包、顯示管線

QMS 失敗很少是「某個 bit 沒設」這麼單純，它橫跨三個狀態面。表 2 把三層拆開，對應各自的症狀與要看的欄位。

表 2．QMS 的三層狀態面（依公開規格推演）

| 層 | 誰負責 | 失敗症狀 | 要看的欄位／狀態 |
|---|---|---|---|
| 連結層 | TMDS／FRL、VRR 是否 active | 連結沒斷但畫面黑一下 | VRR active 旗標、連結穩定狀態 |
| 封包層 | HF-VSIF、AVI InfoFrame 更新時機 | 畫面沒黑但短期色偏 | AVI valid、色彩空間、量化範圍欄位 |
| 顯示管線層 | scaler／CSC／OSD／面板 timing | 全畫面黑 1 到 2 秒（情境模擬，非規格常數） | 是否誤觸發完整 mode-set |

韌體只看其中一層，就會把「封包更新」誤當成「時序改變」，或把「VRR 掉線」誤當成「模式切換」。所以狀態機的守門條件必須同時涵蓋三層。

### 狀態守門：把「不是 QMS」的情況擋在門外

圖 2 是接收端建議的 QMS 狀態機。關鍵在兩條守門線：解析度一變就走 MODESET；VRR 一掉就回 STABLE。只有在「解析度不變、VRR active、QMS 已協商」三個條件同時成立時，才進 QMS_ACTIVE 只更新 timing。

```mermaid
%% 圖：Sink 端 QMS 狀態機
stateDiagram-v2
    [*] --> STABLE
    STABLE --> QMS_ACTIVE: VRR active 且解析度不變
    STABLE --> MODESET: 解析度改變
    QMS_ACTIVE --> QMS_ACTIVE: 影格率改變（只更新 timing）
    QMS_ACTIVE --> STABLE: VRR 關閉或 HF-VSIF 停止宣告
    MODESET --> STABLE: timing 重建完成
    MODESET --> [*]: 無訊號
```

圖 2．接收端 QMS 狀態機；解析度改變與 VRR 掉線都要有回退路徑（依公開規格推演）。

對應的守門程式碼如下。注意：暫存器巨集與位址都是示意名稱，不是任何 Realtek／Novatek／MStar／聯發科 SDK 的真實定義。

```c
/* 示意位址，非實際晶片規格 */
#define REG_HDMI_RX_STATUS      0xF000u  /* 示意：HDMI RX 狀態 */
#define REG_VRR_ACTIVE          0xF004u  /* 示意：VRR active 旗標 */
#define REG_AVI_INFO_VALID      0xF010u  /* 示意：AVI InfoFrame valid */
#define REG_AVI_INFO_BUF        0xF014u  /* 示意：AVI InfoFrame 緩衝區起始 */
#define REG_HFVSIF_VALID        0xF030u  /* 示意：HF-VSIF valid */
#define REG_TIMING_HACTIVE      0xF100u  /* 示意：目前水平有效像素 */
#define REG_TIMING_VACTIVE      0xF104u  /* 示意：目前垂直有效像素 */

#define HDMI_RX_STABLE          0x01u
#define VRR_ACTIVE              0x01u

typedef struct {
    uint16_t hactive;
    uint16_t vactive;
    uint8_t  qms_enabled;   /* 由 EDID／HF-VSDB 能力與來源端協商結果決定，示意 */
    uint8_t  qms_active;    /* 執行期狀態：VRR active 且解析度不變 */
} hdmi_qms_ctx_t;

static hdmi_qms_ctx_t g_qms;

static uint16_t rd16(uint32_t addr); /* 示意：底層暫存器讀取 */
static uint8_t  rd8(uint32_t addr);  /* 示意：底層暫存器讀取 */
static void read_avi_infoframe(uint8_t *buf, uint32_t len); /* 示意：讀取 RX 捕捉的 InfoFrame */
static void apply_csc_for_avi(const uint8_t *avi_buf);      /* 示意：依 AVI 更新 CSC */
static void apply_full_modeset(void);                        /* 示意：完整 mode-set，會造成黑屏 */
static void apply_vrr_timing_update(void);                   /* 示意：只更新 VRR timing */

static int resolution_changed(uint16_t h, uint16_t v)
{
    return (h != g_qms.hactive) || (v != g_qms.vactive);
}

void hdmi_qms_on_vblank_isr(void)
{
    uint8_t rx_status;
    uint8_t vrr;
    uint16_t h;
    uint16_t v;
    uint8_t avi_buf[32] = {0}; /* 長度示意；實際 AVI InfoFrame 長度依規格 */

    rx_status = rd8(REG_HDMI_RX_STATUS);
    if ((rx_status & HDMI_RX_STABLE) == 0u) {
        g_qms.qms_active = 0u;
        return;
    }

    vrr = rd8(REG_VRR_ACTIVE);
    h = rd16(REG_TIMING_HACTIVE);
    v = rd16(REG_TIMING_VACTIVE);

    /*
     * QMS 公開條件：解析度不變、只有影格率改變，且使用 VRR 機制。
     * 解析度改變不是 QMS 無縫切換，必須走完整 mode-set。
     */
    if (resolution_changed(h, v)) {
        g_qms.qms_active = 0u;
        g_qms.hactive = h;
        g_qms.vactive = v;
        apply_full_modeset();
        return;
    }

    if (g_qms.qms_enabled && (vrr & VRR_ACTIVE)) {
        /*
         * QMS active：只更新 VRR timing，不重建 scaler／面板整條管線。
         * 這是避免黑屏的關鍵守門。
         */
        if (!g_qms.qms_active) {
            g_qms.qms_active = 1u;
        }
        apply_vrr_timing_update();
    } else {
        g_qms.qms_active = 0u;
    }

    /*
     * AVI InfoFrame 在 vblank 套用，避免在 active video 中途切換 CSC。
     * 若來源端在切換同時改色彩空間，是否仍屬 QMS 允許範圍需對照
     * HDMI 2.1b／CTA-861；此處採保守策略：只更新 CSC，不做 mode-set。
     */
    if (rd8(REG_AVI_INFO_VALID) != 0u) {
        read_avi_infoframe(avi_buf, sizeof(avi_buf));
        apply_csc_for_avi(avi_buf);
    }

    /*
     * HF-VSIF 的解析與 VRR／QMS 欄位判讀屬規格細節（待查證）。
     * 圖 2 與案例寫「HF-VSIF 停止宣告就退回 STABLE」，這裡只讀旗標並丟棄，沒有清掉 qms_active。
     * 示意，不可照抄。兩處對不上（待查證）。
     */
    (void)rd8(REG_HFVSIF_VALID);
}
```

### AVI InfoFrame 為什麼要延後套用

AVI InfoFrame 決定色彩空間、RGB 與 YCC 的對應、量化範圍這類參數。它跟影格率切換是兩件事，但來源端常常在同一個切換窗口一起更新。如果韌體一收到 valid 就在 active video 中途改 CSC，會出現「新影格率還沒穩、色彩矩陣先換」的短暫色偏。

保守做法是把 AVI 解析結果延後到 vblank 提交，並且在 QMS 切換窗口內，避免用 mode-set 把剛套好的色彩狀態又清掉。這不是要你把「所有」AVI 更新都當 QMS；SDR↔HDR、BT.709↔BT.2020 這種牽涉大幅色彩變化與 metadata 的切換，仍要走各自既有的切換路徑，不要硬塞進 QMS 無縫路徑。

> **待查證**
>
> AVI InfoFrame 在 QMS／VRR 切換期間的允許更新規則與建議時序，需對照 CTA-861-G／H 與 HDMI 2.1b Specification。

### QMS 能力宣告與實際狀態要對得上

接收端在 EDID 的 HF-VSDB 宣告支援 QMS 之後，來源端才會進入 QMS 流程。問題是：宣告只是「我會」，韌體端若沒有維護 qms_active 狀態機，就會出現「來源端以為在無縫切換，接收端卻走舊的 mode-set 路徑」的錯位。這也是為什麼表 2 的守門要把宣告（qms_enabled）與執行期狀態（qms_active）分開。

這裡有個 NDA 現實：HF-VSDB 裡 QMS 相關欄位的精確名稱、位元位置與語意（例如 QMS 支援 bit、QMS_TFR_min／max）屬於 HDMI 2.1b Specification 內容，公開摘要查不到逐位元定義（待查證）。寫韌體時請對照手上的 Adopter 文件，不要把本文的示意欄位名當成規格事實。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某顯示器平台在 DVT 階段支援 HDMI 2.1 VRR 與 QMS。來源端是串流播放盒與 UHD Blu-ray 播放器，內容在 24 Hz、50 Hz、60 Hz 片段間切換，例如預告片播放清單。客訴（claim）現象有兩個：切換影格率時畫面短暫黑屏 1 到 2 秒；切換後色彩空間顯示錯誤，BT.2020 的內容被當成 BT.709 顯示。在 HDMI 相容性預測試時，測試人員還回報：QMS 啟用時，來源端送出新的 AVI InfoFrame 後，顯示器偶發全畫面重新同步（mode-set），而不是無縫切換。

量測與協定層分析後，三個現象各自歸因：

1. HDMI RX 中斷處理看到「VRR 參數更新」或「InfoFrame 更新」就觸發 `mode_set()`，scaler 重新鎖相、面板 timing 重建，於是黑屏 1 到 2 秒。這其實是把「調轉速」當成「停車重開」。
2. AVI InfoFrame 在任意時刻被套用，新影格率還沒穩就換了色彩矩陣，造成切換瞬間色偏；等 mode-set 把狀態又清一次，顏色才「跳」回來。
3. EDID／HF-VSDB 宣告了 QMS，但韌體沒有 qms_active 狀態機，來源端與接收端對「現在是不是 QMS 模式」認知不同，最後還是走回舊的重新同步路徑。

案例希望的行為是：先比對解析度，解析度不變且 VRR active 才走 VRR timing 更新；AVI 的 CSC 更新延後到 vblank；VRR 一掉或 HF-VSIF 停止宣告就退回 STABLE。圖 2 有這條 HF-VSIF 回退，示意程式只讀旗標並丟棄，沒有清掉 qms_active（待查證），不要照程式當成已經做了這一步。改完再跑 24／30／50／60 的切換矩陣，黑屏與色偏才收斂下來。

## 新人避坑指南

- **先分清楚「換影格率」與「換模式」**：QMS 只處理解析度不變、只換影格率的情境。看到任何解析度變化，就該老實走 mode-set，不要為了「不要黑屏」硬套 QMS。
- **宣告與狀態分開管**：EDID／HF-VSDB 的 QMS 宣告是能力，qms_active 是執行期狀態。兩者不一致，就會出現來源端與接收端各走各的問題。
- **AVI 更新要挑時間點**：CSC／量化範圍這類會改變畫面色貌的參數，延後到 vblank 提交；不要在 active video 中途切。
- **量測要看封包時序，不只看畫面**：用 HDMI 協定分析儀抓 QMS 切換前後的 HF-VSIF、AVI InfoFrame、VRR 封包，確認來源端行為與接收端狀態機對得上。
- **回退路徑要測**：VRR 關閉、QMS 關閉、來源端不支援 QMS 這三種 fallback 行為要一致且可預期。黑屏可以接受，但要「每次都一樣」，不能今天黑、明天不黑。
- **別把公開舉例當規格**：24／50／60 Hz 是公開頁面的例子，不是規格上下限。要寫進宣告或測試門檻前，先對照 HDMI 2.1b 的正式欄位定義。

## 思考題

如果來源端在 QMS 切換的同一個 vblank 裡，同時更新了 AVI InfoFrame 的色彩空間欄位（例如從 BT.709 改成 BT.2020），你應該把它當成「QMS 無縫切換的一部分」只更新 CSC，還是直接走完整的色彩模式切換？先想清楚「無縫」的定義到底只包含影格率，還是也包含色彩狀態，再去查 CTA-861 與 HDMI 2.1b 對 InfoFrame 更新時機的說法。

<details>
<summary>提示（先自己想再看）</summary>

公開的 QMS 描述只保證「解析度不變、影格率改變」時消除黑屏，並沒有說色彩空間大幅改變也屬於同一個無縫範圍。牽涉 HDR metadata、色域矩陣大幅變化的切換，保守做法是走既有的色彩模式切換路徑，並在 vblank 提交，不要假設 QMS 會幫你兜住。實際邊界仍需對照 NDA 規格。
</details>

## 常見問題

### QMS 和 VRR 是同一件事嗎？

不是。VRR 是可變更新率的機制，QMS 是建立在 VRR 上的一種內容切換用法。公開說明是 QMS 使用 HDMI VRR 機制，在解析度不變、只換影格率時消除黑屏[^qms]。所以 VRR 沒開或被韌體誤關，QMS 就沒有底層機制可用。

### 為什麼解析度一改，QMS 就該讓路？

因為 QMS 的公開前提就是解析度維持不變。解析度改變牽涉 scaler 縮放比例、面板 timing、甚至 OSD 佈局，這些不是「只調轉速」能解決的，老實走完整 mode-set 反而穩定。

### 黑屏 1 到 2 秒是規格值嗎？

不是。那是情境模擬裡量到的現象描述，不是 QMS 或 HDMI 規格的常數。實際黑屏時間要看你的管線重建花了多久、以及有沒有誤觸發 mode-set。

### 我可以在 QMS 路徑裡順便處理 HDR 切換嗎？

不建議。SDR↔HDR 牽涉 PQ／HLG、metadata、tone mapping 曲線，和大面積色彩狀態改變，跟單純換影格率不是同一種事。把它塞進 QMS 無縫路徑，很容易換來另一種「畫面沒黑但顏色錯」的客訴。

## 參考資料

[^qms]: HDMI Licensing Administrator, Inc., Quick Media Switching (QMS)，官方公開頁面，https://www.hdmi.org/spec2sub/quickmediaswitching ，擷取日期 2026-12-11。頁面重點：QMS 使用 HDMI VRR 機制，在解析度不變、只有影格率改變時即時切換並消除黑屏。
[^vrr]: HDMI Licensing Administrator, Inc., Variable Refresh Rate (VRR)，官方公開頁面，https://www.hdmi.org/spec2sub/variablerefreshrate ，擷取日期 2026-12-11。
[^hdmi21]: HDMI Licensing Administrator, Inc., HDMI 2.1 Specification Overview，官方公開頁面，https://www.hdmi.org/spec/hdmi2_1 ，擷取日期 2026-12-11。列出 VRR／QMS／ALLM／QFT 等遊戲與媒體功能。
[^cta]: CTA-861（Consumer Technology Association）標準，AVI InfoFrame／色彩空間等欄位定義來源；本次未取得公開可直接引用的逐位元條文，具體欄位定義與 QMS 切換期間的更新時序標「待查證」，需對照 CTA-861-G／H 與 HDMI 2.1b Specification（HDMI Forum Adopter／NDA 文件）。

> **注意**
>
> HF-VSDB 是 EDID 裡的能力資料區塊，不是 AVI InfoFrame，也不是 HF-VSIF。HF-VSDB 的 QMS 相關能力欄位（QMS 支援 bit、QMS_TFR_min／max 等）與 HF-VSIF 封包結構屬 HDMI 2.1b Specification 內容，需 HDMI Forum Adopter 身分或 NDA 文件。本文只寫公開可查的部分，其餘標「待查證」，請對照你手上的正式規格。
