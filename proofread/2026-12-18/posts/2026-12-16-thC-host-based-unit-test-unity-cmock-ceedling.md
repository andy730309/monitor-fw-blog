---
title: "Host-based Unit Testing with Unity/CMock/Ceedling：無實體硬體驗證韌體邏輯"
date: 2026-12-16
tags: [Unity, CMock, Ceedling, DDC/CI, Unit Testing]
level: intermediate
prerequisites: ["C 語言基礎、I2C/DDC/CI 基礎、Git with GitHub"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: practitioner
sources_checked: 2026-12-16
---

## 前置知識

在顯示器韌體開發週期中，韌體工程師常需要在真實硬體（Panel/Scaler）未可用或還未進入量產階段時，驗證軟體模組的邏輯正確性。以往依賴手動測試或完整系統驅動，難以在 CI 中快速回歸。這裡用 host-based unit testing 框架（Unity 測試框架、CMock 自動生成替身、Ceedling build system）來撰寫、執行和維護韌體 C 程式碼的單元測試。這項技術讓工程師能夠在開發階段即捕捉邏輯缺陷、重構風險，並在產線上架設自動化測試管線。

英文術語第一次出現時括號解釋：**Unity**（C 單元測試框架，ThrowTheSwitch 專案）、**CMock**（根據 C header 自動生成 mock 函數的 Ruby + C 程式碼）、**Ceedling**（Ruby-based build system，串聯 Unity + CMock）。

## 技術核心

### 1. 缺乏模組化測試架構

韌體程式碼常直接寫入暫存器、依賴硬體外設（如 I2C DDC/CI 匯流排、Panel TCON），導致函數難以在不連接實體硬體的情況下執行測試。當函數內部呼叫 `scaler_write_register()`、`ddcci_write()` 等底層 I2C 操作時，無法模擬不同的匯流排回應（ACK/NACK、timeout），導致測試無法覆蓋不同場景。

**根因與修正**：將硬體相關存取封裝成可被 mock 的小型函數或 HAL 層。例如，原本直接呼叫 `i2c_write(0x37, buf, len)` 的函數，改由 `ddcci_write(reg, val)` 介面呼叫，測試時即可用 CMock 替身回傳不同狀態。0x37 是 DDC/CI 的 I2C 位址。

### 2. CMock 替身生成不完整

當使用 CMock 根據 header file 自動生成 mock 時，若 header 宣告包含宏定義、靜態變數或複雜的 inline 邏輯，CMock 生成的 mock header 可能無法完整對應實際行為，導致測試編譯錯誤或預期行為不符。

**根因與修正**：對於包含 `#define ADC_BASE_ADDR 0x0000` 等示意位址的 header，CMock 生成的 mock 可能無法正確處理。修正方法是使用 CMock 的 `:override` 選項手動調整 generated mock，確保示意位址註解標註 `/* 示意位址，非實際晶片規格 */`，並在測試中直接使用預期值進行驗證。

### 3. Ceedling 專案結構不符合規範

Ceedling 依據慣例（test_ 前綴、src/ 與 test/ 目錄結構）自動編譯測試，若專案現有的目錄結構、Makefile 或編譯旗標與 Ceedling 預設設定不符，將導致建置失敗或測試無法執行。

**根因與修正**：將現有 source/ 與 test/ 目錄納入 `project.yml` `:paths` 設定，修正 compiler 引數以支援 `-Ivendor/unity/src -Ivendor/cmock/src`。執行 `ceedling new monitor-fw-test` 後遷移現有檔案，確認 `ceedling test:all` 能成功編譯並執行。

### 4. DDC/CI 匯流排時序在單元測試中無法模擬

DDC/CI 寫入（如 VCP 0x10 亮度；0x62 在 MCCS 是喇叭音量，拿它當白平衡是廠商私有用法，待查證）需要精確的 I2C 時序與回應處理，若僅在 host 上模擬，無法驗證韌體對匯流排衝突、ARB_LOSS 或時序違規的恢復邏輯。位址不改。

**根因與修正**：為每個 I2C 相關函數撰寫 mock expectation，模擬不同匯流排狀態：ACK、NACK、timeout、ARB_LOSS。0x62 在 MCCS 是喇叭音量；原文把它當成白平衡來寫入，那是廠商私有用法（待查證），不要照白平衡去操作 0x62。若專案仍要模擬這次寫入，必須模擬 scaler 的 commit-done 時序，確認軟體層正確處理 acknowledge 與重試機制。

## 真實血淚案例

情境模擬（依公開規格推演）：韌體團隊在 EVT 階段面臨「無法存取實體 ADC/Scaler 硬體」的情況，需要驗證電源序列邏輯、狀態機遷移與 VCP（Virtual Control Panel，虛擬控制面板）參數寫入正確性。若缺乏測試框架，必須實體連接硬體進行驗證，每次變更皆需重新燒錄與量測，效率極低。

導入 Unity + CMock + Ceedling 後，可在 host 上模擬 HAL 層函數，即時驗證韌體行為，大幅縮短除錯週期。例如，在測試 `scaler_set_brightness(50)` 時，可以預期 `ddcci_write(0x10, 0x32)` 被呼叫一次且引數正確，而無需連接實體 I2C 匯流排。

另一案例：模擬 NACK 回應。當 `ddcci_write` 返回 FALSE（NACK）時，被測函數應返回 false 並進入錯誤處理流程。透過 `ddcci_write_ExpectAndReturn(0x10, 0x32, FALSE)`，測試即可驗證此行為。

## 新人避坑指南

- **看懂關鍵暫存器／訊號線**：了解 VCP 0x10（亮度）。0x62 在 MCCS 是喇叭音量；原文把它寫成白平衡，那是廠商私有用法（待查證），位址不改。DDC/CI 的 I2C 位址是 0x37。未來寫程式或驗證時，知道哪些暫存器會影響畫面品質，如何透過 mock 替身模擬不同情況。

- **未來寫程式或驗證如何避免重蹈覆轍**：
  1. 盡量避免在核心邏輯中直接呼叫外設驅動，改由介面函數呼叫，這樣才能被 CMock 替身。
  2. 為每個 I2C 相關函數撰寫 mock expectation，涵蓋 ACK、NACK、timeout 等情境。
  3. 在 CI 中整合 `ceedling test:all`，發布 JUnit/TAP 格式報告，供品質閘門判定。
  4. 設定最低語句覆蓋率門檻（原文舉 80%，沒有出處，待查證，不要當成規格門檻），使用覆蓋率工具分析未測試區塊。

## 思考題

請嘗試寫一個 Unity 測試，模擬 `scaler_set_brightness(50)` 時，`ddcci_write(0x10, 0x32)` 被呼叫一次且引數正確，而當匯流排回應 NACK 時，函數應返回 FALSE。試著在 Ceedling project.yml 中啟用 `:use_mocks: true` 並設定 `:cmock:` 區段，確認 `ceedling test:all` 能成功編譯。

<details>
<summary>點此查看答案</summary>

```c
void test_scaler_set_brightness_should_write_vcp_0x10(void) {
    ddcci_write_ExpectAndReturn(0x10, 0x32, TRUE);
    scaler_set_brightness(50);
    // Unity assertion 由 CMock 自動驗證
}

void test_scaler_set_brightness_should_fail_if_ddcci_nack(void) {
    ddcci_write_ExpectAndReturn(0x10, 0x32, FALSE);
    bool result = scaler_set_brightness(50);
    TEST_ASSERT_FALSE(result);
}
```

</details>

## 常見問題

### Unity 測試在 CI 中無法執行？

請確認 Ruby 3+ 與 Ceedling 已安裝，並使用 `ceedling test:all` 執行，發布 JUnit/TAP 報告給 GitHub Actions/GitLab CI。

### CMock 生成的 mock 編譯錯誤？

若 header 包含宏定義或靜態變數，請使用 `:override` 手動調整 generated mock，並確認位址註解標註 `/* 示意位址，非實際晶片規格 */`。

### DDC/CI 匯流排模擬不夠真實？

為每個 I2C 函數撰寫 mock expectation，涵蓋 ACK/NACK/timeout/ARB_LOSS 等情境。0x10 是亮度。0x62 在 MCCS 是喇叭音量，原文當白平衡是廠商私有用法（待查證），位址不改。寫入若要等 commit-done 旗標才做下一次操作，依專案時序模擬，不要把 0x62 當成白平衡暫存器。

### RTOS 環境下 Unity 測試行為異常？

請確認中斷優先權掩碼與固定 block pool，避免執行期 malloc 碎片化導致測試不穩定。

## 參考資料

1. **Unity Test Framework (GitHub)** - https://github.com/ThrowTheSwitch/Unity
   - 文件：README.md, docs/UnityGettingStartedGuide.md, docs/UnityAssertionsReference.md
   - 說明：C 單元測試框架，支援各種 assertions（整數、浮點、字串、記憶體比較）

2. **CMock Mock/Stub Generator (GitHub)** - https://github.com/ThrowTheSwitch/CMock
   - 文件：README.md, docs/CMock_Summary.md, docs/CMockKnownIssues.md
   - 說明：根據 C header 自動生成 mock 函數的 Ruby + C 程式碼，支援 ExpectAndReturn、ExpectAndIgnore 等 expectation 設定

3. **Ceedling Unit Testing Build System (GitHub)** - https://github.com/ThrowTheSwitch/Ceedling
   - 文件：README.md, docs/getting-started/quick-start/, docs/configuration/
   - 說明：Ruby-based build system，串聯 Unity + CMock，自動處理測試編譯、執行、報告生成，支援 plugins (coverage, JUnit, 等)

4. **Linux Kernel KUnit Documentation (kernel docs)** - https://docs.kernel.org/dev-tools/kunit/
   - 文件：Introduction, Unit Testing, Features
   - 說明：雖然屬於 kernel 單元測試，但提供 host-based 測試的概念類比（Arrange-Act-Assert 模式、kunit_tool 執行機制），作為跨領域參考

5. **Embedded House - Setting up Unit Testing Tools (2024)** - https://embetronicx.com/tutorials/unit_testing/unit-testing-in-c-mock-using-cmock-in-embedded
   - 文件：完整教學文章，涵蓋 Ceedling 安裝、project.yml 設定、CMock 生成、範例測試編寫
   - 說明：實務導向的 Ceedling 入門指南，適用於嵌入式 C 專案
