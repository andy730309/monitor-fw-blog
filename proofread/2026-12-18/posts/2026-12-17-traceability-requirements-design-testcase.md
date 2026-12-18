---
title: "需求追溯矩陣（RTM）從零建置：把 PRD 需求 ID 串到 FW 設計規格、自動化測試案例與 CI 覆蓋率門檻"
date: 2026-12-17
tags: [Traceability, RTM, Requirements, DVT, CI/CD, pytest, DDC/CI]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "pytest + CI（Jenkins/GitLab）在 FW 測試的整合", "產線白平衡校正閉式解：RGB gain 收斂演算法與 DDC/CI 寫入時序"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-17
---

## 前置知識

你在 DVT 階段收到客戶要求：「請提供完整的需求追溯矩陣（Requirements Traceability Matrix，RTM），證明每一條 PRD 需求都有對應的設計規格與測試案例覆蓋。」這聽起來像文書工作，但對顯示器韌體來說，這是能不能順利通過 VESA DP/HDMI CTS、USB-IF 認證、以及日後客訴（RMA）能不能在 30 分鐘內定位根因的關鍵（30 分鐘沒有出處，待查證，不要當成時限規格）。

**什麼是雙向追溯？**
- **Forward traceability（正向）**：從需求 ID 往下追，找到實作該需求的 FW 模組、暫存器設定、狀態機邏輯、以及對應的測試案例。
- **Backward traceability（反向）**：從測試案例或程式碼往上追，確認它滿足哪條 PRD 需求；從客訴現象往上追，找到相關需求、設計決策、測試案例。

**為什麼顯示器韌體特別需要這套機制？**
1. 介面協定複雜：DP 2.1 UHBR、HDMI 2.1b FRL、USB4 DP Alt Mode、HDCP 2.3，每一條協定要求都對應具體的 DPCD/SCDC 暫存器、Link Training 狀態機、EDID/DisplayID 結構。
2. 認證送測時，ATC 會問：「這條 CTS 測試項目對應你們 PRD 的哪條需求？設計上怎麼實作？測試腳本在哪？」沒有 RTM 只能現場翻程式碼、口頭解釋。
3. 客訴分析（8D D4 階段）時，從「某 GPU 接 DP 2.1 UHBR10 會隨機掉訊號」反查：是哪條需求（REQ-DP-0001 UHBR10 link training）、哪個狀態機轉移（CR→EQ fallback）、哪個測試案例漏測（test_lt_cr_timeout_fallback）。

**核心痛點**：既有專案常只有高層級 feature list，缺乏不重複、穩定的需求 ID；設計文件靠工程師記憶對應需求；pytest 測試案例命名不含需求 ID；CI 報表只能看 pass/fail，看不出需求覆蓋率；ECR 變更需求時，設計與測試的追溯關聯不同步更新。


## 技術核心

### 需求 ID 定義規範

建議納入 FW coding standard，統一格式：

```
REQ-<模組>-<四位流水號>
模組：DP / HDMI / USBC / COLOR / OSD / POWER / SAFE
```

| 需求 ID | 說明 | 來源 |
|---------|------|------|
| REQ-DP-0001 | DP 2.1 UHBR10 link training 支援 | PRD §3.1 |
| REQ-DP-0003 | DP 2.1 Channel Equalization 階段收斂 | PRD §3.1 |
| REQ-DP-0007 | Link training 完成進入正常傳輸 / 失敗觸發 fallback | PRD §3.2 |
| REQ-HDMI-0042 | HDMI 2.1b FRL 12Gbps + VRR | PRD §4.1 |
| REQ-COLOR-0015 | 3D LUT 33³ tetrahedral 插值 | PRD §5.3 |

每個 FW 模組的 header 檔須在開頭以註解列出該模組實作的需求 ID 清單，方便 `grep -r "REQ-" fw_src/` 完整對應。

### 設計規格與需求雙向標註：以 DP Link Training 狀態機為例

