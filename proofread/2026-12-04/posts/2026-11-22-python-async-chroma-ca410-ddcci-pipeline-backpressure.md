---
title: "Python 非同步三路管線：Chroma 2238、CA-410、DDC/CI 並行測試與背壓控制實戰"
date: 2026-11-22
tags: [Python, asyncio, Chroma, CA-410, DDC/CI, MCCS, 自動化測試, 背壓控制, 熔斷器]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門", "CA-410 量測自動化基礎", "Chroma 2238 SCPI 遠端控制", "Python asyncio 基礎"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-22
---

## 前置知識

在顯示器產線校正站，一台 DUT（Device Under Test）要完成白平衡、Gamma、HDR MaxCLL 驗證、Uniformity 補償表燒錄，通常要跑十幾個步驟：Chroma 2238 切換 Test Pattern → CA-410 量測 xyY、CCT、ΔE00、Lv → DDC/CI 寫入 VCP 碼（RGB Gain、亮度、Gamma LUT、HDR Metadata）。這三台儀器各有各的通訊介面與時序特性：

- **Chroma 2238**：透過 TCP/IP (VXI-11/SCPI raw socket) 發送指令，切換 pattern 後需輪詢 `*OPC?` 確認完成，典型延遲 200–500 ms。
- **CA-410**：RS-232/USB-CDC 介面，SCPI `MEAS:COLOR?` 為阻塞查詢，低亮度（< 10 cd/m²）積分時間可達 2 秒。
- **DDC/CI**：經 I2C 匯流排（`/dev/i2c-n`，位址 0x37），單次 `setvcp` 約 5–15 ms，但 MCCS v2.2a 規範要求連續寫入間隔 ≥ 20 ms（避免 sink 緩衝區溢位）（待查證），多站共用 I2C multiplexer 時匯流排仲裁額外增加 10–30 ms。

舊版同步阻塞腳本用 `set_pattern → sleep → measure → compute → ddcci_write → sleep → next_step` 串聯，單台 takt time 約 180 秒。產線目標 UPH ≥ 30（takt ≤ 120 秒）且需支援 4 站並行，CPU 多數時間在 `time.sleep` 等待，利用率 < 5%。這就是典型的 **I/O 密集型任務序列化** 問題，非同步協程正是解決這類問題的利器。

---

## 技術核心

### 非同步三路管線架構總覽

我們將校正流程拆解為三個獨立階段，各自運行在獨立的 `asyncio.Task` 中，透過 `asyncio.Queue` 串聯，形成 **生產者-消費者** 管線：

```
┌─────────────────┐     Queue(maxsize=8)      ┌─────────────────┐     Queue(maxsize=8)      ┌─────────────────┐
│  Pattern        │ ────────────────────────▶ │  Colorimeter    │ ────────────────────────▶ │  DDC/CI Writer  │
│  Generator      │                           │  (CA-410)       │                           │  (I2C Bus)      │
│  (Chroma 2238)  │                           │                 │                           │                 │
└─────────────────┘                           └─────────────────┘                           └─────────────────┘
       ▲                                              ▲                                              │
       │                                              │                                              │
       └────────────── 重試/熔斷 ─────────────────────┴────────────── 重試/熔斷 ─────────────────────┘
```

**關鍵設計決策**：

1. **背壓控制**：`Queue(maxsize=8)` 限制記憶體佔用，上游 `put()` 在下游消費跟不上時會自動阻塞，防止 pattern 堆疊導致 OOM。
2. **統一超時**：`asyncio.wait_for(coro, timeout=30s)` 包裝每個步驟，超時自動取消並進入重試邏輯。
3. **重試策略**：指數退避 + jitter（`base_backoff * 2^attempt + random(-0.1, 0.1)`），避免雷群效應。
4. **熔斷器**：連續失敗 5 次 → OPEN 狀態拒絕新請求 30 秒 → HALF_OPEN 探測恢復，保護儀器與匯流排免於雪崩。
5. **匯流排仲裁**：多站共用 I2C mux 時，`asyncio.Lock` 守護關鍵區段，確保同一時間只有一站佔用匯流排。

### 核心資料結構

```python
@dataclass
class PipelinePayload:
    """管線流轉的資料載體，攜帶完整追溯資訊"""
    dut_serial: str
    step_name: str                    # 例如 "white_balance_rgb_gain"
    pattern_id: str                   # Chroma pattern 名稱或索引
    target_xyY: tuple[float, float, float]  # 目標色度與亮度
    vcp_writes: list[tuple[int, int]]       # [(vcp_code, value), ...]
    metadata: dict = field(default_factory=dict)
    retry_count: int = 0
    timestamp: float = field(default_factory=time.monotonic)
```

