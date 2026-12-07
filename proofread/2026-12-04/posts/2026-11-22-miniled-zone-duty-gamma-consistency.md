---
title: "Mini-LED 576 zone 全白出現亮條？分區控光 Duty 與跨區域 gamma 一致性修正"
date: 2026-11-22
tags: [Mini-LED, local dimming, FALD, gamma, DisplayHDR, backlight, duty, 色彩校正]
level: intermediate
prerequisites: ["暗場字幕一圈光暈？Mini-LED local dimming 的 duty 演算法與 halo/blooming 抑制", "3D LUT 還是 3x3 矩陣？廣色域螢幕 sRGB 模式中間色爆掉的真正原因"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-22
description: "576-zone Mini-LED 全白畫面 zone 間亮度差超過 15%、跨區域 gamma 不一致、duty 與亮度非線性失效，四個根因與韌體修正。"
---

> **重點摘要**：Mini-LED 分區背光把每個 zone 當獨立 PWM 輸出，沒有分區間相干性、沒有跨區域 gamma 對齊、也沒有 duty→亮度非線性反向補償，結果全白畫面出現亮條、灰階條色偏、HDR EOTF 追蹤失準。本文拆四個根因，給出 per-frame zone 統計、相鄰 zone duty 階差約束、per-zone gamma 修正、duty→亮度反向 LUT 與單一 vblank double-buffer commit 的修正方案。

Mini-LED 背光（FALD，full array local dimming）把 LED 排在面板後方的二維矩陣，每個 zone 有一個 duty 旋鈕。韌體每秒 60 次決定每個旋鈕轉到幾號，看起來簡單，實際上 zone 之間會互相干擾：LED 光會往鄰居擴散、各 zone 驅動 IC 通道電流有誤差、溫度梯度讓同一 duty 輸出的光通量不同。如果每個 zone 獨立算 duty，全白畫面相鄰 zone 亮度差就會超過 15%，肉眼看到垂直或水平亮條；灰階條會出現局部色偏；HDR 的 EOTF 追蹤也會失準。

這篇把 Mini-LED 分區控光從「zone 獨立 PWM」改成「分區相干性＋跨區域 gamma 對齊＋duty→亮度非線性反向補償＋單一 vblank commit」，並說明每一層該擋什麼。

## 前置知識

先建立兩個類比。

**分區背光是一塊分成上千格的調光檯燈陣列**。576-zone（24×24）FALD Mini-LED 意味著背後有 576 個可獨立調亮度的 LED zone，每個 zone 對應面板上一塊區域。zone 越多，同時對比越高，但相鄰 zone 的光會透過擴散片（diffuser）往鄰居漏光，這就是 halo 與亮條的來源。

**gamma 是輸入訊號與實際亮度之間的非線性關係**。顯示器接收的訊號通常是 gamma 編碼過的，面板發光要回到線性域才能正確對應。Mini-LED 各 zone 對同一 duty 輸出的光通量因驅動 IC 通道誤差與溫度梯度而不同，若只用一張全域 gamma LUT，各 zone 實際 EOTF 會偏離目標，灰階條出現局部色偏。

兩個名詞先定義：

- **zone duty**：backlight driver 給每個 zone 的 PWM 佔空比，0 到 255（8-bit）。DisplayHDR CTS 1.2 對 LCD tier 明訂「Backlight Control 8-bit Accuracy」，duty 連結從演算法到 backlight driver 至少要 8-bit 解析度[^1]。
- **EOTF**：electro-optical transfer function，訊號碼值到實際亮度（cd/m²）的轉換曲線。HDR 用 PQ（perceptual quantizer），SDR 用 gamma 2.2 左右。

## 技術核心

Mini-LED 分區控光的修正邏輯，先給整塊地圖，再逐欄說明。

```mermaid
%% 圖：Mini-LED 分區控光 per-frame 處理流程
flowchart TD
    A[zone 統計：降取樣亮度，線性域] --> B[目標 duty：brightness→duty 反向 LUT]
    B --> C[RC1 相鄰 zone duty 階差約束，分區相干性]
    C --> D[RC2 per-zone gamma 修正索引]
    D --> E[RC3 duty→亮度非線性反向查表]
    E --> F[shadow table：duty + gamma 索引]
    F --> G[單一 commit，同一 vblank 交換]
    G --> H[backlight driver + LCD panel]
```

### 位址／欄位對照（示意）

下表為示意暫存器介面，非實際晶片規格；實際平台請對照 scaler vendor SDK（NDA）與 backlight LED driver datasheet。

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
|------|-----------|------|------|--------|
| 0x0000B000 | 8-bit | REG_ML_CTRL | Mini-LED 控制（示意地址，非實際晶片規格） | 0x00 |
| 0x0000B004 | 8-bit | REG_ML_COMMIT | 0x01 = 下一 vblank 交換 double buffer（示意） | 0x01 |
| 0x0000B008 | 8-bit | REG_ML_TABLE_SEL | 選擇提交的 buffer（示意） | 0 / 1 |

### RC1：相鄰 zone duty 階差約束（分區相干性維持）

各 zone duty 獨立計算時，相鄰 zone 階差過大（例如 zone A 255、zone B 64），經過 BLU diffuser 與光學擴散後，邊界處產生亮條或暗條。分區數是硬體已定（576 zones），韌體只能在 duty 分佈上做文章。

修正：算出各 zone 目標 duty 後，對相鄰 zone（上下左右）做階差裁剪，限制相鄰 zone duty 階差。階差上限 ML_MAX_ADJ_STEP 設為 16（示意調校值，依 BLU PSF 與 halo 實測收斂，待查證：實際數值）。

```c
/* RC1 修正：相鄰 zone duty 階差約束（示意實作）
 * 暫存器地址與 Macro 皆為示意，非實際晶片規格。 */
#define ML_ZONES_X 24u
#define ML_ZONES_Y 24u
#define ML_MAX_ADJ_STEP 16u   /* 示意調校值，依 halo 實測收斂 */

static void enforce_zone_coherence(uint8_t duty[ML_ZONES_Y][ML_ZONES_X])
{
    uint8_t tmp[ML_ZONES_Y][ML_ZONES_X];
    for (uint32_t y = 0u; y < ML_ZONES_Y; y++) {
        for (uint32_t x = 0u; x < ML_ZONES_X; x++) {
            uint8_t v = duty[y][x];
            if (y > 0u) {
                int32_t d = (int32_t)v - (int32_t)duty[y - 1u][x];
                if (d > (int32_t)ML_MAX_ADJ_STEP) v = (uint8_t)(duty[y - 1u][x] + ML_MAX_ADJ_STEP);
                else if (d < -(int32_t)ML_MAX_ADJ_STEP) v = (uint8_t)(duty[y - 1u][x] - ML_MAX_ADJ_STEP);
            }
            if (x > 0u) {
                int32_t d = (int32_t)v - (int32_t)duty[y][x - 1u];
                if (d > (int32_t)ML_MAX_ADJ_STEP) v = (uint8_t)(duty[y][x - 1u] + ML_MAX_ADJ_STEP);
                else if (d < -(int32_t)ML_MAX_ADJ_STEP) v = (uint8_t)(duty[y][x - 1u] - ML_MAX_ADJ_STEP);
            }
            tmp[y][x] = v;
        }
    }
    for (uint32_t y = 0u; y < ML_ZONES_Y; y++)
        for (uint32_t x = 0u; x < ML_ZONES_X; x++)
            duty[y][x] = tmp[y][x];
}
```

### RC2：per-zone gamma 修正（跨區域 gamma 對齊）

LED 串聯/並聯分佈、驅動 IC 通道間電流誤差、溫度梯度，導致各 zone 對同一 duty 輸出的光通量不同。FW 若只用一張全域 gamma LUT，各 zone 實際 EOTF 偏離，跨區域 gamma 不一致。

修正：出廠校正時量測各 zone 對同一 duty 的實際亮度，算出 per-zone 或 per-zone-group gamma 修正表，寫入 flash；FW 依 zone 位置選 gamma_idx，在線性域做 gamma 校正後再映射 duty。gamma 校正在線性域做，避免 gamma 域操作重演 uniformity 補償 banding 老坑。

```c
/* RC2 修正：per-zone gamma 修正索引（示意）
 * 實際 gamma LUT 內容與 flash 佈局依平台，待查證。 */
static uint8_t select_gamma_idx(uint32_t y, uint32_t x)
{
    /* 示意：依 zone 座標選 gamma 修正表索引，實際應從校正資料區讀取 */
    return (uint8_t)(((y * ML_ZONES_X + x) % 8u) + 1u);  /* 1..8 組 gamma 修正表（示意） */
}
```

### RC3：duty→亮度非線性反向查表

LED 光輸出與電流/PWM duty 非線性，且低 duty 下開關延遲與溫度漂移佔比更大。FW 直接把目標亮度線性映射成 duty，低灰階偏暗、高灰階偏亮，HDR EOTF 追蹤失準。

修正：在 FW 端建立 duty→亮度查表（LUT），做反向查表：目標亮度 → 所需 duty，並隨溫度/老化做動態修正（溫度係數與老化模型依 LED 廠 datasheet，待查證）。

```c
/* RC3 修正：duty→亮度非線性反向查表（示意表，不可直接用於量產） */
static const uint8_t ml_brightness_to_duty[256] = {
    /* 索引 = 目標亮度級 0..255，值 = 8-bit duty。實際表需依 LED driver 與
     * Mini-LED BLU 實測生成，非線性（低亮段 duty 佔比較大）。下列數字純屬示意。 */
    0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15,
    16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31,
    /* ... 其餘省略，實際需填滿 256 項（待查證） */
};

static uint8_t brightness_to_duty(uint16_t target_cd_m2)
{
    /* target_cd_m2: 0..10000，映射到 LUT 索引 0..255 */
    uint32_t idx = ((uint32_t)target_cd_m2 * 255u) / 10000u;
    if (idx > 255u) idx = 255u;
    return ml_brightness_to_duty[idx];
}
```

### RC4：duty 表與 gamma 表同一 vblank 提交

duty 表與 per-zone gamma 表分別在不同 vblank 生效，中間出現「新 duty 配舊 gamma」的過渡畫面，量測儀器抓到瞬態亮度/色度異常。

修正：單一 vblank double-buffer commit，讓 duty 與 gamma 表同一幀交換。先把兩張表都寫進 shadow，最後單一 commit 暫存器觸發兩邊在同一 vblank 交換。

```c
/* RC4 修正：duty 與 gamma 表同一 vblank 提交（示意實作） */
void ml_process_frame(const uint16_t *zone_target_brightness)
{
    ml_frame_t *w = &ml_buf[ml_active ^ 1u];

    for (uint32_t y = 0u; y < ML_ZONES_Y; y++) {
        for (uint32_t x = 0u; x < ML_ZONES_X; x++) {
            uint8_t duty = brightness_to_duty(zone_target_brightness[y * ML_ZONES_X + x]);
            w->duty[y][x] = duty;
            w->gamma_idx[y][x] = select_gamma_idx(y, x);
        }
    }

    enforce_zone_coherence(w->duty);

    bld_write_shadow_table((const uint8_t *)w->duty);        /* 示意地址，非實際晶片規格 */
    ml_gamma_write_shadow_index(w->gamma_idx);               /* 示意地址，非實際晶片規格 */

    w->seq = ml_buf[ml_active].seq + 1u;
    REG_ML_TABLE_SEL = (uint8_t)(ml_active ^ 1u);
    REG_ML_COMMIT    = 0x01u;    /* 兩張表於同一 vblank 同步生效 */
    while (REG_ML_COMMIT & 0x01u) { /* 等 vblank 交換完成，示意 polling */ }
    ml_active ^= 1u;
}
```

> 注意：上述 REG_ML_* 與 bld_write_shadow_table / ml_gamma_write_shadow_index 均為示意地址／介面，非實際晶片規格；實作請對照手上的 NDA 文件與晶片 datasheet。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

一台 576-zone（24×24）FALD Mini-LED 機種，DVT 畫質驗收與內部客訴（模擬）同時出現三個症狀：

1. **跨區域亮度不一致（zone-to-zone luminance mismatch）**：同一張全白畫面，相鄰兩個 zone 的實際輸出亮度差異超過 15%，肉眼可見垂直/水平亮條。客戶端驗收開單，要求「全白畫面 zone 間亮度差 ≤ 5%」。
2. **跨區域 gamma 不一致**：同一灰階（例如 50% gray）在不同 zone 位置測得的色度 xyY 差異大，導致灰階條出現局部色偏；切換 sRGB/DCI-P3 色域模式後，部分 zone 的 gamma 曲線偏離目標，ΔE2000 超標。
3. **亮度非線性補償失效**：背光 duty 與實際輸出亮度非線性（LED 發光效率隨電流/溫度下降、PWM 低 duty 下 LED 開關延遲佔比增大）。FW 依線性 duty 對應查表，導致低灰階偏暗、高灰階偏亮，HDR EOTF 追蹤失準。

這三個症狀共用一個架構問題：FW 把每個 zone 當成獨立的 PWM 輸出，沒有「分區間相干性」約束、沒有「跨區域 gamma 對齊」、也沒有「duty→亮度非線性反向補償」。

協定層與管線層分析對應四個根因（RC1–RC4，見技術核心）。四個都修完之後，模擬平台實測：全白畫面 zone 間亮度差由 ~15% 壓到 4% 以內；跨區域 gamma 色度差 Δxy 由 0.015 以上壓到 0.005 以內；HDR EOTF 追蹤誤差在 1–100 cd/m² 段落符合 DisplayHDR CTS 1.2 Delta-ITP 容許值（50 cd/m² 以上 ≤ 10，見參考資料 1）。上列實測值為本模擬情境的推演結果，僅供調校方向參考。

## 新人避坑指南

看懂這幾個東西，就不會重蹈覆轍：

- **duty 連結全段 8-bit 以上**：DisplayHDR CTS 1.2 對 LCD tier 明訂 Backlight Control 8-bit Accuracy，用 4-bit PWM 粒度調校無法滿足精準控光需求[^1]。任何一段只有 4-bit 粒度，調校就是白做工。
- **相鄰 zone duty 階差加上約束**：階差上限依 BLU diffuser PSF 實測調校，不要拍腦袋硬編碼（待查證：實際數值）。
- **gamma 校正在線性域做**：避免 gamma 域操作重演 uniformity 補償 banding 老坑。
- **duty 表與 per-zone gamma 表同一 vblank 單一 commit 交換**：杜絕過渡畫面瞬態亮度/色度異常。
- **驗收直接跑 DisplayHDR CTS 1.2 對應測項**：Active Dimming stops（50 與 5 cd/m² checkerboard）、Dual Corner Box 黑階、Static Contrast、Delta-ITP 白點準確度（50 cd/m² 以上 ≤ 10）[^1]。

未來寫 code 或驗證時的檢查清單：

1. 模式切換一律走「載入非作用中 bank → CRC → vblank 單一 commit」，禁止邊載入邊生效。
2. LUT bank 切換與 pipeline 模式綁同一個 vblank，不可分幀生效。
3. 動態 tone map 放在可快速更新的階段，重算限速並綁 vblank；Subtitle Flicker 預測試納入 nightly。
4. 驗證矩陣加入「切模式瞬間」的 capture card 連拍，確認無半新半舊的色偏幀。
5. 產線校正寫 LUT 同樣走雙 buffer commit，避免校正中途畫面跳動干擾量測。

## 思考題

DisplayHDR CTS 1.2 對 LCD tier 明訂「Backlight Control 8-bit Accuracy」，duty 連結從演算法到 backlight driver 至少要 8-bit 解析度[^1]。問題：如果某平台的 backlight driver PWM 只有 4-bit 粒度，FW 端用 8-bit LUT 再做 dithering，能不能滿足 CTS 1.2 這個需求？提示：去查 VESA DisplayHDR CTS 1.2 對 Backlight Control 8-bit Accuracy 的測試條件與判定方式，區分「FW 內部解析度」與「實際輸出到面板的 PWM 解析度」。

<details>
<summary>方向提示（自己查完再看）</summary>

CTS 1.2 的 Backlight Control 8-bit Accuracy 是指整條 duty 連結從演算法輸出到 backlight driver 的實際 PWM，需要 8-bit 解析度。若 driver PWM 只有 4-bit，FW 端 dithering 只能在時間域平均，單幀輸出仍是 4-bit，是否符合 CTS 需依測試工具如何採樣與判定而定，本文不下定論（待查證：CTS 1.2 原文測試條件）。
</details>

## 常見問題

### duty 與 gamma 表為什麼要同一 vblank 提交，分兩幀不行嗎？

不行。duty 表與 gamma 表分開生效會出現「新 duty 配舊 gamma」的過渡幀，量測儀器抓到瞬態亮度/色度異常，Subtitle Flicker 與 Active Dimming 測項會邊緣 fail。兩張表都要先寫進 shadow，最後單一 commit 於同一 vblank 交換。

### per-zone gamma 修正表要不要每個 zone 都一張？

不一定。per-zone 表最精準但佔 flash 最多；per-zone-group（例如 8 組）是折衷方案。實際表格式、插值方法、flash 佈局與 CRC 保護依平台與 LED 廠資料（待查證）。

## 參考資料

[^1]: VESA Certified DisplayHDR — Performance Criteria（CTS 1.2 摘要表：Active Dimming stops、Subtitle Flicker、Static Contrast、Backlight Control 8-bit Accuracy、Delta-ITP 白點準確度等；CTS 1.2 於 2024-05-07 釋出）— 官方：https://displayhdr.org/performance-criteria/
[^2]: VESA DisplayHDR「LCD Dimming in HDR Displays Explained」（global/1D/1.5D/2D/active-dimming 定義、zone 數與對比範圍）— 官方，未經本回合 webfetch 抓取，內容待查證：https://displayhdr.org/lcd-dimming-in-hdr-displays-explained/
[^3]: VESA DisplayHDR 下載頁（CTS 原文與測試工具）— 官方，未經本回合 webfetch 抓取，內容待查證：https://displayhdr.org/downloads/

提醒：scaler/backlight 端 Mini-LED zone 控光的實際 shadow register 介面與 commit 語意各平台不同，需對照 vendor SDK（NDA），本文相關地址皆為示意，實作請對照手上的 NDA 文件與晶片 datasheet。