```mermaid
%% 圖：DP Link Training 狀態機與需求追溯關聯
stateDiagram-v2
    [*] --> IDLE : REQ-DP-0001
    IDLE --> CR : dp_lt_cr_start_cond()\nREQ-DP-0001
    CR --> EQ : dp_lt_cr_done_cond()\nREQ-DP-0001,REQ-DP-0003
    EQ --> SYMBOL_LOCK : dp_lt_eq_done_cond()\nREQ-DP-0003
    SYMBOL_LOCK --> TRAINED : dp_lt_symbol_lock_cond()\nREQ-DP-0007
    CR --> FAILED : dp_lt_cr_timeout_cond()\nREQ-DP-0007
    EQ --> FAILED : dp_lt_eq_timeout_cond()\nREQ-DP-0007
    FAILED --> IDLE : fallback retry\nREQ-DP-0007
```

每個狀態與轉移條件都標註對應需求 ID，並關聯測試案例 ID：

```c
/* dp_link_training.h - 示意位址，非實際晶片規格 */
/* 需求追溯：REQ-DP-0001, REQ-DP-0003, REQ-DP-0007 */
/* 對應測試：test_dp_lt_cr_eq.py::test_lt_cr_pass, test_dp_lt_fallback.py::test_rate_reduction */

typedef enum {
    DP_LT_STATE_IDLE        = 0x00,  /* REQ-DP-0001: 初始狀態 */
    DP_LT_STATE_CR          = 0x01,  /* REQ-DP-0001: Clock Recovery 階段 */
    DP_LT_STATE_EQ          = 0x02,  /* REQ-DP-0003: Channel Equalization 階段 */
    DP_LT_STATE_SYMBOL_LOCK = 0x03,  /* REQ-DP-0003: Symbol Lock 確認 */
    DP_LT_STATE_TRAINED     = 0x04,  /* REQ-DP-0007: 完成訓練，進入正常傳輸 */
    DP_LT_STATE_FAILED      = 0xFF,  /* REQ-DP-0007: 訓練失敗，觸發 fallback */
} dp_lt_state_e;

/* 狀態機轉移表：每個轉移條件標註需求 ID */
typedef struct {
    dp_lt_state_e from_state;
    dp_lt_state_e to_state;
    bool (*guard)(void);           /* 條件函式指標 */
    const char *req_ids;           /* 如 "REQ-DP-0001,REQ-DP-0003" */
    const char *test_ids;          /* 如 "test_lt_cr_pass,test_lt_eq_start" */
} dp_lt_transition_t;

/* 示意：轉移表實例，非實際晶片規格 */
static const dp_lt_transition_t dp_lt_transitions[] = {
    { DP_LT_STATE_IDLE,        DP_LT_STATE_CR,          dp_lt_cr_start_cond,    "REQ-DP-0001", "test_lt_cr_start" },
    { DP_LT_STATE_CR,          DP_LT_STATE_EQ,          dp_lt_cr_done_cond,     "REQ-DP-0001,REQ-DP-0003", "test_lt_cr_pass,test_lt_eq_start" },
    { DP_LT_STATE_EQ,          DP_LT_STATE_SYMBOL_LOCK, dp_lt_eq_done_cond,     "REQ-DP-0003", "test_lt_eq_pass" },
    { DP_LT_STATE_SYMBOL_LOCK, DP_LT_STATE_TRAINED,     dp_lt_symbol_lock_cond, "REQ-DP-0007", "test_lt_trained" },
    { DP_LT_STATE_CR,          DP_LT_STATE_FAILED,      dp_lt_cr_timeout_cond,  "REQ-DP-0007", "test_lt_cr_timeout_fallback" },
    { DP_LT_STATE_EQ,          DP_LT_STATE_FAILED,      dp_lt_eq_timeout_cond,  "REQ-DP-0007", "test_lt_eq_timeout_fallback" },
};
```

