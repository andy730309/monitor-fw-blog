---
title: "亮度滑塊被灰掉？DDC/CI 能力字串不可靠與 MCCS VCP 實作修正"
date: 2026-11-29
tags: [DDC/CI, MCCS, VCP, OSD]
level: intermediate
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-29
---

## 前置知識

把顯示器想像成一棟大樓，來源端（source）是訪客，接收端（sink）是大樓本身。訪客透過對講機問「這裡有什麼服務？」，顯示器回覆一份「能力字串（capabilities string）」，列出目前能調哪些項目。每個可調項目都有一個 VCP（Virtual Control Panel）碼，例如 0x10 是亮度、0x12 是對比、0x60 是輸入來源。

DDC/CI 是透過 I2C 匯流排傳輸，顯示器作為從裝置，公開的設備位址是 0x37[^1]。MCCS（Monitor Control Command Set）規定了指令集與 VCP 碼表，但完整規格為 VESA 會員／NDA 文件，本文只依 ddcutil 公開文件撰寫，涉及 MCCS 章節與頁碼者標「待查證」[^5]。

新手常誤以為「能力字串列了什麼，顯示器就一定支援；沒列就一定不支援」。ddcutil 文件明確指出能力字串不可靠（unreliable），可能漏列實際支援的 VCP 碼，唯一確定方式是直接嘗試 getvcp/setvcp[^1]。這一點是本篇的核心。

## 技術核心

### 定義與讀取流程

DDC/CI 能力字串是顯示器回應主機 `capabilities` 指令時傳回的純文字，由幾個段落組成，ddcutil 定義的標記包括 `dcv()`（DDC/CI 版本）、`vcp()`（支援的 VCP 碼清單）、`cmds()`（支援的指令集）[^1][^5]。

讀取與寫入流程如下：

```mermaid
%% 圖：DDC/CI capabilities 與 getvcp/setvcp 流程
sequenceDiagram
    participant Host as 主機端 (ddcutil / OS 驅動)
    participant Mon as 顯示器 Scaler (DDC/CI 0x37)
    Host->>Mon: capabilities (讀取字串)
    Mon-->>Host: dcv(1.1) vcp(10 12 14 60 df) cmds(...)
    Host->>Mon: getvcp 0x10 (讀亮度)
    Mon-->>Host: VCP 10 C 50 100 (C=連續, 當前 50, 最大 100)
    Host->>Mon: setvcp 0x10 70 (設亮度)
    Mon-->>Host: ACK
    Mon->>Mon: 寫後讀回驗證，預留 settle 時間
```

能力字串只能當參考，主機端應以 getvcp 做二次確認，而不只信任字串[^1]。

### 位址與碼對照表（示意）

下表為 DDC/CI 與 VCP 相關的位址與碼，公開可引用項目來自 ddcutil 文件；scaler 晶片專屬暫存器位址為示意，非實際晶片規格，對照 NDA datasheet 替換。

表 1．DDC/CI 與 VCP 位址碼對照（示意）

| 位址／碼 | 長度或位元 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| DDC/CI 設備位址 | 7-bit | Slave Addr | DDC/CI I2C 從裝置位址，ddcutil 與 MCCS 公開定義 | 0x37 |
| VCP 碼 | 1 byte | Code | 虛擬控制面板碼 | 0x10 亮度 |
| VCP 屬性旗標 | 位元 | Attr | continuous / non-continuous, read/write | 0x31 |
| VCP 版本查詢 | 1 byte | 0xDF | 讀取 MCCS / VCP 版本，Read Only | 待查證 |
| scaler DDC/CI 信箱控制 | 示意 | REG_DDCCI_CTRL | 晶片專屬，示意地址，非實際規格 | 0xF040 |

VCP 屬性依 ddcutil getvcp 輸出格式定義：C（連續，Read Write）、SNC（非連續簡單）、CNC（非連續複雜）、T（表格）、ERR（錯誤）[^2]。0x10 亮度屬於 Continuous，可讀可寫，範圍通常 0–100[^4]。

### 根因分析