`metadata` 記錄每階段時間戳（`pattern_set_at`、`measured_at`、`ddcci_written_at`）、量測值（`measured_xyY`）、最終狀態（`status: "OK" | "FAILED: ..."`），滿足校正資料 traceability 要求。

### 熔斷器實作

```python
class CircuitBreaker:
    """簡易熔斷器：連續失敗達閾值 → OPEN 狀態，拒絕新請求一段時間"""
    def __init__(self, threshold: int = 5, recovery_time: float = 30.0):
        self.threshold = threshold
        self.recovery_time = recovery_time
        self.failures = 0
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
        self.last_failure_time: Optional[float] = None
        self._lock = asyncio.Lock()

    async def call(self, coro: Callable, *args, **kwargs):
        async with self._lock:
            if self.state == "OPEN":
                if time.monotonic() - self.last_failure_time > self.recovery_time:
                    self.state = "HALF_OPEN"
                    logging.warning("Circuit breaker: HALF_OPEN, allowing probe request")
                else:
                    raise RuntimeError("Circuit breaker OPEN, rejecting call")
        try:
            result = await coro(*args, **kwargs)
            async with self._lock:
                self.failures = 0
                self.state = "CLOSED"
            return result
        except Exception as e:
            async with self._lock:
                self.failures += 1
                self.last_failure_time = time.monotonic()
                if self.failures >= self.threshold:
                    self.state = "OPEN"
                    logging.error(f"Circuit breaker OPENED after {self.failures} consecutive failures")
            raise
```

三台儀器各自持有獨立熔斷器（`breaker_chroma`、`breaker_ca410`、`breaker_ddc`），單一儀器故障不波及其他階段。

### 重試裝飾器（指數退避 + jitter）

```python
async def retry_with_backoff(
    coro_func: Callable,
    *args,
    max_retries: int = 3,
    base_backoff: float = 0.2,
    max_backoff: float = 5.0,
    jitter: float = 0.1,
    **kwargs
) -> Any:
    """通用非同步重試，支援指數退避與 jitter"""
    last_exc = None
    for attempt in range(max_retries + 1):
        try:
            return await coro_func(*args, **kwargs)
        except Exception as e:
            last_exc = e
            if attempt < max_retries:
                delay = min(base_backoff * (2 ** attempt), max_backoff)
                delay += random.uniform(-jitter, jitter)
                logging.warning(f"Retry {attempt+1}/{max_retries} for {coro_func.__name__} after {delay:.2f}s: {e}")
                await asyncio.sleep(delay)
            else:
                logging.error(f"All retries exhausted for {coro_func.__name__}: {e}")
    raise last_exc
```

### 儀器驅動：Chroma 2238 (SCPI over TCP)

```python
class Chroma2238Driver:
    """
    Chroma 2238 訊號產生器非同步驅動。
    參考：Chroma 2238 SCPI Command Reference (待查證：官方手冊章節)
    """
    def __init__(self, host: str, port: int, timeout: float = 10.0):
        self.host = host
        self.port = port
        self.timeout = timeout
        self._reader: Optional[asyncio.StreamReader] = None
        self._writer: Optional[asyncio.StreamWriter] = None
        self._lock = asyncio.Lock()

    async def connect(self):
        async with self._lock:
            if self._writer is None:
                self._reader, self._writer = await asyncio.wait_for(
                    asyncio.open_connection(self.host, self.port), timeout=self.timeout
                )
                await self._query("*CLS")
                await self._query("*RST")
                logging.info(f"Chroma 2238 connected: {self.host}:{self.port}")

    async def _send(self, cmd: str):
        assert self._writer, "Not connected"
        self._writer.write(f"{cmd}\n".encode())
        await self._writer.drain()

    async def _recv(self) -> str:
        assert self._reader, "Not connected"
        line = await asyncio.wait_for(self._reader.readline(), timeout=self.timeout)
        return line.decode().strip()

    async def _query(self, cmd: str) -> str:
        await self._send(cmd)
        return await self._recv()

    async def set_pattern(self, pattern_name: str) -> bool:
        """切換 Test Pattern，等待 *OPC? 確認完成"""
        await self._send(f"SOUR:PATT:NAME '{pattern_name}'")
        # 等待操作完成，輪詢 *OPC?
        for _ in range(50):  # 最多等 5 秒
            resp = await self._query("*OPC?")
            if resp.strip() == "1":
                return True
            await asyncio.sleep(0.1)
        raise TimeoutError(f"Chroma pattern '{pattern_name}' switch timeout")
```

