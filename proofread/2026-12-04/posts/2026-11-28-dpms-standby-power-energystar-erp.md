---
title: "拔掉訊號螢幕不睡、睡了待機還是 0.9 W？DPMS 四階、10 秒自動待機與 ErP 0.50 W 的三個坑"
date: 2026-11-28
tags: [DPMS, MCCS, VCP-0xD6, ErP, ENERGY-STAR, power-management]
level: intermediate
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器", "Scaler 是什麼：從輸入到面板的八級資料流方塊圖"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-11-28
---

## 前置知識

先講一個畫面。晚上十一點，店員把鐵門拉下來、招牌燈熄了，你以為店關了；結果冷氣沒關、冰箱門還開著，隔天電費單照樣難看。顯示器的待機功耗就是這件事：背光關掉只是「招牌熄燈」，panel PHY、scaler 的某些電源域、Type-C 的 5 V 供電如果沒收掉，電表上那顆數字不會客氣。

要聽懂這篇，先把四個名詞釘死：

- **DPMS（Display Power Management Signaling）**：早期由顯示卡用訊號線上的水平／垂直同步訊號告訴螢幕「該睡了」。共四階，On、Standby、Suspend、Off。今天多半改走 DDC/CI 指令，但四階的語意還在。
- **DPM（Display Power Management）**：MCCS 裡的電源管理模式欄位，跟 DPMS 一起被綁在同一個 VCP 值裡，所以你在 ddcutil 看到的是「DPM 開／關 ＋ DPMS 哪一階」的組合。
- **P_SLEEP／P_ON**：量測報告裡的兩個功耗數字，一個是睡眠（待機）模式的耗電，一個是開機正常顯示的耗電。
- **TEC（Typical Energy Consumption）**：ENERGY STAR 用一整年的加權耗電來評價一台螢幕，單位 kWh。它的權重不是 50／50，這點後面會咬人。

還有一個常被忽略的角色：**APD（Automatic Power Down，自動關機）**。它是法規要求「沒人用就自己睡」的機制，跟 host 下不下 DPMS 是兩件事。實務上最常壞的就是這條路。

## 技術核心

一句話定義：待機功耗不是「背光有沒有關」，而是「這一階狀態允許哪些電源域還活著，以及你怎麼證明它活著是必要的」。

下圖是這篇要修正的狀態機全貌，四個狀態各自對應不同的電源域組合，觸發源有三種：DDC/CI 的 VCP 0xD6、無輸入計時器、以及喚醒事件。

```mermaid
%% 圖：DPMS 四階電源狀態機與觸發事件
stateDiagram-v2
    [*] --> On
    On --> Standby: VCP 0xD6=0x02 或無輸入滿 10 秒
    On --> Suspend: VCP 0xD6=0x03
    On --> Off: VCP 0xD6=0x04 或 0x05
    Standby --> On: 有效 sync 或 VCP 0xD6=0x01
    Suspend --> On: 有效 sync 或 VCP 0xD6=0x01
    Off --> On: 電源鍵或 VCP 0xD6=0x01
    Standby --> Off: 待機逾時升級
    note right of Standby: 關背光與 panel PHY，保留 scaler core 監聽 DDC/CI
```

圖 1．DPMS 四階電源狀態機與觸發事件（依 VESA MCCS VCP 0xD6 定義重繪，電源域對應為示意）

### 先把 VCP 0xD6 的五個值背下來

很多人以為電源模式只有「開」跟「關」，ddcutil 一問就露餡。MCCS 的 Power mode（VCP 0xD6）總共五個可寫值，其中 0x05 是唯寫的「直接關顯示器」，讀不回來[^1]。

表 1．MCCS VCP 0xD6（Power mode）值定義

| 值 | 欄位 | 說明 | 對應電源域（示意） |
| --- | --- | --- | --- |
| 0x01 | DPM On / DPMS Off | 正常顯示 | 全開 |
| 0x02 | DPM Off / DPMS Standby | 待機 | 關背光與 panel PHY，保留 scaler core |
| 0x03 | DPM Off / DPMS Suspend | 暫停 | 較 Standby 更省，實作依平台 |
| 0x04 | DPM Off / DPMS Off | 關閉 | 全關 |
| 0x05 | Turn off display（唯寫） | 直接關顯示器 | 全關 |

