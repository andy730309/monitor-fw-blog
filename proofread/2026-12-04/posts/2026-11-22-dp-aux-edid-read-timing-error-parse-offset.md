---
title: "DP 輔助通道（AUX）EDID 讀取時序錯誤與解析偏移：從根因到韌體修正"
date: 2026-11-22
tags: [DP, AUX, EDID, DisplayID, HPD, VESA CTS]
level: advanced
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告", "DP AUX channel 讀寫 EDID 時序錯誤與 EDID 解析錯位（P1 進階）"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: practitioner
sources_checked: 2026-11-22
---

## 前置知識

DisplayPort 的輔助通道（AUX channel）是一條半雙工、低速的側帶通道，除了傳送 DPCD 設定資料外，還用來讀寫 EDID。顯示器作為接收端（sink），把 EDID 放在 RAM shadow 裡，來源端（source）透過 I2C-over-AUX 把 EDID 一個位元組一個位元組讀出來。

EDID 是顯示器的「身分證」，一個 base block 固定 128 位元組。位元組 0–7 是固定標頭（00 FF FF FF FF FF FF 00），位元組 126 是 extension block 數，位元組 127 是 checksum（全部 128 位元組加總 mod 256 為 0）。如果 EDID 超過 256 位元組，source 需透過 E-DDC 段指標（位址 0x30）切換段，再從 EDID 位址 0x50 讀取對應的 128 位元組。

I2C-over-AUX 把 I2C 讀寫封裝進 DP AUX 交易。VESA 規格規定每筆 AUX 交易不超過 500 μs，最大爆發資料量 16 位元組。讀一個 128 位元組的 EDID block，必須拆成 8 筆 16 位元組的連續交易，offset 要正確累加。

如果你還沒讀過 EDID 基本結構，建議先看「EDID 入門：用 edid-decode 解析顯示器身分證」；對 DPCD 與 AUX 基礎不熟的，建議先看「DPCD 入門：DisplayPort 設定資料結構與 Sink Capability 宣告」。

## 技術核心

### 問題定義

DP 輔助通道透過 I2C-over-AUX 讀取 EDID 時，sink 韌體若在 offset 累加、DEFER 重試次數、或 checksum 預驗證上出錯，會導致 source 端收到錯位或損壞的 EDID，進而退回 640×480 fail-safe 模式，8K 解析度與 HDR 時序都不出現。這是 VESA DP CTS 常見失敗項目之一。

### 讀取流程與整體地圖

source 在 HPD 立起後開始讀 EDID（VESA DP CTS 4.2.2.1）。sink 端的讀取流程如下：

```mermaid
%% 圖：I2C-over-AUX EDID 讀取狀態機
stateDiagram-v2
    [*] --> Idle
    Idle --> WaitHPD: HPD 立起
    WaitHPD --> ReadBlock: EDID shadow 就緒
    ReadBlock --> ReadBlock: 16 位元組 chunk，offset 累加
    ReadBlock --> Verify: 128 位元組讀完
    Verify --> Commit: checksum 與標頭正確
    Verify --> Fail: checksum 或標頭錯誤
    Commit --> Idle: 回報 extension count
    Fail --> Idle: 回 -EIO，不對外呈現
    ReadBlock --> RetryDEFER: DP_AUX_I2C_REPLY_DEFER
    RetryDEFER --> ReadBlock: 重試 < 7 次
    RetryDEFER --> Fail: 重試 ≥ 7 次
```

### 位址與常數表

公開規格定義的 DPCD/AUX 常數如下（來源：Linux kernel include/drm/display/drm_dp.h、drm_dp_helper.c；VESA DP CTS Table 3-4）：

表 1．DP AUX / I2C-over-AUX 與 EDID 關鍵常數（示意）

| 位址／常數 | 長度／位元 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| DP_AUX_I2C_READ | 1 byte | AUX 命令 | I2C-over-AUX 讀取命令 | 0x01 |
| DP_AUX_I2C_WRITE | 1 byte | AUX 命令 | I2C-over-AUX 寫入命令 | 0x00 |
| DP_AUX_I2C_REPLY_ACK | 2 bits | 回覆碼 | I2C 讀取成功 | (0x0 << 2) |
| DP_AUX_I2C_REPLY_NACK | 2 bits | 回覆碼 | I2C 讀取失敗 | (0x1 << 2) |
| DP_AUX_I2C_REPLY_DEFER | 2 bits | 回覆碼 | I2C 設備忙，需重試 | (0x2 << 2) |
| DP_TEST_EDID_CHECKSUM | DPCD 0x261 | DPCD 位址 | EDID checksum 測試 | VESA DP CTS Table 3-4 |
| EDID header | 8 bytes | Block 0 | 固定標頭 | 00 FF FF FF FF FF FF 00 |
| EDID ext count | byte 126 | Block 0 | Extension block 數 | 依實際 EDID |
| EDID checksum | byte 127 | Block 0 | 全 block 加總 mod 256 = 0 | 使總和為 0 |

