---
title: "SCDC 讀寫一直 NACK、熱插拔就錯位？HDMI 2.1b scrambler 與 1/10、1/40 取樣比例的四層坑"
date: 2026-11-29
tags: [HDMI, SCDC, EDID, 認證, scrambler, TMDS]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "影像介面總覽：VGA / DVI / HDMI / DisplayPort / USB-C 的差異與演進"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-11-29
---

## 前置知識

把 HDMI 的 DDC bus 想成一條兩線的電話線（SCL／SDA），上面掛了好幾台分機，各有各的號碼。EDID 是 0x50，DDC/CI 是 0x37，SCDC（Status and Control Data Channel，狀態與控制資料通道）是 0x54。三台分機共用同一對線，但來源端（source）撥的是不同號碼，找的人也不一樣。新人最常踩的第一個坑，就是把 SCDC 當成 DDC/CI 在修，拿 `ddcutil` 去讀 0x37，怎麼樣都讀不到 scrambling 狀態。[^1][^6]

SCDC 是 HDMI 2.0 引進的通道，讓來源端讀寫接收端（sink）的狀態與控制位元。它有個前提：接收端 EDID 的 HF-VSDB 裡 `SCDC_Present` 必須是 1，來源端才可以存取 0x54；沒宣告就存取，行為不在規格保障內。[^6]

再來兩個名詞要先認識。scrambling（擾碼）是把資料打散、降低電磁干擾的處理；`TMDS_Bit_Clock_Ratio` 是 TMDS bit period 與 TMDS clock period 的比例，0 代表 1/10，1 代表 1/40。[^1] 這兩個設定必須成套，分開處理就出事，後面會講為什麼。

## 技術核心

SCDC 不是一套獨立協定，它是掛在 HDMI DDC bus 上的一組 I2C 暫存器。來源端先寫控制位（例如 0x20），再讀狀態位（例如 0x21）確認接收端真的跟上。握手流程看圖 1。

```mermaid
%% 圖：來源端與接收端的 SCDC 讀寫握手（出處：HDMI 2.0 §10.4.1、AMD PG235／PG236）
sequenceDiagram
    participant SRC as 來源端 source
    participant BUS as DDC bus 0x54
    participant SNK as 接收端 sink
    SRC->>BUS: 寫 offset 0x20 TMDS_Config
    BUS->>SNK: I2C write
    SNK-->>BUS: ACK 或 NACK
    BUS-->>SRC: 寫結果
    SRC->>BUS: 讀 offset 0x21 Scrambler_Status
    BUS->>SNK: I2C read
    SNK-->>BUS: 狀態位元組
    BUS-->>SRC: 0x21 值
```

圖 1．來源端與接收端的 SCDC 讀寫握手（出處：HDMI 2.0 §10.4.1、AMD PG235／PG236）

整張暫存器地圖先攤開，後面逐層拆解。表 1 只列本文會用到的區間，其餘 offset 對照完整規格。

表 1．SCDC 關鍵暫存器地圖（出處：HDMI 2.0 Table 10-15／10-19／10-20、TI DDC Overview、AMD PG236）

| 位址 | 長度 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0x01 | 1 byte | Sink Version | 接收端 SCDC 版本 | 待查證 |
| 0x02 | 1 byte | Source Version | 來源端寫入的版本 | 待查證 |
| 0x10 | 1 byte | Update_0 | 接收端設定、來源端寫 1 清除 | 待查證 |
| 0x20 | 1 byte | TMDS_Config | bit 0 = Scrambling_Enable，bit 1 = TMDS_Bit_Clock_Ratio | 0x00／0x03 |
| 0x21 | 1 byte | Scrambler_Status | bit 0 = Scrambling_Status，唯讀 | 0x00／0x01 |
| 0x30 | 1 byte | Config_0 | FRL 相關設定 | 待查證 |
| 0x31 | 1 byte | Config_1 | HDMI 2.1 FRL_Rate／FFE_Levels | 待查證 |
| 0x40 | 1 byte | Status_Flags_0 | FLT_READY／CLK_DETECTED 等狀態 | 待查證 |

> 提示：表 1 的 0x20／0x21 範例值是直接由位元定義推導（兩個 bit 都清 0 為 0x00、都設 1 為 0x03），不是某個來源端的實測常數；其餘 offset 的實際值本文沒有公開來源，標待查證。

### 根因一：I2C slave 回 NACK 與 bus 仲裁

