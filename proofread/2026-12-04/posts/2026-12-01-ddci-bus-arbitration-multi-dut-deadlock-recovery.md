---
title: "多 DUT 並行 DDC/CI 的匯流排仲裁：死鎖偵測與恢復策略"
date: 2026-12-01
tags: [DDC/CI, automation, deadlock, arbitration, I2C]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "Python 自動化測試與工廠校正"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: practitioner
sources_checked: 2026-12-01
---

## 前置知識

在自動化測試與工廠校正站中，測試主機經常需要透過 DDC/CI（Display Data Channel Command Interface）協定與多台顯示器（Device Under Test, DUT）進行通訊。DDC/CI 基於 I2C 匯流排運作，其標準位址為 7-bit `0x37` [^1]。當多個測試執行緒（Pytest Workers）或多台測試站同時存取共用的 I2C 通道、色度計（如 CA-410）與訊號產生器（如 Chroma 2238）時，若缺乏妥善的資源仲裁與死鎖（Deadlock）防護機制，極易發生「白天跑正常、半夜全卡死」的詭異現象。

本篇將深入探討多 DUT 並行測試中的匯流排死鎖成因、軟體層的固定順序租約管理器設計，以及顯示器韌體端應負擔的有界時脈延伸（Clock Stretching）與明確 NACK 機制。

```mermaid
%% 圖：多 DUT 並行測試資源爭用架構
graph TD
    W1[Pytest Worker 1] -->|搶佔資源| R1[Chroma 2238 Pattern]
    W2[Pytest Worker 2] -->|搶佔資源| R2[CA-410 Probe]
    W3[Pytest Worker 3] -->|搶佔資源| R3[DDC/CI Bus /dev/i2c-N]
    R1 -.->|Hold-and-Wait 環| L[匯流排與儀器死鎖]
    R2 -.->|Hold-and-Wait 環| L
    R3 -.->|Hold-and-Wait 環| L
```

---

## 技術核心

DDC/CI 匯流排仲裁（Bus Arbitration）是指在多個測試任務共用同一根 I2C 匯流排與 MUX 通道時，由仲裁層序列化 MUX 切換與 DDC/CI 交易，防止多任務交織導致 Scaler MCU 收到殘缺封包、回覆 NACK 或陷入軟體死鎖。下圖為多 DUT 並行測試中，測控主機透過仲裁層發起 DDC/CI 交易並取得 Scaler 回應的流程。

```mermaid
%% 圖：DDC/CI 匯流排仲裁與 MUX 切換流程
sequenceDiagram
    participant T as 測試任務 (asyncio.Task)
    participant A as DDCIBusArbiter (全域 Lock)
    participant M as PCA9548A MUX
    participant D as DUT Scaler (0x37)
    T->>A: acquire_channel(channel)
    A->>A: 等待 asyncio.Lock
    A->>M: 切換通道（如需）
    M-->>A: 切換完成
    A->>D: DDC/CI combined transaction (寫 offset + 讀值)
    D-->>A: VCP 值 / NACK
    A-->>T: 回傳結果，釋放 Lock
    Note over A,D: 失敗時指數退避重試；等待超閾值觸發死鎖偵測
```

---

### 1. 使用者層的 Hold-and-Wait：死鎖的本體

在一座自動化測試站中，每條 Worker 迴圈通常需要同時持有三類資源：

| 資源類別 | 實例 | 持有時間 |
|---|---|---|
| 訊號源通道 | Chroma 2238 Pattern 輸出 | 秒級 |
| 量測通道 | CA-410 探頭切換與量測 | 秒級 |
| DDC/CI 匯流排通道 | 該 DUT 的 `/dev/i2c-N` | 待查證（依實際 DDC/CI 交易長度與 MUX 切換穩定時間標定） |

當多個 Worker 以不同順序交叉搶佔這些資源時，便會形成經典的 Hold-and-Wait 迴圈。作業系統的 `flock` 僅能保證單一檔案的互斥，無法協調跨資源的邏輯順序。解法是在應用程式層強制規定**全域固定資源獲取順序（Global Resource Rank Ordering）**：所有執行緒必須嚴格按照 `Pattern (Rank 10) → Probe (Rank 20) → Bus (Rank 30)` 的順序取得資源，較晚的資源請求若違反順序直接拋出例外，從架構層面消除死鎖迴圈。

### 2. Transaction 中途重置與 SDA 低電位卡死

在硬體層面，當 MCU 在驅動 ACK 為低的 bit 期間遭遇 brownout 或 watchdog reset，重啟後 GPIO 預設被設為輸出低電位，導致 SDA 釘死在低電位（Bus Busy）。若測試主機在 Transaction 中途因逾時將行程砍掉且未發送 STOP 訊號，下一筆指令就會遇到 `-EBUSY`。