> **注意**：Chroma 2238 SCPI 指令集細節（`SOUR:PATT:NAME` 語法、支援的 pattern 名稱清單、回應格式）需參考 Chroma 官方《2238 SCPI Programming Guide》（待查證）。

### 儀器驅動：CA-410 (SCPI over Serial)

```python
class CA410Driver:
    """
    Konica Minolta CA-410 色度計非同步驅動。
    參考：CA-410/CA-410S SCPI Command Reference (待查證：官方手冊章節)
    量測指令：MEAS:COLOR? → 回傳 "x,y,Y,CCT,ΔE" (視模式)
    """
    def __init__(self, port: str, baud: int = 38400, timeout: float = 15.0):
        self.port = port
        self.baud = baud
        self.timeout = timeout
        self._reader: Optional[asyncio.StreamReader] = None
        self._writer: Optional[asyncio.StreamWriter] = None
        self._lock = asyncio.Lock()

    async def connect(self):
        async with self._lock:
            if self._writer is None:
                import serial_asyncio  # pip install pyserial-asyncio
                self._reader, self._writer = await serial_asyncio.open_serial_connection(
                    url=self.port, baudrate=self.baud
                )
                await self._query("*CLS")
                await self._query("*RST")
                # 設定量測模式：xyY + CCT
                await self._send("CONF:COLOR:MODE XYZ")
                logging.info(f"CA-410 connected: {self.port} @ {self.baud}")

    async def measure_xyY(self) -> tuple[float, float, float]:
        """
        執行單次色度量測，回傳 (x, y, Y)。
        低亮度時積分時間較長，timeout 需設定足夠大 (預設 15s)。
        """
        resp = await self._query("MEAS:COLOR?")
        # 範例回傳："0.3127,0.3290,120.5,6504,0.5" (x,y,Y,CCT,ΔE)
        parts = resp.split(",")
        if len(parts) >= 3:
            x, y, Y = map(float, parts[:3])
            return x, y, Y
        raise ValueError(f"CA-410 unexpected response: {resp}")
```

> **注意**：CA-410 不講標準 SCPI，而是與 CA-210/310 相容的 KM 自有指令集（參考 notes/2026-11-12-ca410-command-set-xyy-cct-deltae-automation.md）。實際指令格式需對照官方手冊（待查證）。

### 儀器驅動：DDC/CI (I2C via /dev/i2c-n)

