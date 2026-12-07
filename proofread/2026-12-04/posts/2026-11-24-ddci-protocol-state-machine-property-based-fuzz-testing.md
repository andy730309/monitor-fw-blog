---
title: "寫了 50 個測資都過，產線還是偶發 fail？用屬性基礎測試與模糊測試逼出 DDC/CI 狀態機的死角"
date: 2026-11-24
tags: [DDC/CI, MCCS, pytest, hypothesis, 自動化測試, 產線校正]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "夜間 DDC/CI regression 卡在 92%？你的腳本把 ddcutil 當同步 RPC 在用"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-24
---

## 前置知識

先把 DDC/CI 想成對講機，不是 REST API。

主機（PC 或產線腳本）透過 I2C 呼叫顯示器，裝置位址 0x37，說「我要讀 VCP 0x10」。螢幕只有一個很小的處理器在聽，它得先把封包收完、檢查長度、查 VCP 表、套用、再回一句「值是 50」。中間沒有連線、沒有 session、沒有排隊保證；匯流排是共用的，別的裝置或別的程式插一句話，你這句就可能被吃掉 [^1]。

所以「測過」到底是什麼意思？多數人寫的測試長這樣：設 50，讀回來 50，pass。這種叫範例導向測試（example-based testing），驗的是「我想到的那幾個輸入」。它有個致命盲點：你只會想到正常值。0 到 100 之間測試全過，不代表 101、-1、`ff`、空字串丟進去之後螢幕還活著。

屬性基礎測試（property-based testing）換一個問法：不問「輸入 50 會得到 50」，而問「**任何**合法值寫進去，讀回來都應該在一個量化步級之內」。你把「不變式」寫下來，工具幫你生幾十組輸入去找反例，找到之後再自動縮小（shrink）成最短的失敗案例。hypothesis 就是 Python 裡做這件事的套件，`@given` 掛上去，策略（strategy）描述輸入空間，反例會自動簡化 [^2]。

模糊測試（fuzz testing）再往前一步：故意丟垃圾。非法 feature code、超界數值、殘缺封包。斷言的重點不是「有沒有回錯誤」，而是「回完錯誤之後，下一句正常命令還能不能通」。這一條，就是產線間歇性失敗的分水嶺。

## 技術核心

DDC/CI 是 MCCS 定義、跑在 I2C 上的主從命令集（待查證）：Host 送 Get／Set VCP Feature，Sink 回結果碼，就這麼多。一次讀取在協定層長這樣：Host 送 Get VCP Feature Request，Sink 回結果碼與目前值。看起來單純，問題全藏在「Sink 收到不該收的東西時怎麼辦」。

```mermaid
%% 圖：DDC/CI Get VCP Feature 的請求與回應
sequenceDiagram
    participant T as 測試腳本（pytest）
    participant D as ddcutil
    participant B as I2C 匯流排（0x37）
    participant S as Scaler DDC 狀態機
    T->>D: getvcp 10
    D->>B: Get VCP Feature 0x10
    B->>S: 命令封包
    alt 正常路徑
        S-->>B: 結果碼 00h ＋ 目前值
        B-->>D: ACK 與資料
        D-->>T: returncode 0、Value
    else 忙碌／不支援／逾時
        S-->>B: NAK 或無回應
        B-->>D: 匯流排錯誤
        D-->>T: returncode 非 0、錯誤字串
    end
```

圖 1．DDC/CI 讀取命令的請求與回應（依 MCCS／ddcutil 公開說明繪製；欄位細節待查證）

### 三種失敗模式，測試要分開打

實務上 DDC/CI 出錯不是一種，至少三種，而且症狀長得很像：

表 1．DDC/CI 三種失敗模式與可觀測差異

| 失敗模式 | 現象 | 腳本看得到的東西 | 常見誤判 |
| --- | --- | --- | --- |
| 命令被丟棄 | 值沒變，畫面正常 | returncode 非 0、`bus conflict` 之類字串 | 以為是線材或 DUT 壞了 |
| 值被夾住但不回報 | 寫 100，實際停在 80 | returncode 0、讀回值不符 | 以為校正演算法不收斂 |
| 狀態機卡在忙 | 之後每筆命令都逾時 | 連續多筆失敗、`detect` 抓不到螢幕 | 以為是 I2C 匯流排被別的程式佔住 |

第三種最惡劣。它會讓整站停擺，而且重開機或插拔 HPD 之後又好了，所以永遠被歸類成「偶發」。

### 狀態機的錯誤出口設計

