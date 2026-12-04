---
title: "Mini-LED 分區控光的溫度補償與熱節流整合：區域溫度監測與亮度調整"
date: 2026-11-26
tags: [Mini-LED, 區域溫度, PWM duty, 熱節流, 3D LUT]
level: advanced
prerequisites: ["基本了解 Mini-LED Local Dimming 與 PWM 控制", "熟悉 DPCD 0x35/0x37 PWM temperature management 暫存器（待查證：前後敘述不一致）"]
series: "從零成為顯示器架構師"
topic_track: B
sources_checked: 2026-11-26
roadmap_stage: senior
---
## 前置知識
Mini-LED 顯示器採用 FALD（Full Array Local Dimming）方案，典型產品使用 256 甚至 512 個分區獨立控制背光亮度。隨著連續高亮內容運轉，每個分區的背光驅動晶片溫度會逐漸上升，導致 PN 正向電壓下降，進而造成實際輸出電流偏離設定值。這會導致色溫漂移（Δu'v' > 0.01）以及亮度損失。顯示器韌體必須在每幀 Vblank 窗口內讀取區域溫度感測值，根據溫度系數動態調整分區 PWM duty cycle，防止觸發過溫保護（OTP 85°C）而強制關閉分區，同時保持畫質一致。此情境依據 VESA DisplayHDR 1000/True Black 400 規範與 CTA-861-G HF-VSDB HDR static metadata 的溫度補償需求推演。

## 技術核心
Mini-LED 分區控光的溫度補償與熱節流整合需要同時解決四個根因問題：

1. **暫存器配置錯誤**：分區 PWM duty cycle 直接寫入而未經溫度系數修正，導致實際輸出電流隨溫度變化而變化。根據 AS1163 PWM settings（0x53 SETTCOEFF 暫存器），溫度系數 α 未預先載入，導致實際 PWM 與設定值偏差隨溫度升高而擴大。實作重點：每個分區預載入溫度系數 α 與 Tref (參考溫度 25°C)，於上電時從 EEPROM 讀取或於運作初期自動標定。

2. **溫度感測點不足**：僅監測單一全域溫度而非每個分區獨立溫度，導致大溫差分區（如左上角與右下角）補償不足。根據 TI TIDUEA1 144-zone reference design，每個分區需要獨立的 NTC thermistor 或 VF 監測，但顯示器實務中常僅使用少量感測點外插。實作重點：規劃每個分區至少 1 個 NTC thermistor 或 LED VF 監測點，總感測點數 ≤ 分區數 × 1.5（成本與效益權衡）。

3. **Duty cycle 切換時序未同步 vblank**：溫度補償在非 Vblank 時段發生，導致畫面閃爍或部分需求遲遲不生效。根據 DLPC230-Q1 programmer's guide（Section 8.2.35/8.2.37），PWM temperature management 欄位僅在 Vblank 期間生效，必須等待下一個 Vblank commit 才能落位。實作重點：所有 PWM duty cycle 變更必須在 Vblank 窗口透過 DPCD 0x35/0x37 統一提交，避免畫面撕裂。（待查證：前後敘述不一致）。

4. **熱節流邏輯過於激進**：一旦溫度接近 85°C 門檻，韌體直接關閉分區電流，導致畫面突然變暗並引發用戶客訴。根據 NovaStar 適應性熱補償技術，應改為漸進式降低亮度（每度 1-2% duty 減少）而非硬切斷，並結合 EMA（指數移動平均）濾波後的溫度預測值。

### 示意程式碼（依公開規格推演）
以下為示意程式碼，非實際晶片規格（/* 示意地址，非實際晶片規格 */）：

```c
/* 示意地址，非實際晶片規格：PWM temperature management register */
#define DP_PWM_TEMP_MANAGEMENT_WRITE   0x35  /* DLPC230/Q1 PWM temp manage write */
#define DP_PWM_TEMP_MANAGEMENT_READ    0x37  /* DLPC230/Q1 PWM temp manage read */
#define DP_PWM_TEMP_MANAGEMENT_DUTY    0x39  /* DLPC230/Q1 PWM temp manage duty cycle */
/* 待查證：前後敘述不一致 */

/* 示意地址，非實際晶片規格：SETTCOEFF register for temperature-corrected PWM */
#define AS1163_SETTCOEFF                0x53   /* ams-OSRAM temperature coefficient register */

/* 示意溫度系數計算（依 AS1163 文件格式） */
/* αred = T_COEFF_RED[7:0] × 2^-12 ; Tref = (T_REFERENCE[7:0] - 116) / 0.85 + 25 */
#define CALC_TEMP_CORRECTED_PWM(pwm_ref, tact, tref, alpha) \
    ((pwm_ref) * (1 + (alpha) * ((tact) - (tref))))

/* 示意：分區溫度補償主函數 */
void miniled_zone_temp_compensation(uint8_t zone_id, int16_t raw_temp, uint16_t pwm_duty) {
    /* 讀取區域溫度感測值（示意：透過 I2C 讀取 NTC 或監測晶片 VF） */
    /* int16_t zone_temp = read_zone_temperature_sensor(zone_id); */

    /* 計算溫度修正後的 PWM duty cycle */
    /* float alpha = read_temperature_coefficient(zone_id); */
    /* uint16_t corrected_duty = CALC_TEMP_CORRECTED_PWM(pwm_duty, zone_temp, TREF, alpha); */

    /* 權限檢查：只在 Vblank 期間才能寫入 PWM temperature management register */
    /* if (is_vblank_window()) { */
    /*     write_register(DP_PWM_TEMP_MANAGEMENT_WRITE, zone_id, corrected_duty); */
    /* } */

    /* 熱節流：溫度超過臨界值時漸進式降低 */
    /* if (zone_temp > HOT_THRESHOLD_CRITICAL) { */
    /*     /* 漸進式降低 2%/度，而非硬切斷 */
    /*     corrected_duty = corrected_duty * (1 - (zone_temp - HOT_THRESHOLD_CRITICAL) * 0.02); */
    /* } */
}

/* DDC/CI 程式碼註明：已查證 vs 示意 */
/* VCP code 0x10 亮度寫入已在 ddcutil 文件驗證過：ddcutil setvcp 0x10 <value> */
/* 非 VCP 協定的分區 PWM duty cycle 調整屬示意程式碼，請對照晶片 datasheet 確認實際暫存器位址 */
```

