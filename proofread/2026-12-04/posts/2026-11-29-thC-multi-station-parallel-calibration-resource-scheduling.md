---
title: "多站並行白平衡校正：CA-410 探頭、Chroma 訊號源與 DDC/CI 匯流排的資源調度與衝突解決"
date: 2026-11-29
tags: [DDC/CI, MCCS, 自動化測試, 產線校正, Python, asyncio]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門", "CA-410 / ArgyllCMS 量測自動化", "Chroma 2238 訊號產生器遠端控制", "Python 非同步三路管線"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: practitioner
sources_checked: 2026-11-29
---

## 前置知識

想像產線校正站像一間餐廳廚房，有三位廚師（校正站 A、B、C）同時在做菜（白平衡校正）。廚房只有一台烤箱（CA-410 探頭）、一個爐頭（Chroma 2238 訊號產生器）和一個擺盤檯（DDC/CI 匯流排）。如果三位廚師都搶同一台烤箱，餐盤就會送錯桌；如果有人在爐頭上改溫度，別人正在煎的牛排就會糊掉；如果兩人同時往擺盤檯放盤，盤子就會碰在一起。

顯示器產線的問題一樣：多個 DUT（Device Under Test，待測裝置）並行校正時，CA-410 色度計（colorimeter，量測色度 xyY 與色溫的儀器）、Chroma 訊號源（輸出測試圖案的設備）與 DDC/CI 匯流排（透過 I2C 寫入顯示器 VCP，Video Electronics Standards Association Monitor Control Command Set 的控制通道）都是共享資源。沒有排程演算法（scheduling algorithm，決定任務執行順序的規則）協調，量測資料會寫錯序號、畫面會中斷、VCP 寫入會失敗，最終良率下降、UPH（Units Per Hour，每小時產出數）達不到目標。

本篇假設你已經看過 DDC/CI 與 ddcutil 的入門文章，知道顯示器作為 I2C slave 位址 0x37 與主機通訊，VCP 0x10 是亮度（luminance）。本篇重點在「多站如何共享同一組儀器而不互相干擾」。

## 技術核心

多站並行校正的核心問題是三種共享資源的互斥（mutual exclusion，同一時間只能被一個站使用）與仲裁（arbitration，多方競爭時決定誰先用的機制）：

1. **CA-410 探頭**：多站 Python 腳本各自開 SCPI 連線（Standard Commands for Programmable Instruments，儀器遠端控制指令集）到同一支探頭，量測指令交錯，xyY 資料歸錯 DUT 序號。
2. **Chroma 2238 訊號源**：多站同時下 PATTERN / TIMING 指令，後下指令覆蓋前站設定，正在校正的 DUT 收到錯誤圖案，DDC/CI 讀取 EDID 或 VCP 時訊號不穩定。
3. **DDC/CI 匯流排**：顯示器作為 I2C slave 位址 0x37[^1]，多個校正站 PC 同時對同一支顯示器發 setvcp（設定 VCP 功能碼），I2C 起訖條件碰撞，ACK/NACK 時序錯亂，VCP 寫入失敗。

### 修正程式碼：多站並行校正排程器

以下為 Python 自動化腳本的修正範例，使用 asyncio 非同步佇列與 per-resource 鎖做調度。DDC/CI 底層讀寫參考 ddcutil 已查證的 i2c-dev 介面；排程邏輯與 Scaler 暫存器地址若非出自公開 datasheet，一律標示為示意。

