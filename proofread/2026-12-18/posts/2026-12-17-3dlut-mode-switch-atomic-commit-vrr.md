---
title: "3D LUT 模式切換怎麼不閃色：VRR 下的 atomic commit 與雙緩衝實戰"
date: 2026-12-17
tags: [3D LUT, VRR, 色彩管理, Scaler, DVT]
level: intermediate
prerequisites: ["顯示器色彩管線基本概念（degamma/CTM/gamma）", "vblank 與掃描輸出基本概念"]
series: "從零成為顯示器架構師"
topic_track: B
roadmap_stage: practitioner
sources_checked: 2026-12-17
---

## 前置知識

想像你在換一台投影機的色彩設定檔。投影機內部有三段處理：先把輸入訊號做反 gamma（degamma），再做色彩矩陣轉換（CTM），最後做 gamma 或 3D LUT 輸出校正。這三段如果不是同一時間換好，畫面就會出現「半套新設定、半套舊設定」的怪色。

在顯示器 Scaler 裡，這三段通常各自有一組查表資料。當你從 sRGB 切到 DCI-P3 或 HDR10（PQ）[^4]時，韌體要把新資料寫進硬體。問題是：掃描引擎（scanout）正在一行一行讀取這些表來輸出畫面。若寫入過程被打斷，讀到的可能是新舊混搭，單幀就會偏色。

VRR（可變更新率）讓情況更麻煩。傳統固定 60 Hz 時，vblank（垂直消隱）間隔大致固定，韌體可以用「等一段固定時間」當作同步點。VRR 開啟後，畫面更新率會在裝置支援範圍內浮動，vblank 間隔不再固定。這時候「sleep 20 ms 再切換」這種做法很容易踩雷：太早切，掃描引擎還在讀舊幀；太晚切，來源端已送出新色彩空間內容，顯示端卻還套舊 gamma。

Linux kernel DRM/KMS 的 atomic commit 模型提供一個思路：把一組相關更新當成原子操作提交，並在硬體邊界（例如 vblank）生效。DRM 文件說明提交 atomic modeset update 要走 `atomic_commit` 這個 hook，核心會保證 `atomic_check` 已成功且中間狀態未被改變；對不需要 modeset 的更新，也要避免阻塞呼叫者[^1]。這個概念可以對應到 Scaler 韌體的 LUT/CTM 切換設計。

<!-- figspec
id: fig-1
section: 前置知識
type: 方塊圖
show: degamma 1D LUT；3x3 CTM；gamma／3D LUT；掃描引擎（scanout）；VRR 下 vblank 間隔浮動；固定 sleep 20 ms 失效。待查證：1D 與 3x3 不在本節正文；sleep 20 ms 與本節一致，數字未改
error: 三段沒有同時切換，掃描引擎讀到「新 degamma＋舊 CTM＋舊 gamma」的混合狀態。待查證：這組新舊搭配不在本節正文
caption: 圖 1．三段色彩管線要在同一個 vblank 邊界一起換，VRR 讓固定延遲失效
source: [^1]
-->

![圖 1．三段色彩管線與 vblank 切換點](/monitor-fw-blog/assets/img/posts/2026-12-17-3dlut-mode-switch-atomic-commit-vrr/fig-1.svg)

待查證：fig-1 show 寫了 degamma 1D LUT 與 3x3 CTM，本節正文只寫 degamma、色彩矩陣（CTM）、gamma 或 3D LUT。error 寫的「新 degamma＋舊 CTM＋舊 gamma」也沒有出現在本節，本節只寫半套新設定、半套舊設定。sleep 20 ms 與本節「sleep 20 ms 再切換」一致。數字未改。

## 技術核心

### 定義、讀取或握手流程

模式切換的核心目標是：讓 degamma、CTM、gamma（或 3D LUT）三段在同一個硬體切換點生效，避免掃描引擎讀到混合狀態。圖 2 用流程方式描述概念步驟。

<!-- figspec
id: fig-2
section: 技術核心
type: 流程圖
show: 使用者選擇新色彩模式；組裝新 LUT/CTM 組合並計算 CRC；寫入 shadow bank（非 active）；arm commit 等待 vblank 邊界；切換 active bank 完成模式切換
error: CRC 不符或組合不一致 → 拒絕提交並保留現行組合；硬體 commit 失敗 → 不切換 active bank、清錯誤旗標
caption: 圖 2．double buffer 加單一 commit 的模式切換流程，含兩條失敗回退路徑
source: [^1]
-->

