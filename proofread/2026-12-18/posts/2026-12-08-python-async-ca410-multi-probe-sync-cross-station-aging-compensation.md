---
title: "CA-410 多探頭校正站老是跨站色偏？Python 非同步量測、跨站一致性與探頭老化補償一次講清"
date: 2026-12-08
tags: [asyncio, CA-410, 產線校正, CCMX, 老化補償]
level: advanced
prerequisites: ["Python 非同步三路管線：Chroma 2238、CA-410、DDC/CI 並行測試與背壓控制", "Colorimeter vs spectroradiometer、CCMX/CCSS 修正"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-08
---

## 前置知識

先講三個會被搞混的東西，因為校正站出問題時，十次有八次是這三件事沒分清楚（個人經驗推論）。

第一個是「非同步」跟「比較快」不是同一件事。`asyncio` 的賣點不是把單一指令變快，而是當你在等一支探頭積分、等一台訊號產生器換圖、等 DDC/CI 回 ACK 的時候，讓事件迴圈去做別的事。你可以把它想成產線上一個很會排隊的領班：他自己不做量測，但他知道哪台儀器現在有空、哪台還在忙，於是把等待時間疊起來用，而不是站在一台儀器前面發呆。

第二個是「色度計（colorimeter）」跟「光譜儀（spectroradiometer）」量的東西不一樣。CA-410 這類色度計靠內部濾片把光譜積分成 XYZ，速度快、適合產線；但它對「非典型光譜」會有系統性偏差，特別是廣色域面板的窄頻 primary。CCMX 是一組「特定色度計＋特定顯示器類型」的修正矩陣，CCSS 則是針對某個顯示器光譜給出的修正光譜集，可以套用到多支同型號色度計[^4][^5]。搞不清楚這兩個，跨站一致性就永遠對不上。

第三個是「探頭老化」不是玄學。色度計的光學濾鏡與感測器會隨使用時間、溫度、濕度慢慢改變響應，最常見的是藍通道相對靈敏度往下掉，於是同一塊面板量出來的色溫會愈量愈高。這條漂移曲線如果沒有線上補償，就只能靠半年送一次原廠校正，中間全靠運氣。

> **提示**
> 本文的數字除非標明來源，其餘都是示意值，用來說明方法與量級，不是拿來當驗收門檻。真正門檻要對照自家內規與客戶規格。

## 技術核心

先給一句定義：多探頭同步量測，是把「每一支探頭各自的查詢－回應交易」拆成獨立任務，交給同一個事件迴圈並行等待，再用共享的背壓與鎖把它們的資源衝突管住；跨站一致性與老化補償則是在量測值進入 MES 之前，先做兩層修正。

圖 1 是整個校正站的資料流。三站、每站兩支探頭（中心點＋角落），共享同一個事件迴圈與 MES 出口。

```mermaid
%% 圖：CA-410 多探頭校正站資料流
flowchart LR
    A[Chroma 2238 送測試圖] --> B[DUT 面板]
    B --> C1[CA-410 中心探頭]
    B --> C2[CA-410 角落探頭]
    C1 --> D[asyncio 量測協調器]
    C2 --> D
    D --> E[老化補償]
    E --> F[跨站一致性校驗]
    F -->|超標| G[標記 rework／重算 CCMX]
    F -->|通過| H[DDC/CI 寫入與 MES]
```

### 一、整體架構：三層責任切開

把系統切成三層，比把所有邏輯塞進一支 `main()` 好維護得多。

表 1．校正站三層責任（示意）

| 層 | 元件 | 責任 | 關鍵 API |
| --- | --- | --- | --- |
| 驅動層 | `CA410AsyncDriver` | 單一探頭的連線、指令、逾時 | `asyncio.open_connection`、`wait_for` |
| 協調層 | `MultiProbeOrchestrator` | 並行觸發、背壓、重試、收集結果 | `TaskGroup`、`Semaphore`、`Queue` |
| 治理層 | `ConsistencyManager`、`AgingModel` | 跨站比對、老化修正、CCMX 建議 | 純函式與資料模型 |

驅動層只管「這支探頭怎麼講話」，協調層只管「誰先誰後、同時幾個」，治理層只管「量到的數字要不要修、修完合不合格」。三層分開，之後換儀器或改門檻都不會牽一髮動全身。

### 二、為什麼用 asyncio，而不是 sleep 或 threading

CA-410 這類量測走的是「送一個查詢、等一個回應」的模型，單次交易幾十到幾百毫秒，低亮度時積分時間還會拉到秒級。如果你用 `time.sleep()` 或同步 `readline()` 等，六支探頭串起來就是 Σ(等待)，時間完全疊不起來。

用 `threading` 也不是不行，但序列埠是共用資源，執行緒一多就要處理鎖競爭與 GIL 下的排程抖動，除錯起來很痛。`asyncio` 是單執行緒事件迴圈，每支探頭一個 `Lock` 保護自己的序列存取，跨探頭之間用 `Semaphore` 限制同時連線數，避免 USB 控制器被塞爆[^1][^2]。

三個關鍵原語要記住：

1. `asyncio.TaskGroup`：把多個任務綁成一個結構化群組，任何一個拋錯都會被收斂，不會留下孤兒任務[^1]。
2. `asyncio.Semaphore`：限制同時進行的連線數，例如 `max_concurrent=4`，對 USB 匯流排是一種背壓。
3. `asyncio.wait_for`：給每個交易硬性逾時，超時就重建連線，不要讓一支探頭卡死整站。

> **注意**
> 每個驅動實例要有自己的 `Lock`，不要用全域一把鎖。全域鎖會讓六支探頭退化成完全串行，等於白做非同步。

### 三、協調器骨架

下面這段是骨架，指令字串與參數都是示意，實際請以 Konica Minolta 通訊規格為準（完整手冊需登入，待查證）。

```python
import asyncio
import time
from dataclasses import dataclass

# 示意：量測結果資料模型
@dataclass
class Measurement:
    probe_serial: str
    xyz_raw: tuple
    xyz_corrected: tuple
    timestamp: float

class Orchestrator:
    def __init__(self, probes, max_concurrent=4):
        self.probes = probes
        self.sem = asyncio.Semaphore(max_concurrent)
        self.results = asyncio.Queue()

    async def measure_one(self, driver, probe):
        async with self.sem:                    # 背壓：限制同時連線
            try:
                xyz = await asyncio.wait_for(
                    driver.measure_color(), timeout=15.0
                )
            except asyncio.TimeoutError:
                await driver.reconnect()         # 示意：逾時就重建
                return
            kx, ky, kz = probe.aging.correction_factors(time.time())
            corrected = (xyz[0] * kx, xyz[1] * ky, xyz[2] * kz)
            await self.results.put(
                Measurement(probe.serial, xyz, corrected, time.time())
            )

    async def measure_all(self):
        async with asyncio.TaskGroup() as tg:    # 結構化並發
            for probe in self.probes:
                tg.create_task(self.measure_one(probe.driver, probe))
        out = []
        while not self.results.empty():
            out.append(await self.results.get())
        return out
```

這裡示範的是「先量、後補償、再入列」。要注意 `reconnect()` 只是示意，真實情況要先 drain 掉殘留位元組再重建，否則下一筆查詢會吃到上一筆的回應，這在產線上是很常見的假資料來源（個人經驗推論）。示意，回傳值未檢查，待查證，不可照抄。

### 四、跨站一致性：CCMX/CCSS 與參考光源驗證

跨站一致性不是「三站量同一台 DUT 數字要一樣」這麼粗暴，因為三站量的是不同台 DUT。真正的做法是每班先用同一個參考光源（例如參考級光譜儀或標準燈箱）驗一次探頭，得到每支探頭對標準光源的偏差，再看站與站之間的偏差有沒有超過內規。

表 2．跨站一致性門檻（示意，非驗收值）

| 指標 | 意義 | 示意門檻 | 超標處置 |
| --- | --- | --- | --- |
| ΔE\*00 | 量測值與參考光源的色差 | 0.5 以內 | 標記重算 CCMX |
| ΔCCT | 色溫差 | 50 K 以內 | 檢查探頭與光源 |
| 站間最大 ΔE\*00 | 任兩站偏差 | 0.5 以內 | 全站複驗 |

CCMX 與 CCSS 的差別要再強調一次：CCMX 綁「這支色度計＋這台顯示器」，換一台顯示器就要重做；CCSS 綁「這台顯示器的光譜」，同型號的多支色度計可以共用[^4]。產線上如果每個 SKU 的面板光譜差異大，至少每個面板家族要有一份 CCSS，不然同一支探頭在不同面板上會有不同偏差。

> **提示**
> 門檻要訂在儀器精度之上（個人經驗推論）。原文用「如果 CA-410 的重複性本身就有 ±0.002 等級的波動」來比較 ΔE\*00 門檻。±0.002 沒有手冊頁碼，也沒說它和 ΔE\*00 是不是同一尺度（待查證），不要當成 CA-410 的規格重複性。

### 五、探頭老化補償模型

老化補償的核心是一個很樸素的假設：響應隨累積使用量單調衰減，最後停在一個殘留比例。用指數衰減描述：

R(t) = C + (1 − C) · exp(−λ · t)

其中 `t` 是累積使用時間或曝光劑量，`C` 是長期殘留響應比例（0 到 1），`λ` 是衰減速率。量測時用倒數修正：`X_corrected = X_measured / R(t)`，Y、Z 各一條曲線。

這段有三個實務重點：

1. 每支探頭各自一組參數。用同一組 λ、C 套六支探頭，等於假設它們老化一樣快，這在現場多半不成立（個人經驗推論）。
2. 參數要能更新。用每班的參考光源驗證資料做非線性擬合，把 λ、C 寫回探頭對應的資料庫紀錄。
3. 模型是「趨勢修正」，不是「校正替代」。它只能補系統性漂移，不能補碰撞、髒污造成的突變，所以參考光源驗證不能省。

```python
import math

def correction_factor(model, now):
    # R(t) = C + (1-C) * exp(-lambda * t)，修正係數取倒數
    dt = now - model.last_calibration_ts
    r = model.C + (1.0 - model.C) * math.exp(-model.lambda_ * dt)
    return 1.0 / r
```

`λ`、`C` 的實際值要來自原廠壽命資料或自家長期實測，不能照抄本文的示意值（個人經驗推論）。CA-410 官方公開頁面只提供量測規格與介面概要，老化曲線屬於服務手冊範疇[^7]。

### 六、把三段接起來的產線循環

圖 2 是一次單站循環的時序。重點是「驗證在前、量測在中、寫入在後」，任何一段超時都不應該讓後面的步驟帶著錯的資料往下跑。

```mermaid
%% 圖：單站校正循環時序
sequenceDiagram
    participant H as 站控主機
    participant R as 參考光源
    participant P as CA-410
    participant D as DUT
    H->>R: 每班參考光源驗證
    P->>R: 量測 XYZ
    P-->>H: ΔE00 / ΔCCT
    H->>D: Chroma 送白點測試圖
    P->>D: 多探頭同步量測
    P-->>H: 老化補償後 XYZ
    H->>D: DDC/CI 寫入 gain
    H->>H: 跨站校驗 + MES
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某產線部署三站、每站兩支 CA-410，目標 UPH 一千二百台、takt 三秒。客訴來了：同機型不同批次，客戶肉眼就看得出色溫不一樣。8D 追下去，三個現象同時存在。

第一個現象是單台校正時間壓不下來。原本腳本用同步方式輪詢六支探頭，低亮度量測積分要兩到五秒，雙探頭串行就超過六秒，整個 takt 被拖垮。工程師以為是探頭太慢，其實是「等待沒有重疊」。

第二個現象是三站之間的 ΔE\*00 在 0.8 到 1.5 之間跳，超過內規 0.5。上文表 2 已把 0.5 標成示意門檻，不是驗收值；這段是情境模擬。查下來，三站根本沒有針對各自面板光譜做 CCMX/CCSS，全部用出廠預設矩陣，等於三站在用三把不同的尺量同一件事。

第三個現象最陰。同一支探頭，半年前量 D65 很準，半年後同一塊面板量出來色溫高了 150 到 300 K，而且藍通道偏得最明顯。現場沒有線上補償，只能等半年送校。這段期間出貨的機器，等於帶著一個慢慢擴大的系統性偏移。

修正的方向不是「把重試次數調大」，而是三件事一起做：把量測改成非同步並行；每班用參考光源驗證並建立跨站基準；把老化模型接進量測路徑，量測值先修正再進 MES。上線後 takt 從六秒級降到三秒級（受限於最慢那支探頭的積分時間），跨站 ΔE\*00 收斂到內規內，老化造成的色溫漂移也被壓住。

## 新人避坑指南

第一，不要把 CA-410 當成通用 SCPI 儀器。它走的是 Konica Minolta 與 CA-210/310 相容的專有指令集，網路上很多範例把它包成 SCPI 只是抽象層的寫法，實際指令與回應格式要看原廠通訊規格，而完整手冊多半要登入或 NDA[^7]。程式碼裡凡是標「示意」的指令字串，都不要直接搬進產線。

第二，全域鎖是效能殺手。非同步的價值在於讓多支探頭同時等，如果你用一把全域鎖包住所有序列存取，就退化成串行。正確做法是每支探頭一把鎖，跨探頭用 Semaphore 控制同時連線數。

第三，逾時之後要重建連線，不是原地重送。序列埠一旦時序錯位，殘留位元組會讓下一筆查詢吃到上一筆的回應，量到的其實是舊資料。先 drain、再重建、再驗身分，比盲目重試可靠。

第四，CCMX 與 CCSS 不要混用。CCMX 綁色度計加顯示器，CCSS 綁顯示器光譜可共用；同一支探頭在不同面板家族上，偏差不會一樣[^4][^5]。

第五，老化模型要分通道、分探頭。藍通道多半衰減最快（個人經驗推論），用單一 λ 套 XYZ 會讓修正後的色偏更難抓。參數要能從驗證資料回饋更新，而不是寫死。

第六，門檻要對齊真實精度。ΔE\*00 或 ΔCCT 的門檻若訂得比儀器重複性還嚴，你量到的只是雜訊。先用參考光源量個幾十次，看分布，再決定門檻。

## 思考題

假設你有六支同型號 CA-410，用了半年，只有其中兩支的藍通道明顯偏移。你要怎麼設計一套流程，在不停止產線的前提下，把這兩支的老化參數估出來並套用到量測路徑？提示：想想參考光源驗證的頻率、資料要存哪裡、以及「什麼情況下應該拒絕相信模型、直接送校」。

## 常見問題

### asyncio 跟 threading 在這類校正站，哪個比較適合？

如果你的工作大部分時間在等 I/O（等探頭積分、等序列埠回應、等網路），`asyncio` 比較好管（個人經驗推論），因為它是單執行緒、沒有 GIL 下的鎖競爭，除錯也比較單純。但如果你的工作有大量 CPU 運算（例如即時影像處理），那要另外切 process 或丟到背景服務，`asyncio` 不會幫你加速 CPU 段。

### CCMX 跟 CCSS 到底什麼時候用哪個？

CCMX 是「這支色度計對這台顯示器」的修正矩陣，適合單機或小量、顯示器種類固定的情境；CCSS 是「這台顯示器的光譜」修正集，適合同型號多支色度計共用。產線上如果面板光譜差異大，優先用 CCSS 把面板家族分開，再用 CCMX 補個別探頭的殘差[^4][^5]。

### 老化補償的參數要從哪裡來？

最理想是原廠壽命測試報告，但多半拿不到（個人經驗推論）。實務上靠自家每班或每日的參考光源驗證資料，累積足夠點數後做非線性擬合。初期可以先用保守的預設值，並把「模型不確定度」當成門檻的一部分，等資料多了再收斂。

### 為什麼不能只用出廠校正就好？

出廠校正只保證「出廠那一刻」的準確度，無法反映之後的濾鏡老化、環境變化與碰撞。跨站一致性尤其如此：三支探頭即使出廠都合格，各自老化速度不同，用久了站與站之間就會出現系統性偏差。

## 參考資料

[^1]: Python 官方文件，Coroutines and Tasks（`asyncio.TaskGroup`、`wait_for`），https://docs.python.org/3/library/asyncio-task.html （官方）。
[^2]: Python 官方文件，Synchronization Primitives（`Lock`、`Semaphore`），https://docs.python.org/3/library/asyncio-sync.html （官方）。
[^3]: Python 官方文件，Streams（`open_connection`、`StreamReader`、`StreamWriter`），https://docs.python.org/3/library/asyncio-stream.html （官方）。
[^4]: ArgyllCMS 官方文件，ccxxmake（CCMX/CCSS 建立），https://argyllcms.com/doc/ccxxmake.html （官方）。
[^5]: ArgyllCMS 官方文件，Instruments（儀器通訊與修正檔），https://argyllcms.com/doc/instruments.html （官方）。
[^6]: VESA MCCS Standard v3.0，VCP 控制碼定義（完整規格需會員），https://www.vesa.org/vesa-standards/ （官方）。
[^7]: Konica Minolta CA-410 產品頁（量測範圍、精度、介面概要；完整通訊與服務手冊需登入），https://instrumentation.konicaminolta.com/products/color-measurement/color-analyzers/ca-410 （官方）。
[^8]: CIE 15:2018 Colorimetry（CIEDE2000 與 CCT 計算標準方法，付費規格），https://cie.co.at/publications/colorimetry-4th-edition （官方）。
[^9]: JETI specbos 1211 產品規格（參考級光譜儀不確定度與重複性），https://www.jeti.com/products/specbos-1211/ （官方）。
[^10]: Python IVI 專案（儀器驅動抽象層與 VXI-11/USBTMC 通訊架構參考），https://github.com/python-ivi/python-ivi （非官方開源）。