最後一欄是本篇的示意對應，不是規格明訂；MCCS 只定義語意，實際哪個電源域要關，是 scaler 與 panel 的硬體設計決定（待查證，需對照 NDA 文件）。

### 法規要的是「三個模式」而不是「一個待機」

EU 2019/2021 對電子顯示器的功耗上限寫在 Annex II 的 Table 2，2021 年 3 月 1 日起適用[^2]。注意它是分三個模式管的，量測報告也要三個模式分開填。

表 2．EU 2019/2021 Annex II Table 2 功耗上限（單位 W）

| 模式 | 上限 | 備註 |
| --- | --- | --- |
| Off mode | 0.30 | 關機 |
| Standby mode | 0.50 | 待機 |
| Networked standby | 2.00 | 聯網待機 |

Table 2 另外列了各項 allowance 與加總後的上限（0.30／2.20／7.70 W），allowance 的適用條件與 PDF 頁碼待對照 OJ L 315 原刊確認[^2]。實務上最容易誤解的是：**有 USB-C 對外供電能力，不代表可以豁免 APD**；只有在「實際對外供電」的時候，off／standby／networked standby 的上限才不適用，而且量測必須在「不對外供電」的條件下做[^3]。沒接負載還開著 5 V，等於兩邊的好處都沒拿到。

### 無輸入 10 秒：計時器為什麼永遠不到期

EU 2019/2021 Annex II C.4 對非電視顯示器的要求很具體：任何一個輸入源都偵測不到輸入超過 10 秒，就應切到 standby／networked standby 或等效的低功耗模式；切換前要顯示警告訊息，並在 10 分鐘內完成切換。數位互動白板與廣播顯示器的門檻是 60 分鐘[^2]。

看起來很簡單，但 FW 最容易死在「狀態機的分類」而不是「計時器的數字」。如果 input-detect 只在「完全沒線」時才回到 no-input，那麼「線插著、但沒有有效 sync」就會一直停在 detecting，計時器每次 tick 都被重置，10 秒永遠不會到。這也是為什麼實驗室看到的是「拔掉訊號螢幕不睡」。

### ENERGY STAR TEC：P_SLEEP 的權重比 P_ON 還高

ENERGY STAR Displays v8.0 的 TEC 公式是：

E_TEC = 8.76 × (0.35 × P_ON + 0.65 × P_SLEEP)[^4]

那個 8.76 是一年的等效小時數除以 1000 的係數，重點在權重：睡眠模式佔 0.65，比開機的 0.35 還高。意思是待機多浪費 0.4 W，對 TEC 的傷害比開機多 0.4 W 還大。很多專案把 P_ON 當一階管制參數、P_SLEEP 當「順便量一下」，這個優先序正好相反。

另外 v8.0 是 2019 年 5 月 2 日定稿、2020 年 1 月 28 日生效，2021 年 11 月 24 日出了 Rev. Nov-2021 修訂測試方法（IEC 62301:2011 第 4 節只適用於 Sleep 與 Off mode）[^5]。做 pre-compliance 前先確認實驗室拿的是哪一版。

### 韌體修正：四階分開關，PD 無負載就收 5 V

下面的程式碼是修正骨架。暫存器位址與 Macro 名稱不是公開 datasheet 的內容，全部標「示意地址，非實際晶片規格」；VCP 0xD6 的值與 I2C 7-bit 位址 0x37 則是查證過的公開定義[^1]。