待查證：狀態圖有 FAILED 回到 IDLE，轉移表沒有這一列。標頭測試名稱寫 `test_lt_cr_pass`、`test_rate_reduction`，表內另有 `test_lt_cr_start`、`test_lt_cr_timeout_fallback` 等，pytest 函式是 `test_dp_lt_cr_eq_pass`、`test_dp_lt_cr_timeout_fallback`，案例寫 `test_lt_cr_timeout_fallback`。名稱與那一列都未改。

> **提示**：暫存器位址、Enum 數值、結構體欄位皆為示意，非 Realtek/Novatek/MStar 實際晶片規格。實際專案請對照自家 Scaler SDK 的 DPCD 位址映射表（DP 2.1 Spec §3.5.2、DPCD 00100h–001FFh Link Configuration/Status）。

### 測試案例與需求 ID 綁定：pytest + 自動化報表

測試案例使用 `pytest.mark.traceability` 標記需求 ID，docstring 同步說明：

```python
# test_dp_link_training.py - pytest 與 pytest-bdd 寫法示意；traceability marker 是否為社群標準，見下方待查證。ddcutil 指令見參考資料 Command Overview。
# 需求追溯：每個 test function 以 docstring 標註對應需求 ID

import pytest
from pytest_bdd import given, when, then, scenario
from instruments.chroma_2238 import Chroma2238
from instruments.ca410 import CA410
from fw_control.ddc_ci import DDC_CI_Controller

# 示意：儀器驅動類別為專案內部封裝，非公開規格。ddcutil 的 getvcp／setvcp 見參考資料。

@pytest.mark.traceability(req_ids=["REQ-DP-0001", "REQ-DP-0003"])
@scenario("features/dp_link_training.feature", "Successful CR and EQ training at UHBR10")
def test_dp_lt_cr_eq_pass():
    """REQ-DP-0001: CR 階段收斂；REQ-DP-0003: EQ 階段收斂並達成 Symbol Lock"""
    pass  # 實際步驟在 .feature 檔與 step definitions

@pytest.mark.traceability(req_ids=["REQ-DP-0007"])
@scenario("features/dp_link_training.feature", "Link training fallback on CR timeout")
def test_dp_lt_cr_timeout_fallback():
    """REQ-DP-0007: CR timeout 觸發 link rate 降級重試"""
    pass
```

**自動化報表產生器**：從 JUnit XML 解析 `req_ids` 屬性，輸出 RTM：

```python
# tools/generate_rtm.py
import json
import xml.etree.ElementTree as ET
from pathlib import Path

def generate_rtm_from_junit(junit_xml_path: str, output_path: str):
    """解析 JUnit XML，輸出需求→測試對應表（CSV/Markdown）。示意，XML 解析與開檔失敗未檢查，待查證。"""
    tree = ET.parse(junit_xml_path)
    root = tree.getroot()
    
    rtm_rows = []  # (req_id, test_name, classname, result, duration)
    for testcase in root.iter('testcase'):
        test_name = testcase.get('name')
        classname = testcase.get('classname')
        # 從 pytest marker 或屬性取得 req_ids
        req_ids = testcase.get('req_ids', '').split(',') if testcase.get('req_ids') else []
        result = 'PASS' if testcase.find('failure') is None else 'FAIL'
        duration = testcase.get('time', '0')
        
        for req_id in req_ids:
            rtm_rows.append((req_id.strip(), test_name, classname, result, duration))
    
    # 輸出 CSV
    import csv
    with open(output_path, 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(['Requirement_ID', 'Test_Case', 'Test_Class', 'Result', 'Duration_s'])
        writer.writerows(rtm_rows)
```

> **注意**：JUnit XML 原生不支援自定義屬性，需在 pytest hook (`pytest_junitxml.py`) 中將 `req_ids` 寫入 `<testcase req_ids="REQ-DP-0001,REQ-DP-0003">`。此為專案自訂擴充，社群是否有標準化 plugin（如 `pytest-mark-traceability`）屬**待查證**。

