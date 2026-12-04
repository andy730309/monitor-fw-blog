---
title: "白平衡校正每次都從 128 開始？用歷史校正資料預測初始 RGB gain，先把手上的量測與切分弄乾淨"
date: 2026-11-28
tags: [DDC/CI, MCCS, 白平衡, 產線校正, 機器學習, MES]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂演算法與 DDC/CI 寫入時序"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-28
---

## 前置知識

白平衡（White Balance，WB）校正站的動作，講白了就是在一張沒有刻度的紙上同時轉三個旋鈕。三個旋鈕是 R、G、B 三個 gain，目標是讓全白畫面落在指定的色度與亮度上；但這三個旋鈕不是各管各的，把 R 拉高會同時改變亮度與色度座標 u'，也會透過 scaler 的矩陣與 gamma LUT 間接影響 v'。所以校正不是查表，是一段閉環迭代：寫 gain、量測、算誤差、再修 gain。

迭代要繞幾圈，很大一部分取決於「第一組 gain 從哪裡開始」。這件事在工程上叫開迴路起點（open-loop start point）。EVT 階段面板批號單一，用固定起點 128 或沿用黃金樣本的 gain，兩次就收斂；到了 MP，面板與背光開始混批，同一個起點對某些批次就是偏很遠，迭代次數拉長，運氣差還會在門檻兩側來回震盪。

校正站跟螢幕講話的通道是 DDC/CI，參數用 VCP 編碼。白平衡的三個 gain 是 `0x16`（Video gain: Red）、`0x18`（Video gain: Green）、`0x1A`（Video gain: Blue），亮度是 `0x10`、對比是 `0x12`、色溫請求是 `0x0C`[^2]。這裡先講一個常被寫錯的碼：`0x62` 在 MCCS 是 Audio speaker volume，不是白平衡[^2]。內部舊文件若還寫「VCP 0x62 白平衡」，新舊腳本遲早對不起來。

那能不能不要猜起點？站上本來就累積了幾萬筆校正紀錄：初始 gain、最終 gain、量到的 xyY、機種、面板批、目標色溫、目標亮度、當天環境溫度。把這些資料拿來回歸一個「這台大概該從哪裡起跑」的預測器，就是這篇要談的題目。先把立場講清楚：這是一個工程設計提案，不是已經量產驗證的成果。下面不會出現「迭代從 4 次降到 1.2 次」這種沒有站點實測支撐的數字；任何門檻與比例都是示意，效益要自己量。

## 技術核心

初始 gain 預測，指的是用歷史校正紀錄訓練一個回歸模型，輸入是機種、面板批、環境與第一次白畫面量測到的原生色度，輸出是三通道的建議起始 gain。它不取代閉環校正，只是把起跑點往前挪，讓後面的牛頓法或比例修正少繞幾圈。

整條路分成離線與上線兩段，上線段一定要有護欄，因為模型一定會遇到訓練集沒見過的批次。

```mermaid
%% 圖：ML 初始 gain 預測與閉環護欄
flowchart LR
    A[歷史校正紀錄] --> B[特徵白名單與洩漏檢查]
    B --> C[依面板批分組切分]
    C --> D[訓練與模型封存]
    D --> E[上線預測初始 gain]
    E --> F[護欄: clip 混合 白名單]
    F --> G[DDC/CI 寫入 VCP]
    G --> H[CA-410 量測]
    H --> I{Δu'v' 進門檻}
    I -- 是 --> J[寫 NVRAM 與 MES]
    I -- 否 --> K[閉環修正一步]
    K --> H
    H -. 殘差超標 .-> L[停用模型 回退規則起點]
```

圖 1．預測器只負責起跑點，收斂與否仍由閉環量測決定；殘差超標時退回規則起點（自製）。

### 校正紀錄裡，哪些是特徵、哪些只能當標籤

這題最容易翻車的不是模型選型，是欄位分類。先把「結果」與「輸入」切乾淨：最終 gain 是標籤，迭代次數與最終 ΔE 是結果，任何結果欄位都不能進特徵，否則模型學到的是答案本身。

表 1．校正紀錄的特徵與標籤分類（示意，欄位依自家站點調整）

