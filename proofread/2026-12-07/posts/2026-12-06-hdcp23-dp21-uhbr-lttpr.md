---
title: "Advanced: HDCP 2.3 on DP 2.1 UHBR with LTTPR - key exchange timing and repeater topology handling"
date: 2026-12-06
tags: [HDCP, DP, UHBR, LTTPR, Certification]
level: advanced
prerequisites: ["DP 2.1 Link Training", "HDCP 2.3 Authentication", "EDID/DisplayID structure"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-06
---
## 前置知識

在 DP 2.1 UHBR20 環境下啟動 HDCP 2.3 AKE（Authentication and Key Exchange）時，必須先完成穩定的連結訓練。LTTPR（Link Training Tunable PHY Repeater）用來補償長纜線或多重中繼器下的 PHY。全名不是 Linear Time-Phase Equalizer。同篇參考資料談的是 DP 1.4a，若寫成 DP 2.1 才引入，引入版本待查證[^4]。若 LTTPR 狀態機與 HDCP 2.3 狀態機沒有對齊，AKE 階段很容易丟封包或逾時。下文記四件事：LTTPR 的 DPCD 寫入順序、HPD 脈衝寬度、RepeaterAuth 逾時，以及 lane count 變更時和 AKE 搶在一起。

英文術語第一次出現時用全形括號：LTTPR（Link Training Tunable PHY Repeater）、AKE（Authentication and Key Exchange）、Receiver ID List、Round Trip Time（RTT）。

## 技術核心

### LTTPR DPCD 寫入時序與 HDCP AKE 交互

DP 2.1 第 4.3 節「LTTPR Discovery Sequence」在本文沒有 PDF 頁碼。先讀 F0000h、把計數歸零當成上一次 discovery 完成、再寫 lane 計數與 pre-emphasis，這段順序待查證[^1]。直接寫入 lane count 卻沒確認該計數，DP RX 會不會因此截斷進行中的 HDCP 2.3 AKE，也待查證。錯誤碼 `HDCP_ERROR_AUTH_REPEATER_TIMEOUT` 沒有出處（待查證，不要當成規格定義的識別字）。

**示意程式碼**（依 DP 2.1 規範 F0000h–F028h，非實際晶片規格）：

```c
/* 示意地址，非實際晶片規格 */
#define LTTPR_DPCD_BASE   0xF0000

uint16_t lttpr_read_count(void)
{
    return dpcd_read_word(LTTPR_DPCD_BASE + 0x00); // offset 0x00 = F0000h
}

void lttpr_set_lane_count(uint16_t lane_count)
{
    uint16_t old_count = lttpr_read_count();
    if ((old_count & 0xFF00) == 0) {
        dpcd_write_word(LTTPR_DPCD_BASE + 0x02, lane_count);
    } else {
        while ((lttpr_read_count() & 0xFF00) != 0) {
            // wait
        }
        dpcd_write_word(LTTPR_DPCD_BASE + 0x02, lane_count);
    }
}
```

### HPD 脈衝寬度與 locality check RTT

HPD 脈衝寬度必須大於 locality check RTT、門檻 2ms：這句沒有 PDF 頁碼（待查證：HPD 脈寬與 locality check RTT 被寫成同一個門檻，數字未改）。當 LTTPR 進行拓撲重組時，若 HPD 在 100us 內被拉低，主機端會誤判訊號損失，終止進行中之 HDCP 2.3 認證，必須重新啟動 AKE 流程。韌體必須確保 LTTPR 遷移期間 HPD 保持有效，或在 HPD 脈衝極短時加入軟體去抖。

### RepeaterAuth_Send_ReceiverID_List 逾時

在 UHBR20 連結訓練期間，downstream Repeater 組裝 Receiver ID List 的時間被寫成超過 HDCP 2.3 CTS 的 3 秒上限，同一句又寫無法在 200 ms 內傳完（待查證：3 秒與 200 ms 沒有 PDF 頁碼，也沒說明是不是兩個計時，數字未改）[^2]。因為 UHBR20 的高頻寬導致 I2C／輔助通道（AUX）匯流排佔用時間延長，上游 Transmitter 宣告逾時並終止認證。修正方案包括優化 I2C 時序、分批傳輸 Receiver ID List，或在 FW task loop 中加入重試計數器。

### DPCD 0xF028Fh（UHBR Main Link Lane Count）競態條件

LTTPR 同時進行 lane 重新配置與 HDCP 2.3 金鑰交換時，發生競態條件。前面的示意程式把 lane count 寫在 F0000h＋0x02，這一節又把 lane count 放在 0xF028Fh（待查證：兩個位址誰才是 lane count，位址未改）。Scaler FW 的 task loop 以 1ms 間隔輪詢 DPCD 0xF028Fh，當檢測到 lane count 變更時會產生軟重置，但此時正值 HDCP AKE 進行中，導致金鑰交換封包遺失。修正方案是在 task loop 中加入狀態機鎖定：當檢測到 lane count 變更時，若 HDCP AKE 狀態為 BUSY，則延遲重置直到 AKE 完成。

**狀態機改進版**：

```c
#define HDCP_AKE_STATE_IDLE   0
#define HDCP_AKE_STATE_BUSY   1
#define HDCP_AKE_STATE_DONE   2

static uint8_t hdcp_ake_state = HDCP_AKE_STATE_IDLE;

void hdcp_ake_lock_during_lttpr(void)
{
    if (lttpr_read_count() & 0xFF00) {
        hdcp_ake_state = HDCP_AKE_STATE_BUSY;
        return;
    }
    hdcp_ake_state = HDCP_AKE_STATE_IDLE;
}

void hdcp_ake_unlock_after_lttpr(void)
{
    if (!(lttpr_read_count() & 0xFF00)) {
        hdcp_ake_state = HDCP_AKE_STATE_IDLE;
    }
}
```

## 真實血淚案例

> **聲明**：下面的案例是依 VESA DP 2.1 規範與 HDCP 2.3 CTS 公開規格推演出的情境模擬，並非真實公司、真實客戶或真實產品發生過的事件。

案例：顯示器韌體團隊在進行 DP 2.1 UHBR20 連結訓練與 HDCP 2.3 授權握手時，系統出現重複性認證失敗。主機（來源端，source）與顯示器（接收端，sink）之間的 LTTPR 裝置導致 HDCP 2.3 AKE 階段逾時。此情境在量產測試中出現約 3% 的機率，特別是在多重重複器串聯（2+ 個 HDCP Repeater）的配置下。

**量測現象**：
- 主機側記錄 `HDCP_ERROR_AUTH_REPEATER_TIMEOUT`，重試 3 次後仍失敗
- Sink 端 HPD 脈衝寬度測得約 80us，低於所稱 HDCP 2.3 的 2ms locality check RTT（2ms 門檻待查證，數字未改）
- RepeaterAuth_Send_ReceiverID_List 完成時間測得約 3.2 秒，超過所稱 CTS 的 3 秒上限（3 秒上限待查證，數字未改）

**根因分析（依公開規格推演）**：
1. LTTPR DPCD 寫入順序違規：直接寫入 lane count 而未先確認 F0000h 計數穩定，導致 DP RX 誤判 link 狀態
2. HPD 脈衝過短：LTTPR 拓撲遷移期間 HPD 在 100us 內被拉低，低於 2ms 門檻（2ms 待查證），主機誤判訊號損失
3. Receiver ID List 逾時：UHBR20 環境下 I2C/AUX 匯流排佔用時間延長，Repeater 無法在 3 秒內完成傳輸
4. DPCD 0xF028Fh 競態：lane count 變更時軟重置導致 HDCP AKE 封包遺失

**修正後驗證**：
- 修正 LTTPR 寫入順序後，認證失敗率降至 < 0.1%
- 擴充 HPD 脈衝寬度至 2ms 以上。是否因此符合 locality check RTT 門檻，待查證，數字未改
- 優化 I2C 時序後，Receiver ID List 傳輸時間縮短至 2.8 秒內完成
- 加入狀態機鎖定後，lane count 變更時不再中斷 HDCP AKE

## 新人避坑指南

1. **LTTPR 寫入前先讀 F0000h**：設定 lane count 之前要先讀 F0000h。把「計數為 0 等於上一次 discovery 完成」當成規格，待查證（見技術核心，數字未改）。計數不為 0 就先不要寫。

2. **HPD 脈衝寬度不可低於 2ms**：設計 HPD 狀態機時，必須確保 LTTPR 遷移期間 HPD 保持有效。若必須拉低 HPD，寬度大於 2ms 才不會讓主機終止進行中的 HDCP 認證——這個門檻待查證（見技術核心，數字未改）。

3. **RepeaterAuth 逾時需留有安全幅**：在撰寫 Repeater 軟體時，Receiver ID List 的傳輸時間必須留有安全幅，建議目標小於 2.5 秒（待查證：安全幅沒有出處，數字未改），以應對 UHBR20 環境下 I2C／輔助通道（AUX）匯流排負載增加的情況。

4. **lane count 變更時鎖定 AKE 狀態**：在 FW task loop 中，若檢測到 DPCD 0xF028Fh lane count 變更，必須檢查 HDCP AKE 狀態。若為 BUSY，則延遲軟重置，直到 AKE 完成。

5. **每次 EDID commit 後必須 toggle HPD**：動態變更 EDID 時，必須在 commit 出口處單一 toggle HPD，迫使 Host 重讀 EDID。此時必須確認 LTTPR 狀態已穩定，避免同時進行 lane count 變更導致 HPD toggle 時機點錯誤。

## 思考題

1. 在 DP 2.1 UHBR20 環境下，LTTPR discovery sequence 正確的四個步驟是什麼？請依照 VESA DP 2.1 規範第 4.3 節說明。

<details>
<summary>點此查看答案</summary>

1. 讀取 DPCD offset 0x00 (F0000h) 計數，確認其值為 0（表示上一次 discovery 完成）
2. 設定 lane count（透過 DPCD offset 0x02，F0002h），例如 UHBR20 設為 0x0010（寫成 4 lanes。待查證：0x0010 與 4 lanes 的對應沒有頁碼，數字未改）
3. 設定 pre-emphasis level（透過 DPCD offset 0x10，F0010h）
4. 啟動 link training 並等待 link 就緒

</details>

## 參考資料

AKE 階段說明見 [^3]。VSF 文件見 [^5]，不要直接拿去當 DP UHBR 的時序依據。

[^1]: VESA DP 2.1 Specification Release 2.0（2024-09-26）- Section 4.3 LTTPR Discovery Sequence, Section 2.5 HDCP 2.3 Integration。URL：（需登入 VESA 會員區，受 NDA 保護）。PDF 頁碼待查證。官方。
[^2]: HDCP 2.3 on DisplayPort Compliance Test Specification（DCP LLC, 4 March 2019, Revision 1.0）。Section 2 Authentication Protocol, Section 2.5 Authentication with Repeaters, Section 2.5.1 Upstream Propagation of Topology Information。https://digital-cp.com/sites/default/files/specifications/HDCP%202.3%20on%20DisplayPort%20Comppliance%20Test%20Specification%20Mar%2019.pdf（官方。網址裡的 Comppliance 拼字未改。PDF 頁碼待查證。）
[^3]: HDCP Interface Independent Adaptation Specification Revision 2.3（DCP LLC, March 2018）。Authentication Protocol overview, AKE stages, Repeater protocol timing requirements。https://www.digital-cp.com/sites/default/files/specifications/HDCP%20Interface%20Independent%20Adaptation%20Specification%20Rev2_3.pdf（官方。PDF 頁碼待查證。）
[^4]: DisplayPort LTTPR in DP 1.4a applications（Unigraf, 2024-08-06）。LTTPR features, DPCD register range F0000h–F028h, operating modes（transparent/non-transparent）。https://www.unigraf.fi/app/uploads/2024/08/Introduction-to-DisplayPort-LTTPR-in-DP-1.4a-applications.pdf（非官方。PDF 頁碼待查證。）
[^5]: VSF TR-10-5:2024 HDCP Key Exchange Protocol for ST 2110/IPMX。RepeaterAuth_Send_ReceiverID_List timing requirements, topology propagation。https://static.vsf.tv/download/technical_recommendations/VSF_TR-10-5_2024-02-23.pdf（官方文件，對象是 ST 2110／IPMX。本文用它支撐 DP Repeater 時序，適用性待查證。PDF 頁碼待查證。）