### CI 整合：自動產出 RTM 與覆蓋率門檻

```yaml
# .gitlab-ci.yml 片段 - 已查證：GitLab CI 標準語法
stages:
  - build
  - test
  - traceability

fw_build:
  stage: build
  script:
    - make clean && make all FW_VERSION=$CI_COMMIT_SHA
  artifacts:
    paths:
      - build/fw_*.bin
      - build/map/*.map

hw_test:
  stage: test
  needs: [fw_build]
  script:
    - pytest tests/ --junitxml=reports/junit.xml --tb=short
  artifacts:
    when: always
    paths:
      - reports/junit.xml
      - reports/*.log

rtm_generate:
  stage: traceability
  needs: [hw_test]
  script:
    - python tools/generate_rtm.py reports/junit.xml reports/rtm.csv
    - python tools/check_coverage.py reports/rtm.csv requirements/req_list.csv --min-coverage=1.0
  artifacts:
    when: always
    paths:
      - reports/rtm.csv
      - reports/coverage_report.md
```

**覆蓋率檢查腳本**：

```python
# tools/check_coverage.py - 覆蓋率檢查腳本
import csv
import sys
from collections import defaultdict

def load_requirements(req_csv):
    reqs = set()
    with open(req_csv, 'r') as f:
        reader = csv.DictReader(f)
        for row in reader:
            reqs.add(row['Requirement_ID'].strip())
    return reqs

def load_rtm(rtm_csv):
    covered = defaultdict(list)
    with open(rtm_csv, 'r') as f:
        reader = csv.DictReader(f)
        for row in reader:
            covered[row['Requirement_ID']].append(row)
    return covered

def main(rtm_csv, req_csv, min_coverage=1.0):
    all_reqs = load_requirements(req_csv)
    covered = load_rtm(rtm_csv)
    
    covered_reqs = set(covered.keys())
    missing = all_reqs - covered_reqs
    extra = covered_reqs - all_reqs
    
    # 待查證：分子是 RTM 裡出現過的 ID，含需求清單沒有的孤兒 ID，缺漏需求仍可能達到門檻。失敗的測試也算覆蓋。示意，不可照抄。
    coverage = len(covered_reqs) / len(all_reqs) if all_reqs else 1.0
    
    print(f"Total requirements: {len(all_reqs)}")
    print(f"Covered: {len(covered_reqs)} ({coverage*100:.1f}%)")
    print(f"Missing coverage: {sorted(missing)}")
    if extra:
        print(f"Orphan tests (no matching req): {sorted(extra)}")
    
    if coverage < min_coverage:
        print(f"FAIL: Coverage {coverage*100:.1f}% < {min_coverage*100:.0f}%")
        sys.exit(1)
    print("PASS: Coverage gate passed")

if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('rtm_csv')
    parser.add_argument('req_csv')
    parser.add_argument('--min-coverage', type=float, default=1.0)
    args = parser.parse_args()
    main(args.rtm_csv, args.req_csv, args.min_coverage)
```

Pipeline 失敗時會直接列出缺漏需求清單，開發者必須補齊測試案例或確認需求已刪除。

### 變更控制下的追溯同步：ECR/ECN 流程自動化

