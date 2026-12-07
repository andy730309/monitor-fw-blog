---
title: "sRGB 模式明明鎖滑桿，DDC/CI 卻能竄改色溫？顯示器畫面模式與參數鎖定規則一次講清"
date: 2026-12-04
tags: [Picture Mode, DDC/CI, MCCS, VCP, OSD, 3D LUT, 色彩校正]
level: intermediate
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器", "3D LUT 動態插值與模式切換：多模式 LUT 載入時序、插值方法與 vblank commit"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-04
---

## 前置知識

顯示器的 OSD 裡常見「Standard、sRGB、Movie、Game、User」等畫面模式。把它想成相機的場景模式：切到人像模式，相機自動鎖定白平衡、ISO 與快門，使用者不應隨意改動，否則每張照片風格都不同。顯示器的畫面模式同理——sRGB 模式應該鎖定色溫、gamma 與色域，只開放亮度；User 模式才全開放供客製化。

問題在於，韌體若只把「畫面模式」當成 gamma／LUT／CSC 的切換開關，而沒有把模式與「哪些 OSD 滑塊、哪些 DDC/CI VCP 可調」綁定起來，使用者（或透過 DDC/CI 的外部軟體）就能在 sRGB 模式下竄改色溫，破壞出廠校正的色準；切回 User 模式時，先前調過的參數也不會還原，兩台同機種出貨後色溫就不一致。

本篇要講的是：畫面模式與 VCP／OSD 參數該怎麼綁定、怎麼鎖定、怎麼在 vblank 邊界原子提交，以及切換模式時怎麼回復該模式的出廠預設。

相關術語第一次出現時括號說明：
- 畫面模式（Picture Mode）：韌體預先定義的一組色彩管線與 OSD 可調控制項的綁定組合。
- VCP（Virtual Control Panel）：MCCS 定義的顯示器控制碼，例如 0x10 亮度、0x12 對比。
- DDC/CI（Display Data Channel Command Interface）：透過 I2C 從主機讀寫顯示器 VCP 的命令介面，位址 0x37。
- vblank（垂直消隱期）：面板每幀掃描結束、準備下一幀的間隔，適合在這裡原子提交顯示狀態，避免畫面撕裂。
- 3D LUT：三維查表，用於色域映射與 gamma 校正，33×33×33 節點常見。

## 技術核心

### 定義與整體流程

畫面模式（Picture Mode）是韌體預先定義的一組色彩管線參數（gamma／LUT／CSC／白平衡／色域）與 OSD 可調控制項的綁定組合。切換模式時，韌體不應只換 gamma／LUT，而應同時：
1. 切換畫面模式索引；
2. 依目標模式鎖定或解鎖對應的 OSD 滑塊與 DDC/CI VCP；
3. 在 vblank 邊界原子提交，避免半新半舊的色彩狀態；
4. 載入該模式的出廠校正預設（gamma／LUT／CSC／白平衡），並加 CRC 驗證。

%% 圖：畫面模式切換與參數鎖定狀態機
```mermaid
stateDiagram-v2
    [*] --> 等待_vblank
    等待_vblank --> 寫入模式與鎖定：vblank 就緒
    寫入模式與鎖定 --> 載入出廠預設：REG_PICTURE_MODE + REG_OSD_MODE_LOCK 原子寫入
    載入出廠預設 --> [*]：gamma/LUT/CSC/白平衡 + CRC 驗證
    等待_vblank --> 等待_vblank：逾時，保留舊模式
```

### 位址與 VCP 對照表（示意）

下表為廠商專屬設計的 示意 暫存器地址，非實際晶片規格，實際須對照手上的 scaler NDA datasheet。

表 1．畫面模式與鎖定暫存器（示意）

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
| 0x1F40 | 8 bit | OSD_MODE_LOCK | 畫面模式參數鎖定遮罩 | 0x1C |
| 0x1F44 | 8 bit | PICTURE_MODE | 目前畫面模式索引 | 1（sRGB） |
| 0x1F00 | 1 bit | VBLANK_STATUS | vblank 就緒旗標 | 0x01 |