| 類別 | 欄位 | 型別 | 說明 |
|---|---|---|---|
| 標籤 | `gain_r_final`、`gain_g_final`、`gain_b_final` | int | 校正完成後的 VCP 值，只能當標籤 |
| 標籤輔助 | `delta_u`、`delta_v` | float | 第一次量測到目標的偏差，可做兩段式預測 |
| 機種 | `sku_hash`、`panel_code`、`bl_bin` | categorical | 供應商批號只存內部代號，不寫廠牌 |
| 光學 | `target_cct`、`target_lum`、`native_u`、`native_v` | float | `native_*` 來自第一次白畫面量測 |
| 環境 | `ambient_c`、`panel_hours` | float | 站點溫度、面板累計點燈時數 |
| 製程 | `fw_build`、`gamma_lut_ver`、`vcp_max_r/g/b` | mixed | `vcp_max_*` 由 `getvcp` 讀回，不要假設 |
| 禁用 | `iterations`、`final_delta_e` | — | 任何結果欄位一律不得進特徵 |

`vcp_max_*` 這一列值得多講一句。MCCS 把這些 gain 定義成連續型特徵，但合法範圍由各機種 FW 自己決定，不是固定 0 到 100[^2]。腳本若寫死 0 到 100，遇到 max 為 255 的機種就會在 100 截斷，模型再準也救不回來。實務上就是用 `getvcp` 把 current 與 max 一起讀回來，寫入前先 clip。

表 2．白平衡相關的 MCCS VCP 碼（依 ddcutil 公開整理[^2]；正式欄位編碼以 MCCS 2.2a 原文為準，待查證[^4]）

| 位址（VCP 碼） | 欄位 | 說明 | 備註 |
|---|---|---|---|
| `0x10` | Brightness | 亮度 | 連續型，max 依機種 |
| `0x12` | Contrast | 對比 | 連續型 |
| `0x16` | Video gain: Red | 紅通道增益 | 白平衡主旋鈕之一 |
| `0x18` | Video gain: Green | 綠通道增益 | 通常當錨點固定，解另外兩軸 |
| `0x1A` | Video gain: Blue | 藍通道增益 | 白平衡主旋鈕之一 |
| `0x0C` | Color temperature request | 色溫請求 | 切預設色溫，不是任意色度 |
| `0xB0` | Settings | 觸發儲存目前設定 | 沒寫這筆，斷電就回舊值 |
| `0x62` | Audio speaker volume | 喇叭音量 | 不是白平衡，舊文件常寫錯 |

### 先量測再建模：ack 不是套用

`setvcp` 回傳成功，只代表這一筆 DDC/CI 交易在 I2C 位址 `0x37` 上完成了應答。它不代表面板已經把新 gain 套到輸出。中間至少隔三層：VCP 寫入先進入 shadow register、等 vblank 才 commit；背光 PWM duty 有斜率限制，亮度要幾十到幾百毫秒才穩；面板液晶轉向本身有時間常數。這三個延遲的實際數值要用光感測器或高速相機在自家機種上量，本篇文章不給數字（待查證）。

```mermaid
%% 圖：DDC/CI 寫入到量測的時序關係
sequenceDiagram
    participant S as 校正腳本
    participant D as ddcutil
    participant M as Scaler
    participant I as CA-410
    S->>D: setvcp 0x16 0x18 0x1A
    D->>M: I2C 交易
    M-->>D: ack（交易完成）
    D-->>S: returncode 0
    Note over S,M: ack 不等於面板已套用
    S->>I: 觸發量測（指令待查證）
    I-->>S: xyY
    Note over S,I: 若在 commit 前量，得到舊 gain 與新 gain 的混合態
```

圖 2．`setvcp` 的應答層級只到匯流排，量測前必須等 FW commit 與光學穩態（自製）。

如果腳本在 commit 前就量，這一筆資料進訓練集就變成標籤噪聲。更麻煩的是，噪聲不是隨機的：它系統性偏向「前一個 gain」，模型會學到延遲造成的假相關，離線看起來有規律，上線完全沒用。

### 訓練端：分組切分與洩漏檢查

訓練程式碼的重點不在模型，而在兩件事：特徵白名單寫進 code，切分用面板批分組。

