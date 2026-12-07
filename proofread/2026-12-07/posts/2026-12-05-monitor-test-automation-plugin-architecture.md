---
title: "自動化測試框架的插件化架構設計：儀器驅動抽象層與測試腳本熱插拔"
date: 2026-12-05
tags: [Automation, PyVISA, pytest, DDC/CI, Chroma, CA-410]
level: advanced
prerequisites: ["Python 基礎與物件導向程式設計", "自動化儀器通訊基礎 (SCPI / DDC/CI)"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-05
---

## 前置知識

在顯示器（Monitor）產線自動化測試與工程驗證（EVT/DVT/PVT）階段，測試框架扮演著指揮塔的角色。如果將測試腳本比喻為工廠的生產線作業員，那麼底層的儀器（如 Chroma 訊號產生器、Konica Minolta CA-410 色度計、直流電源供應器、DDC/CI 通訊介面）就是各種專用機具。

如果作業員直接手動調整每台機具的螺絲（即在測試腳本中寫死 SCPI 指令、COM Port、Visa Resource String 或硬體位址），當工廠臨時缺料必須更換儀器廠牌，或是產線擴充新測項時，整條生產線就必須停工重組。

為了達到「隨插即用、抽換儀器不改測項」的工程目標，現代顯示器自動化測試必須導入**儀器驅動抽象層（Instrument Driver Abstraction Layer, IDAL）**與基於 Python（PyVISA 與 pytest plugins）的**插件化架構（Plugin-based Architecture）**[^1][^2]。


## 技術核心

### 1. 儀器驅動抽象層（IDAL）與工廠模式設計

透過物件導向的抽象基底類別（Abstract Base Class, ABC），規範所有硬體儀器必須實作一致的生命週期方法（`connect`、`disconnect`、`reset`）。測試主體只需調用介面方法，不需關心底層是透過 GPIB、USB 還是網路通訊。

```mermaid
%% 圖：自動化測試框架插件化架構與 IDAL 資料流
graph TD
    A[pytest Test Cases] -->|調用統一介面| B(BaseInstrumentDriver ABC)
    B -->|具體實作| C[ChromaSignalGeneratorDriver]
    B -->|具體實作| D[CA410ColorimeterDriver]
    E[YAML Bench Config] -->|命令參數注入| F[InstrumentManager 工廠]
    F -->|動態註冊與實例化| C
    F -->|動態註冊與實例化| D
    C -->|SCPI 協定| G[(Chroma 2238 / 2702)]
    D -->|KM 專屬指令| H[(CA-410 色度計)]
```

### 2. 測試框架插件與配置架構實作

以下為符合 PyVISA 與 pytest 插件化規範的架構實作程式碼：

```python
# -*- coding: utf-8 -*-
"""
自動化測試框架的插件化架構與儀器驅動抽象層 (IDAL)
參考規範：PyVISA Architecture, IVI Foundation Driver Specifications, pytest Plugin API
"""

import abc
import logging
import pytest
from typing import Dict, Any, Optional

logger = logging.getLogger(__name__)

# ==========================================
# 1. 儀器驅動抽象層 (Instrument Driver Abstract Base Class)
# ==========================================
class BaseInstrumentDriver(abc.ABC):
    """
    所有硬體儀器（訊號產生器、色度計、電源）的基底介面。
    實作統一的連線、初始化、關閉與錯誤處理規範。
    """
    def __init__(self, resource_string: str, timeout_ms: int = 2000):
        self.resource_string = resource_string
        self.timeout_ms = timeout_ms
        self.is_connected = False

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
        """重置儀器至安全初始狀態"""
        pass


# ==========================================
# 2. 具體儀器驅動實作 (Concrete Instrument Drivers)
# ==========================================
class ChromaSignalGeneratorDriver(BaseInstrumentDriver):
    """Chroma 2238 / 2702 訊號產生器驅動 (SCPI 協定)"""
    def connect(self) -> bool:
        # /* 示意地址與 PyVISA 連線，非實際產線硬體位址 */
        logger.info(f"Connecting to Chroma Gen at {self.resource_string}")
        self.is_connected = True
        return True

    def disconnect(self) -> bool:
        logger.info("Disconnecting Chroma Gen")
        self.is_connected = False
        return True

    def reset(self) -> bool:
        if not self.is_connected:
            return False
        # SCPI command: *RST
        logger.info("Chroma Gen Reset: *RST")
        return True

    def set_timing_pattern(self, timing_name: str) -> bool:
        """設定視訊時序與測試圖案"""
        logger.info(f"Chroma load timing pattern: {timing_name}")
        return True


class CA410ColorimeterDriver(BaseInstrumentDriver):
    """Konica Minolta CA-410 色度計驅動"""
    def connect(self) -> bool:
        logger.info(f"Connecting to CA-410 at {self.resource_string}")
        self.is_connected = True
        return True

    def disconnect(self) -> bool:
        logger.info("Disconnecting CA-410")
        self.is_connected = False
        return True

    def reset(self) -> bool:
        logger.info("CA-410 Reset")
        return True

    def measure_xyy(self) -> Dict[str, float]:
        """量測色度 xyY 及色溫"""
        # 模擬返回量測值
        return {"x": 0.3127, "y": 0.3290, "Y": 120.0, "cct": 6500.0}


# ==========================================
# 3. pytest 插件化架構與儀器工廠 (Plugin & Fixture Factory)
# ==========================================
class InstrumentManager:
    """儀器管理器與驅動工廠：支援動態熱插拔與註冊"""
    _registry: Dict[str, type] = {}

    @classmethod
    def register_driver(cls, name: str, driver_cls: type):
        cls._registry[name] = driver_cls

    @classmethod
    def create_driver(cls, name: str, resource_string: str, **kwargs) -> BaseInstrumentDriver:
        if name not in cls._registry:
            raise ValueError(f"Unsupported instrument driver plugin: {name}")
        return cls._registry[name](resource_string, **kwargs)


# 註冊內建插件
InstrumentManager.register_driver("chroma_gen", ChromaSignalGeneratorDriver)
InstrumentManager.register_driver("ca410", CA410ColorimeterDriver)


# ==========================================
# 4. pytest 插件鉤子與 Fixture 實作
# ==========================================
def pytest_addoption(parser):
    """pytest 命令列參數擴充：動態指定測試台配置文件或儀器位址"""
    parser.addoption(
        "--bench-config",
        action="store",
        default="config/default_bench.yml",
        help="Path to test bench YAML configuration file for instrument hot-plug."
    )


@pytest.fixture(scope="session")
def test_bench_env(request) -> Dict[str, Any]:
    """測試工作台環境初始化 fixture (Plugin 級別)"""
    config_path = request.config.getoption("--bench-config")
    logger.info(f"Loading test bench configuration from: {config_path}")
    
    # 模擬讀取 YAML 配置並動態初始化儀器
    bench_env = {
        "sig_gen": InstrumentManager.create_driver("chroma_gen", "GPIB0::1::INSTR"),
        "colorimeter": InstrumentManager.create_driver("ca410", "USB0::0x0DA1::0x0010::SN12345::INSTR")
    }
    
    # 連線
    for name, inst in bench_env.items():
        inst.connect()
        
    yield bench_env
    
    # 清理資源
    for name, inst in bench_env.items():
        inst.disconnect()


@pytest.fixture
def monitor_dut_ddci():
    """DDC/CI 通訊介面 fixture（支援 ddcutil 或 I2C 匯流排仲裁）"""
    # /* 示意地址：DDC/CI 寫入位址 0x37，VCP 指令集 */
    ddci_handle = {"address": 0x37, "bus": 1}
    logger.info(f"Opening DDC/CI channel on bus {ddci_handle['bus']} at addr 0x{ddci_handle['address']:02X}")
    yield ddci_handle
    logger.info("Closing DDC/CI channel")
```


## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

在某次新機種 EVT 階段的自動化白平衡與畫質校正測試中，測試團隊遭遇了嚴重的架構瓶頸。起初，測試腳本直接寫死調用 Chroma 2238 的 SCPI 指令與 CA-410 的專屬 SDK。當產線因設備調度臨時將部分測站的 Chroma 2238 更換為 Quantum Data 880e 時，整個測試腳本庫必須進行大規模重構，修改超過 40 個測試檔案。

更慘的是，因為多執行緒腳本直接並行呼叫儀器，缺乏統一的匯流排仲裁與資源鎖定（Lock），導致 I2C DDC/CI 匯流排與 USB 串列埠在頻繁交錯讀寫時發生逾時（Timeout）與 ACK 遺失，產線首次通過率（First Pass Yield, FPY）驟降 18%。

透過導入儀器驅動抽象層（IDAL）與 pytest 插件化配置，將硬體介面完全封裝，並統一透過 `InstrumentManager` 進行動態生命週期管理後，不僅成功做到零程式碼修改即可熱插拔不同廠牌儀器，也徹底解決了匯流排競態問題。


## 新人避坑指南

1. **嚴禁硬編碼（Hardcode）**：絕不在測試用例中寫死 IP、COM Port 或儀器型號字串，一律透過 pytest 參數與 YAML 設定檔注入。
2. **生命週期解耦**：儀器的連線（`connect`）與斷線（`disconnect`）必須交由 pytest session-scope fixture 統一管理，避免個別測試用例忘記釋放資源導致後續測試全部 Fail。
3. **匯流排異常隔離**：當 DDC/CI 匯流排或 SCPI 通訊發生逾時或 NACK 時，驅動層必須具備自動重試與異常隔離機制，不可讓單一儀器抖動中斷整場自動化迴歸。


## 思考題

1. 當使用 pytest-xdist 進行多行程（Multi-process）並行測試時，若多個 worker 同時存取共用的一台 Chroma 訊號產生器或 CA-410 色度計，會產生什麼競態問題？應該如何設計行程間的鎖機制（Inter-process Lock）與匯流排仲裁器？


## 常見問題

### 為什麼不直接使用儀器廠牌提供的原生 Python SDK 寫測試？
廠牌原生 SDK 的 API 命名與資料結構各異（例如 Chroma 與 Quantum Data 的指令集完全不同）。若直接在測試腳本中使用，會導致測試程式碼與特定硬體深度綁定，未來更換設備或擴充測項時維護成本極高。透過 IDAL 抽象層可以達成介面統一。

### pytest 的 fixture 在產線自動化中有何優勢？
pytest fixture 能夠自動化處理測試前置準備（Setup）與後續清理（Teardown），並且支援 session、module、function 等不同作用域（Scope），非常適合用來管理儀器連線與 DUT 狀態重置。


## 參考資料

DDC/CI 行為見 ddcutil[^3]，VISA 介面定義見 IVI[^4]。

[^1]: PyVISA Documentation: Architecture & Backends — https://pyvisa.readthedocs.io/en/latest/advanced/architecture.html（非官方，社群文件）
[^2]: pytest Documentation: Writing plugins — https://docs.pytest.org/en/stable/how-to/writing_plugins.html（官方）
[^3]: ddcutil Documentation: Command Overview and Shared Library Options — https://www.ddcutil.com/（官方專案站）
[^4]: IVI Foundation: VPP-4.3 VISA Implementation Specification & IVI Driver Python Specification — https://ivifoundation.org/specifications/default.html（官方）