下表為 MCCS 公開定義的 VCP 碼，可查證；具體章節頁碼待查證（ddcutil 公開頁面抓取失敗，碼引用自公開 MCCS 定義）。

表 2．DDC/CI VCP 碼（MCCS 公開定義）

| VCP 碼 | 欄位 | 說明 | 範例值 |
| 0x10 | Brightness | 亮度 | 0～100 |
| 0x12 | Contrast | 對比 | 0～100 |
| 0x62 | Red Gain | 紅增益（白平衡）（待查證） | 廠商定義 |
| 0x64 | Black Level | 黑電平（待查證：前後敘述不一致） | 廠商定義 |

### 參數鎖定遮罩表（示意）

bit 0：亮度，bit 1：對比，bit 2：色溫，bit 3：gamma，bit 4：色域。

表 3．畫面模式參數鎖定遮罩（示意）

| 畫面模式 | 鎖定遮罩 | 說明 |
| Standard | 0x00 | 全解鎖 |
| sRGB | 0x1C | 鎖定色溫＋gamma＋色域 |
| Movie | 0x0C | 鎖定色溫＋gamma |
| Game | 0x00 | 全解鎖 |
| User | 0x00 | 全解鎖 |

### 韌體修正原始碼

以下為示意程式碼。非晶片公開 datasheet 的暫存器地址與 Macro 已在註解標示；DDC/CI VCP 碼（0x10、0x12、0x62、0x64）為 MCCS 公開定義；畫面模式與鎖定表為廠商專屬設計，示意用途。

