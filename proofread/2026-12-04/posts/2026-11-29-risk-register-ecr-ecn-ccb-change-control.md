---
title: "改了韌體沒開 ECR，量產就凍結：用 risk register 與 ECR／ECN／CCB 把變更管住"
date: 2026-11-29
tags: [ECR, ECN, CCB, risk register, change control, configuration management, NPI, firmware release]
level: advanced
prerequisites: ["Monitor NPI gate criteria（EVT/DVT/PVT/MP）範本", "FW release management、versioning 與 rollback", "供應商（panel/scaler/PD IC）管理與 errata 追蹤"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: principal
sources_checked: 2026-11-29
---

## 前置知識

把顯示器韌體專案想成飛機的維修棚。不是「哪裡怪就換哪裡」——每一次換零件都要有工單，寫清楚換什麼、為什麼換、換了之後哪些地方要跟著檢查，還要有人簽核，最後記下哪一架飛機、從哪個序號開始用新零件。少了這些，飛機也許能飛，但出事時你查不出是誰動了哪一顆螺絲。

這套工單系統在專案裡有幾個名字。組態管理（configuration management）是把硬體、軟體、韌體與相關文件當成受控物件（configuration item）維持完整性的持續流程，涵蓋新增、變更與移除資產[^nist800128]。變更控制（change control）是裡面的閘門：任何改動都要先被提出、分類、評估影響、核准，才能進到實作。風險登錄（risk register）則是把「可能出錯的事」記成可追蹤的物件，有負責人、有觸發條件、有緩解措施。

新人最常誤解的是，以為這些是「主管才要填的表」。不是。它是你在 PVT 前一天被問「這版韌體是誰核准的、改了哪些東西、有沒有驗證過」時，唯一能救你的東西。

## 技術核心

變更控制不是填表，是把「被改動的東西」與「可能出錯的事」都變成可追蹤的管理物件，並在釋出前用證據把兩者對起來。先看一條變更從提出到關閉怎麼走，再看整塊地圖。

圖 1．ECR 變更控制流程與異常路徑（示意，依公開流程資料整理）

```mermaid
%% 圖：ECR 變更控制流程與異常路徑
flowchart LR
    A[提出 ECR] --> B[分類分級]
    B --> C[影響評估]
    C --> D[CCB 審查]
    D -->|核准| E[產生 ECN]
    D -->|退回| X[REJECTED]
    E --> F[定義 effectivity]
    F --> G[實作與驗證]
    G -->|證據齊全| H[關閉]
    G -->|缺核准或證據| Y[RELEASE BLOCKED]
```

表 1．ECR 影響評估五大面向（示意，依公開流程資料整理）

| 評估面向 | 典型問題 | 可能受影響物件 |
|---|---|---|
| 韌體功能 | PD policy、EDID、OSD、電源狀態機是否改變 | 原始碼、設定表、release note |
| 認證／法規 | 是否影響 USB-IF、HDMI、VESA、EMC 或安規邊界 | 測試計畫、預測試紀錄、送測樣機版本 |
| 產線 | ISP 映像、校正參數、序號綁定、MES 欄位是否改變 | factory image、治具腳本、MES mapping |
| 供應鏈 | scaler／PD IC SDK、panel timing、替代料 | errata、BOM、第二來源評估 |
| 追溯 | 哪個需求、缺陷、客訴或 errata 觸發變更 | issue tracker、commit、test report |

### 從 ECR 到 ECN：一條變更的生命週期

ECR（Engineering Change Request，工程變更請求）是提出變更的請求紀錄，要描述問題、提議變更、受影響項目與初步影響。產業實務把流程拆為提交請求、分類、影響分析與風險評估、審查核准、驗證確認、實作、通知與關閉等階段；這是產業實務文章的分類，不是標準本文[^jama]。ECN（Engineering Change Notice，工程變更通知）是核准後的實作指令，要寫清楚生效條件、受影響文件與實作結果。CCB（Change Control Board，變更控制委員會）不是所有變更都要開大會，而是依分級決定核准層級。

> **注意**
> ECR／ECO／ECN 的名詞對應在各組織不完全一致，有的把 ECO 與 ECN 互換或合併。本篇用 ECR 當請求、ECN 當核准後通知的說法；你進公司第一件事是翻品質程序文件，不是照這篇的用語。

### 核准狀態機

核准狀態要有明確流轉，不能口頭說「應該過了」。圖 2 是最小狀態機，退回要能補件重提，核准後要綁 ECN 才算走完。

圖 2．ECR 核准狀態機（示意）

```mermaid
%% 圖：ECR 核准狀態機
stateDiagram-v2
    [*] --> draft
    draft --> review : 提交
    review --> approved : CCB 核准
    review --> rejected : CCB 退回
    approved --> [*] : 產生 ECN
    rejected --> draft : 補件重提
```

### Risk register 不是填表

風險登錄的目的不是把欄位填滿，而是讓「可能出錯的事」有負責人、有觸發條件、有緩解措施、有關閉證據。表 2 是最小欄位（示意尺度，不是標準要求）。

表 2．Risk register 最小欄位（示意）

| 欄位 | 目的 | 常見錯誤 |
|---|---|---|
| risk_id | 唯一識別，讓變更與風險能互指 | 用「USB-C 有問題」當識別，無法與 ECR 對上 |
| owner | 有人負責追蹤 | 寫「RD」這種部門名，沒有人真正認領 |
| probability／impact | 機率與衝擊，示意尺度 1–5 | 只填分數不寫依據，事後無法覆核 |
| trigger | 什麼事件讓風險升高 | 沒寫觸發條件，風險永遠「還沒發生」 |
| mitigation | 具體緩解動作 | 只寫「已處理」，沒有驗證證據 |
| status | open／mitigating／closed／accepted | 高風險長期維持 open 沒人處理 |
| linked_ecr | 與變更雙向綁定 | 風險與變更脫鉤，改了程式碼但風險沒更新 |

> **待查證**
> ISO 9001:2015／ISO 13485:2016 對變更控制的原文要求、EIA-649C 在顯示器 ODM 的實際採用程度，本篇只根據公開摘要與產業流程資料描述常見做法，未引用標準原文條款。要寫進正式品質程序前，請查組織合法取得的標準全文。

### CCB 核准邊界

CCB 最怕兩件事：分級規則不清，導致文件錯字與 PD 行為變更走同一條流程，團隊最後繞過流程；成員缺關鍵職能，只有 RD 核准，缺 QA、PM、產線、認證或供應商窗口觀點。組態管理要求組織定義 CCB 需求與團隊，並記錄 CI、優先序、請求人、變更描述與理由等資訊[^nist800128]。

表 3．變更分級與核准路徑（示意，需依組織程序調整）

| 分級 | 適用情境 | 核准路徑 |
|---|---|---|
| minor | 文件、註解、不影響行為 | 模組主管核准，留紀錄 |
| major | 功能、時序、認證、產線可能受影響 | CCB 審查，需 ECN 與驗證證據 |
| critical | 安規、合規、嚴重客訴風險 | CCB 加緊急路徑，需完整追溯與核准 |

### ECN 與 effectivity

核准了不代表可以出貨。還要定義 effectivity：從哪個韌體版號、哪個序號區間、哪個產線站別、哪一天開始生效，以及舊庫存、舊映像怎麼處置。追溯斷裂通常長這樣：commit 有合併但沒有 ECR／ECN 編號；release note 有寫修正但沒連到風險項目、測試報告或認證影響；產線映像已更新但 MES 沒記 effectivity，造成 rework 與新機混流。

### 釋出 gate：把最低治理條件變成可執行檢查

下面這段 Python 是「變更控制 gate」的示意工具，用來檢查 ECR 是否具備最低欄位、風險是否有 owner 與緩解措施、釋出前是否可追溯到核准紀錄。它不是韌體執行碼，也不是任何公司的正式 PLM／MES 實作；實際導入要接 Jira、PLM、Git、CI 與 MES API。欄位名稱與狀態機需依組織流程調整。

```python
#!/usr/bin/env python3
"""示意：ECR / Risk register / Release gate 檢查工具。
非正式產品程式碼；欄位名稱與狀態機需依組織流程調整。
"""

from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from typing import Iterable


class ChangeClass(str, Enum):
    MINOR = "minor"        # 文件/註解/不影響行為
    MAJOR = "major"        # 功能、時序、認證、產線可能受影響
    CRITICAL = "critical"  # 安規、合規、嚴重客訴風險


class ApprovalState(str, Enum):
    DRAFT = "draft"
    REVIEW = "review"
    APPROVED = "approved"
    REJECTED = "rejected"


@dataclass
class RiskItem:
    risk_id: str
    title: str
    owner: str
    probability: int  # 1-5，示意尺度
    impact: int       # 1-5，示意尺度
    mitigation: str
    trigger: str
    status: str       # open/mitigating/closed/accepted
    linked_ecr: str | None = None

    def score(self) -> int:
        return self.probability * self.impact


@dataclass
class ECR:
    ecr_id: str
    title: str
    requestor: str
    change_class: ChangeClass
    affected_items: list[str]
    reason: str
    impact_assessment: dict[str, str]
    approval_state: ApprovalState
    ccb_members: list[str] = field(default_factory=list)
    ecn_id: str | None = None
    verification_evidence: list[str] = field(default_factory=list)


REQUIRED_IMPACT_AREAS = [
    "firmware",
    "certification",
    "factory",
    "supply_chain",
    "traceability",
]


def validate_ecr(ecr: ECR) -> list[str]:
    errors: list[str] = []
    if not ecr.affected_items:
        errors.append(f"{ecr.ecr_id}: affected_items 不可為空")
    if not ecr.reason.strip():
        errors.append(f"{ecr.ecr_id}: reason 不可為空")

    for area in REQUIRED_IMPACT_AREAS:
        if area not in ecr.impact_assessment or not ecr.impact_assessment[area].strip():
            errors.append(f"{ecr.ecr_id}: 缺少 impact_assessment.{area}")

    if ecr.change_class in {ChangeClass.MAJOR, ChangeClass.CRITICAL}:
        if ecr.approval_state != ApprovalState.APPROVED:
            errors.append(f"{ecr.ecr_id}: MAJOR/CRITICAL 變更釋出前必須 APPROVED")
        if not ecr.ccb_members:
            errors.append(f"{ecr.ecr_id}: MAJOR/CRITICAL 變更必須有 CCB 成員紀錄")
        if not ecr.ecn_id:
            errors.append(f"{ecr.ecr_id}: MAJOR/CRITICAL 變更核准後應有 ECN")
        if not ecr.verification_evidence:
            errors.append(f"{ecr.ecr_id}: 缺少驗證證據（test report / regression / pre-test）")

    return errors


def validate_risks(risks: Iterable[RiskItem]) -> list[str]:
    errors: list[str] = []
    for risk in risks:
        if not risk.owner.strip():
            errors.append(f"{risk.risk_id}: owner 不可為空")
        if not risk.mitigation.strip():
            errors.append(f"{risk.risk_id}: mitigation 不可為空")
        if not risk.trigger.strip():
            errors.append(f"{risk.risk_id}: trigger 不可為空")
        if not (1 <= risk.probability <= 5 and 1 <= risk.impact <= 5):
            errors.append(f"{risk.risk_id}: probability/impact 應在 1-5")
        if risk.score() >= 12 and risk.status == "open":
            errors.append(f"{risk.risk_id}: 高風險（score>=12）不可長期維持 open")
    return errors


def release_gate(ecrs: list[ECR], risks: list[RiskItem]) -> None:
    errors: list[str] = []
    for ecr in ecrs:
        errors.extend(validate_ecr(ecr))
    errors.extend(validate_risks(risks))

    if errors:
        print("RELEASE BLOCKED")
        for err in errors:
            print(f" - {err}")
        raise SystemExit(1)

    print("RELEASE READY: ECR/risk checks passed")
```

這段程式碼的價值不在「自動取代 CCB」，而在把釋出前的最低治理條件變成可執行檢查：高風險不能沒有 owner，重大變更不能沒有核准、ECN 與驗證證據。門檻（1–5 尺度、score≥12）都是示意，要拿組織的風險評級表替換。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 顯示器專案進入 DVT 後期，客戶要求新增一個 USB-C PD 廣告能力，Scaler SDK 供應商同時釋出 errata 修正 patch。韌體團隊直接在開發分支合併 patch 並調整 PD policy table，沒有開 ECR、沒有做影響評估，也沒有更新 risk register。

兩週後，PVT 前的相容性回歸出現間歇性黑畫面。產線治具燒錄映像版本與 MES 紀錄不一致，認證實驗室回報測試樣機韌體版本無法追溯到核准的變更。專案被迫凍結釋出，重新盤點變更、補做風險評估與回歸測試。

可觀察到的現象有三個，看似無關，其實同一根源：

1. 相容性回歸間歇性黑畫面——PD policy 改了，但沒有人評估它對既有來源端相容性的影響，也沒有把「SDK patch 影響 USB-C 相容性」登錄成風險。
2. 產線映像與 MES 不一致——映像更新了，但 effectivity 沒定義、MES 沒記錄，rework 與新機混流，查不出哪一版從哪個序號開始。
3. 認證樣機版本無法追溯——commit 有合併，但沒有 ECR／ECN 編號，release note 也沒連到測試報告與認證影響。

流程層分析很直接：核心不是「有人寫錯程式碼」，而是變更沒有被當成受控物件管理。風險沒有登錄、變更沒有分級、核准沒有證據、實作沒有 effectivity 與追溯。四個環節各缺一塊，出事時就拼不回來。

## 新人避坑指南

- 看到「先合上去，ECR 補開就好」這句話，先停下來。補開的 ECR 通常沒有影響評估，也沒有驗證證據，等於沒開。
- 供應商 SDK errata 進主線前先開 ECR，評估認證與產線影響，不要直接 merge。errata 的 revision 上限、驗證測試、移除條件要一起記。
- 風險欄位裡的 owner 要寫到人，不要寫部門；mitigation 要寫動作，不要寫「已處理」；高風險不能長期維持 open。
- CCB 成員要依變更類型包含 FW、QA、PM、Factory、Certification、Supply chain 等必要角色，只有 RD 核准的 CCB 是假的。
- 核准後要產生 ECN，並寫清楚 effectivity（版號、序號區間、站別、日期）與舊庫存、舊映像處置。
- release note、Git commit、issue tracker、CI 報告、MES 紀錄要能雙向追溯到 ECR／ECN，單向不算追溯。
- 釋出 gate 要擋住缺核准或缺驗證證據的映像，即使排程壓力很大也不跳過。gate 被跳過一次，後面就沒有人會再遵守。
- 把 ECR／ECO／ECN 名詞對應寫進組織程序文件，新人面試或交接時才不會各說各話。

## 思考題

查你公司合法取得的 ISO 9001:2015 品質程序（或公開可得的標準摘要），找出「變更控制」的原文要求，對照本篇表 1 的五大影響面向：標準要求了哪些本篇沒提的項目？哪些是本篇提到但標準沒明訂、屬於組織自訂？把差異記下來，這就是你導入 gate 時要補的欄位。

## 常見問題

### 文件錯字也要開 ECR 嗎？

不用開大會，但要留紀錄。分級的目的就是把「不影響行為的小修」與「可能影響功能、認證、產線的變更」分開走不同路徑。文件錯字走 minor，模組主管核准即可；PD policy 變更走 major，要 CCB 與驗證證據。把兩者混在一起，團隊就會因為太麻煩而整套繞過。

### ECR、ECO、ECN 到底差在哪？

本篇用 ECR 當變更請求、ECN 當核准後的實作通知。ECO（Engineering Change Order）在部分組織是指導實作的命令，與 ECN 的邊界各家不同，有的合併、有的互換。這是組織程序慣例，不是標準統一定義（待查證：各組織的精確對應）。進公司先翻程序文件。

### 風險分數怎麼算，多少算高？

常見做法是機率乘衝擊，兩者各用 1–5 的示意尺度，乘積越大越該處理。本篇 gate 用 score≥12 當示意閾值，高風險不能長期維持 open。這些數字都是示意，不是標準要求；要用組織的風險評級表替換，並寫清楚每級的判定依據。

### 核准了就一定能釋出嗎？

不一定。核准只代表變更被接受，還要有 ECN、effectivity、驗證證據，以及可追溯的 release note 與 commit。缺任何一項，gate 都該擋下來。核准是必要條件，不是充分條件。

## 參考資料

- NIST, *SP 800-128, Guide for Security-Focused Configuration Management of Information Systems*（August 2011，含 2011-10-10 更新；CSRC 頁面標示 Final），官方：https://csrc.nist.gov/pubs/sp/800/128/upd1/final ；PDF：https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-128.pdf
- CISA, *CRR Supplemental Resource Guide, Volume 3: Configuration and Change Management*, Version 1.1（2016），官方：https://www.cisa.gov/sites/default/files/c3vp/crr_resources_guides/CRR_Resource_Guide-CCM.pdf
- Jama Software, *Change Control: How It Reduces Audit Risk*（Published 2026-08-20，accessed 2026-11-29），非官方，產業實務文章、非標準本文：https://www.jamasoftware.com/blog/change-control

[^nist800128]: NIST, *SP 800-128, Guide for Security-Focused Configuration Management of Information Systems*, August 2011（includes updates as of 2011-10-10）, CSRC page shows Final. https://csrc.nist.gov/pubs/sp/800/128/upd1/final ; PDF: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-128.pdf
[^cisa-ccm]: CISA, *CRR Supplemental Resource Guide, Volume 3: Configuration and Change Management*, Version 1.1, 2016. https://www.cisa.gov/sites/default/files/c3vp/crr_resources_guides/CRR_Resource_Guide-CCM.pdf
[^jama]: Jama Software, *Change Control: How It Reduces Audit Risk*, Published 2026-08-20, accessed 2026-11-29. 產業實務文章，非標準本文。https://www.jamasoftware.com/blog/change-control