SCDC 與 EDID、HDCP、DDC/CI 共用 DDC bus。接收端韌體如果把 SCDC slave 放進慢速主迴圈 polling，遇到 bus busy 或 arbitration loss 就來不及回 ACK，來源端收到 NACK。各家來源端的重試策略不同，沒有公開統一值（待查證），重試次數不足就直接判定 link 不穩。[^1][^7]

Xilinx 公開驅動 `XV_HdmiTx_ShowSCDC()` 的寫法是先寫 offset、檢查 `XST_SUCCESS`、再讀值；這種「寫－讀」序列對 NACK 特別敏感。[^7] 修正方向是把 SCDC slave 移到中斷上下文即時回 ACK，來源端寫 0x20 時一次收下整個位元組。

### 根因二：TMDS_Config 兩個 bit 要原子更新

這是核心 bug。HDMI 2.0 規格 Table 10-19（10.4.1.4）定義 0x20：bit 0 是 `Scrambling_Enable`，bit 1 是 `TMDS_Bit_Clock_Ratio`，比例定義為 (TMDS Bit Period)/(TMDS Clock Period)，0 = 1/10，1 = 1/40。[^1] TI 公開教材與 Xilinx 驅動都用 340 MHz TMDS clock 當分界：超過就開 scrambling 並用 1/40，否則 1/10。[^2][^7]

問題出在接收端韌體把兩個 bit 分開處理：`Scrambling_Enable` 由硬體自動套用，`TMDS_Bit_Clock_Ratio` 的取樣比例卻走另一條慢路徑（例如等下一次 vblank 才 commit）。結果來源端已經照 1/40 送，接收端還在 1/10 取樣，CDR（Clock and Data Recovery，時脈資料回復）短暫失鎖，畫面就出現雪花。兩個 bit 必須當成一組原子更新，而且在來源端送出高速資料前完成。

### 根因三：Scrambling_Status 回報

規格 Table 10-20（10.4.1.5）定義 0x21 bit 0 `Scrambling_Status`：接收端偵測到 scrambled control code sequences 時設 1，沒偵測到就設 0，這是唯讀位。[^1] 如果接收端的 scrambler detector 因為根因二的取樣比例錯而沒鎖到 control code，就會回 0；來源端讀到 0 以為 scrambling 沒生效，進入反覆重寫 0x20、降速重訓的惡性循環。這是「狀態回報錯」被來源端當成「link 失敗」的典型連鎖。

### 根因四：HPD／+5V reset 時序

規格明訂：0x20、0x21 的每個 bit，接收端必須在 +5V Power Signal 消失、或 HPD 低電位達 100 ms 以上時重置為 0。[^1] Intel GTS HDMI IP 文件也要求外部對 HPD 做 100 ms delay。[^5] 接收端韌體若用 polling 且週期大於 100 ms，或中斷遺漏，重置就延遲；來源端熱插拔後讀到舊的 1/40，但硬體已經回到 1/10，兩邊錯位。這跟 HPD 短脈衝 debounce 是同一類時序問題，只是這裡影響的是 SCDC 暫存器內容，不是 HPD 本身。

### 韌體修正程式碼

以下是接收端（monitor）韌體的示意實作。先講查證邊界：SCDC I2C 7-bit 位址 0x54、offset 0x20／0x21、兩個 bit 的語意、100 ms 重置門檻、340 MHz 分界，都是已查證的公開規格值；所有 `SCALER_*` Macro、中斷狀態暫存器、HPD 控制位、scrambler detector enable 位、CDR lock 旗標都是示意名稱與地址，要對照手上 NDA 的 scaler datasheet／SDK 替換。[^1][^2][^3][^4][^5]