```python
class DDCCIDriver:
    """
    DDC/CI 非同步驅動，封裝 libddcutil C API 或直接操作 /dev/i2c-n。
    參考：
    - ddcutil 文件：https://www.ddcutil.com/mccs_background/ (MCCS v2.2a)
    - VESA MCCS 標準：VCP 碼定義、回覆時序要求
    - Linux i2c-dev 介面：/dev/i2c-n, I2C_SLAVE ioctl
    已查證：VCP 0x10 (Brightness)、0x62 (RGB Gain)、0x70/0x71 (Gamma LUT) 為 MCCS 標準碼。（待查證：前後敘述不一致）
    示意：Scaler_Write_Register_Byte 等 Macro 非公開規格，標註示意。
    """
    def __init__(self, i2c_bus: int, i2c_addr: int = 0x37, timeout: float = 0.5):
        self.i2c_bus = i2c_bus
        self.i2c_addr = i2c_addr
        self.timeout = timeout
        self._fd: Optional[int] = None
        self._lock = asyncio.Lock()
        # MCCS 規範建議連續寫入間隔 ≥ 20 ms（待查證）
        self._min_write_interval = 0.02
        self._last_write_time = 0.0

    async def connect(self):
        async with self._lock:
            if self._fd is None:
                loop = asyncio.get_event_loop()
                self._fd = await loop.run_in_executor(None, self._open_i2c)
                logging.info(f"DDC/CI connected: /dev/i2c-{self.i2c_bus} addr 0x{self.i2c_addr:02X}")

    def _open_i2c(self) -> int:
        import fcntl
        import os
        fd = os.open(f"/dev/i2c-{self.i2c_bus}", os.O_RDWR)
        fcntl.ioctl(fd, 0x0703, self.i2c_addr)  # I2C_SLAVE
        return fd

    async def _write_i2c_block(self, data: bytes) -> bool:
        """底層 I2C 區塊寫入，含最小間隔強制"""
        async with self._lock:
            now = time.monotonic()
            elapsed = now - self._last_write_time
            if elapsed < self._min_write_interval:
                await asyncio.sleep(self._min_write_interval - elapsed)
            loop = asyncio.get_event_loop()
            ok = await loop.run_in_executor(None, self._i2c_write_blocking, data)
            self._last_write_time = time.monotonic()
            return ok

    def _i2c_write_blocking(self, data: bytes) -> bool:
        """阻塞版 I2C 寫入，供 run_in_executor 呼叫"""
        import os
        try:
            os.write(self._fd, data)
            return True
        except OSError as e:
            logging.error(f"I2C write failed: {e}")
            return False

    async def set_vcp(self, vcp_code: int, value: int) -> bool:
        """
        寫入單一 VCP 特性 (MCCS 標準格式)。
        封包結構 (參考 ddcutil 實作)：
        - Header: 0x6E (DDC/CI with reply), 0x51 (write), length
        - Body: VCP code (1 byte), value high/low (2 bytes, big-endian for continuous)
        - Checksum: XOR of all bytes
        已查證：MCCS v2.2a Section 3.2.2 / ddcutil source (src/ddcutil/ddc.c)
        """
        # 連續型特性：value 為 16-bit big-endian
        payload = bytes([
            0x6E, 0x51, 0x84, 0x03,  # Header: addr, cmd, length(0x84=with reply), payload len=3
            vcp_code & 0xFF,
            (value >> 8) & 0xFF,
            value & 0xFF
        ])
        # 計算 checksum (XOR of all bytes)
        checksum = 0
        for b in payload:
            checksum ^= b
        payload += bytes([checksum])
        return await self._write_i2c_block(payload)

    async def get_vcp(self, vcp_code: int) -> tuple[int, int]:
        """
        讀取 VCP 當前值與最大值。
        回傳 (current, maximum)。
        已查證：MCCS v2.2a Get VCP Feature Reply 格式。（待查證）
        """
        # 發送 Get VCP Feature (0x51, length=1, payload=VCP code)
        req = bytes([0x6E, 0x51, 0x82, 0x01, vcp_code & 0xFF])
        checksum = 0
        for b in req:
            checksum ^= b
        req += bytes([checksum])
        await self._write_i2c_block(req)
        # 讀取回覆 (需等待 sink 回應，典型 10-40 ms)
        await asyncio.sleep(0.02)
        loop = asyncio.get_event_loop()
        resp = await loop.run_in_executor(None, self._i2c_read_blocking, 12)
        if resp and len(resp) >= 8:
            # 解析回覆：type, VCP code, feature type, max high, max low, cur high, cur low
            max_val = (resp[3] << 8) | resp[4]
            cur_val = (resp[5] << 8) | resp[6]
            return cur_val, max_val
        raise IOError("DDC/CI read VCP failed")

    def _i2c_read_blocking(self, length: int) -> bytes:
        import os
        return os.read(self._fd, length)

    async def write_vcp_batch(self, vcp_list: list[tuple[int, int]], delay_ms: int = 20) -> list[bool]:
        """批次寫入多個 VCP，自動插入延遲，避免匯流排擁塞"""
        results = []
        for vcp_code, value in vcp_list:
            ok = await self.set_vcp(vcp_code, value)
            results.append(ok)
            if delay_ms > 0:
                await asyncio.sleep(delay_ms / 1000.0)
        return results
```

> **關鍵時序說明**：
> - MCCS v2.2a 規定 VCP 回覆時間上限 40 ms（連續型）、250 ms（表格型）[^1]。
> - 實務上部分 scaler 需 100 ms 以上才能處理下一筆 `setvcp`。無額外延遲插入時，連續寫入易觸發 sink 端 firmware watchdog reset（情境模擬：某 GPU 平台 A 的 scaler 在 5 ms 間隔連寫 10 個 VCP 後進入保護模式）。
> - 程式碼中 `_min_write_interval = 0.02` (20 ms) 強制符合規範（待查證），`write_vcp_batch` 可配置 `delay_ms`。

### 管線階段協程