```mermaid
%% 圖：DDC/CI 命令處理狀態機（示意，實際轉移與逾時值待查證）
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RX: 收到命令封包
    RX --> CHECK: 收完長度與 checksum
    CHECK --> EXEC: VCP 存在且參數合法
    CHECK --> NAK: VCP 不支援或長度錯誤
    EXEC --> RESP: 套用設定
    RESP --> IDLE: 送出結果碼
    NAK --> IDLE: 回錯誤碼後立刻歸位
    EXEC --> STUCK: 等內部資源逾時
    STUCK --> IDLE: 僅 watchdog 或 HPD toggle 可救
```

圖 2．DDC/CI 命令處理狀態機與錯誤出口（狀態命名與逾時值為示意，非晶片規格）

差別就在 `NAK → IDLE` 那條邊。有寫，非法命令只是被拒絕；沒寫，狀態機停在 `EXEC` 等一個永遠不會到的資源，整顆 DDC 任務從此不回應。這條邊在正常測試裡永遠走不到，因為正常測試不會送非法命令。

### 屬性測試：把「應該相等」寫成不變式

以下程式碼用 ddcutil 當傳輸層。`getvcp`、`setvcp`、`--display`、`--bus`、feature code 以十六進位表示，這些用法已查證 [^1]；I2C 位址 0x37 是 MCCS 公開定義；逾時、重試次數、退避間隔與狀態機轉移則是示意值，不是晶片規格，也沒有公開文件可逐位對照 [^3]。

```python
# -*- coding: utf-8 -*-
"""DDC/CI 狀態機的屬性測試與模糊測試（示意）

已查證：ddcutil 的 getvcp/setvcp/detect、--display、--bus、feature code 十六進位。
已查證：DDC/CI 裝置位址 0x37（MCCS 公開定義）。
示意：ACK 逾時、重試次數、退避間隔、狀態機轉移，皆非實際晶片規格，待查證。
"""
from __future__ import annotations

import re
import subprocess
import time
from dataclasses import dataclass

from hypothesis import HealthCheck, given, settings, strategies as st

DDC_CI_ADDR = 0x37        # 已查證：MCCS/DDC/CI 公開裝置位址
RETRY_MAX = 3             # 示意
BACKOFF_BASE_S = 0.2      # 示意，待查證
BUS = 1                   # 示意：依 bench 而定，不是晶片規格


@dataclass
class Result:
    ok: bool
    value: int | None
    raw: str


def ddc(display: int, feature: str, value: int | None = None, timeout: float = 5.0) -> Result:
    """已查證：getvcp <feature> / setvcp <feature> <value>，--display 選顯示器。"""
    verb = "getvcp" if value is None else "setvcp"
    cmd = ["ddcutil", "--display", str(display), "--bus", str(BUS), verb, feature]
    if value is not None:
        cmd.append(str(value))
    try:
        p = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout)
    except subprocess.TimeoutExpired as exc:          # timeout 5 秒為示意
        return Result(False, None, f"timeout: {exc}")
    raw = p.stdout + p.stderr
    m = re.search(r"Value:\s*(\d+)", raw)
    return Result(p.returncode == 0, int(m.group(1)) if m else None, raw)


def ddc_retry(*args, **kwargs) -> Result:
    """重試包裝：單次暫時失敗不該直接判整站 rework。重試次數與退避為示意。"""
    last = Result(False, None, "")
    for attempt in range(RETRY_MAX):
        last = ddc(*args, **kwargs)
        if last.ok:
            return last
        time.sleep(BACKOFF_BASE_S * (2 ** attempt))
    return last


@given(
    display=st.integers(min_value=1, max_value=4),
    feature=st.sampled_from(["10", "62"]),      # 0x10 亮度已查證；0x62 子欄位待查證
    value=st.integers(min_value=0, max_value=100),
)
@settings(max_examples=50, suppress_health_check=[HealthCheck.too_slow])
def test_write_read_invariant(display: int, feature: str, value: int) -> None:
    """不變式：合法值寫入後讀回，誤差不得超過一個量化步級。"""
    write = ddc_retry(display, feature, value)
    read = ddc_retry(display, feature)
    assert read.ok, f"getvcp 0x{feature} 失敗：{read.raw}"
    if write.ok and read.value is not None:
        assert abs(read.value - value) <= 1, (
            f"0x{feature} 讀回 {read.value}，預期 {value}（量化步級示意為 1）"
        )
```

`max_examples=50` 是為了讓 nightly 跑得完，不是協定參數。hypothesis 的預設範例數由 `@settings` 控制，正式站台可以拉高，但別在 CI 上跟其他測試搶時間 [^2]。

### 模糊測試：斷言「之後還能活」

