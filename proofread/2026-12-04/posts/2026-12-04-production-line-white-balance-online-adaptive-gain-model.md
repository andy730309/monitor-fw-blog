---
title: "產線白平衡校正收斂太慢？用歷史資料預測初始 RGB Gain，讓 DDC/CI 閉式校正少跑幾輪"
date: 2026-12-04
tags: [DDC/CI, 白平衡, 校正, Python, 自動化]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-04
---

## 前置知識

產線白平衡校正就像調音：每台顯示器出廠時，RGB Gain 預設都設成 100，但實際面板、背光、色溫目標的偏差是未知的。校正腳本必須從同一個起點開始，透過 DDC/CI 寫入 Gain、等待面板生效、用 CA-410 彩度計量測 xyY/色溫/ΔE，再算下一組 Gain，這樣迭代直到 ΔE 達標。如果每台都從 100 開始，誤差大的就要跑很多輪，產線 takt time 就會被卡住。

本篇核心是「線上自適應 Gain 修正模型」：利用歷史校正資料（序號、面板批次、背光型號、初始 ΔE、最終 Gain），為每台 DUT 預測一個更接近最終值的初始 Gain，減少迭代次數、提升首次通過率。英文術語第一次出現時括號解釋：DDC/CI（Display Data Channel Command Interface，顯示器控制命令介面）、VCP（VESA Feature Code，VESA 功能碼）、MCCS（Monitor Control Command Set，顯示器控制命令集）、SCPI（Standard Commands for Programmable Instruments，可程式化儀器標準指令集）、ΔE（顏色差異，color difference）。

## 技術核心

白平衡閉式校正的控制迴路由三段組成：DDC/CI 寫入 RGB Video Gain → 等待面板/OSD 生效 → CA-410 量測色度與色溫 → 計算 ΔE 與下一組 Gain。整塊地圖如下：

```mermaid
%% 圖：產線白平衡閉式校正與線上自適應初始 Gain 預測流程
flowchart LR
    A[歷史校正資料 JSONL] --> B[AdaptiveGainModel 預測初始 Gain]
    B --> C[DDC/CI setvcp 寫入 RGB Gain 0x14/0x16/0x18]
    C --> D[等待面板生效 settle]
    D --> E[CA-410 量測 xyY / 色溫 / ΔE]
    E --> F{ΔE <= 目標？}
    F -- 是 --> G[記錄最終 Gain、ΔE、迭代次數寫入歷史]
    F -- 否 --> H[比例修正 Gain，回到 C]
    H --> C
    style G fill:#9f6,stroke:#333
    style F fill:#f96,stroke:#333
```

技術核心分三個小節說明。

### VCP 碼與 DDC/CI 寫入

白平衡校正的控制變數是 RGB Video Gain。依 ddcutil 官方文件[^1]，VCP 0x10 為 Brightness，0x14 為 Video gain: Red，0x16 為 Video gain: Green，0x18 為 Video gain: Blue。ddcutil setvcp 預設會執行 getvcp 驗證寫入是否生效[^2]，getvcp 輸出格式為 `VCP <碼> <類型> <目前值> <最大值>`[^3]。

表 1．DDC/CI VCP 碼與白平衡相關欄位（示意，實機須以 getvcp 驗證）

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
|------|-----------|------|------|--------|
| 0x10 | 1 byte | Brightness | 背光亮度，已查證 | 50 |
| 0x14 | 1 byte | Video gain: Red | R 通道 Gain，已查證 | 100 |
| 0x16 | 1 byte | Video gain: Green | G 通道 Gain，已查證（實機可能不同） | 100 |
| 0x18 | 1 byte | Video gain: Blue | B 通道 Gain，已查證（實機可能不同） | 100 |
| 0x62 | 1 byte | Audio speaker volume / 白平衡？ | curriculum P4 標示白平衡，ddcutil/BenQ 顯示為 Audio Volume，待查證 | 待查證 |

> **注意**：VCP 0x62 在 curriculum P4 line 145 標示為白平衡，但 ddcutil 官方文件與 BenQ MCCS 2.2 參考將其記錄為 Audio Volume。必須針對目標機種以 getvcp/setvcp 實機驗證，不可直接用於白平衡寫入[^4]。

Python 示意程式碼（DDC/CI 寫入與驗證，ddcutil 行為已查證，Scaler 暫存器地址為示意）：