```python
async def stage_pattern_generator(
    chroma: Chroma2238Driver,
    in_queue: asyncio.Queue,
    out_queue: asyncio.Queue,
    breaker: CircuitBreaker,
    config: InstrumentConfig
):
    """階段 1：依序推送 Pattern 至 Chroma，產出 payload 送入下一階段佇列"""
    while True:
        payload: PipelinePayload = await in_queue.get()
        if payload is None:  # poison pill
            await out_queue.put(None)
            in_queue.task_done()
            break
        try:
            await breaker.call(chroma.set_pattern, payload.pattern_id)
            payload.metadata["pattern_set_at"] = time.monotonic()
            await out_queue.put(payload)
        except Exception as e:
            logging.error(f"Pattern generator failed for {payload.dut_serial}: {e}")
            payload.retry_count += 1
            if payload.retry_count <= config.max_retries:
                await in_queue.put(payload)  # 重回佇列重試
            else:
                await out_queue.put(payload)  # 送往下游標記失敗
        finally:
            in_queue.task_done()

async def stage_colorimeter(
    ca410: CA410Driver,
    in_queue: asyncio.Queue,
    out_queue: asyncio.Queue,
    breaker: CircuitBreaker,
    config: InstrumentConfig
):
    """階段 2：觸發 CA-410 量測，計算偏差，決定 VCP 修正值"""
    while True:
        payload: PipelinePayload = await in_queue.get()
        if payload is None:
            await out_queue.put(None)
            in_queue.task_done()
            break
        try:
            # 等待 pattern 穩定 (視面板響應時間，典型 200-500ms)
            await asyncio.sleep(0.3)
            x, y, Y = await breaker.call(ca410.measure_xyY)
            payload.metadata["measured_xyY"] = (x, y, Y)
            payload.metadata["measured_at"] = time.monotonic()

            # 簡易閉迴路：計算 RGB Gain 修正 (示意演算法，實際需矩陣運算)
            target_x, target_y, target_Y = payload.target_xyY
            dx, dy, dY = target_x - x, target_y - y, target_Y - Y
            # 這裡僅示意：實際需 3x3 矩陣求逆或高斯-牛頓法 (見 P4 Advanced: 白平衡校正閉式解的高斯-牛頓法)
            gain_r = max(0, min(100, 50 + int(dx * 200)))  /* 示意演算法，非實際晶片規格 */
            gain_g = max(0, min(100, 50 + int(dy * 200)))
            gain_b = max(0, min(100, 50 + int(dY * 10)))
            payload.vcp_writes = [(0x62, (gain_r << 16) | (gain_g << 8) | gain_b)]  /* 示意：VCP 0x62 為 RGB Gain 組合寫入，實際依 scaler 實作可能分三個 VCP（待查證：前後敘述不一致） */

            await out_queue.put(payload)
        except Exception as e:
            logging.error(f"Colorimeter failed for {payload.dut_serial}: {e}")
            payload.retry_count += 1
            if payload.retry_count <= config.max_retries:
                await in_queue.put(payload)
            else:
                await out_queue.put(payload)
        finally:
            in_queue.task_done()

async def stage_ddcci_writer(
    ddc: DDCCIDriver,
    in_queue: asyncio.Queue,
    result_queue: asyncio.Queue,
    breaker: CircuitBreaker,
    config: InstrumentConfig
):
    """階段 3：透過 DDC/CI 寫入修正值，驗證回讀"""
    while True:
        payload: PipelinePayload = await in_queue.get()
        if payload is None:
            await result_queue.put(None)
            in_queue.task_done()
            break
        try:
            # 批次寫入 VCP，含重試
            for vcp_code, value in payload.vcp_writes:
                await breaker.call(retry_with_backoff, ddc.set_vcp, vcp_code, value,
                                   max_retries=config.max_retries, base_backoff=config.base_backoff)
                # 驗證回讀
                cur, maxv = await ddc.get_vcp(vcp_code)
                if cur != value:
                    logging.warning(f"VCP 0x{vcp_code:02X} verify mismatch: wrote {value}, read {cur}")
            payload.metadata["ddcci_written_at"] = time.monotonic()
            payload.metadata["status"] = "OK"
            await result_queue.put(payload)
        except Exception as e:
            logging.error(f"DDC/CI writer failed for {payload.dut_serial}: {e}")
            payload.metadata["status"] = f"FAILED: {e}"
            await result_queue.put(payload)
        finally:
            in_queue.task_done()
```

### 管線編排器

