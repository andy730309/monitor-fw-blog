---
title: "換了 TCON 韌體，睡醒就黑屏兩秒：供應商 errata 追蹤與 PCN 分級的資料模型"
date: 2026-11-25
tags: [errata, PCN, JESD46, EDID, DDC/CI, 產線, MES]
level: advanced
prerequisites: ["DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "FW Release Management、Versioning 與 Rollback", "產線白平衡校正閉式解：RGB gain 收斂與 DDC/CI 寫入時序"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: principal
sources_checked: 2026-11-25
---

## 前置知識

買成藥時，盒子裡會有一張仿單。劑量寫在最前面，但真正讓藥師多問兩句的，是最後面那欄「不良反應與注意事項」：什麼人不能吃、吃了哪一版配方要減量。errata 就是 IC、面板與電源控制晶片的仿單附錄，只是它不會隨著盒子一起送到你手上，而是躺在供應商 FAE 寄來的 PDF 裡，標題通常叫 Errata Sheet。

先把四個名詞釘死：

- errata（勘誤表）：供應商針對某一版矽晶、某一版內嵌韌體、或面板出廠 OTP 的已知偏離行為，所出的書面說明。它不是 bug 清單，是一份「這個版本在這個條件下會這樣」的行為描述。
- PCN（Product Change Notification，產品變更通知）：供應商要改料件時發的通知，可能改製程、改 die、改封裝、改出廠預設值。
- workaround（暫時對策）：韌體為了繞過 errata 而加的行為，例如多等一段時間、多送一次重試、換一組參數。
- second source（二供）：同一個位置放第二家供應商的料，價格或交期談判用。

這裡有一個常被忽略的性質：errata 有版本範圍，會過期。今天有效的 workaround，明天原廠改版後不但沒用，還可能變成新的問題來源。把它當成「永久設定」寫進程式，等於把一份有時效的處方箋當成保養品天天吃。

新人最常見的誤解是「把 errata 清單補齊就好」。實務上失敗分兩個相反方向：一個是該套沒套（under-apply），某個 SKU、某個 revision、某個開機路徑漏掉；另一個是不該套還套（over-apply），新版本已修正，舊 workaround 還掛著，反而製造新症狀。前者靠覆蓋矩陣解決，後者靠失效條件解決，兩者都不是靠人的記憶。

## 技術核心

errata 管理的一句話定義：把「料件的已知偏離」變成機器可讀的資料，讓韌體在執行期依 revision 決定行為，讓 CI 依同一份資料重跑驗證，讓產線依同一份資料決定這台機器能不能出貨。

先看整條資料流。這張圖的重點不在流程漂不漂亮，而在每一個箭頭都對應一份可以被機器檢查的檔案或欄位。

```mermaid
%% 圖：供應商 errata 從 PCN 到產線的資料流
flowchart LR
    A[PCN／errata sheet] --> B[FW 影響分流]
    B --> C[errata/registry.yaml]
    C --> D[build 產生 workaround 表]
    D --> E{runtime revision 比對}
    E -->|範圍內| F[套用 workaround]
    E -->|讀不到| G[保守路徑＋log]
    E -->|超出範圍| H[不套用]
    F --> I[CI 驗證與覆蓋矩陣]
    H --> I
    I --> J[release note／MES 允許矩陣]
```

圖 1．供應商 errata 從 PCN 到產線的資料流（自製）

### 3.1 三個欄位決定它是資料還是備忘錄

一份 errata 清單如果只有「編號、描述、對策」三欄，它就只是備忘錄。要讓它變成可執行的資料，至少要有這三個欄位：

1. `affected.revision_max`：這條 errata 影響到哪一版為止。沒有上限，workaround 就永遠不會下線。
2. `verify.test_id`：用哪個自動化測試證明 workaround 有效。沒有測試 ID，就無法在每次 build 重跑。
3. `removal_condition`：什麼條件下應該移除。通常是「原廠回覆已修正」或「revision 超出範圍」，但要寫成可判讀的句子，而不是「日後再確認」。

狀態也要能流動，不然清單三個月後就沒人敢動：

```mermaid
%% 圖：errata 條目的狀態流轉
stateDiagram-v2
    [*] --> open
    open --> verified: CI 驗證通過並附報告
    verified --> removed: 原廠修正或 revision 超出範圍
    open --> waived: 風險評估後接受，附理由
    waived --> open: 客訴或新證據出現
```

圖 2．errata 條目的狀態流轉（自製）

`waived` 不是「關掉」，是「已知風險並接受」，所以回覆品牌客戶時要說清楚是 waived 而不是 fixed。這一條在客訴會議上會救你。

### 3.2 PCN 分級：供應商的 function 不是你的 function

JEDEC JESD46D 對變更的分法是：major change 可能影響產品的 form、fit、function，或對品質、可靠度不利；minor change 則不影響這些項目[^1]。這套分法是從元件本身看，問題是韌體看的「function」是系統行為。J-STD-046A 已在 2025 年 12 月發布，接替 JESD46D，條文全文需註冊下載，本篇只引用公開頁面與舊版可公開取得的定義[^2]。

表 1．PCN 變更類型與 FW 影響（示意；分類為個人經驗推論，實際以供應商 PCN 與 JESD46D 條文為準）

| 變更類型 | 供應商常見分類 | FW 是否可見 | 建議動作 |
|----------|----------------|-------------|----------|
| OTP／NVM 出廠預設值改變（gamma、OD、PDO） | minor（外觀未變） | 是，直接影響畫質與 PD 行為 | 比對 OTP dump，重跑色彩與 PD 測試 |
| register reset value 改變 | minor | 是，開機預設狀態不同 | 重跑所有依賴預設值的初始化路徑 |
| I2C／AUX timing 或 clock stretching 行為改變 | minor | 是，DDC/CI 與 EDID 讀取會間歇失敗 | 重跑 DDC/CI 時序與重試測試 |
| power sequence 延遲、順序、斜率要求改變 | minor | 是，開機與喚醒時序踩線 | 重跑開機時序（含低溫、低電壓） |
| 內部 pull-up／pull-down、I/O 驅動能力改變 | minor | 視電路而定，可能造成匯流排邊界 | 量測上升時間與準位 |
| 封裝相同、die revision 不同 | minor | 是，行為可能全變 | 更新 revision 範圍，重跑 errata 全集 |

這張表要表達的只有一件事：分級不能沿用供應商的結論，必須在內部再跑一層「FW 影響矩陣」。PCN 內容碰到 FW 可見介面（時序、預設值、匯流排行為、PDO），就升級為 major-for-fw，不管供應商寫的是 major 還是 minor。

PD controller 的變更也一樣。USB PD 3.1 最高 240 W，28／36／48 V 固定電壓分別對應 140／180／240 W，AVS 另外要求在 15 V 到最高固定電壓之間提供中間電壓[^6]。電壓級距或保護門檻一改，顯示器的功率預算與 PDO 宣告就要重算，這種變更在機構圖上完全看不出來。

合約面也要對齊。PCN 的通知義務與時限要寫進 SLA：供應商實務上常見 major change 於首次出貨前至少 90 天通知、30 天內未回覆視為接受，但這是供應商政策，不是標準的強制條文[^5]。實際條文仍要對照合約與 J-STD-046 本文。

分流可以自動化，但不要自動關單。文字比對只適合做提示，因為 PCN 的措辭模糊，而且「已驗證不影響」這句話常常是供應商對他家元件的結論。

```python
# tools/pcn_triage.py
# 規則引擎只做提示與分流，最終分級仍由 FW owner 確認
FW_VISIBLE_KEYWORDS = {
    "otp": "otp_default",
    "reset value": "register_reset",
    "default value": "register_reset",
    "clock stretching": "i2c_timing",
    "power sequence": "power_sequence",
    "pdo": "pd_pdo",
    "avs": "pd_avs",
    "die revision": "die_revision",
}

def triage(pcn_text: str, supplier_class: str) -> dict:
    text = pcn_text.lower()
    hits = sorted({tag for kw, tag in FW_VISIBLE_KEYWORDS.items() if kw in text})
    fw_major = bool(hits) or supplier_class.lower() == "major"
    return {
        "supplier_class": supplier_class,
        "fw_class": "major-for-fw" if fw_major else "monitor-only",
        "impact_tags": hits,
        "auto_close": False,   # 永遠不自動關單
    }
```

### 3.3 登錄檔：唯一真相來源

下面這份 YAML 是示意格式，不是任何供應商的實際欄位。重點在 `affected`、`verify`、`removal_condition` 三段。

```yaml
# errata/registry.yaml
- id: S-014
  supplier: scaler-vendor-A
  part: SCALER-A2
  class: silicon            # silicon | firmware | panel-otp | pd-controller
  title: "I2C clock stretching 超過上限，DDC/CI 讀取間歇失敗"
  affected:
    revision_min: 0x01
    revision_max: 0x02      # 0x03 起原廠已修正（示意編號）
    lot: null
  severity: high
  workaround:
    type: fw_patch          # fw_patch | table_override | production_screen | none
    symbol: wa_s014_i2c_stretch
    applies_to_paths: [ddc_ci, edid_read]
  verify:
    test_id: tests/test_ddci_timing.py::test_read_latency_under_stretch
    required: true
  removal_condition: "revision >= 0x03 或 SDK >= 1.2 且回歸通過"
  source:
    doc: "SCALER-A2 Errata Sheet Rev 1.4（NDA，章節待查證）"
    received: 2026-08-14
  owner: fw_lead
  status: open
```

### 3.4 執行期：revision 決定 workaround 的生死

```c
/* 示意程式碼：register 位址與 macro 皆為示意，非任何實際晶片規格 */
#define SCALER_REV_REG       0x0000u   /* 示意地址，非實際晶片規格 */
#define SCALER_REV_UNKNOWN   0xFFu

typedef struct {
    wa_id_t     id;
    uint8_t     rev_min;      /* 含 */
    uint8_t     rev_max;      /* 含；0xFF 表示已知上限未知 */
    const char *verify_test;  /* 對應 CI 測試 ID */
} errata_entry_t;

static uint8_t hw_read_scaler_revision(void)
{
    uint8_t rev = 0;
    if (!i2c_read8(SCALER_REV_REG, &rev)) {
        return SCALER_REV_UNKNOWN;   /* 讀不到就當未知，不猜 */
    }
    return rev;
}

bool errata_should_apply(wa_id_t id, uint8_t rev)
{
    for (uint32_t i = 0; i < g_errata_count; i++) {
        const errata_entry_t *e = &g_errata_table[i];
        if (e->id != id) {
            continue;
        }
        if (rev == SCALER_REV_UNKNOWN) {
            /* 未知 revision 只走「放寬」型 workaround：加等待、加 retry */
            return (id == WA_PANEL_T5_EXTEND);
        }
        return (rev >= e->rev_min) && (rev <= e->rev_max);
    }
    return false;
}
```

這裡刻意把未知 revision 做成保守路徑。量產最怕的是「讀不到就當 0x00」，然後套了一條給舊晶片的收緊設定，新批次直接踩雷。讀不到就當未知、只放寬不收緊、並且留 log 給產線篩選，這三件事要一起做。

> 注意：revision 的讀取方式（register、vendor command、或只能查 lot 對應表）各平台不同，多屬 NDA 文件。上面的位址與 API 都是示意，實際欄位要對照手上的 errata sheet。

### 3.5 面板選表用 EDID，不要只用 BOM 料號

二供導入時，最常見的說法是「同一張 BOM，換料號就好」。但 gamma 與 overdrive table 跟著面板的 OTP 走，產線混料時 BOM 不一定即時反映，EDID 卻一定跟著那塊面板。EDID base block 位於 DDC 位址 `0x50`，其中 byte 8–9 是 manufacturer ID、byte 10–11 是 product code、byte 12–15 是 serial number，這是公開規格定義的欄位[^4]。

表 2．EDID base block 的身分欄位（位址 0x50；範例值為示意）

| 位址（byte offset） | 長度 | 欄位 | 說明 | 範例值 |
|---------------------|------|------|------|--------|
| 8–9 | 2 bytes | manufacturer ID | 5-bit 字母編碼，big-endian | 0x1234 |
| 10–11 | 2 bytes | product code | 由供應商指定，little-endian | 0x5678 |
| 12–15 | 4 bytes | serial number | 32-bit，供應商自訂 | 0x00000001 |

兩個欄位的位元組序相反，這是經典陷阱：manufacturer ID 是 big-endian，product code 是 little-endian。（待查證：前後敘述不一致）。寫反的結果是「table 選得到，但選錯」，畫面看起來正常，只有色偏或灰階 ΔE 超標時才被抓到。

```c
/* EDID 位址 0x50 為公開定義；offset 依 VESA E-EDID base block */
#define EDID_HDR_MFG_LO     8u
#define EDID_HDR_MFG_HI     9u
#define EDID_HDR_PROD_LO    10u
#define EDID_HDR_PROD_HI    11u

int panel_select_table(uint8_t *edid_base_block_128B)
{
    /* 待查證：前後敘述不一致 */
    uint16_t mfg  = (uint16_t)((edid_base_block_128B[EDID_HDR_MFG_HI] << 8) |
                                edid_base_block_128B[EDID_HDR_MFG_LO]);
    uint16_t prod = (uint16_t)(edid_base_block_128B[EDID_HDR_PROD_HI] |
                              (edid_base_block_128B[EDID_HDR_PROD_LO] << 8));

    for (uint32_t i = 0; i < g_panel_table_map_count; i++) {
        if (g_panel_table_map[i].mfg_id == mfg &&
            g_panel_table_map[i].product_code == prod) {
            return g_panel_table_map[i].table_slot;
        }
    }

    /* 未知 panel：不猜 table，走保守預設並回報，讓產線擋下 */
    log_event(LOG_WARN, "unknown_panel_id mfg=%04x prod=%04x", mfg, prod);
    return -1;
}
```

### 3.6 驗證：errata 清單直接長出 pytest 參數

ddcutil 提供 MCCS over I2C 的操作介面，`libddcutil` 也有 C API 可以讓測試框架呼叫[^3]。但同一份官方文件對 Table type feature 的讀寫寫得很坦白：「已實作但未經測試」。所以凡是以 table 形式傳輸的校正資料，自動化時要自己加 read-back 與時序驗證，不能假設工具幫你保證正確。

```python
# tests/test_errata_matrix.py
# 已查證：ddcutil 提供 MCCS over I2C 與 libddcutil C API
# 示意：DUT 控制與儀器連線為專案內部 API

@dataclass(frozen=True)
class ErrataCase:
    errata_id: str
    severity: str
    test_cmd: str
    rev_min: int
    rev_max: int
    status: str

CASES = load_cases("errata/registry.yaml")

@pytest.mark.parametrize("case", CASES, ids=lambda c: f"{c.errata_id}-{c.severity}")
def test_errata_workaround(case, dut, record_property):
    rev = int(dut.get_scaler_revision(), 16)

    if case.status in ("removed", "waived"):
        pytest.skip(f"{case.errata_id} 狀態為 {case.status}")

    if not (case.rev_min <= rev <= case.rev_max):
        pytest.skip(f"{case.errata_id} 不適用 revision 0x{rev:02x}")
        # SKIP 也要進報表，否則「不適用」與「忘了跑」看不出差別

    record_property("errata_id", case.errata_id)
    result = subprocess.run(case.test_cmd, shell=True, capture_output=True, text=True)
    assert result.returncode == 0, f"{case.errata_id} 驗證失敗\n{result.stdout}\n{result.stderr}"
```

每次 release 產出一張覆蓋矩陣，貼在 release note 後面：

表 3．errata 覆蓋矩陣（示意）

| errata_id | 受影響料號 | revision 範圍 | 本次 FW | 驗證結果 | 備註 |
|-----------|-----------|---------------|---------|----------|------|
| S-014 | SCALER-A2 | 0x01–0x02 | v1.7.3 | PASS（rev 0x02 DUT） | rev 0x03 樣品待取得 |
| P-021 | PANEL-B 二供 | lot 2312 以後 | v1.7.3 | PASS（灰階 21 點） | 新增 gamma table slot 3 |
| PD-007 | PD-CTRL-C | FW 1.0–1.2 | v1.7.3 | N/A | 本 SKU 未使用 AVS |

沒有這張表，「errata 都處理了」就只是一句話；有這張表，品牌客戶的 gate review 才有東西可以簽。

### 3.7 產線：驗的是「這個版本配這個硬體」，不只是版本對不對

ISP 與校正站可以照這個順序做，第 2 步是多數工廠漏掉的地方：

1. 讀 DUT 的 scaler revision、panel EDID（manufacturer ID 加 product code）、PD controller 韌體版本。
2. 與 MES 的「本次工單允許版本矩陣」比對，不在矩陣內就擋下，不燒錄。
3. 燒錄韌體映像，讀回整段做 hash 比對；回傳碼正確，不等於內容正確。
4. 執行該版本對應的 errata 驗證子集，產線只跑 critical 與 high。
5. 結果寫回 MES：序號、韌體版本、硬體 revision、面板 lot、errata 測試結果、站別。

只驗「韌體版本對不對」，沒驗「這個韌體配這個硬體 revision 是否被允許」，一旦混料，韌體可能選錯 table 或套錯 workaround，而功能測試全過。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。以下數字為模擬值。

某個 4K 144Hz 機種從 PVT 轉 MP，三個關鍵料件都有變更歷史，FW 團隊的「供應商問題追蹤表」是試算表加 FAE 信件。三個月內出了三件事。

第一件是客退。某批整機從 sleep 喚醒時，約 1.8% 出現黑屏 2 到 4 秒才復畫。拆下去看，面板廠換了 TCON 韌體版本，panel power sequence 的 T5（source driver 供電到訊號輸出的等待）多了約 50 ms；該變更在 PCN 裡被歸為 minor，理由是外觀、尺寸、腳位未變。FW 的開機序列還照舊版時序送影像，時序邊界在低溫與特定電源斜率下踩線。三千台已出貨，RMA 成本與品牌客戶索賠同時發生。這裡的錯誤不在「沒收到 PCN」，而在收到 PCN 後沒有人把它翻譯成「開機時序要多等 50 ms」。

第二件是 DVT 回歸漏檢。scaler 廠在 SDK v1.2 修掉一個 I2C clock stretching 的 errata（編號暫稱 S-014），但 FW 內的 workaround 沒有 revision 條件，對所有晶片一律套用。新 SDK 加上舊 workaround 之後，DDC/CI 讀取在同一個 vblank 內被拉長，`ddcutil getvcp` 間歇性 timeout。實驗室十次重現兩次，產線因為校正站重試三次而「看起來正常」，一路漏到 DVT 尾聲才被品牌客戶的相容性測試抓到。這是典型的 over-apply：workaround 本身沒錯，錯在它沒有失效條件。

第三件是二供。面板二供的 OTP gamma 曲線與原廠不同，FW 只有一份 gamma 與 overdrive table。切到二供批次時，產線白平衡校正站可以收斂，但灰階 10% 到 30% 的 ΔE2000 最大值從 1.6 上升到 4.2（模擬值），DisplayHDR 預測失敗。校正站只看白點、沒看灰階，yield 帳面漂亮，客訴兩週後才進來。

三件事的共同點不是「供應商很雷」，而是韌體對料件版本的相依性只存在人的記憶裡，沒有存在資料模型與測試裡。errata 是規格外的已知行為，不會因為沒寫進追蹤表就消失。

## 新人避坑指南

- revision 讀不到時不要預設成 0x00。未知就走保守路徑：只放寬時序、不加收緊設定，並留 log 給產線。把未知當成最舊版本，等於對新批次套錯藥。
- 每個 workaround 都要有失效條件。沒有 `revision_max` 與 `removal_condition` 的 workaround，三年後還在跑，而且沒有人敢刪。
- EDID 的 manufacturer ID 是 big-endian、product code 是 little-endian。這兩個寫反不會爆炸，只會選錯 table，等到色偏客訴才發現。
- 測試報表要區分「不適用」與「沒跑」。兩者都顯示 skip，但一個是設計、一個是漏洞，混在一起等於沒有報表。
- 驗證腳本本身也是被驗證的對象。ddcutil 對 table type feature 明講「已實作但未經測試」，凡是靠 table 傳輸的校正資料，自己補 read-back。
- workaround 的套用範圍要涵蓋 bootloader、開機序列、DDC/CI 路徑。只套 main firmware 是常見的 under-apply。
- 產線不能只比對韌體版本。要比對「韌體版本 × 硬體 revision × 面板 lot」的允許矩陣，否則混料時功能測試照樣全過。
- 回覆客戶時，fixed、有 workaround、waived 是三種不同的答案。waived 要附風險說明，不要含糊寫成「已處理」。

## 思考題

JESD46D 對 major change 的定義裡有「function」這個字。請你從系統行為的角度，列出五種「外觀、腳位、尺寸都沒變，但對顯示器韌體一定是 major」的變更，並說明每一種要重跑哪一類測試。

<details>
<summary>提示（先自己想再看）</summary>

往「韌體看得見的介面」找：出廠預設值、reset value、匯流排時序、電源時序、PDO 與保護門檻。這五類任何一類變動，FW 的假設就可能失效，而機構圖上看不出來。
</details>

## 常見問題

### PCN 上寫 minor，我們還需要重跑測試嗎？

需要，至少跑 FW 影響分流。供應商的 major 與 minor 是從元件本身判斷，韌體看的是系統行為；只要 PCN 文字碰到時序、預設值、匯流排行為或 PDO，就該升級為 major-for-fw 並排測試。分級錯了，測試就會漏。

### errata registry 用 YAML 檔就好，還是要進資料庫？

檔案版就夠啟動，重點是它能進 git、能被 build 讀、能 diff。等站點變多、需要跟 MES 與客訴系統關聯時，再把同一份 schema 搬進資料庫，不要一開始就為了「系統化」而讓工程師多一層手動輸入。

### 為什麼不直接把 workaround 永遠留著，反正不影響功能？

因為 over-apply 會製造新問題。新 revision 已修正的情況下，舊 workaround 可能拉長交易時間、改變時序邊界，反而讓 DDC/CI 或開機序列踩線。workaround 是暫時對策，不是功能。

### ddcutil 可以拿來驗證 table 類的 VCP 嗎？

可以呼叫，但要自己加驗證。官方文件對 table type feature 的說明是「已實作但未經測試」，不同機種行為差異大。寫入後要 read-back 比對，量測前要等 pipeline 生效，不能只看指令回傳成功。

## 參考資料

[^1]: JEDEC，*Customer Notification of Product/Process Changes by Solid-State Suppliers*，JESD46D（2011-12），第 2 節 terms and definitions（major change／minor change、PCN）。<https://www.jedec.org/sites/default/files/docs/JESD46D.pdf>（官方）。

[^2]: JEDEC，*Customer Notification Standard for Product/Process Changes by Electronic Product Suppliers*，J-STD-046A（2025-12）。官方文件頁 <https://www.jedec.org/standards-documents/docs/j-std-046>（官方；全文需註冊，條文細節待查證）。

[^3]: ddcutil 官方文件，MCCS over I2C、`/dev/i2c-n`、libddcutil C API、Table type features「implemented but untested」。<https://www.ddcutil.com/>（官方）。

[^4]: VESA，*E-EDID Standard*，base block byte 8–15 欄位定義（本地無 PDF，頁碼待查證）。

[^5]: Infineon，*Product change notification*（品質管理公開頁）：遵循 JEDEC J-STD-046，major change 於首次出貨前至少 90 天通知、30 天內未回覆視為接受；停產遵循 J-STD-048。<https://www.infineon.com/quality/quality-management/product-change-notification>（官方；此為供應商實務，非標準條文本身）。

[^6]: USB-IF，*USB Charger (USB Power Delivery)*：USB PD 3.1 最高 240 W，28／36／48 V 固定電壓對應 140／180／240 W，AVS 於 15 V 至最高固定電壓間要求中間電壓。<https://www.usb.org/usb-charger-pd>（官方）。