`ddcutil` 在遇到通訊失敗時會自動重試，每次重試之間插入等待時間（Sleep），疊加起來會使單筆呼叫等待時間顯著增加（待查證：需依 `--maxtries` 與 `--sleep-multiplier` 計算實際預算）。若外層測試框架的 Timeout 小於此預算，行程就會在重試途中被砍，留下半成品狀態。

### 3. DDC/CI 時序預算與 ddcutil 效能參數

根據 ddcutil 官方文件，DDC/CI 規格要求主機在送出指令與讀回回應之間等待 40–200 ms（依操作而定） [^2]。 `--sleep-multiplier` 會直接乘上此初始等待時間。

| 項目 | 數值 | 來源／說明 |
|---|---|---|
| 規格等待下限 | 40 ms | ddcutil 文件引 DDC/CI 規格 [^2] |
| 規格等待上限 | 200 ms | 同上 [^2] |
| 預設 write-read 最大嘗試次數 | 10 次 | `--maxtries` 預設值（write-only 4、write-read 10） [^2] |
| 最壞等待粗估 | 10 × 200 ms = 2 s | 僅計算 sleep 預算，不含傳輸與處理時間 [^2] |

在多 DUT 環境下，若開啟 `--enable-dynamic-sleep`（動態睡眠），統計資料會存放在 `$HOME/.cache/ddcutil/stats` [^2]。多個 DUT 站若共用 `$HOME`，慢速 DUT 的統計資料會將快速 DUT 的參數整體拉高。因此，應明確關閉動態睡眠或獨立設定 `$HOME`，並根據最壞等待總時間配置外層 Timeout。

### 4. 顯示器韌體端的責任：有界 Clock Stretching 與明確 NACK

顯示器在寫入 NVRAM、執行 Panel 電源序列或解壓縮 OSD 資源時，常會透過 Clock Stretching 爭取時間。若無硬體上限，主機的 Timeout 會將其視為「顯示器卡死」。韌體端應當遵循以下原則：

- **忙碌時明確 NACK**：當 NVRAM 正在寫入或面板電源序列進行中時，位址匹配中斷直接回傳 `false`（NACK），讓主機取得明確失敗並執行重試。
- **Clock Stretching 設有界上限**：例如設定 45 ms 逾時（示意值，實際需依 PCA9548A 切換時間與 Scaler 韌體回應時間標定），超過則主動釋放匯流排並記錄事件 log。
- **Set VCP 執行有預算**：耗時的 NVRAM 持久化應延後至 Idle Task 執行，避免回覆封包被 Flash 寫入阻塞。

### 5. 軟體層仲裁器：DDCIBusArbiter 與 asyncio.Lock 序列化

筆記中的解決方案採「三層仲裁」架構：應用層（每個 DUT 一個 asyncio.Task）、仲裁層（DDCIBusArbiter 單例，持有全域 `asyncio.Lock`）、驅動層（封裝 `I2C_RDWR` ioctl，確保 combined transaction 原子性）。核心思路是以 root I2C 適配器為鎖粒度（PCA9548A 屬 parent-locked mux，存取下游裝置時會鎖定父適配器整個 select-transfer-deselect 週期），將 MUX 通道切換與 DDC/CI 交易合併為單一原子操作，並內建重試、指數退避與死鎖偵測。

關鍵程式片段（示意，非公開晶片規格的位址/Macro 已註解）：

```python
class DDCIBusArbiter:
    """DDC/CI 匯流排仲裁器（Singleton per root I2C adapter）。"""

    def __init__(self, i2c_bus_path: str):
        self.i2c_bus_path = i2c_bus_path
        self._lock = asyncio.Lock()                    # 全域 MUX 鎖
        self._current_channel: Optional[int] = None    # 目前選中的 MUX 通道
        self._channel_lock = asyncio.Lock()            # 保護 _current_channel
        self._waiters: Dict[asyncio.Task, float] = {}  # task -> 等待起始時間

    @asynccontextmanager
    async def acquire_channel(self, ctx: DUTContext):
        """取得指定 MUX 通道的獨佔存取權。退出 context 時釋放全域鎖。"""
        task = asyncio.current_task()
        wait_start = time.monotonic()
        self._waiters[task] = wait_start
        try:
            async with self._lock:
                self._waiters.pop(task, None)
                await self._ensure_channel_selected(ctx.mux_channel)
                proxy = _BusProxy(self, ctx, self.i2c_bus_path)
                yield proxy
        finally:
            self._waiters.pop(task, None)

    async def _ensure_channel_selected(self, target_channel: int):
        """確保 MUX 已切換到目標通道；已在正確通道則跳過。"""
        async with self._channel_lock:
            if self._current_channel == target_channel:
                return
            mux_ctrl_byte = 1 << target_channel
            await self._i2c_write_raw(PCA9548A_I2C_ADDR, PCA9548A_CTRL_REG, mux_ctrl_byte)
            await asyncio.sleep(MUX_SWITCH_SETTLE_MS / 1000.0)
            self._current_channel = target_channel
```

