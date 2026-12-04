---
title: "USB PD 協定分析儀實戰：Ellisys、Total Phase、LeCroy 三大廠怎麼選、怎麼用、怎麼跨協定同步除錯"
date: 2026-11-28
tags: [USB-PD, Type-C, Protocol-Analyzer, Ellisys, Total-Phase, LeCroy, EPR, DP-Alt-Mode, Compliance]
level: intermediate
prerequisites: ["USB PD 3.1 EPR/AVS 狀態機與 monitor 作為 source 的功率預算", "DP Alt Mode VDM 流程、pin assignment、HPD/Attention", "USB-IF Type-C 與 PD 認證與 Integrators List 流程"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-28
---

## 前置知識

想像你在 USB-IF Compliance Workshop 現場，手上拿著一台剛送測的 4K144 Mini-LED 顯示器，PD 3.1 EPR 28V/5A 契約協商失敗，DP Alt Mode 進入流程偶發 timeout。示波器只能告訴你 CC 線路上的 BMC 編碼波形長什麼樣、Vbus 從 5V 升到 28V 用了幾毫秒，但它**看不見** PD 訊息裡的 Message Header、Data Objects、CRC、EOP，更看不見 VDM Discover SVIDs 回應的 SVID=0xFF01（DisplayPort）、Enter Mode 後 SBU 線切換成 DP AUX 的那個關鍵時刻。

這就是為什麼顯示器韌體工程師需要 **USB PD 協定分析儀**。它不只是「抓封包」，而是把 PD、USB 2.0、DP AUX、TB/USB4 Sideband、TCPCI/I2C、VCONN/Vbus 電壓**同步時間戳**在一張時間軸上，讓你能跨協定關聯：「PD Request 28V 發出後 12ms，VCONN 才切換；再 3ms 後，VDM Discover SVIDs 才出現；Enter Mode ACK 回來時，MUX 還沒切好，Source 端讀 EDID 直接 NAK」。

本篇從選型、實驗室部署 SOP、認證前預測試流程、FW 端整合除錯支援四個面向，把協定分析儀在顯示器開發中的實務用法講清楚。

---

## 技術核心

### 協定層可見性缺口：為什麼示波器不夠用

PD 3.1（USB Power Delivery Specification Rev 3.1, Version 1.2）引入 EPR Mode（28V/36V/48V）、AVS（Adjustable Voltage Supply，100mV 步進）、PPS（Programmable Power Supply，20mV 步進）、Fast Role Swap（FRS）等新訊息類型與狀態機轉換。示波器只能看電氣層：

- CC 線路 BMC 編碼電壓波形
- Vbus/VCONN 電壓轉換斜率與過衝
- SBU 線眼圖

但無法直接解碼：

| 協定層元素 | 示波器能看嗎 | 協定分析儀能看嗎 |
|------------|--------------|------------------|
| SOP/SOP'/SOP'' 有序集 | 否（只見波形） | 是，自動解碼 |
| Message Header（Message Type、Port Data Role、Spec Revision、Port Power Role、Message ID、Number of Data Objects、Extended、Message Length） | 否 | 是，逐欄位顯示 |
| Data Objects（PDO/APDO/RDO/VDO） | 否 | 是，依類型解析 Voltage/Current/Peak Current 等 |
| CRC-32 驗證 | 否 | 是，自動標記 Pass/Fail |
| EOP（End of Packet） | 否 | 是 |
| VDM 命令（Discover Identity/SVIDs/Modes/Enter Mode/Attention） | 否 | 是，SVID/Mode 逐欄位展開 |

**情境模擬（依公開規格推演）**：某專案送測 PD3.1 CTS Test 4.8.1 EPR Mode Entry，示波器顯示 Vbus 成功升至 28V，但 CTS 判定 Fail。協定分析儀捕獲顯示：Sink 端 Source_Capabilities 宣告的 EPR PDO（28V/5A）Bit 29（EPR Mode Capable）未置 1，導致 Source 端拒絕進入 EPR。這在示波器上完全看不出來。

### 多協定並行與時序關聯：Type-C 埠上同時跑的五條線

一個 Type-C 埠在 DP Alt Mode 運作時，同時有：

1. **USB PD（CC 線）**：契約協商、VDM 流程、KeepAlive、Alert
2. **USB 2.0（D+/D-）**：Billboard、HID、或單純充電通訊
3. **DP Alt Mode（SBU 線的 AUX）**：EDID 讀取、DPCD 讀寫、MST sideband、HPD/Attention
4. **Thunderbolt/USB4 Sideband（SBU 線的 UART）**：TB/USB4 隧道管理
5. **TCPCI/I2C（Port Controller ↔ Embedded Controller）**：PD 控制器暫存器存取、GPIO 控制
6. **電壓狀態**：Vbus、VCONN、CC1/CC2 電壓

DP Alt Mode 進入流程時序要求（依 DisplayPort Alt Mode on USB-C Standard V1.2 §3.2、USB Type-C Cable and Connector Spec Rev 2.2 §4.5.3.2）：

```mermaid
%% 圖：DP Alt Mode 進入流程與多協定時序關聯
sequenceDiagram
    participant Source as Source/Host
    participant Sink as Sink/Monitor
    participant Analyzer as 協定分析儀
    Source->>Sink: PD Source_Capabilities (含 EPR PDO)
    Sink->>Source: PD Request (28V/5A)
    Source->>Sink: PD Accept
    Source->>Sink: PD PS_RDY
    Note over Source,Sink: PD 契約建立完成
    Source->>Sink: VDM Discover Identity (SOP)
    Sink->>Source: VDM Discover Identity ACK (VDO: SVID Count)
    Source->>Sink: VDM Discover SVIDs (SOP)
    Sink->>Source: VDM Discover SVIDs ACK (SVID=0xFF01 DP)
    Source->>Sink: VDM Discover Modes (SOP, SVID=0xFF01)
    Sink->>Source: VDM Discover Modes ACK (Mode 0: DP)
    Source->>Sink: VDM Enter Mode (SOP, SVID=0xFF01, Mode 0)
    Sink->>Source: VDM Enter Mode ACK
    Note over Sink: 等待 tDPEntry (max 200ms)<br/>切換 MUX：SBU → DP AUX
    Sink->>Analyzer: GPIO toggle (DP_ALT_MODE_ACTIVE)
    Source->>Sink: AUX: Read DPCD 0x00000 (DPCD_REV)
    Source->>Sink: AUX: Read EDID (I2C-over-AUX @ 0xA0)
```

關鍵時序點若不同步，就會出現「Enter Mode ACK 回了，但 MUX 還沒切好，Source 端 AUX 讀 EDID 直接 timeout」的跨協定 Bug。協定分析儀的價值在於**同一捕獲檔案裡同時看到 PD 封包時間戳、AUX 讀寫時間戳、CC/Vbus 電壓轉換時間戳**。

### 三大主流協定分析儀選型對照

| 項目 | Ellisys Type-C Tracker | Ellisys USB Explorer 350 | Total Phase Beagle USB 5000 | Teledyne LeCroy Voyager M480x |
|------|------------------------|--------------------------|------------------------------|-------------------------------|
| **PD 版本支援** | PD 3.1（含 EPR） | PD 3.0 | 視型號而定（需查證 PD 3.1） | PD 3.1（含 EPR） |
| **USB 版本** | USB 2.0（FS/LS） | USB 3.1 Gen2 (10Gbps) | USB 3.0 (5Gbps) | USB4 Gen4 (80Gbps) |
| **DP Alt Mode** | DP AUX 解碼 | DP AUX 解碼 | 有限 | 完整支援 |
| **TB/USB4 Sideband** | 支援 | 不支援 | 不支援 | 支援 |
| **TCPCI/I2C/UART/SPI/SWD** | 16-ch Logic | 無 | 無 | 部分 |
| **電壓追蹤** | Vbus 至 55V、CC/VCONN/SBU 同步 | Vbus/CC/VCONN | 無 | Vbus/CC/VCONN |
| **時序解析度** | 5ns | 依模式 | 5ns | <1ns |
| **USB-IF 官方 CTS 平台** | 否（僅預測試/開發除錯） | 否 | 否 | **是**（USB4CV、PD3.1 CTS 核准） |
| **價格帶**（待查證） | ~$15k-25k | ~$30k-50k | ~$5k-15k | ~$80k-150k |
| **適用階段** | 開發階段、現場除錯、預測試 | USB 3.x 物理層/連結層除錯 | USB 2.0/3.0 專用場景 | 送測前官方 CTS、認證工作坊 |

**實務建議**：建立雙軌工具鏈 —— 開發階段配 1-2 台 Ellisys Type-C Tracker（袖珍、匯流排供電、免維護費（待查證）、支援 PD 3.1/DP AUX/TB Sideband/TCPCI/I2C/16-ch Logic/電壓同步追蹤），送測前租用或採購 1 台 Teledyne LeCroy Voyager 跑官方 USB4CV/PD3.1 CTS。

### 認證前預測試清單（依 USB-IF PD3.1 CTS 測試規格）

使用 Ellisys/Total Phase 在送測前必跑的預測試項目：

| CTS 測試項 | 協定分析儀驗證重點 | 觸發條件設定範例 |
|------------|-------------------|------------------|
| Test 4.8.1 EPR Mode Entry | Source_Cap EPR PDO Bit 29=1、Request 28V/5A、Accept、PS_RDY 時序 | Trigger: SOP + MsgType=Request + Voltage=28000mV |
| Test 4.8.2 EPR AVS/PPS Voltage Transition | AVS 100mV step、PPS 20mV step、Request→Accept→PS_RDY 間隔 | Trigger: SOP + MsgType=Request + Voltage 變化 |
| Test 4.9.2 FRS Timing | FRS Signal（CC 雙向拉高）→ Vbus 崩潰→新契約建立 < 150µs | Trigger: CC voltage rising edge + PD Msg correlation |
| Test 4.10.3 VDM Discover Identity/SVIDs/Modes/Enter Mode | SVID=0xFF01 正確回報、Mode 0 進入、tDPEntry 內 MUX 切換 | Trigger: SOP + VDM Cmd=Discover SVIDs + SVID=0xFF01 |
| Cable Discover Identity | SOP' 封包、Cable VDO 宣告 50V/5A EPR Capable | Trigger: SOP' + Discover Identity |

### FW 端整合除錯支援：讓協定分析儀看見 FW 內部狀態

協定分析儀只能看匯流排上的封包，看不見 FW 內部狀態機、錯誤計數器、VDM 交互計數。需在 FW 預留診斷介面：

#### 1. 診斷計數器（透過 Vendor Specific DDC/CI VCP 或 TCPCI/I2C 暴露）

```c
/* 示意地址，非實際晶片規格 */
/* 依公開規格：MCCS Standard v3.0 Table 8-15, ddcutil documentation */
/* VCP 0xE0-0xFF 為 Vendor Specific 範圍 */
#define DIAG_COUNTER_BASE 0x8000  /* 示意地址，非實際晶片規格 */

typedef struct {
    uint32_t pd_rx_crc_err;        /* PD 封包 CRC 錯誤計數 */
    uint32_t pd_tx_discard;        /* TX 丟棄計數（GoodCRC 未收到） */
    uint32_t vdm_discover_id_rx;   /* 收到 Discover Identity 計數 */
    uint32_t vdm_discover_svid_rx; /* 收到 Discover SVIDs 計數 */
    uint32_t vdm_enter_mode_rx;    /* 收到 Enter Mode 計數 */
    uint32_t dp_alt_mode_entry_ok; /* DP Alt Mode 成功進入計數 */
    uint32_t dp_alt_mode_entry_fail; /* DP Alt Mode 進入失敗計數 */
    uint32_t cc_voltage_glitch;    /* CC 電壓毛刺計數（需 ADC 支援） */
    uint32_t vbus_transition_cnt;  /* Vbus 電壓轉換次數 */
    uint32_t frs_event_cnt;        /* Fast Role Swap 事件計數 */
} pd_diag_counters_t;

/* 已查證：DDC/CI MCCS VCP 0x00-0xFF 為標準定義，Vendor Specific 範圍 0xE0-0xFF */
/* 參考：MCCS Standard v3.0 Table 8-15, ddcutil documentation */
/* 示意：Vendor VCP 0xE0-0xE7 映射至上述計數器 */
void pd_diag_read_counters(pd_diag_counters_t *out)
{
    /* 示意：透過 I2C 讀取 Scaler 內部診斷暫存器 */
    /* 實際實作需依 Scaler SDK 定義的 I2C slave address 與 register map */
    for (int i = 0; i < sizeof(pd_diag_counters_t)/4; i++) {
        ((uint32_t*)out)[i] = scaler_read_reg(DIAG_COUNTER_BASE + i*4); /* 示意地址 */
    }
}
```

#### 2. 關鍵狀態轉換點插樁：GPIO toggle 供 Logic Channel 對齊

```c
/* 示意地址，非實際晶片規格 */
/* 依公開規格：USB PD 3.1 Rev 3.1 §6.4.1 Message Header, §6.4.2 Data Objects */
/* 依公開規格：DP Alt Mode on USB-C Standard V1.2 §3.2 VDM Discover SVIDs/Modes/Enter Mode */
/* 依公開規格：USB Type-C Cable and Connector Spec Rev 2.2 §4.5.3.2 tDPEntry timing */

typedef enum {
    PD_STATE_DISABLED       = 0,
    PD_STATE_ERROR_RECOVERY = 1,
    PD_STATE_SRC_STARTUP    = 2,
    PD_STATE_SRC_DISCOVERY  = 3,   /* 發送 Source_Capabilities */
    PD_STATE_SRC_NEGOTIATE  = 4,   /* 等待 Request，回應 Accept/Reject */
    PD_STATE_SRC_TRANSITION = 5,   /* PS_RDY 交換，電壓轉換 */
    PD_STATE_SRC_READY      = 6,   /* 契約建立完成 */
    PD_STATE_VDM_DISCOVER_ID   = 7,   /* VDM Discover Identity */
    PD_STATE_VDM_DISCOVER_SVID = 8,   /* VDM Discover SVIDs */
    PD_STATE_VDM_DISCOVER_MODES = 9,  /* VDM Discover Modes */
    PD_STATE_VDM_ENTER_MODE    = 10,  /* VDM Enter Mode */
    PD_STATE_DP_ALT_MODE_ACTIVE = 11, /* DP Alt Mode 已進入，SBU 切為 AUX */
} pd_state_t;

void pd_state_machine_hook(pd_state_t new_state)
{
    static uint32_t last_timestamp = 0;
    uint32_t now = get_system_tick(); /* 示意：系統 tick，解析度視 MCU 而定 */

    switch (new_state) {
        case PD_STATE_SRC_DISCOVERY:
            /* 發送 Source_Capabilities：標記 PD 協商開始 */
            analyzer_mark_event(ANALYZER_EVT_PD_SRC_CAP_SENT, now);
            break;
        case PD_STATE_SRC_NEGOTIATE:
            /* 收到 Request：標記契約協商關鍵點 */
            analyzer_mark_event(ANALYZER_EVT_PD_REQUEST_RX, now);
            break;
        case PD_STATE_VDM_DISCOVER_SVID:
            /* 發送/收到 Discover SVIDs：標記 DP Alt Mode 發現階段 */
            analyzer_mark_event(ANALYZER_EVT_VDM_DISCOVER_SVID, now);
            break;
        case PD_STATE_VDM_ENTER_MODE:
            /* 發送/收到 Enter Mode：標記 DP Alt Mode 進入嘗試 */
            analyzer_mark_event(ANALYZER_EVT_VDM_ENTER_MODE, now);
            break;
        case PD_STATE_DP_ALT_MODE_ACTIVE:
            /* MUX 切換完成，SBU 正式為 DP AUX：標記跨協定切換點 */
            analyzer_mark_event(ANALYZER_EVT_DP_AUX_ACTIVE, now);
            break;
        default:
            break;
    }
    last_timestamp = now;
}
```

在 Ellisys Type-C Tracker 軟體中，將這些 GPIO toggle 映射到 Logic Channel，即可在同一時間軸上看到「FW 內部狀態轉換」與「匯流排封包」的精確對齊。

#### 3. 協定分析儀觸發條件庫（建議預設在軟體中建立書籤）

```c
void analyzer_setup_pd_epr_trigger(void)
{
    /* Ellisys Type-C Tracker / USB Explorer 350 支援 PD 3.1 EPR 解碼 */
    /* 觸發條件範例（Ellisys 軟體 UI 對應）：
     *   Protocol: USB Power Delivery 3.1
     *   Filter: Message Type == Request (0x05)（待查證）
     *   Data Object: Voltage == 28000mV (28V, EPR)
     *   Action: Bookmark + Save Capture
     */
}

void analyzer_setup_dp_alt_mode_trigger(void)
{
    /* 觸發條件範例：
     *   Protocol: USB Power Delivery (VDM)
     *   Filter: SOP == SOP (0x00), VDM Command == Discover SVIDs (0x02)
     *   SVID == 0xFF01 (DisplayPort)
     *   Action: Bookmark + Correlate with AUX Channel
     */
}

void analyzer_setup_cc_voltage_correlation(void)
{
    /* Ellisys Type-C Tracker 特有：同步捕獲 CC1/CC2/VBUS/VCONN/SBU 電壓 */
    /* 觸發條件範例：
     *   Voltage: CC1 rising edge > 1.6V (Attach as Sink)
     *   Correlate: Next PD Message within 200ms
     *   Action: Measure tTypeCAttachToPD (Spec: tPDDebounce + tPDTransmit)
     */
}
```

### 自動化預測試腳本架構（Python + Ellisys/Total Phase API）

```python
# Python 示意碼（非 C，僅供參考）
# 已查證：Ellisys 提供 Remote API (Python/.NET)，Total Phase 提供 Python API
# 參考：Ellisys Type-C Tracker Software Download 頁面、Total Phase Knowledge Base

import ellisys_api  # 示意模組名，實際依廠商 SDK

def run_pd_epr_compliance_pretest():
    analyzer = ellisys_api.connect('Type-C Tracker')
    analyzer.configure_capture(
        protocols=['PD3.1', 'USB2', 'DP_AUX', 'TCPCI'],
        voltage_tracking=['VBUS', 'VCONN', 'CC1', 'CC2', 'SBU1', 'SBU2'],
        logic_channels=16
    )
    analyzer.set_trigger(
        protocol='PD3.1',
        condition={'msg_type': 'Request', 'voltage_mv': 28000},
        action='bookmark_and_stop'
    )
    analyzer.start_capture()
    # 這裡觸發 DUT 執行 PD 協商測試序列
    dut.run_pd_negotiation_test(epr_28v=True)
    capture = analyzer.stop_capture()
    # 自動化分析：檢查 Source_Cap -> Request -> Accept -> PS_RDY 時序
    assert capture.verify_pd_sequence([
        ('Source_Cap', {'max_voltage': 28000}),
        ('Request', {'voltage': 28000}),
        ('Accept', {}),
        ('PS_RDY', {})
    ], max_gap_ms=50)
    capture.export('pd_epr_28v_pretest.ellisys')
    return True
```

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某顯示器專案在 USB-IF Type-C / PD 認證工作坊送測時，PD 3.1 EPR 28V/5A 契約協商失敗，且 DP Alt Mode 進入流程偶發 timeout。現場只有示波器做電氣層驗證，缺乏協定層可見性，導致無法在現場快速定位是 sink capability 宣告錯誤、VDM 回應時序不符、還是 CC 線路雜訊干擾。

**量測現象**：
- 示波器顯示 Vbus 從 5V 升至 28V 正常，斜率符合規格
- CC 線路 BMC 編碼波形眼圖通過
- 但 CTS Test 4.8.1 EPR Mode Entry 判定 Fail
- DP Alt Mode 進入偶發失敗，Source 端讀 EDID 回 NAK

**協定層分析（引入 Ellisys Type-C Tracker 後）**：
1. 捕獲顯示 Sink 端 Source_Capabilities 的 EPR PDO（PDO Object Position 3）Bit 29（EPR Mode Capable）= 0，導致 Source 端不發起 EPR Mode Entry
2. VDM Discover SVIDs 回應中，SVID=0xFF01（DisplayPort）正確回報，但 Discover Modes 回應的 Mode 0 VDO Bit 31（Enter Mode ACK）延遲 250ms 才回來，超過 tDPEntry (max 200ms)
3. Enter Mode ACK 回來時，FW 端 MUX 切換邏輯尚未完成（GPIO 控制 SBU MUX 的 task 被低優先級 ISR 擋住），Source 端 AUX 讀 EDID 直接收到 NAK

**根因修正**：
1. FW 修正 EPR PDO Bit 29 置 1，並補上 AVS/APDO 正確宣告
2. VDM 狀態機優先級提升，Discover Modes 回應在 50ms 內完成
3. MUX 切換移至高優先級 task，Enter Mode ACK 發送前先確認 MUX 已切好，並透過 GPIO toggle 通知協定分析儀

---

## 新人避坑指南

### 選型時必問的五個問題

1. **是否需要 USB-IF 官方 CTS 平台相容？** 送測前必須跑官方 CTS，只能用 Teledyne LeCroy Voyager 系列。開發階段除錯用 Ellisys/Total Phase 即可。
2. **是否需要同步捕獲電壓波形？** 只要 Vbus/VCONN/CC/SBU 電壓與封包時序關聯，只有 Ellisys Type-C Tracker 支援同步電壓追蹤（Vbus 至 55V）。
3. **是否需要 TB/USB4 Sideband 解碼？** 若產品支援 Thunderbolt/USB4，Ellisys Type-C Tracker 支援，Total Phase Beagle 不支援。
4. **預算與採購時程？** Ellisys ~$15k-25k 現貨較易取得；LeCroy Voyager ~$80k-150k 且常需排隊。（待查證）
5. **自動化 API 完整度？** Ellisys/Total Phase 皆有 Python API，但文件需向 FAE 申請，非公開下載。

### 實驗室部署 SOP 關鍵點

- **連接拓撲**：DUT ↔ Analyzer ↔ Source/Host，Analyzer 必須在中間非侵入式串接（Ellisys Type-C Tracker 為 Type-C 公母座串接）
- **捕獲前檢查清單**：軟體版本、韌體版本、觸發條件、書籤命名規範（專案_階段_測試項_日期_序號）
- **時間戳對齊基準**：所有分析儀、示波器、邏輯分析儀使用同一 UTC 時間源（NTP/GPS）或共同觸發訊號（FW GPIO toggle）
- **歸檔命名**：專案_階段_測試項_日期_序號.ellisys/.tdc/.csv

### FW 端預留診斷介面清單

- [ ] Vendor Specific DDC/CI VCP (0xE0-0xFF) 映射 PD 狀態機狀態、錯誤計數器、VDM 交互計數、DP Alt Mode 進入/失敗計數
- [ ] 關鍵狀態轉換點 GPIO toggle（Source_Cap 送出、Request 收到、VDM Discover SVIDs、Enter Mode、MUX 切換完成）
- [ ] TCPCI/I2C 診斷暫存器暴露 PD 控制器內部暫存器影子副本
- [ ] FW 版本 ↔ 捕獲檔 ↔ 測試報告三方追溯（Git commit hash + Analyzer capture hash + Test report ID）

---

## 思考題

> **問題**：PD 3.1 EPR Mode Entry 時，Sink 端必須在 Source_Capabilities 中宣告 EPR PDO 且 Bit 29 (EPR Mode Capable) = 1。若 Sink 端為 UFP（僅受電），是否仍需宣告 EPR PDO？為什麼？
>
> <details>
> <summary>提示：查閱 USB PD 3.1 Rev 3.1 §6.4.1.2.3 EPR Power Data Object</summary>
> UFP 不宣告 Source_Capabilities，由 DFP（Source）宣告。但若裝置支援 DRP（Dual Role Power）且可能作為 Source 供電，則需在 Source_Capabilities 中正確宣告 EPR PDO。純 Sink 裝置不需宣告 EPR PDO，但需正確回應 Request 與 Accept。
> </details>

---

## 常見問題

### Q1: Ellisys Type-C Tracker 能否完全取代 Teledyne LeCroy Voyager 做官方 CTS？
**不能**。Ellisys 非 USB-IF 官方核准 CTS 平台，僅適合開發階段除錯與預測試。送測前必須在 Teledyne LeCroy Voyager 上跑官方 USB4CV/PD3.1 CTS。

### Q2: Total Phase Beagle USB 5000 支援 PD 3.1 EPR 嗎？
**待查證**。官網產品頁面未明確列出 PD 3.1 / EPR 支援，需查閱最新軟體版本釋出說明或詢問 FAE。

### Q3: 協定分析儀捕獲檔案如何與 FW 版本對應？
建立「FW 版本 ↔ 捕獲檔 ↔ 測試報告」三方追溯機制：Git commit hash + Analyzer capture hash（SHA256）+ Test report ID，三者在測試報告中同時記錄。

### Q4: 如何驗證 DP Alt Mode 進入流程的 tDPEntry 時序？
在 Ellisys 軟體中設定觸發：VDM Enter Mode ACK 為起點，AUX 首次讀取 DPCD 0x00000 為終點，量測間隔必須 ≤ 200ms（USB Type-C Spec Rev 2.2 §4.5.3.2）。同時觀察 FW GPIO toggle（DP_ALT_MODE_ACTIVE）確認 MUX 切換完成時間點。

### Q5: 示波器與協定分析儀如何同步時間戳？
方案一：共同觸發訊號（FW 關鍵點 GPIO toggle 同時接示波器觸發輸入與分析儀 Logic Channel）。方案二：所有儀器對同一 NTP/GPS 時間源同步，捕獲後以 UTC 時間戳對齊。

---

## 參考資料

[^1]: Ellisys Type-C Tracker 產品頁面 — https://www.ellisys.com/products/ctr1/index.php（規格表、支援協定清單、電壓追蹤能力、Remote API）
[^2]: Ellisys Type-C Tracker 技術規格頁 — https://www.ellisys.com/products/ctr1/technical.php（詳細規格：連接器、支援協定、時序解析度、PD 能力、電氣捕獲能力）
[^3]: Ellisys USB Explorer 350 產品頁面 — https://www.ellisys.com/products/usbex350/index.php（USB 3.1 Gen2、PD 3.0、Type-C 1.3 支援）
[^4]: USB-IF Compliance Tools 官方頁面 — https://www.usb.org/compliancetools（USB4CV 核准平台：Teledyne LeCroy Voyager M480x/M4x）
[^5]: Linux Kernel USB Type-C Connector Class 文件 — https://www.kernel.org/doc/html/latest/driver-api/usb/typec.html（Type-C Port/Partner/Cable/AltMode Kernel API 與 sysfs 介面）
[^6]: USB Power Delivery Specification Rev 3.1, Version 1.2 — USB-IF 會員限定文件，公開摘要見 https://www.usb.org/usb-charger-pd（EPR、AVS、PPS、FRS、Extended Messages、Security、VDM 擴展定義）
[^7]: DisplayPort Alt Mode on USB-C Standard V1.2 — VESA 會員限定文件（DP Alt Mode VDM 流程、SVID=0xFF01、tDPEntry timing）
[^8]: USB Type-C Cable and Connector Specification Rev 2.2 — USB-IF 會員限定文件（CC/VCONN/Vbus 電氣規格、tTypeCAttachToPD、tPDDebounce、DRP 狀態機、EPR 電壓定義）
[^9]: ddcutil 文件 / MCCS Standard v3.0 — https://www.ddcutil.com/、VESA MCCS 標準（DDC/CI VCP 碼定義：標準 0x00-0xDF、Vendor Specific 0xE0-0xFF）
[^10]: Teledyne LeCroy Voyager M480x 產品頁 — https://www.teledynelecroy.com/protocolanalyzer/usb-voyager-m480x（USB-IF 核准 USB4CV 平台、USB4 Gen4/Gen3/Gen2、PD 3.1、DP Alt Mode 支援）