```c
/* 示意地址，非實際晶片規格：以下 SCALER_* Macro 與暫存器皆為示意，需替換為手上 NDA datasheet 的值 */
#define SCALER_REG_SCDC_INT_STATUS   0xEA00u  /* 示意地址，非實際晶片規格 */
#define SCALER_REG_HPD_CTRL          0xEA10u  /* 示意地址，非實際晶片規格 */
#define SCALER_REG_SCRAMBLE_DETECT   0xEA20u  /* 示意地址，非實際晶片規格 */
#define SCALER_REG_CDR_LOCK          0xEA30u  /* 示意地址，非實際晶片規格 */

/* 已查證：HDMI 2.0 規格 Table 10-15／10-19／10-20（PDF p.119） */
#define SCDC_OFFSET_TMDS_CONFIG      0x20u    /* 已查證：TMDS_Config */
#define SCDC_OFFSET_SCRAMBLER_STATUS 0x21u    /* 已查證：Scrambler_Status，唯讀 */
#define SCDC_BIT_SCRAMBLE_EN         0x01u    /* 已查證：0x20 bit 0 */
#define SCDC_BIT_TMDS_CLK_RATIO      0x02u    /* 已查證：0x20 bit 1，0=1/10, 1=1/40 */
#define SCDC_BIT_SCRAMBLE_STATUS     0x01u    /* 已查證：0x21 bit 0 */
#define SCDC_SLAVE_ADDR_7BIT         0x54u    /* 已查證：SCDC I2C 7-bit 位址 */

/* 示意：接收端 SCDC 影子暫存器（shadow），非實際硬體暫存器 */
static struct {
    uint8_t tmds_config;      /* 對應 0x20 */
    uint8_t scrambler_status; /* 對應 0x21 */
    bool    hpd_low_100ms;
} g_scdc_shadow;

/*
 * 根因 4：HPD low >= 100 ms 或 +5V 消失時，重置 0x20/0x21 為 0（規格 10.4.1.4/10.4.1.5）。
 * 示意：中斷來源與暫存器為示意，100 ms 門檻為已查證規格值。
 */
static void scdc_reset_on_disconnect(void)
{
    if (g_scdc_shadow.hpd_low_100ms || !scaler_read_bit(SCALER_REG_HPD_CTRL, /* 示意 */ 0)) {
        g_scdc_shadow.tmds_config = 0x00u;
        g_scdc_shadow.scrambler_status = 0x00u;
        /* 示意：通知硬體回到 1/10 取樣並關閉 scrambler detector */
        scaler_write_bit(SCALER_REG_SCRAMBLE_DETECT, /* 示意 */ 0, 0u);
    }
}

/*
 * 根因 2：Scrambling_Enable 與 TMDS_Bit_Clock_Ratio 必須原子更新。
 * 已查證：340 MHz 以上用 scrambling + 1/40；以下用 1/10（TI 教材、Xilinx 驅動）。
 * 示意：tmds_clock_mhz 由 scaler 量測取得，取得方式依平台而異。
 */
static void scdc_apply_tmds_config(uint32_t tmds_clock_mhz)
{
    uint8_t cfg = 0x00u;

    if (tmds_clock_mhz > 340u) {
        cfg |= SCDC_BIT_SCRAMBLE_EN;      /* 0x20 bit 0 = 1 */
        cfg |= SCDC_BIT_TMDS_CLK_RATIO;   /* 0x20 bit 1 = 1，1/40 */
    } else {
        /* 兩位都保持 0：scrambling off + 1/10 */
        cfg = 0x00u;
    }

    /* 關鍵：一次寫入影子暫存器，再一次性 commit 到硬體取樣比例，避免只更新一半 */
    g_scdc_shadow.tmds_config = cfg;
    scaler_commit_sampling_ratio(/* 示意 */ (cfg & SCDC_BIT_TMDS_CLK_RATIO) ? 40u : 10u);
}

/*
 * 根因 3：Scrambling_Status 由接收端偵測 scrambled control code 後回報（唯讀）。
 * 已查證：0x21 bit 0 語意；示意：CDR lock 與 detector 暫存器。
 */
static void scdc_update_scrambler_status(void)
{
    bool cdr_locked = scaler_read_bit(SCALER_REG_CDR_LOCK, /* 示意 */ 0);
    bool detected   = scaler_read_bit(SCALER_REG_SCRAMBLE_DETECT, /* 示意 */ 1);

    if (cdr_locked && detected) {
        g_scdc_shadow.scrambler_status |= SCDC_BIT_SCRAMBLE_STATUS;
    } else {
        g_scdc_shadow.scrambler_status &= (uint8_t)~SCDC_BIT_SCRAMBLE_STATUS;
    }
}

/* 根因 1：SCDC slave 必須在中斷上下文即時回 ACK，不能等慢速主迴圈 polling */
void SCDC_I2C_SLAVE_ISR(void)  /* 示意：中斷向量名稱依平台而異 */
{
    uint8_t int_status = scaler_read8(SCALER_REG_SCDC_INT_STATUS); /* 示意 */

    if (int_status & /* 示意 */ SCDC_INT_WRITE) {
        /* 已查證：來源端寫 0x20 時，一次收下整個位元組 */
        g_scdc_shadow.tmds_config = scdc_i2c_rx_byte(); /* 示意 API */
        scdc_apply_tmds_config_from_source(g_scdc_shadow.tmds_config);
    }
    if (int_status & /* 示意 */ SCDC_INT_READ) {
        uint8_t off = scdc_i2c_get_offset(); /* 示意 API */
        if (off == SCDC_OFFSET_TMDS_CONFIG) {
            scdc_i2c_tx_byte(g_scdc_shadow.tmds_config); /* 已查證 offset */
        } else if (off == SCDC_OFFSET_SCRAMBLER_STATUS) {
            scdc_update_scrambler_status();
            scdc_i2c_tx_byte(g_scdc_shadow.scrambler_status); /* 已查證 offset */
        } else {
            scdc_i2c_tx_byte(0x00u); /* 示意：其餘 offset 回 0 */
        }
    }
    scaler_clear_irq(SCALER_REG_SCDC_INT_STATUS, int_status); /* 示意 */
}

/* 示意：來源端寫入 0x20 後，接收端同步硬體取樣比例（不可只改影子值） */
static void scdc_apply_tmds_config_from_source(uint8_t cfg)
{
    bool scramble_en = (cfg & SCDC_BIT_SCRAMBLE_EN) != 0u;
    bool ratio_40    = (cfg & SCDC_BIT_TMDS_CLK_RATIO) != 0u;

    /* 示意：硬體控制位；已查證的是 cfg 兩個 bit 的語意 */
    scaler_write_bit(SCALER_REG_SCRAMBLE_DETECT, /* 示意 */ 0, scramble_en ? 1u : 0u);
    scaler_commit_sampling_ratio(/* 示意 */ ratio_40 ? 40u : 10u);
}
```