![圖 2．模式切換的 atomic commit 流程](/monitor-fw-blog/assets/img/posts/2026-12-17-3dlut-mode-switch-atomic-commit-vrr/fig-2.svg)

DRM/KMS 的 color management 把 degamma LUT、CTM、gamma LUT 當成獨立屬性，並提供 `degamma_lut_size`、`gamma_lut_size`、`ctm` 是否存在等能力描述[^2][^3]。這代表上層可以單獨更新其中一項，但韌體若沒有在提交前檢查「三段組合是否對應同一模式」，仍可能出現數值合法但組合錯誤的情況（例如 HDR10 PQ 模式誤套 sRGB gamma）。

### 整塊地圖：double-buffer 與 commit 點

建議的硬體/韌體結構是 double buffer：至少兩組 bank（A/B）。掃描引擎永遠只讀 active bank；CPU 或 DMA 把新資料完整寫入非 active bank，寫完後再用單一 commit 動作切換。這樣可以避免「寫到一半被掃描引擎讀走」的問題。

| 項目 | 說明 | 範例（示意） |
|---|---|---|
| Bank 選擇暫存器 | 指示目前 active bank | `REG_LUT_BANK_SEL`（示意位址 `0xC100`，bit0：0=A、1=B） |
| Commit 觸發暫存器 | arm 下一個 vblank 的切換 | `REG_LUT_COMMIT`（示意位址 `0xC104`，bit0：1=arm） |
| Commit 狀態暫存器 | pending / error 狀態 | `REG_LUT_STATUS`（示意位址 `0xC108`，bit0：pending、bit1：error） |
| Degamma bank A/B 基址 | 1D LUT 儲存區 | `REG_DEGAMMA_BASE_A=0xD000`、`REG_DEGAMMA_BASE_B=0xD400`（示意） |
| CTM bank A/B 基址 | 3x3 矩陣儲存區 | `REG_CTM_BASE_A=0xD800`、`REG_CTM_BASE_B=0xD900`（示意） |
| Gamma bank A/B 基址 | gamma/3D LUT 儲存區 | `REG_GAMMA_BASE_A=0xE000`、`REG_GAMMA_BASE_B=0xE800`（示意） |

> **注意**：上表中的暫存器位址與名稱為示意，非實際晶片規格。實際設計必須對照目標 Scaler SoC 的公開 datasheet 或 SDK 文件；若文件受 NDA 限制，僅能依公開資訊討論架構原則。

### 示意程式碼：shadow bank + vblank commit + fallback

以下程式碼用來說明設計流程，不代表任何真實晶片暫存器行為。非公開 datasheet 的位址與 Macro 一律標示示意。

