---
title: "儀器驅動升版後三百台校正全錯？把套件版號、介面契約與故障域分開管"
date: 2026-12-13
tags: [pytest, InstrumentDriver, Hotplug, DDC-CI, PEP440, Calibration]
level: advanced
prerequisites: ["Python entry points 與 importlib.metadata 基本用法", "DDC/CI 與 ddcutil 基本操作", "產線白平衡校正流程"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-13
---

## 前置知識

產線校正站上的儀器驅動，很像工廠門口的識別證系統。識別證號碼會換版、會補發，但它只證明「這個人是誰」；能不能進某條產線、能不能操作某台機台，是另一張權限卡在管。偏偏很多團隊把「證件號碼」當成「權限」，於是原廠把驅動從 2.3.1 升到 2.4.0，大家看到版號只跳一個 minor，就當它還進得了同一道門。

這裡要拆開三件事。

第一件是**套件版號（distribution version）**。PEP 440 定義的是分散式套件的版號與排序規則，例如 `1.0rc1 < 1.0 < 1.0.post1`；它提供的 `~=` 只是「同前綴」的近似約定，`~=2.2` 等價於 `>=2.2, ==2.*`，`~=1.4.5` 等價於 `>=1.4.5, ==1.4.*`[^1]。它從來沒保證函式簽章、回傳欄位順序或單位不變。

第二件是**介面契約（API contract）**。host 端要求驅動實作哪些方法、生命週期怎麼走、回傳什麼型別，這些才是「能不能載入」的開關。

第三件是**資料 schema 與單位**。同樣叫 `measure_xyY()`，回傳的是 `(x, y, Y)` 還是 `(x, Y, y)`，`Y` 是 cd/m² 還是 normalized，這些決定量到的數字能不能互相比較。

熱插拔是另一個常被誤會的概念。VISA resource string（例如 `USB0::0x0DA1::...::INSTR`）描述的是**位址**，不是**設備身分**；USB 重插、hub 換 port、GPIB 位址重設，位址都會變。DDC/CI 也一樣，`/dev/i2c-N` 的 N 由 kernel 依探測順序配發，轉接器重新列舉後就換人。把位址當身分，等於把「他現在坐哪個位子」當成「他是誰」。

沙箱（sandbox）則常被講成一種安全功能。對產線校正站而言，先別談不受信任程式碼的惡意行為，光是「一支驅動在 `import` 時呼叫 `sys.exit()`，整個 pytest session 陪葬」就足以停線。這裡要的是**故障域（fault domain）切開**，像配電盤分路：一路短路，不該全廠跳電。

## 技術核心

先把名詞釘死：**儀器驅動抽象層**是 host 定義的一組介面（例如 `connect`、`measure_xyY`、`set_pattern`、`close`），加上每個驅動在載入時必須提供的 manifest。驅動本身只負責把抽象層的呼叫翻成 SCPI、原廠 SDK 或 DDC/CI 匯流排動作。抽象層的責任不是「找到驅動」，而是「確認這個驅動講的話我聽得懂，而且它壞掉時不會拖垮別人」。

整個載入與對帳流程如圖 1：探索、契約檢查、對帳、隔離呼叫，四段各有各的失敗出口。

```mermaid
%% 圖：儀器驅動載入與對帳的三道關卡
flowchart LR
    A[entry_points 探索] --> B[manifest 契約檢查]
    B -->|api_level 或 schema 不符| X[拒絕載入 fail-closed]
    B --> C[依儀器序號對帳 reconcile]
    C --> D[epoch 遞增，舊 handle 失效]
    D --> E[子行程隔離呼叫]
```

圖 1．儀器驅動從探索到呼叫的四段流程，契約檢查與對帳各自有獨立失敗出口。

圖題寫三道關卡，這裡寫四段，兩者對不上（待查證），不要把段數當成規格。

### 版號不是契約：三層版本模型

先把「版本」拆成三個欄位，不要用一個字串管三件事。表 1 是筆者在站上採用的分層，數值僅為示意。

表 1．儀器驅動的三層版本（示意）

| 層 | 欄位 | 用途 | 變更規則 |
|---|---|---|---|
| 套件版號 | `driver_version`（PEP 440） | 安裝、排序、寫入校正紀錄、回滾 | 任何程式碼變更都進版 |
| 介面契約 | `api_level`（整數） | 決定 host 能不能載入 | 簽章或生命週期改變才 +1 |
| 資料 schema | `schema_id` 加單位表 | 決定量測值能不能互相比較 | 欄位順序、單位、正負號約定改變就換 id |

`driver_version` 只用來排序與記錄，不用來判斷相容。真正當開關的是 `api_level` 這個整數：原廠從 2.3.1 升到 2.4.0，不會因為「只是 minor」被自動放行；它必須在 manifest 裡明確宣告 `api_level` 沒變。沒宣告就當不相容，這是刻意的 fail-closed（寧可不載入，也不要載入一個講錯話的驅動）。

```python
# 示意程式碼：契約檢查，非特定廠商 SDK
from dataclasses import dataclass
from packaging.version import Version, InvalidVersion

HOST_API_LEVEL = 2
HOST_SCHEMA = "xyY.v2"          # 欄位順序與單位定義在 schema 文件

class DriverRejected(Exception):
    pass

@dataclass(frozen=True)
class DriverManifest:
    name: str
    driver_version: str          # 只用來排序與記錄
    api_level: int               # 真正的相容開關
    schema_id: str
    models: tuple[str, ...]
    units: dict[str, str]        # {"X": "cd/m2", "Y": "cd/m2", "x": "1", "y": "1"}

    def validate(self) -> None:
        if self.api_level != HOST_API_LEVEL:
            raise DriverRejected(
                f"{self.name}: api_level={self.api_level}, host={HOST_API_LEVEL}"
            )
        if self.schema_id != HOST_SCHEMA:
            raise DriverRejected(
                f"{self.name}: schema={self.schema_id}, host={HOST_SCHEMA}"
            )
        try:
            Version(self.driver_version)
        except InvalidVersion as exc:
            raise DriverRejected(f"{self.name}: 非 PEP 440 版號") from exc
```

產線站台自己 hotfix 原廠驅動時，版號可以用 local version label，例如 `2.4.0+lineA.1`。PEP 440 明訂 local version 用來標示「與上游 API／ABI 相容的下游修補版」，且公開索引不得收錄帶 local label 的版本[^1]；內部站台自用剛好。

> **注意**
> 不要用 `==2.4.0` 去 pin 整條產線。嚴格 `==` 適合可重現的應用部署，但不適合會被安全修補的相依；實務上用 lock file 或 constraints 鎖住整組，manifest 只負責契約檢查。

### Entry point 只保證找得到

PyPA 的 entry points 規格定義得很清楚：`entry_points.txt` 放在 `*.dist-info` 目錄，INI 格式，一個 entry point 由 group、name、object reference 三個必要屬性組成，name 區分大小寫；規格還特別提醒 `configparser` 預設不分大小寫，讀取時要自行覆寫 `optionxform`[^2]。這些保證的是「找得到、載得進來」，不是「行為一致」。

`importlib.metadata` 還有兩個實務地雷。不同 `Distribution` 實例即使指向同一個已安裝套件，目前也不相等，拿它當 dict key 去重會 miss；Python 3.12 起 `entry_points()` 一律回傳 `EntryPoints`，舊的 dict 寫法在升 Python 時會炸[^3]。

```python
# 示意程式碼：entry point 探索；group 名稱以自有專案名開頭
from importlib.metadata import entry_points

GROUP = "monitorfw.idal.drivers"

def discover_drivers(group: str = GROUP) -> dict[str, object]:
    eps = entry_points(group=group)
    chosen: dict[str, object] = {}
    rejected: list[str] = []

    # 固定載入順序，log 才能 diff
    for ep in sorted(eps, key=lambda e: (e.name, e.value)):
        if ep.name in chosen:
            rejected.append(f"duplicate {ep.name} from {ep.value}")
            continue
        try:
            obj = ep.load()                  # 只 import 與 getattr，不做 I/O
            manifest = getattr(obj, "MANIFEST", None)
            if manifest is None:
                raise DriverRejected(f"{ep.name}: 沒有 MANIFEST")
            manifest.validate()
        except Exception as exc:             # 單支失敗不影響其他驅動
            rejected.append(f"{ep.name}: {exc!r}")
            continue
        chosen[ep.name] = obj

    for line in rejected:
        print(f"[driver-rejected] {line}")
    return chosen
```

`ep.load()` 只做 import 與 `getattr`，不要在 module 頂層開連線、讀檔案或跑 `*IDN?`。把「載入」與「連線」分開，才有機會在載入階段就擋掉壞掉的驅動，而不是量到一半才炸。至於 `*IDN?` 的回傳格式細節，本回合沒有取得 SCPI-99 原文，列為待查證。

### 熱插拔：序號當身分，epoch 作廢舊 handle

校正資料要綁儀器序號（instrument serial），不是綁 resource string。序號是 identity，resource string 只是「目前怎麼到它」。DDC/CI 端則以 EDID 序號或 ddcutil `detect` 的結果對帳，不要只快取 `--bus`；ddcutil 的 primary command 包含 `detect`、`capabilities`、`getvcp`、`setvcp`，`detect` 就是用來列出螢幕與識別資訊[^4]。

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
            raise StaleHandle(f"{serial} 已在第 {sess.epoch} 代失效")
        return fn(sess.handle, *args, **kwargs)
```

`reconcile()` 要在每個校正循環開始前跑一次，不是只在開機跑。產線一小時插拔十次（舉例，個人經驗推論），開機對帳等於沒對。epoch 的意義是：測試程式碼若快取了 handle，呼叫時一定經過 `call()`，舊世代的呼叫直接丟 `StaleHandle`，讓問題在腳本層現形，而不是拿上一台 DUT 的殘值去算 gain。

### 沙箱：把故障域切開

同一個 Python interpreter 裡，外掛共享 `sys.modules`、logging handler、signal handler、file descriptor table、全域 lock 與記憶體。一支驅動 blocking 在無窮迴圈，你的 pytest fixture teardown 與逾時判斷跟著陪葬；呼叫 `sys.exit()` 或 `os._exit()`，整個 process 直接再見。Python 沒有內建的「不受信任程式碼沙箱」，動態載入不等於隔離。

實務上至少做到每個驅動一個子行程，用 IPC 傳命令與量測結果：

```python
# 示意程式碼：每支驅動一個子行程；個人經驗推論，非 CPython 內建沙箱
import multiprocessing as mp

def _driver_worker(ep_value: str, conn) -> None:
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
    # 逾時就 terminate 加重啟，該站標記 degraded，不進校正流程。
    return proc, parent
```

取捨要寫清楚。每個驅動一個 process，換來故障域隔離與可強制終止；代價是 IPC 延遲，以及每個 process 各自開儀器 session。SCPI over LAN 沒問題；USBTMC 或 GPIB 若同一個實體資源被兩個 process 同時開，會互搶，要在 OS 層加鎖，或由單一 owner process 代理（個人經驗推論）。量測迴圈的瓶頸多半在儀器整合時間（低亮度量測可達秒級）與 DDC/CI 的 I2C 往返，IPC 的毫秒級成本不是主要項，不要為了省這點延遲把隔離拿掉。

真正不受信任的第三方 binary（原廠 SDK、VISA runtime）要再往上一層：container 或 VM。這一段沒有本回合可引用的規格，列待查證。

### DUT 端：SET_VCP 先 ACK，vblank 再套用

host 端再怎麼重試，也救不了韌體端在 I2C slave 回應路徑上做長工作。`SET_VCP` 進來後若直接寫 flash、等 panel commit、或做一次完整色彩矩陣重算，host 會先 timeout，腳本重試，指令堆積，最後變成匯流排上的重試風暴。

```c
/* 示意程式碼：DDC/CI slave 端有界處理。
 * 位址與 VCP 碼為公開定義；旗標、shadow 變數與 bl_* API 皆為示意，非特定晶片規格。
 */
#define DDC_CI_ADDR_7BIT  0x37u   /* 公開 DDC/CI 控制位址（7-bit） */
#define VCP_BRIGHTNESS    0x10u   /* 已查證：ddcutil 以 getvcp 10 讀亮度 */

static volatile unsigned char  g_dirty;
static volatile unsigned short g_brightness_shadow;

/* I2C slave 服務路徑：只驗參數、寫 shadow、回 ACK，不做 flash 或 panel commit */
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
    ddc_ci_ack();                /* 先 ACK，避免 host timeout 後的重試風暴 */
}