```python
"""
多站並行白平衡校正：資源調度與 DDC/CI 匯流排仲裁
情境模擬（依公開規格推演）。非公開晶片暫存器地址皆標示為示意。
DDC/CI 讀寫介面：已查證（ddcutil.com，Linux i2c-dev /dev/i2c-n，slave 0x37）。
排程與錯誤恢復邏輯：示意，非晶片廠規格。
"""

import asyncio
import logging
import time
from contextlib import asynccontextmanager
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional

logger = logging.getLogger("calibration-scheduler")

# ---------------------------------------------------------------------------
# 已查證：DDC/CI VCP feature code（參考 ddcutil vcpinfo / MCCS 定義表）
# VCP 0x10 = Luminance（亮度），0x60 = Input Source
# VCP 0x62 / 0x64 / 0x66 = Red/Green/Blue Gain（白平衡）：待查證（VESA MCCS 規格章節未取得）
# ---------------------------------------------------------------------------
VCP_LUMINANCE = 0x10
VCP_INPUT_SOURCE = 0x60
VCP_RED_GAIN = 0x62          # 待查證：MCCS 規格對應章節與頁碼
VCP_GREEN_GAIN = 0x64        # 待查證：MCCS 規格對應章節與頁碼
VCP_BLUE_GAIN = 0x66         # 待查證：MCCS 規格對應章節與頁碼

# DDC/CI 透過 I2C，顯示器 slave 位址 0x37（已查證：ddcutil.com/ddc_vs_i2c/）
DDC_CI_SLAVE_ADDR = 0x37     # 已查證：ddcutil 文件

# 示意地址，非實際晶片規格（Scaler FW 內部 DDC/CI 邏輯暫存器，範例用）
SCALER_DDC_CI_CTRL_REG = 0x1F40   # 示意地址，非實際晶片規格
SCALER_DDC_CI_STATUS_REG = 0x1F44 # 示意地址，非實際晶片規格
SCALER_DDC_CI_DATA_REG = 0x1F48   # 示意地址，非實際晶片規格


class ResourceType(Enum):
    CA410_PROBE = "ca410_probe"
    CHROMA_SOURCE = "chroma_source"
    DDC_CI_BUS = "ddc_ci_bus"


@dataclass
class CalibrationJob:
    station_id: str
    dut_serial: str
    target_ct: float          # 目標色溫 (K)
    target_xy: tuple[float, float]
    max_retries: int = 3
    retry_backoff_base: float = 0.5  # 秒，指數退避基底
    created_at: float = field(default_factory=time.time)


@dataclass
class ResourceLock:
    resource_type: ResourceType
    resource_id: str
    holder: Optional[str] = None
    acquired_at: Optional[float] = None


class CalibrationScheduler:
    """
    多站並行校正排程器。管理 CA-410 探頭、Chroma 訊號源、DDC/CI 匯流排的互斥與佇列。
    """

    def __init__(self) -> None:
        # 資源鎖：resource_id -> ResourceLock
        self._locks: dict[str, ResourceLock] = {}
        # 資源佇列：resource_id -> asyncio.Queue[CalibrationJob]
        self._queues: dict[str, asyncio.Queue[CalibrationJob]] = {}
        # 全域 DDC/CI 匯流排仲裁鎖（per monitor EDID / I2C bus）
        self._ddc_ci_bus_locks: dict[str, asyncio.Lock] = {}
        self._scheduler_lock = asyncio.Lock()

    def register_resource(self, resource_type: ResourceType, resource_id: str) -> None:
        if resource_id not in self._locks:
            self._locks[resource_id] = ResourceLock(
                resource_type=resource_type, resource_id=resource_id
            )
            self._queues[resource_id] = asyncio.Queue()

    def _monitor_key(self, dut_serial: str) -> str:
        return f"ddc-ci:{dut_serial}"

    def _ensure_ddc_ci_lock(self, dut_serial: str) -> asyncio.Lock:
        key = self._monitor_key(dut_serial)
        if key not in self._ddc_ci_bus_locks:
            self._ddc_ci_bus_locks[key] = asyncio.Lock()
        return self._ddc_ci_bus_locks[key]

    @asynccontextmanager
    async def acquire(self, job: CalibrationJob, resource_type: ResourceType,
                      resource_id: str, monitor_serial: Optional[str] = None):
        """
        取得資源鎖，先進先出佇列。DDC/CI 匯流排額外以 monitor 序號做 per-mutex 仲裁，
        避免多站同時對同一支顯示器發 setvcp 造成 I2C 封包碰撞。
        """
        # DDC/CI 匯流排：per-monitor 鎖（已查證介面，示意鎖粒度）
        if resource_type == ResourceType.DDC_CI_BUS and monitor_serial:
            lock = self._ensure_ddc_ci_lock(monitor_serial)
            async with lock:
                yield
            return

        # 其他資源：FIFO 佇列 + 鎖
        queue = self._queues[resource_id]
        await queue.put(job)
        lock = self._locks[resource_id]

        while True:
            async with self._scheduler_lock:
                if lock.holder is None and queue._queue and queue._queue[0] is job:
                    lock.holder = job.station_id
                    lock.acquired_at = time.monotonic()
                    break
            await asyncio.sleep(0.01)

        try:
            yield
        finally:
            async with self._scheduler_lock:
                if lock.holder == job.station_id:
                    lock.holder = None
                    lock.acquired_at = None

    async def run_calibration(self, job: CalibrationJob,
                              ca410_id: str, chroma_id: str,
                              dut_serial: str, i2c_bus: str) -> bool:
        """
        單站白平衡校正全流程，含資源調度、DDC/CI 寫入、錯誤重試與指數退避。
        """
        attempt = 0
        while attempt < job.max_retries:
            attempt += 1
            try:
                # 1. 依序取得資源：CA-410 -> Chroma -> DDC/CI 匯流排（固定順序避免死結）
                async with self.acquire(job, ResourceType.CA410_PROBE, ca410_id):
                    async with self.acquire(job, ResourceType.CHROMA_SOURCE, chroma_id):
                        async with self.acquire(
                            job, ResourceType.DDC_CI_BUS, i2c_bus,
                            monitor_serial=dut_serial
                        ):
                            # 2. 讀取 EDID 前置檢查（DDC/CI，已查證介面）
                            edid_ok = await self._read_edid_preflight(i2c_bus, dut_serial)
                            if not edid_ok:
                                logger.warning("EDID preflight failed: %s", dut_serial)
                                continue

                            # 3. Chroma 輸出固定測試圖案（SCPI，指令集待查證）
                            await self._chroma_set_pattern(chroma_id, "WHITE_FIELD_100")

                            # 4. 量測 CA-410（SCPI，指令集待查證）
                            measured = await self._ca410_measure(ca410_id)

                            # 5. 閉式迴圈：根據量測結果寫入 VCP 0x62/0x64/0x66（DDC/CI setvcp）
                            converged = await self._white_balance_closed_loop(
                                i2c_bus, dut_serial, measured, job.target_xy
                            )
                            if converged:
                                logger.info("Calibration converged: %s", dut_serial)
                                return True

            except (OSError, asyncio.TimeoutError) as exc:
                logger.warning("Calibration attempt %d failed for %s: %s",
                               attempt, dut_serial, exc)
            except Exception as exc:  # noqa: BLE001 - 產線腳本需捕捉所有異常並進入 rework
                logger.exception("Unexpected error: %s", exc)

            # 指數退避後重試
            backoff = job.retry_backoff_base * (2 ** (attempt - 1))
            logger.info("Retry %d/%d for %s in %.2fs", attempt, job.max_retries,
                        dut_serial, backoff)
            await asyncio.sleep(backoff)

        logger.error("Calibration failed after %d retries: %s", job.max_retries, dut_serial)
        return False

    async def _read_edid_preflight(self, i2c_bus: str, dut_serial: str) -> bool:
        """
        DDC/CI EDID 讀取前置檢查。i2c-dev 介面已查證（ddcutil.com/i2c_dev_options/）。
        實際 ioctl(I2C_RDWR) 與 slave 0x37 讀取 EDID Block 0：示意。
        """
        # 示意：透過 i2c-dev /dev/i2c-n 讀取 EDID，slave 0x37
        # fd = os.open(f"/dev/{i2c_bus}", os.O_RDWR)
        # fcntl.ioctl(fd, I2C_SLAVE, DDC_CI_SLAVE_ADDR)  # 已查證介面
        # read EDID block 0 (128 bytes) ... 示意
        await asyncio.sleep(0.05)
        return True

    async def _chroma_set_pattern(self, chroma_id: str, pattern: str) -> None:
        """
        Chroma 2238 SCPI 遠端控制：切換測試圖案。SCPI 指令集待查證（廠商公開文件）。
        """
        await asyncio.sleep(0.1)

    async def _ca410_measure(self, ca410_id: str) -> dict:
        """
        CA-410 SCPI 指令集：量測色度 xyY、色溫、DeltaE。指令集待查證（Konica Minolta CA-SDK2）。
        """
        await asyncio.sleep(0.2)
        return {"x": 0.3127, "y": 0.3290, "Y": 100.0, "ct": 6500.0}

    async def _white_balance_closed_loop(self, i2c_bus: str, dut_serial: str,
                                         measured: dict, target_xy: tuple[float, float]) -> bool:
        """
        閉式白平衡：根據 CA-410 量測結果，透過 DDC/CI setvcp 寫入 VCP 0x62/0x64/0x66
        調整 RGB gain。DDC/CI setvcp 介面已查證（ddcutil.com/command_getvcp/）；
        收斂演算法與 VCP 地址對應：待查證。
        """
        # 示意：DDC/CI setvcp 寫入 VCP 0x62 (Red Gain) 等
        # setvcp(feature_code=VCP_RED_GAIN, value=new_red_gain)  # 已查證介面
        await asyncio.sleep(0.1)
        return True  # 示意：收斂成功


async def main() -> None:
    scheduler = CalibrationScheduler()
    scheduler.register_resource(ResourceType.CA410_PROBE, "CA410-01")
    scheduler.register_resource(ResourceType.CHROMA_SOURCE, "CHROMA-2238-01")
    scheduler.register_resource(ResourceType.DDC_CI_BUS, "I2C-BUS-1")

    jobs = [
        CalibrationJob(station_id="ST-A", dut_serial="DUT-001", target_ct=6500.0,
                       target_xy=(0.3127, 0.3290)),
        CalibrationJob(station_id="ST-B", dut_serial="DUT-002", target_ct=6500.0,
                       target_xy=(0.3127, 0.3290)),
        CalibrationJob(station_id="ST-C", dut_serial="DUT-003", target_ct=6500.0,
                       target_xy=(0.3127, 0.3290)),
    ]

    await asyncio.gather(*[
        scheduler.run_calibration(job, "CA410-01", "CHROMA-2238-01",
                                  job.dut_serial, "I2C-BUS-1")
        for job in jobs
    ])


if __name__ == "__main__":
    asyncio.run(main())
```

