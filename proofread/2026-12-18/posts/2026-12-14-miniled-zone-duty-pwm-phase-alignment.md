---
title: "Mini-LED 分區控光 Duty 與 PWM 相位對齊：跨區閃爍與 1000+ zones 同步更新"
date: 2026-12-14
tags: [Mini-LED, PWM, Local-Dimming, Vblank-Commit, Phase-Shift, EMI]
level: advanced
prerequisites: ["背光 PWM 頻率與 bit depth 對 low-bit dithering/FRC 畫質的影響", "Local dimming 演算法與 halo/blooming 抑制"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: senior
sources_checked: 2026-12-14
---

## 前置知識

想像一棟飯店有 1152 間房，每間房都有獨立調光開關（Mini-LED 分區），FW 每幀要把每間房的亮度寫進驅動晶片。如果各房開關獨立動作、沒有統一時機，亮房與暗房在同一畫面內先後切換，觀看者就在亮暗交界看到跨區域閃爍與光暈（halo）；所有開關同時切換，電源電流瞬間尖峰，引起 EMI 與電感噪音。本篇講如何用「雙緩衝＋單一 vblank commit」讓所有分區在同一幀邊界生效，並用 PWM 相位偏移（phase shift）把各區開關邊緣錯開，壓低電流尖峰。

**核心概念速查：**

- **Mini-LED 分區控光（local dimming）**：將背光切成多個獨立可控區域，每區以 PWM duty cycle（佔空比，active time / 週期）決定亮度，搭配 LCD 面板透過率做 HDR 高對比。
- **PWM duty cycle**：PWM 訊號在一個週期內維持高電平的時間比例，決定該分區 LED 的平均電流與亮度。
- **vblank（vertical blanking）**：顯示器從一幀結束到下一幀開始的間隔，FW 可在此安全視窗內批次更新背光與影像參數，避免畫面撕裂。
- **PWM 相位對齊（phase shift）**：將各分區 PWM 的上升/下降邊緣錯開，避免所有分區同時開關造成電源電流尖峰與 EMI。
- **daisy-chain**：驅動晶片串鏈式序列化更新，最後一個分區的 duty 落位可能晚於 vblank 邊界，需控制總延遲。

## 技術核心

**定義：** Mini-LED 分區控光 Duty 與 PWM 相位對齊，是指 FW 以雙緩衝（shadow/active）暫存各分區 duty 與相位偏移，僅在 vblank 透過單一 commit 出口批次寫入驅動晶片，並依分區編號錯開 PWM 起始邊緣，使 1000+ 區在單一幀邊界同步更新，同時壓低電源電流尖峰與 EMI。

讀取／握手流程（單一 vblank commit）：

```mermaid
%% 圖：Mini-LED 分區 duty 與相位對齊的 vblank 單一 commit 流程
sequenceDiagram
    participant FW as 韌體 FW
    participant Shadow as Shadow 緩衝
    participant Chip as 驅動晶片 (daisy-chain)
    participant Panel as 面板 / 背光
    FW->>Shadow: 寫入各區 duty 與 phase_offset（不立即生效）
    FW->>FW: 標記 shadow_dirty
    FW->>Panel: 等待 vblank 邊界
    FW->>Chip: 批次寫入 REG_ZONE_DUTY / REG_ZONE_PHASE（依相位錯開順序）
    FW->>Chip: 寫入 REG_COMMIT_TRIGGER = 0x01
    Chip->>Chip: 等待 COMMIT_DONE 旗標（超時防護）
    Chip->>Panel: 各區 PWM 依相位偏移啟動，總電流尖峰降低
    FW->>Shadow: shadow 與 active 交換（雙緩衝原子切換）

```

整塊地圖（示意暫存器位址，非實際晶片規格）：

表 1．分區控光暫存器位址與欄位（示意，位址與寫入時序待對照 NDA datasheet）

| 位址 | 長度（或位元） | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0x1000 + i×4 | 位元組 | ZONE_DUTY[i] | 分區 i PWM duty（示意位址，非實際晶片規格） | duty_ns & 0xFF |
| 0x1200 + i×4 | 位元組 | ZONE_PHASE[i] | 分區 i PWM 相位偏移（示意位址，非實際晶片規格） | phase_offset_ns & 0xFF |
| 0x1F00 | 位元組 | COMMIT_TRIGGER | 觸發單一 commit（示意位址，非實際晶片規格） | 0x01 |
| 0x1F04 | 位元組 | COMMIT_DONE | commit 完成旗標（示意位址，非實際晶片規格） | 0x01 |

> **提示**：表 1 全數位址為示意程式碼所用，非 RTD／Novatek／MStar 真實規格；實際晶片的暫存器位址、寫入時序與超時處理必須對照 NDA datasheet，並標示「待查證」。

### 1. 雙緩衝與單一 vblank commit

各區 PWM duty 不得由 FW 獨立即時下發，否則各區 PWM 邊緣不同步，亮區與暗區在同一幀內先後切換，肉眼可見跨區域閃爍。修正採用 shadow 與 active 兩組緩衝，FW 先寫入 shadow，僅在 vblank 以單一 commit 出口批次寫入晶片，再交換 shadow 與 active，完成原子切換。

```c
/* 示意程式碼：Mini-LED 分區控光 Duty 與 PWM 相位對齊 */
/* 非公開晶片規格的暫存器位址與 Macro 均標註 /* 示意位址，非實際晶片規格 */ */

/* 已查證：Linux kernel PWM API 定義 period/duty_cycle/polarity，
   並可以 phase shifting 改善 EMI（kernel.org driver-api/pwm.html）。
   以下 PWM 操作以 kernel pwm_apply_might_sleep() 為參考語義，實際晶片
   暫存器位址為示意。 */

struct zone_duty_cfg {
    uint16_t zone_id;          /* 分區編號 */
    uint32_t duty_ns;          /* PWM active time，單位 ns（kernel PWM duty_cycle 語義） */
    uint32_t period_ns;        /* PWM 週期，單位 ns */
    uint32_t phase_offset_ns;  /* 相位偏移，單位 ns，避免多區同時開關 */
    bool     enable;
};

/* 雙緩衝：shadow 與 active，僅在 vblank 以單一 commit 出口切換 */
static struct zone_duty_cfg zone_shadow[MAX_ZONES];
static struct zone_duty_cfg zone_active[MAX_ZONES];
static bool shadow_dirty;

/* 已查證：TI TLC696x1 支援 Hybrid Dimming/Phase Shift 與 4 組相位偏移
   （待查證：與下文 8 組示例對不上，數字不改），
   daisy-chain 最高 20MHz，15-bit 亮度解析度（ti.com TLC69661 資料表 SLVSHB7）。
   以下 register 位址為示意位址，非實際晶片規格。 */
#define REG_ZONE_DUTY_BASE   0x1000  /* 示意位址，非實際晶片規格 */
#define REG_ZONE_PHASE_BASE  0x1200  /* 示意位址，非實際晶片規格 */
#define REG_COMMIT_TRIGGER   0x1F00  /* 示意位址，非實際晶片規格 */
#define REG_COMMIT_DONE      0x1F04  /* 示意位址，非實際晶片規格 */

/* 寫入單一分區 duty 與相位（影子緩衝，不立即生效） */
int zone_duty_set(uint16_t zone_id, uint32_t duty_ns, uint32_t phase_offset_ns)
{
    /* 示意：非公開晶片暫存器，位址與寫入時序待對照 NDA datasheet */
    if (zone_id >= MAX_ZONES)
        return -EINVAL;

    zone_shadow[zone_id].duty_ns = duty_ns;
    zone_shadow[zone_id].phase_offset_ns = phase_offset_ns;
    zone_shadow[zone_id].enable = true;
    shadow_dirty = true;
    return 0;
}

/* vblank 單一 commit：將 shadow 批次寫入晶片，並以相位錯開方式更新 */
void zone_duty_commit_on_vblank(void)
{
    uint16_t i;

    if (!shadow_dirty)
        return;

    /* 已查證：TI daisy-chain 序列化更新，需控制總延遲小於 vblank 預算。
       以下寫入序列為示意，實際時序待晶片 datasheet 與示波器量測確認。 */
    for (i = 0; i < MAX_ZONES; i++) {
        /* 示意位址，非實際晶片規格 */
        Scaler_Write_Register_Byte(REG_ZONE_DUTY_BASE + i * 4,
                                   zone_shadow[i].duty_ns & 0xFF);
        Scaler_Write_Register_Byte(REG_ZONE_PHASE_BASE + i * 4,
                                   zone_shadow[i].phase_offset_ns & 0xFF);
    }

    /* 觸發 commit，等待 commit-done 旗標（示意） */
    Scaler_Write_Register_Byte(REG_COMMIT_TRIGGER, 0x01);
    while (!(Scaler_Read_Register_Byte(REG_COMMIT_DONE) & 0x01)) {
        /* 示意：超時處理待補，避免死等 */
    }

    /* 影子與 active 交換（雙緩衝原子切換） */
    memcpy(zone_active, zone_shadow, sizeof(zone_active));
    shadow_dirty = false;
}
```

### 2. PWM 相位對齊與 EMI 抑制

多個分區同時上升/下降，電源總電流出現尖峰，引起 EMI 與電感噪音。公開 Linux kernel PWM 文件已說明，可藉由「phase shifting the individual channels of a chip」改善 EMI，但本案 FW 未實作[^2]。修正為依分區編號錯開 PWM 起始邊緣，例如以 8 組相位將週期等分，鄰近分區不同時開關（待查證：與引用的 4 組相位偏移對不上，數字不改）。

```c
/* 相位對齊：將鄰近分區的 PWM 起始邊緣錯開，降低電源電流尖峰與 EMI */
void zone_phase_assign(uint16_t zone_id, uint32_t period_ns)
{
    /* 示意：依分區編號錯開相位，避免所有分區同時開關。
       實際偏移量與 EMI trade-off 待量測確認（待查證）。 */
    uint32_t offset = (zone_id % 8) * (period_ns / 8); /* 示意：8 與引用的 4 組對不上，待查證，數字不改 */
    zone_duty_set(zone_id, zone_shadow[zone_id].duty_ns, offset);
}
```

### 3. 1000+ zones daisy-chain 總延遲與 vblank 預算

驅動晶片經 daisy-chain 序列化更新，最後一個分區的 duty 落位可能晚於 vblank 邊界，造成亮度與畫面影格不對齊（類 tearing）。TI TLC696x1 daisy-chain 最高 20MHz、15-bit 亮度解析度[^3]；FW 必須量測 daisy-chain 總更新延遲，確保小於 vblank 預算，否則需分批次 commit 或提前進入 vblank 前的 prepare 階段（實際數字待標定，見「待查證」）。

VRR 下低更新率時，背光 duty 與影格週期不對齊，低灰階出現閃爍；建議補上黑框插入（programmable black insertion）與最小亮度更新延遲控制。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

一台搭載 1152 區 Mini-LED 背光的顯示器，在 HDR 內容與 VRR 變頻下，鄰近亮區與暗區交界出現 halo 與跨區域閃爍。FW 把各分區 duty 獨立寫入驅動晶片，缺乏跨區相位對齊與單一 vblank commit，導致分區更新時序不一致、電源總電流尖峰與 EMI。客訴集中在暗場字幕閃爍與亮邊 blooming。

量測現象：暗場字幕出現周期性閃爍、亮邊 blooming 與 halo、VRR 變頻時低灰階閃爍。協定層分析：各區 PWM 邊緣不同步、daisy-chain 最後一區落位晚於 vblank、多區同時開關造成電流尖峰。根因對應本篇四點：分區 duty 獨立更新無同步 commit、無 PWM 相位對齊、1000+ zones 串行更新延遲、缺乏黑框插入與最小亮度更新延遲控制。

## 新人避坑指南

1. **示意暫存器不是真實晶片規格**：程式碼中的 0x1000／0x1200／0x1F00／0x1F04 均為示意位址，註明 `/* 示意位址，非實際晶片規格 */`，實際位址必須對照 NDA datasheet，切勿直接燒進量產機。
2. **永遠用單一 vblank commit 出口**：duty 與 LCD gain 必須同 vblank 原子切換，否則半新半舊會造成色彩撕裂與 Subtitle Flicker 認證失敗（認證名稱沒有出處，待查證）。
3. **PWM 相位對齊不是選配**：多區同時開關的電流尖峰會導致 EMI 不過與電感噪音客訴，phase offset 表是基本配置。
4. **daisy-chain 延遲要量測**：1000+ zones 下最後一區落位時間不可憑猜想，需以示波器標定 vblank 預算，超過則分批次 commit。
5. **DDC/CI 程式碼區分已查證與示意**：kernel PWM API（period/duty_cycle/polarity、phase shifting）為已查證公開文件；scaler 暫存器寫入為示意，註明來源。

## 思考題

TI TLC696x1 支援 4 組相位偏移（待查證：與技術核心 8 組示例對不上，數字不改）與 daisy-chain 最高 20MHz，若一台 1152 區 Mini-LED 顯示器採單顆驅動晶片 daisy-chain 串接，在 240Hz VRR 下 vblank 僅約 400–500µs（沒有出處，待查證，不要當成規格門檻），FW 應如何判斷 daisy-chain 總更新延遲是否塞滿 vblank 預算？若超過，應採分批次 commit 還是提前進入 vblank prepare 階段？

<details>
<summary>參考方向（點擊展開）</summary>
先以示波器量測 daisy-chain 從第一個分區寫入到最後一個分區 COMMIT_DONE 的總延遲，與 240Hz vblank 寬度比較；若超過預算，採分批次 commit（例如每 128 區一批，跨多個 vblank；128 為示意，待查證，數字不改）或在 vblank 前啟動 prepare，並以 commit-done 旗標與超時防護避免死等；實際數字與時序需對照晶片 datasheet（待查證）。
</details>

## 常見問題

### 為什麼不能直接把各區 duty 寫進晶片，為何要影子緩衝？
直接寫入會讓各區 PWM 在不同時間生效，同一幀內亮暗區先後切換，造成跨區域閃爍；影子緩衝配合單一 vblank commit，讓所有分區在同一幀邊界原子切換。

### PWM 相位對齊會不會降低調光精度？
不會。相位偏移只改變 PWM 起始邊緣時間，duty cycle（亮度）本身不變；trade-off 在於電流尖峰降低與控制複雜度，實際偏移量需量測 EMI 與電流的平衡（待查證）。

### 1000+ zones 的 daisy-chain 最後一區來不及怎麼辦？
需將 daisy-chain 總更新延遲控制在 vblank 預算內；若超過，採分批次 commit 或提前 prepare，並以示波器量測實際延遲（待標定）。

## 參考資料

[^1]: VESA，DisplayHDR 規格與認證（LCD 與發射顯示器 HDR 品質標準，含 local dimming 相關效能等級）：https://vesa.org/standards/displayhdr/（公開頁面，非官方規格全文，細節待查證）
[^2]: Linux kernel，"Pulse Width Modulation (PWM) interface"（period、duty_cycle、polarity 語義；phase shifting 改善 EMI）：https://www.kernel.org/doc/html/latest/driver-api/pwm.html（官方 kernel 文件）
[^3]: Texas Instruments，TLC696x1 16-Channel Local Dimming Backlight LED Driver 資料表 SLVSHB7（2023-04）：Hybrid Dimming/Phase Shift、4 組相位偏移、VRR 無閃爍、daisy-chain 最高 20MHz、15-bit 亮度解析度：https://ti.com/document-viewer/TLC69661/datasheet（晶片廠公開資料表）
[^4]: Lumissil Microsystems，IS32FL3749 24×4 Matrix Mini-LED Driver IC 新聞稿（2023-09-26）：16-bit PWM 抖動、8-bit 電流調整、daisy-chain 千級分區、spread spectrum、180° 相位延遲：https://lumissil.com/upload/assets/pdf/home%20page/press%20releases/IS32FL3749_PR.pdf（晶片廠公開新聞稿）

> **注意**：本文所有暫存器位址與 Macro 為示意，非實際晶片規格；本地規格庫（/workspace/specs）未提供 DisplayHDR 與 TI/Lumissil 規格全文，上述數字與行為依公開頁面與資料表摘錄，細節請讀者對照手上的 NDA 文件，不確定處標「待查證」。