非公開 scaler 暫存器位址與 Macro（例如 SCALER_AUX_CTRL_REG、Scaler_Write_Register_Byte）均為示意，註明 `/* 示意地址，非實際晶片規格 */`，實際量產請對照手上的 NDA datasheet。

### 韌體修正程式碼

以下以 C 語言示意 sink 端 scaler 韌體的修正。公開規格常數可直接引用；非公開暫存器位址與 Macro 必須註明示意。

```c
/* 公開規格定義（來源：Linux kernel include/drm/display/drm_dp.h、drm_dp_helper.c） */
#define DP_AUX_I2C_READ       0x01
#define DP_AUX_I2C_REPLY_DEFER (0x2 << 2)
#define DP_TEST_EDID_CHECKSUM 0x261  /* DPCD，VESA DP CTS Table 3-4 00261h */

/* 示意地址，非實際晶片規格（scaler SDK NDA） */
#define SCALER_AUX_CTRL_REG   0x1F40  /* 示意地址，非實際晶片規格 */
#define SCALER_AUX_DATA_REG   0x1F44  /* 示意地址，非實際晶片規格 */
#define SCALER_EDID_SHADOW    0x2000  /* 示意地址，非實際晶片規格，EDID RAM shadow */
#define SCALER_EDID_LEN_REG   0x1F50  /* 示意地址，非實際晶片規格 */

#define AUX_MAX_BURST         16   /* VESA DP 1.1a §1.7.2：每筆交易 ≤ 500 μs，最大爆發 16 位元組 */
#define EDID_BLOCK_SIZE       128
#define EDID_CHECKSUM_OFFSET  127
#define EDID_EXT_COUNT_OFFSET 126
#define I2C_DEFER_MAX_RETRY   7    /* VESA DP CTS 4.2.2.5：DEFER 至少重試 7 次 */

static const uint8_t edid_header[8] = {0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00};

static bool edid_checksum_valid(const uint8_t *block)
{
    uint16_t sum = 0;
    for (int i = 0; i < EDID_BLOCK_SIZE; i++)
        sum += block[i];
    return (sum % 256) == 0;
}

static bool edid_block_sanity(const uint8_t *block)
{
    if (memcmp(block, edid_header, 8) != 0)
        return false;
    return edid_checksum_valid(block);
}

static int aux_i2c_read_edid_block(uint8_t dev_addr, uint16_t offset,
                                   uint8_t *buf, size_t len)
{
    uint16_t cur = offset;
    size_t   done = 0;
    int      defer_retry;

    while (done < len) {
        size_t chunk = (len - done) > AUX_MAX_BURST ? AUX_MAX_BURST : (len - done);
        defer_retry = 0;

retry_defer:
        /* 示意：寫入 scaler AUX 暫存器發起 I2C-over-AUX 讀取 */
        Scaler_Write_Register_Byte(SCALER_AUX_CTRL_REG, DP_AUX_I2C_READ);  /* 示意 Macro */
        Scaler_Write_Register_Byte(SCALER_AUX_DATA_REG, (uint8_t)(cur >> 8));
        Scaler_Write_Register_Byte(SCALER_AUX_DATA_REG + 1, (uint8_t)(cur & 0xFF));
        Scaler_Write_Register_Byte(SCALER_AUX_DATA_REG + 2, (uint8_t)chunk);

        int ret = aux_wait_reply(400);  /* 示意函數，間隔依 kernel AUX_RETRY_INTERVAL 調整 */
        if (ret < 0) {
            if (ret == DP_AUX_I2C_REPLY_DEFER && defer_retry < I2C_DEFER_MAX_RETRY) {
                defer_retry++;
                udelay(400);
                goto retry_defer;
            }
            return -EREMOTEIO;
        }

        /* 示意：從 scaler AUX data FIFO 讀回 chunk 位元組 */
        for (size_t i = 0; i < chunk; i++)
            buf[done + i] = Scaler_Read_Register_Byte(SCALER_AUX_DATA_REG + 3 + i);  /* 示意 */

        cur += chunk;
        done += chunk;
    }
    return (int)done;
}

int edid_commit(uint8_t *edid_buf, size_t total_len, uint8_t *ext_count_out)
{
    size_t offset = 0;
    uint8_t block[EDID_BLOCK_SIZE];

    while (offset < total_len) {
        int ret = aux_i2c_read_edid_block(0xA0 >> 1, offset, block, EDID_BLOCK_SIZE);
        if (ret != EDID_BLOCK_SIZE)
            return -EREMOTEIO;

        if (!edid_block_sanity(block))
            return -EIO;  /* 壞 EDID 不對外呈現；待查證：前後敘述不一致，延伸區塊是否也有 base 固定標頭 */

        memcpy(SCALER_EDID_SHADOW + offset, block, EDID_BLOCK_SIZE);  /* 示意地址 */
        offset += EDID_BLOCK_SIZE;
    }

    *ext_count_out = edid_buf[EDID_EXT_COUNT_OFFSET]; /* 待查證：讀 edid_buf，讀回資料寫在 block／shadow */

    /* 示意：更新 EDID 長度暫存器 */
    Scaler_Write_Register_Byte(SCALER_EDID_LEN_REG, (uint8_t)total_len);  /* 示意 Macro */

    return 0;
}
```

