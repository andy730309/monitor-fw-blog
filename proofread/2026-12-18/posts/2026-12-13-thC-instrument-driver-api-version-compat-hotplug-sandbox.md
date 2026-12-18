---
title: "儀器驅動升一版，整批 300 台 ΔE 全超標？插件抽象層的版本、身分與故障邊界三個坑"
date: 2026-12-13
tags: [pytest, entry points, PEP 440, DDC/CI, CA-410, 校正站, 沙箱]
level: advanced
prerequisites: ["Python 自動化腳本整合 Chroma 2238 SCPI 與 CA-410", "ddcutil 與 DDC/CI 自動化 regression", "校正腳本異常處理：bus 衝突、儀器斷線與 pattern 切換失敗"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-13
---

## 前置知識

校正站像一間檢驗室。Chroma 2238 是出題目的機器，CA-410 是量數值的探頭，待測顯示器（DUT）是躺在上面的病人，pytest 是那份跑流程的檢驗單。儀器驅動插件（instrument driver plugin）就是試管架上的轉接頭：換一家廠牌的探頭，只要換轉接頭，檢驗單不必重寫。

問題在於，轉接頭這件事被講得太輕鬆。真正會咬人的地方有三個，而且它們常常被混成同一個字：「版本」。

第一個是版號。PEP 440 管的是套件發行體（distribution）的版號怎麼寫、怎麼排序，它不管你這個套件裡的函式簽章長什麼樣、回傳的欄位順序有沒有變。原廠在 release note 寫「相容」，講的多半是「import 不會炸」，不是「資料可以照舊解讀」（個人經驗推論）。

第二個是身分。VISA resource string 或 `/dev/i2c-N` 描述的是「現在怎麼走到它」，不是「它是誰」。拔插一次，位址就換；同一個位址也可能被另一台同型儀器接手。校正資料要綁序號，不是綁位址。

第三個是故障域（fault domain）。用 entry point 動態載入，只代表「找得到、載得進來」。同一個 Python interpreter 裡的插件共享 `sys.modules`、logging handler、signal handler、file descriptor 與全域鎖。一支插件 blocking 或直接 `sys.exit()`，整個 pytest session 陪葬。把這件事叫「插件隔離」，等於把同一間病房的兩個人說成負壓隔離。

這篇要處理的是抽象層上線之後的維運契約：怎麼宣告版本、怎麼確認身分、怎麼把故障關在一個格子裡。

## 技術核心

先把定義講清楚：儀器驅動的抽象層契約由三件事組成——host 能不能載入它（介面層級）、量回來的數字怎麼解讀（資料 schema）、它壞掉時會拖垮多少東西（故障域）。三件事分開管，才有機會在載入階段就把壞插件擋在門外。

載入與對帳的順序如下。注意它是一條 fail-closed 的路：驗不過就不進校正流程，而不是印個 warning 繼續跑。

```mermaid
%% 圖：校正循環的驅動載入與儀器對帳
flowchart TD
    A[站台啟動] --> B[掃 entry points]
    B --> C[manifest 契約檢查]
    C -->|api_level 或 schema 不符| D[拒絕載入並記錄]
    C -->|通過| E[開 session]
    E --> F[以序號對帳 reconcile]
    F -->|序號缺席| G[該站 fail-closed]
    F -->|全部到齊| H[量測與寫入]
    H --> I{下一循環}
    I -->|是| F
    I -->|否| J[收工並上傳 MES]
```

圖 1．載入只做契約檢查，量測前才對帳；兩者分開，壞插件就不會在量到一半時才現形

### 三層版本：套件版號、介面層級、資料 schema

最常見的錯誤是用一個欄位管三件事。表 1 是拆開之後的樣子。

表 1．驅動 manifest 的三層版本（示意）

| 層 | 欄位 | 用途 | 變更規則 |
|---|---|---|---|
| 套件版號 | `driver_version`（PEP 440） | 安裝、排序、記錄、回滾 | 任何程式碼變更都進版 |
| 介面契約 | `api_level`（整數） | 決定 host 能不能載入 | 簽章或生命週期改變才加一 |
| 資料 schema | `schema_id` 加單位表 | 決定量測值能不能互相比較 | 欄位順序、單位、正負號約定改變就換 id |

PEP 440 的 compatible release 子句只保證「同一個前綴」：`~=2.2` 等價於 `>=2.2, ==2.*`，`~=1.4.5` 等價於 `>=1.4.5, ==1.4.*`[^2]。它從頭到尾沒保證函式簽章、回傳欄位順序或單位。拿字串比大小更糟，因為 PEP 440 的排序包含前釋出（pre-release）與後釋出（post-release），`1.0rc1 < 1.0 < 1.0.post1`，字串排序會給出完全不同的答案[^2]。

產線站台自己 hotfix 原廠驅動時，適合用 local version label，例如 `2.4.0+lineA.1`。PEP 440 的 local version identifier 就是給「與上游 API／ABI 相容的下游修補版」用的[^2]；公開索引不收帶 local label 的版本這件事，屬 PyPI 上傳政策，本回合未取得原文（待查證）。

```python
# 示意程式碼：契約檢查，非特定廠商 SDK
from __future__ import annotations

from dataclasses import dataclass
from packaging.version import Version, InvalidVersion

HOST_API_LEVEL = 2
HOST_SCHEMA = "xyY.v2"          # 欄位順序與單位定義在 schema 文件裡

class DriverRejected(Exception):
    pass

@dataclass(frozen=True)
class DriverManifest:
    name: str
    driver_version: str          # 只用來排序與記錄，不用來判斷相容
    api_level: int               # 真正的相容開關
    schema_id: str
    units: dict[str, str]        # {"X": "cd/m2", "Y": "cd/m2", "x": "1", "y": "1"}

    def validate(self) -> None:
        if self.api_level != HOST_API_LEVEL:
            raise DriverRejected(f"{self.name}: api_level={self.api_level}")
        if self.schema_id != HOST_SCHEMA:
            raise DriverRejected(f"{self.name}: schema={self.schema_id}")
        try:
            Version(self.driver_version)
        except InvalidVersion as exc:
            raise DriverRejected(f"{self.name}: 非 PEP 440 版號") from exc
```

`api_level` 用整數而不是版號，理由是刻意不讓 minor 版號升級自動放行。原廠從 2.3.1 升到 2.4.0，必須明確宣告 api_level 沒變；沒宣告就當不相容。這在產線上會痛一次，但只痛在導入當天，不會痛在 300 台已經校正完的夜班。

另外提醒一件事：不要用 `==2.4.0` 去 pin 整條產線。PEP 440 說明嚴格等號主要用於可重現的應用部署，不建議用在會被安全修補的相依上[^2]。實務上讓 lock file 鎖住整組相依，manifest 只負責契約檢查。

### entry point 是發現契約，不是行為契約

PyPA 的 entry points 規格定義得很具體：`entry_points.txt` 放在 `*.dist-info` 目錄，INI 格式，一個 entry point 由 group、name、object reference 三個必要屬性組成，name 區分大小寫；規格還特別提醒 `configparser` 預設不分大小寫，讀取時要自行覆寫 `optionxform`[^1]。

這段規格保證的是「找得到、載得進來」。原廠把 `ca410.driver:Colorimeter` 改名成 `ca410.driver:Device`，你只會得到 `ImportError` 或 `AttributeError`；把方法簽章改掉，你連錯都不會報，直到量測值不合理。

```python
# 示意程式碼：entry point 探索；group 名稱依 PyPA 建議以自有專案名開頭
from importlib.metadata import entry_points

GROUP = "monitorfw.idal.drivers"

def discover_drivers(group: str = GROUP) -> dict[str, object]:
    eps = entry_points(group=group)      # 3.12 起一律回傳 EntryPoints
    chosen: dict[str, object] = {}
    rejected: list[str] = []

    # 排序讓每次啟動的載入順序一致，log 才可 diff
    for ep in sorted(eps, key=lambda e: (e.name, e.value)):
        if ep.name in chosen:
            # 兩個 distribution 宣告同名 driver：不猜，記錄後跳過
            rejected.append(f"duplicate {ep.name} from {ep.value}")
            continue
        try:
            obj = ep.load()              # 只載入模組與屬性，不做 I/O
            manifest = getattr(obj, "MANIFEST", None)
            if manifest is None:
                raise DriverRejected(f"{ep.name}: 沒有 MANIFEST")
            manifest.validate()
        except Exception as exc:         # 單支插件失敗不影響其他站點
            rejected.append(f"{ep.name}: {exc!r}")
            continue
        chosen[ep.name] = obj

    for line in rejected:
        print(f"[driver-rejected] {line}")   # 產線模式：這裡要讓站點停，不是印完繼續
    return chosen
```

`ep.load()` 只做 import 與 `getattr`，不要在 module 頂層開連線、讀檔案、跑 `*IDN?`。把「載入」與「連線」分開，才有機會在載入階段擋掉壞插件，而不是量到一半才炸。

還有兩個容易踩的細節。`importlib.metadata` 文件明講，不同的 `Distribution` 實例即使指向同一個已安裝套件，目前也不相等[^3]，拿它當 dict key 去重會直接 miss，所以上面的去重是用 entry point 的 name。另外 Python 3.12 起 `entry_points()` 一律回傳 `EntryPoints` 物件，早期可選（selectable）介面在舊程式碼裡的用法升 Python 時會炸[^3]。

### 熱插拔：用序號當身分，用 epoch 作廢舊 handle

VISA resource string（例如 `USB0::...::INSTR`）描述位址；`*IDN?` 回傳的序號才是身分。USB 重插、hub 換 port、GPIB 位址重設，位址都會變；反過來，同一個位址也可能被另一台同型儀器接手。

DDC/CI 更麻煩。`/dev/i2c-N` 的 N 由 kernel 依探測順序配發，USB-C／DP 轉接或 hub 重新列舉後會換。ddcutil 的設計是用 `detect` 列出螢幕，再以 `--display` 或 `--bus` 指定[^4]；只快取匯流排編號的腳本，重插後就會對錯螢幕。

```python
# 示意程式碼：重列舉後以序號對帳，epoch 遞增使舊 handle 立即失效
from dataclasses import dataclass

@dataclass
class Session:
    serial: str
    resource: str
    epoch: int
    handle: object

class StaleHandle(Exception):
    pass

class Bench:
    def __init__(self) -> None:
        self._epoch = 0
        self._sessions: dict[str, Session] = {}

    def reconcile(self, present: dict[str, str]) -> None:
        """present: serial -> 目前可用的 resource string"""
        self._epoch += 1
        for serial, resource in present.items():
            old = self._sessions.get(serial)
            if old is not None and old.resource == resource:
                old.epoch = self._epoch       # 同一台、同一路徑：續用
                continue
            if old is not None:
                self._close(old)              # 位址變了：舊 handle 一律關閉
            self._sessions[serial] = Session(
                serial, resource, self._epoch, self._open(resource)
            )
        for serial in list(self._sessions):
            if serial not in present:
                self._close(self._sessions.pop(serial))

    def call(self, serial: str, fn, *args, **kwargs):
        sess = self._sessions[serial]
        if sess.epoch != self._epoch:
            raise StaleHandle(f"{serial} 已失效")
        return fn(sess.handle, *args, **kwargs)
```

對帳要放在每個校正循環開始前，不是只在開機跑一次。產線一小時插拔十次（舉例，個人經驗推論），開機對帳等於沒對。

圖 2 是校正循環裡三個角色互動的樣子。重點在於：量測之前一定先對帳，舊世代的呼叫直接丟例外，讓問題在腳本層現形，而不是拿上一台 DUT 的殘值去算 gain。

```mermaid
%% 圖：一個校正循環的對帳與量測
sequenceDiagram
    participant S as 校正腳本
    participant B as Bench
    participant I as CA-410
    participant D as DUT
    S->>B: reconcile(目前序號清單)
    B->>I: *IDN? 取序號
    I-->>B: 廠牌，型號，序號，韌體
    B->>D: detect 取 EDID 序號
    D-->>B: 顯示器識別
    B-->>S: session 就緒
    S->>B: call(serial, measure)
    B->>I: 觸發量測
    I-->>B: xyY
    B-->>S: 量測值或 StaleHandle
```

圖 2．對帳在量測之前；舊世代 handle 的呼叫會直接失敗，不會回傳殘值

### 沙箱：至少做到故障域切開

先講清楚一個事實：Python 沒有內建的「不受信任程式碼沙箱」。同一個 interpreter 裡的插件共享太多東西，plugin 呼叫 `os._exit()` 或 `sys.exit()`，整個 process 直接再見。可以做的第一層是 process 隔離。

```python
# 示意程式碼：每支驅動一個子行程；這是個人經驗推論，不是 CPython 內建沙箱
import multiprocessing as mp

def _driver_worker(ep_value: str, conn) -> None:
    # 子行程自己 import、自己開 session；USB handle 不能跨行程傳遞
    import importlib
    mod_name, _, attr = ep_value.partition(":")
    obj = importlib.import_module(mod_name)
    for part in attr.split("."):
        obj = getattr(obj, part)
    driver = obj()
    while True:
        cmd, args = conn.recv()
        if cmd == "stop":
            break
        try:
            conn.send(("ok", driver.dispatch(cmd, args)))
        except Exception as exc:
            conn.send(("err", repr(exc)))

def start_driver(ep_value: str, timeout_s: float = 5.0):
    parent, child = mp.Pipe()
    proc = mp.Process(target=_driver_worker, args=(ep_value, child), daemon=True)
    proc.start()
    # 父端每次 send 後用 parent.poll(timeout_s) 判斷；
    # 逾時就 terminate 再重啟，並把該站標記為 degraded，不進校正流程。
    return proc, parent
```

代價要寫清楚。每支驅動一個 process，換來故障域隔離與可強制終止；代價是 IPC 延遲，加上每個 process 各自開儀器 session。SCPI over LAN 沒問題；USBTMC／GPIB 若同一個實體資源被兩個 process 同時開會互搶，要在 OS 層加鎖，或由單一 owner process 代理（個人經驗推論）。

量測迴圈的瓶頸多半在儀器整合時間（低亮度量測可達秒級）與 DDC/CI 的往返（個人經驗推論），IPC 的毫秒級成本不是主要項。不要為了省這點延遲把隔離拿掉。

逾時策略要分兩級。單一 `getvcp` 逾時可以重試；連續 N 次失敗或驅動 process 死亡，就讓該站 fail-closed，資料不寫 MES。工程驗證台可以 degraded 繼續跑（缺一件儀器就跳過相關測項並標記），產線校正站不行。這個政策寫進設定，不要寫死在程式。

真正不受信任的第三方 binary（原廠 SDK、VISA runtime）要再往上一層，用 container 或 VM。這一段沒有本回合可引用的規格，列待查證。

### DUT 端：先 ACK、vblank 再套用

host 端再怎麼重試，也救不了韌體在 I2C slave 回應路徑上做長工作。`SET_VCP` 進來後若直接寫 flash、等 panel commit、或做一次完整的色彩矩陣重算，host 端會先 timeout（ddcutil 的 `setvcp` 有回應等待），腳本重試、指令堆積，最後變成匯流排上的重試風暴。

```c
/* 示意程式碼：DDC/CI slave 端有界處理。
 * 位址與 VCP 碼為公開定義；旗標、shadow 變數與 bl_* API 皆為示意，非特定晶片規格。
 */
#define DDC_CI_ADDR_7BIT  0x37u   /* 公開 DDC/CI 控制位址（7-bit）；本回合以 ddcutil 文件間接佐證 */
#define VCP_BRIGHTNESS    0x10u   /* 已查證：ddcutil 文件以 getvcp 10 讀亮度 */

static volatile unsigned char  g_dirty;
static volatile unsigned short g_brightness_shadow;

/* 在 I2C slave 服務路徑上：只驗參數、寫 shadow、回 ACK，不做 flash 或 panel commit */
void ddc_ci_on_set_vcp(unsigned char vcp, unsigned short value)
{
    if (vcp != VCP_BRIGHTNESS) {
        ddc_ci_nak();
        return;
    }
    if (value > 100u) {          /* 值域依機種定義，此處僅示意 */
        ddc_ci_nak();
        return;
    }
    g_brightness_shadow = value;
    g_dirty = 1u;
    ddc_ci_ack();                /* 先 ACK，避免 host 端 timeout 後的重試風暴 */
}

/* vblank 邊緣：才真正把 shadow 套到背光／pipe，確保同一張畫面內參數一致 */
void panel_vblank_isr(void)
{
    if (g_dirty) {
        bl_set_duty_percent(g_brightness_shadow);  /* 示意 API */
        g_dirty = 0u;
    }
}
```

配套要定清楚 `GET_VCP` 的語意：套用前回 shadow（新值），並用一個 vendor VCP 或 capability 旗標表示「已 commit」。校正腳本在 `setvcp` 之後應該是「讀回、等 settle、再量測」，而不是 `setvcp` 完直接量。這和 Chroma 換圖的 settle gate 是同一個模式：把「送出、被接受、畫面穩定」拆成三個事件。

> **注意**
> 本系列先前筆記曾把 MCCS VCP `0x62` 當白平衡使用，那是錯的。0x62 在 MCCS 是喇叭音量（Audio Speaker Volume），拿它當白平衡是廠商私有用法（待查證），不要沿用。原文寫 RGB gain 多落在 `0x16`–`0x18`，這是範圍寫法，沒有頁碼（待查證），不要照這個範圍當 gain 碼清單。本回合未取得 VESA MCCS 原文，寫產線腳本前要以 MCCS PDF 逐條核對。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某廠的產線白平衡校正站，一台工控 PC 掛三種東西：Chroma 2238 訊號產生器走 SCPI over LAN、CA-410 色度計走 USB 原廠 SDK、待測顯示器走 DDC/CI。站上跑同一套 pytest 框架，儀器各自以 entry point 插件的形式安裝。

某週出了三件事，被產線合併成同一張異常單。

第一件，儀器驅動插件從 2.3.1 升到 2.4.0，原廠只說「相容」。實際上 CA-410 插件的 `measure_xyY()` 回傳欄位順序改了，y 與 Y 對調。校正腳本把 Y（亮度）當成色度 y 餵進 gain 求解，整批 300 台的 ΔE 全部超標，但腳本沒有拋任何例外，資料照樣上傳 MES。量測端的現象很典型：ΔE 平均值偏離不到一個數量級，但每一台都落在同一個方向，像整套系統被平移了。翻 log 才發現量測值裡「亮度欄位」的數量級一直在 0.3 附近，那是色度座標該有的範圍。

第二件，產線人員更換量測治具時把 CA-410 的 USB 拔掉重插。框架的連線池還握著舊 handle，之後每次量測都拿到上一台 DUT 的殘值；另外 DDC/CI 的 `/dev/i2c-*` 編號在 USB 重新列舉後也變了，`--bus` 參數指到別的裝置。這個症狀更陰：資料看起來完全正常，只是每台都一模一樣。

第三件，某支第三方驅動在 `import` 時讀一支不存在的校驗檔，直接 `sys.exit()`。整個 pytest session 連同其他兩台正常 DUT 一起結束，站點停線兩個小時。

三件事表面上是「儀器怪怪的」，本質都是抽象層的契約沒定義清楚：版本沒有語意、身分沒有綁定、故障沒有邊界。

從協定層看，這三件事對應的能力缺口不太一樣。第一件是資料 schema 沒有版本，host 只能靠「import 成功」推論相容，這是契約層的缺口。第二件是身分綁在位址上，重列舉之後沒有 generation 概念，舊 handle 在被關閉前仍可被測試程式碼取用，這是生命週期管理的缺口。第三件是故障域沒切開；同一個 interpreter 內，任何插件呼叫 `sys.exit()` 都等於替整個 process 按下結束鍵，pytest 的 fixture teardown 與逾時判斷都來不及跑。

還有一個容易被忽略的第四件事，發生在 DUT 端。腳本端的重試包裝再怎麼寫，遇到韌體在 `SET_VCP` 回應路徑上做長工作，host 端就是會 timeout。那時看起來像「DDC/CI 不穩」，實際上是 slave 端把 ACK 與套用綁在同一個工作裡，沒有留下「已接受、尚未套用」的中間狀態。

## 新人避坑指南

看檔案比看文件快。插件裝好之後，去 site-packages 底下找 `*.dist-info/entry_points.txt`，親眼看一下 group、name、object reference 長什麼樣。如果你們家的 driver 在 `import` 階段就會跑 `*IDN?`，那個檔案可以幫你判斷「載入」與「連線」有沒有分開的證據。

量儀器的身分，不要量它的門牌。SCPI 儀器用 `*IDN?` 拿廠牌、型號、序號、韌體版；DDC/CI 端用 EDID 序號或 ddcutil `detect` 的結果對帳。`/dev/i2c-N` 與 VISA resource string 都是「目前怎麼到它」，拔插一次就可能換人。DDC/CI 的 `detect` 實際輸出欄位與 `--brief` 的解析細節，本回合沒有取得，寫解析器前先自己跑一次看格式（待查證）。

寫程式時守住三條線。第一，manifest 檢查放在載入階段，不通過就讓站點停，不要印 warning 繼續。第二，對帳放在每個校正循環開始前，`reconcile()` 之後舊世代的 handle 呼叫一律丟例外，禁止測試程式碼長期快取 handle。第三，插件跑在獨立 process，父端每次呼叫都要有 poll 逾時，逾時就 terminate 加重啟，並把該站標記為不可用。

驗證時看資料，不要只看畫面。量測值進 MES 前做 range、單位與 schema 檢查：亮度要落在探頭量測範圍、色度 x 加 y 不得大於 1。插件回傳格式錯誤時，寧可擋資料，不要讓整批一起錯。這一條比任何重試機制都便宜。

最後留一條回滾路徑。插件升版前先確認 `pip install driver==舊版` 能在五分鐘內完成（個人經驗推論），lock file 有留舊版 wheel。沒有回滾路徑的升版不算完成，這句話在產線上不是口號，是停線兩小時之後的檢討結論。

## 思考題

為什麼 `api_level` 用整數，而不是直接用 semver 的 minor 版號判斷相容？

<details>
<summary>參考答案</summary>

因為 minor 版號的語意由套件作者決定，而且 PEP 440 的版號排序包含 epoch、pre-release、post-release、dev release，字串或數字比大小都不能穩定推導出「介面沒變」[^2]。整數 api_level 把「介面契約」從「發行版號」拆出來，讓相容性變成一個必須明確宣告的布林判斷：原廠沒宣告，就當不相容。這是 fail-closed 的設計，代價是導入時要多做一次確認，好處是不會讓沒宣告的變更悄悄流進產線。

</details>

## 常見問題

### 原廠 release note 寫「相容」，我還要驗什麼？

驗三件事：函式簽章、回傳欄位的順序與單位、以及例外行為。前兩項用一組不接硬體的 contract test（假儀器、fake transport）就能擋，第三項要看你怎麼處理 timeout 與 disconnection。原廠的「相容」多半只承諾 import 與既有呼叫路徑可用，資料格式的變更不一定被視為破壞性變更。把 contract test 放進 CI，新 driver 進來先跑一次，再上產線 canary 站。

### 每個驅動一個 process 會不會太慢？

校正站的節奏由儀器決定，不是由 IPC 決定。低亮度量測本身就要秒級，DDC/CI 的往返也比 IPC 貴。把驅動隔離到子行程，增加的是毫秒級延遲；拿掉隔離，換來的是單一插件故障拖垮整站。這個交易在產線上多半划算（個人經驗推論）。反過來說，如果你的量測迴圈真的被 IPC 卡住，先檢查是不是每個命令都同步 round-trip，而不是批次處理。

### 插件壞掉時，為什麼工程台可以繼續、產線站不行？

因為兩者的資料用途不同。工程台缺一件儀器，跳過相關測項並標記 degraded，其餘資料仍有參考價值；產線站的資料要進 MES、要綁序號、要當出貨依據，缺一項就不能算可追溯。政策要寫進設定，讓同一個框架在兩種模式下有不同行為，而不是把「跳過」寫死在程式裡。

### 為什麼不直接用 Python 的子解譯器（subinterpreter）當沙箱？

PEP 684 之後每個子解譯器有獨立的 GIL，但它們仍然共享同一個 process 的 file descriptor 與部分 runtime 狀態，是否足以隔離不受信任的插件，本回合沒有可引用的結論（待查證）。目前的設計採 process 隔離，理由是它提供可強制終止與獨立資源上限，這兩件事在產線上比啟動成本重要。

## 參考資料

[^1]: PyPA, "Entry points specification"（Data model、File format、History），官方文件，https://packaging.python.org/en/latest/specifications/entry-points/
[^2]: PEP 440, "Version Identification and Dependency Specification"（Version scheme、Compatible release、Local version identifiers、Handling of pre-releases），官方文件，https://peps.python.org/pep-0440/ ；canonical 版號規格見 PyPA "Version specifiers"，https://packaging.python.org/en/latest/specifications/version-specifiers/
[^3]: Python 3.15 文件，"importlib.metadata — Accessing package metadata"（Entry points、Distributions、Distribution Discovery），官方文件，https://docs.python.org/3/library/importlib.metadata.html
[^4]: ddcutil 文件，"Command Overview"（detect／capabilities／getvcp／setvcp；`getvcp 10` 為亮度），官方文件，https://www.ddcutil.com/commands/