```c
/* 示意位址，非實際晶片規格 */
#define REG_LUT_BANK_SEL      0xC100u
#define REG_LUT_COMMIT        0xC104u
#define REG_LUT_STATUS        0xC108u
#define REG_DEGAMMA_BASE_A    0xD000u
#define REG_DEGAMMA_BASE_B    0xD400u
#define REG_CTM_BASE_A        0xD800u
#define REG_CTM_BASE_B        0xD900u
#define REG_GAMMA_BASE_A      0xE000u
#define REG_GAMMA_BASE_B      0xE800u

#define LUT_1D_ENTRIES        256u
#define CTM_3X3_ENTRIES       9u

typedef enum {
    COLOR_MODE_SRGB = 0,
    COLOR_MODE_DCI_P3,
    COLOR_MODE_HDR10_PQ,
    COLOR_MODE_MAX
} color_mode_t;

typedef struct {
    uint16_t degamma[LUT_1D_ENTRIES]; /* 示意：16-bit entry */
    int32_t  ctm[CTM_3X3_ENTRIES];    /* 示意：signed fixed-point */
    uint16_t gamma[LUT_1D_ENTRIES];   /* 示意：16-bit entry */
    uint32_t crc32;                   /* 對三段內容計算的完整性檢查值 */
} color_lut_set_t;

typedef struct {
    color_lut_set_t bank[2];
    uint8_t active_bank;   /* 0 or 1 */
    uint8_t pending_bank;  /* 0 or 1 */
    uint8_t commit_armed;
    color_mode_t active_mode;
} color_pipe_t;

static color_pipe_t g_color_pipe;

/* 示意：CRC32 函式由專案既有函式庫提供 */
extern uint32_t calc_crc32(const void *data, uint32_t len);
/* 示意 Macro，非實際晶片規格 */
extern void Scaler_Write_Register_Byte(uint16_t addr, uint8_t val);
extern void Scaler_Write_Register_Burst(uint16_t addr, const void *buf, uint32_t len);
extern uint8_t Scaler_Read_Register_Byte(uint16_t addr);

static uint32_t lut_set_crc(const color_lut_set_t *set)
{
    /* CRC 覆蓋三段 LUT/CTM，避免混合狀態被視為有效 */
    return calc_crc32(set, (uint32_t)offsetof(color_lut_set_t, crc32));
}

static bool lut_set_is_coherent(const color_lut_set_t *set, color_mode_t mode)
{
    if (set == NULL || mode >= COLOR_MODE_MAX) {
        return false;
    }
    if (set->crc32 != lut_set_crc(set)) {
        return false; /* 資料損壞或寫入不完整 */
    }
    /*
     * 模式一致性檢查（示意）：
     * - HDR10 PQ 模式不應套用 sRGB gamma 表
     * - sRGB 模式不應套用 HDR PQ EOTF 參數
     * 實際判斷可用 mode tag + profile id；此處以 mode 參數代表上層已選定組合。
     */
    (void)mode;
    return true;
}

static void write_lut_bank(uint8_t bank, const color_lut_set_t *set)
{
    uint16_t degamma_base = (bank == 0u) ? REG_DEGAMMA_BASE_A : REG_DEGAMMA_BASE_B;
    uint16_t ctm_base     = (bank == 0u) ? REG_CTM_BASE_A     : REG_CTM_BASE_B;
    uint16_t gamma_base   = (bank == 0u) ? REG_GAMMA_BASE_A   : REG_GAMMA_BASE_B;

    /* 只寫入非 active bank，避免掃描引擎讀到半更新資料 */
    Scaler_Write_Register_Burst(degamma_base, set->degamma, sizeof(set->degamma));
    Scaler_Write_Register_Burst(ctm_base, set->ctm, sizeof(set->ctm));
    Scaler_Write_Register_Burst(gamma_base, set->gamma, sizeof(set->gamma));
}

bool color_mode_commit_at_vblank(color_mode_t new_mode, const color_lut_set_t *new_set)
{
    uint8_t next_bank;
    uint8_t status;

    if (new_set == NULL || new_mode >= COLOR_MODE_MAX) {
        return false;
    }
    if (!lut_set_is_coherent(new_set, new_mode)) {
        /* 不提交不一致的組合；保留 active bank */
        return false;
    }
    if (g_color_pipe.commit_armed) {
        /* 前一次 commit 尚未完成，避免佇列覆蓋造成不確定狀態 */
        return false;
    }

    next_bank = (g_color_pipe.active_bank == 0u) ? 1u : 0u;
    g_color_pipe.bank[next_bank] = *new_set;
    g_color_pipe.bank[next_bank].crc32 = lut_set_crc(&g_color_pipe.bank[next_bank]);

    /* 先完整寫入 shadow bank，再 arm vblank commit */
    write_lut_bank(next_bank, &g_color_pipe.bank[next_bank]);

    g_color_pipe.pending_bank = next_bank;
    g_color_pipe.commit_armed = 1u;

    /*
     * 示意：寫入 commit 暫存器後，硬體在下一個 vblank 邊界原子切換
     * degamma/CTM/gamma 三段的 bank 選擇。實際暫存器語意需對照晶片 datasheet。
     */
    Scaler_Write_Register_Byte(REG_LUT_COMMIT, 0x01u);

    /* VRR 下不可用固定 sleep 取代狀態確認 */
    status = Scaler_Read_Register_Byte(REG_LUT_STATUS);
    if ((status & 0x02u) != 0u) {
        /* commit error：不切換 active_bank，保留舊組合 */
        g_color_pipe.commit_armed = 0u;
        Scaler_Write_Register_Byte(REG_LUT_STATUS, 0x02u); /* clear error, 示意 */
        return false;
    }

    return true;
}

/* 在 vblank ISR 中呼叫（示意） */
void color_vblank_isr(void)
{
    uint8_t status = Scaler_Read_Register_Byte(REG_LUT_STATUS); /* 示意 */
    if (g_color_pipe.commit_armed && ((status & 0x01u) == 0u)) {
        /* 硬體已完成 bank swap */
        g_color_pipe.active_bank = g_color_pipe.pending_bank;
        g_color_pipe.commit_armed = 0u;
    }
}
```