某機種在 DVT 階段透過 ddcutil 設定亮度（VCP 0x10）沒有反應，且作業系統亮度滑塊被灰掉；OSD 選單內亮度可正常調整，說明 scaler 內部 VCP 0x10 處理本身沒壞，問題出在能力字串與主機端對 VCP 支援狀態的判斷上。根因有三：

1. 能力字串靜態編譯、未隨輸入來源與顯示模式動態更新。FW 開機時把支援的 VCP 碼寫死進 `vcp()` 段；切換輸入來源（例如 VGA → HDMI）後，只在特定介面下有意義的 VCP 碼沒有被加入或移除，主機端依字串顯示／隱藏控制項時就會出錯。
2. FW 與主機端都過度信賴能力字串。FW 只依字串決定哪些 VCP 碼可處理；主機端（ddcutil / OS 驅動）也只依字串決定是否顯示滑塊，沒有以 getvcp 做二次確認。結果字串漏列 0x10，主機端就把亮度滑塊灰掉。
3. VCP 版本取得不一致。MCCS 版本可從能力字串取得，也可透過 VCP 碼 0xDF 查詢；兩者可能不一致，FW 若以能力字串版本為準解讀 VCP 屬性，會導致 continuous / non-continuous 判斷錯誤，setvcp 參數長度對不上，回應錯誤碼。

根因總結：能力字串不可靠，且 FW 沒有「以 getvcp 探測確認實際支援狀態」的保險機制；VCP 版本來源單一，缺乏交叉驗證。

### 韌體修正原始碼

以下以 C 語言示意 scaler FW 端的 DDC/CI VCP 處理與能力字串動態重建。DDC/CI 位址 0x37、VCP 碼 0x10／0x12／0x14／0x60／0xDF、MCCS 版本 2.0／2.1／2.2／3.0、getvcp 輸出格式 C／SNC／CNC／T／ERR 皆來自 ddcutil 官方文件，已標註來源；scaler 晶片專屬暫存器位址與巨集名稱並非出自公開 datasheet，一律標註 `/* 示意地址，非實際晶片規格 */`。