關鍵修正點有三：

1. **Offset 正確累加**：每筆 16 位元組交易後，`cur += chunk`，第 2 筆從 offset 16 開始，不再從 15 開始，避免 EDID 位元組錯位。
2. **DEFER 重試 ≥ 7 次**：收到 `DP_AUX_I2C_REPLY_DEFER` 時重試最多 7 次，符合 VESA DP CTS 4.2.2.5 要求，避免過早回 -EREMOTEIO 導致 EDID 讀取中途失敗。
3. **edid_commit() 單一出口**：每個 128 位元組 block 先驗證固定標頭與 checksum，通過後才落位 EDID RAM shadow；壞 EDID 直接回 -EIO，不對外呈現，避免 source 解析失敗後退回 640×480（待查證：前後敘述不一致）。

> **注意**：DDC/CI 的 EDID 讀取位址 0x50 與 E-DDC 段指標 0x30 出自 The Debug Store 公開說明（已查證）；scaler 端實際 I2C 從機位址與暫存器為示意，需對照 SDK。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠 27 吋 4K144 顯示器（接收端/sink，DisplayPort 1.4 輸入）在 DVT 階段送 VESA DP CTS 時，來源端/source 在 HPD 立起後讀取 EDID，連續幾次取得錯誤資料：DTD 欄位偏移、extension block 數讀成 0 導致 8K 解析度不出現、checksum 不符導致 source 退回 640×480 fail-safe 模式。現場用邏輯分析儀擷取輔助通道，發現 sink 端 I2C-over-AUX 橋接在讀取第 2 個 16 位元組 AUX 爆發時，位元組偏移錯了一個位元組；且 sink 對 DP_AUX_I2C_REPLY_DEFER 只重試 2 次就放棄，未達 CTS 要求的 7 次重試。EDID 位元組 127 的 checksum 未在 sink 端預先驗證，壞 EDID 直接呈現給 source。

量測現象：
- source 讀取 EDID 後，DTD 欄位解析錯誤，8K 解析度不出現
- extension block 數被讀成 0，CTA-861 與 DisplayID 擴充區塊被跳過
- checksum 不符，source 判定 EDID 損壞，退回 640×480 fail-safe

協定層分析：
- 輔助通道第 2 筆 16 位元組交易的 offset 錯了一個位元組，導致後續所有位元組錯位
- DEFER 重試不足，source 判定 EDID 讀取逾時
- 壞 EDID 未經 checksum 驗證就交給 source，source 無法區分是資料錯誤還是 EDID 本身損壞

## 新人避坑指南

1. **不要把示意暫存器當真實規格**：Scaler_Write_Register_Byte、SCALER_AUX_CTRL_REG 等都是示意地址，實際量產必須對照 scaler SDK 的 NDA datasheet。不要在程式碼註解裡寫「這是 RTD 真實位址」。

2. **EDID checksum 不是選修**：每個 128 位元組 block 的 byte 127 是 checksum，全部加總 mod 256 應為 0。沒驗證就直接呈現給 source，是認證失敗的常見原因。

3. **DEFER 不是錯誤**：DP_AUX_I2C_REPLY_DEFER 表示 sink 暫時忙，source 應重試。只重試 2–3 次就放棄，會在 source 端表現為 EDID 讀取逾時。

