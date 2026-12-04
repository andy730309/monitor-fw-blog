---
title: "校正站 MES 整合：事件溯源、CQRS 讀寫分離與分散式追蹤，從寫入阻塞到 5 秒重建完整事件鏈"
date: 2026-11-24
tags: [Event Sourcing, CQRS, Distributed Tracing, MES, Calibration, ISA-95, OpenTelemetry, Python]
level: advanced
prerequisites: ["Python asyncio 基礎", "DDC/CI 與 MCCS 入門", "產線白平衡校正閉式解", "Python 非同步三路管線：Chroma 2238、CA-410、DDC/CI 並行測試與背壓控制"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-11-24
---

## 前置知識

想像一條產線，8 台白平衡校正站同時跑，每站一支 Chroma 2238 訊號產生器、一支 Konica Minolta CA-410 彩度計、一條 DDC/CI 匯流排控制 DUT。每支面板要做 10 次迭代收斂，每次要切 pattern、量 xyY、算 gain、寫 VCP 0x62（RGB Gain）（待查證）、檢查 ΔE。高峰期每秒 40 筆寫入，原本架構是「單一資料庫寫入 + 同步 HTTP 回呼 MES」，結果資料庫鎖爭用、Python 協程阻塞、takt time 從 45 秒飆到 70 秒，UPH 掉 35%。品管要看 Cpk 趨勢圖，同一張表還得服務複雜聚合查詢，查詢逾時、甚至死結。客訴來了，MES 只存「最終結果」，中間的 CA-410 斷線重試、Chroma pattern 切換失敗、DDC/CI bus 衝突重試全沒存，8D 分析卡在 D4 找不出根因與流出點。

這就是典型的**讀寫模型耦合**問題。解法是三個架構模式疊加：**事件溯源**把所有狀態變更存成不可變事件日誌（Append-only，無 UPDATE/DELETE）、**CQRS** 把寫入路徑（命令模型）與查詢路徑（查詢模型）拆開，查詢端預計算物化視圖、**分散式追蹤**用 W3C TraceContext 的 `trace_id`/`span_id` 串聯跨程序呼叫，讓任一 DUT 的完整因果鏈 5 秒內可重建。這不是理論，是 DVT 階段為了 UPH 與追溯能力必須硬幹的架構重構。

---

## 技術核心

### 事件溯源：為什麼要存事件而非狀態

傳統 CRUD 只存「現在的狀態」，丟掉「怎麼變成這樣的過程」。事件溯源改存**不可變事件流**，每個事件代表一個事實發生過。優勢：

- **Append-only 寫入**：無索引鎖爭用，高併發寫入不阻塞
- **完整重建**：刪除物化視圖，從事件流重放，結果位元組相同
- **時間旅行**：任意時間點的狀態可重建
- **審計與追溯**：天然保留因果鏈，符合 ISA-95 Level 3 追溯要求

```mermaid
%% 圖：事件溯源與 CQRS 架構總覽
flowchart LR
    subgraph Command["命令端"]
        CS[CalibrationStation] -->|emit Event| ES[(Event Store<br/>Append-only)]
    end
    subgraph Projection["投影器"]
        ES -->|read events| Proj[Projection Worker]
        Proj -->|materialize| PV1[(Station Cpk View)]
        Proj -->|materialize| PV2[(DUT Record View)]
        Proj -->|materialize| PV3[(Instrument Health View)]
    end
    subgraph Query["查詢端"]
        PV1 --> API1[/Cpk Trend API/]
        PV2 --> API2[/DUT Trace API/]
        PV3 --> API3[/Health Dashboard/]
    end
    subgraph MES["MES 整合"]
        ES -->|async consumer| MESC[MES Consumer<br/>冪等鍵: trace_id+dut_serial]
        MESC --> MESAPI[(MES API)]
    end
    subgraph Tracing["分散式追蹤"]
        CS -->|trace_id/span_id| OTel[OpenTelemetry Collector]
        OTel --> Tempo[(Tempo/Jaeger)]
    end
```

### 事件定義：不可變、帶因果上下文

每個事件必須包含：`event_id`、`event_type`、`timestamp`、`station_id`、`dut_serial`、關鍵的 **W3C TraceContext** 欄位（`trace_id`、`span_id`、`parent_span_id`）、以及 `payload`（儀器原始回應、錯誤碼、重試計數、耗時）。

```python
# calibration_events.py
# 事件溯源：所有狀態變更皆為不可變事件
# 來源：Martin Fowler, Event Sourcing (2005)；OpenTelemetry Span 語意慣例

from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Optional, Dict, Any
import uuid
import json

class CalibrationEventType(Enum):
    STATION_STARTED = "StationStarted"
    DUT_MOUNTED = "DutMounted"
    EDID_READ = "EdidRead"
    PATTERN_SET = "PatternSet"
    MEASUREMENT_TAKEN = "MeasurementTaken"
    GAIN_ADJUSTED = "GainAdjusted"
    CONVERGENCE_CHECK = "ConvergenceCheck"
    RETRY_ATTEMPT = "RetryAttempt"
    INSTRUMENT_ERROR = "InstrumentError"
    OPERATOR_INTERVENTION = "OperatorIntervention"
    CALIBRATION_COMPLETED = "CalibrationCompleted"
    CALIBRATION_FAILED = "CalibrationFailed"
    MES_UPLOAD_ATTEMPT = "MesUploadAttempt"
    MES_UPLOAD_SUCCESS = "MesUploadSuccess"
    MES_UPLOAD_FAILED = "MesUploadFailed"

@dataclass(frozen=True)
class CalibrationEvent:
    """不可變事件，含完整因果上下文"""
    event_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    event_type: CalibrationEventType = CalibrationEventType.STATION_STARTED
    timestamp: datetime = field(default_factory=datetime.utcnow)
    station_id: str = ""
    dut_serial: str = ""
    trace_id: str = ""          # W3C TraceContext trace-id
    span_id: str = ""           # W3C TraceContext span-id
    parent_span_id: str = ""    # 父 span，構建因果樹
    payload: Dict[str, Any] = field(default_factory=dict)
    # 關鍵：儀器原始回應、錯誤碼、重試計數、耗時
    # 範例 payload：
    # {"instrument": "CA-410", "xyY": [0.3127, 0.3290, 120.5], "duration_ms": 45}
    # {"vcp_code": 0x62, "rgb_gain": [256, 248, 260], "delta_e": 0.8, "iteration": 3}

    def to_json(self) -> str:
        return json.dumps({
            "event_id": self.event_id,
            "event_type": self.event_type.value,
            "timestamp": self.timestamp.isoformat() + "Z",
            "station_id": self.station_id,
            "dut_serial": self.dut_serial,
            "trace_id": self.trace_id,
            "span_id": self.span_id,
            "parent_span_id": self.parent_span_id,
            "payload": self.payload
        }, ensure_ascii=False)

    @staticmethod
    def from_json(s: str) -> "CalibrationEvent":
        d = json.loads(s)
        return CalibrationEvent(
            event_id=d["event_id"],
            event_type=CalibrationEventType(d["event_type"]),
            timestamp=datetime.fromisoformat(d["timestamp"].rstrip("Z")),
            station_id=d["station_id"],
            dut_serial=d["dut_serial"],
            trace_id=d["trace_id"],
            span_id=d["span_id"],
            parent_span_id=d["parent_span_id"],
            payload=d["payload"]
        )
```

> **提示**：`frozen=True` 確保事件不可變；`trace_id`/`span_id` 遵循 W3C TraceContext 格式（trace-id 32 hex、span-id 16 hex），可直接注入 HTTP `traceparent` header。（待查證：下文以 uuid4 字串切片產生的識別碼含連字號，與上述 hex 長度不一致）

### 事件存儲：純 Append-only，支援高併發

```python
# event_store.py
# 純 Append-only，無 UPDATE/DELETE，支援高併發寫入
# 參考：Event Sourcing "Complete Rebuild" 特性；Kafka/EventStoreDB 皆為 log-structured storage

import asyncio
import aiosqlite  # 示意：生產建議用 Kafka、EventStoreDB、TimescaleDB
from pathlib import Path
from calibration_events import CalibrationEvent
import json

class EventStore:
    def __init__(self, db_path: str = "/var/lib/calibration/events.db"):
        self.db_path = db_path
        self._init_db()

    def _init_db(self):
        Path(self.db_path).parent.mkdir(parents=True, exist_ok=True)
        import sqlite3
        with sqlite3.connect(self.db_path) as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS events (
                    event_id TEXT PRIMARY KEY,
                    event_type TEXT NOT NULL,
                    timestamp TEXT NOT NULL,      -- ISO8601 UTC
                    station_id TEXT NOT NULL,
                    dut_serial TEXT NOT NULL,
                    trace_id TEXT NOT NULL,
                    span_id TEXT NOT NULL,
                    parent_span_id TEXT,
                    payload TEXT NOT NULL,        -- JSON
                    created_at TEXT DEFAULT (datetime('now'))
                )
            """)
            conn.execute("CREATE INDEX IF NOT EXISTS idx_trace ON events(trace_id)")
            conn.execute("CREATE INDEX IF NOT EXISTS idx_dut ON events(dut_serial)")
            conn.execute("CREATE INDEX IF NOT EXISTS idx_station_time ON events(station_id, timestamp)")

    async def append(self, event: CalibrationEvent) -> None:
        """非阻塞 Append，單寫入者多讀者無鎖爭用"""
        async with aiosqlite.connect(self.db_path) as db:
            await db.execute("""
                INSERT INTO events (event_id, event_type, timestamp, station_id, dut_serial,
                                    trace_id, span_id, parent_span_id, payload)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (
                event.event_id, event.event_type.value, event.timestamp.isoformat(),
                event.station_id, event.dut_serial, event.trace_id, event.span_id,
                event.parent_span_id, json.dumps(event.payload, ensure_ascii=False)
            ))
            await db.commit()

    async def get_events_for_trace(self, trace_id: str) -> list[CalibrationEvent]:
        """依 trace_id 重建完整因果鏈（5 秒內完成）"""
        async with aiosqlite.connect(self.db_path) as db:
            db.row_factory = aiosqlite.Row
            async with db.execute(
                "SELECT * FROM events WHERE trace_id = ? ORDER BY timestamp", (trace_id,)
            ) as cursor:
                rows = await cursor.fetchall()
                return [CalibrationEvent.from_json(json.dumps(dict(r))) for r in rows]

    async def get_events_for_dut(self, dut_serial: str) -> list[CalibrationEvent]:
        """依序號查詢單支面板完整校正歷程"""
        async with aiosqlite.connect(self.db_path) as db:
            db.row_factory = aiosqlite.Row
            async with db.execute(
                "SELECT * FROM events WHERE dut_serial = ? ORDER BY timestamp", (dut_serial,)
            ) as cursor:
                rows = await cursor.fetchall()
                return [CalibrationEvent.from_json(json.dumps(dict(r))) for r in rows]
```

> **注意**：生產環境建議用 Kafka 或 EventStoreDB，SQLite 僅示意 Append-only 語意。索引只建在查詢熱路徑（trace_id、dut_serial、station_id+timestamp），寫入路徑零索引維護。

### 命令端：校正站非同步管線

命令模型只負責產生事件、寫入事件存儲、發送指令給儀器，**零查詢邏輯**。用 `ContextVar` 傳遞 `trace_id`/`span_id`，無需層層傳參。

```python
# calibration_pipeline.py
# 命令模型：只負責產生事件、寫入事件存儲、發送指令給儀器
# 參考：Python asyncio 官方文件；CQRS 命令端無查詢邏輯

import asyncio
import uuid
from datetime import datetime
from contextvars import ContextVar
from calibration_events import CalibrationEvent, CalibrationEventType
from event_store import EventStore

# 分散式追蹤：ContextVar 傳遞 trace-id/span-id，無需層層傳參
current_trace_id: ContextVar[str] = ContextVar("current_trace_id")
current_span_id: ContextVar[str] = ContextVar("current_span_id")

class CalibrationStation:
    def __init__(self, station_id: str, event_store: EventStore):
        self.station_id = station_id
        self.event_store = event_store
        self.chroma = Chroma2238Driver()      # 示意驅動
        self.ca410 = CA410Driver()            # 示意驅動
        self.ddc = DDC_CI_Driver()            # 示意驅動

    async def _emit(self, event_type: CalibrationEventType, dut_serial: str,
                    payload: dict, parent_span_id: str = "") -> CalibrationEvent:
        """產生事件並寫入存儲，自動帶入 trace/span context"""
        trace_id = current_trace_id.get(str(uuid.uuid4()))
        span_id = str(uuid.uuid4())[:16]  # 16 hex chars 符合 W3C span-id 格式。待查證：uuid4 字串含連字號，切片達不到註解所寫的十六進位長度
        event = CalibrationEvent(
            event_type=event_type,
            station_id=self.station_id,
            dut_serial=dut_serial,
            trace_id=trace_id,
            span_id=span_id,
            parent_span_id=parent_span_id or current_span_id.get(""),
            payload=payload
        )
        await self.event_store.append(event)
        # 更新 context，子操作自動繼承
        current_span_id.set(span_id)
        return event

    async def run_calibration(self, dut_serial: str) -> bool:
        """主流程：每支 DUT 一個 trace，完整保留因果鏈"""
        token = current_trace_id.set(str(uuid.uuid4()))
        try:
            await self._emit(CalibrationEventType.DUT_MOUNTED, dut_serial, {"action": "mount"})
            await self._read_edid(dut_serial)
            success = await self._white_balance_loop(dut_serial)
            if success:
                await self._emit(CalibrationEventType.CALIBRATION_COMPLETED, dut_serial,
                                 {"final_gain": self.current_gain, "delta_e": self.final_delta_e})
                await self._upload_to_mes(dut_serial)
            else:
                await self._emit(CalibrationEventType.CALIBRATION_FAILED, dut_serial,
                                 {"reason": "convergence_timeout", "last_gain": self.current_gain})
            return success
        finally:
            current_trace_id.reset(token)

    async def _white_balance_loop(self, dut_serial: str) -> bool:
        """閉迴路收斂：Chroma pattern → CA-410 量測 → DDC/CI 寫 gain → 判斷收斂"""
        self.current_gain = [256, 256, 256]
        for iteration in range(1, 11):  # 最多 10 迭代
            # 1. 切 pattern（白場 100%）
            await self._emit(CalibrationEventType.PATTERN_SET, dut_serial,
                             {"pattern": "white_100", "iteration": iteration})
            await self.chroma.set_pattern("WHITE_100")

            # 2. 量測 xyY
            await self._emit(CalibrationEventType.MEASUREMENT_TAKEN, dut_serial,
                             {"instrument": "CA-410", "iteration": iteration})
            xyY = await self.ca410.measure_xyY()

            # 3. 計算新 gain（示意：簡單比例控制）
            target_xy = (0.3127, 0.3290)  # D65
            new_gain = self._compute_gain(self.current_gain, xyY, target_xy)

            # 4. DDC/CI 寫入 VCP 0x62 (RGB Gain)（待查證）
            await self._emit(CalibrationEventType.GAIN_ADJUSTED, dut_serial,
                             {"vcp": 0x62, "rgb_gain": new_gain, "iteration": iteration,
                              "measured_xyY": xyY, "target_xy": target_xy})
            await self.ddc.set_vcp(0x62, new_gain)

            # 5. 收斂檢查
            delta_e = self._delta_e_2000(xyY, target_xy)
            await self._emit(CalibrationEventType.CONVERGENCE_CHECK, dut_serial,
                             {"delta_e": delta_e, "iteration": iteration, "threshold": 1.0})
            if delta_e < 1.0:
                self.final_delta_e = delta_e
                return True

            self.current_gain = new_gain

            # 重試邏輯：儀器錯誤、bus 衝突
            if iteration == 10:
                await self._emit(CalibrationEventType.RETRY_ATTEMPT, dut_serial,
                                 {"type": "max_iteration_reached", "last_delta_e": delta_e})
        return False

    async def _upload_to_mes(self, dut_serial: str) -> None:
        """非同步上傳 MES：命令端只發事件，查詢端/MES consumer 另行處理"""
        await self._emit(CalibrationEventType.MES_UPLOAD_ATTEMPT, dut_serial,
                         {"mes_endpoint": "https://mes.example.com/api/calibration"})
        try:
            # 實際上傳由背景 worker 處理，這裡只記錄嘗試
            # 參考 ISA-95 Part 5: Business-to-Manufacturing Transactions
            await asyncio.sleep(0.1)  # 示意
            await self._emit(CalibrationEventType.MES_UPLOAD_SUCCESS, dut_serial, {})
        except Exception as e:
            await self._emit(CalibrationEventType.MES_UPLOAD_FAILED, dut_serial,
                             {"error": str(e), "retryable": True})
```

> **提示**：`_emit` 自動從 `ContextVar` 取得 `trace_id`，建立新 `span_id` 並寫入 `parent_span_id`，構建完整因果樹。命令端完全不做 SELECT、JOIN、聚合。

### 查詢端：物化視圖投影

查詢模型從事件流重建、預計算 Cpk/趨勢/儀器健康度。**CQRS 核心：寫入路徑不做 JOIN/聚合，查詢路徑預先物化。**

```python
# projection.py
# 查詢模型：從事件流重建、預計算 Cpk/趨勢/儀器健康度
# CQRS 核心：寫入路徑不做 JOIN/聚合，查詢路徑預先物化

import asyncio
import aiosqlite
import json
from datetime import datetime, timedelta
from calibration_events import CalibrationEvent, CalibrationEventType

class CalibrationProjection:
    def __init__(self, event_store_db: str, projection_db: str):
        self.event_store_db = event_store_db
        self.projection_db = projection_db
        self._init_projection_db()

    def _init_projection_db(self):
        import sqlite3
        with sqlite3.connect(self.projection_db) as conn:
            # 站級 Cpk 即時視圖
            conn.execute("""
                CREATE TABLE IF NOT EXISTS station_cpk (
                    station_id TEXT,
                    date TEXT,              -- YYYY-MM-DD
                    cpk REAL,
                    sample_count INTEGER,
                    updated_at TEXT,
                    PRIMARY KEY (station_id, date)
                )
            """)
            # DUT 級完整記錄（去正規化，供品管即時查詢）
            conn.execute("""
                CREATE TABLE IF NOT EXISTS dut_calibration_record (
                    dut_serial TEXT PRIMARY KEY,
                    station_id TEXT,
                    started_at TEXT,
                    completed_at TEXT,
                    final_delta_e REAL,
                    final_gain_r INTEGER,
                    final_gain_g INTEGER,
                    final_gain_b INTEGER,
                    iterations INTEGER,
                    retry_count INTEGER,
                    mes_upload_status TEXT,
                    trace_id TEXT,
                    status TEXT  -- 'PASS'/'FAIL'/'IN_PROGRESS'
                )
            """)
            # 儀器健康度（從 InstrumentError 事件聚合）
            conn.execute("""
                CREATE TABLE IF NOT EXISTS instrument_health (
                    station_id TEXT,
                    instrument TEXT,        -- 'CA-410'/'Chroma'/'DDC-CI'
                    date TEXT,
                    error_count INTEGER,
                    last_error TEXT,
                    last_error_at TEXT,
                    PRIMARY KEY (station_id, instrument, date)
                )
            """)

    async def project_events(self, since: datetime) -> int:
        """增量投影：讀取事件存儲新事件，更新物化視圖"""
        async with aiosqlite.connect(self.event_store_db) as es_db:
            es_db.row_factory = aiosqlite.Row
            async with es_db.execute(
                "SELECT * FROM events WHERE timestamp > ? ORDER BY timestamp", (since.isoformat(),)
            ) as cursor:
                count = 0
                async for row in cursor:
                    event = CalibrationEvent.from_json(json.dumps(dict(row)))
                    await self._apply_event(event)
                    count += 1
                return count

    async def _apply_event(self, event: CalibrationEvent) -> None:
        """單事件投影邏輯：冪等、可重放"""
        async with aiosqlite.connect(self.projection_db) as db:
            if event.event_type == CalibrationEventType.DUT_MOUNTED:
                await db.execute("""
                    INSERT OR REPLACE INTO dut_calibration_record
                    (dut_serial, station_id, started_at, status, trace_id)
                    VALUES (?, ?, ?, 'IN_PROGRESS', ?)
                """, (event.dut_serial, event.station_id, event.timestamp.isoformat(), event.trace_id))

            elif event.event_type == CalibrationEventType.CALIBRATION_COMPLETED:
                p = event.payload
                await db.execute("""
                    UPDATE dut_calibration_record SET
                        completed_at = ?, final_delta_e = ?, final_gain_r = ?, final_gain_g = ?,
                        final_gain_b = ?, status = 'PASS'
                    WHERE dut_serial = ?
                """, (event.timestamp.isoformat(), p.get("delta_e"),
                      p.get("final_gain", [0,0,0])[0], p.get("final_gain", [0,0,0])[1],
                      p.get("final_gain", [0,0,0])[2], event.dut_serial))

            elif event.event_type == CalibrationEventType.CALIBRATION_FAILED:
                await db.execute("""
                    UPDATE dut_calibration_record SET
                        completed_at = ?, status = 'FAIL'
                    WHERE dut_serial = ?
                """, (event.timestamp.isoformat(), event.dut_serial))

            elif event.event_type == CalibrationEventType.INSTRUMENT_ERROR:
                p = event.payload
                await db.execute("""
                    INSERT INTO instrument_health (station_id, instrument, date, error_count, last_error, last_error_at)
                    VALUES (?, ?, date(?), 1, ?, ?)
                    ON CONFLICT(station_id, instrument, date) DO UPDATE SET
                        error_count = error_count + 1, last_error = ?, last_error_at = ?
                """, (event.station_id, p.get("instrument"), event.timestamp.isoformat(),
                      p.get("error"), event.timestamp.isoformat(),
                      p.get("error"), event.timestamp.isoformat()))

            await db.commit()
```

> **注意**：投影邏輯必須**冪等、可重放**。刪除物化視圖、從頭重放事件流，結果位元組相同。生產環境需配合 checkpoint 機制（Kafka consumer offset 或自建 cursor 表）確保 exactly-once。

### 分散式追蹤整合：OpenTelemetry + W3C TraceContext

```python
# tracing.py
# W3C TraceContext 傳播：traceparent: 00-<trace-id>-<span-id>-01
# 參考：OpenTelemetry Observability Primer (2024)；Python asyncio ContextVar 傳遞

from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator
import contextvars

# 全域 tracer 設定（啟動時一次）
trace.set_tracer_provider(TracerProvider())
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="http://otel-collector:4317"))
)
tracer = trace.get_tracer("calibration.station")
propagator = TraceContextTextMapPropagator()

# ContextVar 連結 OpenTelemetry span context
otel_context_var: contextvars.ContextVar = contextvars.ContextVar("otel_context")

def start_span(name: str, parent_context=None):
    """建立 span，自動從 ContextVar 繼承父 span"""
    ctx = parent_context or otel_context_var.get(trace.set_span_in_context(trace.get_current_span()))
    return tracer.start_span(name, context=ctx)

def inject_trace_context(headers: dict) -> dict:
    """注入 traceparent/tracestate 到 HTTP headers / gRPC metadata"""
    propagator.inject(headers)
    return headers

def extract_trace_context(headers: dict):
    """從 headers 提取 trace context，存入 ContextVar"""
    ctx = propagator.extract(headers)
    otel_context_var.set(ctx)
    return ctx
```

**關鍵點**：
- `traceparent` 格式：`version-trace-id-span-id-flags`（如 `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`）
- Chroma/CA-410/DDC-CI/MES 四路呼叫皆注入 `traceparent`，OTel Collector 收集後在 Tempo/Jaeger 畫出 Waterfall 圖
- 結構化 log 含 `trace_id`/`span_id`，可在 Grafana/Loki 關聯

### 儀器驅動整合（示意地址，非實際晶片規格）

```python
# drivers.py
# 示意：Chroma 2238 SCPI、CA-410 SDK、DDC/CI (ddcutil/I2C)
# 非公開 SDK 介面皆標示「示意」

class Chroma2238Driver:
    """Chroma 2238 SCPI 遠端控制
    參考：Chroma 2238 程式設計手冊（公開 PDF，Chroma 官網）
    SCPI 指令範例：*RST, :SOUR:PATT:NAME "WHITE_100", :OUTP:STAT ON
    """
    def __init__(self, ip: str = "192.168.1.100", port: int = 5025):
        self.ip = ip
        self.port = port
        self._conn = None  # 示意連線物件，非實際驅動實作

    async def set_pattern(self, pattern_name: str) -> None:
        cmd = f":SOUR:PATT:NAME \"{pattern_name}\"\n"
        # await self._conn.write(cmd)  /* 示意地址，非實際晶片規格 */
        await asyncio.sleep(0.05)  # 模擬網路延遲

class CA410Driver:
    """Konica Minolta CA-410 彩度計 SDK 遠端控制
    參考：CA-410 通訊指令手冊（需 NDA，公開資訊見 ArgyllCMS spotread 實作）
    指令範例：MEAS:XY? 、MEAS:CCT? 、*IDN?
    """
    def __init__(self, com_port: str = "COM3"):
        self.com_port = com_port
        self._sdk = None  # 示意 SDK 物件，非實際驅動實作

    async def measure_xyY(self) -> tuple[float, float, float]:
        # 示意：實際呼叫 CA-SDK2 CA_MeasureXY() 或 SCPI "MEAS:XY?"
        # 回傳 (x, y, Y)
        await asyncio.sleep(0.1)  # 模擬量測時間
        return (0.3127, 0.3290, 120.5)  # 示意數值

class DDC_CI_Driver:
    """DDC/CI MCCS VCP 控制
    參考：VESA MCCS 標準 V3.0（公開）（待查證：前後敘述不一致）；ddcutil 文件 https://www.ddcutil.com/commands/
    VCP 0x10: Brightness、0x62: RGB Gain、0x60: RGB Offset（待查證）
    已查證：ddcutil setvcp/getvcp 指令格式、I2C 位址 0x37 (DDC/CI)、0x50 (EDID)
    示意：I2C 匯流排操作、重試邏輯
    """
    def __init__(self, i2c_bus: int = 3, addr: int = 0x37):
        self.i2c_bus = i2c_bus
        self.addr = addr
        self._bus = None  # 示意 I2C bus handle，非實際晶片規格

    async def set_vcp(self, vcp_code: int, values: list[int]) -> bool:
        """寫入 VCP，支援重試與 bus 衝突處理
        已查證：MCCS V3.0 §7.2 VCP 回覆碼、ddcutil --bus --addr --setvcp
        示意：I2C 寫入序列、ACK 檢查、重試 3 次、指數退避
        """
        for attempt in range(3):
            try:
                # 示意 I2C 寫入：[addr, vcp_code, high_byte, low_byte, checksum]
                # await self._bus.write_i2c_block_data(self.addr, vcp_code, data)
                await asyncio.sleep(0.02)
                return True
            except OSError as e:
                if attempt == 2:
                    raise
                await asyncio.sleep(0.1 * (2 ** attempt))  # 指數退避
        return False

    async def get_vcp(self, vcp_code: int) -> tuple[int, int]:
        """讀取 VCP 當前值與最大值
        已查證：ddcutil getvcp 10 輸出格式：VCP 10 (Brightness): current = 50, max = 100
        示意：I2C 讀取序列
        """
        await asyncio.sleep(0.02)
        return (50, 100)  # 示意數值
```

> **待查證**：CA-410 SCPI 指令集完整表（需 NDA）、Chroma 2238 SCPI 指令集（官網公開 PDF）、VESA MCCS V3.0 VCP 0x62/0x10 定義（會員限定）、ISA-95 Part 5/6/8 具體交易/訊息模型（需購買標準）。

---

## 真實血淚案例

> **情境模擬（依公開規格推演），非真實客戶或產品事件。**

某系統廠 DVT 專案，8 站白平衡校正站並行。原架構：單一 PostgreSQL 表 `calibration_log` 存最終結果，Python `requests.post` 同步呼叫 MES API。三大痛點爆發：

1. **寫入阻塞**：高峰期 40+ eps，資料庫 `INSERT` 鎖住 `calibration_log_pkey` 索引，Python `asyncio` 協程在 `await db.execute()` 卡住，takt time 45s → 70s，UPH 掉 35%。DVT 階段產線經理每天開會罵。
2. **查詢效能**：品管要即時 Cpk 趨勢圖，同一張表跑 `GROUP BY station_id, date` 聚合，掃描全表、JOIN `dut_info`，查詢 10+ 秒、甚至死結。品管組改用離線匯出，失去即時監控。
3. **追溯缺口**：客訴某批面板白點偏藍，MES 只存 `final_gain=[256,248,260], delta_e=0.8`。中間的 CA-410 斷線重試 3 次、Chroma pattern 切換失敗 2 次、DDC/CI bus 衝突重試 5 次全沒存。8D 分析卡在 D4：無法證明是儀器漂移、還是 DDC/CI 寫入未生效、還是面板本身不良。

**根因對應表**：

| 痛點 | 根因 | 公開規格/架構原則對應 |
|------|------|------------------------|
| 寫入阻塞 | 單表同時承擔高頻 Append 與索引維護；同步 HTTP 呼叫 MES 造成背壓 | Event Sourcing：事件日誌為純 Append-only，無索引鎖爭用（Martin Fowler, *Event Sourcing*, 2005） |
| 查詢效能 | 正規化關聯表 JOIN、聚合掃描全表；讀寫模型耦合 | CQRS：命令模型優化寫入路徑，查詢模型預計算物化視圖（Martin Fowler, *CQRS*, 2011） |
| 追溯缺口 | 僅存最終狀態，缺少因果鏈；跨儀器/服務無共同 trace-id | Distributed Tracing：W3C TraceContext 標準，span 串聯跨程序呼叫（OpenTelemetry, *Observability Primer*, 2024） |
| MES 整合脆弱 | 同步 RPC、無冪等鍵、重試風暴 | ISA-95 Part 5/6/8：Level 3↔4 交易與訊息服務模型，支援非同步、冪等、事件驅動（ISA, *ISA-95 Standard*, 2025） |

**關鍵架構衝突**：校正站屬 ISA-95 Level 3（製造作業管理），MES 為 Level 3 核心，ERP 為 Level 4。現行同步 HTTP 打破層級解耦，導致 Level 3 站端直接依賴 Level 3 核心可用性。事件溯源 + CQRS 讓站端只寫事件日誌（本地或 Kafka），MES 以消費者身分非同步投影，符合 ISA-95「資訊交換設定檔」與「訊息服務模型」精神。

**修正結果**：
- 寫入路徑：事件存儲 Append-only，單站 200+ eps，無鎖爭用
- 查詢路徑：物化視圖預計算，Cpk/趨勢/儀器健康度 < 100ms
- 追溯：任一序號 5 秒內重建完整事件鏈（含儀器原始回應、重試計數、耗時）
- MES：非同步 consumer，冪等鍵 `trace_id + dut_serial`，重試不重複

---

## 新人避坑指南

1. **別把事件存儲當資料庫用**：事件存儲只負責 Append + 依 trace_id/dut_serial 讀取。複雜查詢全丟給物化視圖。想在事件存儲做 JOIN，架構就錯了。
2. **ContextVar 是 asyncio 的好朋友，但要小心**：`ContextVar` 在 `await` 點自動傳遞，但 `asyncio.create_task()` 預設**不**繼承父 task 的 context（Python 3.11+ 有 `contextvars.copy_context()`）（待查證）。跨 task 傳遞 trace_id 要用 `contextvars.Context.run()` 或手動 `set`/`reset`。
3. **冪等鍵要在事件層面設計**：MES consumer 用 `trace_id + dut_serial` 去重，但事件存儲本身 `event_id` 是 UUID，天然不重複。投影端 `INSERT OR REPLACE` 或 `ON CONFLICT DO UPDATE` 保證冪等。
4. **物化視圖投影要能重放**：刪除 projection DB、從事件流頭重放，結果必須位元組相同。投影邏輯不得依賴「當前時間」或「隨機數」。
5. **W3C TraceContext 要端到端**：Chroma/CA-410/DDC-CI 驅動若走 HTTP/gRPC，headers 必須注入 `traceparent`。若是串口/TCP 原始協定，在 payload 內帶 `trace_id`/`span_id` 也行，但要統一格式。
6. **ISA-95 不只是標準，是架構邊界**：Level 3 站端不應同步呼叫 Level 3 核心（MES）。事件匯流排（Kafka）是訊息傳遞骨幹，符合 Part 6 Messaging Service Model。

---

## 思考題

**問題**：事件溯源 + CQRS 引入了「最終一致性」。校正站完成校正、發出 `CalibrationCompleted` 事件，到 MES consumer 寫入 MES、查詢端物化視圖更新 `dut_calibration_record.status = 'PASS'`，中間有延遲（毫秒到秒級）。若操作員在校正站螢幕上查詢剛完成的 DUT 狀態，可能看到舊狀態 `IN_PROGRESS`。如何在不犧牲寫入吞吐的前提下，讓操作員看到「剛完成」的正確狀態？

> **提示**：考慮「讀取自己的寫入」模式、本地快取、或命令端同步回寫關鍵狀態到 Redis。答案不唯一，取決於業務容忍度。

---

## 常見問題

### Q1：為什麼不用資料庫觸發器或 CDC（Change Data Capture）同步到查詢端？
A：觸發器在寫入交易內執行，會拖慢寫入路徑，違背 CQRS「命令端零查詢、零副作用」原則。CDC（如 Debezium）可行，但增加運維複雜度，且仍需處理 schema 變更、DDL 同步。事件溯源把「狀態變更」顯式建模為領域事件，語意更清晰、業務可追溯。

### Q2：事件存儲用 SQLite 夠嗎？生產環境怎麼選？
A：SQLite 只適合單機、低併發、POC。生產環境三選一：
- **Kafka**：高吞吐、持久化 log、原生支援 consumer group、replay、exactly-once。缺點：需維護叢集、查詢需另接引擎（ksqlDB/Flink）。
- **EventStoreDB**：專為事件溯源設計、原生訂閱、投影、ACID。缺點：社群較小、商業授權。
- **TimescaleDB**：PostgreSQL 擴充、自動分區、SQL 查詢、支援連續聚合。缺點：寫入吞吐略低於 Kafka。
建議：先用 Kafka 做事件匯流排，下游接 TimescaleDB 做查詢端存儲，投影器用 Flink 或自建 consumer。

### Q3：怎麼處理事件 schema 演進？
A：事件不可變，但 payload 結構會變。策略：
- **版本化事件型別**：`CalibrationCompleted_v1`、`CalibrationCompleted_v2`，投影端同時處理多版本。
- **向後相容**：新欄位預設值、舊欄位保留。投影端用 `payload.get("new_field", default)`。
- **Schema Registry**：Confluent Schema Registry (Avro/Protobuf) 強制向後相容檢查。

### Q4：分散式追蹤會不會拖慢儀器控制迴路？
A：OpenTelemetry `BatchSpanProcessor` 非同步批次匯出，不阻塞關鍵路徑。`start_span`/`end_span` 只是記憶體操作（微秒級）。關鍵路徑（DDC/CI I2C 寫入、CA-410 量測）不應在 span 內做重活。若極度敏感，可用 `trace.Span.set_attribute` 只記關鍵屬性，不記完整事件。

### Q5：怎麼驗證「5 秒內重建完整事件鏈」？
A：壓測腳本：寫入 10 萬筆事件（模擬 8 站 × 24h），隨機抽 1000 個 `trace_id`，計測 `get_events_for_trace` P99 延遲。索引 `idx_trace` 覆蓋查詢，SQLite 單機約 50–200ms；Kafka + 索引引擎更快。

---

## 參考資料

[^1]: Martin Fowler, "Event Sourcing" (2005), https://martinfowler.com/eaaDev/EventSourcing.html
[^2]: Martin Fowler, "CQRS" (2011-07-14), https://martinfowler.com/bliki/CQRS.html
[^3]: OpenTelemetry, "Observability Primer" (2024), https://opentelemetry.io/docs/concepts/observability-primer/
[^4]: ISA, "ISA-95 Standard: Enterprise-Control System Integration" (2025), https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard
[^5]: Python Software Foundation, "asyncio — Asynchronous I/O" (Python 3.15.2, 2026-11-24), https://docs.python.org/3/library/asyncio.html
[^6]: ddcutil, "Command Reference", https://www.ddcutil.com/commands/
[^7]: VESA, "Monitor Control Command Set (MCCS) Standard Version 3.0" (會員限定)（待查證：前後敘述不一致）
[^8]: Konica Minolta, "CA-410 Communication Protocol / CA-SDK2" (需 NDA), 公開參考 ArgyllCMS `spotread` 原始碼
[^9]: Chroma ATE, "2238 Programming Manual", https://www.chromaate.com/
[^10]: W3C, "Trace Context", https://www.w3.org/TR/trace-context/