這段示意程式碼要傳達的重點是：先把三段資料寫進 shadow bank，再用單一 commit 動作切換；commit 失敗時不要切換 active bank，讓顯示管線繼續用舊組合輸出。DRM 文件也提到，驅動即使遇到硬體錯誤導致 `-EIO`，仍必須確保 display pipe 至少維持運作，避免上層因 pageflip 停止而崩潰[^1]。這個原則可以對應到 monitor Scaler 韌體：色彩 LUT commit 失敗時，寧可維持舊色彩，也不要讓畫面黑屏或凍結。

> **待查證**：目標 Scaler SoC 是否真的有三段獨立 bank 與單一 commit 暫存器，需要查該晶片的公開 datasheet 或 SDK；多數廠商文件可能需要 NDA。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某品牌 27 吋 4K 160 Hz Mini-LED 電競顯示器在 DVT 階段進入 VESA Adaptive-Sync 相容性預測試。產品支援 sRGB、DCI-P3、HDR10（PQ）三種色彩模式，Scaler 內部以 degamma 1D LUT、3x3 CTM、gamma/3D LUT 三段管線處理色彩。韌體在模式切換時，會把新 LUT 寫入同一組暫存器並在下一個 vblank 生效。

客訴（情境模擬）：在 VRR 啟用、畫面更新率於 48–160 Hz 間波動時，使用者從 HDR10 切到 sRGB，畫面會出現 1–2 幀的紫綠偏色閃爍；少數情況下切換後整個畫面偏暗，必須重新切換模式才恢復。認證實驗室回報：模式切換瞬間量測到的白點 xy 偏移超出預期，且問題只在 VRR 開啟時穩定重現。

量測現象（情境模擬）：以高速色度計擷取模式切換前後數幀，發現第一幀的色度座標落在「新 degamma + 舊 CTM + 舊 gamma」的混合結果區間，第二幀才恢復正常。這代表三段並沒有在同一個掃描邊界一起切換。待查證：fig-3 show 寫韌體分三次寫入，本節寫的是寫入同一組暫存器，以及上一句的混合狀態。沒有改成同一種說法。

協定層與時序分析：VRR 讓 vblank 間隔不固定，原本用固定延遲（例如寫完後 sleep 20 ms）等待切換的做法會失準。寫入太早時，掃描引擎可能讀到半更新資料；寫入太晚時，來源端可能已送出新色彩空間內容，但顯示端仍套用舊 gamma，造成亮度與色調錯誤。加上缺少 double buffer，硬體沒有「寫入中 bank」與「讀取中 bank」的分離，混合狀態幾乎不可避免。

<!-- figspec
id: fig-3
section: 真實血淚案例
type: 時序圖
show: VRR 啟用、vblank 間隔在 48–160 Hz 間浮動；韌體分三次寫入 degamma／CTM／gamma；掃描引擎在寫入途中讀取；第一幀混合狀態、第二幀恢復。待查證：本節正文沒有寫分三次，數字未改
error: 1–2 幀紫綠偏色或整幀偏暗；模式切換瞬間白點 xy 偏移超出預期
caption: 圖 3．VRR 下三段分開寫入，掃描引擎讀到混合狀態的那一幀
source: [^1]
-->

![圖 3．VRR 下模式切換失敗的時序](/monitor-fw-blog/assets/img/posts/2026-12-17-3dlut-mode-switch-atomic-commit-vrr/fig-3.svg)

## 新人避坑指南

### 看懂關鍵暫存器或訊號線

- `REG_LUT_BANK_SEL`（示意）：決定掃描引擎讀哪一組 bank。切換前一定要確認寫入的是非 active bank。
- `REG_LUT_COMMIT`（示意）：arm commit 的觸發位元。寫入後要等硬體在 vblank 邊界完成切換，不要用固定 sleep 取代。待查證：fig-4 show 寫了固定 sleep 20 ms，也寫了分三次獨立切換，本節沒有這兩個寫法。數字未改。
- `REG_LUT_STATUS`（示意）：用來確認 pending 與 error。commit 失敗時要清錯誤旗標並保留舊 bank。
- 訊號線/時序面：vblank、vsync、scanout enable。VRR 下這些邊界的間隔會變，設計上要以硬體狀態或 ISR 回報為準。

<!-- figspec
id: fig-4
section: 新人避坑指南
type: 對照圖
show: 正確做法：寫 shadow bank → 單一 commit → vblank 切 active；錯誤做法：直接覆寫 active bank、固定 sleep 20 ms 等 vblank、分三次獨立切換。待查證：本節正文沒有寫 20 ms，也沒有寫分三次，數字未改
error: 錯誤做法造成的混合狀態與 commit 失敗未回退
caption: 圖 4．正確與錯誤的模式切換寫法對照
source: [^1]
-->

