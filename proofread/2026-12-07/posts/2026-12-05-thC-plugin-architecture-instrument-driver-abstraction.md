---
title: "產線自動化腳本換儀器就要重寫？Python 插件化架構與儀器驅動抽象層一次講清"
date: 2026-12-05
tags: [Python, DDC/CI, 自動化測試, 產線校正, pytest, PyVISA]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 控制顯示器", "產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-05
---

## 前置知識

產線測試站需要同時控制多款儀器：訊號產生器（signal generator，例如 Chroma 2238）、色度計（colorimeter，例如 CA-410）、可編程電源，以及透過 DDC/CI（Display Data Channel Command Interface，顯示器控制命令介面）讀寫顯示器 VCP（Virtual Control Panel，虛擬控制面板）碼。

用一個工程類比來說：測試腳本就像插電器，底層儀器就像不同廠牌的電器。如果每台電器都直接焊死在牆上的插座，換一台電器就要重新拉線；插件化架構則是標準插座＋轉接頭，測試腳本只插標準介面，底層換什麼儀器都不動主程式。

需要先了解的幾個事實：
- DDC/CI 走 I2C 匯流排，顯示器作為 slave 的公開位址是 0x37，EDID 讀取位址是 0x50（已查證：ddcutil 文件；MCCS 公開定義）[^5]。
- Chroma 2238 為 write-only 非查詢式 SCPI，公開命令以 RUN TIM / RUN PTN 為主（已查證：本筆記參照 2026-11-03 Chroma 2238 遠端控制筆記）。
- CA-410 使用 Konica Minolta 自有指令集，與 CA-210/310 相容，非標準 SCPI（已查證：本筆記參照 2026-11-12 CA-410 指令集筆記）。
- pytest 的 fixture 與 pytest_addoption 是插件化的基礎（已查證：pytest 官方文件）[^2]。
- PyVISA 是 Python 控制儀器的標準介面，支援 GPIB/USB/USBTMC/TCP/IP 後端（已查證：PyVISA 文件）[^1]。

## 技術核心

**定義**：儀器驅動抽象層（Instrument Driver Abstraction Layer, IDAL）是所有硬體儀器的基底介面，規範統一的 connect、disconnect、reset 與錯誤處理；插件化架構則讓測試邏輯與底層通訊完全解耦，新增儀器只需繼承基底類別並註冊，不改測試主體。

整塊地圖如下（表 1．儀器驅動抽象層架構層次（示意））：

| 層次 | 角色 | 職責 | 範例 |
| --- | --- | --- | --- |
| 測試層 | pytest 測試用例 | 撰寫測試邏輯，不直接碰硬體位址 | test_white_balance.py |
| 配置層 | YAML + --bench-config | 站別、儀器位址、DUT 端口外部化 | default_bench.yml |
| 抽象層 | BaseInstrumentDriver | 統一 connect/disconnect/reset 介面 | 抽象基類 |
| 驅動層 | 具體儀器驅動 | 實作各廠牌 SCPI / 自有指令 | Chroma 2238、CA-410 |
| 工廠層 | InstrumentManager | 動態註冊與建立驅動（熱插拔） | register_driver / create_driver |
| 通訊層 | PyVISA / I2C / DDC-CI | 底層匯流排與資料傳輸 | USBTMC、i2c-dev 0x37 |

讀取／握手流程如下（圖 1．儀器熱插拔與 DDC/CI 讀寫流程（示意））：

```mermaid
%% 圖：儀器熱插拔與 DDC/CI 讀寫流程
flowchart LR
    A[測試腳本 pytest] --> B[--bench-config YAML]
    B --> C[InstrumentManager 工廠]
    C --> D[註冊表 register_driver]
    D --> E[Chroma 2238 驅動]
    D --> F[CA-410 驅動]
    E --> G[PyVISA 後端 USBTMC]
    F --> G
    C --> H[DDC/CI I2C 匯流排 0x37]
    H --> I[顯示器 DUT VCP]
    G --> J[訊號產生／測試圖案]
    I --> K[讀回亮度／色溫驗證]
    J --> K
```