### VCP 功能碼對照表（示意）

下表僅列出本文涉及的 VCP feature code，數字來自 ddcutil 公開文件[^2][^3]；0x62/0x64/0x66 的白平衡增益對應仍待 MCCS 規格確認。

| 位址 | 長度（位元） | 欄位 | 說明 | 範例值 |
|:---:|:---:|---|---|---|
| 0x10 | 1 | Luminance | 亮度控制 | 0x00–0xFF |
| 0x60 | 1 | Input Source | 輸入來源選擇 | 0x01–0xFF |
| 0x62 | 1 | Red Gain（待查證） | 紅色增益（白平衡） | 待查證 |
| 0x64 | 1 | Green Gain（待查證） | 綠色增益（白平衡） | 待查證 |
| 0x66 | 1 | Blue Gain（待查證） | 藍色增益（白平衡） | 待查證 |

表 1．DDC/CI VCP feature code 對照（示意，0x62/0x64/0x66 待 MCCS 規格確認）

> **提示**：DDC/CI setvcp 的 ACK 只代表匯流排層收到指令，不代表面板已套用新 gain。寫入後必須 settle（等待穩定）並 getvcp 讀回驗證，否則校正結果不可信。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

系統廠 ODM 的顯示器產線校正站，同時啟動三個 DUT 進行白平衡校正。每個校正站需要三種資源：CA-410 色度計探頭（量測色度 xyY、色溫、DeltaE）、Chroma 2238 訊號產生器（輸出測試圖案、固定解析度與更新率）、以及透過 DDC/CI 寫入 VCP 0x62（紅增益）/0x64（綠增益）/0x66（藍增益）與 VCP 0x10（亮度）的控制通道。