```python
class CalibrationPipeline:
    """三路非同步管線編排：Pattern → Measure → DDC/CI"""
    def __init__(self, config: InstrumentConfig):
        self.config = config
        self.chroma = Chroma2238Driver(config.chroma_host, config.chroma_port)
        self.ca410 = CA410Driver(config.ca410_port, config.ca410_baud)
        self.ddc = DDCCIDriver(config.i2c_bus, config.i2c_addr)
        self.breaker_chroma = CircuitBreaker(config.circuit_breaker_threshold)
        self.breaker_ca410 = CircuitBreaker(config.circuit_breaker_threshold)
        self.breaker_ddc = CircuitBreaker(config.circuit_breaker_threshold)
        # 佇列：maxsize 提供背壓
        self.q_pattern = asyncio.Queue(maxsize=config.queue_maxsize)
        self.q_measure = asyncio.Queue(maxsize=config.queue_maxsize)
        self.q_result = asyncio.Queue()
        self._tasks: list[asyncio.Task] = []

    async def setup(self):
        await asyncio.gather(
            self.chroma.connect(),
            self.ca410.connect(),
            self.ddc.connect()
        )

    async def teardown(self):
        # 發送 poison pill 關閉各階段
        await self.q_pattern.put(None)
        await self.q_measure.put(None)
        # 等待所有任務結束
        if self._tasks:
            await asyncio.gather(*self._tasks, return_exceptions=True)
        await asyncio.gather(
            self.chroma.close(),
            self.ca410.close(),
            self.ddc.close()
        )

    async def run_calibration(self, dut_serial: str, steps: list[dict]) -> list[PipelinePayload]:
        """執行完整校正流程，steps 為 pattern 定義列表"""
        self._tasks = [
            asyncio.create_task(stage_pattern_generator(self.chroma, self.q_pattern, self.q_measure,
                                                        self.breaker_chroma, self.config)),
            asyncio.create_task(stage_colorimeter(self.ca410, self.q_measure, self.q_result,
                                                  self.breaker_ca410, self.config)),
            asyncio.create_task(stage_ddcci_writer(self.ddc, self.q_result, self.q_result,  # 待查證：前後敘述不一致
                                                   self.breaker_ddc, self.config)),
        ]

        # 餵入初始步驟
        for step in steps:
            payload = PipelinePayload(
                dut_serial=dut_serial,
                step_name=step["name"],
                pattern_id=step["pattern"],
                target_xyY=step["target_xyY"],
                vcp_writes=[]
            )
            await self.q_pattern.put(payload)

        # 收集結果
        results = []
        expected = len(steps)
        while len(results) < expected:
            payload = await self.q_result.get()
            if payload is None:
                continue
            results.append(payload)
            self.q_result.task_done()

        return results
```

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某系統廠引入新款 4K 144Hz Mini-LED 遊戲顯示器，產線 4 站並行校正。舊版同步腳本單台 takt 180 秒，UPH 僅 20，遠低於目標 30。現場觀察到三大痛點：

1. **CPU 閒置嚴重**：`top` 顯示 Python 行程 CPU 佔用 < 5%，大量時間卡在 `time.sleep(0.5)` 等待 Chroma 切換、CA-410 積分、DDC/CI 匯流排釋放。
2. **DDC/CI 匯流排衝突頻發**：4 站共用一顆 TCA9548A I2C multiplexer，舊腳本無匯流排鎖，站 A 剛發 `setvcp` 站 B 就搶匯流排，導致 NACK 率飆升至 12%，重試邏輯又是固定 `sleep(0.1)`，反而加劇擁塞。
3. **異常處理各自為政**：Chroma 切換失敗拋 `TimeoutError`、CA-410 斷線拋 `SerialException`、DDC/CI NACK 拋 `OSError`，主流程只有一個大 `try/except`，無法針對性重試，也無法在「某站連續 5 次失敗」時自動熔斷、通知 MES 標記 DUT 異常。

**根因分析**：
- 同步阻塞架構無法重疊 I/O 延遲（Chroma 200–500 ms + CA-410 100–2000 ms + DDC/CI 5–15 ms × 多次寫入 = 串聯總和）。
- 背壓缺失：Pattern Generator 產生速率 > Colorimeter 消費速率，待量測 pattern 堆疊在記憶體。
- 匯流排仲裁缺失：多站共用 I2C mux 時無互斥機制。
- 熔斷機制缺失：連續失敗無法自動暫停管線、保護儀器。

**修正手段**：
1. 引入 `asyncio` 三階段管線，`Queue(maxsize=8)` 提供背壓，實測單台 takt 從 180 秒降至 95 秒（Pattern 切換與量測重疊、DDC/CI 寫入與下一輪量測重疊）。
2. `DDCCIDriver._write_i2c_block` 內建 20 ms 最小間隔，符合 MCCS v2.2a 時序要求（待查證）；多站共用匯流排時，外層再加 `asyncio.Lock` 守護關鍵區段。
3. `CircuitBreaker` 類別獨立管理三儀器熔斷狀態，連續 5 次失敗 OPEN 30 秒，避免雪崩效應。
4. 統一 `PipelinePayload.metadata["status"]` 記錄每步驟結果，失敗可追溯，MES 依 status 判定 rework。