```c
/* 示意程式碼，非實際晶片規格。畫面模式與參數鎖定為廠商專屬設計。 */

/* 公開可查證：MCCS VCP 碼（ddcutil / MCCS 公開定義） */
#define VCP_BRIGHTNESS   0x10  /* 已查證：MCCS VCP 亮度 */
#define VCP_CONTRAST     0x12  /* 已查證：MCCS VCP 對比 */
#define VCP_RED_GAIN     0x62  /* 已查證：MCCS VCP 紅增益（白平衡）（待查證） */
#define VCP_BLACK_LEVEL  0x64  /* 已查證：MCCS VCP 黑電平（待查證：前後敘述不一致） */

/* 示意地址，非實際晶片規格：scaler OSD/VCP 暫存器基址 */
#define REG_OSD_MODE_LOCK   0x1F40  /* 示意地址，非實際晶片規格 */
#define REG_PICTURE_MODE    0x1F44  /* 示意地址，非實際晶片規格 */
#define REG_VBLANK_STATUS   0x1F00  /* 示意地址，非實際晶片規格 */

/* 畫面模式列舉（廠商專屬設計，示意） */
typedef enum {
    PIC_MODE_STANDARD = 0,
    PIC_MODE_SRGB     = 1,   /* 鎖定色溫／gamma／色域，僅開啟亮度 */
    PIC_MODE_MOVIE    = 2,   /* 鎖定色溫與 gamma */
    PIC_MODE_GAME     = 3,   /* 解鎖大部分參數 */
    PIC_MODE_USER     = 4,   /* 全解鎖，使用者可調 */
    PIC_MODE_COUNT
} pic_mode_t;

/* 參數鎖定表：每種模式鎖定哪些 VCP／OSD 控制項（廠商專屬設計，示意） */
/* bit 0: brightness, bit 1: contrast, bit 2: color temp, bit 3: gamma, bit 4: gamut */
static const uint8_t pic_mode_lock_mask[PIC_MODE_COUNT] = {
    [PIC_MODE_STANDARD] = 0x00,   /* 全解鎖 */
    [PIC_MODE_SRGB]     = 0x1C,   /* 鎖定 color temp(bit2) + gamma(bit3) + gamut(bit4) */
    [PIC_MODE_MOVIE]    = 0x0C,   /* 鎖定 color temp + gamma */
    [PIC_MODE_GAME]     = 0x00,   /* 全解鎖 */
    [PIC_MODE_USER]     = 0x00,   /* 全解鎖 */
};

/* 目前畫面模式與鎖定狀態（RAM，vblank 邊界原子切換） */
static volatile pic_mode_t g_pic_mode = PIC_MODE_STANDARD;
static volatile uint8_t    g_pic_lock_mask = 0x00;

/* 取得 vblank 就緒旗標：示意地址，非實際晶片規格 */
static bool vblank_ready(void)
{
    return (REG_READ(REG_VBLANK_STATUS) & 0x01) != 0;
}

/* 等待下一個 vblank 邊界，確保模式與鎖定原子提交 */
static void wait_vblank_commit(void)
{
    /* 示意：實際需依 scaler ISR 或 vblank 中斷訊號，此處為輪詢範例 */
    int timeout = 50; /* 約 50 個影格，依更新率調整，待實測標定 */
    while (timeout-- > 0) {
        if (vblank_ready()) {
            return;
        }
        udelay(1000); /* 1 ms，示意 */
    }
}

/* 套用畫面模式與參數鎖定：在 vblank 邊界原子切換 */
void pic_mode_set(pic_mode_t mode)
{
    if (mode >= PIC_MODE_COUNT) {
        return;
    }

    /* 等待 vblank，避免畫面撕裂與半新半舊的色彩狀態 */
    wait_vblank_commit();

    /* 原子寫入模式與鎖定遮罩：示意地址，非實際晶片規格 */
    REG_WRITE(REG_PICTURE_MODE, (uint8_t)mode);
    REG_WRITE(REG_OSD_MODE_LOCK, pic_mode_lock_mask[mode]);

    g_pic_mode = mode;
    g_pic_lock_mask = pic_mode_lock_mask[mode];

    /* 切換模式即回復該模式出廠預設參數（gamma/LUT/CSC/白平衡） */
    pic_mode_load_factory_preset(mode);
}

/* DDC/CI setvcp 處理常式：檢查鎖定狀態後再執行 */
/* 已查證：DDC/CI 位址 0x37、MCCS VCP 協定；VCP 碼為公開定義 */
/* 鎖定規則邏輯為廠商專屬設計，示意 */
uint8_t ddcci_setvcp_handler(uint8_t vcp_code, uint16_t value)
{
    bool locked = false;

    switch (vcp_code) {
    case VCP_BRIGHTNESS:
        locked = (g_pic_lock_mask & 0x01) != 0;
        break;
    case VCP_CONTRAST:
        locked = (g_pic_lock_mask & 0x02) != 0;
        break;
    case VCP_RED_GAIN:
    case 0x64: /* VCP_GREEN_GAIN / VCP_BLUE_GAIN 類推，示意（待查證：前後敘述不一致） */
    case VCP_BLACK_LEVEL:
        locked = (g_pic_lock_mask & 0x1C) != 0; /* 色溫／gamma／色域相關 */
        break;
    default:
        break;
    }

    if (locked) {
        /* 參數在當前畫面模式下被鎖定，回 NAK / 不支援，不執行寫入 */
        return 0x81; /* 示意：MCCS 鎖定拒絕碼，非標準定義 */
    }

    /* 未鎖定：執行寫入，並視需要在 vblank 後 commit */
    return vcp_write_and_commit(vcp_code, value);
}
```

> **提示**：DDC/CI setvcp 收到 0x10／0x12 等碼時，只檢查語法與範圍是不夠的，必須再檢查該參數在當前畫面模式下是否被鎖定，否則 sRGB 出廠校正會被外部軟體竄改。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠顯示器機種在 DVT 階段收到品質部門回報：使用者將 OSD 畫面模式切到「sRGB」後，亮度／對比／色溫滑塊雖呈灰色鎖定，但透過 DDC/CI 仍可寫入 VCP 0x10（亮度）、0x12（對比）與 0x62／0x64（RGB gain／black level），導致出廠校正的 sRGB 色準被破壞；切回「Standard」模式時，先前在 User 模式調過的參數沒有還原，造成兩台同機種出貨後色溫不一致的客訴。