```python
# 依賴：scikit-learn、numpy。DDC/CI 部分透過 ddcutil CLI（指令形式見來源[^1]）
import numpy as np
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.model_selection import GroupKFold

FEATS = ["target_cct", "target_lum", "native_u", "native_v",
         "ambient_c", "panel_hours", "vcp_max_r", "vcp_max_g", "vcp_max_b"]

def train(df):
    # 硬性檢查：結果欄位不得出現在特徵
    assert not ({"iterations", "final_delta_e"} & set(FEATS))
    X = df[FEATS].to_numpy(float)
    y = df[["gain_r_final", "gain_g_final", "gain_b_final"]].to_numpy(float)
    groups = df["panel_batch_id"]          # 同批不得跨訓練與驗證
    scores = []
    for tr, va in GroupKFold(n_splits=5).split(X, y, groups):
        m = HistGradientBoostingRegressor(max_depth=4, learning_rate=0.06,
                                          max_iter=300, l2_regularization=1.0)
        m.fit(X[tr], y[tr])
        scores.append(np.mean(np.abs(m.predict(X[va]) - y[va])))   # MAE，單位 VCP step
    return m, float(np.mean(scores))
```

`GroupKFold` 這一行是整段程式的重點。同一片面板會被量很多次，隨機切分會讓同一片的資料同時出現在訓練與測試，離線誤差看起來很漂亮，上線就現形。用面板批號或生產日期分組，才是誠實的估計。另一個常見錯誤是只留成功案例：被 rework 的失敗紀錄常被人工剔掉，模型因此永遠沒見過「這批一開始就偏紅」的樣態，而那正是它最該處理的情況。

### 上線端：護欄與混合

模型是加速器，不是決策者。上線端的程式碼要把這件事寫死在結構裡。

```python
# 依賴：numpy。VCP 碼已查證[^2]；儀器呼叫為示意，實際指令對照自家 SDK（待查證）
import numpy as np

VCP_GAIN = {"r": 0x16, "g": 0x18, "b": 0x1A}   # MCCS Video gain R/G/B

class GainPrior:
    """把模型輸出夾在安全範圍，並與規則起點混合；任何異常都退回規則。"""
    def __init__(self, model, blend=0.6, min_gain=0, max_gain=255):
        self.model, self.blend = model, blend
        self.lo, self.hi = min_gain, max_gain          # 實務上由 getvcp 的 max 帶入

    def predict(self, feat, rule_gain):
        try:
            raw = self.model.predict([self._vector(feat)])[0]
        except Exception as e:                          # 模型檔損毀、特徵缺欄
            return rule_gain, False, f"model_error:{type(e).__name__}"

        out = {}
        for i, ch in enumerate("rgb"):
            # 混合：模型只負責往哪邊靠，不負責最終值
            v = self.blend * float(raw[i]) + (1 - self.blend) * rule_gain[ch]
            out[ch] = int(np.clip(round(v), self.lo, self.hi))

        # 三通道差距過大通常代表模型吃到異常特徵，直接退回規則（門檻示意）
        if max(out.values()) - min(out.values()) > 60:
            return rule_gain, False, "spread_guard"
        return out, True, "ok"

    @staticmethod
    def _vector(feat):
        keys = ["target_cct", "target_lum", "native_u", "native_v",
                "ambient_c", "panel_hours", "vcp_max_r", "vcp_max_g", "vcp_max_b"]
        return [float(feat[k]) for k in keys]
```

三個護欄各管一種失敗：`clip` 防超出機種範圍，混合比例防模型單獨決定最終值，三通道差距防特徵異常。最後還要有 kill switch：上線後監控殘差中位數與首次通過率（FPY），漂移超標就自動停用模型、回退固定起點加閉環修正，不需要改版 FW。

### FW 端：factory mode 的原子套用

模型再準，FW 不配合就量不準。量產 FW 為了畫質，通常對 gain 變更做平滑，避免 OSD 調整時畫面閃一下；同一支腳本在實驗室工程版跑得通，在量產版收斂曲線就變了。這是典型的量測系統被待測物內部行為污染。

解法是給校正站一個受控路徑：三通道一次原子套用、關閉平滑、commit 完成有狀態可讀。