```c
/* DPMS / standby 功耗狀態機修正
 * 示意程式碼，非實際 scaler SDK。暫存器位址與 Macro 均為示意，
 * 非出自公開 datasheet，實際專案請對照手上的 NDA 文件。
 */

/* 示意地址，非實際晶片規格 */
#define PMU_POWER_DOMAIN_REG   0x40002000
#define PMU_PANEL_PHY_BIT      (1u << 3)
#define PMU_SCALER_CORE_BIT    (1u << 1)
#define PMU_BACKLIGHT_BIT      (1u << 0)
#define PD_5V_EN_REG           0x40003000  /* 示意地址，非實際晶片規格 */
#define PD_5V_EN_BIT           (1u << 0)

/* VESA MCCS VCP 0xD6 Power mode（已查證：ddcutil vcpinfo，MCCS 2.0/2.1/3.0/2.2） */
typedef enum {
    VCP_D6_DPM_ON_DPMS_OFF   = 0x01,
    VCP_D6_DPM_OFF_STANDBY   = 0x02,
    VCP_D6_DPM_OFF_SUSPEND   = 0x03,
    VCP_D6_DPM_OFF_OFF       = 0x04,
    VCP_D6_TURN_OFF_DISPLAY  = 0x05, /* write only */
} vcp_d6_power_mode_t;

/* EU 2019/2021 Annex II Table 2（已查證，單位 W） */
#define ERP_OFF_MODE_MAX_W        0.30f
#define ERP_STANDBY_MAX_W         0.50f
#define ERP_NETWORK_STANDBY_MAX_W 2.00f

/* EU 2019/2021 Annex II C.4：非電視顯示器無輸入超過 10 秒應自動 standby */
#define NO_INPUT_STANDBY_MS       10000u

/* ENERGY STAR Displays v8.0 TEC（已查證，kWh） */
static float es_tec_kwh(float p_on_w, float p_sleep_w)
{
    return 8.76f * (0.35f * p_on_w + 0.65f * p_sleep_w);
}

/* 依 VCP 0xD6 值切換電源域：四階分開處理，不再壓成 on/off */
static void apply_dpms_state(vcp_d6_power_mode_t mode)
{
    uint32_t pmu = 0;

    switch (mode) {
    case VCP_D6_DPM_ON_DPMS_OFF:
        pmu = PMU_PANEL_PHY_BIT | PMU_SCALER_CORE_BIT | PMU_BACKLIGHT_BIT;
        break;
    case VCP_D6_DPM_OFF_STANDBY:
        /* Standby：關背光與 panel PHY，保留 scaler core 監聽 DDC/CI 與輸入 */
        pmu = PMU_SCALER_CORE_BIT;
        break;
    case VCP_D6_DPM_OFF_SUSPEND:
    case VCP_D6_DPM_OFF_OFF:
    case VCP_D6_TURN_OFF_DISPLAY:
        pmu = 0;
        break;
    default:
        return;
    }

    *(volatile uint32_t *)PMU_POWER_DOMAIN_REG = pmu; /* 示意地址，非實際晶片規格 */
}

/* Type-C PD 對外供電：無負載時不得留 5 V，避免 ErP 量測踩線 */
static void pd_set_external_5v(bool enabled, bool load_present)
{
    bool keep_on = enabled && load_present;
    uint32_t reg = *(volatile uint32_t *)PD_5V_EN_REG; /* 示意地址，非實際晶片規格 */

    if (keep_on)
        reg |= PD_5V_EN_BIT;
    else
        reg &= ~PD_5V_EN_BIT;

    *(volatile uint32_t *)PD_5V_EN_REG = reg; /* 示意地址，非實際晶片規格 */
}

/* 無訊號自動 standby：input-detect 狀態機修正
 * 有線但無有效 sync 也要回到 no-input，讓計時器能到期。 */
static void input_detect_tick(bool valid_sync, uint32_t elapsed_ms)
{
    static uint32_t no_input_ms = 0;

    if (valid_sync) {
        no_input_ms = 0;
        return;
    }

    /* 關鍵修正：無效 sync 一律當 no-input，不再卡在 detecting */
    no_input_ms += elapsed_ms;

    if (no_input_ms >= NO_INPUT_STANDBY_MS) {
        osd_show_standby_warning();          /* 示意 API，非實際 SDK */
        apply_dpms_state(VCP_D6_DPM_OFF_STANDBY);
        pd_set_external_5v(true, false);     /* 無負載，關 5 V */
    }
}

/* 量測資料帶入 ErP 上限檢查，供產線/實驗室判定 */
static bool erp_standby_pass(float measured_w)
{
    return measured_w <= ERP_STANDBY_MAX_W;
}
```

三個地方值得多看兩眼。第一，`apply_dpms_state()` 用 switch 把五個值分開，而不是 `if (on) ... else ...`，這樣編譯器會幫你抓漏掉的值。第二，`input_detect_tick()` 的關鍵不在加法，而在「無效 sync 也算 no-input」這條分類。第三，`pd_set_external_5v()` 把「有沒有能力供電」和「現在有沒有負載」拆成兩個參數，避免把豁免條件寫死。