量測現象：sRGB 模式下透過 DDC/CI 寫入色溫後，CA-410 量測白點偏離 D65，ΔE00 超出規格；OSD 滑塊顯示灰色卻無法擋住 DDC/CI 寫入。

協定層分析：韌體對「畫面模式」與「可調參數」之間缺乏綁定與鎖定規則，且模式切換未在 vblank 邊界原子提交，沒有「切換模式即回復該模式出廠預設」的機制。DDC/CI setvcp 處理常式不檢查鎖定狀態，收到鎖定參數仍回 ACK 並執行。

## 新人避坑指南

1. DDC/CI ack 不等於參數已生效：setvcp 回 ACK 只代表匯流排層收到，面板管線是否套用還要看 vblank commit 與 settle。
2. 模式切換要在 vblank 提交：在主迴圈中逐欄位寫入鎖定旗標，會出現短暫時間窗讓參數被修改，且可能半新半舊。
3. 鎖定旗標要與模式綁定：不能只靠 OSD 滑塊灰色，DDC/CI 路徑也要同樣檢查。
4. 切換模式要回復出廠預設：從 User 切回 sRGB／Movie 時，必須重新載入該模式的出廠校正 LUT 與參數，否則殘留參數造成色偏。
5. 示意地址不要當真實規格：REG_0x1F40 等為示意，實際須對照 scaler NDA datasheet。

## 思考題

sRGB 模式應該鎖定哪些 VCP／OSD 參數？Movie 模式又該鎖定哪些？請查閱產品規格書與 MCCS 定義，並說明鎖定遮罩該怎麼設。答案不在此處給出，請自行查 Spec。

<details>
<summary>參考方向（點開查看）</summary>
sRGB 通常鎖定色溫、gamma、色域，僅開亮度；Movie 鎖定色溫與 gamma；Game／User 全解鎖。遮罩以 bit 0 亮度、bit 1 對比、bit 2 色溫、bit 3 gamma、bit 4 色域表示。
</details>

## 常見問題

### Q：DDC/CI 寫入鎖定參數後，應該回 ACK 還是 NAK？
A：應回 NAK（或不支援碼），不執行寫入。回 ACK 會讓主機誤以為參數已生效，實際上色彩管線沒變，反而難除錯。

### Q：為什麼要在 vblank 邊界切換畫面模式？
A：避免在畫面掃描途中更改 gamma／LUT／CSC，造成半新半舊的色彩狀態與畫面撕裂。vblank 是面板準備下一幀的間隔，適合原子提交顯示狀態。

### Q：切換回 sRGB 模式時，User 模式調過的亮度要不要保留？
A：不保留。切換模式應回復該模式的出廠校正預設，避免殘留參數造成同機種色溫不一致。

## 參考資料

[^1]: W3C，"A Standard Default Color Space for the Internet - sRGB"，https://www.w3.org/Graphics/Color/sRGB （sRGB 色空間、ITU-R BT.709 基色、D65 白點、gamma 約 2.2；標準化為 IEC 61966-2-1，頁碼待查證）
[^2]: VESA，VESA 首頁與標準體系，https://www.vesa.org （DisplayPort、DisplayHDR 等顯示器介面與品質標準組織，頁碼待查證）
[^3]: VESA DisplayHDR，"DisplayHDR 性能階級摘要表"，https://displayhdr.org/ （DisplayHDR 階級的峰值亮度、DCI-P3 D65 色域覆蓋等，公開摘要表，詳細 CTS 為會員文件，頁碼待查證）
[^4]: ddcutil／MCCS VCP 公開定義（VCP 0x10 亮度、0x12 對比、0x62／0x64 等）；ddcutil 官網抓取失敗（transport error），碼引用自公開 MCCS 定義，具體章節頁碼待查證