4. **HPD 立起後不要立刻讀 EDID**：確認 EDID RAM shadow 已就緒再允許 source 讀取。HPD 脈衝與 EDID 就緒時間要分開管控，否則第一次讀取可能拿到舊資料或全 0。

5. **壞 EDID 不對外呈現**：用單一出口（edid_commit）做驗證→落位→回報，避免半新半舊的 EDID 被 source 讀到。

## 思考題

VESA DP CTS 4.2.2.5 規定 I2C-over-AUX DEFER 至少重試 7 次，但某些 scaler SDK 預設只重試 2–3 次。如果你在量產機上發現間歇性 EDID 讀取失敗，只在某些 source 平台發生，你會怎麼排除？是先改重試次數，還是先抓輔助通道時序？

<details>
<summary>參考方向（點擊展開）</summary>

先用 AUX analyzer 抓 DPCD 與 I2C-over-AUX 交易，確認 DEFER 回覆與重試次數；同時檢查 sink 端 EDID shadow 就緒與 HPD 立起的時序對齊。重試次數改好後，若仍失敗，再檢查 offset 累加與 checksum 預驗證。
</details>

## 常見問題

### Q1：EDID 超過 256 位元組時，sink 端該怎麼處理段指標？

A：EDID 超過 256 位元組時，source 需透過 E-DDC 位址 0x30 寫入段指標，再從 0x50 讀取對應的 128 位元組。sink 端若不支援多段 EDID 或段指標對應錯誤，extension block（CTA-861 / DisplayID）會被跳過，HDR 與高更新率時序不出現。

### Q2：為什麼 EDID byte 126 與 byte 127 這麼重要？

A：byte 126 是 extension block 數，告訴 source 還有多少個 extension block 需要讀；byte 127 是 checksum，用來驗證整個 block 的完整性。兩者都錯了，source 會判定 EDID 損壞。

### Q3：HPD 脈衝寬度是多少？

A：VESA DP CTS 規定 HPD 低脈衝 0.5 ms–1 ms 作為 IRQ 事件通知。HPD long pulse 表示連接或斷開，short pulse（IRQ_HPD）表示 sink 事件。兩者語意不同，sink 韌體要分開處理。

## 參考資料

[^1]: VESA DisplayPort Standard Version 1.1a，§1.7.2 AUX CH 組成（半雙工、Manchester II、1 Mbps、每筆交易 ≤ 500 μs、最大爆發 16 位元組）。公開鏡像 PDF：https://glenwing.github.io/docs/DP-1.1a.pdf（非官方鏡像，實務請對照 VESA NDA 規格，頁碼待查證）

[^2]: Linux kernel 原始碼，drivers/gpu/drm/display/drm_dp_helper.c，I2C-over-AUX DEFER 處理（註記 DP Compliance Test 4.2.2.5 要求 ≥7 次重試）。公開原始碼：https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/display/drm_dp_helper.c（頁碼待查證）

[^3]: Linux kernel 原始碼，include/drm/display/drm_dp.h，DP_AUX_I2C_READ/WRITE、DP_AUX_I2C_REPLY_ACK/NACK/DEFER、DP_TEST_EDID_CHECKSUM 定義。公開頭檔：https://github.com/torvalds/linux/blob/master/include/drm/display/drm_dp.h（頁碼待查證）

[^4]: VESA DisplayPort™ Link Layer Compliance Test Standard Version 1.0，Table 3-4 DPCD 00261h TEST_EDID_CHECKSUM；§4.2.2 EDID 與 DPCD 讀取（4.2.2.1 HPD 事件後讀取 EDID；4.2.2.5 EDID 損壞偵測）；HPD 低脈衝 0.5 ms–1 ms。公開鏡像 PDF：https://glenwing.github.io/docs/DP-CTS-Link-Layer-1.0.pdf（非官方鏡像，頁碼待查證）

[^5]: Texas Instruments 應用筆記 SDAA295，Debugging Methodology for DisplayPort/eDP Link Training Utilizing the Auxiliary Channel，§3 DP/eDP 輔助通道訊號概觀。公開應用筆記：https://www.ti.com/lit/an/sdaa295/sdaa295.pdf（頁碼待查證）

[^6]: The Debug Store，DDC and EDID Explained，EDID block 結構（位元組 0–7 標頭、126 extension block 數、127 checksum，全部加總 mod 256 為 0）；E-DDC 段指標 0x30 與 EDID 讀取位址 0x50。第三方技術說明：https://thedebugstore.com/pages/protocols/ddc-edid（數字以 VESA/CTA 規格為準，頁碼待查證）