### 1. 抽象基底類別

所有儀器驅動繼承 `BaseInstrumentDriver`，實作統一的生命週期方法。資源字串與超時由外部注入，不硬編碼：

```python
class BaseInstrumentDriver(abc.ABC):
    def __init__(self, resource_string: str, timeout_ms: int = 2000):
        self.resource_string = resource_string
        self.timeout_ms = timeout_ms
        self.is_connected = False

    @abc.abstractmethod
    def connect(self) -> bool:
        pass

    @abc.abstractmethod
    def disconnect(self) -> bool:
        pass

    @abc.abstractmethod
    def reset(self) -> bool:
        pass
```

### 2. 具體儀器驅動（示意）

Chroma 2238 與 CA-410 各自實作，底層指令差異被封裝在驅動內部，測試層不感知：

```python
class ChromaSignalGeneratorDriver(BaseInstrumentDriver):
    """Chroma 2238 / 2702 訊號產生器驅動 (SCPI 協定)"""
    def connect(self) -> bool:
        # /* 示意地址與 PyVISA 連線，非實際產線硬體位址 */
        self.is_connected = True
        return True

    def set_timing_pattern(self, timing_name: str) -> bool:
        """設定視訊時序與測試圖案"""
        return True


class CA410ColorimeterDriver(BaseInstrumentDriver):
    """Konica Minolta CA-410 色度計驅動"""
    def measure_xyy(self) -> Dict[str, float]:
        """量測色度 xyY 及色溫（下方數值為模擬範例，非實際量測）"""
        return {"x": 0.3127, "y": 0.3290, "Y": 120.0, "cct": 6500.0}
```

### 3. 工廠與 pytest 熱插拔

`InstrumentManager` 維護驅動註冊表，測試用例透過名稱取得驅動，達成零重編譯切換配置：

```python
class InstrumentManager:
    _registry: Dict[str, type] = {}

    @classmethod
    def register_driver(cls, name: str, driver_cls: type):
        cls._registry[name] = driver_cls

    @classmethod
    def create_driver(cls, name: str, resource_string: str, **kwargs) -> BaseInstrumentDriver:
        if name not in cls._registry:
            raise ValueError(f"Unsupported instrument driver plugin: {name}")
        return cls._registry[name](resource_string, **kwargs)


InstrumentManager.register_driver("chroma_gen", ChromaSignalGeneratorDriver)
InstrumentManager.register_driver("ca410", CA410ColorimeterDriver)
```

pytest fixture 以 session scope 統一建立與釋放連線，避免資源洩漏與狀態汙染：

```python
@pytest.fixture(scope="session")
def test_bench_env(request) -> Dict[str, Any]:
    config_path = request.config.getoption("--bench-config")
    bench_env = {
        "sig_gen": InstrumentManager.create_driver("chroma_gen", "GPIB0::1::INSTR"),
        "colorimeter": InstrumentManager.create_driver("ca410", "USB0::0x0DA1::0x0010::SN12345::INSTR")
    }
    for inst in bench_env.values():
        inst.connect()
    yield bench_env
    for inst in bench_env.values():
        inst.disconnect()
```

DDC/CI 通訊介面（示意地址，非實際晶片規格）：

```python
@pytest.fixture
def monitor_dut_ddci():
    """DDC/CI 通訊介面 fixture（支援 ddcutil 或 I2C 匯流排仲裁）"""
    # /* 示意地址：DDC/CI 寫入位址 0x37，VCP 指令集；0x37 已查證為 ddcutil 公開定義 */
    ddci_handle = {"address": 0x37, "bus": 1}
    yield ddci_handle
```