實際發生的問題（情境模擬）：三個校正站並行時，站 A 與站 B 都搶用同一支 CA-410 探頭，導致量測資料寫錯 DUT；站 C 在 Chroma 訊號源正在輸出 4K60 圖案時，另一站強制切換成 1080p60，造成站 C 的 DUT 畫面中斷、DDC/CI 讀寫超時；兩個站同時對同一支顯示器的 DDC/CI 匯流排（I2C slave 0x37）發出 setvcp，封包碰撞導致 VCP 寫入失敗，白平衡收斂不穩，最終良率下降、UPH 無法達標。

客訴導向的根因：產線白平衡校正腳本缺乏跨站資源鎖定與 DDC/CI 匯流排仲裁，多站並行時沒有排程演算法協調探頭切換、訊號源共享與匯流排競爭，導致校正失敗與 rework（返工，不良品重新處理）流程頻繁觸發。

## 新人避坑指南

1. **不要把 DDC/CI ACK 當成執行完成**。I2C slave 0x37 回 ACK 只表示匯流排層收到位元組，面板內部 Scaler FW 可能還沒把新 gain 寫進 panel。寫後讀回（read-back）才是驗收。
2. **不要讓多站各自開 SCPI 連線到同一支 CA-410**。USB 串列埠是共用資源，沒有 process-level lock（行程級互斥鎖）時，量測指令會交錯，xyY 資料歸錯序號。
3. **固定資源取得順序**。所有站都先拿 CA-410、再拿 Chroma、最後拿 DDC/CI，順序一致就不會發生死結（deadlock，兩方互相等待對方釋放資源而永久卡住）。
4. **DDC/CI 匯流排要 per-monitor 鎖**。兩個站同時對同一支顯示器 setvcp，I2C 起訖條件會碰撞。以 DUT 序號做 asyncio.Lock，同一支顯示器的交易序列化。
5. **錯誤恢復要有指數退避（exponential backoff）**。DDC/CI bus 衝突、CA-410 連線中斷、Chroma pattern 切換失敗後，不要直接判定失敗進入 rework，要退避重試（max_retries 可設，例如 3 次）。
6. **EDID 讀取做前置檢查（preflight）**。白平衡校正前先讀 EDID 確認 DUT 在線，失敗即跳過並記錄，避免對不存在的裝置發 setvcp 浪費時間。

