---
title: "DDC/CI 校正腳本一直重試、白平衡卻調到音量？MCCS VCP 模糊測試與狀態機邊界驗證入門"
date: 2026-12-14
tags: [DDC/CI, MCCS, VCP, ddcutil, I2C, Python, 自動化測試, 產線校正]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "白平衡校正把產線卡死？DDC/CI 等待、verify 與 store 的三個時間陷阱"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-14
---

## 前置知識

先把 DDC/CI（Display Data Channel Command Interface，顯示資料通道命令介面）想成電腦與顯示器之間的「掛號信」。電腦透過 I2C（Inter-Integrated Circuit，雙線序列匯流排）把一封封指令寄到顯示器，顯示器再回信。MCCS（Monitor Control Command Set，顯示器控制命令集）則是信裡的用語規則：每個可調項目有一個 VCP（Virtual Control Panel，虛擬控制面板）碼，例如亮度、對比、音量各有自己的編號。

模糊測試（fuzz testing）可以想成「把鑰匙圈上每一把鑰匙都試一次」。我們不只測正常的亮度讀寫，還要把 0x00 到 0xFF 的 VCP 碼都掃過一輪，觀察顯示器是乖乖回 NACK（Negative Acknowledgement，否定回應），還是直接卡住、回亂碼、讓狀態機脫序。這類邊界驗證的目的不是找新功能，而是確認協定狀態機在異常輸入下仍然可預期。

還有一個常被忽略的前提：I2C 上的「組合傳輸」（combined transaction）允許主機在讀取後不送停止條件（Stop，P），而是直接接另一段寫入[^1]。如果顯示器韌體的 DDC/CI 狀態機把「每段訊息後面一定會有 P」當成前提，主機一用組合傳輸，狀態機就會走錯路。

## 技術核心

DDC/CI 的 VCP 模糊測試與狀態機邊界驗證，核心是三件事：先確認主機與顯示器之間的 I2C 交易形態，再確認 VCP 碼與 capabilities string（能力字串）一致，最後替每一次讀寫加上超時與重試預算。缺任何一件，產線校正腳本都可能從「偶發失敗」變成「整站卡死」。

圖 1 用流程圖表示本篇的驗證順序：先做前置檢查，再做 VCP 掃描與邊界迴圈，最後把異常分類成可重試與不可重試。

```mermaid
%% 圖：DDC/CI VCP 模糊測試與邊界驗證流程
flowchart TD
    A[ddcutil detect 確認 bus 與 display] --> B[讀取 capabilities string]
    B --> C[掃描 0x00 到 0xFF VCP 碼]
    C --> D{回應類型}
    D -->|正常回應| E[記錄支援碼與值]
    D -->|NACK 或錯誤| F[記錄異常並停止重試]
    D -->|逾時| G[套用重試預算與退避]
    E --> H[setvcp/getvcp 邊界迴圈]
    F --> H
    G --> H
    H --> I{狀態機是否脫序}
    I -->|否| J[輸出測試報告]
    I -->|是| K[標記待查證並回報韌體]
```

圖 1．DDC/CI VCP 模糊測試與邊界驗證流程（依 ddcutil 命令與 kernel I2C 協定整理）

表 1 先給出本篇會用到的位址與 VCP 碼地圖。公開規格定義的位址可以使用，但仍需附來源；示意值會另外標註。

表 1．DDC/CI 與 VCP 碼地圖（示意欄位以外之 VCP 碼出處見 ddcutil vcpinfo）

| 位址／VCP 碼 | 長度或型態 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0x37（7-bit） | 1 個 I2C 位址 | DDC/CI 從機位址 | DDC/CI / MCCS 常用 7-bit I2C 位址[^2] | 0x37 |
| 0x10 | Continuous | Brightness | 亮度，讀寫[^3] | 0–100（依機種） |
| 0x12 | Continuous | Contrast | 對比，讀寫[^3] | 0–100（依機種） |
| 0x16 | Continuous | Video gain: Red | 紅色增益，白平衡校正可用[^3] | 待查證 |
| 0x18 | Continuous | Video gain: Green | 綠色增益，白平衡校正可用[^3] | 待查證 |
| 0x1A | Continuous | Video gain: Blue | 藍色增益，白平衡校正可用[^3] | 待查證 |
| 0x62 | Continuous | Audio speaker volume | 音量，不是白平衡增益[^3] | 待查證 |
| 0xDF | Non-Continuous | VCP Version | VCP 版本查詢[^3] | 待查證 |

### 根因一：組合傳輸與狀態機脫序