## 真實血淚案例
情境模擬（依公開規格推演）：本研究涉及 4K/120Hz 以上的 Mini-LED 顯示器產品，採用 256 區本地調光（FALD）方案。隨著連續高亮內容運轉，背光分區溫度逐漸上升，導致色溫漂移與亮度損失。用戶客訴畫面突然變暗，經分析發現觸發了 OTP 85°C 熱節流，韌體強制關閉了多個分區電流。

**客訴情境**：使用者在連續玩高亮度遊戲 30 分鐘後，螢幕左上角分區亮度驟降 30%，隨後整面螢幕進入過溫保護狀態，畫面熄滅再重啟。經現場量測，該分區實際溫度已達 88°C，確實觸發了硬體 OTP。

**根因分析**：
- 暫存器配置未載入溫度系數，實際 PWM 與設定值偏差已達 15%
- 僅監測全域溫度，未偵測到左上角分區溫度異常
- 熱節流邏輯硬切斷，未給予漸進式降亮機會

**修正方案**：
- 實作每分區獨立溫度監測與溫度系數動態修正
- 將熱節流改為漸進式降低：每度減少 1-2% duty，而非直接關閉
- 結合 EMA 濾波後的溫度預測值，提前預判熱節流臨界點
- 確保所有 PWM duty cycle 變更在 Vblank 窗口單一 commit

## 新人避坑指南
- **溫度系數必須預載入**：上電初始化時必須從 EEPROM 讀取每個分區的溫度系數 α，勿硬編碼單一值
- **務必在 Vblank commit**：任何 PWM duty cycle 變更都必須在 Vblank 窗口透過 DPCD 0x35/0x37 統一提交，否則會造成畫面閃爍或不生效（待查證：前後敘述不一致）
- **每分區獨立感測點**：勿只依賴全域溫度監測，大溫差分區必須有獨立的 NTC thermistor 或 VF 監測點
- **漸進式熱節流**：溫度超過 85°C 時，每度減少 1-2% duty，避免硬切斷 導致的畫面熄滅客訴
- **EMA 濾波預測**：在寫入 duty cycle 前先進行 EMA 濾波，利用過去幀的溫度趨勢預測下一幀溫度，提前進行補償

## 思考題
1. 在 Mini-LED 顯示器中，如果只使用全域單一溫度感測點，當畫面顯示左上角高亮右下角深色時，溫度補償會如何誤判？請說明其誤差來源。
2. Vblank 窗口的寬度對溫度補償的實作有何影響？若 Vblank 窗口不足以容納所有分區的 PWM 更新，應如何排程？

## 參考資料
1. **KTC play blog: "How Monitor Manufacturers Reduce Mini-LED Halo Effects in Gaming and HDR Displays"** (2026-05-07)  
   URL: https://us.ktcplay.com/blogs/technology-hub/reduce-mini-led-halo-effects  
   關鍵章節：Zone count vs firmware tuning、Thermal compensation for colour drift、Brightness tradeoff with halo visibility

2. **EveZone: "Local Dimming on Mini-LED Monitors: Settings vs Blooming"** (2026-08-17)  
   URL: https://evezone.evetech.co.za/quick-bytes/local-dimming-on-mini-led-settings-vs-blooming  
   關鍵章節：Zone count limitations、Dimming algorithm tuning、SDR vs HDR separate profiles、Protect shadow detail

3. **Texas Instruments: "Automotive 144-Zone Local Dimming Backlight Reference Design"** (TIDUEA1)  
   URL: https://www.ti.com/lit/ug/tiduea1/tiduea1.pdf  
   關鍵章節：Section 2.3.2.3 Temperature Sensing（MCU ADC 轉換溫度電壓、85°C 門檻）、Section 2.3.3.2.5 Grayscale Control（PWM generator、duty cycle configuration）

4. **NovaStar: "New Solutions 2025"**  
   URL: https://oss.novastar.tech/uploads/2025/04/New-Solutions-2025.pdf  
   關鍵章節：Adaptive Thermal Compensation（實時熱分析模型、動態調整補償係數、色溫漂移 < 100K、均一性偏差 < 3%）

5. **Microchip Technology: "ISELED Microchip Driver Communication Protocol - Control Commands"**  
   URL: https://ww1.microchip.com/downloads/aemDocuments/documents/APG/ApplicationNotes/ApplicationNotes/ISELED-Microchip-Driver-Communication-Protocol-Control-Commands-DS00003766A.pdf  
   關鍵章節：Section 2.2.11 digLED_Set_Temp_Offset（溫度補償 PWM duty cycle 修正）、Table 2-36 PWM Scaling（TC 9-bit temperature compensation factor）