> 注意：`osd_show_standby_warning()` 只是示意 API。法規要求切換前要有警告訊息，但警告要顯示多久、能不能被使用者取消，得看產品定義與實驗室判定，別直接抄。

還有一條容易寫錯的：不要把 host 讀回的 DPMS 值當權威。Linux kernel 的 DRM 文件明白寫著不要讀回 DPMS 值，因為它可能不正確，而且 DPMS 狀態只有在 connector 接到 CRTC 時才 well-defined；atomic driver 已經把四階簡化成 CRTC 的 on/off（ACTIVE）[^6]。monitor 端要信自己的電源狀態機，host 給的只是一次請求。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某機種在 DVT 階段送 pre-compliance，兩項都踩線：歐規 ErP 待機量測 0.9 W，超過 Table 2 的 standby 上限 0.50 W；ENERGY STAR 的 TEC 試算也因為 P_SLEEP 偏高而超標。產線與實驗室回報的現象是「拔掉訊號後螢幕不睡，或睡了但 USB-C 供電還在」。

FW 端 UART log 看到三件事同時發生。第一，無訊號計時器沒有到期：input source 狀態卡在 detecting，host 端 DPMS 已經下 Standby，monitor 端卻還在 On。第二，DDC/CI 收到 VCP 0xD6 = 0x02 之後，FW 只做了 on/off 二分映射，直接關背光，但 panel PHY 與 scaler 部分電源域還活著，待機電流降不下來。第三，Type-C PD 的 5 V 在 standby 仍舊開啟；lab 量測時並沒有接負載，所以「對外供電時不適用上限」這條豁免根本用不上。

把三件事疊起來看就清楚了：0.9 W 不是某個零件特別耗電，而是「該關的沒關」。背光關了省下大頭，剩下的 panel PHY、scaler 子系統與 5 V 待機損耗加起來就是那 0.4 W 的差距。而 TEC 公式裡 P_SLEEP 權重 0.65，這 0.4 W 進到年度試算會被放大，所以兩個認證同時失敗並不意外。

修正後的行為是：無效 sync 一律計入 no-input，10 秒到期先跳警告再切 Standby；VCP 0xD6 五值全實作，Standby 只留 scaler core；PD 5 V 在無負載時關閉。重測待機落在 0.50 W 以內，TEC 試算回到門檻下。這裡的關鍵不是「把背光關快一點」，而是「把狀態機的分類修對」。

## 新人避坑指南

- **四階不要壓成兩階。** 只要 code 裡出現 `power_on ? all_on : backlight_off`，待機功耗幾乎一定超標。五個 VCP 值就要五條路徑，Suspend 與 Off 可以共用電源域，但語意要分開。
- **「有線」不等於「有訊號」。** input-detect 請用「有效 sync」當唯一判準，線材插入只是中斷事件，不是狀態。
- **不要相信 host 讀回的 DPMS。** 讀回值可能不正確，而且 atomic 模式下四階已被簡化成 on/off[^6]；自己的狀態機才是真相，host 的請求只當輸入。
- **PD 豁免要看量測條件。** 有能力供電不等於豁免 APD，量測必須在無對外供電下做[^3]；沒有負載就把 5 V 收掉，省得兩邊都拿不到。
- **把 P_SLEEP 拉到一階管制。** TEC 權重 0.65 大於 P_ON 的 0.35[^4]，待機每多 0.1 W 都該在設計審查被問一次。
- **量測公差先確認。** EU 2019/2021 的驗證公差是宣告值 ≤1.00 W 時不得超出 0.10 W，>1.00 W 時不得超出 10%[^2]；抓 0.50 W 的機種，實際上沒有多少餘裕可以浪費。
- **DVT 就同時跑三模式。** off／standby／networked standby 分開量，FW 版本號寫進報告，之後改一行 code 才追得回是哪版踩線。

## 思考題

EU 2019/2021 Annex II C.4 對「電視」與「非電視顯示器」的無輸入自動待機時間要求不同，電視那邊還多了一個「警告後幾秒才切」的條件。請查出電視的兩個數字，並說明為什麼 monitor 不能直接套用電視的規則。