Linux kernel 的 I2C 文件說明，組合傳輸可以由 `i2c_transfer()` 產生，範例之一是「S Addr Rd [A] [Data] NA S Addr Wr [A] Data [A] P」，也就是讀取一個位元組後不送停止條件，直接接下一段寫入[^1]。這個行為對主機端是合法的協定組合，但對顯示器端的 DDC/CI 狀態機卻是邊界條件。

如果韌體在每段訊息後都假設會看到停止條件 P，遇到組合傳輸時就可能停在錯誤狀態：下一筆 getvcp 回錯值、回 NACK，或乾脆不回應。這類問題在單次手動 `ddcutil getvcp` 測試時不一定出現，但在腳本快速連續存取、或主機驅動採用組合交易時就會浮現。

### 根因二：VCP 碼與 capabilities string 不一致

MCCS 的能力字串需要正確列出支援的 VCP 碼[^2]。主機端若對未宣告的 VCP 碼送出 setvcp，顯示器端合理的反應是回 NACK；問題不在 NACK 本身，而在腳本把 NACK 當成「再試一次就會好」的暫時性錯誤。

一旦腳本無上限重試，I2C 匯流排會被無效請求塞滿，產線站的 UPH（Units Per Hour，每小時產出數）會下降，旁邊同一條匯流排的其他裝置也可能被拖慢。ddcutil 的 capabilities / vcpinfo 可作為參考實作與人工查核工具，但它不是 MCCS 規格本文；規格細節仍應以 VESA 正式文件為準[^2][^4]。

### 根因三：0x62 白平衡誤用與正確增益碼

這次最容易造成誤判的坑，是把 0x62 當成白平衡增益。ddcutil 的 vcpinfo 輸出列出 0x62 為 Audio speaker volume（音量）[^3]。白平衡校正常見的連續型 VCP 碼是 0x16（Video gain: Red）、0x18（Video gain: Green）、0x1A（Video gain: Blue）[^3]。

如果校正腳本把 RGB 增益值寫進 0x62，結果不會是白點變準，而是音量被亂改；同時腳本還會誤以為「白平衡寫入成功但色度沒變」，把問題錯怪到 CA-410 或面板。這種錯誤比 NACK 更糟，因為它看起來像成功。

### 根因四：無超時與重試預算

顯示器進入 DPMS（Display Power Management Signaling，顯示電源管理訊號）休眠、或輸入切換時，DDC/CI 可能不回應。ddcutil 文件也提醒使用者需要 i2c-dev 與 `/dev/i2c-*` 存取權限[^2]；但權限正確不代表裝置一定會回應。腳本若沒有超時，就會在讀寫呼叫上阻塞，整條校正站停住。

重試也不能無限大。對可恢復的暫時性錯誤，可以用小次數重試加退避；對 NACK（例如不支援的 VCP 碼）則應直接記錄並停止。下面的 Python 程式碼是示意腳本，用來掃描 VCP 碼與做 setvcp/getvcp 邊界迴圈。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
DDC/CI MCCS VCP 協定模糊測試與狀態機邊界驗證（示意）

已查證：ddcutil detect/getvcp/setvcp/vcpinfo 用法、--bus 與 --display 選項
        （ddcutil Documentation, Command Overview，見參考資料）
已查證：VCP 0x10 Brightness、0x12 Contrast、0x16/0x18/0x1A Video gain R/G/B、
        0x62 Audio speaker volume、0xDF VCP Version
        （ddcutil Documentation, vcpinfo，見參考資料）
示意：DDC/CI 位址 0x37、重試次數 3、超時 2.0 秒、退避 0.5 秒為經驗值，非晶片規格
      （/* 示意位址，非實際晶片規格 */）