```python
# VCP 碼：已查證來源 ddcutil 官方文件 colormgt
VCP_VIDEO_GAIN_RED = 0x14
VCP_VIDEO_GAIN_GREEN = 0x16
VCP_VIDEO_GAIN_BLUE = 0x18
# VCP_WHITE_BALANCE = 0x62  # 待查證：curriculum 與 ddcutil 有出入

# Scaler 暫存器地址：以下為示意，非實際 RTD/Novatek/MStar 規格
SCALER_REG_DDC_CI_CTRL = 0x1234  # 示意地址，非實際晶片規格
SCALER_REG_VCP_WRITE = 0x1238    # 示意地址，非實際晶片規格

def ddcutil_setvcp(bus, vcp_code, value, retries=3, timeout_s=1.0):
    """透過 ddcutil 寫入 VCP 並自動 getvcp 驗證（ddcutil 預設行為，已查證）。"""
    for attempt in range(retries):
        try:
            result = subprocess.run(
                ["ddcutil", "--bus", str(bus), "setvcp",
                 hex(vcp_code), str(value), "--noverify"],
                capture_output=True, text=True, timeout=timeout_s
            )
            if result.returncode == 0:
                if ddcutil_verify(bus, vcp_code, value):
                    return True
        except (subprocess.TimeoutExpired, FileNotFoundError):
            pass
        time.sleep(0.2 * (attempt + 1))
    return False
```

### 線上自適應 Gain 修正模型

AdaptiveGainModel 從 JSONL 歷史紀錄中讀取同機種、同面板批次、同背光型號的校正結果，以加權平均作為初始 Gain 預測。權重隨時間與 ΔE 衰減：越新、ΔE 越小的紀錄權重越高。無相關紀錄時回退出廠預設 100。

權重公式（個人經驗推論，非規格定義）：

w = 1 / (1 + age_days / 30) × 1 / (1 + delta_e)

其中 age_days 為紀錄與現在的天數差，delta_e 為該紀錄的最終 ΔE。預測值為加權平均，並 clamp 到 0–255 範圍。

```python
class AdaptiveGainModel:
    def __init__(self, history_path="/var/lib/monitor-fw/calibration_history.jsonl"):
        self.history_path = history_path
        self.records = []
        self._load_history()

    def predict_initial_gain(self, panel_batch, backlight_model, color_temp_k):
        candidates = [
            r for r in self.records
            if r.get("panel_batch") == panel_batch
            and r.get("backlight_model") == backlight_model
            and abs(r.get("color_temp_k", color_temp_k) - color_temp_k) <= 500
        ]
        if not candidates:
            return {"red": 100, "green": 100, "blue": 100}
        # ... 加權平均計算，clamp 到 0-255
```

### 校正主流程

calibrate_white_balance 的主流程：自適應初始 Gain → 設定 Chroma 2238 白色全場圖案 → 閉式迭代（DDC/CI 寫入 → settle → CA-410 量測 → 計算 ΔE → 修正 Gain）→ 記錄歷史。每次迭代最多 max_iterations 輪，ΔE 達標則 PASS，否則 FAIL。

> **待查證**：CA-410 與 Chroma 2238 的 SCPI 指令集未取得公開手冊（Chroma 需 MyChroma 登入，Konica Minolta 公開文件未取得），程式碼中的 SCPI 指令為示意，非實際規格。DDC/CI 寫入後面板生效所需等待時間為業界慣例，無公開規格頁碼。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠 ODM 客戶在 DVT 階段反映：產線白平衡校正站的 RGB Gain 收斂過慢，單台 DUT 平均校正時間超過 takt time 目標，導致 UPH 下降。根本原因是每台顯示器出廠預設 Gain 固定為 100，與實際面板、背光、色溫目標的偏差未知，校正腳本必須從同一起點開始迭代，白平衡誤差 ΔE 大時需要多次 DDC/CI 寫入 Gain + CA-410 量測才能收斂。

客訴焦點在於：如何利用歷史校正資料，為每台 DUT 預測更接近最終值的初始 Gain，減少迭代次數、提升首次通過率。

## 新人避坑指南