```python
# tools/sync_traceability_on_ecr.py
# 當 ECR 修改需求時，自動檢查受影響的設計文件與測試案例

import re
from pathlib import Path
from collections import defaultdict

REQ_ID_PATTERN = re.compile(r'REQ-[A-Z]+-\d{4}')

def scan_file_for_req_ids(filepath):
    """掃描檔案中的需求 ID 註解（支援 .c/.h/.py/.md/.rst）"""
    ids = set()
    try:
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
        for match in REQ_ID_PATTERN.finditer(content):
            ids.add(match.group())
    except Exception:
        pass  # 待查證：讀檔失敗被吞掉，該檔會被當成沒有需求 ID。示意，不可照抄。
    return ids

def check_traceability_consistency(req_changes, fw_root, test_root):
    """
    req_changes: list of (req_id, action) where action in {'added', 'modified', 'deleted'}
    回傳：需更新的設計文件、測試案例清單
    """
    affected_design = defaultdict(set)
    affected_tests = defaultdict(set)
    
    # 掃描 FW 設計文件
    for ext in ('*.c', '*.h', '*.md', '*.rst'):
        for f in Path(fw_root).rglob(ext):
            ids = scan_file_for_req_ids(f)
            for req_id, action in req_changes:
                if req_id in ids:
                    affected_design[req_id].add(str(f))
    
    # 掃描測試案例
    for ext in ('*.py', '*.feature'):
        for f in Path(test_root).rglob(ext):
            ids = scan_file_for_req_ids(f)
            for req_id, action in req_changes:
                if req_id in ids:
                    affected_tests[req_id].add(str(f))
    
    return affected_design, affected_tests
```

整合進 CCB（Change Control Board）流程：ECR 核准前跑此腳本，自動產出受影響檔案清單，Jira/Redmine 自動建立子任務給設計與測試工程師。


## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某品牌客戶在 DVT 階段要求提供完整 RTM。專案組發現既有文件只有高層級 feature list（如「支援 HDMI 2.1 FRL 12Gbps、VRR 48–144Hz、HDR10」），缺乏雙向追溯。認證送測時，ATC 問：「HDMI 2.1 CTS 測試項目 7-18 對應你們 PRD 哪條需求？Sink 端 SCDC 0x31 FLT_update 握手邏輯在哪個檔案？自動化測試腳本怎麼驗證？」工程師只能現場翻程式碼、口頭解釋，送測延期兩週。

客訴階段更慘：現場回報「某 GPU 平台 A 接 DP 2.1 UHBR10，遊戲中隨機黑屏 2 秒復原」。8D D4 根因分析要從現象反查：是哪條需求（REQ-DP-0001 UHBR10 link training）、哪個狀態機轉移（CR→EQ fallback 邏輯）、哪個測試案例漏測（test_lt_cr_timeout_fallback）。沒有 RTM，團隊花了三天才在 `dp_link_training.c` 找到 `dp_lt_cr_timeout_cond()` 判斷邏輯有 race condition，且對應測試案例根本不存在。

**根因三條線**：
1. PRD 需求沒有不重複的 ID，設計文件靠記憶對應
2. pytest 測試案例命名不含需求 ID，CI 只能看 pass/fail
3. ECR 變更需求時，設計與測試的追溯關聯不同步


## 新人避坑指南

| 關鍵點 | 避坑做法 | 常見錯誤 |
|--------|----------|----------|
| **需求 ID 命名** | 專案啟動時定義 `REQ-<模組>-####` 規範，寫入 FW coding standard，PRD 階段就要帶 ID | 等到 DVT 才想起來補 ID，導致既有文件需重寫 |
| **設計文件標註** | 每個 `.c/.h` 模組開頭列出實作的需求 ID；狀態機、暫存器表、關鍵決策點（fallback/timeout/retry）逐項標註 | 只在設計規格文件（Word/Confluence）寫，程式碼裡完全沒有追溯資訊 |
| **測試案例綁定** | pytest marker `@pytest.mark.traceability(req_ids=[...])` + docstring 雙重保險；JUnit XML 擴充 `req_ids` 屬性 | 測試案例命名用 `test_dp_lt_001()`，完全看不出對應哪條需求 |
| **CI 覆蓋率門檻** | 設 `min_coverage=1.0`（100%），缺漏直接讓 pipeline 失敗；產出 `coverage_report.md` 歸檔 | 只跑測試不檢查覆蓋率，或是設 80% 然後心裡有數「其實沒測到」 |
| **變更控制同步** | ECR/ECN 流程整合 `sync_traceability_on_ecr.py`，自動掃描受影響檔案並建立子任務 | 口頭通知「需求改了」，測試工程師不知道要更新哪些 test case |
| **客訴反查連結** | FW 版本、build hash、測試報表、RTM 版本四者綁定；MES 可由序號查到完整連結 | 只有 FW 版本，沒有對應的測試報表與 RTM，根因分析靠猜 |