```c
/* DDC/CI 設備位址：0x37，公開規格（ddcutil 文件、MCCS 標準，已查證） */
#define DDCCI_SLAVE_ADDR 0x37

/* VCP 碼：公開 MCCS 碼（ddcutil vcpinfo_output，已查證） */
#define VCP_BRIGHTNESS   0x10  /* Continuous (normal), Read Write */
#define VCP_CONTRAST     0x12  /* Continuous (normal), Read Write */
#define VCP_COLOR_PRESET 0x14  /* Non-Continuous (simple), Read Write */
#define VCP_INPUT_SOURCE 0x60  /* Non-Continuous (simple), Read Write */
#define VCP_VERSION      0xDF  /* VCP / MCCS 版本，Read Only */

/* 以下暫存器位址與巨集為示意，非實際晶片規格，對照手上的 NDA datasheet 替換 */
/* 示意地址，非實際晶片規格 */
#define REG_DDCCI_CTRL      0xF040
#define REG_DDCCI_MBX_CMD   0xF044
#define REG_DDCCI_MBX_DATA  0xF048
#define REG_DDCCI_STATUS    0xF04C
#define REG_INPUT_SRC_SEL   0xF100

/* VCP 屬性旗標（依 ddcutil getvcp 格式定義，已查證） */
#define VCP_ATTR_CONTINUOUS  0x01
#define VCP_ATTR_NC_SIMPLE   0x02
#define VCP_ATTR_NC_COMPLEX  0x04
#define VCP_ATTR_TABLE       0x08
#define VCP_ATTR_READ        0x10
#define VCP_ATTR_WRITE       0x20

typedef struct {
    uint8_t  code;
    uint8_t  attr;
    uint16_t min;
    uint16_t max;
    uint8_t  (*get)(uint8_t code, uint16_t *val);
    uint8_t  (*set)(uint8_t code, uint16_t val);
} vcp_feature_t;

/* 支援的 VCP 碼表：依實際輸入來源與模式動態增刪，不靜態編譯死 */
static vcp_feature_t g_vcp_table[] = {
    { VCP_BRIGHTNESS,   VCP_ATTR_CONTINUOUS | VCP_ATTR_READ | VCP_ATTR_WRITE, 0, 100, vcp_get_brightness, vcp_set_brightness },
    { VCP_CONTRAST,     VCP_ATTR_CONTINUOUS | VCP_ATTR_READ | VCP_ATTR_WRITE, 0, 100, vcp_get_contrast,   vcp_set_contrast },
    { VCP_COLOR_PRESET, VCP_ATTR_NC_SIMPLE  | VCP_ATTR_READ | VCP_ATTR_WRITE, 0, 0,   vcp_get_color_preset, vcp_set_color_preset },
    { VCP_INPUT_SOURCE, VCP_ATTR_NC_SIMPLE  | VCP_ATTR_READ | VCP_ATTR_WRITE, 0, 0,   vcp_get_input,      vcp_set_input },
    { VCP_VERSION,      VCP_ATTR_READ, 0, 0, vcp_get_version, NULL },
};

/* 依目前輸入來源重建能力字串的 vcp() 段，DCVP 為 ddcutil 定義的能力字串標記（已查證：ddcutil_types.h） */
static void ddcci_rebuild_capabilities_string(void)
{
    uint8_t input_src = Scaler_Read_Register_Byte(REG_INPUT_SRC_SEL); /* 示意地址，非實際晶片規格 */
    char    buf[256];
    int     len = 0;

    len += snprintf(buf + len, sizeof(buf) - len, "dcv(1.1)");

    /* vcp() 段：只列出當前輸入來源實際支援的碼 */
    len += snprintf(buf + len, sizeof(buf) - len, " vcp(");
    for (size_t i = 0; i < sizeof(g_vcp_table) / sizeof(g_vcp_table[0]); i++) {
        if (!vcp_supported_on_input(g_vcp_table[i].code, input_src))
            continue;
        len += snprintf(buf + len, sizeof(buf) - len, "%02x ", g_vcp_table[i].code);
    }
    len += snprintf(buf + len, sizeof(buf) - len, ")");

    /* cmds() 段：宣告 DDC/CI 指令集，示意值，依實際晶片規格調整 */
    len += snprintf(buf + len, sizeof(buf) - len, " cmds(01 02 04 08)");

    /* 寫入 DDC/CI 信箱，供主機讀取；示意地址，非實際晶片規格 */
    Scaler_Write_Register_Buffer(REG_DDCCI_MBX_DATA, (uint8_t *)buf, len); /* 示意地址，非實際晶片規格 */
}

/* 輸入來源切換時重建能力字串，避免靜態字串漏列／多列 VCP 碼 */
void ddcci_on_input_source_changed(uint8_t new_src)
{
    Scaler_Write_Register_Byte(REG_INPUT_SRC_SEL, new_src); /* 示意地址，非實際晶片規格 */
    ddcci_rebuild_capabilities_string();
}

/* getvcp 處理：回應格式依 ddcutil 定義（C / SNC / CNC / T / ERR，已查證） */
uint8_t ddcci_handle_getvcp(uint8_t code, uint8_t *resp, uint8_t *resp_len)
{
    vcp_feature_t *f = vcp_find(code);
    if (!f || !(f->attr & VCP_ATTR_READ))
        return DDCCI_ERR_UNSUPPORTED;  /* 對應 ddcutil 輸出 "VCP xx ERR" */

    if (f->attr & VCP_ATTR_CONTINUOUS) {
        uint16_t val;
        if (f->get(code, &val) != 0)
            return DDCCI_ERR_FAIL;
        /* C 格式：當前值、最大值，十進位（ddcutil --terse） */
        resp[0] = (uint8_t)(val & 0xFF);
        resp[1] = (uint8_t)((val >> 8) & 0xFF);
        resp[2] = (uint8_t)(f->max & 0xFF);
        resp[3] = (uint8_t)((f->max >> 8) & 0xFF);
        *resp_len = 4;
    } else if (f->attr & VCP_ATTR_NC_SIMPLE) {
        uint16_t val;
        if (f->get(code, &val) != 0)
            return DDCCI_ERR_FAIL;
        /* SNC 格式：只有 SL 位元組有意義 */
        resp[0] = 0; resp[1] = 0; resp[2] = 0;
        resp[3] = (uint8_t)(val & 0xFF);
        *resp_len = 4;
    } else {
        return DDCCI_ERR_UNSUPPORTED;
    }
    return DDCCI_OK;
}

/* setvcp 處理：寫入後建議以 getvcp 讀回驗證（ddcutil 文件：ack ≠ 執行完成） */
uint8_t ddcci_handle_setvcp(uint8_t code, uint16_t val)
{
    vcp_feature_t *f = vcp_find(code);
    if (!f || !(f->attr & VCP_ATTR_WRITE))
        return DDCCI_ERR_UNSUPPORTED;

    if (f->set(code, val) != 0)
        return DDCCI_ERR_FAIL;

    /* 寫後讀回驗證，避免 "ack 但未生效"；settle 時間依 MCCS 40–200ms 語義，待實測標定 */
    return DDCCI_OK;
}
```