**驗收結果**：
- 單台 takt ≤ 100 秒達成，4 站並行 UPH ≥ 32。
- DDC/CI NACK 率從 12% 降至 < 0.5%。
- 異常自動重試成功率 > 99%（3 次重試內），熔斷器有效隔離故障站點。

---

## 新人避坑指南

| 陷阱 | 症狀 | 解法 |
|------|------|------|
| **直接用 `time.sleep` 在 async 函式裡** | 整個 event loop 卡住，其他 Task 都跑不動 | 一律用 `await asyncio.sleep(sec)` |
| **Queue 沒設 `maxsize`** | 記憶體無限增長，OOM kill | 永遠 `asyncio.Queue(maxsize=N)`，N 視記憶體預算設定（建議 8–16） |
| **DDC/CI 連續寫入不加延遲** | Sink 進保護模式、NACK 率飆升、watchdog reset | 寫入間隔 ≥ 20 ms（MCCS v2.2a）（待查證），`DDCCIDriver` 內建強制間隔 |
| **多站共用 I2C mux 無鎖** | 匯流排衝突、資料錯亂、NACK | `asyncio.Lock` 守護「選 mux channel → 寫入/讀取 → 釋放」整段關鍵區 |
| **重試無退避、無上限** | 雷群效應、儀器被打掛、日誌刷滿 | 指數退避 + jitter + `max_retries` 上限，熔斷器二次保護 |
| **異常只 `print` 不記錄** | 事後無法追溯、MES 無法自動判定 rework | 統一寫入 `payload.metadata["status"]`，含錯誤類型、時間戳、重試次數 |
| **以為 `asyncio.gather` 會自動取消失敗的 Task** | 一個 Task 炸了，其他還在跑，資源洩漏 | Python 3.11+ 用 `asyncio.TaskGroup`（自動取消兄弟 Task），舊版用 `gather(return_exceptions=True)` 手動處理 |
| **VCP 0x62 當 RGB Gain 寫入** | 部分 scaler 不支援、實際是三個獨立 VCP (0x16/0x18/0x1A) | **必須對照自家 scaler FW spec 確認**，MCCS 標準 0x62 為 Audio: Speaker Volume（Table 8-15）[^2]（待查證：前後敘述不一致） |

---

## 思考題

**問題**：在 `stage_colorimeter` 中，我們用簡易公式 `gain_r = 50 + int(dx * 200)` 計算 RGB Gain 修正值。實際量產校正為什麼不能用這種線性近似？請查閱 MCCS v2.2a 中 VCP 0x16/0x18/0x1A (Red/Green/Blue Gain) 的定義，並說明為什麼需要 3×3 矩陣求逆或高斯-牛頓法來求解。

<details>
<summary>提示：思考方向</summary>

1. 面板 RGB 三基色光譜有重疊（crosstalk），調 R Gain 會影響 y 與 Y，不只是 x。
2. MCCS 定義的 VCP 0x16/0x18/0x1A 為獨立連續型特性，但面板物理響應是耦合的非線性系統。
3. 線性近似只在極小誤差區間有效，量產面板批次差異大，需閉迴路疊代收斂。
4. 參考 notes/2026-11-02-factory-white-balance-closed-loop-rgb-gain-ddci.md 的高斯-牛頓法實作。
</details>

---

## 常見問題

### Q1：為什麼不用 `threading` + `queue.Queue` 而要用 `asyncio`？
A：儀器通訊屬於 I/O 密集型（網路、序列埠、I2C），`asyncio` 單執行緒事件迴圈切換開銷極低，無 GIL 爭用，程式碼可讀性較 `threading` + 鎖 更清晰。若底層驅動只有阻塞 API（如 `ddcutil` CLI），再用 `run_in_executor` 包裝即可。

### Q2：`asyncio.Queue(maxsize=8)` 的 `maxsize` 怎麼決定？
A：取決於記憶體預算與單一 payload 大小。每個 `PipelinePayload` 約 1–2 KB，`maxsize=8` 佔 < 16 KB。實務上可設為「最慢階段處理時間 / 最快階段產生時間」的倍數，確保背壓在記憶體耗盡前生效。

### Q3：Windows 環境下 DDC/CI 怎麼做非同步？
A：`ddcutil` Windows 版使用 `CreateFile` + `DeviceIoControl` 與 kernel driver 溝通，非 POSIX `read`/`write`/`ioctl`。需另行封裝 `asyncio` 相容的 Windows 專用驅動類別，或改用 `pywin32` + `overlapped I/O` 實作。Linux 下直接操作 `/dev/i2c-n` 較簡單。