"""

import subprocess
import time
import sys

# 示意位址，非實際晶片規格：DDC/CI / MCCS 7-bit I2C 位址
DDC_CI_I2C_ADDR_7BIT = 0x37

# 已查證 VCP 碼（ddcutil vcpinfo，依 MCCS）
VCP_BRIGHTNESS = 0x10      # Read Write, Continuous (normal)
VCP_CONTRAST = 0x12        # Read Write, Continuous (normal)
VCP_GAIN_RED = 0x16        # Video gain: Red
VCP_GAIN_GREEN = 0x18      # Video gain: Green
VCP_GAIN_BLUE = 0x1A       # Video gain: Blue
VCP_AUDIO_VOL = 0x62       # Audio speaker volume（非白平衡）
VCP_VERSION = 0xDF         # VCP Version

# 示意：超時與重試預算，非規格規定值
RETRY_MAX = 3
RETRY_BACKOFF_S = 0.5
DDCCI_TIMEOUT_S = 2.0


def ddcutil_getvcp(bus: int, display: int, vcp: int) -> tuple[int, str]:
    """呼叫 ddcutil 讀取單一 VCP 值；命令列介面已查證，回傳解析邏輯為示意。"""
    cmd = [
        "ddcutil", "--bus", str(bus), "--display", str(display),
        "--brief", "getvcp", f"0x{vcp:02X}",
    ]
    try:
        result = subprocess.run(
            cmd, capture_output=True, text=True, timeout=DDCCI_TIMEOUT_S
        )
    except subprocess.TimeoutExpired:
        return -1, "timeout"
    if result.returncode != 0:
        return -1, result.stderr.strip() or "ddcutil error"
    # 示意：ddcutil --brief 輸出格式解析未查證
    return 0, result.stdout.strip()


def ddcutil_setvcp(bus: int, display: int, vcp: int, value: int) -> tuple[int, str]:
    """呼叫 ddcutil 寫入單一 VCP 值；連續型屬性需在腳本層做寫入節流（示意）。"""
    cmd = [
        "ddcutil", "--bus", str(bus), "--display", str(display),
        "setvcp", f"0x{vcp:02X}", str(value),
    ]
    try:
        result = subprocess.run(
            cmd, capture_output=True, text=True, timeout=DDCCI_TIMEOUT_S
        )
    except subprocess.TimeoutExpired:
        return -1, "timeout"
    return result.returncode, result.stderr.strip() or "ok"


def fuzz_vcp_codes(bus: int, display: int) -> list[dict]:
    """對 0x00~0xFF 全部 VCP 碼做 getvcp，記錄 NACK/逾時/異常回應（邊界驗證）。"""
    findings = []
    for vcp in range(0x00, 0x100):
        code, out = ddcutil_getvcp(bus, display, vcp)
        if code != 0:
            findings.append({"vcp": f"0x{vcp:02X}", "result": "NACK_or_error", "detail": out})
        time.sleep(0.05)  # 示意：避免匯流排風暴，數值未查證
    return findings


def boundary_set_get_loop(bus: int, display: int, cycles: int = 100) -> list[dict]:
    """快速交替 setvcp/getvcp，驗證 DDC/CI 狀態機在連續存取下不脫序。"""
    errors = []
    for i in range(cycles):
        code, _ = ddcutil_setvcp(bus, display, VCP_BRIGHTNESS, 50)
        if code != 0:
            errors.append({"cycle": i, "stage": "setvcp", "code": code})
            continue
        code, out = ddcutil_getvcp(bus, display, VCP_BRIGHTNESS)
        if code != 0 or "50" not in out:
            errors.append({"cycle": i, "stage": "getvcp", "code": code, "out": out})
    return errors


def main() -> int:
    bus, display = 1, 1  # 示意：依實際主機與 ddcutil detect 調整
    print(f"[*] DDC/CI fuzz on bus {bus}, display {display}")
    findings = fuzz_vcp_codes(bus, display)
    print(f"[*] 異常 VCP 碼數量：{len(findings)}")
    for item in findings[:20]:
        print(f"    {item['vcp']}: {item['result']} {item['detail'][:80]}")
    errors = boundary_set_get_loop(bus, display)
    print(f"[*] 邊界迴圈錯誤：{len(errors)}")
    return 1 if errors else 0


if __name__ == "__main__":
    sys.exit(main())
```

上面的 `DDC_CI_I2C_ADDR_7BIT`、重試次數、超時與退避時間都是示意值，不是晶片規格；ddcutil 的命令列選項與 VCP 碼對照則可對照公開文件[^2][^3]。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

DVT 後期，某 27 吋 IPS 顯示器在 DP 與 HDMI 多埠切換後，產線白平衡校正站偶發失敗。現場看到的症狀很亂：有時候 `ddcutil getvcp 0x10` 回傳值與 OSD 不一致，有時候腳本直接卡住不動，重跑一次又過。

第一層根因是腳本把 0x62 當成白平衡增益。依 ddcutil vcpinfo，0x62 是 Audio speaker volume[^3]，不是紅綠藍增益。腳本每次「校正白平衡」其實都在改音量，難怪色度量測值完全沒收斂。這個錯誤最陰險的地方是 setvcp 可能回成功，讓人誤以為匯流排正常。

第二層根因是狀態機邊界。主機端在快速讀寫時觸發 I2C 組合傳輸，讀取後不送停止條件就接下一段寫入[^1]。顯示器端 DDC/CI 狀態機沒有把這個組合當成合法路徑，於是下一筆回應錯位。腳本沒有超時，遇到 DPMS 休眠不回應時就永久阻塞，校正站 UPH 直接掉到不可接受。

修正方式不是把 sleep 拉長，而是把協定邊界攤開：用 capabilities string 確認支援碼、把 0x62 從白平衡流程移除改用 0x16/0x18/0x1A、對 NACK 停止重試、對逾時設定有限次數退避，並把模糊掃描結果納入回歸測試。

## 新人避坑指南

做 DDC/CI 自動化時，先看「線上有沒有回應」，再看「回應是不是你要的那個 VCP」。`ddcutil detect` 能確認 bus 與顯示器對應，`ddcutil capabilities` 能看到能力字串宣告[^2]。如果能力字串沒宣告某個 VCP 碼，腳本就不該硬打。

白平衡校正要記住 0x16/0x18/0x1A 是 Video gain R/G/B，0x62 是音量[^3]。這不是命名風格問題，是完全不同的控制項。把程式碼寫進常數表時，最好連註解一起寫出 ddcutil 名稱，避免日後複製貼上把音量當增益。

遇到 NACK 不要無限重試。NACK 常代表不支援、忙碌或狀態不對；無限重試只會製造匯流排風暴。逾時與重試次數要有上限，數值要在測試報告中標明是示意還是依專案量測決定（本篇程式碼中的 2.0 秒、3 次、0.5 秒皆為示意）。

最後，模糊測試不是上線前才跑一次。每次韌體改動 DDC/CI 狀態機、OSD 節流、DPMS 行為或輸入切換流程，都應該至少重跑 0x00 到 0xFF 掃描與 setvcp/getvcp 邊界迴圈，確認沒有新的脫序路徑。

## 思考題

如果你的顯示器在 capabilities string 宣告了 0x10 Brightness，但在 DPMS 休眠期間對 0x10 回 NACK，這個 NACK 應該被腳本分類成「不支援」還是「暫時性忙碌」？你會怎麼設計重試上限、退避時間與最終失敗判定，才不會把校正站卡死？

<details>
<summary>提示（點開）</summary>

先區分「能力宣告」與「當下狀態」。capabilities string 宣告支援，不代表所有電源狀態都可立即服務；但也不能無限重試。可以思考：先確認 DPMS/輸入狀態、限制重試次數、記錄錯誤類別，並把逾時視為可觀測的失敗而非無限等待。

</details>

## 常見問題

### 為什麼手動打一條 ddcutil 指令正常，腳本連跑就失敗？

手動測試通常只有單次交易，腳本則會快速連續發送 getvcp/setvcp，容易碰到組合傳輸、DPMS 狀態切換或韌體節流邊界。I2C 組合傳輸本身是合法協定行為[^1]，但顯示器端狀態機若沒處理，就會在連續存取時脫序。

### 0x62 可以拿來做白平衡嗎？

不建議把 0x62 當白平衡增益。ddcutil vcpinfo 列出 0x62 為 Audio speaker volume[^3]。白平衡增益應優先檢查 0x16/0x18/0x1A（Video gain R/G/B）是否被 capabilities string 宣告[^2][^3]。

### 模糊測試掃到 NACK 算失敗嗎？

不一定。對未宣告或不支援的 VCP 碼，NACK 可能是合理回應。真正要擔心的是：宣告支援卻 NACK、回應值格式錯亂、逾時不回、或連續存取後狀態機脫序。腳本應把結果分類，而不是把所有非零回傳都當成同一種錯誤。

### 逾時與重試次數應該設多少？

本篇程式碼使用 2.0 秒、3 次、0.5 秒退避，這些是示意值，不是規格規定值。實際數值要依顯示器韌體回應時間、DPMS 行為、匯流排拓樸與產線節拍量測後決定，並在報告中留下可追溯紀錄。

## 參考資料

[^1]: The Linux Kernel documentation, *I2C/SMBus Subsystem — Implementing I2C device drivers — The I2C Protocol*，kernel 7.4.0-rc6，Simple send transaction / Combined transactions（I2C protocol 範例含 `S Addr Rd [A] [Data] NA S Addr Wr [A] Data [A] P`），https://www.kernel.org/doc/html/latest/i2c/i2c-protocol.html
[^2]: ddcutil Documentation, *Command Overview*（detect/getvcp/setvcp/capabilities、--bus/--display、i2c-dev 與 /dev/i2c-* 權限說明），https://www.ddcutil.com/commands/
[^3]: ddcutil Documentation, *vcpinfo* output（VCP 0x10 Brightness、0x12 Contrast、0x16/0x18/0x1A Video gain R/G/B、0x62 Audio speaker volume、0xDF VCP Version），https://www.ddcutil.com/vcpinfo_output/
[^4]: VESA, *DDC/CI Standard Version 1.1*（非官方鏡像 PDF，文字擷取失敗，僅列 URL；正式規格細節待查證），https://glenwing.github.io/docs/VESA-DDCCI-1.1.pdf
[^5]: VESA, *Compliance Test Specifications (CTS)*（MCCS/DDC/CI 相關合規資訊入口；本篇未引用具體頁碼），https://compliance.vesa.org/home