![圖 4．正確與錯誤的模式切換寫法對照](/monitor-fw-blog/assets/img/posts/2026-12-17-3dlut-mode-switch-atomic-commit-vrr/fig-4.svg)

### 未來寫 Code 或驗證如何避免重蹈覆轍

- 把 degamma、CTM、gamma 當成一個「色彩模式組合」來管理，提交時做一致性檢查（模式 tag、CRC、尺寸）。
- 永遠用 double buffer：寫 shadow、commit、再切 active。不要直接覆寫正在被讀取的 bank。
- VRR 啟用時，禁止用固定毫秒數等待 vblank；改用硬體狀態位元或 vblank ISR 確認。
- commit 失敗要可回退：保留最後已知良好組合，記錄錯誤計數，並讓顯示管線繼續運作。
- 驗證矩陣至少涵蓋：sRGB↔DCI-P3↔HDR10（PQ）互切、48/60/120/144/160 Hz 以及 VRR 浮動區間、切換瞬間的色度/亮度擷取比對。

## 思考題

如果你的 Scaler 平台只有一組 LUT 暫存器、沒有硬體 bank 切換，你會怎麼設計「盡量降低閃色風險」的模式切換流程？請先查閱目標晶片的 datasheet 中關於 LUT 寫入時序與 scanout 同步的章節，再列出你的折衷方案與風險。

<details>
<summary>提示（先自己想，再展開）</summary>

可考慮的方向：在 vblank 期間集中寫入、縮短寫入視窗、用 CRC/版本號標記完整性、以及在切換前後做平滑過渡（若硬體支援）。風險包含寫入時間超過 vblank、VRR 下 vblank 不可預期、以及無法完全避免單幀混合。最終仍需以晶片手冊的時序限制為準。
</details>

## 常見問題

### 為什麼不能每次只更新其中一段 LUT？

因為掃描引擎是連續讀取三段管線的輸出。若只更新 degamma 而 CTM、gamma 還是舊的，單幀就可能出現錯誤色彩轉換。除非上層明確保證三段會在同一 commit 點一起生效，否則分段更新會增加混合狀態風險。

### VRR 下為什麼固定 sleep 不可靠？

VRR 讓 frame 間隔由來源端與顯示端協商後的實際更新時機決定，vblank 間隔會在支援範圍內浮動。固定延遲可能在某些更新率下剛好踩到寫入中或切換太晚，造成閃爍或偏色。應以硬體回報的 vblank/commit 狀態為準。

### commit 失敗時為什麼不能直接黑屏重置？

黑屏或凍結會讓使用者體驗更差，也可能觸發上層軟體異常。更穩健的做法是保留最後已知良好組合，讓畫面繼續輸出，並把錯誤記錄下來供除錯或工廠 log 讀取。DRM/KMS 文件也強調驅動不應自行關閉已成功啟用的 display pipe[^1]。

## 參考資料

[^1]: The Linux Kernel documentation, "Kernel Mode Setting (KMS) — DRM"（atomic_commit / atomic_check 與 color management properties 說明）。https://docs.kernel.org/gpu/drm-kms.html（2026-12-17 以 websearch 結果擷取公開頁面內容確認；本篇引用其關於 atomic commit 語意、color management 屬性分段與失敗時維持顯示管線可用的方向性描述）。
[^2]: The Linux Kernel documentation, "Linux Color Pipeline API"（next docs）。https://docs.kernel.org/next/gpu/rfc/color_pipeline.html（2026-12-17 以 websearch 結果確認頁面存在；本篇引用其「color pipeline 以屬性設定並透過 atomic commit 套用」的公開方向性描述，細節以實際 kernel 版本文件為準）。
[^3]: Linux kernel source, `include/drm/drm_crtc.h`（`degamma_lut` / `ctm` / `gamma_lut` 欄位註解）。https://github.com/torvalds/linux/blob/master/include/drm/drm_crtc.h（2026-12-17 以 websearch 結果確認檔案存在；本篇引用其關於 LUT blob 與 CTM 結構的公開程式碼註解）。
[^4]: ITU-R, "BT.2100 : Image parameter values for high dynamic range television for use in production and international programme exchange", BT.2100-3 (02/2025)。https://www.itu.int/rec/R-REC-BT.2100/en（2026-12-17 以 webfetch 確認版本與頁面存在；本篇僅作為 HDR10/PQ 屬於 BT.2100 範疇的背景參考，未引用付費正文內數值）。