```python
@given(
    display=st.integers(min_value=1, max_value=4),
    bad_feature=st.sampled_from(["ff", "00", "gg", "100"]),
    bad_value=st.one_of(
        st.integers(min_value=-1000, max_value=-1),
        st.integers(min_value=101, max_value=10000),
    ),
)
@settings(max_examples=100, suppress_health_check=[HealthCheck.too_slow])
def test_recover_after_garbage(display: int, bad_feature: str, bad_value: int) -> None:
    """模糊：亂丟輸入後，合法的 getvcp 0x10 必須還讀得到，證明狀態機沒卡死。"""
    ddc_retry(display, bad_feature, bad_value)     # 這裡不看結果，重點是之後
    time.sleep(0.2)                                # 恢復等待為示意，待查證
    recovery = ddc_retry(display, "10")
    assert recovery.ok, f"非法輸入後 DDC/CI 未恢復：{recovery.raw}"
```

第二個測試是整篇最有價值的一行：它不驗錯誤碼，只驗存活。錯誤碼各家實作可能不同，但「之後讀不到」是任何規格都不允許的。

### 時序邊界：腳本端的節流不等於匯流排的負載

`setvcp` 之間塞 1 ms 還是 100 ms，看起來是腳本參數，其實決定你會不會撞上 bus conflict。ddcutil 每次呼叫都是獨立行程，行程啟動、開 `/dev/i2c-*`、送封包、關閉，這整段本身就是成本；你把 interval 壓到 1 ms，實際送出的請求並不會真的每 1 ms 一筆，而是排隊塞在核心層。斷言「跑完之後還能讀」比斷言「每筆都立刻成功」實際得多，因為前者驗的是 DUT，後者驗的是你 Linux 排程的運氣。

```python
@given(count=st.integers(min_value=5, max_value=50),
       interval_ms=st.floats(min_value=0.001, max_value=0.1))
@settings(max_examples=30, suppress_health_check=[HealthCheck.too_slow])
def test_rapid_writes_keep_alive(count: int, interval_ms: float) -> None:
    """時序邊界：連續寫入後 DUT 仍可正常讀取，且不得留下無法恢復的錯誤狀態。"""
    for i in range(count):
        ddc_retry(1, "10", i % 101)     # display 1 為示意
        time.sleep(interval_ms)         # 待查證：常數與單位註解不一致（變數名為 ms，sleep 單位是秒）
    assert ddc_retry(1, "10").ok, "快速連續寫入後 DDC/CI 失效"
```

### 結果要綁得住版本

測試跑完沒綁 build，等於沒跑。pytest 的 `--junitxml` 可把 `fw_build_hash`、`bench_id`、`dut_serial` 寫進 properties，失敗案例才追得回特定 FW 版本與站別。順帶提醒一個 CI 常見假綠燈：pytest 的結束碼 0 到 5 各有意義，其中 5 代表「沒收集到任何測試」，被 shell 的 `if` 當成 0 不奇怪，要另外擋（待查證）[^4]。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。以下數字為模擬設定，不是實測值。

某機種進入 PVT，白平衡校正站的重測率一直壓不下來。log 裡三種錯誤輪流出現：`bus conflict`、VCP 值與設定不符、`ddcutil detect` 抓不到螢幕。PE 的處理方式是重測，重測通常會過，於是結案；兩個禮拜後同一批面板又爆。

把這些 log 拉出來排時間軸，才看出規律：出問題的那幾台，前一步都跑過「VCP 掃描」腳本，那支腳本會把所有 feature code 從 0x00 掃到 0xFF，目的只是產出 capabilities 報告。掃到不支援的碼時，螢幕回 NAK，然後就沒有然後了。下一筆正常命令開始逾時，一路到有人拔插訊號線（等同 HPD 重新觸發）才恢復。

用模糊測試重現只花了十幾分鐘：連續送五個不支援的 feature code，接著讀 0x10，必掛。再用屬性測試掃合法值，抓到第二個問題：某些中間值寫進去會被夾到相鄰步級，但結果碼仍回成功，校正腳本以為寫進去了，閉環解算因此多跑一輪。

修正分兩邊。FW 端把錯誤出口補起來：VCP 不支援、長度錯誤、checksum 錯誤一律回錯誤碼後立刻回 `IDLE`；`EXEC` 階段的內部等待加上逾時，逾時後強制歸位並記錄一次錯誤計數；DDC 任務加 heartbeat，主迴圈發現它超過預算沒動就重啟任務。測試端把掃描腳本改成「掃完必跑一次恢復檢查」，並用 `ddc_retry` 包住每一筆操作，讓單次匯流排抖動不再直接判 rework。