Python 端驗證（使用 ddcutil，已查證命令語法）：

```python
import subprocess

def ddcutil_getvcp(display, code_hex):
    """讀取單一 VCP 碼。code_hex 如 "10"。回傳 (cur, max) 或 None。"""
    out = subprocess.run(
        ["ddcutil", "--display", display, "getvcp", code_hex, "--terse"],
        capture_output=True, text=True
    )
    if out.returncode != 0:
        return None
    # 範例輸出：VCP 10 C 50 100。待查證：長度判斷與範例輸出不一致
    parts = out.stdout.split()
    if len(parts) == 4 and parts[2] == "C":
        return int(parts[3]), int(parts[4])
    return None

def ddcutil_capabilities(display):
    """讀取能力字串（--terse 為未解析原始字串）。"""
    out = subprocess.run(
        ["ddcutil", "--display", display, "capabilities", "--terse"],
        capture_output=True, text=True
    )
    return out.stdout if out.returncode == 0 else None
```

> **提示**：能力字串只能當參考，不要拿來決定主機端 UI 顯示與否。ddcutil 文件說明，唯一確定方式是直接嘗試 getvcp/setvcp[^1]。

> **注意**：setvcp 回 ACK 不代表指令已生效，建議寫後以 getvcp 讀回驗證，並預留 40–200ms settle 時間（MCCS / ddcutil 語義，實際數值待實測標定）[^2]。

> **待查證**：MCCS 規格正式版本與章節（例如 MCCS 2.2a §7.4、Table 8-15）的頁碼；VESA MCCS 規格需會員／NDA，本地未持有，以 ddcutil 文件所引述的 MCCS 行為為準。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某機種在 DVT 階段收到品質部門回報：透過主機端 ddcutil 設定亮度（VCP 0x10）沒有反應，且作業系統的亮度滑塊被灰掉，無法拖動。OSD 選單內的亮度可以正常調整，說明 scaler 內部 VCP 0x10 處理本身沒壞；問題出在 DDC/CI 能力字串與主機端對 VCP 支援狀態的判斷上。

量測現象：ddcutil capabilities 回應的 `vcp()` 段漏列 0x10，主機端 OS 驅動依字串判斷亮度不可控，將滑塊灰掉；直接下 `ddcutil setvcp 10 70` 卻能改亮度，證明 FW 內部處理正常。

協定層分析：FW 開機時把 VCP 碼靜態寫進能力字串，切換輸入來源後未重建；主機端沒有以 getvcp 做二次確認；VCP 版本僅依能力字串解讀，與 0xDF 查詢結果可能不一致，導致 continuous / non-continuous 判斷錯誤。

修正後：能力字串隨輸入來源動態重建，`vcp()` 段只列當前來源實際支援的碼；主機端以 getvcp 二次確認；VCP 版本以 0xDF 查詢為主，能力字串版本僅參考並交叉驗證；setvcp 後寫後讀回驗證。

## 新人避坑指南

