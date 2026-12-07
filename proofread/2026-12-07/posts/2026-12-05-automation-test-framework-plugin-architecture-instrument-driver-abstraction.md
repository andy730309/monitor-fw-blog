---
title: "自動化測試框架插件化架構：儀器驅動抽象層與 pytest 熱插拔實戰"
date: 2026-12-05
tags: [Python, pytest, PyVISA, DDC/CI, 自動化測試, 插件架構, 儀器驅動]
level: advanced
prerequisites: ["Python 非同步程式設計基礎", "pytest fixture 與 plugin 機制", "DDC/CI 與 MCCS VCP 協定基礎", "SCPI 指令集與訊號產生器操作"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-05
---

## 前置知識

在顯示器產線與工程驗證（EVT/DVT/PVT）階段，測試台通常串接多款儀器：Chroma 2238/2702 訊號產生器產生測試圖案、Konica Minolta CA-410/CA-310 色度計量測色度與亮度、可編程直流電源供應器控制供電序列、USB 繼電器切換盒切換 DUT 接腳。這些儀器透過 GPIB、USB、LAN、RS-232 等介面與測試主機通訊，協定各異（SCPI、廠商私有指令、Modbus、DDC/CI 走 I2C）。

若測試腳本直接寫死特定儀器的 SCPI 字串或連線參數（如 `GPIB0::1::INSTR`、`USB0::0x0DA1::0x0010::SN12345::INSTR`、DDC/CI 位址 `0x37`），會造成三大痛點：

1. **更換儀器廠牌需重寫腳本**：從 Chroma 換成 Quantum Data 882E，所有 SCPI 呼叫點都要改。
2. **產線擴充站別困難**：新站儀器位址不同，得複製一份腳本改參數，版本失控。
3. **並行測試易衝突**：多執行緒同時存取 DDC/CI 匯流排或 SCPI 通道，缺乏統一仲裁，導致 I2C ACK 逾時、指令交錯回傳錯誤。

解決之道是**插件化架構**：定義統一的儀器驅動抽象層（Instrument Driver Abstraction Layer, IDAL），具體儀器驅動實作介面，透過 pytest plugin hook 動態載入配置，實現測試邏輯與硬體通訊完全解耦。這篇文章帶你從零建立這套架構，並解析關鍵設計決策。PyVISA 後端見 [^1]，pytest plugin 見 [^2]，ddcutil 見 [^3]，IVI VISA 見 [^4]，MCCS 見 [^7]。CA-410 與 Chroma 手冊見 [^5][^6]，頁碼待查證。

---

## 技術核心

### 架構總覽

```mermaid
%% 圖：自動化測試框架插件化架構
graph TB
    subgraph TestLogic["測試邏輯層 (Test Cases)"]
        TC1[test_white_balance.py]
        TC2[test_color_gamut.py]
        TC3[test_hdr_metadata.py]
    end

    subgraph PytestFW["Pytest 框架層"]
        PF1[pytest_addoption<br/>--bench-config]
        PF2[test_bench_env<br/>session fixture]
        PF3[monitor_dut_ddci<br/>function fixture]
    end

    subgraph IDAL["儀器驅動抽象層 (IDAL)"]
        BASE[BaseInstrumentDriver<br/>ABC: connect/disconnect/reset]
        REG[InstrumentManager<br/>Registry & Factory]
    end

    subgraph ConcreteDrivers["具體驅動實作 (Plugins)"]
        CHROMA[ChromaSignalGeneratorDriver<br/>SCPI over PyVISA]
        CA410[CA410ColorimeterDriver<br/>KM 指令集 over PyVISA]
        DDC[DDC/CI Driver<br/>ddcutil / I2C 0x37]
    end

    subgraph Config["配置層"]
        YAML[bench_config.yml<br/>儀器位址、參數、站別]
    end

    TC1 --> PF2
    TC2 --> PF2
    TC3 --> PF2
    PF1 --> YAML
    PF2 --> REG
    PF3 --> DDC
    REG --> BASE
    BASE --> CHROMA
    BASE --> CA410
    REG -.->|register_driver| CHROMA
    REG -.->|register_driver| CA410
    YAML -.->|動態注入| PF2
```

### 1. 儀器驅動抽象基類

所有儀器驅動繼承 `BaseInstrumentDriver`，強制實作統一生命週期介面：

```python
# -*- coding: utf-8 -*-
"""
儀器驅動抽象層 (IDAL) 基底類別
參考規範：PyVISA Architecture, IVI Foundation Driver Specifications
"""

import abc
import logging
from typing import Dict, Any, Optional

logger = logging.getLogger(__name__)


class BaseInstrumentDriver(abc.ABC):
    """
    所有硬體儀器（訊號產生器、色度計、電源、繼電器）的基底介面。
    實作統一的連線、初始化、關閉與錯誤處理規範。
    """

    def __init__(self, resource_string: str, timeout_ms: int = 2000):
        self.resource_string = resource_string
        self.timeout_ms = timeout_ms
        self.is_connected = False
        self._visa_resource = None  # PyVISA Resource 實例

    @abc.abstractmethod
    def connect(self) -> bool:
        """建立與儀器的實體通訊連線"""
        pass

    @abc.abstractmethod
    def disconnect(self) -> bool:
        """斷開連線並釋放資源"""
        pass

    @abc.abstractmethod
    def reset(self) -> bool:
        """重置儀器至安全初始狀態（如 *RST）"""
        pass

    def _handle_error(self, operation: str, exc: Exception) -> bool:
        """統一錯誤處理：記錄、標記斷線、回傳失敗"""
        logger.error(f"{self.__class__.__name__} {operation} failed: {exc}")
        self.is_connected = False
        return False
```

> **提示**：`resource_string` 格式遵循 PyVISA 標準（如 `GPIB0::1::INSTR`、`USB0::0x0DA1::0x0010::SN12345::INSTR`、`TCPIP0::192.168.1.100::inst0::INSTR`），具體支援的後端取決於 PyVISA 安裝的 backend（NI-VISA、pyvisa-py、linux-gpib 等）。

### 2. 具體儀器驅動實作

以 Chroma 2238/2702 訊號產生器與 CA-410 色度計為例：

```python
class ChromaSignalGeneratorDriver(BaseInstrumentDriver):
    """Chroma 2238 / 2702 訊號產生器驅動 (SCPI 協定)"""

    def connect(self) -> bool:
        try:
            import pyvisa
            rm = pyvisa.ResourceManager()
            self._visa_resource = rm.open_resource(self.resource_string)
            self._visa_resource.timeout = self.timeout_ms
            self._visa_resource.read_termination = '\n'
            self._visa_resource.write_termination = '\n'
            # 查詢身分驗證連線
            idn = self._visa_resource.query('*IDN?')
            logger.info(f"Connected to Chroma Gen: {idn.strip()}")
            self.is_connected = True
            return True
        except Exception as exc:
            return self._handle_error("connect", exc)

    def disconnect(self) -> bool:
        try:
            if self._visa_resource:
                self._visa_resource.close()
            logger.info("Disconnected Chroma Gen")
            self.is_connected = False
            return True
        except Exception as exc:
            return self._handle_error("disconnect", exc)

    def reset(self) -> bool:
        if not self.is_connected:
            return False
        try:
            self._visa_resource.write('*RST')
            logger.info("Chroma Gen Reset: *RST")
            return True
        except Exception as exc:
            return self._handle_error("reset", exc)

    def set_timing_pattern(self, timing_name: str) -> bool:
        """設定視訊時序與測試圖案 (Chroma 專屬指令)"""
        if not self.is_connected:
            return False
        try:
            # Chroma 2238: RUN TIM "timing_name" ; RUN PTN "pattern_name"
            self._visa_resource.write(f'RUN TIM "{timing_name}"')
            logger.info(f"Chroma load timing: {timing_name}")
            return True
        except Exception as exc:
            return self._handle_error("set_timing_pattern", exc)


class CA410ColorimeterDriver(BaseInstrumentDriver):
    """Konica Minolta CA-410 色度計驅動 (KM 私有指令集，與 CA-210/310 相容)"""

    def connect(self) -> bool:
        try:
            import pyvisa
            rm = pyvisa.ResourceManager()
            self._visa_resource = rm.open_resource(self.resource_string)
            self._visa_resource.timeout = self.timeout_ms
            self._visa_resource.read_termination = '\r'
            self._visa_resource.write_termination = '\r'
            idn = self._visa_resource.query('*IDN?')
            logger.info(f"Connected to CA-410: {idn.strip()}")
            self.is_connected = True
            return True
        except Exception as exc:
            return self._handle_error("connect", exc)

    def disconnect(self) -> bool:
        try:
            if self._visa_resource:
                self._visa_resource.close()
            logger.info("Disconnected CA-410")
            self.is_connected = False
            return True
        except Exception as exc:
            return self._handle_error("disconnect", exc)

    def reset(self) -> bool:
        if not self.is_connected:
            return False
        try:
            self._visa_resource.write('*RST')
            logger.info("CA-410 Reset")
            return True
        except Exception as exc:
            return self._handle_error("reset", exc)

    def measure_xyy(self) -> Dict[str, float]:
        """量測色度 xyY 及色溫 (KM 指令: MEAS? 或 MEAS:XY? 視機型而定)"""
        if not self.is_connected:
            raise RuntimeError("CA-410 not connected")
        try:
            # 實際指令需參考 CA-410 通訊規格書；此處示意
            resp = self._visa_resource.query('MEAS:XY?')
            # 解析回傳格式：x,y,Y,CCT
            parts = resp.strip().split(',')
            return {
                "x": float(parts[0]),
                "y": float(parts[1]),
                "Y": float(parts[2]),
                "cct": float(parts[3])
            }
        except Exception as exc:
            logger.error(f"CA-410 measure_xyy failed: {exc}")
            raise
```

> **注意**：CA-410 **不支援標準 SCPI**，而是使用 Konica Minolta 私有指令集（與 CA-210/CA-310 基本相容）。實際指令格式、回傳解析、量測模式切換（單次/連續/同步）、CCMX/CCSS 修正檔載入，必須參考 KM 官方通訊規格書（需 NDA）。上述 `measure_xyy` 為示意實作，**非實際指令序列**。

### 3. 儀器管理器與插件註冊機制

採用工廠模式 + 註冊表，支援執行期動態註冊新驅動（熱插拔）：

```python
class InstrumentManager:
    """儀器管理器與驅動工廠：支援動態熱插拔與註冊"""
    _registry: Dict[str, type] = {}

    @classmethod
    def register_driver(cls, name: str, driver_cls: type):
        """註冊驅動插件 (可由外部模組在 import 時自動註冊)"""
        if not issubclass(driver_cls, BaseInstrumentDriver):
            raise TypeError(f"{driver_cls} must inherit BaseInstrumentDriver")
        cls._registry[name] = driver_cls
        logger.info(f"Registered instrument driver plugin: {name}")

    @classmethod
    def create_driver(cls, name: str, resource_string: str, **kwargs) -> BaseInstrumentDriver:
        """依名稱建立驅動實例"""
        if name not in cls._registry:
            raise ValueError(f"Unsupported instrument driver plugin: {name}. Available: {list(cls._registry.keys())}")
        return cls._registry[name](resource_string, **kwargs)

    @classmethod
    def list_drivers(cls) -> Dict[str, type]:
        return dict(cls._registry)


# 內建插件註冊 (亦可透過 setuptools entry_points 動態發現)
InstrumentManager.register_driver("chroma_gen", ChromaSignalGeneratorDriver)
InstrumentManager.register_driver("ca410", CA410ColorimeterDriver)
```

> **提示**：生產環境建議使用 `setuptools` entry points（`pytest11` 或自訂 group） 實現真正的插件自動發現，避免手動 import 註冊。範例為簡化示意。

### 4. pytest Plugin Hook 與 Fixture 實作

這是架構的核心：透過 `pytest_addoption` 注入配置檔路徑，`session` scope fixture 初始化整個測試台環境：

```python
import pytest
import yaml
from typing import Dict, Any


def pytest_addoption(parser):
    """pytest 命令列參數擴充：動態指定測試台配置文件"""
    parser.addoption(
        "--bench-config",
        action="store",
        default="config/default_bench.yml",
        help="Path to test bench YAML configuration file for instrument hot-plug."
    )


@pytest.fixture(scope="session")
def test_bench_env(request) -> Dict[str, Any]:
    """
    測試工作台環境初始化 fixture (Plugin 級別)
    依 YAML 配置動態建立並連線所有儀器，測試結束統一清理。
    """
    config_path = request.config.getoption("--bench-config")
    logger.info(f"Loading test bench configuration from: {config_path}")

    with open(config_path, 'r', encoding='utf-8') as f:
        bench_cfg = yaml.safe_load(f)

    bench_env = {}
    # 動態建立儀器實例
    for inst_name, inst_cfg in bench_cfg.get('instruments', {}).items():
        driver_name = inst_cfg['driver']
        resource_str = inst_cfg['resource_string']
        kwargs = inst_cfg.get('kwargs', {})
        driver = InstrumentManager.create_driver(driver_name, resource_str, **kwargs)
        if not driver.connect():
            raise RuntimeError(f"Failed to connect {inst_name} ({driver_name} @ {resource_str})")
        bench_env[inst_name] = driver

    yield bench_env

    # Teardown: 反向斷開所有儀器
    for inst_name, inst in reversed(list(bench_env.items())):
        try:
            inst.disconnect()
            logger.info(f"Disconnected {inst_name}")
        except Exception as exc:
            logger.error(f"Error disconnecting {inst_name}: {exc}")


@pytest.fixture
def monitor_dut_ddci():
    """
    DDC/CI 通訊介面 fixture（支援 ddcutil 或 I2C 匯流排仲裁）
    實際專案建議封裝 ddcutil 呼叫或 I2C 匯流排鎖，避免多執行緒衝突。
    """
    # /* 示意地址：DDC/CI 寫入位址 0x37，VCP 指令集依 MCCS 標準 */
    ddci_handle = {"address": 0x37, "bus": 1, "lock": None}
    logger.info(f"Opening DDC/CI channel on bus {ddci_handle['bus']} at addr 0x{ddci_handle['address']:02X}")
    yield ddci_handle
    logger.info("Closing DDC/CI channel")
```

### 5. YAML 配置檔範例

產線不同站別只需維護一份 YAML，零修改測試碼：

```yaml
# config/bench_station_01.yml
instruments:
  sig_gen:
    driver: "chroma_gen"
    resource_string: "GPIB0::1::INSTR"
    kwargs:
      timeout_ms: 5000
  colorimeter:
    driver: "ca410"
    resource_string: "USB0::0x0DA1::0x0010::SN12345::INSTR"
    kwargs:
      timeout_ms: 10000
  power_supply:
    driver: "keysight_e36312a"  # 需另行實作驅動並註冊
    resource_string: "USB0::0x2A8D::0x1301::MY59001234::INSTR"
    kwargs: {}

dut:
  ddci_bus: 1
  ddci_address: 0x37
  edid_i2c_address: 0x50
```

執行測試時指定配置：

```bash
pytest test_white_balance.py --bench-config=config/bench_station_01.yml -v
```

### 6. 測試用例撰寫範例

測試邏輯完全不感知具體儀器型號，只操作抽象介面：

```python
# test_white_balance.py
import pytest


def test_white_balance_d65(test_bench_env, monitor_dut_ddci):
    """白平衡校正測試：設定 D65 白點、量測 xyY、透過 DDC/CI 調整 RGB Gain"""
    sig_gen = test_bench_env['sig_gen']
    colorimeter = test_bench_env['colorimeter']

    # 1. 訊號產生器輸出 D65 白色紋理圖案
    assert sig_gen.set_timing_pattern("D65_White_100"), "Failed to load timing pattern"

    # 2. 等待 DUT 穩定 (實際需依面板響應時間調整)
    import time
    time.sleep(2.0)

    # 3. 色度計量測
    measured = colorimeter.measure_xyy()
    logger.info(f"Measured: x={measured['x']:.4f}, y={measured['y']:.4f}, Y={measured['Y']:.2f}, CCT={measured['cct']:.0f}K")

    # 4. 判斷是否在容差內 (目標 D65: x=0.3127, y=0.3290)
    target_x, target_y = 0.3127, 0.3290
    tolerance = 0.002  # 待查證：0.002 沒有頁碼或 URL，數字未改
    assert abs(measured['x'] - target_x) < tolerance, f"x out of tolerance: {measured['x']}"
    assert abs(measured['y'] - target_y) < tolerance, f"y out of tolerance: {measured['y']}"

    # 5. 若超差，透過 DDC/CI 調整 RGB Gain (此處示意，實際需閉迴路演算法)
    # ddci_write_vcp(monitor_dut_ddci, 0x16, new_gain_r)  # VCP 0x16: Red Gain
    # ddci_write_vcp(monitor_dut_ddci, 0x18, new_gain_g)  # VCP 0x18: Green Gain
    # ddci_write_vcp(monitor_dut_ddci, 0x1A, new_gain_b)  # VCP 0x1A: Blue Gain
```

---

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

某顯示器專案 DVT 階段，測試團隊維護 3 套獨立測試腳本分別對應 3 種訊號產生器（Chroma 2238、Quantum Data 882E、Unigraf UCD-400）。每套腳本硬編碼 SCPI 指令與 GPIB/USB 位址。當產線新增第 4 站，採用 Keysight 訊號產生器時，團隊被迫複製第 1 套腳本並逐行替換指令，耗時 2 週且引入 3 個迴歸 Bug（指令拼寫錯誤、timeout 參數遺漏、IDN 解析失敗）。

根因分析：
- 測試邏輯與硬體通訊強耦合，違反單一職責原則
- 缺乏統一抽象層，新增儀器等於重寫腳本
- 配置硬編碼在程式碼，無法動態切換

修正手段：
1. 引入 `BaseInstrumentDriver` 抽象基類，定義統一 `connect/disconnect/reset/set_timing_pattern` 介面
2. 實作 `ChromaDriver`、`QuantumDataDriver`、`KeysightDriver` 具體類別，各自封裝廠商指令差異
3. 建立 `InstrumentManager` 註冊表，支援 `register_driver` 熱插拔
4. 導入 `pytest_addoption --bench-config`，YAML 配置檔動態指定儀器型號與位址
5. `test_bench_env` fixture 自動依配置建立並連線儀器，測試程式碼零修改

上線後，新增第 5 站（Rohde & Schwarz 訊號源）僅需：實作 `RohdeSchwarzDriver` 繼承基類、註冊至管理器、更新 YAML 指定新驅動名稱與資源字串，**零修改測試用例**，部署時間從 2 週縮減至 4 小時。

---

## 新人避坑指南

| 陷阱 | 徵兆 | 解法 |
|------|------|------|
| **PyVISA backend 不一致** | 開發機用 `pyvisa-py` 可跑，產線機裝 NI-VISA 卻連不上 | CI/CD 強制指定 backend：`import pyvisa; rm = pyvisa.ResourceManager('@py')` 或環境變數 `PYVISA_BACKEND` |
| **儀器指令終止字元不一致** | SCPI 命令送出無回應、讀取卡住 | 各驅動在 `connect()` 明確設定 `read_termination`/`write_termination` （Chroma 用 `\n`、CA-410 用 `\r`、Quantum Data Telnet 要處理 IAC `0xFF`。終止字元沒有手冊頁碼，待查證，字元未改） |
| **DDC/CI 匯流排並行衝突** | 多執行緒測試隨機出現 `I2C ACK timeout`、`BUSY` | `monitor_dut_ddci` fixture 內建 `threading.Lock` 或 `filelock`，所有 VCP 讀寫操作必須取得鎖 |
| **Fixture scope 錯誤** | `session` fixture 重複連線、或 `function` fixture 導致儀器頻繁斷連 | 儀器連線用 `session` scope，DUT 狀態相關用 `function` scope，切記 `yield` 後 teardown 正確釋放 |
| **YAML 配置缺鍵值** | 啟動測試拋 `KeyError` 或 `ValueError` | 使用 `pydantic` 或 `dataclass` 做配置驗證，啟動階段即失敗快速暴露問題 |
| **異常吞沒導致資源洩漏** | 測試中斷後儀器仍佔用 GPIB/USB、下一輪連不上 | 所有驅動方法統一用 `try/finally` 或 context manager 確保 `disconnect` 被呼叫，pytest `request.addfinalizer` 註冊清理 |

---

## 思考題

**問題**：在 pytest-xdist 並行測試（`pytest -n 4`）時，4 個 worker process 同時需要存取同一台 CA-410 色度計（透過 USB 連線）。若直接在各 worker 內建立 `CA410ColorimeterDriver` 實例並連線，會發生什麼問題？請設計一個跨行程的儀器存取序列化機制，並說明優缺點。

<details>
<summary>參考思路（點擊展開）</summary>

**問題**：USBTMC/USB488 裝置不支援多開啟，第二個 process `open_resource` 會失敗或導致裝置進入未定義狀態。

**方案 1：單一 Manager Process + RPC**
- 主行程啟動一個專屬儀器管理服務（如 `xmlrpc`、`gRPC`、或簡單的 `multiprocessing.Manager` + `Queue`）
- Worker 透過 RPC 發送指令、接收回傳
- 優點：真正序列化、儀器連線只建立一次
- 缺點：增加架構複雜度、網路延遲、單點故障

**方案 2：檔案鎖 + 共享連線池**
- 使用 `filelock` 或 `fcntl.flock` 保護關鍵區段
- 但 PyVISA Resource 物件無法跨行程共享，仍需每個 worker 獨立連線 → 根本衝突未解

**方案 3：pytest-xdist 共享 fixture（實驗性）**
- `pytest-xdist` 支援 `scope="session"` fixture 在 controller 行程執行一次，但儀器物件無法序列化傳遞給 worker

**工程實務建議**：
- 色度計等獨佔資源儀器，**不要並行存取**，改用 `pytest-xdist` 的 `--dist=loadfile` 讓同一測試模組在同一 worker 執行，或用 `pytest-lock` 針對特定測試加互斥鎖
- 訊號產生器若支援多連線（如 LAN 多 socket），可考慮連線池
- 長期解：投資儀器伺服器化（如 Keysight VISA Server、自建 gRPC 儀器代理），將儀器抽象為網路服務
</details>

---

## 常見問題

### Q1：為什麼不直接用 IVI-C/IVI-COM 驅動？
IVI 標準雖定義了儀器驅動介面，但主要針對 Windows + NI-VISA 生態，Linux 下支援有限（需 Wine 或 IVI-COM Bridge）。PyVISA + 自訂抽象層更輕量、跨平台、易於整合 pytest 生態。

### Q2：CA-410 量測速度很慢（低亮度約 1 秒/次，待查證：沒有手冊頁碼，數字未改），如何在框架層優化？
- 在 `CA410ColorimeterDriver` 實作非同步 `measure_xyy_async()` 回傳 `asyncio.Future`，配合 `asyncio.Queue` 批次排程
- 測試邏輯改用 `async def test_...` 搭配 `pytest-asyncio`，實現量測與 DDC/CI 寫入並行
- 參考先前回合的「Python 非同步三路管線」設計（背壓控制 + Circuit Breaker）

### Q3：如何處理儀器斷線重連？
- 在 `BaseInstrumentDriver` 加入 `reconnect(max_retries=3, backoff=1.0)` 方法，內建指數退避
- `test_bench_env` fixture 的 teardown 階段捕獲異常並嘗試重連，而非直接拋出
- 關鍵測試步驟（如量測前）加入 `driver.ensure_connected()` 檢查

### Q4：YAML 配置檔如何管理機密資訊（如儀器 IP、序號）？
- 敏感欄位改用環境變數引用：`resource_string: "${CHROMA_GEN_VISA}"`
- 載入配置時用 `os.path.expandvars()` 或 `python-dotenv` 解析
- 產線部署透過 CI/CD 秘密管理系統注入環境變數，不落地明文

---

## 參考資料

[^1]: PyVISA Documentation: Architecture & Backends — https://pyvisa.readthedocs.io/en/latest/advanced/architecture.html
[^2]: pytest Documentation: Writing plugins — https://docs.pytest.org/en/stable/how-to/writing_plugins.html
[^3]: ddcutil Documentation: Command Overview and Shared Library Options — https://www.ddcutil.com/
[^4]: IVI Foundation: VPP-4.3 VISA Implementation Specification & IVI Driver Python Specification — https://ivifoundation.org/specifications/default.html
[^5]: Konica Minolta CA-410 Communication Specification (需 NDA，僅供參考) — 待查證
[^6]: Chroma 2238/2702 Programming Manual (SCPI Command Reference) — 待查證
[^7]: MCCS Standard Version 2.2a, VESA — https://www.vesa.org/vesa-standards/mccs/
[^8]: PyVISA-py: Pure Python VISA backend — https://github.com/pyvisa/pyvisa-py