```c
/* 示意地址，非實際晶片規格；實際位址請對照自家 scaler datasheet 與 NDA 文件 */
#define REG_WB_GAIN_R        0x5A20u
#define REG_WB_GAIN_G        0x5A22u
#define REG_WB_GAIN_B        0x5A24u
#define REG_WB_APPLY_TRIG    0x5A2Eu   /* 寫 1 觸發三通道同時 commit */
#define REG_WB_STATUS        0x5A2Fu   /* bit0: applied, bit1: busy */
#define REG_FACTORY_MODE     0x5B00u   /* bit7: 校正模式，僅 Factory Mode 可解鎖 */

static bool wb_factory_apply(const uint16_t g[3])
{
    if ((reg_read(REG_FACTORY_MODE) & 0x80u) == 0u)
        return false;                       /* 非校正模式：走一般平滑路徑 */

    /* 先寫 shadow，再一次觸發，避免 R/G/B 分三次生效造成中間色偏 */
    reg_write(REG_WB_GAIN_R, g[0]);
    reg_write(REG_WB_GAIN_G, g[1]);
    reg_write(REG_WB_GAIN_B, g[2]);
    reg_write(REG_WB_APPLY_TRIG, 1u);

    /* 有界等待：不要用無窮迴圈，產線最怕站點卡死 */
    for (uint32_t i = 0; i < 20000u; ++i) {   /* 迴圈次數示意，需依 MCU 時脈實測 */
        uint8_t st = reg_read(REG_WB_STATUS);
        if ((st & 0x01u) && !(st & 0x02u))
            return true;
    }
    return false;                            /* 逾時：上層回報 NACK，腳本重試或 rework */
}
```

三件事缺一不可：原子套用避免量到中間態，有界等待避免站點卡死，狀態可讀讓腳本不用瞎猜 sleep 多久。VCP 寫入要走同一條 fast path 的話，`0x16`、`0x18`、`0x1A` 在 factory mode 下必須直接生效，並且在 `0xB0`（Settings）被寫入時才落 NVRAM。這點各廠實作不同，屬待查證項，要對照自家 FW spec。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 廠的校正站，機種從 EVT 走到 MP 後，面板與背光開始分批交貨。腳本長年用固定起點 gain 全部 128，EVT 兩次迭代收斂，MP 之後常要三到五次，夜班站點偶爾震盪到保護上限被踢進 rework。

廠長把幾萬筆紀錄丟出來，要團隊訓練模型預測初始 gain。第一版離線評估看起來很好，特徵工程做了兩週，模型上線後迭代次數幾乎沒動。追下去發現三件事同時發生。

第一，腳本在 `setvcp` 回 0 之後立刻觸發量測。FW 在量產版對 gain 做了平滑，面板還沒套用新值，量到的是舊值與新值的混合態。這一筆被當成「初始量測」寫進訓練集，標籤本身就髒了。第二，失敗與 rework 的紀錄在匯出時被人工剔除，理由是「異常資料會影響模型」，結果模型只學過好走的路。第三，切分用隨機抽樣，同一片面板的量測被分到訓練與測試兩邊，離線誤差被低估。

修正不是換模型，是把資料管線補起來：FW 補 factory mode 的原子套用與 commit 狀態，腳本改成等 commit 再量、量測取中位數；匯出流程保留失敗樣本並標記失敗原因；切分改成依面板批分組。做完這些，模型才有資格談效益。之後要驗證，也只能用站點 A/B：同批面板、同班別、同期間，一邊固定起點、一邊模型起點，比 FPY 與迭代次數。沒有這組資料，任何改善幅度都是簡報數字。

## 新人避坑指南

1. 先修量測，再談模型。settle time、量測次數、DDC/CI 回讀驗證沒做好，模型只會把噪聲學得更快。
2. VCP 碼別再寫錯。白平衡增益是 `0x16`、`0x18`、`0x1A`；`0x62` 是喇叭音量[^2]。舊文件要一併更正，不然新舊腳本對不起來。
3. max 值用讀的，不要假設。`getvcp` 回傳的 max 才是這台螢幕的合法上限，寫死 100 會在 255 機種上截斷。
4. 特徵白名單寫進 code，並用 `assert` 擋掉結果欄位。這是防洩漏最便宜的手段，比事後檢查報告可靠。
5. 切分用 group，不用 random。以面板批號或生產日期分組，否則離線指標全部失真。
6. 模型輸出一定要過護欄。clip 到實測範圍、與規則起點混合、三通道差距過大就退回規則。
7. 保留 kill switch 與版本追溯。模型 hash、特徵清單 hash、FW build、gamma LUT 版本一起寫進 MES，客訴時才追得回這台是用哪一版模型校正的。
8. 失敗樣本要留。rework 與逾時的紀錄同樣進訓練集並標記原因，否則模型永遠沒見過最難的那批。
9. FW 校正模式走變更管制。fast path 只允許 factory mode 解鎖，量產後門要關，這件事走 ECR／ECN，不要口頭改。

