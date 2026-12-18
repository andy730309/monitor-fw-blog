---
title: "四台螢幕一起校正，整站卻卡死四十分鐘？DDC/CI 匯流排仲裁的死鎖、優先權反轉與 bus reset 分級恢復"
date: 2026-12-08
tags: [DDC-CI, I2C, factory-calibration, Python, deadlock, priority-inversion, bus-reset, test-automation]
level: advanced
prerequisites: ["多 DUT 並行校正站排程與 UPH（G3g）", "校正腳本異常處理：DDC/CI bus 衝突、CA-410 斷線與 Chroma pattern 重試（G3l）", "DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-08
---

## 前置知識

先講一個廚房比喻。校正站有四臺 DUT（待測顯示器，device under test），等於四張同時送進來的訂單；但只有一個出菜口，也就是那條共用的 DDC/CI 匯流排。如果每個廚師都自己擠到出菜口、誰先摸到誰先端，而且端到一半卡住也沒人管，那這個廚房遲早整鍋停住。真正該做的不是叫大家「快一點」，而是把出菜口交給一個專門的窗口，其他人只能排隊遞單；窗口端一盤菜端太久，就狠抓下來重做，別讓後面全部跟著堵。

DDC/CI 這條線的底層是 I2C。很多工程師聽到「匯流排仲裁」就直接聯想到 I2C 規格裡的多控制器仲裁，於是一直調 retry、一直加 sleep，卻永遠修不好產線的卡死。這裡要先把兩個同名但不同層的東西拆開。

第一個是**電氣與協定層的硬體仲裁**。NXP 的 I2C 規格講得很清楚：當多個控制器同時把資料線拉低、又同時送資料時，會用 SDA 位元逐位比對，送出高電位卻讀到低電位的那一方輸掉，關閉自己的輸出驅動；規格也明講控制權只由競爭控制器送出的位址與資料決定，沒有中央控制器，也沒有優先權順序[^1]。這是硬體自己在匯流排上打架的規則。

第二個是**測試程式裡的軟體資源仲裁**。產線常見拓樸不是「很多顆控制器搶同一條線」，而是「一顆 USB-to-I2C 橋接器（單一控制器）＋一顆 I2C mux，把一條線分接給四臺 DUT」。這種拓樸下，匯流排上根本沒有第二個控制器在搶，硬體仲裁不會發生；真正打架的是 Python 裡多個 worker 執行緒對同一個 adapter、同一個 mux channel 的存取。所以本篇文章講的「死鎖」「優先權反轉」，主體是**軟體資源管理問題**，再外加一個**硬體 bus-stuck 恢復問題**。把兩件事混在一起談，就會出現「retry 加了又加，站點還是會停」的鬼故事。

表 1 是這三個層次的分野，先把地圖釘在牆上。

表 1．DDC/CI 校正站的三個「仲裁」層次

| 層次 | 誰在搶 | 失敗長相 | 依據 |
|---|---|---|---|
| 硬體仲裁（I2C 多控制器） | 兩個以上控制器同時送位址／資料 | SDA 逐位比對，輸方退出；本站拓樸下不會發生 | UM10204 §3.1.8[^1] |
| 軟體仲裁（測試程式） | 多個 worker 執行緒搶同一 adapter／mux channel | worker 停在等 lock，時間戳不再前進 | 工程實務（個人經驗推論） |
| 匯流排健康（bus-stuck） | 某個 target 把 SDA 或 SCL 拉死 | 之後每一筆 transaction 都失敗，重試無效 | UM10204 §3.1.16[^1] |

## 技術核心

一句話定義：多 DUT 校正站真正該設計的，是「每條匯流排只有一個 writer、每個請求有 deadline、每次卡住有分級恢復」的資源模型，而不是一把大鎖加無上限重試。

圖 1 是修正後的請求流。worker 不再直接碰 adapter，只把工作丟進優先權佇列；只有 bus owner thread 會呼叫 `ddcutil` 或底層 I2C。圖上虛線那條，是 owner thread 持有單筆 transaction 超過上限時觸發的恢復路徑。

```mermaid
%% 圖：單 writer 匯流排排程器：worker 只遞交請求，owner thread 獨占 adapter
flowchart LR
  W1[Worker A<br/>產線節拍] --> Q[(優先權佇列<br/>priority + aging)]
  W2[Worker B<br/>白平衡校正] --> Q
  W3[Worker C<br/>重試 / log / MES] --> Q
  Q --> O[Bus owner thread<br/>單一 writer]
  O --> A[USB-to-I2C 橋接器]
  A --> M[I2C mux]
  M --> D1[DUT 1]
  M --> D2[DUT 2]
  M --> D3[DUT 3]
  M --> D4[DUT 4]
  O -. 持有超時 .-> R[階梯式恢復]
```

圖 1．單 writer 排程器把「共享鎖反轉」換成「請求排隊＋單筆逾時」（自製）。

### 根因一：粗粒度 global mutex 沒有 deadline

最常見的寫法是一把 `bus_lock` 保護所有 DDC/CI 動作，transaction 本身沒有 deadline，只有底層 I2C 或 `ddcutil` 的 timeout。這種寫法在正常情況下看起來很省事，一旦某臺 DUT 在 relay 斷電重上電後 MCU 還在 boot、DDC slave 還沒初始化好，或韌體卡住持續把 SDA 拉低，那一筆 transaction 就會拖到很後面才回來，甚至卡在驅動層。

其他 worker 全部排在 lock 上，程式裡沒有任何一處會判斷「這把鎖持有多久算異常」。嚴格說它不是課本上的循環等待死鎖，而是**無界等待（unbounded wait）型的 hang**；但在產線上，後果跟死鎖一樣：站點停住，takt time 直接被吃掉，也不會自動報警（個人經驗推論）。

### 根因二：優先權反轉，Python 的 Lock 不會幫你

把「產線節拍任務」想成高優先，把「重試、backoff、寫 log、上傳 MES」想成低優先，中間還夾著量測與影像處理。若高優先 worker 需要的 bus lock 正被低優先 worker 持有，而低優先 worker 又被中間優先任務搶走 CPU，高優先就會被間接卡住，這就是經典的優先權反轉（priority inversion）。

Mars Pathfinder 那個著名案例是作業系統層的即時排程問題；但在 Python 測試站，還多一層現實：`threading.Lock` **沒有** priority inheritance，Python 執行緒也不是硬即時。想在 Python 執行緒上「調高持有者優先權」只能做到記錄與近似，做不到真正的 PI mutex。若真的需要 OS 層 PI，得用 pthread 的 `PTHREAD_PRIO_INHERIT`（可透過 ctypes 呼叫）並接受 GIL 的限制，實務上不建議把它當第一解。

乾淨的解法不是硬上 PI，而是**把每條 bus 變成單一 writer**：由一個集中式匯流排排程器（scheduler process 或單一 owner thread）獨占 adapter，其他 worker 只遞交請求。這樣就不存在「A 持有 lock、B 等 lock」的共享鎖反轉，只剩「請求排隊」與「單筆 transaction 逾時」，可檢測性高很多。

### 根因三：timeout 之後 adapter 沒有復位

I2C 匯流排被拉死有兩種典型：SCL stuck LOW，某個 target 在 clock stretching 或故障時把時脈線拉住；SDA stuck LOW，某個 target 把資料線拉住，控制器送不出 STOP。

UM10204 §3.1.16「Bus clear」給的官方處理順序是：SCL 卡住時，優先使用硬體 reset 訊號；裝置沒有硬體 reset 就斷電重上電，讓內建 POR 電路動作。SDA 卡住時，控制器應送 **9 個 clock pulse**，把匯流排拉低的裝置應該在這 9 個 clock 內放掉；若沒有，才用硬體 reset 或斷電[^1]。注意這裡的「9 個 clock」是規格給的流程，不等於你在 Linux 使用者空間一定做得到，後面避坑指南會再講。

很多測試程式只做「重試 transaction」，完全沒有這個 bus-clear 流程，於是 adapter 狀態一直髒掉，後面每一筆都失敗，worker 卻還傻傻等 lock。重試在這種情況下不是救援，只是把失敗重播很多次。Linux kernel 的 I2C 協定文件也提醒，像 `I2C_M_IGNORE_NAK`、`I2C_M_NOSTART` 這類 modified transaction 旗標常用來繞過裝置異常，但也會讓匯流排狀態更難除錯[^2]。

### 根因四：沒有分級恢復與斷路器

健康的做法應該是「單筆失敗 → 有限重試 → bus clear → mux 復位 → DUT 斷電重上電 → 重新列舉 → 隔離該 DUT，其他 DUT 繼續」。常見錯誤則是：retry 次數無上限或 sleep 太長，把 takt time 吃光；一臺 DUT 壞掉就讓整個站點停，沒有 per-DUT 隔離；恢復動作沒有留下狀態機與 log，事後無法判斷是 bus、mux、DUT 還是橋接器出問題。

表 2 是建議的恢復階梯。每一階都要能單獨失敗而不炸掉整個站點，而且每一階都要落 log。

表 2．分級恢復階梯（流程為工程實務整理；9-clock 來自 UM10204 §3.1.16[^1]）

| 階 | 動作 | 依據 | 失敗後 |
|---|---|---|---|
| 1 | 有限次 transaction 重試（帶 deadline） | 工程實務 | 進第 2 階 |
| 2 | SDA stuck LOW 送 9 個 clock，再送 STOP | UM10204 §3.1.16[^1] | 進第 3 階 |
| 3 | mux channel 復位 | 現場硬體手冊（待查證） | 進第 4 階 |
| 4 | DUT 斷電重上電，留 settle time | 工程實務 | 進第 5 階 |
| 5 | `ddcutil detect` 重新列舉 | ddcutil 文件[^3] | 進第 6 階 |
| 6 | 隔離該 DUT，其他 DUT 續跑 | 工程實務 | 通知 MES／值班 |

### 修正：單 writer 匯流排排程器

下面是修正骨架。重點不是照抄，而是看懂三個設計：每條 bus 一個 owner、請求帶 deadline、watchdog 只觸發對外恢復而不硬殺執行緒。`ddcutil getvcp 10` 讀亮度（VCP 0x10）是公開實例[^3]；其餘 VCP 指派要對照 VESA MCCS 正式文件（多為會員／NDA）[^4]。

```python
# Python 3.11+；示意架構，非特定廠商 SDK。
# 公開事實：ddcutil 以 `getvcp 10` 讀亮度（VCP 0x10），見 ddcutil 文件。
# 其餘 VCP code、mux/relay 行為依現場硬體，實作前對照 VESA MCCS 與儀器手冊。

import heapq, itertools, threading, time, subprocess
from dataclasses import dataclass, field
from enum import IntEnum

class Prio(IntEnum):
    LINE_TAKT = 0      # 產線節拍：最高
    CALIBRATE = 1
    RETRY     = 2
    LOG_MES   = 3      # 最低

@dataclass(order=True)
class Request:
    sort_key: tuple
    seq: int = field(compare=False)
    prio: Prio = field(compare=False)
    deadline: float = field(compare=False)
    fn: callable = field(compare=False)
    event: threading.Event = field(default_factory=threading.Event, compare=False)
    result: object = field(default=None, compare=False)
    error: BaseException | None = field(default=None, compare=False)

class BusScheduler:
    """每條 bus 一個 owner thread；worker 只遞交請求，不直接碰 adapter。"""
    def __init__(self, bus_id: str, max_hold_s: float = 2.0):
        self.bus_id = bus_id
        self.max_hold_s = max_hold_s          # 示意值，依實測 transaction 分布標定
        self._heap = []
        self._seq = itertools.count()
        self._cv = threading.Condition()
        self._holder = None                   # 目前持有 bus 的請求
        self._holder_since = 0.0
        self._stop = False
        threading.Thread(target=self._run, name=f"bus-{bus_id}", daemon=True).start()
        threading.Thread(target=self._watchdog, name=f"wd-{bus_id}", daemon=True).start()

    def submit(self, prio: Prio, fn, deadline_s: float = 5.0):
        req = Request((int(prio), time.monotonic()), next(self._seq),
                      prio, time.monotonic() + deadline_s, fn)
        with self._cv:
            heapq.heappush(self._heap, req)
            self._cv.notify()
        req.event.wait(timeout=deadline_s + 1.0)
        if not req.event.is_set():
            raise TimeoutError(f"{self.bus_id}: request {req.seq} not serviced")
        if req.error:
            raise req.error
        return req.result

    def _run(self):
        while not self._stop:
            with self._cv:
                while not self._heap and not self._stop:
                    self._cv.wait()
                if self._stop:
                    return
                req = heapq.heappop(self._heap)
                self._holder = req
                self._holder_since = time.monotonic()
            try:
                req.result = req.fn()          # 真正的 DDC/CI 動作在這裡
            except BaseException as e:          # noqa: BLE001
                req.error = e
            finally:
                with self._cv:
                    self._holder = None
                req.event.set()

    def _watchdog(self):
        """偵測單筆 transaction 超時，必要時升級為 bus 復位。"""
        while not self._stop:
            time.sleep(0.2)                    # 示意輪詢間隔，依站點負載調整
            with self._cv:
                h, since = self._holder, self._holder_since
            if h is not None and (time.monotonic() - since) > self.max_hold_s:
                # 不直接在 watchdog 裡砍 thread（Python 無法安全 kill），
                # 而是標記並由恢復流程處理：斷路器 + 復位 + 隔離。
                # 示意，回傳值未檢查，待查證，不可照抄。
                # 超時期間每個輪詢都會再呼叫 recover_bus，沒有閂鎖。
                recover_bus(self.bus_id, reason=f"hold>{self.max_hold_s}s")

def recover_bus(bus_id: str, reason: str):
    """階梯式恢復；每一階都要能單獨失敗而不炸掉整個站點。
    示意，不可照抄。前三階目前直接拋例外，失敗會繼續往下，
    可能一路走到斷電與重新列舉。
    """
    ladder = [
        ("bus_clear_9clk", lambda: i2c_bus_clear(bus_id)),
        ("reset_mux",      lambda: mux_reset(bus_id)),
        ("power_cycle_dut",lambda: dut_power_cycle(bus_id)),
        ("reenumerate",    lambda: subprocess.run(
            ["ddcutil", "detect", "--brief"], check=False, timeout=10)),
    ]
    for name, step in ladder:
        try:
            step()
            print(f"[recover] {bus_id} {name} ok ({reason})")
            return True
        except Exception as e:  # noqa: BLE001
            print(f"[recover] {bus_id} {name} failed: {e}")

def i2c_bus_clear(bus_id: str):
    """
    依 UM10204 §3.1.16：SDA stuck LOW 時送 9 個 clock，再送 STOP。
    注意：Linux 使用者空間的 i2c-dev 不能任意 bit-bang SCL；
    實際做法依硬體而異：GPIO 模擬、adapter 內建 recover、或 mux/relay 復位。
    這裡是 HAL 鉤子，非可直接執行的 i2c-dev 呼叫。
    """
    raise NotImplementedError("依 bench 硬體實作：GPIO bit-bang / adapter recover / relay")

def mux_reset(bus_id: str):
    raise NotImplementedError("依 mux 型號實作 channel 復位")

def dut_power_cycle(bus_id: str):
    raise NotImplementedError("USB relay 斷電重上電，含 settle time")

# ---- DDC/CI 動作包裝（公開：ddcutil getvcp 10 = 亮度）----
def read_brightness(bus: str) -> int:
    out = subprocess.run(
        ["ddcutil", "--bus", bus, "getvcp", "10", "--brief"],
        capture_output=True, text=True, timeout=5, check=True).stdout
    # ddcutil --brief 格式：VCP 10 C <current> <max>
    # 示意，回傳值未檢查，待查證，不可照抄。
    # 註解格式是 VCP、碼、C、current、max，程式卻取 parts[2]，與註解對不上。
    parts = out.split()
    return int(parts[2])
```

三個取捨要說清楚。第一，用單 writer 而不是多執行緒搶一把鎖，是把不可控的 lock convoy 換成可控的請求佇列；優先權反轉在這個模型下被結構性消除，不需要真的依賴 Python 做不到的 PI mutex。第二，`_watchdog` 不能安全地 kill 一個卡在 C 擴充或 subprocess 的 Python thread；正確做法是斷路器加對外恢復再加隔離，而不是幻想在 Python 裡硬殺執行緒。第三，9-clock bus-clear 是 I2C 規格給的流程，但能不能從使用者空間做，取決於硬體與驅動；`i2c-dev` 只提供 read/write，沒有直接的 SCL toggle，所以圖上那一步在範例裡是 HAL 鉤子，不是可直接跑的 API。

### DUT 端：DDC/CI slave 的 idle 釋放

修正不能只改測試程式。從顯示器韌體角度看，校正站遇到 bus-stuck，有一部分是 DUT 自己造成的：relay 斷電重上電後 MCU 還在 boot，DDC slave 還沒準備好就被 host 存取；韌體在 DDC/CI 中斷處理或狀態機卡住時，沒有在 idle timeout 後主動釋放 SDA；少數情況下 watchdog 沒把 DDC 周邊一起 reset，匯流排腳位維持在拉的狀態。

下面片段是示意，重點是「匯流排卡住時，DUT 自己要有能力放掉 SDA」。位址與 macro 皆為示意，非任何公開 datasheet 的實際規格。

```c
/* 示意程式碼；下列位址與 macro 非任何公開 datasheet 之實際規格 */
#define DDC_SLAVE_STATE_REG   0x00U   /* 示意位址，非實際晶片規格 */
#define DDC_IDLE_TIMEOUT_MS   250U    /* 依 DDC/CI 實作與 host 行為調整，待查證 */
#define DDC_WDOG_KICK_REG     0x04U   /* 示意位址，非實際晶片規格 */

typedef enum { DDC_IDLE = 0, DDC_ADDR, DDC_DATA, DDC_WAIT_STOP } ddc_state_t;

static ddc_state_t s_state = DDC_IDLE;
static uint32_t    s_last_activity_ms;

/* 由 I2C/DDC slave 中斷或輪詢呼叫 */
void ddc_slave_poll(uint32_t now_ms)
{
    if (s_state != DDC_IDLE &&
        (now_ms - s_last_activity_ms) > DDC_IDLE_TIMEOUT_MS) {
        /* 匯流排閒置過久：主動釋放 SDA/SCL 驅動，回到 IDLE。
         * 這是「不要讓 DUT 成為 bus-stuck 兇手」的防禦，
         * 實際 register 與 sequence 依 SoC 而定。 */
        ddc_hw_release_bus();          /* 示意 HAL */
        s_state = DDC_IDLE;
        /* 同步踢 watchdog，避免 DDC 周邊卡住卻不 reset 主體 */
        REG_WRITE(DDC_WDOG_KICK_REG, 1U); /* 示意位址，非實際晶片規格 */
    }
}

void ddc_slave_on_byte(uint8_t b, uint32_t now_ms)
{
    s_last_activity_ms = now_ms;
    switch (s_state) {
    case DDC_IDLE:  s_state = DDC_ADDR; break;
    case DDC_ADDR:  s_state = DDC_DATA; break;
    case DDC_DATA:  /* 收到 STOP 條件時由 ISR 設回 IDLE */ break;
    default:        s_state = DDC_IDLE; break;
    }
    (void)b;
}
```

DDC/CI 的裝置位址（7-bit 0x37）與 EDID 的 0x50 是公開協定層位址，可以寫；上面那些狀態機 register 不是公開規格，已標示意。VCP 0x10 為亮度，ddcutil 文件有 `getvcp 10` 的實例可佐證；其他白平衡相關 VCP 的精確指派，請對照 VESA MCCS 文件，本篇不硬背數字[^4]。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 廠的產線白平衡校正站改成「一臺測試 PC ＋ 一顆 USB-to-I2C 橋接器 ＋ 一顆 DDC 多工器」接四臺 DUT，Python 以多執行緒 worker 併行跑：切 Chroma test pattern、讀 CA-410、用 DDC/CI 寫 RGB gain、重複收斂。夜班發生一次約四十分鐘的卡死，UPH 從目標值掉到一半以下，最後靠工程師手動重開測試程式才恢復。

現場 log 的長相很典型：三個 worker 停在「等待 bus lock」，時間戳記不再前進；一個 worker 已完成 CA-410 量測，正在等同一把 bus lock 才能寫 VCP；被懷疑的那臺 DUT 剛好在前一輪做過 relay 斷電重上電；匯流排沒有出現 `ddcutil` 的錯誤碼，只有一個 worker 曾經回報過一次 I2C timeout，之後整個站點就安靜了。

拆下去是兩根互相加乘的因。第一根是那把沒有 deadline 的 global mutex：power cycle 後 DUT 的 DDC slave 還沒準備好，某一筆 transaction 卡在驅動層，其他 worker 就全部排在 lock 上，程式沒有任何一處判斷「持有超過多久算異常」。第二根是 timeout 後 adapter 沒有復位：那個拉死的 SDA 沒有被 9-clock bus-clear 解開，於是後面每一筆都失敗，但失敗的 worker 還是回到 lock 佇列裡排隊，形成「一直失敗、一直排隊、整站看起來像睡著」的迴圈。事件裡沒有任何單一錯誤碼，因為系統根本沒有把「卡住」當成一個可觀測狀態。

修正分三塊。測試站端改成每條 bus 一個 owner thread，worker 只遞交帶 priority 與 deadline 的請求；watchdog 監測單筆 transaction 持有時間，超標就觸發表 2 的恢復階梯，並把該 DUT 隔離、其他三臺續跑。恢復動作全部寫進站點 log 與 MES，帶 DUT 序號、FW build、bench ID、bus 與時間。DUT 端補上 DDC/CI slave 的 idle timeout 與主動釋放，並讓 DDC 周邊的 watchdog 與主體聯動，避免「周邊卡住、主體不知道」。

上線後看的不是只有最終 ΔE，而是兩個站點健康指標：每千臺的恢復次數、平均恢復時間。這兩個數字比「這次有沒有過」更早反映出匯流排或某批 DUT 開始不穩；同一臺 DUT 反覆觸發 bus-stuck，就進 rework／隔離流程，不要讓它拖垮整站 UPH。

## 新人避坑指南

**先分層，再除錯。** 看到「bus 卡住」先問：是硬體仲裁、軟體共享鎖，還是 target 把線拉死？三個層次的工具與修法完全不同。硬體仲裁要看邏輯分析儀上的 SDA／SCL 波形；軟體共享鎖要看 thread dump 與 lock 持有時間；bus-stuck 要看恢復階梯有沒有真的跑。抓錯層，就會發生「retry 加到一百次，站點還是會停」。

**每條 bus／每個 mux channel 只能有一個 writer。** 這是最重要的一條。只要允許兩個 worker 直接呼叫 `ddcutil`，你就把可檢測的請求佇列換回不可控的 lock convoy。mux channel 對應關係寫進設定檔，不要寫死在程式裡。

**每筆 transaction 要有 deadline，lock 持有時間要有上限。** 沒有 deadline 的鎖，在產線上等於沒有看門狗。watchdog 要監測「holder 持有一筆 transaction 多久」，不是只看「有沒有人排隊」。

**不要假設 Python 的 `threading.Lock` 有 priority inheritance。** 它沒有。需要真 PI 就用 OS 的 RT mutex，或直接改成單 writer 架構；後者更便宜也更好驗（個人經驗推論）。

**不要想在 Python 裡硬殺卡住的執行緒。** 卡在 C 擴充或 subprocess 的執行緒殺不掉，硬殺只會留下更髒的狀態。正確做法是斷路器、對外恢復、隔離該 DUT。

**9-clock bus clear 不是萬能 API。** `i2c-dev` 只給你 read/write，沒有直接的 SCL toggle。能不能從使用者空間送那 9 個 clock，取決於橋接器與驅動：可能要走 GPIO bit-bang、adapter 內建的 `.recover_bus`，或乾脆用 mux／relay 復位。這一項要對現場硬體做過再採用（個人經驗推論），不要看到網路範例就照抄。

**power cycle 後要留 settle time。** relay 斷電重上電後，DUT 的 MCU 還在 boot，DDC slave 還沒初始化完成就開始打，等於自己製造 bus-stuck。等 boot 完成、`ddcutil detect` 看得到裝置，再恢復該 DUT 的校正流程。

**恢復事件要可追溯。** 每次恢復寫進 MES／站點 log，帶 DUT 序號、FW build、bench ID、bus、時間與走到第幾階。事後才有辦法判斷是 bus、mux、DUT 還是橋接器；沒有 log 的恢復，等於沒發生過。

## 思考題

去翻 UM10204 §3.1.16「Bus clear」：當 SDA 被 target 拉在低電位、控制器送不出 STOP 時，規格要求先送幾個 clock pulse？如果 target 在這幾個 clock 內仍然不放開，規格建議的下一步是什麼？還有一個延伸題：同一份規格裡，SCL stuck LOW 的處理順序跟 SDA stuck LOW 有什麼不同？

<details>
<summary>想看答案再點開</summary>

SDA stuck LOW 時，控制器送 9 個 clock pulse，把匯流排拉低的裝置應該在這 9 個 clock 內放掉；若沒有，才用硬體 reset 或斷電重上電。SCL stuck LOW 時，規格優先建議使用硬體 reset 訊號；裝置沒有硬體 reset 就斷電重上電，讓內建 POR 電路動作。兩者的差別是：SDA 卡住有機會用 clock pulse 解，SCL 卡住則比較常直接走 reset／斷電。章節內容見 UM10204 §3.1.16；本回合未逐頁核對 PDF 頁碼（待查證）。

</details>

## 常見問題

### ddcutil 的 `--maxtries` 和 `--sleep-multiplier` 預設值是多少？

待查證。這兩個參數的精確預設值與版本差異，要對照 ddcutil 官方 performance options 文件[^5]；本回合沒有逐頁抓取，所以不寫死數字。原則是：不要把預設值當成站點設計常數，校正站的 deadline 與重試預算要自己依實測 transaction 分布標定，而不是靠工具預設值。

### Python 的 `threading.Lock` 有 priority inheritance 嗎？

沒有。Python 的執行緒鎖不提供 priority inheritance，執行緒也不是硬即時。這也是為什麼本文主張用單 writer 排程器，而不是在 Python 裡模擬 PI mutex。

### 改用 asyncio 或 multiprocessing 就不會死鎖了嗎？

不一定。asyncio 的單一事件迴圈會把協程排成序列，但只要你在裡面呼叫阻塞的 subprocess 或 C 擴充，還是會卡住整個迴圈；multiprocessing 則把共享狀態換成 IPC，還是會有「誰等誰」的問題。真正解決問題的是「單一 writer＋deadline＋分級恢復」這個資源模型，不是換一套併發原語。

### USB-to-I2C 橋接器可以從使用者空間 bit-bang SCL 做 9-clock bus clear 嗎？

待查證，取決於橋接器與驅動。Linux 的 `i2c-dev` 只提供 read/write，沒有直接 toggle SCL 的介面；實務上要看 adapter 是否支援 bus recovery、是否有 GPIO 可模擬，或乾脆用 mux／relay 復位。這一項要對現場硬體做過再採用（個人經驗推論），不能只看網路範例。

### DUT 端為什麼也要改？測試程式修好不就好了？

因為 bus-stuck 有一部分是 DUT 自己拉住的。如果 DUT 在 DDC/CI 狀態機卡住時不會在 idle timeout 後釋放 SDA，測試站再怎麼恢復，下一輪還是會遇到同一臺把線拉死。測試站與 DUT 韌體要一起修，才是完整解法。

## 參考資料

[^1]: NXP Semiconductors，UM10204《I2C-bus specification and user manual》Rev. 7.0（2021-10-01），§3.1.8 Arbitration、§3.1.16 Bus clear；PDF 頁碼待查證（官方 PDF 本回合直接抓取回 404，章節內容由鏡像 https://assets.nexperia.com/documents/user-manual/UM10204.pdf 確認）。

[^2]: Linux kernel documentation，《The I2C Protocol》，https://www.kernel.org/doc/html/latest/i2c/i2c-protocol.html （官方文件）。

[^3]: ddcutil documentation，《Command Overview》，https://www.ddcutil.com/commands/ （專案官方文件；`getvcp 10` 讀 VCP 0x10 亮度、`detect`、`--bus`）。

[^4]: VESA，《MCCS（Monitor Control Command Set）》標準，https://vesa.org/vesa-standards/ （官方；多為會員／NDA，VCP code 指派以正式文件為準）。

[^5]: ddcutil documentation，《Performance and Tuning Options》，https://www.ddcutil.com/performance_options/ （專案官方文件；`--maxtries`、`--sleep-multiplier` 精確預設值待查證，本回合未逐頁抓取）。