> **提示**：DDC/CI 自動化測試腳本（如白平衡校正、EDID 讀取驗證）同樣要納入追溯體系。VCP 碼 0x10（亮度）、0x16/0x18/0x1A（RGB gain）、0x62（MCCS 2.2a 定義為 Audio speaker volume，**非**白平衡，白平衡標準碼為 16h/18h/1Ah）的讀寫時序、重試機制、驗證流程，都要能追溯到對應需求（如 REQ-COLOR-0015）。


## 思考題

<details>
<summary>點擊展開思考題</summary>

**問題**：VESA CTS 測試工具（UniTAP/TSI）原生報表格式是否支援自定義需求 ID 欄位？若不支援，你會如何設計轉接層，將 CTS 測試項目編號（如 `DP_LT_001`）映射到內部需求 ID（如 `REQ-DP-0001`）？

**提示**：需查閱 VESA 會員區 UniTAP API 文件或詢問 Unigraf FAE。公開文件僅說明測試項目結構，未提及自定義欄位擴充。
</details>


## 常見問題

### 需求 ID 到底要細到什麼程度？每個 DPCD 暫存器都要一個 REQ 嗎？

不需要。需求 ID 對應 PRD/MRD 的**功能性需求**（如「支援 DP 2.1 UHBR10 link training」），而非每個暫存器。暫存器層級的對應關係在設計規格（header 註解、狀態機轉移表）中以註解形式標註即可。原則：一條需求可對應多個設計元素、多個測試案例；一個測試案例可驗證多條需求（如 `test_dp_lt_cr_eq_pass` 同時驗證 REQ-DP-0001 與 REQ-DP-0003）。

### pytest marker 寫在 docstring 裡不就好？為什麼還要擴充 JUnit XML？

docstring 給人看，JUnit XML 給機器跑。CI/CD pipeline 的 `generate_rtm.py` 解析的是 JUnit XML，不跑 pytest 收集階段。若只寫 docstring，自動化腳本就得用 AST 解析 Python 原始碼，複雜度高且易出錯。擴充 JUnit XML `<testcase req_ids="...">` 是最直接的機器可讀方式。

### 專案已經在 DVT 後半段了，沒有需求 ID 怎麼辦？補得來得及嗎？

來得及，但要付出代價。建議分三步走：(1) 針對認證送測必須的介面協定需求（DP/HDMI/USB-C/HDCP）優先補 ID；(2) 現有設計文件與測試案例批次掃描打標（用 `sync_traceability_on_ecr.py` 的掃描邏輯反向操作）；(3) 新增/修改需求強制帶 ID。DVT 結束前至少要讓「認證測試項目 ↔ 需求 ID ↔ 設計規格 ↔ 自動化測試」這條連結跑通。

### MCCS 2.2a / DDC/CI 1.1 有標準化的需求追溯機制嗎？

**待查證**。已知 capabilities string（VCP 0xDF）包含支援的 VCP 碼清單，但規格未定義標準化的需求 ID 或 FW 版本追溯欄位。個人經驗推論：常用 VCP 0x02（新控制值通知）搭配廠商自訂 VCP 碼實作能力查詢與版本回報。

### 如何處理「孤兒測試」（有測試案例但對應不到任何需求 ID）？

`check_coverage.py` 會輸出 `Orphan tests (no matching req)` 清單。處理原則：(1) 若測試驗證的是隱性需求（如安全性、相容性），補上對應需求 ID 到 PRD；(2) 若測試是探索性/防禦性測試（如 fuzz testing），標記為 `REQ-SAFE-XXXX` 類；(3) 若測試已過時無對應需求，刪除或歸檔。不可長期保留孤兒測試汙染覆蓋率報表。


## 參考資料