### 除錯工具：i2c-dev 讀 SCDC

`ddcutil` 走的是 DDC/CI（0x37），讀不到 SCDC（0x54）。要讀 SCDC 得自己用 Linux `i2c-dev` 對 0x54 做 I2C 讀寫。下面片段的 0x54、0x20、0x21 是已查證的公開值，`/dev/i2c-N` 與 ioctl 流程是 Linux 公開 API，其餘註解為示意。[^1]

```python
import fcntl
import struct

I2C_SLAVE = 0x0703          # 已查證：Linux i2c-dev ioctl
SCDC_ADDR = 0x54            # 已查證：SCDC 7-bit I2C 位址
OFF_TMDS_CONFIG = 0x20      # 已查證：HDMI 2.0 Table 10-19
OFF_SCRAMBLE_STATUS = 0x21  # 已查證：HDMI 2.0 Table 10-20


def read_scdc(bus_path: str, offset: int) -> int:
    """示意：以 i2c-dev 讀 SCDC 單一位元組；offset/addr 為已查證公開值。"""
    with open(bus_path, "rb+", buffering=0) as fd:
        fcntl.ioctl(fd, I2C_SLAVE, SCDC_ADDR)
        fd.write(bytes([offset]))       # 示意：忽略 NACK 重試
        return fd.read(1)[0]


def dump(bus_path: str) -> None:
    cfg = read_scdc(bus_path, OFF_TMDS_CONFIG)
    status = read_scdc(bus_path, OFF_SCRAMBLE_STATUS)
    scramble_en = bool(cfg & 0x01)      # 已查證：0x20 bit 0
    ratio = 40 if (cfg & 0x02) else 10  # 已查證：0x20 bit 1，0=1/10, 1=1/40
    detected = bool(status & 0x01)      # 已查證：0x21 bit 0
    print(f"0x20={cfg:#04x} scrambling={scramble_en} ratio=1/{ratio}")
    print(f"0x21={status:#04x} scrambling_detected={detected}")
```

量測判讀（示意推論，需實機驗證）：若 0x20 顯示 `ratio=1/40` 但 0x21 的 `detected=0`，代表接收端沒鎖到 scrambled control code，優先查取樣比例 commit 時序與 scrambler detector，不要急著改來源端重試次數。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

系統廠 DVT 階段，一款 monitor 搭配某 GPU 平台 A（HDMI 2.1 來源端）跑 4K60、8-bit、TMDS 模式（非 FRL）。客訴描述：開機前幾秒正常，切到高頻寬畫面後偶發雪花、短暫黑屏，來回插拔又恢復。產線用不同來源端交叉測試，某 GPU 平台 B 沒事，某 GPU 平台 A 幾乎必現。