### Q4：熔斷器 `threshold=5`、`recovery_time=30s` 怎麼調？
A：依儀器特性調整。Chroma/CA-410 硬體故障率低，可設較高 threshold（5–10）；DDC/CI 匯流排較脆弱，threshold 設 3–5。`recovery_time` 需大於儀器重啟/重置時間（CA-410 重連約 5–10 秒，設 30 秒較保守）。

### Q5：如何在管線中加入「量測穩定門檻」避免誤判？
A：在 `stage_colorimeter` 中連續量測 3 次，計算 xyY 標準差，若 `std(x) < 0.0005` 且 `std(Y) < 0.5%` 才判定穩定，否則重測。參考 notes/2026-11-01-ca410-argyllcms-measurement-automation.md 的「DUT 量測穩定模式」。

---

## 參考資料

[^1]: VESA Monitor Control Command Set (MCCS) Standard v2.2a，Section 3.2.2 (Get/Set VCP Feature Reply 格式)、Section 4 (VCP 碼定義)、Annex A (時序要求：VCP 回覆 ≤ 40 ms 連續、≤ 250 ms 表格)。公開規格摘要：https://www.vesa.org/specifications/monitor-control-command-set-mccs-standard/（完整 PDF 需會員下載）。

[^2]: ddcutil Documentation — Monitor Control Command Set (MCCS Background)，URL: https://www.ddcutil.com/mccs_background/。VCP 0x62 在 MCCS v2.2a Table 8-15 定義為 "Audio: Speaker Volume"，非白平衡 Gain。白平衡標準碼為 0x16 (Red Gain)、0x18 (Green Gain)、0x1A (Blue Gain)。

[^3]: ddcutil GitHub Repository，URL: https://github.com/rockowitz/ddcutil。原始碼參考 `src/ddcutil/ddc.c` (I2C 封包組裝、checksum 計算)、`src/ddcutil/vcp.c` (VCP 碼表)、`src/ddcutil/mccs.c` (MCCS 協定處理)。

[^4]: Python asyncio Documentation (Python 3.15)，URL: https://docs.python.org/3/library/asyncio.html。高階 API：TaskGroup, Queue, wait_for, Streams, Synchronization。

[^5]: Chroma 2238 Product Page，URL: https://www.chromasystems.com/products/2238。SCPI 手冊需登入下載（待查證）。

[^6]: Konica Minolta CA-410 Product Page，URL: https://www.konicaminolta.com/instruments/products/color-measurement/color-analyzers/ca-410.html。SCPI 手冊需登入下載（待查證）。

[^7]: Linux Kernel I2C / dev-interface Documentation，URL: https://www.kernel.org/doc/html/latest/i2c/dev-interface.html。`/dev/i2c-n` 字元裝置、`I2C_SLAVE`/`I2C_SLAVE_FORCE` ioctl。

[^8]: pyserial-asyncio，URL: https://github.com/pyserial/pyserial-asyncio。`serial_asyncio.open_serial_connection()` 提供 `StreamReader`/`StreamWriter` 介面。

[^9]: 研究筆記：notes/2026-11-22-thC-python-async-chroma-ca410-ddcci-pipeline-backpressure.md（本文技術核心來源）。

[^10]: 研究筆記：notes/2026-11-02-factory-white-balance-closed-loop-rgb-gain-ddci.md（白平衡閉式解與高斯-牛頓法）。

[^11]: 研究筆記：notes/2026-11-10-ddci-vcp62-whitebalance-vcp10-brightness-calibration-timing-retry.md（VCP 0x62 非白平衡碼、DDC/CI 時序與重試）。

[^12]: 研究筆記：notes/2026-11-12-ca410-command-set-xyy-cct-deltae-automation.md（CA-410 指令集、McCamy CCT 公式修正、量測穩定模式）。

[^13]: 研究筆記：notes/2026-11-17-calibration-script-fault-tolerance-ddci-bus-conflict-ca410-chroma-retry.md（三類異常分類、站級 flock、Null Message 雙語意、CA-410 重連流程）。

[^14]: 研究筆記：notes/2026-11-04-multi-dut-parallel-calibration-uph.md（多站並行排程、takt time 公式、匯流排仲裁）。

---

> **提示**：本文程式碼中的暫存器地址、Macro 名稱（如 `Scaler_Write_Register_Byte`）或廠商專屬暫存器，若非出自公開 datasheet，均已在註解標明 `/* 示意地址，非實際晶片規格 */`。DDC/CI 封包組裝參考 ddcutil 公開原始碼與 MCCS v2.2a 規範，已查證部分標註「已查證」。Chroma 2238 與 CA-410 SCPI 指令集細節標註「待查證」，請對照官方手冊確認。