上線後重測率從兩位數掉到個位數（模擬值）。真正讓它不再回頭的關鍵不是那顆 bug，是那支「掃完之後讀一次 0x10」的斷言從此留在 nightly 裡。

## 新人避坑指南

- `returncode 0` 只代表匯流排這一關過了。值有沒有真的套用、有沒有寫進非揮發區，要另外驗。ACK 在匯流排層，不在畫面層。
- 測試要斷言不變式，不要斷言實作細節。「讀回誤差 ≤ 1 個量化步級」比「讀回剛好 50」耐得住面板與 FW 版本差異。
- 模糊測試的重點是恢復，不是錯誤碼。錯誤碼各家不同，卡死是所有人都錯。
- 失敗反例要留。hypothesis 的 example database 會把縮小後的反例存下來，記得進版控或 artifact，不然換一台 CI runner 就消失。
- I2C 是共用資源。ddcutil 的鎖只約束願意配合的客戶端，你的腳本還是可能跟產線另一支程式對撞，序列化執行比事後重試便宜。
- 別在測試裡 `while True` 等穩定。等狀態、設上限，超時就 fail 並留下原始輸出。
- 三路儀器並行時，DDC/CI 是最慢也最容易被打斷的那一路。Chroma 2238 走 USB 3.0 或 1G Ethernet，CA-410 走自己的遠端介面，三者的節奏要進同一個佇列管，否則你會花一週追一個其實是排程問題的 bug [^5]。
- 測試要綁 `fw_build_hash` 與 `dut_serial`。沒有這兩個欄位，三個月後的 8D 只能靠記憶。

## 思考題

`ddcutil setvcp 10 50` 回傳 0，下一秒 `getvcp 10` 讀回 50。這樣就能保證螢幕亮度真的變了嗎？如果不行，還要多做哪兩件事才能讓「寫入成功」有商業意義（產線可放行、客退可舉證）？

<details>
<summary>提示</summary>

想想值存在哪裡、什麼時候才落到非揮發區，以及 host 讀回的值是從哪一份資料回答的。再看 MCCS 對儲存行為的定義（待查證具體章節）。
</details>

## 常見問題

### 為什麼不把 ddcutil mock 掉，跑純單元測試就好？

mock 測的是你對協定的想像，不是螢幕的行為。狀態機卡死、值被夾住、NAK 之後不歸位，這些都只有真 DUT 才會發生。單元測試可以留著測解析與重試邏輯，但驗收一定要有真機層。

### hypothesis 在 CI 上很慢，怎麼取捨？

把範例數壓低（nightly 50 到 100），並用 `@settings` 的 deadline 抓異常慢的案例。真正該保留的是「失敗反例」——已經抓到的反例改成固定參數的 regression test，就不必每次靠隨機再抽一次。

### 屬性測試和模糊測試差在哪？

屬性測試給合法輸入，驗不變式；模糊測試給非法輸入，驗系統還活著。前者抓「算錯」，後者抓「卡死」。產線間歇性失敗多半是後者。

### 這種測試該放在 nightly 還是產線站台？

nightly。產線站台的職責是校正與放行，不是找 bug；把隨機化測試放進站台只會讓 takt time 不穩。nightly 抓到問題後，再把它固化成站台的前置檢查。

## 參考資料

[^1]: ddcutil Documentation，Command Overview（官方），https://www.ddcutil.com/commands/ ，查閱 2026-11-24。`getvcp`／`setvcp`／`detect`、`--display`、`--bus`、feature code 以十六進位表示、需 i2c-dev 權限。

[^2]: Hypothesis Documentation（官方），https://hypothesis.readthedocs.io/ ，查閱 2026-11-24。`@given`、strategy、`@settings`、失敗案例縮小（shrinking）。

[^3]: VESA MCCS／DDC/CI（I2C 裝置位址 0x37 為公開定義）；ACK 逾時、重試與狀態機轉移細節需對照會員／NDA 文件，本文數值皆為示意（待查證）。

[^4]: pytest Documentation，Exit codes（官方），https://docs.pytest.org/en/stable/reference/exit-codes.html ，查閱 2026-11-24。結束碼 0–5 的意義，其中 5 為未收集到測試。

[^5]: Chroma ATE，Video Pattern Generator Model 2238 datasheet（官方），https://www.chromaate.com/downloads/catalogue/Video/2238-EN.pdf ，查閱 2026-11-24。USB 3.0 與 1G Ethernet 介面、VPG Master 軟體／SDK 遠端控制。CA-410 遠端指令集與 Chroma SDK 指令細節未取得公開逐條文件（待查證）。