邏輯分析儀抓 DDC bus（SCL／SDA）看到幾個現象：

- 來源端對 I2C 7-bit 位址 0x54 寫 0x20 時，偶爾收到 NACK，重試後才成功。
- 0x20 的 `TMDS_Bit_Clock_Ratio`（bit 1）從 0 切到 1（1/10 → 1/40）後，接收端實際取樣比例沒跟上，CDR 短暫失鎖。
- 來源端讀 0x21 一直拿到 0，以為 scrambling 沒生效，反覆重寫 0x20 並降速重訓。
- 熱插拔後，來源端讀到的 0x20 仍是舊的 1/40 設定，但接收端硬體已經回到 1/10 狀態，兩邊錯位。

表面是「SCDC read/write error」，實際是 I2C slave 回應即時性、scrambling／ratio 原子更新、狀態回報、HPD reset 時序四件事疊在一起。只改重試次數不會好。

## 新人避坑指南

- 先確認 EDID HF-VSDB 的 `SCDC_Present = 1`；沒宣告就別讓來源端存取 0x54，這是規格前提。[^6]
- SCDC slave 放在中斷上下文即時回 ACK，不要放慢速主迴圈 polling；量 NACK 次數。
- 0x20 的 `Scrambling_Enable`（bit 0）與 `TMDS_Bit_Clock_Ratio`（bit 1）當一組原子更新，來源端送高速資料前完成 commit。
- 分界用 340 MHz TMDS clock：以上 scrambling + 1/40，以下 1/10；交叉驗證來源端實際送的 clock。[^2][^7]
- 0x21 bit 0 由 scrambler detector 加 CDR lock 共同決定；detector 沒鎖到就回 0，不要硬寫 1。
- HPD low ≥ 100 ms 或 +5V 消失時，把 0x20／0x21 重置為 0；中斷不能漏，polling 週期要小於 100 ms。[^1][^5]
- 熱插拔後用 `i2c-dev` 讀 0x54 的 0x20／0x21，確認沒有舊值殘留。
- 別用 `ddcutil` 查 SCDC（它走 0x37 DDC/CI）；用 `i2c-dev` 對 0x54。
- 量產測試加入「來源端切 1/10 ↔ 1/40」的壓力項，搭配邏輯分析儀抓 DDC bus NACK。
- 所有 scaler 內部暫存器／Macro 對照手上 NDA datasheet 替換，不要把示意值寫進 release code。

> 注意：HDMI 2.1b 規格全文需 HDMI Forum 會員／NDA。本文 SCDC 暫存器語意主要來自公開的 HDMI 2.0 規格與公開晶片廠文件，2.1b 對 SCDC 的增修細節（尤其 FRL 與 TMDS 切換的 SCDC 時序）待對照 NDA 原文，別把本文當成 2.1b 的完整依據。

## 思考題

來源端讀 0x21 一直拿到 0，就認定 scrambling 沒生效而降速重訓。請問：接收端要在什麼條件下才把 0x21 bit 0 設 1？如果取樣比例還沒 commit 就回 1，會造成什麼問題？

<details>
<summary>提示：回去看 Table 10-20 與根因二、三</summary>

0x21 bit 0 是接收端偵測到 scrambled control code sequences 才設 1 的唯讀狀態位，不是來源端寫進去的控制位。若取樣比例還沒 commit（還在 1/10 卻要收 1/40 的資料），scrambler detector 根本鎖不到 control code，這時硬回 1 是謊報；來源端照這個假狀態送高速資料，反而讓 CDR 失鎖。正確做法是讓 detector 與 CDR lock 共同決定狀態，比例對了才回 1。
</details>

## 常見問題

### SCDC 跟 DDC/CI 差在哪裡？

兩者都在 HDMI 的 DDC bus（同一對 SCL／SDA）上，但是不同 I2C slave：DDC/CI 在 0x37，SCDC 在 0x54，EDID 在 0x50。SCDC 是 HDMI 2.0 引進、讓來源端讀寫接收端狀態／控制的通道；DDC/CI 是 MCCS 控制顯示器亮度、輸入源的通道。拿 `ddcutil` 讀不到 SCDC，要自己用 `i2c-dev` 對 0x54。[^1][^6]

### 340 MHz 是什麼門檻？