1. **VCP 碼不要猜**：0x62 在 MCCS 2.2a 是 Audio speaker volume，不是白平衡。白平衡標準碼為 0x14/0x16/0x18（R/G/B Video Gain），但實機對應須以 getvcp 驗證，ddcutil colormgt 與實際輸出可能有出入。
2. **DDC/CI ack ≠ 執行完成**：setvcp 回 ACK 只代表匯流排層收到，面板/OSD 未必已套用。寫入後需 getvcp 驗證，部分機種還需發送 Save Current Settings (SCS) 才能持久化。
3. **儀器指令是黑盒**：CA-410 與 Chroma 2238 的 SCPI 指令集需廠商手冊，未取得前一律標示「待查證」，不可把示意指令當真實規格寫進量產腳本。
4. **初始 Gain 預測不是萬靈藥**：歷史資料若沒依面板批次、背光型號分組，會跑進洩漏（data leakage）陷阱；模型只當起跑點加速器，收斂門檻仍須大於 CA-410 儀器精度（±0.002 級，待查證）。

## 思考題

ddcutil getvcp 實際輸出曾顯示 0x16=Red、0x18=Green、0x1a=Blue，與 colormgt 文件的 0x14/0x16/0x18 有出入。你應該查哪份文件來確認目標機種的真實對應？

<details>
<summary>參考方向（點開才看）</summary>
先以 ddcutil capabilities 與 getvcp 讀取目標機種實際 VCP 定義，再以 setvcp 寫入後 getvcp 回讀驗證；ddcutil FAQ 說明 capabilities 字串常不準確，實機以 getvcp/setvcp 測試為準。
</details>

## 常見問題

### DDC/CI 寫入 Gain 後，CA-410 量測值沒變怎麼辦？

可能是面板/OSD 尚未生效，或 DDC/CI ack 只到匯流排層。建議寫入後加 settle 等待（建議 0.2–0.5 秒，實機標定）並 getvcp 回讀驗證；部分機種需發送 SCS 持久化。

### 初始 Gain 預測準不準？

準與否取決於歷史資料是否依面板批次、背光型號、色溫分組，以及權重是否隨時間與 ΔE 衰減。無相關紀錄時回退出廠預設 100，模型只當起跑點加速器，不保證一次收斂。

### 為什麼不直接用高斯-牛頓閉式解？

閉式解收斂快但對初始點敏感，低灰階易震盪。線上自適應模型先給一個好的起點，再配合簡單比例修正或高斯-牛頓，可兼顧收斂速度與穩定性（見 P4 line 150 進階 topic）。

## 參考資料

[^1]: ddcutil 官方文件，Color Management（VCP 碼：0x10 Brightness、0x14 Video gain: Red、0x16 Video gain: Green、0x18 Video gain: Blue）：https://www.ddcutil.com/colormgt （ddcutil 文件，未標註 PDF 頁碼）
[^2]: ddcutil 官方文件，setvcp 指令（預設 getvcp 驗證寫入結果、--noverify 選項）：https://www.ddcutil.com/command_setvcp （ddcutil 文件，未標註 PDF 頁碼）
[^3]: ddcutil 官方文件，getvcp 指令（輸出格式 VCP <code> <type> <cur> <max>）：https://www.ddcutil.com/command_getvcp （ddcutil 文件，未標註 PDF 頁碼）
[^4]: ddcutil 官方文件，FAQ（capabilities 字串常不準確、部分機種需 SCS 才能生效）：https://www.ddcutil.com/faq （ddcutil 文件，未標註 PDF 頁碼）
[^5]: 本地知識庫 knowledge/curriculum.md，P4 區塊 line 145 與 line 162（本地筆記，非規格 PDF）
[^6]: GitHub，ArtrixTech/Monitor-DDC-CI-Python，vcp_code.py（第三方程式碼，非官方規格）：https://github.com/ArtrixTech/Monitor-DDC-CI-Python/blob/master/vcp_code.py
[^7]: Hatteland Technology，Operation Advanced (DDC/CI) Control Overview（DDC/CI I2C 封包語法範例）：https://www.hattelandtechnology.com/hubfs/pdf/documentation/ind100064-52_rev01.pdf （PDF，未標註頁碼）
[^8]: Chroma ATE Inc. 官方網站（Chroma 2238 手冊在 manual.chromaate.com 需 MyChroma 登入，未取得公開指令集）：https://www.chromaate.com/ （官方網站，未標註頁碼）