- `PCA9548A_I2C_ADDR = 0x70`、`PCA9548A_CTRL_REG = 0x00` 為示意地址，實際請查閱 TI PCA9548A Datasheet（待查證）。
- `DDC_CI_SLAVE_ADDR = 0x37` 為 VESA DDC/CI 標準定義（已查證：ddcutil ddc_vs_i2c.html）。
- 錯誤碼 `EBUSY` (16)、`EREMOTEIO` (121)、`ETIMEDOUT` (110) 為 Linux kernel errno.h 定義（已查證：kernel fault-codes.html）。

死鎖偵測由背景任務 `_deadlock_monitor_loop` 週期性檢查：若任務等待鎖超過閾值（預設 5 秒），記錄 `deadlock_detections` 統計並可觸發告警，避免事件迴圈卡住。

---

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某日清晨，自動化測試產線回報夜間 regression 測試有 3 台 DUT 在中途卡死，Log 最後一行停留在 `ddcutil --bus 7 setvcp 10 50`。值班工程師重啟指令後即恢復正常。經追查發現，是由於多條 Pytest Worker 未強制執行資源順序，加上某台 DUT 在寫入 NVRAM 期間遭逢微弱電壓波動導致 Slave 暫存器卡死在 SDA 低電位，進而拖垮整條共用 I2C 匯流排。透過導入固定 Rank 租約管理器與韌體端的 Clock Stretching 有界限設計後，該異常完全根除。

---

## 新人避坑指南

1. **資源取得順序**：永遠遵守 `Pattern → Probe → Bus` 的全域 Rank 順序，禁止任意交錯搶佔。
2. **切勿共用快取**：多 DUT 測試站切勿共用 `$HOME/.cache/ddcutil/stats`，避免互相污染動態睡眠參數。
3. **正確使用 `--maxtries`**：其語法為逗號分隔的三個數值（write-only, write-read, multi-part），代表嘗試次數而非重試次數 [^2]。
4. **韌體防禦設計**：韌體端絕不可允許無限期的 Clock Stretching，忙碌時應主動 NACK 或超時釋放。

---

## 思考題

1. 當 `--sleep-multiplier` 與 `--disable-dynamic-sleep` 同時使用時，`ddcutil` 會如何處理既有的統計資料？
2. 為什麼在多行程競爭的測試環境中，使用作業系統核心的 `flock` 比單純檢查 lock 檔案是否存在更為安全？

---

## 常見問題

### Q1：為什麼 ddcutil 的 `--force-slave-address` 不應用於產線自動恢復流程？
A：`--force-slave-address` 會繞過 driver 的佔用檢查直接強佔 bus，可能中斷其他正在進行的 transaction，製造更難排查的間歇性錯誤。正確的恢復流程為：停止發送指令 → 整機 Relay Power Cycle → 驗證通訊恢復 → 重新掃描 Bus 編號。

### Q2：顯示器韌體在什麼情況下應該回傳 NACK 而非進行 Clock Stretching？
A：當 NVRAM/Flash 正在寫入、面板電源序列正在切換、或內部正進行資源解壓縮時，應立即回傳 NACK，讓主機端能夠依照策略進行明確重試，而非無限期延長 SCL 拉低時間。

---

## 參考資料

1. ddcutil Documentation: i2c-dev Driver Options. https://www.ddcutil.com/i2c_dev_options/ [已核對：`EBUSY` 狀態與 `--force-slave-address` 行為]
2. ddcutil Documentation: Performance and Tuning Options. https://www.ddcutil.com/performance_options/ [已核對：DDC/CI 40–200 ms 等待、`--sleep-multiplier` 與 `--disable-dynamic-sleep`、`--maxtries` 參數定義]
3. Linux Kernel Documentation: Implementing I2C device drivers in userspace. https://docs.kernel.org/i2c/dev-interface.html [已核對：`/dev/i2c-N` 字元裝置與 `I2C_SLAVE` ioctl 介面]
4. Linux Kernel Documentation: I2C Muxes and Complex Topologies. https://www.kernel.org/doc/html/latest/i2c/i2c-topology.html [已核對：parent-locked mux 行為與 select-transfer-deselect 鎖定模型]
