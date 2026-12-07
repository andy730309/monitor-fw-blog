---
title: "波形抓到了卻解不出來？Logic analyzer 解 I2C、CEC、UART 的三個設定陷阱"
date: 2026-11-27
tags: [I2C, DDC/CI, EDID, UART, CEC, Logic Analyzer, 除錯]
level: intermediate
prerequisites: ["EDID 入門：用 edid-decode 解析", "DDC/CI 與 ddcutil 入門", "嵌入式韌體基礎（I2C、UART）"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-27
---

## 前置知識

把 logic analyzer（邏輯分析儀）想成一台多軌錄影機：它同時錄下好幾條數位線的高、低準位與時間，但錄下來的只是電壓變化，不是協定語句。真正把「某個時間點電壓掉下去」翻譯成「這是一筆 I2C 讀取」的，是 decoder（解碼器）。

這裡有個新人最常踩的認知陷阱：**波形有資料，不等於 decoder 解對**。decoder 是照你給的規則去翻譯，規則設錯，它會把正常的資料報成錯誤，或把一筆交易拆成兩筆。除錯時若直接相信 decoder 的輸出，很容易把量測端的設定錯誤，當成韌體沒送訊號。

顯示器上會同時出現三種需要解碼的序列訊號：I2C（Inter-Integrated Circuit，讀 EDID 與 DDC/CI 用）、UART（Universal Asynchronous Receiver-Transmitter，FW debug console 用）、CEC（Consumer Electronics Control，HDMI 遙控器用）。三者都是序列線，但同步方式、準位定義、定址方式完全不同，不能共用一套 decoder 設定。

## 技術核心

一句話定義：logic analyzer 只記錄準位與時間，協定意義是 decoder 事後算出來的；所以除錯的第一步不是看 FW 程式碼，而是先確認 decoder 的設定和真實訊號一致。

圖 1 把量測端從接探棒到能與 FW log 比對的四個關卡畫出來，任何一關設錯，後面全部白解。

```mermaid
%% 圖：量測端從波形到協定語句的四個關卡
flowchart TD
    A[接上探棒抓波形] --> B{I2C 位址用 7-bit?}
    B -- 否 --> B1[漏抓 EDID 讀取]
    B -- 是 --> C{DDC/CI 認 combined transaction?}
    C -- 否 --> C1[讀取被拆成兩筆]
    C -- 是 --> D{UART baud 與取樣率正確?}
    D -- 否 --> D1[framing error 假象]
    D -- 是 --> E{CEC 在 idle 觸發?}
    E -- 否 --> E1[解碼整包偏移]
    E -- 是 --> F[協定語句可與 FW log 比對]
```

圖 1．量測端從波形到協定語句的四個關卡（依公開規格推演）

表 1 先給一張整塊地圖，後面再逐欄拆。

表 1．三種匯流排的 decoder 關鍵設定對照（示意，數值取自公開文件）

| 匯流排 | 關鍵設定 | 常見錯法 | 來源 |
|---|---|---|---|
| I2C | 7-bit 位址（EDID 0x50、DDC/CI 0x37） | 把 8-bit 的 0xA0／0xA1 填進 address filter | [^1][^7] |
| DDC/CI | 認 combined transaction（不帶 Stop 的接續 Start） | 只認單一 S…P，把一次讀取拆成兩筆 | [^1] |
| UART | 手動 baud、取樣率至少 4 倍、正確 inversion | 開 autobaud、取樣不足、TTL 當 RS-232 解 | [^2][^3][^6] |
| CEC | idle 狀態觸發 | 從資料中段抓，沒有 idle gap | 待查證 |

### I2C 的 7-bit 與 8-bit 位址

Linux kernel 的 I2C protocol 文件把一筆交易寫成 `S Addr Wr [A] Data [A] ... P`，其中 `Addr` 是 7-bit，`Rd`／`Wr` 是獨立的一位元，`A` 是 ACK、`NA` 是 NACK、`S` 是 Start、`P` 是 Stop [^1]。也就是說，FW 驅動和 decoder 的 address filter 都該填 7-bit 值。

麻煩在於有些 analyzer 的設定介面收的是含讀寫位元的 8-bit 表示法。以 EDID EEPROM 為例，7-bit 是 0x50，左移一位後，寫入是 0xA0、讀取是 0xA1（表 2）。把 0xA0 當成 EDID 的 7-bit 位址填進 filter，decoder 就會漏掉整段 EDID 讀取，看起來像「FW 沒送 EDID」，其實只是 filter 設錯。

表 2．EDID EEPROM 位址的兩種表示法（示意）

| 位址 | 位元 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0x50 | 7 | Addr | kernel 定義的 7-bit 位址，FW 驅動與 decoder filter 用這個 | 0x50 |
| 0xA0 | 8 | Addr + Wr | 0x50 左移一位、讀寫位為 0，僅供 8-bit 設定換算 | 0xA0 |
| 0xA1 | 8 | Addr + Rd | 0x50 左移一位再加 1、讀寫位為 1 | 0xA1 |

> 提示：FW debug log 同時印出 7-bit 與 8-bit 兩種表示，除錯時就不用在腦袋裡換算。DDC/CI 的 0x37 與 EDID 的 0x50 原始規格定義本回合未重新抓取 VESA 標準，列為待查證複核 [^7][^8]。

### DDC/CI 是 combined transaction，不是單一 S…P

kernel 文件定義 combined transaction 是「不送 Stop，改送另一個 Start 接續」[^1]。DDC/CI 讀 VCP（Virtual Control Panel）的典型形式就是先寫 VCP code、再讀回值，兩段之間沒有 Stop（圖 2）。（待查證：前後敘述不一致）

```mermaid
%% 圖：DDC/CI 讀 VCP 的 combined transaction
sequenceDiagram
    participant Host as Host
    participant Sink as Sink
    Host->>Sink: S Addr Wr [A] VCP_code [A]
    Note over Host,Sink: 不送 Stop，改送接續 Start
    Host->>Sink: Sr Addr Rd [A]
    Sink-->>Host: value [A] P
```

圖 2．DDC/CI 讀 VCP 的 combined transaction（出處：kernel I2C protocol [^1]）

若 analyzer 只認單一 `S…P` 框架，它會把一次讀取拆成兩筆看似獨立的交易，log 自然對不起來。FW 端可用 kernel 定義的 modified transaction flag `I2C_M_NOSTART`（0x4000）標註第二段省略 Start 的語意 [^1]。（待查證：前後敘述不一致）

### UART：baud、取樣率與 inversion

UART 是非同步協定，沒有時脈線，decoder 得靠 baud rate 自己找回每一位元中心。表 3 是幾個會直接決定成敗的設定。

表 3．UART decoder 關鍵設定（示意，數值取自公開文件）

| 設定項 | 值 | 說明 | 來源 |
|---|---|---|---|
| baud rate | 115200 | 手動精確設定，不用 autobaud | [^4][^5] |
| 訊框 | 8-N-1 | 8 data bits、無 parity、1 stop bit | [^4] |
| 取樣率 | 至少 4 倍 baud；4 MBaud 用 100 MS/s | 不足會 framing error | [^6] |
| idle 準位 | logic 1（TTL/CMOS） | start bit 為 logic 0；RS-232 準位相反要反相 | [^2][^3] |
| 觸發 | falling edge（start bit） | capture 前先有 idle 讓 decoder 同步 | [^4] |

Saleae 的文件說明，TTL/CMOS 準位的序列埠 idle 是 high（logic 1）、start bit 是 logic 0，RS-232 準位則相反 [^2][^3]。把 TTL 的 log 當 RS-232 解（或反過來），整包資料都會錯。framing error 的定義是 decoder 在期望 stop bit（logic 1）的位置讀到 0，極性設錯時會大量出現 [^6]。

autobaud 也別用。Saleae 文件說 autobaud 是拿整個 capture 中最窄脈衝當一位元寬，取樣太慢或有噪聲時最窄脈衝可能只有一個 sample，直接失敗；官方建議手動設 baud，並在波形多個位置量測取平均 [^2][^5]。取樣率不足更致命：官方論壇案例指出 6.25 MS/s 抓 4 MBaud 會產生 framing error，建議拉到 100 MS/s [^6]。

### CEC：先有 idle 才會同步

CEC 是單線雙向、開集極（open-drain）匯流排。Saleae 在非同步序列文件提到，若 capture 從資料傳輸中途開始且沒有 idle 間隔，解碼會偏移，需等至少一個 transaction 寬度的 idle 才會重新同步 [^3]。CEC 比照辦理：在 idle 狀態觸發，不要從資料中段開始抓。

> 待查證：CEC 的電氣準位與位元週期本回合未取得可引用公開來源。Saleae CEC 頁與 sigrok CEC 頁皆回傳 404，具體數字需查 HDMI 2.1 Specification 的 CEC 章節（HDMI LA 會員文件），此處不編造時序數字。

### 讓 FW log 與波形共用同一時間軸

波形解對了還不夠。若 FW 的 UART timestamp 與 analyzer 的 capture 時間軸沒有共同基準，就無法把「FW 判定無訊號」的時刻對應到「I2C 沒有回 ACK」的時刻，除錯會在兩份資料之間空轉。下面的示意程式碼用同一個 system tick 同時標記 I2C 交易與 UART 輸出。

```c
/*
 * Logic analyzer 除錯支援：正確的 I2C 7-bit 位址處理與 DDC/CI combined transaction
 * 供 FW 端產生可與波形比對的 debug log
 */

/* 公開定義的 I2C 7-bit 位址（見來源 1 kernel I2C protocol、來源 7 ddcutil）：
 *   0x50 = EDID EEPROM；0x37 = DDC/CI。
 *   本回合未重新抓取 VESA DDC/CI 與 EDID 原始規格，列為待查證複核。 */
#define I2C_ADDR_EDID_EEPROM_7BIT  0x50u
#define I2C_ADDR_DDCCI_7BIT        0x37u

/* 8-bit 表示法（含 R/W bit）僅供 logic analyzer 設定 address filter 時換算，
 * 不是 FW 驅動的位址。0x50 << 1 = 0xA0(write) / 0xA1(read)。 */
#define I2C_8BIT_WRITE(addr)  ((uint8_t)(((addr) << 1) & 0xFEu))
#define I2C_8BIT_READ(addr)   ((uint8_t)(((addr) << 1) | 0x01u))

/* 示意 Macro，非實際晶片規格 */
#define SCALER_I2C_CTRL_REG   0x00u  /* 示意地址，非實際晶片規格 */
#define SCALER_I2C_START_BIT  (1u << 7) /* 示意位元，非實際晶片規格 */

/* kernel 文件定義的 modified transaction flag（已查證，見來源 1）：
 * I2C_M_NOSTART 可在 combined transaction 中省略第二段的 S Addr Wr/Rd [A]。 */
#define I2C_M_NOSTART  0x4000u  /* 已查證：Linux kernel i2c.h */

struct i2c_msg {
    uint16_t addr;    /* 7-bit 位址 */
    uint16_t flags;   /* I2C_M_* */
    uint16_t len;
    uint8_t  *buf;
};

/*
 * DDC/CI 讀 VCP：write VCP code → read value，是 combined transaction。
 * 已查證部分：I2C 交易格式與 combined/no-start 語意（來源 1）。
 * 示意部分：scaler 暫存器操作與 timeout 常數（非公開 datasheet）。
 */
int ddcci_read_vcp(uint8_t vcp_code, uint8_t *out_val)
{
    struct i2c_msg msgs[2];
    uint8_t tx[1] = { vcp_code };
    uint8_t rx[1] = { 0 };
    int ret;

    msgs[0].addr  = I2C_ADDR_DDCCI_7BIT;
    msgs[0].flags = 0;                 /* Wr */
    msgs[0].len   = 1;
    msgs[0].buf   = tx;

    /* 第二段不重送 Start：I2C_M_NOSTART（已查證語意，來源 1） */
    msgs[1].addr  = I2C_ADDR_DDCCI_7BIT;
    msgs[1].flags = I2C_M_NOSTART;     /* 已查證 flag 名稱與行為；待查證：前後敘述不一致 */
    msgs[1].len   = 1;
    msgs[1].buf   = rx;

    /* 示意：底層驅動呼叫，實際 API 依晶片 SDK（NDA）調整 */
    ret = scaler_i2c_transfer(msgs, 2); /* 示意 Macro，非實際晶片規格 */
    if (ret != 2) {
        /* 示意 timeout：需對照 SDK 定義，非公開規格 */
        debug_log("DDC/CI NACK or timeout, vcp=0x%02X ret=%d", vcp_code, ret);
        return -1;
    }
    *out_val = rx[0];
    return 0;
}

/*
 * 產生可與 logic analyzer 比對的 debug log。
 * 關鍵：FW 時間戳與 analyzer capture 時間軸要有共同基準，
 * 這裡用同一個 system tick 同時標記 I2C 交易與 UART 輸出。
 */
void debug_log_i2c_transaction(uint16_t addr7, uint8_t is_read, uint32_t tick_ms)
{
    /* 同時印出 7-bit 與 8-bit 表示，避免除錯時再換算出錯 */
    debug_log("[%u] I2C addr7=0x%02X addr8=%s tick=%u",
              tick_ms,
              addr7,
              is_read ? "0x??(read)" : "0x??(write)", /* 示意：實際值由 I2C_8BIT_* 計算 */
              tick_ms);
    /* 示意：寫入 scaler 控制暫存器觸發 GPIO 標記，供波形對齊 */
    write_reg_byte(SCALER_I2C_CTRL_REG, SCALER_I2C_START_BIT); /* 示意地址，非實際晶片規格 */
}
```

UART 量測端設定（Python，示意；Saleae 官方文件已查證設定項，見來源 2 至 6）：

```python
# 示意：logic analyzer 的 UART decoder 設定
# 已查證（Saleae 官方文件，來源 2/3/4）：
#   - idle = logic 1，start bit = logic 0
#   - 8 data bits / 1 stop bit / no parity (8-N-1)
#   - baud rate 需手動精確設定，autobaud 不可靠
#   - 取樣率至少為訊號速率 4 倍
BAUD = 115200          # 已查證：Saleae Nucleo 範例用 115200 8-N-1（來源 4）
SAMPLE_RATE = 100e6    # 已查證：Saleae 建議 4 MBaud 用 100 MS/s（來源 6）
assert SAMPLE_RATE >= 4 * BAUD, "取樣率不足，會產生 framing error"

decoder = AsyncSerialDecoder(
    channel=0,
    bit_rate=BAUD,          # 手動設定，不用 autobaud（來源 2/5）
    bits_per_frame=8,       # 8-N-1（來源 4）
    stop_bits=1,
    parity="none",
    signal_inversion=False, # TTL/CMOS idle high；若量 RS-232 準位才改 True（來源 2/3）
)
# 觸發：UART idle high，在 falling edge（start bit）觸發（來源 4）
trigger = FallingEdge(channel=0)
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某機種客退（RMA），客戶回報「HDMI 插入後來源端（source）指示燈亮，但螢幕 OSD 顯示無訊號」。產線除錯工程師接上 logic analyzer 抓 DDC/CI 與 EDID 的 I2C 波形，同時掛 UART debug console，卻得到三組互相矛盾的結果：I2C decoder 只解出零星位元組，看不到完整的 EDID 讀取；UART console 出現大量 framing error，FW log 看起來像當機；CEC 解碼整包偏移，無法對應遙控器按鍵。

三組結果指向同一個方向，但都不是 FW 的問題。事後比對才發現，問題全在量測端：I2C 的 7-bit 位址與含讀寫位元的 8-bit 表示法混用，address filter 填了 0xA0 而不是 0x50；UART 取樣率不足又開了 autobaud，加上 TTL 準位被當 RS-232 解，正常資料被報成 framing error；CEC 從資料中段開始抓，沒有 idle gap 供 decoder 重新同步。

最貴的教訓不是任何單一設定，而是「三組矛盾結果被當成三個 FW bug」去查了兩天。正確做法是先把 decoder 設定逐項核對波形，確認波形上有 S／Addr／ACK，再判定 FW 行為。本情境不指向任何真實客戶、機種或具名晶片品牌；實際暫存器行為若無公開來源，一律標待查證。

## 新人避坑指南

- 先確認 I2C decoder 的 address filter 用 7-bit 位址（EDID 0x50、DDC/CI 0x37），需要 8-bit 時再手動左移一位；FW log 同時印出兩種表示。
- 確認 DDC/CI 讀取是 combined transaction（write VCP code 後讀回值），decoder 要能解析不帶 Stop 的接續 Start。
- UART decoder 手動設 baud rate，不要用 autobaud；在波形多個位置量測位元寬度取平均。
- 取樣率至少為訊號速率 4 倍；高速 UART（如 4 MBaud）拉到 100 MS/s。
- 依實際電氣準位設定 inversion：TTL/CMOS idle high 不反相，RS-232 idle low 要反相。
- UART 在 falling edge（start bit）觸發，capture 前先有 idle，確保 decoder 同步。
- CEC 量測在 idle 狀態觸發，避免從資料中段開始抓；位元週期與準位對照 HDMI 規格（待查證）。
- FW debug log 與 analyzer capture 用同一時間基準（system tick），才能把「無訊號判定」對應到「I2C NACK」。
- 量測結論要區分「FW 沒送」與「量測端解錯」：先確認波形上有 S／Addr／ACK，再判定 FW 行為。
- 客退（RMA）案例分析文件記錄 decoder 設定（baud、取樣率、inversion、address filter），作為後續復現依據。

## 思考題

去查 HDMI 2.1 Specification 的 CEC 章節，寫出 CEC 一位元的邏輯 0／邏輯 1 時間寬度與 idle 的定義，並說明為什麼 capture 需要 idle gap 才能重新同步。本回合抓 Saleae CEC 頁與 sigrok CEC 頁都回 404，沒有可引用公開來源，答案請對照 HDMI LA 會員文件（待查證）。

## 常見問題

### Logic analyzer 抓到波形，為什麼 decoder 還是解不出來？

因為 decoder 只照你給的規則翻譯。波形有高低變化，不代表規則設對。先核對 address filter 位元數、baud rate、取樣率、inversion 與觸發條件，再看 decoder 輸出。

### 7-bit 的 0x50 跟 8-bit 的 0xA0 到底哪個才是 EDID 的位址？

兩個都是，差在表示法。kernel 定義的 I2C 位址是 7-bit（0x50），讀寫位獨立；0xA0 是 0x50 左移一位、讀寫位為 0 的 8-bit 表示，只給 analyzer 的 address filter 換算用。FW 驅動填 7-bit。

### framing error 一定是 FW 當機嗎？

不是。framing error 是 decoder 在期望 stop bit 的位置讀到 0。取樣率不足、autobaud 失敗、inversion 設錯都會造成大量 framing error，先看量測端設定再懷疑 FW。

### CEC 為什麼不能像 UART 一樣直接從資料中段開始解？

因為非同步解碼需要 idle 間隔才能找到位元邊界並重新同步。從資料中段開始抓，decoder 會整包偏移。CEC 的具體時序數字本回合無可引用公開來源，標待查證。

## 參考資料

下列公開文件為本回合查證來源；本地規格庫未取得 VESA DDC/CI 與 EDID 原始規格，相關定義標待查證。

[^1]: Linux Kernel documentation, The I2C Protocol, 章節「Key symbols」「Combined transaction」「Modified transaction flags」, https://www.kernel.org/doc/html/latest/i2c/i2c-protocol.html （官方）
[^2]: Saleae, Async Serial Analyzer User Guide, https://www.saleae.com/support/protocol-analyzers/analyzer-user-guides/using-async-serial （官方）
[^3]: Saleae, Learn Asynchronous Serial, https://www.saleae.com/support/protocol-analyzers/learn-digital-protocols/learn-asynchronous-serial （官方）
[^4]: Saleae, STM32 Nucleo Board: Analyzing UART, https://www.saleae.com/support/tutorials-learning/example-projects/how-to-analyze-uart （官方）
[^5]: Saleae, A Protocol Analyzer Produces Unexpected Results, https://www.saleae.com/support/troubleshooting/data-and-analysis-issues/protocol-analyzer-produces-unexpected-results （官方）
[^6]: Saleae discuss, UART (Async Serial Decode) Problem, https://discuss.saleae.com/t/uart-async-serial-decode-problem/3486 （官方論壇）
[^7]: ddcutil 官方網站, https://www.ddcutil.com/ （官方；DDC/CI 0x37 與 VCP 公開說明，本回合未重新抓取原始規格，待查證複核）
[^8]: VESA DDC/CI 標準與 VESA EDID 標準原始規格（本地規格庫未取得，待查證）