> **注意**：DDC/CI ACK 只代表匯流排層收到指令，不代表面板已套用新增益；寫後必須 getvcp 讀回或等待 settle，否則校正會判斷錯誤（個人經驗推論，搭配 ddcutil 40–200 ms 等待語意）[^3]。

DDC/CI 通訊參數彙整如下（表 2．DDC/CI 與 EDID 通訊位址（示意，來源 ddcutil 文件））：

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| 0x37 | 7-bit 位址 | DDC/CI slave 位址 | 顯示器作為 I2C slave 的控制通道 | 0x37 |
| 0x50 | 7-bit 位址 | EDID slave 位址 | EDID EEPROM 讀取通道 | 0x50 |

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某顯示器產線 EVT／DVT 階段，測試腳本直接寫死 Chroma 2238 的 SCPI 字串、VISA 資源字串，並把 DDC/CI 位址 0x37 硬編碼在主程式。因設備缺料，站長臨時換成另一廠牌訊號產生器，結果整套白平衡校正腳本無法連線，工程師重構兩天，產線停工。另一站因多儀器同時讀寫 DDC/CI 匯流排，缺乏統一仲裁，出現 I2C ACK 逾時與 BUSY，夜間 regression 偶發 fail。這兩起都是「情境模擬（依公開規格推演）」，根因歸結為三點：硬體耦合、匯流排競態、配置硬化。

## 新人避坑指南

1. 絕對不要在測試腳本硬編碼 COM port、VISA 資源字串、DDC/CI 位址；全部由 YAML 與 `--bench-config` 注入。
2. 所有儀器驅動必須繼承 `BaseInstrumentDriver`，實作 `connect`／`disconnect`／`reset`，生命週期一致。
3. 用 pytest `session` scope fixture 統一建立與釋放儀器連線，避免資源洩漏與多案例間狀態汙染。
4. DDC/CI 是共用匯流排，多站並行時要加互斥鎖與指數退避重試；ACK 不等於執行完成。
5. 新增儀器只需繼承基底類別並透過 `InstrumentManager.register_driver` 註冊，不改核心測試用例。

## 思考題

DDC/CI setvcp 0x10 設定亮度後，立即用 getvcp 讀回卻還是舊值，最可能的原因是什麼？該如何在腳本中修正？請新人查 MCCS 與 ddcutil 行為，本文不給標準答案。

## 常見問題

### Q1. 為什麼不能直接用 SCPI 控制所有儀器？

A：因為不同廠牌指令集不相容。Chroma 2238 是 write-only SCPI，CA-410 是 Konica Minolta 自有指令集，抽象層才能統一介面，測試層不需感知底層差異。

### Q2. pytest fixture 的 session scope 與 function scope 有什麼差別？

A：session scope 在整個測試階段只建立一次，適合儀器連線這種昂貴資源；function scope 每個測試函式都會建立與銷毀，會導致儀器重複連線與匯流排衝突。

### Q3. DDC/CI 0x37 是所有顯示器都固定的嗎？

A：0x37 是 DDC/CI 的廣泛慣用位址（ddcutil 文件），但並非所有機種強制；實際上線前請以 EDID／產線規格為準，並由 YAML 外部化（待查證：具機種手冊確認是否固定）[^5]。

## 參考資料

[^1]: PyVISA Documentation: Architecture & Backends — https://pyvisa.readthedocs.io/en/latest/advanced/architecture.html（非官方，社群文件）
[^2]: pytest Documentation: Writing plugins — https://docs.pytest.org/en/stable/how-to/writing_plugins.html（官方）
[^3]: ddcutil Documentation: Command Overview and Shared Library Options — https://www.ddcutil.com/（官方專案站）
[^4]: IVI Foundation: VPP-4.3 VISA Implementation Specification & IVI Driver Python Specification — https://ivifoundation.org/specifications/default.html（官方）
[^5]: DDC/CI 0x37 與 EDID 0x50 位址：ddcutil 文件（待查證：具機種手冊確認是否固定）