它是 TMDS clock 的分界：超過 340 MHz 就開 scrambling 並用 1/40，否則 1/10。TI 公開教材與 Xilinx 驅動 `XV_HdmiTx_Scrambler()` 都用 `TMDSClock > 340000000` 判斷。[^2][^7] 要注意這是 character rate 門檻，不同 deep color／bpp 組合下 TMDS bit rate 與 clock 的換算要對照來源端實際 timing，本文未逐項試算（待查證）。

### 為什麼熱插拔後來源端讀到舊值？

規格要求 +5V 消失或 HPD low ≥ 100 ms 時，接收端把 0x20／0x21 重置為 0。[^1][^5] 如果韌體用 polling 且週期大於 100 ms，或中斷遺漏，重置就延遲；來源端熱插拔後讀到舊的 1/40，但硬體已回到 1/10，兩邊錯位。解法是中斷不能漏、polling 週期小於 100 ms，重置時同步把硬體取樣比例拉回 1/10。

### 0x50 到 0x57 的錯誤計數要怎麼讀？

這段是 CED／RS error counter，但公開資料不一致：UltraSemi 寫 0x50–0x57（待查證：前後敘述不一致），HDMI 2.0 規格 Table 10-15 列 0x50–0x53 為 Err_Det（待查證：前後敘述不一致）。精確位元配置與門檻待查證，要對照 HDMI 2.0／2.1 規格原文，別照單一來源填表。[^1][^6]

## 參考資料

- [^1]: HDMI Specification Version 2.0（HDMI Forum，2013-09-04；公開鏡像 PDF，文件標 Confidential，正式取得需透過 HDMI LA／Forum 並遵守 NDA），Table 10-15「Status and Control Data Channel Structure」、Section 10.4.1.4 Table 10-19「TMDS Configuration」、Section 10.4.1.5 Table 10-20「Scrambler Status」，PDF 內頁碼 p.119。https://felloff.net/doc/comp/spec/HDMISpecification2.0.pdf
- [^2]: TI Precision Labs — Understanding HDMI DDC Overview（Texas Instruments，2025-02-07，公開 PDF），slide 5（TMDS config 0x20）、slide 15–17（FLT_READY 前不可 start training、ratio 0=1.4b／1=2.0）。https://www.ti.com/content/dam/videos/external-videos/en-us/11/3816841626001/overview-ddc-bus-hdmi-systems.mp4/subassets/overview-ddc-bus-hdmi-systems-presentation.pdf
- [^3]: AMD HDMI 1.4/2.0 Transmitter Subsystem Product Guide (PG235) v3.2（2025-08-26，公開），Status and Control Data Channel (SCDC) 章節，`XV_HdmiTx_ShowSCDC()` 除錯 API。https://docs.amd.com/r/en-US/pg235-v-hdmi-tx-ss/Status-and-Control-Data-Channel-SCDC
- [^4]: AMD HDMI 1.4/2.0 Receiver Subsystem Product Guide (PG236) v3.2（2025-11-20，公開），Status and Control Data Channel (SCDC) 章節，接收端硬體直接處理 0x01／0x02／0x10／0x20／0x21／0x40。https://docs.amd.com/r/en-US/pg236-v-hdmi-rx-ss/Status-and-Control-Data-Channel-SCDC
- [^5]: Intel GTS HDMI Intel FPGA IP User Guide（ID 823533，2024-11-25，Public），章節 7.1.8「Status and Control Data Channel (SCDC) Interface」，外部需做 100 ms HPD delay。https://www.intel.com/content/www/us/en/docs/programmable/823533/24-3/status-and-control-data-channel-scdc.html
- [^6]: UltraSemi — HD DDC Slave Addresses and Protocol Flows（非官方技術整理，公開），SCDC 於 HDMI 2.0 引進、I2C 0x54（8-bit 0xA8／0xA9）、存取前提 SCDC_Present=1、register map 0x01–0x57。https://www.ultrasemi.com/en/blog/hd-ddc-slave-summary.html
- [^7]: Xilinx embeddedsw — xv_hdmitx.c（公開原始碼），`XV_HdmiTx_Scrambler()` 以 `TMDSClock > 340000000` 判斷開 scrambler，`XV_HdmiTx_ShowSCDC()` 對 0x54 寫 offset 後讀 0x01／0x20／0x21／0x40 並檢查 `XST_SUCCESS`。https://github.com/Xilinx/embeddedsw/blob/master/XilinxProcessorIPLib/drivers/v_hdmitx/src/xv_hdmitx.c
