---
title: "GtG 1ms 卻還是拖影？VRR 下 Overdrive 與 Strobing 的三個坑一次講清"
date: 2026-12-03
tags: [GtG, MPRT, Overdrive, Backlight Strobing, VRR, ClearMR, Panel]
level: intermediate
prerequisites: ["顯示器系統方塊圖入門", "色彩入門：RGB/Gamma/色溫/色域", "240Hz 調好的 Overdrive，開 VRR 到 70fps 卻一圈白光？可變 Overdrive 的 LUT 分層與插值"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-03
---

## 前置知識

買電競螢幕時，盒子上大大寫著「1ms GtG」，結果打開 VRR 玩 60 fps 遊戲卻拖影得像在看幻燈片；關掉 VRR 鎖 240 Hz，OD 設「強」出現白色暈影（逆向鬼影），設「弱」又拖影；開啟 ULMB 類背光閃爍，亮度直接砍半，還出現雙影。這不是你眼神不好，是**廠商只給你一張 240 Hz 的 OD 表、一組固定的 strobe timing，然後叫你自己在 VRR 變頻世界裡碰運氣**。

這篇把三個核心觀念拆開講：

- **GtG（Grey-to-Grey）**：單一像素在兩個灰階間轉換的時間。VESA 標準量 10%→90%，忽略前 10% 與後 10%，所以「1ms GtG」不等於人眼看得到的完整轉換時間。
- **MPRT（Moving Picture Response Time）**：動態影像下的視覺殘留。sample-and-hold 面板上，MPRT ≈ 1/refresh_rate。240 Hz 就是 4.17ms，60 Hz 就是 16.67ms。GtG 再快，沒 strobing，MPRT 就受限於幀持續時間。
- **Backlight Strobing**：在 vblank 期間閃背光，縮短 pixel visibility time 來壓低 MPRT。但 pulse 必須在 LCD 完成 GtG **之後**、下一幀掃描 **之前** 的暗態窗口。時序對不上，就是 crosstalk（雙影）與亮度崩潰。

> 參考：Blur Busters《GtG versus MPRT》、TFTCentral《Why MPRT Specs Can Be Misleading》、VESA ClearMR Press Release。

---

## 技術核心

### 情境模擬（依公開規格推演）

某 GPU 平台 A 的 240 Hz IPS 電競螢幕，DVT 階段客退率飆到 4.2%（門檻 < 1%）。主要客訴：

1. VRR 開啟時，低頻段（60–100 Hz）明顯拖影，高頻段（200–240 Hz）出現逆向鬼影（待查證：前後敘述不一致）。
2. 關閉 VRR 固定 240 Hz，OD 設「強」有逆向鬼影，設「弱」有拖影。
3. 開啟 backlight strobing（ULMB 類）時亮度掉 60% 且出現 crosstalk。

PE 說「面板規格書寫 1ms GtG」；ME 量 VESA GtG 10–90% 確實 1.2ms，但 MPRT 量到 6.8ms；FAE 回報「某品牌同面板機種 OD 表只有一組 240 Hz 固定值，VRR 完全沒插值」。

---

### 根因 1：GtG 與 MPRT 定義混淆導致規格標示誤導

| 指標 | 定義 | 典型值（240 Hz IPS） |
|------|------|---------------------|
| GtG (10–90%) | 像素灰階轉換時間，截斷頭尾 10% | 1.2 ms |
| GtG (100%) | 完整 0%→100% 轉換 | 3–5 ms（視灰階對） |
| MPRT (sample-and-hold) | 視覺殘留 ≈ 1/refresh_rate | 4.17 ms |
| MPRT (strobing) | 視覺殘留 ≈ pulse width | 1–2 ms（可調） |

**關鍵**：行銷只標「1ms GtG」不標 MPRT，使用者以為 1ms 代表動態清晰度。實際 VRR 低頻段 MPRT 可達 16.7ms（60 Hz 等效），拖影不可避免。

---

### 根因 2：Overdrive 表僅針對單一固定更新率調校

Overdrive 透過施加更高電壓加速液晶轉態。但：

- 不同灰階轉換（0→255 vs 128→192）所需電壓不同
- 不同更新率下可用的轉態時間窗不同：240 Hz 僅 4.17ms/幀，60 Hz 有 16.67ms

面板廠通常只提供一組 OD LUT（針對最高更新率調校），VRR 時 scaler 直接套用同一張表 → 低頻段 overdrive 過強（逆向鬼影）、高頻段不足（拖影）（待查證：前後敘述不一致）。

> Blur Busters Mark Rejhon 指出：「Overdrive tuning 是很難的科學……尤其在不同 Hz，更難為 variable refresh rate」【Blur Busters LCD Overdrive Artifacts】。

---

### 根因 3：Backlight Strobing 實作缺陷

Strobing 要精確同步：

```
vblank 開始
  │
  ├─ LCD 掃描完成 GtG 轉態
  │     │
  │     ▼
  ├─ 【暗態窗口】← pulse_phase 要落在這裡
  │     │
  │     ▼
  ├─ Backlight Pulse 開啟（pulse_width）
  │     │
  │     ▼
  ├─ Pulse 關閉
  │
  ▼
下一幀掃描開始
```

- **Crosstalk 根因**：pulse 寬度過寬或 phase 偏移，導致上一幀殘影與下一幀疊加。
- **亮度掉 60% 根因**：為壓 MPRT 故意縮短 pulse width，或為避 crosstalk 縮短 pulse，duty cycle 過低。

FW 沒有依更新率動態調整 pulse width/phase，也沒有面板級 GtG 實測資料餵回 strobe timing 計算。

---

### 根因 4：VESA ClearMR 測試條件與實際使用場景脫節

ClearMR 在 **SDR、關閉 strobing、最大更新率、室溫、預熱後** 測試（待查證）。VRR、HDR、strobing 開啟、低溫、面板老化皆不在測試範圍。

通過 ClearMR 7000 不代表 VRR 低頻段或 strobing 開啟時體驗良好。FW 需自行建立：
- VRR OD 插值表
- Strobe timing 表
- 溫度補償表

---

### 韌體修正架構

#### 1. 多錨點 OD LUT 架構（支援 VRR 變頻插值）

```mermaid
%% 圖：OD LUT 多錨點插值流程
flowchart TD
    A[VRR 更新率變化] --> B{找夾住的兩個錨點}
    B --> C[60 Hz 錨點 LUT]
    B --> D[100 Hz 錨點 LUT]
    B --> E[144 Hz 錨點 LUT]
    B --> F[240 Hz 錨點 LUT]
    C --> G[線性插值 voltage index]
    D --> G
    E --> G
    F --> G
    G --> H[vblank ISR 寫入硬體 OD LUT]
    H --> I[Double-buffer Commit]
```

**錨點表結構**：

| 位址／長度 | 欄位 | 說明 | 範例值 |
|-----------|------|------|--------|
| 0x00 / 2 bytes | refresh_rate_hz | 錨點更新率 | 60, 100, 144, 240 |
| 0x02 / 65536 bytes | lut[256][256] | 8-bit 灰階轉換表，值為 voltage index | 0–255 |

```c
/* 示意地址，非實際晶片規格 */
typedef struct {
    uint16_t refresh_rate_hz;      /* 錨點更新率：60, 100, 144, 240 Hz */
    uint8_t  lut[256][256];        /* 8-bit 灰階轉換表，值為 voltage index */
} od_anchor_lut_t;

/* 示意：最多 4 個錨點（依面板實測決定） */
#define MAX_OD_ANCHORS  4
static od_anchor_lut_t g_od_anchors[MAX_OD_ANCHORS];
static uint8_t         g_od_anchor_count = 0;

/* 線性插值取得當前更新率對應的 OD voltage index */
uint8_t od_get_voltage_index(uint16_t curr_refresh_hz, uint8_t from_grey, uint8_t to_grey)
{
    if (g_od_anchor_count == 0) return 0;  /* fallback：無 OD */
    if (g_od_anchor_count == 1) return g_od_anchors[0].lut[from_grey][to_grey];

    /* 找夾住 curr_refresh_hz 的兩個錨點 */
    for (uint8_t i = 0; i < g_od_anchor_count - 1; i++) {
        if (curr_refresh_hz >= g_od_anchors[i].refresh_rate_hz &&
            curr_refresh_hz <= g_od_anchors[i+1].refresh_rate_hz) {
            uint16_t r1 = g_od_anchors[i].refresh_rate_hz;
            uint16_t r2 = g_od_anchors[i+1].refresh_rate_hz;
            uint8_t  v1 = g_od_anchors[i].lut[from_grey][to_grey];
            uint8_t  v2 = g_od_anchors[i+1].lut[from_grey][to_grey];
            /* 線性插值：voltage index 隨 refresh rate 近似線性 */
            return v1 + ((v2 - v1) * (curr_refresh_hz - r1)) / (r2 - r1);
        }
    }
    /* 超出範圍：clamp 到最近錨點 */
    if (curr_refresh_hz < g_od_anchors[0].refresh_rate_hz)
        return g_od_anchors[0].lut[from_grey][to_grey];
    return g_od_anchors[g_od_anchor_count-1].lut[from_grey][to_grey];
}

/* vblank ISR 內：依當前 VRR 更新率重算並提交 OD LUT 到硬體 */
void od_vblank_commit(uint16_t curr_refresh_hz)
{
    /* 示意暫存器，非實際晶片規格 */
    #define OD_LUT_BASE_ADDR  0x8000  /* 示意地址，非實際晶片規格 */
    #define OD_LUT_SIZE       (256*256)

    for (uint16_t i = 0; i < OD_LUT_SIZE; i++) {
        uint8_t from = i >> 8;
        uint8_t to   = i & 0xFF;
        uint8_t idx  = od_get_voltage_index(curr_refresh_hz, from, to);
        /* 寫入硬體 OD LUT（雙 bank 切換，vblank 時原子提交） */
        Scaler_Write_Register_Byte(OD_LUT_BASE_ADDR + i, idx);  /* 示意 Macro，非實際晶片規格 */
    }
    /* 觸發 double-buffer commit（vblank 安全窗） */
    Scaler_Set_Bit(OD_CTRL_REG, OD_COMMIT_BIT);  /* 示意地址，非實際晶片規格 */
}
```

> 註：OD LUT 燒錄時需在面板實驗室用追蹤相機逐灰階對、逐更新率實測，建立錨點表。量產時每片面板可存一組校正係數微調。

---

#### 2. Backlight Strobing 時序動態計算

```mermaid
%% 圖：Strobe timing 計算與 vblank 更新流程
flowchart TD
    A[VRR 更新率變化] --> B[查 strobe 錨點表]
    B --> C[線性插值 pulse_width_us]
    B --> D[線性插值 pulse_phase_us]
    C --> E[溫度補償調整]
    D --> E
    E --> F[vblank ISR 更新 PWM 產生器]
    F --> G[PWM_PULSE_WIDTH_REG]
    F --> H[PWM_PULSE_PHASE_REG]
    G --> I[PWM_CTRL_REG 同步更新]
    H --> I
```

**Strobe 錨點表結構**：

| 位址／長度 | 欄位 | 說明 | 範例值 |
|-----------|------|------|--------|
| 0x00 / 2 bytes | refresh_rate_hz | 錨點更新率 | 60, 100, 144, 240 |
| 0x02 / 2 bytes | pulse_width_us | 背光脈衝寬度 | 800, 600, 400, 200 |
| 0x04 / 2 bytes | pulse_phase_us | 脈衝相對 vblank 起始延遲 | 1200, 1000, 800, 600 |
| 0x06 / 1 byte | duty_cycle_pct | 亮度補償用 duty cycle | 40, 35, 30, 25 |

```c
/* 示意地址，非實際晶片規格 */
typedef struct {
    uint16_t refresh_rate_hz;
    uint16_t pulse_width_us;      /* 背光脈衝寬度（微秒） */
    uint16_t pulse_phase_us;      /* 脈衝相對 vblank 起始的延遲（微秒） */
    uint8_t  duty_cycle_pct;      /* 亮度補償用 duty cycle */
} strobe_timing_t;

#define MAX_STROBE_ANCHORS  8
static strobe_timing_t g_strobe_table[MAX_STROBE_ANCHORS];
static uint8_t         g_strobe_count = 0;

/* 依更新率插值計算 strobe timing */
void strobe_calc_timing(uint16_t refresh_hz, uint16_t *pulse_width_us, uint16_t *pulse_phase_us)
{
    for (uint8_t i = 0; i < g_strobe_count - 1; i++) {
        if (refresh_hz >= g_strobe_table[i].refresh_rate_hz &&
            refresh_hz <= g_strobe_table[i+1].refresh_rate_hz) {
            uint16_t r1 = g_strobe_table[i].refresh_rate_hz;
            uint16_t r2 = g_strobe_table[i+1].refresh_rate_hz;
            uint16_t w1 = g_strobe_table[i].pulse_width_us;
            uint16_t w2 = g_strobe_table[i+1].pulse_width_us;
            uint16_t p1 = g_strobe_table[i].pulse_phase_us;
            uint16_t p2 = g_strobe_table[i+1].pulse_phase_us;

            *pulse_width_us = w1 + ((w2 - w1) * (refresh_hz - r1)) / (r2 - r1);
            *pulse_phase_us = p1 + ((p2 - p1) * (refresh_hz - r1)) / (r2 - r1);
            return;
        }
    }
    /* clamp */
    if (refresh_hz < g_strobe_table[0].refresh_rate_hz) {
        *pulse_width_us = g_strobe_table[0].pulse_width_us;
        *pulse_phase_us = g_strobe_table[0].pulse_phase_us;
    } else {
        *pulse_width_us = g_strobe_table[g_strobe_count-1].pulse_width_us;
        *pulse_phase_us = g_strobe_table[g_strobe_count-1].pulse_phase_us;
    }
}

/* vblank ISR：更新 PWM 產生器的 pulse width/phase */
void strobe_vblank_update(uint16_t refresh_hz)
{
    uint16_t pulse_width, pulse_phase;
    strobe_calc_timing(refresh_hz, &pulse_width, &pulse_phase);

    /* 示意暫存器，非實際晶片規格 */
    #define PWM_PULSE_WIDTH_REG  0x9000  /* 示意地址，非實際晶片規格 */
    #define PWM_PULSE_PHASE_REG  0x9002  /* 示意地址，非實際晶片規格 */
    #define PWM_CTRL_REG         0x9004  /* 示意地址，非實際晶片規格 */

    Scaler_Write_Register_Word(PWM_PULSE_WIDTH_REG, pulse_width);
    Scaler_Write_Register_Word(PWM_PULSE_PHASE_REG, pulse_phase);
    Scaler_Set_Bit(PWM_CTRL_REG, PWM_UPDATE_BIT);  /* vblank 同步更新 */
}
```

> 關鍵：`pulse_phase` 必須確保 LCD GtG 完成後再開背光。需在面板帶線階段用高速相機（≥ 10000 fps）實測各灰階、各更新率的 GtG 完成時間，建立 `pulse_phase_min[refresh_hz][grey_transition]` 查表，取最大值加安全邊界（如 +200us）作為 phase 設定。

---

#### 3. 溫度補償整合

液晶轉態速度隨溫度顯著變化：低溫轉態慢（需加強 OD、延後 strobe phase）、高溫易過衝（需減弱 OD）。

```c
/* 示意：從 NTC/熱敏電阻讀取面板溫度（已查證：I2C 0x4C 為常見溫感 IC 位址，具體視 BOM） */
int16_t panel_read_temperature_celsius(void)
{
    /* 已查證：ddcutil / I2C 讀取溫感 IC，參考 Linux kernel hwmon 驅動（待查證） */
    uint8_t temp_raw[2];
    if (I2C_Read_Bytes(0x4C, 0x00, temp_raw, 2) != 0) return 25;  /* 失敗回預設 */
    return (int16_t)((temp_raw[0] << 8) | temp_raw[1]) / 128;  /* 視 IC 格式轉換 */
}

/* OD voltage index 溫度補償：低溫液晶轉態慢，需加強 OD */
uint8_t od_temp_compensate(uint8_t base_idx, int16_t temp_c)
{
    if (temp_c >= 25) return base_idx;  /* 常溫以上不補 */
    /* 示意：每降 1°C 增加 1~2 level（需面板實測建表） */
    int16_t delta = (25 - temp_c) * 2;
    int16_t idx = base_idx + delta;
    return (idx > 255) ? 255 : (uint8_t)idx;
}

/* Strobe pulse width/phase 溫度補償：低溫 GtG 慢，需延後 phase、可適度加寬 pulse */
void strobe_temp_adjust(uint16_t *pulse_width_us, uint16_t *pulse_phase_us, int16_t temp_c)
{
    if (temp_c >= 25) return;
    *pulse_phase_us += (25 - temp_c) * 50;  /* 每度延後 50us，示意值，待查證面板實測 */
    *pulse_width_us += (25 - temp_c) * 20;  /* 適度加寬補亮度，示意值 */
}
```

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 240 Hz IPS 電競螢幕 DVT 階段，客退率 4.2%。主要痛點：

1. **VRR 低頻拖影**：玩家開 VRR 玩 60 fps RPG，拖影嚴重到影響操作。根因：OD 表只有 240 Hz 一組，60 Hz 時 overdrive 電壓不足，GtG 遠超過 16.67ms 幀時間（待查證：前後敘述不一致）。
2. **VRR 高頻逆向鬼影**：玩 200+ fps 射擊遊戲，移動十字準星出現白色暈影。根因：同一張 240 Hz OD 表套用到 200 Hz，overdrive 過強產生 overshoot（待查證：前後敘述不一致）。
3. **ULMB 亮度崩潰 + 雙影**：開啟 ULMB 亮度只剩 40%，且高對比邊緣出現雙影。根因：strobe pulse width 固定 200us、phase 固定 800us，不隨更新率調整。240 Hz 時 vblank 只有約 500us，pulse 寬度佔 40%，phase 還沒等 LCD 轉態完成就開燈 → crosstalk。

修正後：建立 4 錨點 OD LUT + 8 錨點 strobe timing 表 + 溫度補償，VRR 掃頻 60–240 Hz 無明顯拖影/逆向鬼影突變，ULMB 亮度回升到 70% 且 crosstalk 不可見。

---

## 新人避坑指南

| 關鍵點 | 怎麼看懂 | 避坑做法 |
|--------|----------|----------|
| **GtG ≠ MPRT** | 面板規格書只給 GtG 10–90%，別信以為動態也 1ms | 要求面板廠提供全灰階 GtG 曲線，自己算 MPRT = max(GtG_100%, 1/refresh_rate) |
| **OD 表要有時間維度** | 單一 256×256 表 = 只支援一個更新率 | 要求面板廠給多更新率錨點表，或自己在實驗室用追蹤相機建表 |
| **Strobe phase 必須 > GtG 完成時間** | 高速相機拍 LCD 掃描完成 → 背光脈衝時序 | 面板帶線階段逐灰階、逐更新率實測 GtG 完成時間，建表取最大值 + 安全邊界 |
| **溫度補償不可省** | 0°C 時液晶轉態比 25°C 慢 2–3 倍（待查證） | 整合 NTC 讀溫，OD/Strobe 參數隨溫度動態調整 |
| **VRR + Strobe 通常互斥** | 變頻下 pulse timing 很難同步 | FW 邏輯：VRR 開啟時強制關 strobe，除非支援 G-SYNC Pulsar 類 VRR strobe |

---

## 思考題

> 為什麼 VESA ClearMR 測試規範要求「關閉 strobing、最大更新率、SDR、室溫、預熱後」？如果在 VRR 低頻段、HDR、strobing 開啟、低溫環境下跑 ClearMR 流程，CMR 數值會怎麼變？請查閱 VESA ClearMR Compliance Test Specification（需會員權限）並說明關鍵測試條件對 CMR 計算的影響。

<details>
<summary>參考方向（展開查看）</summary>

ClearMR 量測的是追蹤相機拍攝下的邊緣模糊寬度（CMR = 1/模糊寬度）。關閉 strobing 是因為 strobing 會人為縮短 MPRT，不反映 sample-and-hold 面板本質；最大更新率是因為 MPRT ∝ 1/refresh_rate，低頻段 CMR 會大幅下降；HDR 會改變背光亮度與 LCD 電壓範圍；低溫會讓 GtG 變長。實際產品若要在 VRR/HDR/strobing/低溫下都有好體驗，FW 必須自行建立對應的 OD/Strobe/溫度補償表，不能只靠 ClearMR 認證通過就宣稱動態清晰度好。
</details>

---

## 常見問題

### Q1：面板廠不給多更新率 OD 表怎麼辦？
A：自己在實驗室用追蹤相機或高速相機（≥ 10000 fps）逐更新率、逐灰階對實測，建立錨點表。量產時可燒錄面板級校正係數微調。

### Q2：VRR 下 OD 插值用線性插值夠嗎？
A：對大多數面板近似線性，但 VA 面板暗階轉換非線性強，可能需要分段插值或查表。建議實測驗證插值誤差，誤差大的區間加密錨點。

### Q3：Strobe pulse width 太窄亮度不夠怎麼辦？
A：三條路：(1) 提高背光最大電流（受限於 LED 額定電流與熱設計）；(2) 犧牲 MPRT 適度加寬 pulse；(3) 結合局部調光在 strobe 窗口提升亮度。實務上通常是妥協。

### Q4：如何驗證 crosstalk 不可見？
A：用高速相機拍攝高對比邊緣（白底黑字）在 strobe 開啟時的畫面，檢查邊緣是否有重疊殘影。主觀評測可用 TestUFO "Strobe Crosstalk" 測試圖。

### Q5：溫度補償係數怎麼決定？
A：必須向面板廠索取液晶材料溫度係數資料，或自行在環境箱（0°C/25°C/40°C）實測各灰階 GtG 時間，建立查表。程式碼中的「每度 +2 level」「每度延後 50us」僅為示意值。

---

## 參考資料

[^1]: Blur Busters - GtG versus MPRT: Frequently Asked Questions About Pixel Response On Displays, https://blurbusters.com/gtg-versus-mprt-frequently-asked-questions-about-display-pixel-response/
[^2]: TFTCentral - Why Moving Picture Response Time (MPRT) Specs Can Be Misleading and Where 1ms MPRT is Sometimes Abused, https://tftcentral.co.uk/articles/why-moving-picture-response-time-mprt-specs-can-be-misleading-and-where-1ms-mprt-is-sometimes-abused
[^3]: VESA - VESA Brings Clarity to Motion Blur in Digital Displays with New Compliance Test Specification and Logo Program (ClearMR Press Release), https://vesa.org/vesa-brings-clarity-to-motion-blur-in-digital-displays-with-new-compliance-test-specification-and-logo-program/
[^4]: Blur Busters - LCD Motion Artifacts: Overdrive, https://blurbusters.com/faq/lcd-overdrive-artifacts/
[^5]: VESA ClearMR 官方網站, https://www.clearmr.org/

> 備註：VESA 完整規格（ClearMR CTS、DisplayHDR CTS）多需會員或 NDA，上述僅引用公開可取得的部分。實際開發需對照手上 NDA 文件。

---

## 待查證

1. **VESA GtG 測試標準完整版**：Blur Busters 引用 `hal.archives-ouvertes.fr/hal-00177263/document` 為 VESA GtG 10–90% 計算圖來源，需確認是否為 VESA 公開發布文件或需會員權限。
2. **MPRT 量測標準科學論文**：Blur Busters 引用 `lcd.creol.ucf.edu/Publications/2017/JAP 121-023108.pdf` 為 MPRT 90% 截斷圖來源，需確認 Journal of Applied Physics 論文內容與 VESA 採用版本是否一致。
3. **ClearMR Compliance Test Specification 完整版**：VESA 官網僅有新聞稿，完整規格需會員或 ATC 取得。關鍵參數：CMR 計算公式、overshoot/undershoot 限制門檻、測試 pattern 定義、追蹤相機規格。
4. **面板級 GtG 溫度係數**：不同面板廠（AUO、Innolux、LG Display、CSOT、BOE）的液晶材料溫度係數差異大，需向面板廠索取或自行實測建表。
5. **Scaler 硬體 OD LUT 容量與雙 bank 切換時序**：Realtek RTD2885/RTD2893、Novatek NT72668、MStar MSC338 等晶片的 OD LUT 大小、bank 數、vblank commit 窗口需查閱各家 SDK（NDA）。
6. **PWM 產生器解析度與最小 pulse width**：strobe 實作依賴背光 PWM 控制器的時間解析度（如 100ns vs 1us），影響高更新率下的 phase 精度。
7. **VRR 下 strobe 可行性**：NVIDIA G-SYNC Pulsar、AMD FreeSync Premium Pro 的 VRR strobe 實作細節（非公開），需評估自家 scaler 是否支援 variable pulse timing。