## 思考題

如果產線有 10 支 CA-410 探頭但只有 1 支 Chroma 2238 訊號源，排程器應該怎麼調整？CA-410 可以完全並行，但 Chroma 必須序列化，這會不會變成 UPH 瓶頸？如何量測並驗證？

<details>
<summary>參考方向（點擊展開）</summary>

CA-410 探頭可以全數並行（各站獨立量測），但 Chroma 訊號源是單點共享，必須透過 FIFO 佇列序列化。UPH 瓶頸會移到 Chroma 的 pattern 切換＋DUT settle 時間。可以用 takt time（節拍時間，產線每小時目標產出對應的時間預算）公式驗證：takt = max(量測段時間, 非量測段時間 / 並行度)。如果 Chroma 段佔了大部分 takt，就需要增加 Chroma 台數或縮短 pattern settle 時間。
</details>

## 常見問題

### Q1：DDC/CI 匯流排仲裁要不要用實體 I2C 鎖，還是軟體 asyncio.Lock 就夠？

A：asyncio.Lock 只約束同一個 Python 行程內的協程。如果多個校正站 PC 是獨立行程，需要跨行程互斥（process-level lock，例如 flock 或 Redis 分散式鎖）。單站內多站協程共享同一支探頭時，asyncio.Lock 就夠。

### Q2：VCP 0x62/0x64/0x66 真的可以用來做白平衡嗎？

A：待查證。ddcutil 公開文件只確認 0x10（亮度）與 0x60（輸入來源）[^2][^3]。0x62/0x64/0x66 在 MCCS 規格中的定義章節與頁碼尚未取得，部分實作可能把 0x62 當作音量（Audio speaker volume）而非紅增益。產線上線前必須對照手上的 NDA MCCS 規格文件確認，或改用 MCCS 標準白平衡碼（如 16h/18h/1Ah 等，待查證）。

### Q3：CA-410 與 Chroma 2238 的 SCPI 指令集能公開查到嗎？

A：待查證。Konica Minolta CA-410 / CA-SDK2 與 Chroma 2238 的 SCPI 指令集皆需廠商公開文件，本地未取得，本文中的相關呼叫皆標示為示意。

## 參考資料

[^1]: ddcutil 官方文件，DDC/CI 與 I2C 比較，顯示器為 I2C slave 位址 x37：https://www.ddcutil.com/ddc_vs_i2c/（非官方標準文件，ddcutil 專案文件）
[^2]: ddcutil 官方文件，getvcp 指令，VCP feature code 十六進位，0x10 luminance，0x60 input source：https://www.ddcutil.com/command_getvcp/（非官方標準文件，ddcutil 專案文件）
[^3]: ddcutil 官方文件，vcpinfo，MCCS 規格定義表，VCP feature code 來源：https://www.ddcutil.com/command_vcpinfo/（非官方標準文件，ddcutil 專案文件）
[^4]: ddcutil 官方文件，i2c-dev 驅動選項，ioctl 與 file io 介面，/dev/i2c-n：https://www.ddcutil.com/i2c_dev_options/（非官方標準文件，ddcutil 專案文件）
[^5]: ddcutil GitHub 專案：https://github.com/rockowitz/ddcutil/（非官方標準文件，開原始碼專案）

未能取得公開來源（標待查證，不編造 URL）：
- VESA MCCS (Monitor Control Command Set) 規格 PDF（VESA 會員/NDA 規格，VCP 0x62/0x64/0x66 白平衡增益章節與頁碼待查證）。
- Konica Minolta CA-410 / CA-SDK2 使用手冊與 SCPI 指令集。
- Chroma 2238 訊號產生器 SCPI 遠端控制手冊。
- Linux kernel i2c-dev 文件（kernel.org / Documentation/i2c/i2c-dev）。
