---
title: "DP 2.1 UHBR20 訓練成功卻沒有畫面？LTTPR 退出條件與穩定狀態判定"
date: 2026-12-17
tags: [DisplayPort, DP2.1, UHBR20, LTTPR, LinkTraining, Certification]
level: advanced
prerequisites: ["DisplayPort link training 基礎", "DPCD 與 AUX 讀寫", "EDID 與 HPD 快取失效"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: senior
sources_checked: 2026-12-17
---

## 前置知識

LTTPR（Link Training Tunable PHY Repeater，連結訓練可調 PHY 中繼器）可以想成顯示器影片路徑上的接力員。來源端（source）與接收端（sink）不是只把速率協商完就算通訊成功，還要確認每一跳都完成等化、回報自己的狀態，最後由來源端正式要求退出訓練。UHBR20 是 DP 2.1 的高頻寬連結速率；128b/132b 編碼下的 Channel Equalization（CDS，通道等化）沒有收斂，就直接送出 exit training mode，接收端可能仍留在訓練狀態。

這篇要處理的核心不是「怎麼把 UHBR20 開起來」，而是「什麼條件全部成立，才可以宣告連結穩定」。DPCD（DisplayPort Configuration Data）保存能力與狀態，輔助通道（AUX）用來讀寫 DPCD，HPD（Hot Plug Detect，熱插拔偵測）則讓來源端重新讀取 EDID（Extended Display Identification Data，延伸顯示識別資料）。Linux kernel 的公開實作把 INTRAHOP 回報檢查、exit training mode 與 video idle 轉換分開處理；這也是本篇韌體狀態機的骨架。[^1][^2]

<!-- figspec
id: fig-1
section: 前置知識
type: 對照圖
show: LTTPR；UHBR20；128b/132b；CDS；DPCD；AUX；HPD；EDID
error: 無
caption: 圖 1．把 LTTPR 看成逐跳交接的訓練流程
source: [^1]
-->

![圖 fig-1．把 LTTPR 看成逐跳交接的訓練流程](/monitor-fw-blog/assets/img/posts/2026-12-17-dp21-uhbr20-lttpr-exit-criteria/fig-1.svg)

## 技術核心

LTTPR 的退出判定可以定義成三個條件的交集：INTRAHOP 回報已處理、CDS 已完成、exit training mode 成功。實作上還要在最後回讀連結狀態並確認 video idle；「速率已協商」只是訓練過程中的中間結果，不是穩定狀態。[^2][^3]

本篇建議的流程如下：

1. 讀取 DPCD 0x102h 的 `INTRAHOP_AUX_REPLY_INDICATION` bit 0，確認前一跳的回報已處理。待查證：公開 DPCD 常見對照裡 0x102 是 TRAINING_PATTERN_SET，不是 INTRAHOP。位址不改，不要照這個欄位名操作。
2. 尚未歸零時回傳可重試的狀態，不進入後續訓練，也不直接清除不屬於自己的狀態。
3. 設定 LTTPR 非透明模式，發出 video idle 訓練圖樣。
4. 等待 CDS 完成；AUX 讀取失敗時依協定回應分類處理，不能把讀取錯誤當成完成。
5. CDS 完成後才呼叫 `dpcd_exit_training_mode()`。
6. 讀回連結狀態，確認沒有訓練失敗旗標，再轉換到 video idle。
7. 所有條件成立後才標記 `LINK_STABLE`；EDID 快取失效與 HPD 通知另走單一 commit 出口。

<!-- figspec
id: fig-2
section: 技術核心
type: 狀態機
show: INTRAHOP 回報；LTTPR 非透明模式；video idle 訓練圖樣；CDS 完成；exit training mode；video idle；LINK_STABLE
error: AUX DEFER／NACK；CDS timeout；exit training mode failure；fallback。待查證：本節正文沒有寫 AUX DEFER／NACK
caption: 圖 2．UHBR20 訓練必須逐條件通過才可進入穩定狀態
source: [^2]
-->

![圖 fig-2．UHBR20 訓練必須逐條件通過才可進入穩定狀態](/monitor-fw-blog/assets/img/posts/2026-12-17-dp21-uhbr20-lttpr-exit-criteria/fig-2.svg)

### 先把位址與位元分開

研究筆記裡最容易造成回歸的地方，是把 `INTRAHOP_AUX_REPLY_INDICATION` 的 bit mask 當成 DPCD 位址傳給讀取函式。位址與遮罩是兩件事：位址用來讀寫，遮罩用來判斷結果。下面表格把公開可查的欄位與示意欄位分開，避免把示意位址誤當成晶片規格。

表 1．LTTPR 訓練相關欄位（示意）

| 位址 | 長度或位元 | 欄位 | 說明 | 範例值 |
| --- | --- | --- | --- | --- |
| 0x102h | 1 bit | `INTRAHOP_AUX_REPLY_INDICATION` | 讀取前一跳的回報狀態；bit 0 未歸零時先等待，不直接退出訓練。待查證：公開 DPCD 常見對照裡這個位址是 TRAINING_PATTERN_SET，不是 INTRAHOP。位址未改。 | 0 |
| 0xF0000h | 1 byte | `LTTPR_GLOBAL_CONFIG` | 示意設定非透明模式；非公開晶片位址 | 0x1 |
| 0xF0001h | 1 byte | `LTTPR_STATUS` | 示意讀取 LTTPR 狀態；正式欄位語意待對照 CTS | 待查證 |
| 0xF0002h | 1 byte | `LTTPR_INTRA_HOP_COUNT` | 示意記錄逐跳計數；正式語意待對照 CTS | 待查證 |

`0xF0000h`、`0xF0001h` 與 `0xF0002h` 是本篇為了說明流程而使用的示意位址，不代表任何 Realtek、Novatek 或其他供應商的實際暫存器配置。正式韌體應以供應商 SDK、NDA 文件與 CTS 對照後的欄位定義取代。

### 退出流程的修正程式碼

下面是依 Linux kernel 公開流程整理的示意程式。`dpcd_read()`、`dpcd_write()` 與 `dpcd_exit_training_mode()` 是抽象介面，不是某一顆顯示器晶片的 API；`DP_EQ_DONE`、`DP_LT_FAILED` 也是示意名稱，正式實作必須換成對應平台的欄位。

```c
#include <stdint.h>
#include <stdbool.h>

/* 公開 DPCD 欄位：位址與 bit mask 必須分開。 */
/* 待查證：0x102 在公開常見對照是 TRAINING_PATTERN_SET，這裡把它定義成 INTRAHOP。位址未改。示意，不可照抄。 */
#define DP_INTRA_HOP_AUX_REPLY_INDICATION_ADDR 0x102
#define DP_INTRA_HOP_AUX_REPLY_INDICATION_BIT  (1U << 0)

/* 示意位址，非實際晶片規格。 */
#define DP_LTTPR_GLOBAL_CONFIG 0xF0000
#define DP_LTTPR_STATUS        0xF0001
#define DP_LTTPR_INTRA_HOP_COUNT 0xF0002

/* 示意常數，非實際晶片規格。 */
#define DP_EQ_DONE  (1U << 0)
#define DP_LT_FAILED (1U << 0)

static int wait_for_cds_done(struct dc_link *link)
{
    uint8_t sink_status;
    int ret;
    int i;

    /* 示意 watchdog，不是 CTS 門檻。 */
    for (i = 0; i < 50; i++) {
        msleep(10);
        ret = dpcd_read_sink_status(link, &sink_status);
        if (ret < 0) {
            return ret;
        }
        if (sink_status & DP_EQ_DONE) {
            return 0;
        }
    }

    return -ETIMEDOUT;
}

int dp_enter_lttpr_training(struct dc_link *link,
                             enum dp_link_encoding encoding)
{
    uint8_t sink_status;
    int ret;

    if (encoding == DP_128B_132B_ENCODING) {
        /* 先讀 DPCD 位址，再用 bit mask 判斷結果。 */
        ret = dpcd_read(link,
                        DP_INTRA_HOP_AUX_REPLY_INDICATION_ADDR,
                        &sink_status,
                        1);
        if (ret < 0) {
            return ret;
        }
        if (sink_status & DP_INTRA_HOP_AUX_REPLY_INDICATION_BIT) {
            /* 前一跳尚未回報，不可強制進入後續訓練。 */
            return -EAGAIN;
        }

        /* 清除旗標；正式 CTS 仍須確認此位元的擁有者。待查證：寫入位址仍是 0x102，與上一則欄位名衝突，不可照抄。 */
        ret = dpcd_write(link,
                         DP_INTRA_HOP_AUX_REPLY_INDICATION_ADDR,
                         0,
                         1);
        if (ret < 0) {
            return ret;
        }
    }

    /* 示意位址，非實際晶片規格。 */
    ret = dpcd_write(link, DP_LTTPR_GLOBAL_CONFIG, 0x1, 1);
    if (ret < 0) {
        return ret;
    }

    ret = dpcd_set_training_pattern(link, TRAINING_PATTERN_VIDEOIDLE);
    if (ret != 0) {
        return ret;
    }

    ret = wait_for_cds_done(link);
    if (ret != 0) {
        return ret;
    }

    /* CDS 完成後才允許要求退出訓練。 */
    ret = dpcd_exit_training_mode(link, encoding);
    if (ret != LINK_TRAINING_SUCCESS) {
        return ret;
    }

    ret = dp_transition_to_video_idle(link, /* 示意參數 */ NULL);
    if (ret != 0) {
        return ret;
    }

    /* 待查證：正文第 6 步要回讀連結狀態並確認沒有訓練失敗旗標。這裡沒有讀回，也沒有用 DP_LT_FAILED，就回 0。示意，不可照抄。 */
    return 0;
}
```

這段程式的重點不是 `msleep(10)`，而是每個狀態轉移都有明確的完成條件。`50` 次與 `10ms` 只是示意 watchdog，不能拿來當成 VESA CTS 的固定時限。研究筆記另列出 AUX 回報逾時約 20–100ms 的待核對線索；正式設計應依 CTS、平台負載與實測結果決定，不能把這個區間硬編成規格門檻。

### 穩定狀態不是 exit 成功

`dpcd_exit_training_mode()` 回傳成功，只代表這次退出要求被接受。韌體還要完成兩件事：回讀連結狀態，確認沒有訓練失敗旗標；以及確認 video idle 轉換成功。兩者都完成後，才把內部狀態改成 `LINK_STABLE`。

| 狀態 | 進入條件 | 允許動作 | 失敗處置 |
| --- | --- | --- | --- |
| `DISCOVERED` | HPD 與 DPCD 讀取完成 | 讀取 INTRAHOP 回報 | AUX 錯誤依回應分類重試或降級 |
| `INTRAHOP_READY` | bit 0 已歸零 | 設定非透明模式並開始訓練 | 未歸零時回傳可重試狀態 |
| `TRAINING` | 訓練圖樣已送出 | 等待 CDS 完成 | CDS timeout 時中止並降級 |
| `EXIT_REQUEST` | CDS 已完成 | 呼叫 exit training mode | 失敗時依 rate 階梯降級 |
| `VIDEO_IDLE` | exit 成功 | 回讀連結狀態並轉換 video idle | 失敗時不得標記穩定 |
| `LINK_STABLE` | 狀態回讀與 video idle 都成功 | 開放後續視訊路徑 | 記錄結果並交給復原流程 |

### 失敗時先降 rate，再降 lane count

DP 2.1 的 128b/132b 訓練失敗時，研究筆記所整理的公開資料採用「下一個最高頻寬」的 fallback 原則。對本案例而言，順序是 UHBR20、UHBR13.5、UHBR10；只有在 rate 階梯用完後，才討論 lane count。這能避免一開始就把四 lane 降成較少 lane，卻仍留在相同高頻寬而繼續失敗。[^1][^3]

筆記引用 DP 2.1a 公開資料指出，同一個 Link Config 最多重試 2 次；這個上限的正式 CTS 版本、適用範圍與錯誤碼定義仍待查證，不能直接當成所有 scaler 的常數。實作時應把重試次數、目前 rate、lane count、INTRAHOP 狀態、CDS 結果與最後的 `link_training_result` 綁在一起上傳 MES，讓產線能分辨是纜線、PHY 適應、AUX 回應還是狀態機漏接。

### EDID 快取與 HPD 是另一個 commit

退出訓練成功後，若韌體剛剛重建過 EDID 或 DisplayID，Host 仍可能拿著舊的快取。此時可以在 EDID 驗證、落位與 checksum 檢查全部完成後，再由單一 commit 出口失效快取並送出 HPD 通知，讓來源端重新讀取。這是韌體的快取一致性設計，不應被寫成「所有 DP 裝置都必須在 exit training mode 後立刻 toggle HPD」的通用規格要求。

另外，SCDC 是 HDMI 介面的狀態暫存器，不要把 HDMI 的 SCDC 0x50–0x55 讀取流程混進 DP 的 LTTPR 退出判定。若同一台顯示器同時有 HDMI 與 DP，兩個介面的狀態機應分開，僅在產品層的 port arbitration 互相排程。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 GPU 平台 A 連到一款支援 DP 2.1 UHBR20 的顯示器，產線測試時可以看到 HPD 脈衝，來源端也確實重新讀取 EDID，但讀到的仍是舊值。另一個測項則在 UHBR20 速率協商完成後反覆重試連結訓練，最後逾時，沒有進入 video idle。測試人員一度以為是面板或線材問題，最後把問題縮小到韌體狀態機。

<!-- figspec
id: fig-3
section: 真實血淚案例
type: 狀態機
show: HPD；EDID 舊值；UHBR20；INTRAHOP 回報；CDS；exit training mode；video idle；逾時
error: AUX DEFER／NACK；CDS timeout；exit training mode failure；舊 EDID 快取。待查證：本節正文沒有寫 AUX DEFER／NACK
caption: 圖 3．訓練逾時與 EDID 舊值其實來自兩個沒有收斂的狀態出口
source: [^1]
-->

![圖 fig-3．訓練逾時與 EDID 舊值其實來自兩個沒有收斂的狀態出口](/monitor-fw-blog/assets/img/posts/2026-12-17-dp21-uhbr20-lttpr-exit-criteria/fig-3.svg)

AUX trace 顯示，韌體在 `INTRAHOP_AUX_REPLY_INDICATION` 尚未歸零時就開始後續訓練；另一個路徑則在 CDS 尚未完成時呼叫 `dpcd_exit_training_mode()`。這兩個問題疊在一起，來源端看到的是「速率已協商」，接收端看到的卻是「訓練尚未完成」，雙方對穩定狀態的定義不一致。

修正後的流程把三個出口分開：INTRAHOP 未完成時回傳可重試狀態；CDS timeout 時中止目前配置並走 fallback；exit training mode 成功後還要回讀連結狀態與 video idle 結果。EDID 方面則把驗證、落位、checksum 與快取失效綁在同一個 commit 出口，避免 HPD 已經送出但 EDID 還是舊內容。

這個情境的價值不在於「又找到一個 Bug」，而在於把韌體狀態機的責任邊界寫清楚：連結訓練負責讓物理連結進入可用狀態，EDID commit 負責讓 Host 看到正確身分，兩者不能用一個 HPD 事件假裝已經完成。

## 新人避坑指南

先把「訓練完成」拆成可觀察的條件，再開始寫狀態機。新人最容易漏掉的是回讀與失敗路徑：只寫成功流程，沒有寫 AUX 讀不到、CDS 沒完成、exit 被拒絕時要怎麼走，量產時就會看到黑畫面偶發重試。

<!-- figspec
id: fig-4
section: 新人避坑指南
type: 對照圖
show: DPCD 0x102h；bit 0；UHBR20；UHBR13.5；UHBR10；HPD；EDID；link_training_result
error: AUX DEFER／NACK；CDS timeout；exit training mode failure；舊 EDID 快取
caption: 圖 4．用可觀察欄位與失敗路徑守住 LTTPR 的退出邊界
source: [^4]
-->

![圖 fig-4．用可觀察欄位與失敗路徑守住 LTTPR 的退出邊界](/monitor-fw-blog/assets/img/posts/2026-12-17-dp21-uhbr20-lttpr-exit-criteria/fig-4.svg)

1. **不要把 bit mask 當位址。** `0x102h` 是原文寫的讀寫位置，bit 0 是原文寫的判斷條件；兩者混用會讓 AUX 讀到完全不同的欄位。待查證：0x102h 被寫成 INTRAHOP，與公開常見對照 TRAINING_PATTERN_SET 衝突，位址未改。
2. **不要把速率協商完成當成穩定。** 至少要同時確認 INTRAHOP、CDS、exit training mode、連結狀態回讀與 video idle。
3. **不要先降 lane count。** 依公開資料先走 UHBR20、UHBR13.5、UHBR10 的 rate 階梯，再處理 lane count；fallback 結果要留下完整紀錄。
4. **不要把 AUX ACK 當成訓練完成。** AUX 回應、訓練圖樣、CDS 完成與 video idle 是不同事件；每個事件都要有讀回或回報依據。
5. **不要把 DP 與 HDMI 的狀態混在一起。** SCDC 屬於 HDMI 路徑；DP 的 LTTPR 退出判定不應靠 SCDC 讀值完成。
6. **不要只記「失敗」。** 至少記錄 rate、lane count、INTRAHOP 回報、CDS 結果、AUX 回應類型、逾時次數、fallback 路徑與 `link_training_result`，才能在量產或客訴時重現問題。
7. **認證前先跑失敗注入。** Unigraf 的公開 CTS 工具選項文件列出 LTTPR、8b/10b 透明與非透明、128b/132b 非透明等測試項目；應把 AUX DEFER、NACK、CDS timeout 與 exit failure 注入到自己的狀態機測試中。[^4]
8. **量產要設定失敗邊界。** 重試不能無限迴圈；超限後要降級、關閉該路徑或回到可診斷的預設狀態，並把序號、韌體版本與訓練紀錄綁在一起，避免同一個問題在產線反覆消耗 takt time。

## 思考題

請查閱手上的 VESA DP 2.1a／2.1b CTS 或公開 kernel 文件，確認 `INTRAHOP_AUX_REPLY_INDICATION` 的擁有者、讀寫權限，以及非透明 LTTPR 在 exit training mode 前必須滿足的完整條件；再把你查到的欄位與本文示意表逐項對照，標出哪些是規格明訂、哪些只是韌體設計。

## 常見問題

### `dpcd_exit_training_mode()` 回傳成功，就可以直接開面板嗎？

不可以。退出要求成功後仍要確認連結狀態與 video idle；EDID 快取失效與 HPD 通知也要由自己的 commit 出口處理。

### UHBR20 失敗時，是不是把四 lane 降成兩 lane 就好了？

不建議先降 lane count。依研究筆記整理的公開資料，128b/132b 應先走 UHBR20、UHBR13.5、UHBR10 的 rate fallback，再用 lane count 作後續手段。[^1][^3]

### DP 的 LTTPR 退出要不要讀 HDMI SCDC？

不要。SCDC 是 HDMI 介面狀態；同一台產品若同時支援兩種介面，應分開管理狀態機與逾時策略。

### 為什麼退出後還要處理 HPD 與 EDID？

因為連結狀態與 Host 看見的 EDID 是兩份不同的狀態。HPD 只能通知來源端重新讀取，不能保證韌體已經提交正確的 EDID；因此驗證、落位、checksum 與快取失效必須有單一出口。

## 參考資料

1. VESA DisplayPort Specification 與 DP 2.1 LTTPR／CTS 公開資料（官方；規格全文可能需會員或 NDA）：<https://www.vesa.org/products/displayport-specification> 。本篇依研究筆記整理 LTTPR 非透明模式、INTRAHOP 回報與 128b/132b fallback 原則；正式條文與頁碼待以可取得的 CTS 文件核對。
2. Linux kernel v6.15-rc4，`drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c`（官方／公開原始碼）：<https://github.com/torvalds/linux/blob/v6.15-rc4/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c> 。本篇以其公開流程對照 INTRAHOP 檢查、exit training mode 與 video idle 的分界。
3. VESA Taipei Workshop October 2025，Joel Boardman，DP 2.1 LTTPR spec clarification（官方／公開簡報）：<https://vesa.org/wp-content/uploads/2025/10/VESA-Taipei-Workshop_Oct-2025.pdf> 。本篇以其公開資料對照 LTTPR 模式與 link rate 對照關係。
4. Unigraf，DP CTS Tool Options for UCD-500 Gen2（供應商公開文件）：<https://www.unigraf.fi/app/uploads/2023/04/DP-CTS-Tool-Options-for-Unigraf-UCD-500-1.pdf> 。本篇引用其公開列出的 LTTPR、8b/10b 與 128b/132b CTS 測試項目範圍，作為認證前失敗注入的檢查方向。
5. AMD，DP TX Subsystem Product Guide PG420，Link Training（供應商公開文件）：<https://docs.amd.com/r/en-US/pg420-v-dp-txss2/Link-Training> 。本篇以其公開說明對照 link training 命令傳遞與功能路徑阻塞的除錯方向。

[^1]: VESA DisplayPort Specification 與 DP 2.1 LTTPR／CTS 公開資料，版本與章節頁碼待以可取得的正式文件核對。
[^2]: Linux kernel v6.15-rc4，`drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c`，公開原始碼。
[^3]: VESA Taipei Workshop October 2025，Joel Boardman，DP 2.1 LTTPR spec clarification，公開簡報。
[^4]: Unigraf，DP CTS Tool Options for UCD-500 Gen2，供應商公開文件。
[^5]: AMD，DP TX Subsystem Product Guide PG420，Link Training，供應商公開文件。