/* vblank 邊緣：才真正把 shadow 套到背光或 pipe，確保同一張畫面內參數一致 */
void panel_vblank_isr(void)
{
    if (g_dirty) {
        bl_set_duty_percent(g_brightness_shadow);  /* 示意 API */
        g_dirty = 0u;
    }
}
```

`GET_VCP` 的語意也要定清楚：套用前回 shadow（新值），並用一個 vendor VCP 或 capability 旗標表示「已 commit」。校正腳本在 `setvcp` 後應「讀回、等 settle、量測」，而不是 `setvcp` 後直接量。這和訊號產生器換圖的 settle gate 是同一個模式：把「送出、被接受、畫面穩定」拆成三個事件。

> **待查證**
> MCCS 的 VCP 碼本回合未取得 VESA MCCS 原文核對。0x62 在 MCCS 是喇叭音量（Audio Speaker Volume），拿它當白平衡是廠商私有用法，不要寫進產線腳本。原文寫 RGB gain 多落在 `0x16` 到 `0x18`，這是範圍寫法，沒有頁碼（待查證），不要照這個範圍當 gain 碼清單。ddcutil 文件只直接佐證 `getvcp 10` 是亮度[^4]。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某顯示器廠的產線白平衡校正站，一台工控 PC 接了三種東西：Chroma 2238 訊號產生器（SCPI over LAN）、CA-410 色度計（USB，原廠 SDK）、以及走 DDC/CI 的待測顯示器。同一套 pytest 框架，儀器各自以 entry point 外掛的形式安裝。某週出了三件事，被產線合併成同一張異常單。

第一件，儀器驅動外掛從 2.3.1 升到 2.4.0，原廠只說「相容」。實際上 CA-410 外掛的 `measure_xyY()` 回傳欄位順序改了，`y` 與 `Y` 對調。校正腳本把 `Y`（亮度）當成色度 `y` 餵進 gain 求解，整批 300 台的 ΔE 全部超標，但腳本沒有拋任何例外，資料照樣上傳 MES。這就是典型的**資料中毒**：不是程式崩潰，而是錯的數字一路綠燈。

第二件，產線人員更換量測治具時把 CA-410 的 USB 拔掉重插。框架的連線池還握著舊 handle，之後每次量測都拿到上一台 DUT 的殘值；DDC/CI 的 `/dev/i2c-*` 編號在重新列舉後也變了，`--bus` 參數指到別的裝置。

第三件，某支第三方驅動在 `import` 時讀一支不存在的校驗檔，直接 `sys.exit()`。整個 pytest session 連同其他兩台正常 DUT 一起結束，站點停線兩個小時。

三件事表面上是「儀器怪怪的」，本質都是抽象層的契約沒定義清楚：版本沒有語意、身分沒有綁定、故障沒有邊界。

如果回頭補救，順序反而是先擋資料、再修流程。量測值進 MES 前做 range 與單位檢查，例如亮度必須落在探頭量測範圍、色度 `x + y ≤ 1`；外掛回傳格式錯誤時寧可擋資料，也不要讓 300 台一起錯。接著才是把 `api_level` 與 `schema_id` 寫進 manifest，讓 2.4.0 在載入階段就被契約測試擋下，而不是等 300 台校完才發現。

## 新人避坑指南

1. **先看 `api_level`，不要看版號**：`driver_version` 只負責排序與記錄。看到 2.3.1 升 2.4.0，第一句話要問「這次動到哪一層」，不是「minor 應該沒事」。
2. **契約測試進 CI**：每個驅動跑一組不接硬體的 contract test，用假儀器驗證方法簽章、回傳欄位順序、單位。原廠新版先過這組，再上 canary 站。
3. **相容矩陣要測雙向**：至少測「目前產線版 host 乘新版 driver」與「新版 host 乘目前 driver」。只測單向是常見盲點。
4. **同名 driver 不猜**：兩個 distribution 宣告同名 entry point，直接拒絕並記錄，載入順序固定，log 才能 diff。
5. **身分綁序號**：校正紀錄同時寫 instrument serial、instrument firmware、driver version（含 local label）、DDC/CI EDID 序號、DUT 序號、FW build hash 與 bench ID。缺一項就不算可追溯。
6. **每個校正循環重新對帳**：不要只在開機跑 `reconcile()`，也不要讓測試程式碼長期快取 handle；epoch 一變，舊呼叫就該丟 `StaleHandle`。
7. **DDC/CI 不記 bus number**：以 EDID 序號或 `ddcutil detect` 結果對帳，重插後重新偵測。
8. **fail-closed 與 degraded 分開**：工程驗證台缺一件儀器可以跳過相關測項並標記；產線校正站不行，缺儀器就不准寫校正結果。這個政策要寫進設定，不要寫死在程式。
9. **回滾要演練**：升版前確認 `pip install driver==舊版` 能在五分鐘內完成（個人經驗推論），lock file 留著舊版 wheel。沒有回滾路徑的升版不算完成。
10. **slave 端要有界**：`SET_VCP` 路徑禁止 flash 寫入與長時間計算，套用綁 vblank，`GET_VCP` 回 shadow 還是已套用要寫進 FW 規格書。

## 思考題

為什麼 `~=2.4` 這種寫法，不能保證 `measure_xyY()` 的回傳欄位順序不變？PEP 440 的 compatible release 章節實際保證了什麼？

<details>
<summary>看答案</summary>

`~=2.4` 等價於 `>=2.4, ==2.*`，只保證版號落在同一個 `2.` 前綴，屬於套件層的版本範圍約定。它不管函式簽章、回傳欄位順序、單位或語意，也不管 2.4.0 到 2.4.1 之間原廠改了什麼。欄位順序要由 schema 契約（例如 `schema_id` 加單位表）與 contract test 來保證，不是靠版號範圍。

</details>

## 常見問題

### 直接用 `==` 把驅動版本釘死，不就解決相容問題了？

釘死版本只解決「我這次裝到哪一版」，沒有解決「這一版講的話 host 聽不聽得懂」。反過來說，產線需要安全修補時，`==` 會讓你不敢動。實務上是 lock file 鎖住整組相依，manifest 做契約檢查，兩件事分開。

### 每個驅動一個子行程，量測會不會變慢？

量測迴圈的瓶頸多半在儀器整合時間與 DDC/CI 的 I2C 往返，低亮度量測可達秒級（個人經驗推論）；IPC 的毫秒級成本不是主要項。真正要處理的是共用實體資源的互斥，例如同一個 USBTMC 或 GPIB 資源被兩個 process 同時開。

### 為什麼不押注 CPython 子解譯器（subinterpreter）？

PEP 684 之後每個子解譯器有獨立 GIL，但仍共享 process 的 file descriptor 與部分 runtime 狀態，是否足以隔離不受信任外掛，本回合沒有可引用來源，列待查證。目前設計採 process 隔離，不押注 subinterpreter。

### 工程台可以 degraded 繼續跑，為什麼產線不行？

工程台缺一件儀器時，跳過相關測項並標記，還能驗其他功能；產線校正站少了量測能力卻繼續跑，產出的校正值沒有意義，還會污染 MES 與後續 traceability。這是政策問題，所以要寫進設定，讓同一套程式在不同站點有不同行為。

## 參考資料

[^1]: PEP 440, "Version Identification and Dependency Specification"，Version scheme、Compatible release、Local version identifiers 章節 — https://peps.python.org/pep-0440/ （官方）；canonical 規格見 PyPA "Version specifiers" — https://packaging.python.org/en/latest/specifications/version-specifiers/

[^2]: PyPA, "Entry points specification"，Data model、File format 章節 — https://packaging.python.org/en/latest/specifications/entry-points/ （官方）

[^3]: Python 3.15 文件，"importlib.metadata — Accessing package metadata"，Entry points、Distributions 章節 — https://docs.python.org/3/library/importlib.metadata.html （官方）

[^4]: ddcutil 文件，"Command Overview"，`detect`、`capabilities`、`getvcp`、`setvcp` — https://www.ddcutil.com/commands/ （非官方，專案文件）

待查證：SCPI-99 對 `*IDN?` 的強制性與回傳格式；VISA resource string 在 USB 重插後的行為（NI-VISA 與 Keysight IO Libraries 處理不同）；VESA MCCS 原文的 VCP 碼對照；ddcutil `detect` 的實際輸出欄位與 `--brief` 解析；原廠儀器 SDK 的 ABI 相容政策多在 NDA 文件內。
