---
title: "Type-C 一線通影像不進入 DP Alt Mode？VDM 流程、pin assignment 與 HPD/Attention 三個坑"
date: 2026-11-03
tags: [DP Alt Mode, VDM, Type-C, HPD, Pin Assignment]
level: intermediate
prerequisites: ["影像介面總覽：VGA / DVI / HDMI / DisplayPort / USB-C 的差異與演進", "EDID 入門：用 edid-decode 解析顯示器身分證", "DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-03
---

## 前置知識

Type-C 一線通顯示器用一根線同時傳影像、充電、USB 資料。影像部分不是直接接到 scaler，而是經過「DP Alt Mode」（DisplayPort over USB Type-C）：host 與顯示器先透過 PD 訊號（VDM，Vendor Defined Message）協商進入 DP 模式，然後 Type-C 線上的高速差分對才當成 DisplayPort 連結（link）使用，輔助通道（AUX）走 SBU1/SBU2，HPD（Hot Plug Detect，插拔偵測）透過 PD 訊號回傳給 host。

新人常搞混的是：Type-C 線插上不等於 DP 訊號就出來。必須先走完 VDM 流程，source 才會開始輸出 DP 訊號，link training 才會跑，EDID 才會被讀，螢幕才會亮。這篇講 VDM 流程、pin assignment（針腳分配）與 HPD/Attention 三個最常踩的坑。

## 技術核心

### VDM 進入流程

DP Alt Mode 進入依序走五個階段（待查證）：

1. Discover Identity：詢問對方是誰、支援哪些 SVID（Standardized Vendor ID）。
2. Discover SVIDs：確認對方有 DP SVID（0xFF01，待查證）。
3. Discover Modes：確認 DP mode 數與 pin assignment 能力。
4. Enter Mode：告訴 source「我要進入 DP 模式」，source 開始輸出 DP 訊號（待查證）。
5. DP Config：協商 pin assignment（C/D/E），確認雙方用哪幾條線傳 DP。

缺任何一步，source 都維持 USB 資料模式，不輸出 DP，螢幕維持黑畫面。

### Pin assignment（針腳分配）

Type-C 線只有 4 條高速 TX/RX 差分對可供 DP 使用（待查證），常見三種：

- Pin Assignment C：4 lanes DP，不帶 USB 3.x。
- Pin Assignment D：2 lanes DP + USB 3.x。
- Pin Assignment E：4 lanes DP（SBU 變體，細節待查證）。

sink 與 source 必須有共用的 pin assignment，否則 link training 無法啟動。FW 需取兩者交集，優先 C，其次 D，最後 E。

### HPD / Attention

HPD 告訴 source「線插好了／拔了」。在 DP Alt Mode 裡，HPD 不再是單獨的電腳，而是透過 Attention VDM（或 DP Status VDM）封包傳給 source。HPD 脈寬太短（< 0.5 ms，此數字參考 DP MST sideband 參考值，DP Alt Mode 下的最小值待查證）會被 source 忽略，導致 source 不重新讀 EDID、不啟動 link training。

以下為示意狀態機，暫存器地址與 Macro 非實際晶片規格，僅供結構參考：

```c
/* 示意地址，非實際晶片規格 */
#define DP_SVID              0xFF01u
#define VDM_ENTER_MODE       0x04u
#define VDM_DP_CONFIG        0x06u
#define VDM_ATTENTION        0x07u

/* DDC/CI 位址 0x37、EDID 位址 0x50 為 MCCS/EDID 公開定義（ddcutil、Linux kernel 文件） */
#define DDC_CI_ADDR          0x37u
#define EDID_ADDR            0x50u

void dp_alt_mode_state_machine(void)
{
    switch (g_dpam.state) {
    case DPAM_DISCOVER_MODES:
        if (dp_svid_discovered()) {
            g_dpam.state = DPAM_ENTER_MODE;
        }
        break;
    case DPAM_ENTER_MODE:
        if (pd_vdm_send(PD_PORT_TYPEC, VDM_ENTER_MODE, DP_SVID) == PD_OK) {
            g_dpam.state = DPAM_DP_CONFIG;
        }
        break;
    case DPAM_DP_CONFIG:
        g_dpam.pin_assignment_selected = select_pin_assignment(sink_cap, source_cap);
        if (pd_vdm_send(PD_PORT_TYPEC, VDM_DP_CONFIG, g_dpam.pin_assignment_selected) == PD_OK) {
            g_dpam.state = DPAM_ACTIVE;
        }
        break;
    default:
        break;
    }
}

/* HPD 變更後，透過 Attention VDM 通知 source（Attention VDM 命令碼待查證） */
void hpd_asserted_notify(bool hpd_high)
{
    Scaler_Write_Register_Byte(SCALER_HPD_CTRL, hpd_high ? 0x01 : 0x00); /* 示意地址，非實際晶片規格 */
    if (g_dpam.state == DPAM_ACTIVE) {
        pd_vdm_send(PD_PORT_TYPEC, VDM_ATTENTION, hpd_high ? 0x01 : 0x00); /* 示意命令碼，非實際晶片規格 */
    }
}
```

DDC/CI 讀寫經 I2C-over-AUX 走 SBU1/SBU2，PCB 走線與 FW 映射必須一致，否則 DPCD 讀寫失敗、EDID 讀不回。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠 Type-C 一線通顯示器，筆電接上後影像不進入 DP Alt Mode，HPD 不持續，螢幕黑畫面或反復斷連。客訴歸類為「Type-C 輸入無影像 / HPD 異常」。

現場抓到三個共同根因：

1. **VDM 流程斷層**：sink FW 在 Discover Modes 之後沒發 Enter Mode，source 以為對方不支援 DP Alt Mode，維持 USB 資料模式。
2. **Pin assignment 不匹配**：sink 只宣告 Pin Assignment C（4 lanes DP），但 host 只支援 D（2 lanes DP + USB 3.x），雙方沒協商到交集，link training 跑不起來。
3. **HPD/Attention 不通知**：sink 偵測到 HPD 變化後沒發 Attention VDM，source 認為未插線，不重新讀 EDID，也不啟動 link training。

修正後：VDM 狀態機依序走完五個階段；pin assignment 取 sink 與 source 交集；HPD 變更後發 Attention VDM，並加 debounce（脈寬 ≥ 0.5 ms，此值為參考，DP Alt Mode 下的精確最小值待查證）。

## 新人避坑指南

1. **Type-C 插上不等於 DP 亮**：一定要先確認 VDM 流程走完，Enter Mode 與 DP Config 都發出去了（待查證）。
2. **Pin assignment 要看交集**：不要單方面宣告 C，要跟 source 能力取交集，無交集就回退 USB 資料模式。
3. **HPD 要主動通知**：Alt Mode 裡 HPD 透過 VDM 傳，沒發 Attention，source 不知道線插好了。
4. **AUX 走 SBU1/SBU2**：DPCD 讀寫、EDID 讀取都經 AUX，走錯線就讀不回 EDID，source 放棄該 port。
5. **示意地址別當真**：程式碼裡的暫存器地址與 VDM 命令碼若非出自公開 datasheet，一律標註 `/* 示意地址，非實際晶片規格 */`，實際開發要對照手上的 NDA 規格。

## 思考題

DP Alt Mode 下，HPD 脈寬最小應設多少 ms 才不會被常見 host 忽略？這個數字在 DisplayPort 規格與 USB-IF DP Alt Mode 規格裡分別怎麼寫，兩者是否一致？（答案不給，請自行查 Spec。）

## 參考資料

1. VESA，「VESA Releases DisplayPort 2.1 Specification」，2022-10-17（官方）：https://vesa.org/featured-articles/vesa-releases-displayport-2-1-specification/（提及 DP Alt Mode、DP40/DP80 cable、UHBR10/UHBR20、與 USB Type-C/USB4 對齊）
2. USB-IF，「USB Charger (USB Power Delivery)」（官方）：https://www.usb.org/usb-charger-pd（PD 3.1 最高 240W、28/36/48 V、monitor 可供電筆電、Integrators List）
3. VESA Compliance，「Home | VESA Compliance」（官方）：https://compliance.vesa.org/home（DP 2.1 認證門檻：最低 HBR2 + DSC，並擇一支援 UHBR / AdaptiveSync SDP / LTTPR / Panel Replay）
4. usb-typec-pd-altmode skill（本地知識庫，非獨立規格文件）：PD 3.2 Rev 3.2 V1.2、EPR、DP Alt Mode VDM 流程、pin assignment C/D/E、AUX 走 SBU1/SBU2、HPD 透過 DP Status/Attention VDM
5. displayport-edid-dsc-mst skill（本地知識庫，非獨立規格文件）：DP link rate、AUX channel、DPCD、HPD long/short pulse、LTTPR

> 規格需 NDA 者只寫公開資訊，實際開發請對照手上的 NDA 文件。不確定之處已標「待查證」。
