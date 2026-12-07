---
title: "靜態分析（cppcheck／clang-tidy）導入 CI：從「有掃等於沒掃」到真正擋住缺陷"
date: 2026-12-07
tags: [cppcheck, clang-tidy, CI, static-analysis, software-quality]
level: advanced
prerequisites: ["MISRA C:2025 重點與 deviation 管理", "DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "白平衡校正把產線卡死？DDC/CI 等待、verify 與 store 的三個時間陷阱"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: principal
sources_checked: 2026-12-07
---

## 前置知識

在顯示器韌體專案中，軟體品質往往被視為「事後補救」而非「設計時預防」。靜態分析工具（如 cppcheck 與 clang-tidy）的引入本應是減少生產級缺陷、避免進入產線的關鍵防線，但若導入方式不當，反而會產生「有掃等於沒掃」的虛假安全感——工具已裝、報表很漂亮、gate 顯示綠色，卻讓真正會打到產線的缺陷從 EVT 一路活到 PVT。

本文將探討如何正確引入靜態分析、如何治理 suppression 與 baseline、以及如何讓分析器的世界與編譯器的世界保持一致，以確保 CI 真的能擋住新缺陷。

## 技術核心

### 1. 分析設定必須與真實 build 一致

cppcheck 與 clang-tidy 看到的程式碼世界，必須與編譯器看到的世界一致。常見的誤差包括：

- **cppcheck**：若未使用 `--project` 模式，僅用 `cppcheck src/` 加手寫 `-I` 旗標，cppcheck 的預處理器設定會與編譯器不一樣。專案啟用時的 `-D`、`-I` 旗標會被編譯器直接使用，但 cppcheck 在 project 模式下會讀取專案檔內的 preprocessor 設定；若無 project 模式，則需要手動補足。然而，自動展開的組態組合與真實 build 不一定相同。

- **clang-tidy**：依賴 `-p <build-path>` 來讀取 `compile_commands.json`。若未提供 build path，工具會嘗試往上尋找，但找到的資料庫若來自舊 build，其中的巨集與 include path 就是錯的。必須確保分析階段讀取的編譯資料庫，與當次 fw image build 使用的完全相同。

**實務對策**：
- CMake 專案使用 `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` 產生 compile_commands.json[^3]
- Makefile 專案使用 `bear -- make -C "$BUILD_DIR"` 攔截編譯命令
- CI 階段必須使用同一次 checkout、同一組 toolchain 的編譯產出的資料庫，絕對不得使用 repo 中現有的舊檔

### 2. 誤報應用 suppression 管理，不可用「排除整個資料夾」

cppcheck 的 `-i` 旗標與 clang-tidy 的排除機制，若用來整個資料夾切責，會導致該資料夾自己的翻譯單元成為空白，被其他檔案 `#include` 時 header 仍會被間接檢查，但資料夾自身的程式碼完全不被分析。

**實務對策**：
- 誤報應該用 cppcheck 的 baseline 機制或 clang-tidy 的 `NOLINT` 家族管理
- cppcheck 的 baseline 使用 `id + fileName + hash`，hash 由相關程式碼內容算出，與行號無關，比檔案層級 suppress 精準得多
- clang-tidy 的 `NOLINT` 可以在冒號後加說明，例如 `// NOLINT: Allow implicit conversion from char...`，必須有理由、有 deviation ID，否則視為政策違規

### 3. 檔案層級 suppress 變成永久豁免

`// cppcheck-suppress-file uninitvar` 一次關掉整檔的 `uninitvar`，連後來新增的函式也一併豁免。這等於把 baseline 的優點全部丟掉。

**實務對策**：
- 禁止在 CI 設定中使用 `cppcheck-suppress-file`；誤報用 id + 檔案 + hash 的 baseline 管理
- 每一行 `NOLINT` / `cppcheck-suppress` 必須能追溯到 deviation 或 baseline 編號
- baseline XML 只能由 CI 產生，變更需 code review

### 4. clang-diagnostic-error 不能被關掉

clang-tidy 對編譯錯誤會報 `clang-diagnostic-error`，而且這個診斷**不能**被關掉，因為工具需要合法的 AST 才能分析。遇到 vendor extension 就 `|| true`，代價是整個檔案（甚至整個專案）沒有被分析。

**實務對策**：
- 讓 CI 對目標檔案的 `clang-diagnostic-error` 直接失敗
- 用 `--extra-arg` / `--removed-arg` 補齊或移除 toolchain 專屬旗標
- 把「不能分析」變成待辦，而不是靜默跳過

### 5. .clang-tidy 設定要進版控

clang-tidy 會從原始檔最近的父目錄讀 `.clang-tidy`（YAML），命令列選項優先於檔案設定[^2]。`-checks` 的值是「附加」在 `.clang-tidy` 的 `Checks` 之後。所以不要把檢查清單只寫在 CI 腳本裡，否則本機與 CI 會出現兩套標準。

**實務對策**：
- 專案根目錄放置 `.clang-tidy` YAML 設定檔
- 檢查群組依專案風險調整：`Checks: >-*, bugprone-*, clang-analyzer-*, cert-*, misc-*, readability-*`
- `WarningsAsErrors: 'bugprone-*,clang-analyzer-*'`
- `HeaderFilterRegex: '^(src|app)/'`

### 6. baseline 與 suppress 的治理

cppcheck 的 baseline 流程是：先以 `--xml` 輸出、把 stderr 導到檔案，再用 `generate-baseline-suppressions.py` 轉成 `suppressions.xml`；產生的項目是 `id + fileName + hash`，hash 由相關程式碼內容算出，與行號無關[^1][^4]。

**實務對策**：
- 專案規則寫死在 CI，而不是靠工程師自律
- CI 檢查器禁止檔案層級 suppress（cppcheck-suppress-file）
- 每一行 NOLINT / cppcheck-suppress 必須能追溯到 deviation 或 baseline 編號
- baseline XML 只能由 CI 產生，變更需 code review
- PR gate 用 diff 模式（clang-tidy-diff.py）換速度，夜間用全量＋--check-level=exhaustive 換覆蓋；兩者的通過定義要分開寫

### 7. 真實案例：從 EVT 到 PVT 的缺陷漏網

情境模擬（依公開規格推演），非真實客戶或產品事件。這一節與下方「真實血淚案例」是同一則情境，不是第二起客訴。

某 ODM 的 27 吋 4K 機種走到 PVT，產線白平衡站回報「亮度偶發跳動」：校正腳本連續寫入亮度幾十次，其中一次寫入後面板亮度變成全黑或跳到最大，重跑又正常。產線把問題歸類為「DDC/CI 通訊干擾」，先換線、換治具、換 PC，都沒根治。

韌體端回頭查，問題落在 VCP set handler：當上位工具送出的 payload 長度不是預期的 2 bytes（產線腳本在切換 input 時有一次送出了空 payload），handler 仍把未初始化的區域變數寫進亮度設定。這段程式在 EVT 時期就被 `// cppcheck-suppress-file uninitvar` 整檔關掉，理由是「vendor board variant 誤報太多」；CI 的靜態分析又只掃 `src/` 加手寫 include path，沒有吃到真正的 build flags，該 variant 的分支根本沒被展開。clang-tidy 那邊更慘：vendor header 的 compiler extension 讓它直接吐 `clang-diagnostic-error`，CI 腳本用 `|| true` 吞掉，等於整支工具沒有執行。

結果是：工具裝了、報表很漂亮、gate 顯示綠色，但真正會打到產線的缺陷從 EVT 一路活到 PVT。這種「有掃等於沒掃」比完全沒導入更危險，因為它會讓專案誤以為風險已被覆蓋。

**根因修正**：
- 先驗證輸入，再決定語意；不合法就維持原值並回報錯誤，不要讓隨機堆疊內容決定面板亮度
- 使用 compile_commands.json 確保分析器看到真實 build flags
- 禁止 -i 整個模組、禁止 cppcheck-suppress-file；誤報用 baseline 管理
- clang-diagnostic-error 一律視為失敗，特別是目標檔案
- baseline 產生與更新走 PR，reviewers 看的是「這次新增接受了哪些警告」
- NOLINT 與 cppcheck-suppress 必須有理由或 deviation 編號

### 8. 實務 checklist（完整版）

- [ ] CI 的分析階段讀的是本次 build 產生的 compile_commands.json，不是 repo 裡的舊檔
- [ ] 分析器版本固定在 container image，report 內記錄版本
- [ ] clang-diagnostic-error 一律視為失敗，特別是目標檔案；不要用 || true
- [ ] 禁止 -i 整個模組、禁止 cppcheck-suppress-file；誤報用 id + 檔案 + hash 的 baseline 管理
- [ ] baseline 產生與更新走 PR，reviewers 看的是「這次新增接受了哪些警告」，不是只看檔案有沒有變
- [ ] PR gate 用 diff 模式換速度，夜間用全量＋--check-level=exhaustive 換覆蓋；兩者的通過定義要分開寫
- [ ] NOLINT 與 cppcheck-suppress 必須有理由或 deviation 編號；NOLINTBEGIN/NOLINTEND 必須成對且參數一致
- [ ] vendor SDK、PD stack 等 adopted code 單獨列清單，不能因為「不是我們寫的」就從分析範圍消失
- [ ] 若合約要求 MISRA，先確認工具鏈的規則覆蓋率；開源 misra.py 只涵蓋部分規則
- [ ] 分析失敗的 log 與 SARIF/XML 報告保留為 artifact，客訴或 8D 分析時可以回頭查

---

## 真實血淚案例

> 情境模擬（依公開規格推演），非真實客戶或產品事件。

某 27 吋 4K144Hz 量產機種在 DVT 階段，白平衡校正站回報「亮度偶發跳動」：校正腳本連續寫入亮度幾十次，其中一次寫入後面板亮度變成全黑或跳到最大，重跑又正常。產線把問題歸類為「DDC/CI 通訊干擾」，先換線、換治具、換 PC，都沒根治。

韌體端回頭查，問題落在 VCP set handler：當上位工具送出的 payload 長度不是預期的 2 bytes（產線腳本在切換 input 時有一次送出了空 payload），handler 仍把未初始化的區域變數寫進亮度設定。這段程式在 EVT 時期就被 `// cppcheck-suppress-file uninitvar` 整檔關掉，理由是「vendor board variant 誤報太多」；CI 的靜態分析又只掃 `src/` 加手寫 include path，沒有吃到真正的 build flags，該 variant 的分支根本沒被展開。clang-tidy 那邊更慘：vendor header 的 compiler extension 讓它直接吐 `clang-diagnostic-error`，CI 腳本用 `|| true` 吞掉，等於整支工具沒有執行。

結果是：工具裝了、報表很漂亮、gate 顯示綠色，但真正會打到產線的缺陷從 EVT 一路活到 PVT。這種「有掃等於沒掃」比完全沒導入更危險，因為它會讓專案誤以為風險已被覆蓋。

**根因修正**：
- 先驗證輸入，再決定語意；不合法就維持原值並回報錯誤，不要讓隨機堆疊內容決定面板亮度
- 使用 compile_commands.json 確保分析器看到真實 build flags
- 禁止 -i 整個模組、禁止 cppcheck-suppress-file；誤報用 baseline 管理
- clang-diagnostic-error 一律視為失敗，特別是目標檔案
- baseline 產生與更新走 PR，reviewers 看的是「這次新增接受了哪些警告」
- NOLINT 與 cppcheck-suppress 必須有理由或 deviation 編號

---

## 新人避坑指南

### 1. 別讓分析器看到的世界與編譯器看到的世界不一樣

- 導入 cppcheck 時，盡量使用 `--project` 模式，或確保手動補足的 `-D`/`-I` 旗標與編譯器完全一致
- 導入 clang-tidy 時，必須給定 `-p <build-path>`，指向當次 build 的 `compile_commands.json`，絕對不得使用 repo 中現有的舊檔
- 定期用 `bear -- make` 或 CMake 產生最新的 compile database，與分析階段保持同步

### 2. 誤報要管，不能直接切掉責任區塊

- cppcheck 的 `-i` 旗標會讓整個資料夾的 .c 檔完全不分析，被 include 時 header 仍會被間接檢查，但自身的翻譯單元就是空白
- clang-tidy 的排除機制同樣小心使用，誤報應該用 baseline 或 NOLINT 配合理由管理
- 基線檔案必須由 CI 產生，變更需 code review，不可由工程師自行刪除或修改

### 3. suppress 必須有理由、有到期日

- `// cppcheck-suppress-file uninitvar` 等於把整個檔案標記為永久豁免，新增的函式也會被豁免
- `// NOLINT` 最好在冒號後說明原因，例如 `// NOLINT: Allow implicit conversion from char...`，但仍需搭配 deviation 管理
- CI 檢查器應該禁止沒有追溯依據的 suppress，強制每一個 suppress 能對應到 deviation 或 baseline 編號

### 4. clang-diagnostic-error 絕對不能被吞掉

- 遇到 vendor extension 導致編譯錯誤時，不能直接 `|| true` 吞掉
- 應該讓 CI 直接把這當作分析失敗，再用 `--extra-arg`/`--removed-arg` 處理 toolchain 專屬旗標
- 把「不能分析」變成明確的待辦項，而不是靜默跳過

### 5. MISRA 合規不是工具 report 乾淨就能取代

- 開源版 `misra.py` 只涵蓋部分 MISRA 規則，完整覆蓋需要商用版本
- 若合約或客戶稽核要求 MISRA 合規，還需要 Guideline Re-categorization Plan、deviation record 與技術權責人員核准
- 流程面（deviation management）比單純的工具報告更重要

### 6. baseline 管理要有追溯性

- cppcheck baseline 使用 `id + fileName + hash`，hash 由程式碼內容算出，與行號無關
- 每次程式碼改動後，baseline 警告應該重現或消失，而不是因為行號位移而失效
- PR 合併前應該檢查 baseline 差異，確認新增了哪些警告、接受了哪些

## 思考題

> CI 腳本把 `clang-tidy` 的失敗用 `|| true` 吃掉，報表仍是綠色。依本文第 4 節，這會讓哪一類缺陷留到 PVT？請說明為什麼「報表全綠」不能當成分析已經執行。

<details>
<summary>參考方向（不給標準答案）</summary>

clang-tidy 需要合法的 AST 才分析得下去。`clang-diagnostic-error` 被吃掉，等於目標檔沒有被分析，gate 卻仍是綠色。vendor extension 要用 `--extra-arg`／`--removed-arg` 處理，不能靜默跳過。

</details>

## 常見問題

### 為什麼不能用 `|| true` 把 clang-diagnostic-error 吃掉？

clang-tidy 需要合法的 AST 才分析得下去。這個診斷被吃掉，等於目標檔沒有被分析，gate 卻仍是綠色。

### 為什麼不能對整個資料夾下 `-i` 或寫 `cppcheck-suppress-file`？

整檔或整資料夾豁免會連後來新增的函式一起放過。誤報要用 id、檔案與 hash 的 baseline，而且每一筆要能對到 deviation 或 baseline 編號。

### compile_commands.json 用 repo 裡的舊檔可以嗎？

不行。分析器必須讀當次 fw image build 產出的資料庫，巨集與 include path 才跟編譯器相同。

### 開源 misra.py 掃過、報告是乾淨的，就能對客戶宣稱 MISRA 合規嗎？

不能。開源 addon 只涵蓋部分規則。合約若要求 MISRA，還要 Guideline Re-categorization Plan、deviation record 與技術權責人員核准。

## 參考資料

[^1]: Cppcheck Manual。Importing a project、Suppressions、Generating and using a baseline、Addons：misra.py、Check level。https://cppcheck.sourceforge.io/manual.html ，2026-12-07 讀取。官方文件。
[^2]: Clang-Tidy。Extra Clang Tools；command-line options、`.clang-tidy`、`NOLINT` 家族、`run-clang-tidy.py`、`clang-tidy-diff.py`、clang-analyzer 檢查群組。https://clang.llvm.org/extra/clang-tidy/ ，2026-12-07 讀取。官方文件；站台標示 24.0.0git。
[^3]: JSON Compilation Database Format Specification。格式欄位、CMake `CMAKE_EXPORT_COMPILE_COMMANDS`、Bear。https://clang.llvm.org/docs/JSONCompilationDatabase.html ，2026-12-07 讀取。官方文件。
[^4]: Cppcheck baseline 與 suppressions。Generating and using a baseline。https://cppcheck.sourceforge.io/manual.html#suppressions ，2026-12-07 讀取。官方文件。
