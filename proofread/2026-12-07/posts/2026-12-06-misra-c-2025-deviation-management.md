---
title: "靜態分析全 suppress 就算合規？MISRA C:2025 的 deviation 管理與 CI gate"
date: 2026-12-06
tags: [MISRA, static-analysis, deviation, CI, firmware-quality]
level: intermediate
prerequisites: ["嵌入式 C 基礎（volatile、指標與整數轉型）", "CI 與版本控制基本概念"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: senior
sources_checked: 2026-12-06
---

## 前置知識

先講一個類比。MISRA 比較像建築法規，不是考卷。法規規定牆厚、逃生梯寬度，但你可以在特定條件下申請「施工許可」偏離某條規定，前提是寫清楚偏離哪一條、為什麼、風險怎麼控、誰核准。蓋完之後有人來查，你拿得出許可證，這叫合規；你只是把檢查表上的紅字用立可白塗掉，那不叫合規，叫湮滅證據。

放到顯示器韌體上，MISRA 規則會撞到幾件事：記憶體映射暫存器要動固定實體位址、ISR 要跟中斷向量互動、vendor 給的 scaler SDK 根本沒照 MISRA 寫、產線校正用的 DDC/CI 模組也塞在同一包韌體裡。這些地方一定有違規，硬要「零違規」就是把整份程式碼改到不能維護，或者更常見的——全部 suppress 掉，假裝問題不存在。

關鍵觀念要先立好：MISRA 合規是「對專案」宣稱，不是「對組織」宣稱，而且違規必須被管理，不是被消音[^mc2020-s1]。MISRA Compliance:2020 把這件事拆成幾塊：Guideline Re-categorization Plan（GRP，規則重新分類計畫）、deviation permit（事前核可的偏離許可）、deviation record（單筆偏離紀錄），以及背後的審核流程[^mc2020-s7]。MISRA C:2025 在 2025 年 3 月發布，是對 MISRA C:2023 的增量更新，支援 C11/C18 與更早版本，並取代先前版本[^misra-c]；規則集換版，合規文件與工具設定也得跟著對齊，不能一套工具設 2012、嘴巴宣稱 2025。

## 技術核心

用一句話定義：MISRA 合規是一套「規則集＋偏離管理＋證據」的組合，而不是一份乾淨的靜態分析報告。整體流程如圖 1。

```mermaid
%% 圖：MISRA 合規與 deviation 流程
flowchart LR
    A[選定 MISRA 版本<br/>寫入品質計畫] --> B[建立 GRP<br/>規則分類與適用性]
    B --> C[靜態分析<br/>工具規則集對齊]
    C --> D{違規}
    D -->|可修正| E[改程式碼]
    D -->|正當理由| F[deviation permit/record]
    F --> G[技術權責人員核准]
    G --> H[CI gate 追溯檢查]
    E --> H
    H --> I[合規摘要與稽核交付包]
```

圖 1．MISRA 合規的文件與流程關係（依 MISRA Compliance:2020 第 4、7 節整理）。

### GRP：先把規則的分類講清楚

GRP 是專案對每條 guideline 做的適用性決定：這條在這個專案是強制、必要還是建議？有沒有專案加嚴？哪些情境允許 deviation？MISRA Compliance:2020 要求這個計畫在專案初期就跟採購方（acquirer）談好流程與接受準則[^mc2020-s7]。系統廠的實務是把它當成合約附件的一部分，而不是工程師自己在 repo 裡默默設定。

### Deviation record 要有的欄位

Deviation record 不是一行 `// MISRA OK` 的註解。MISRA Compliance:2020 要求它至少寫清楚：被違反的 guideline、可接受違規的情境描述、需要 deviation 的理由、背景說明、風險評估與必須遵守的預防措施，並且要能識別 deviation 套用的位置[^mc2020-s4]。表 1 是對應到工程實作的欄位示意。

表 1．Deviation record 欄位與用途（示意，欄位依 MISRA Compliance:2020 第 4 節整理）

| 欄位 | 說明 | 範例 |
|---|---|---|
| id | 唯一編號，供 CI 與稽核引用 | DR-2026-001 |
| guideline | 被偏離的規則，註明版本 | MISRA-C Rule 11.4（條號待查證，依專案版本） |
| reason | 四類正當理由之一 | Access to hardware |
| permit_or_record | 事前 permit 或單筆 record | Record |
| owner | 負責人 | FW-Arch |
| approved_by | 指定技術權責人員 | TechAuthority |
| approved_date | 核准日期 | 2026-12-06 |
| location | 套用位置，要能定位 | scaler_reg_access.c:scaler_reg_read32 |
| status | 核准狀態 | approved |

### 四類正當理由，其他都不算

MISRA Compliance:2020 明文禁止為了開發便利而偏離、明明有合理替代寫法卻不改、沒有流程或沒有指定技術權責人員就偏離。可接受的理由只有四類：Code quality、Access to hardware、Adopted code integration、Non-compliant adopted code[^mc2020-s4-4]。這四類不是拿來套話的樣板，每一類都要在 record 裡說清楚為什麼標準寫法做不到。

顯示器韌體最常撞到的是 Access to hardware。標準 C 沒有可攜語法去存取固定實體位址的記憶體映射暫存器，所以 integer-to-pointer 轉型避不掉。正確做法不是整包 suppress，而是把這類存取集中到少數封裝檔，讓 deviation 的影響面可控。

```c
/* scaler_reg_access.h
 * 示意封裝：非實際晶片規格。
 * 目的：將硬體存取集中於單一編譯單元，縮小 deviation 影響範圍。
 */
#ifndef SCALER_REG_ACCESS_H
#define SCALER_REG_ACCESS_H

#include <stdint.h>

/* 示意地址，非實際晶片規格 */
#define SCALER_REG_BASE   (0x40001000u)
#define SCALER_REG_STATUS (SCALER_REG_BASE + 0x04u)

uint32_t scaler_reg_read32(uint32_t address);
void     scaler_reg_write32(uint32_t address, uint32_t value);

#endif /* SCALER_REG_ACCESS_H */
```

```c
/* scaler_reg_access.c
 * 示意封裝：非實際晶片規格。
 *
 * Deviation Record: DR-2026-001
 * Guideline: MISRA C 相關規則（待查證：以專案採用之 MISRA C:2025 正式文件條號為準）
 * Use case: Memory-mapped register access
 * Reason: Access to hardware
 * Justification: 標準 C 無法以可攜語法存取固定實體位址的記憶體映射暫存器，
 *   因此將 integer-to-pointer 轉換集中於本檔，禁止擴散至業務邏輯。
 * Risk assessment: 僅允許存取經硬體規格書核對之位址；位址與寬度由
 *   scaler_reg_map.h 白名單定義；code review 必須核對 datasheet。
 * Precautions: (1) 禁止在本檔外進行 pointer/integer 互轉；
 *   (2) 所有位址必須來自具名常數；(3) 寫入後依硬體需求做 read-back。
 * Approval: designated technical authority（專案指定技術權責人員）
 */
#include "scaler_reg_access.h"

/* 示意地址，非實際晶片規格；volatile 存取語意依 C 標準與編譯器實作而定 */
uint32_t scaler_reg_read32(uint32_t address)
{
    const volatile uint32_t *reg = (const volatile uint32_t *)address; /* DR-2026-001 */
    return *reg;
}

void scaler_reg_write32(uint32_t address, uint32_t value)
{
    volatile uint32_t *reg = (volatile uint32_t *)address; /* DR-2026-001 */
    *reg = value;
}
```

這份程式碼的重點不在那兩行轉型，而在上面那段註解：它讓工具 suppress、程式碼位置、核准文件三者可以互相對上。封裝檔本身也要在 GRP 裡標明是「允許 deviation 的硬體存取層」，不讓後人以為可以照抄到整個 codebase。

### Adopted code 不能當作不存在

vendor scaler SDK、第三方 USB PD stack 若沒依 MISRA 開發，不能假裝它不在專案裡。MISRA Compliance:2020 把 adopted code 納入合規範圍，要求說明來源、版本、已知限制與 deviation 處理方式[^mc2020-s6]。實務上把它單獨列出、標版本、給一組受限的豁免策略，不要跟自研程式碼混算違規數。

### 用 CI gate 把「只有 suppress、沒有核准」擋下來

文件寫得再漂亮，工程師趕專案時還是會直接加 suppress。比較可靠的做法是在合併請求前跑一個 gate，檢查 deviation log 的欄位完整性與核准狀態。下面這段是示意，不是 MISRA 官方工具：

```python
# 示意：CI gate 檢查 deviation 記錄是否具備必要欄位（非 MISRA 官方工具）
# 用途：阻擋「只有 suppress 註解、沒有核准紀錄」的合併請求。
import csv
import sys
from pathlib import Path

REQUIRED = {
    "id", "guideline", "reason", "permit_or_record",
    "owner", "approved_by", "approved_date", "location", "status"
}
ALLOWED_REASONS = {
    "Code quality",
    "Access to hardware",
    "Adopted code integration",
    "Non-compliant adopted code",
}

def main(path: str) -> int:
    rows = list(csv.DictReader(Path(path).open(encoding="utf-8")))
    errors = []
    for i, row in enumerate(rows, start=2):
        missing = REQUIRED - set(row.keys())
        if missing:
            errors.append(f"line {i}: missing columns {sorted(missing)}")
            continue
        for col in REQUIRED:
            if not (row.get(col) or "").strip():
                errors.append(f"line {i}: empty field {col}")
        if row.get("reason", "").strip() not in ALLOWED_REASONS:
            errors.append(f"line {i}: invalid reason '{row.get('reason')}'")
        if row.get("status", "").strip().lower() != "approved":
            errors.append(f"line {i}: status must be approved before merge")
    if errors:
        print("DEVIATION GATE FAIL")
        for e in errors:
            print(" -", e)
        return 1
    print(f"DEVIATION GATE PASS ({len(rows)} records)")
    return 0

if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1]))
```

這個 gate 只做欄位與理由的白名單檢查，不能取代人審。它的價值是把「有沒有寫紀錄」變成機器可判定的門檻，讓稽核前的補文件變成開發中的日常。

> **注意**
>
> MISRA C:2025 的正式規則條號與技術變更需查閱付費文件（MISRA 官網商店）。本文示例出現的 Rule 11.4 等條號僅供說明，實際對應以專案採用的版本與 GRP 為準。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某顯示器系統廠在 DVT 階段導入靜態分析，客戶要求 scaler 韌體專案宣稱符合 MISRA C。專案是 C99/C11，裡面有記憶體映射暫存器、ISR、vendor SDK 的 adopted code，還有產線校正用的 DDC/CI 通訊模組。工具一跑，數百筆違規。

工程師的第一反應很一致：先讓報告變乾淨。有人在規則設定裡整條關掉，有人在程式碼加 suppress 註解，有人把 vendor 目錄排除在掃描範圍外。三天下來報告全綠，專案看起來「合規」了。

問題出在客戶稽核。對方不看你的報告顏色，他要三樣東西：GRP、deviation 清單、以及每一筆偏離對應的風險評估與核准人。專案拿不出來。那些被關掉的規則沒有紀錄，那些 suppress 沒有理由，vendor 目錄被排除這件事本身也沒有任何文件說明。更難看的是，有幾筆違規其實只要改個寫法就能修掉，卻也被順手 suppress 了——這正好踩到「有合理替代寫法仍不改」這條禁止事項[^mc2020-s4-4]。

根因不是工具不好，是把「工具零違規」當成「合規」這個錯誤認知。合規的對象是專案，靠的是規則集、偏離管理與證據三者對得起來[^mc2020-s1]。報告乾淨只是其中一個輸入，而且乾淨得很可疑時，稽核員反而會問更多。

補救分三步。第一步，選定版本、寫進品質計畫，工具規則集同步對齊，不再出現「設 2012、宣稱 2025」這種文件與執行不一致。第二步，建 GRP 與 deviation 儲存庫，把硬體存取、ISR、adopted code 這幾類先做成 permit，每一筆 record 依表 1 補齊欄位、由指定技術權責人員核准。第三步，把上面那個 CI gate 接進合併流程，沒有核准紀錄的 suppress 直接擋下。

補完之後違規數沒有變少，反而變多——因為 vendor 目錄被重新納入掃描。但這次每一筆都有分類、有理由、有位置、有核准人。稽核員看到的是一份可以被質疑、也可以被追溯的清單，這才是他要的東西。

## 新人避坑指南

第一，看到靜態分析紅字，先問「這是哪條規則、屬於哪一類」，不要先找 suppress 語法。工具給的 rule id 在不同版本可能對應不同條號，專案用哪個 MISRA 版本，就要用那個版本的文件去查。

第二，suppress 註解不是免死金牌。它只是工具層的動作，真正讓偏離合法的是 deviation record 加上技術權責人員核准。註解裡至少寫上 record 編號，讓別人追得到。

第三，deviation 理由只能從四類裡挑，而且每一類都要講清楚為什麼。寫「為了專案進度」大概會被退回；寫「標準 C 無法可攜存取固定實體位址」才站得住腳。

第四，adopted code 要單獨管。vendor SDK 的違規不是你的錯，但假裝它不存在就是你的錯。標版本、標來源、給受限豁免，升版時重新評估。

第五，記憶體映射存取集中封裝。integer-to-pointer 這種 deviation 一旦散到業務邏輯裡，之後每次改功能都要重新論證一次，維護成本會爆。

第六，規格版本、編譯器、硬體改版、adopted code 升版時，回頭看既有 deviation 還成不成立。去年的理由今年可能已經不適用。

## 思考題

如果一個專案的靜態分析報告是零違規，但 deviation log 是空的、GRP 也沒寫，你會怎麼判斷這個專案「合規」的主張？反過來說，一份有 200 筆 deviation、每筆都有理由與核准人的報告，說服力會比較強還是比較弱？去翻 MISRA Compliance:2020 第 4 節，看看它對「未經授權的違規」怎麼描述。

<details>
<summary>提示</summary>
合規不是比誰的違規數少，是比誰的違規管得住。零違規但沒有管理流程，通常代表規則被關掉或掃描範圍被縮小，這種「乾淨」在稽核時反而是紅旗。有紀錄的偏離可以被審視，沒有紀錄的偏離只能被相信，而稽核不建立在相信上。
</details>

## 常見問題

### MISRA C:2025 和 MISRA C:2023 差在哪裡？

依 MISRA 官方說明，MISRA C:2025 是對 MISRA C:2023 的增量更新，維持對 C11/C18 與更早版本的支援，並取代先前版本[^misra-c]。具體新增或修訂了哪些規則條號，需要查閱 MISRA C:2025 正式文件（付費，MISRA 官網商店），本文不對此逐條臆測（待查證）。

### 用了 vendor SDK，還能宣稱 MISRA 合規嗎？

可以，但要把 adopted code 納入管理。MISRA Compliance:2020 第 6 節要求說明 adopted code 的來源、版本、已知限制與 deviation 處理方式[^mc2020-s6]。把它單獨標識、給受限豁免，不要排除掃描假裝它不存在。

### 一個 suppress 註解要配幾筆 deviation record？

原則是可追溯，不是數量對稱。若同一條規則、同一個理由、同一個封裝函式，實務上可以一筆 record 涵蓋一個明確位置範圍；跨到不同檔案或不同理由就該拆開。重點是稽核員能從 suppress 找到 record，從 record 找到核准人與風險評估。

### CI gate 通過就代表合規了嗎？

不代表。CI gate 只驗欄位完整性、理由白名單與核准狀態，屬於機械檢查。合規還包含 GRP 是否跟採購方談定、風險評估是否合理、adopted code 是否正確分類，這些需要人審與文件。

## 參考資料

- MISRA, "MISRA C" 官方頁面（MISRA C:2025/2023/2012/2004 沿革；MISRA C:2025 於 2025 年 3 月發布、為 C:2023 的增量更新）：https://misra.org.uk/misra-c/ （官方）
- MISRA, MISRA C:2025 產品頁（版本與發布資訊）：https://misra.org.uk/product/misra-c2025/ （官方）
- MISRA, MISRA Compliance 官方頁面（MISRA Compliance 為 MISRA C:2023/C++:2023 的強制參考）：https://misra.org.uk/compliance/ （官方）
- MISRA Compliance:2020 公開 PDF（deviation record/permit、正當理由、管理流程、adopted code）：https://www.misra.org.uk/app/uploads/2021/06/MISRA-Compliance-2020.pdf （官方）
- MISRA, MISRA Compliance:2020 出版頁：https://misra.org.uk/publications/misra-compliance-2020/ （官方）
- MISRA, MISRA C:2012 Amendment 2 產品頁（C11/C18 核心支援演進背景）：https://misra.org.uk/product/misra-c2012-amendment-2/ （官方）

[^mc2020-s1]: MISRA Compliance:2020, Section 1–2（compliance applies to a project, not an organization；guideline violations must be managed；PDF 頁碼待查證）。https://www.misra.org.uk/app/uploads/2021/06/MISRA-Compliance-2020.pdf
[^mc2020-s4]: MISRA Compliance:2020, Section 4.1–4.3（deviation 角色、deviation record 必要欄位、deviation permits；PDF 頁碼待查證）。https://www.misra.org.uk/app/uploads/2021/06/MISRA-Compliance-2020.pdf
[^mc2020-s4-4]: MISRA Compliance:2020, Section 4.4（不得為便利、有合理替代寫法仍不改、無流程或無指定技術權責人員而偏離；可接受理由：Code quality、Access to hardware、Adopted code integration、Non-compliant adopted code；PDF 頁碼待查證）。https://www.misra.org.uk/app/uploads/2021/06/MISRA-Compliance-2020.pdf
[^mc2020-s6]: MISRA Compliance:2020, Section 6（adopted code；PDF 頁碼待查證）。https://www.misra.org.uk/app/uploads/2021/06/MISRA-Compliance-2020.pdf
[^mc2020-s7]: MISRA Compliance:2020, Section 7（GRP 與管理流程、acquirer/supplier 協議；PDF 頁碼待查證）。https://www.misra.org.uk/app/uploads/2021/06/MISRA-Compliance-2020.pdf
[^misra-c]: MISRA, "MISRA C" 頁面（MISRA C:2025 於 2025 年 3 月發布、為 MISRA C:2023 的增量更新、支援 C11/C18 與更早版本、取代先前版本）。https://misra.org.uk/misra-c/