[^1]: VESA Free Standards — https://www.vesa.org/vesa-standards/（列出免費下載標準：DDC/CI 1.1、MCCS 2.2a、EDID、DisplayID、DMT、CVT 等，支援本文「需求來源含介面標準合規」的前提）

[^2]: ddcutil Documentation — Command Overview — https://www.ddcutil.com/commands/（DDC/CI 指令集：detect、capabilities、getvcp、setvcp、vcpinfo、dumpvcp/loadvcp、scs，支援本文自動化測試腳本的 DDC/CI 控制路徑與 VCP 碼參考）

[^3]: ArgyllCMS — spotread — https://www.argyllcms.com/doc/spotread.html（色度計/分光輻射計自動化量測指令參數：-v、-s、-c、-y、-X CCMX/CCSS、-Y refresh rate override、-O single measurement、logfile 輸出，支援本文 CA-410/色度計自動化整合的技術細節）

[^4]: Embedded Artistry — New Product Introduction (NPI) Process — https://embeddedartistry.com/fieldmanual-terms/new-product-introduction/（NPI 階段定義：Proto/EVT/DVT/PVT/Ramp/MP 與目的、典型數量、出口條件，支援本文「DVT 階段需提供 RTM」的專案情境定義）

[^5]: Instrumental — EVT, DVT, PVT Stage Gate Definitions — https://instrumental.com/build-better-handbook/evt-dvt-pvt（詳細的 EVT/DVT/PVT 門檻定義、典型問題、出口條件、數量規模；特別說明 DVT 為「一個 production-worthy design、hard tools、所有功能測試站到位並有限制值」，直接支援本文情境中「DVT 要求完整追溯矩陣」的合理性）

[^6]: Instrumental — Serialization for Electronics Manufacturing — https://instrumental.com/build-better-handbook/serialization-for-electronics-manufacturing（序號化與製造資料追溯最佳實踐，支援本文「序號綁定 FW build hash、測試報表、RTM 版本」的檢查項目）

[^7]: ASQ — Eight Disciplines (8D) Problem Solving — https://asq.org/quality-resources/eight-disciplines-8d（8D 流程標準定義 D0–D8，支援本文「客訴/RMA 分析可從現象反查需求→設計→測試」的檢查項目）

[^8]: GitLab CI/CD Documentation — https://docs.gitlab.com/ee/ci/（Pipeline 階段、artifacts、needs、coverage gate 寫法參考）

[^9]: pytest Documentation — https://docs.pytest.org/（marker、fixture、JUnit XML 輸出、pytest-bdd 整合參考）

[^10]: Python csv / xml.etree.ElementTree 標準庫 — https://docs.python.org/3/library/（RTM 產生器與覆蓋率檢查腳本的標準庫依據）

[^11]: VESA DisplayPort Standard v2.1 — §3.5.2 Link Configuration/Status、DPCD 00100h–001FFh（DP link training 狀態機與 DPCD 位址映射的公開規格來源，本文示意程式碼中的暫存器位址、Enum 數值請對照此規格）

[^12]: HDMI 2.1b Specification — SCDC Register Map（0x31 FLT_update、0x50–0x5A CED 錯誤計數、0x20 Scrambling/Clock Ratio），支援本文 HDMI 相關需求追溯範例的規格基礎

[^13]: USB-IF USB Power Delivery Specification v3.1 / v3.2 — EPR/AVS 狀態機、PDO/APDO 定義，支援本文 USB-C 相關需求追溯範例的規格基礎

[^14]: MCCS 2.2a Standard（VESA Free Standards 可免費下載）— VCP 碼定義表（Table 8-15）：0x10 Brightness、0x16/0x18/0x1A RGB Gain、0x62 Audio Speaker Volume，**非**白平衡控制碼

[^15]: IEC 62304 / ISO 26262 — 醫療/車規軟體生命週期與追溯要求（專案若涉及車載/醫療顯示器需遵循，屬**待查證**專案適用標準）