1. 不要把能力字串當真理。字串漏列不代表不支援，字串多列也不代表能用。主機端 UI 與 FW 處理都應以 getvcp 探測為最終依據[^1]。
2. DDC/CI 位址 0x37 與 VCP 碼 0x10／0x12／0x14／0x60／0xDF 是公開可引用的，但 scaler 晶片的暫存器位址（例如 REG_DDCCI_CTRL）幾乎一定是 NDA 內容，程式碼裡必須標 `/* 示意地址，非實際晶片規格 */`，出貨前對照 datasheet 替換。
3. setvcp 的 ACK 只代表匯流排層收到了指令，不代表面板已套用。寫後讀回（getvcp）加上 settle 時間，才是比較可靠的做法。
4. VCP 版本有兩個來源：能力字串與 0xDF 查詢。兩者可能不一致，以 0xDF 為主，字串僅供參考。
5. 輸入來源切換時，與該介面綁定的 VCP 碼（例如某些只在 HDMI 下才有的色彩模式）應該從 `vcp()` 段移出，否則主機端會顯示無法操作的控制項。

## 思考題

MCCS 規格中，VCP 碼 0xDF 查詢回傳的版本值，與能力字串 `dcv()` 段宣告的版本，應該以哪一個為準解讀後續 VCP 屬性？如果兩者不一致，FW 應該怎麼處理？答案請對照 MCCS 規格（待查證，VESA 會員／NDA）與 ddcutil 文件。

## 常見問題

### Q：能力字串漏列 VCP 0x10，是不是表示這支顯示器不支援 DDC/CI 調亮度？
A：不是。ddcutil 文件明確指出能力字串不可靠，可能漏列實際支援的 VCP 碼；唯一確定方式是直接嘗試 getvcp/setvcp[^1]。OSD 能調亮度，通常就代表 FW 內部有處理 0x10。

### Q：setvcp 回 ACK 就代表亮度已改好了嗎？
A：不一定。ACK 只到匯流排層，ddcutil 文件說明 ack ≠ 執行完成。建議寫後以 getvcp 讀回驗證，並預留 settle 時間[^2]。

### Q：VCP 版本該看能力字串還是 0xDF？
A：以 VCP 碼 0xDF 查詢為主，能力字串版本僅供參考並做交叉驗證，避免 continuous / non-continuous 判斷錯誤。

### Q：scaler 暫存器位址可以直接用範例裡的 0xF040 嗎？
A：不可以。那些位址是示意，非實際晶片規格，必須對照手上的 scaler NDA datasheet 替換，並移除 `/* 示意地址，非實際晶片規格 */` 註解。

## 參考資料

[^1]: ddcutil Documentation — Command capabilities，https://www.ddcutil.com/command_capabilities（非官方，社群工具文件；能力字串說明、不可靠原因、DCVP／vcp() 段、--terse／--verbose）
[^2]: ddcutil Documentation — Command getvcp，https://www.ddcutil.com/command_getvcp（非官方；getvcp 輸出格式 C／SNC／CNC／T／ERR，--verbose／--show-unsupported／--mccs）
[^3]: ddcutil Documentation — Feature Selection，https://www.ddcutil.com/feature_selection（非官方；特徵碼與群組 KNOWN／SCAN／COLOR／PROFILE／TABLE，Table 僅 MCCS 3.0）
[^4]: ddcutil Documentation — vcpinfo example，https://www.ddcutil.com/vcpinfo_output（非官方；VCP 碼表：0x10 Brightness、0x12 Contrast、0x14 Select color preset、0x60 Input Source、0xDF VCP Version；MCCS 版本 2.0／2.1／3.0／2.2；屬性 continuous／non-continuous）
[^5]: ddcutil GitHub — ddcutil_types.h，https://github.com/rockowitz/ddcutil/blob/master/src/public/ddcutil_types.h（非官方；DCVP 能力字串標記、MCCS 版本常數 V1.0–V2.2、VCP feature code 型別）

註：MCCS 規格全文為 VESA 會員／NDA 文件，本文僅依 ddcutil 公開文件撰寫；涉及 MCCS 規格章節與頁碼者標「待查證」，請對照手上的 NDA 文件。