## 思考題

同一條產線上有兩台螢幕，`getvcp 0x16` 一台回報 current 128、max 255，另一台回報 current 50、max 100。如果把兩台的 gain 值直接放進同一個回歸模型當標籤，會發生什麼事？你要怎麼改資料表示，才讓模型學到的是「相對於這台可調範圍的位置」而不是絕對數字？

<details>
<summary>提示</summary>

先想「gain 128 在 max 255 與 max 100 的機種上分別代表幾成的調變空間」，再想標籤正規化與特徵裡 `vcp_max_*` 的角色。另一個角度是分機種建模，但資料量會被切碎。
</details>

## 常見問題

### 站上只有幾千筆紀錄，做得起來嗎？

可以先做，但要用更保守的模型與更嚴的護欄。資料量少的時候，與其預測三個絕對 gain，不如預測「相對規則起點要往哪個方向偏、偏多少」，並把混合比例壓低，讓模型只微調起點。資料不足就先別上線，離線用分組切分看誤差是否穩定，比硬推一個模型安全。

### 模型預測不準，會不會比固定起點更慢？

會，所以才有混合與退回機制。混合比例讓最壞情況接近規則起點，三通道差距護欄與 kill switch 則處理特徵異常與分佈漂移。真正該怕的不是「模型不準」，而是「模型不準卻沒人知道」，所以殘差中位數與 FPY 必須持續監控，且要能自動停用。

### 為什麼不直接用強化學習或端到端控制？

產線要的是確定性與可追溯。端到端控制把決策權交給模型，出問題時很難在幾分鐘內解釋給廠長聽，也難寫進 8D。用模型預測起點、閉環負責收斂、護欄負責退場，責任邊界清楚，模型壞掉時站點還能照常運作。

### VCP 0x62 到底能不能調白平衡？

不行。`0x62` 在 MCCS 是 Audio speaker volume[^2]。白平衡走 `0x16`、`0x18`、`0x1A`。如果你的舊腳本寫 0x62 而且「看起來有反應」，那反應來自別的地方，值得回去查。

## 參考資料

[^1]: ddcutil Documentation，「Command Overview」（`detect`、`getvcp`、`setvcp`、`vcpinfo` 指令與 `--display`、`--bus` 選項），<https://www.ddcutil.com/commands/>（官方專案文件，2026-11-28 取得）。

[^2]: ddcutil Documentation，「ddcutil vcpinfo example」（VCP 碼清單與逐碼屬性：`0x10` Brightness、`0x12` Contrast、`0x16` Video gain: Red、`0x18` Video gain: Green、`0x1A` Video gain: Blue、`0x62` Audio speaker volume、`0xB0` Settings、`0x0C` Color temperature request），<https://www.ddcutil.com/vcpinfo_output/>（官方專案文件，2026-11-28 取得）。

[^3]: ddcutil Documentation，「Monitor Control Command Set」（VCP 編號 0..255、Continuous／Non-continuous／Table 三類、MCCS 版本沿革：2.0 2003-10、2.1 2005-05、2.2 2009-07、2.2a 2011-07），<https://www.ddcutil.com/mccs_background/>（官方專案文件，2026-11-28 取得）。

[^4]: VESA, Monitor Control Command Set (MCCS) Standard, Version 2.2a（2011-07）。需 VESA 會員或購買，本篇文章未取得全文；VCP 語意以 [^2][^3] 的公開整理為依據，正式欄位編碼請對照規格原文（待查證）。

Konica Minolta CA-410 的遠端指令與 SDK 介面、Chroma 2238 的 SCPI 指令集，以及各機種 VCP `0x16`／`0x18`／`0x1A` 的實際 max 與 FW commit 延遲，皆需對照原廠手冊或站點實測，本篇文章未給數字（待查證）。