<details>
<summary>想看方向再點開</summary>

關鍵字：Annex II C.4、television、four hours、20 seconds。重點在「顯示器」與「電視」被分開管，理由跟使用情境（簡報、看板、長時間靜止畫面）有關。實際數字請以 OJ L 315 原刊條文為準，本節不代答。
</details>

## 常見問題

### 為什麼背光關了，待機還是量到 0.9 W？

背光只佔開機功耗的大宗，不等於待機功耗的全部。panel PHY、scaler 的部分電源域、Type-C 的 5 V 待機損耗都會留在電表上。先確認 Standby 這一階到底關了哪些域，再談數字。

### 有 USB-C 供電的機種，是不是就不用管 ErP 待機上限？

不是。具備對外供電能力不豁免 APD，只有在「實際對外供電」時 off／standby／networked standby 的上限才不適用，而且量測要在不對外供電的條件下進行[^3]。反過來說，沒接負載還開著 5 V，是最沒道理的耗電。

### host 已經下 DPMS Standby，monitor 為什麼還醒著？

常見原因是 monitor 把「線插著」當成「有訊號」，計時器一直被重置；另一種是 FW 只認 host 的請求、沒有自己的狀態機。還有一種是 host 那邊根本沒送成功，因為 DPMS 的讀回值不可靠[^6]，只能看行為不能看回報。

### ENERGY STAR 的 TEC 為什麼睡眠權重比較高？

因為螢幕一天真正顯示內容的時間有限，其餘時間都在睡眠或關機。v8.0 的公式給 P_SLEEP 0.65 的權重[^4]，反映的是實際使用分布，不是設計者的偏好。

## 參考資料

[^1]: ddcutil 官方文件，vcpinfo output，VCP 0xD6 Power mode（MCCS 2.0/2.1/3.0/2.2，0x01–0x05 值定義，0x05 為唯寫），https://www.ddcutil.com/vcpinfo_output/ （官方）。
[^2]: Commission Regulation (EU) 2019/2021，OJ L 315, 5.12.2019, pp. 241–266，Annex II C.1 Table 2（Off 0.30 W／Standby 0.50 W／Networked standby 2.00 W）、C.4（非電視顯示器無輸入 >10 秒自動 standby、警告訊息、10 分鐘內完成切換）、驗證公差（≤1.00 W 加 0.10 W、>1.00 W 加 10%），自 2021-03-01 適用；PDF 頁碼待對照原刊（待查證），https://eur-lex.europa.eu/eli/reg/2019/2021/oj/eng （官方）。
[^3]: European Commission，EC FAQ — Electronic Displays（February 2023），問題 5「Automatic power down in displays powering other devices」：具 USB-C／Thunderbolt 對外供電能力不豁免 APD；對外供電時不適用 off／standby 上限，須在無對外供電條件下量測，https://energy-efficient-products.ec.europa.eu/document/download/02d1df2f-a6e4-4d8f-ac7f-3d2bb05ca9c3_en （官方）。
[^4]: ENERGY STAR，Displays Key Product Criteria，E_TEC = 8.76 × (0.35×P_ON + 0.65×P_SLEEP)，Effective Date: January 28, 2020，https://www.energystar.gov/products/monitors/key-product-criteria （官方）。
[^5]: ENERGY STAR，Displays Specification Version 8.0（2019-05-02 定稿、2020-01-28 生效）與 Rev. Nov-2021（2021-11-24，IEC 62301:2011 第 4 節僅適用 Sleep 與 Off mode），https://www.energystar.gov/products/spec/displays_specification_version_8_0_pd （官方）。
[^6]: Linux kernel DRM documentation，KMS／DPMS 章節：legacy 四階 DPMS 與 atomic CRTC「ACTIVE」的差異、「never read back the value of DPMS because it can be incorrect」、DPMS 狀態僅在 connector 接到 CRTC 時 well-defined，https://www.kernel.org/doc/html/latest/gpu/drm-kms.html （官方）。
[^7]: Scaler 電源域（panel PHY／scaler core／backlight）與 Type-C PD Policy Engine 的 standby 行為屬廠商 NDA 內容，本文僅以示意程式碼表達設計原則，實際位址與可關閉範圍待查證。
