---
title: "顯示器沒聲音？HDMI/DP 音訊路徑與 eARC 適用性新手指南"
date: 2026-11-22
tags: [HDMI, DisplayPort, eARC, ARC, Audio, EDID, DDC/CI]
level: beginner
prerequisites: ["EDID 入門：用 edid-decode 解析顯示器身分證", "DDC/CI 與 MCCS 入門：用 ddcutil 從電腦控制顯示器", "影像介面總覽：VGA / DVI / HDMI / DisplayPort / USB-C 的差異與演進"]
series: "從零成為顯示器架構師"
topic_track: A
roadmap_stage: foundations
sources_checked: 2026-11-22
---

## 前置知識

顯示器的聲音不是揚聲器自己產生的，而是隨著影像一起從電腦或主機（來源端，source）送進來的「副音軌」。顯示器作為接收端（sink），要先搞清楚音訊是什麼格式、幾個聲道、幾赫茲取樣率，才能把數位音訊交給內建揚聲器，或透過 eARC 退回給外接音響條。

HDMI 與 DisplayPort 傳音訊的方式不一樣，但核心邏輯相同：來源端先發一小包「宣告訊息」告訴顯示器音訊參數，顯示器收到後才開啟音訊解碼與放大（待查證：前後敘述不一致）。這個宣告訊息在 HDMI 裡叫 Audio InfoFrame，在 DisplayPort 裡叫 Secondary-data Packet（SDP）。eARC（Enhanced Audio Return Channel）則是 HDMI 2.2 新增的回程頻道（待查證），讓顯示器把接收到的音訊送回音響條（待查證：前後敘述不一致）。

英文術語第一次出現時括號說明：來源端（source）是訊號發出方，接收端（sink）是顯示器這一端。

## 技術核心

顯示器音訊路徑是指從 HDMI/DP 輸入埠進入 scaler，經過音訊 InfoFrame/SDP 解析，最後送至內建揚聲器或 eARC 回傳至外接音響條的完整訊號鏈。

### 圖 1．HDMI 音訊握手流程（出處：Linux kernel hdmi.c 與 hdmi.h 實作，公開原始碼）（待查證：前後敘述不一致）

```mermaid
%% 圖 1：HDMI 音訊握手流程
sequenceDiagram
    participant Source as 來源端（source）
    participant FW as 顯示器韌體（scaler）
    Source->>FW: HDMI 連結訓練完成
    FW->>FW: 建立 Audio InfoFrame（type=0x84, ver=1, len=10）
    FW->>FW: 驗證 checksum 總和為 0
    FW->>Source: 發送 Audio InfoFrame
    Source->>FW: 依 InfoFrame 參數發送 PCM 音訊
    FW->>FW: 送至內建揚聲器或 eARC 回傳
```

### 表 1．HDMI Audio InfoFrame 10 位元組 payload 示意（出處：Linux kernel include/linux/hdmi.h，hdmi_audio_infoframe_pack_payload()）（待查證）

| 位址（byte） | 長度／位元 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| 0 | 高 4 位元 coding_type + 低 3 位元 channels-1（待查證） | 編碼型別與聲道 | PCM=1，AC3=2，DTS=7；channels-1 表示實際聲道數減 1 | 0x31（PCM，2 聲道）（待查證） |
| 1 | 高 3 位元 sample_frequency + 低 2 位元 sample_size（待查證） | 取樣率與樣本位元 | 32k/44.1k/48k/88.2k/96k/176.4k/192kHz；16/20/24 位元 | 0x83（48kHz，24 位元）（待查證） |
| 2 | 5 位元 | coding_type_ext | 擴展編碼型別 | 0 |
| 3 | 1 位元組 | channel_allocation | 聲道配置掩碼 | 0 |
| 4 | 高 4 位元 level_shift + BIT7 downmix_inhibit | 電平位移與下混抑制 | 下混抑制位為 1 時禁止下混 | 0 |
| 5–9 | 5 位元組 | 保留 | 必須為 0 | 0x00×5 |

InfoFrame 標頭（4 位元組）需填 type=0x84（HDMI_INFOFRAME_TYPE_AUDIO）、version=1、length=10（HDMI_AUDIO_INFOFRAME_SIZE），checksum 讓整包總和為 0 才可發送（待查證：前後敘述不一致）[^1][^2]。

> **注意**：HDMI Audio InfoFrame 的 checksum 驗證是「整包位元組總和為 0」，不是單獨檢查 payload。這是 Linux kernel hdmi_audio_infoframe_check() 的實作邏輯[^2]。

### 圖 2．顯示器音訊路徑狀態機（示意地址，非實際晶片規格）

```mermaid
%% 圖 2：音訊路徑狀態機
stateDiagram-v2
    [*] --> DISABLED
    DISABLED --> LINK_TRAINING : 連結訓練開始
    LINK_TRAINING --> READY : link_training_done
    READY --> ENABLED : transcoder + port 啟用
    ENABLED --> READY : 停用 transcoder/port
    READY --> [*] : 連結斷開
    ENABLED --> [*] : 連結斷開
```

音訊 codec 的啟用必須放在連結訓練完成、transcoder 與 port 都啟用之後；停用必須放在 transcoder/port 停用之前[^4]。若在 link training 尚未收斂就開啟音訊，會聽到雜訊或音訊中斷——這正是 DP 音訊剛接入斷斷續續的常見原因。

### 表 2．DP 音訊 Secondary-data Packet 標頭示意（出處：Linux kernel hdmi_audio_infoframe_pack_for_dp()，HB2 為示意值）

| 位址 | 長度／位元 | 欄位 | 說明 | 範例值 |
|---|---|---|---|---|
| HB0 | 1 位元組 | SDP 標頭位元 0 | Secondary-data Packet 標頭 | 0 |
| HB1 | 1 位元組 | InfoFrame 類型 | 0x84 代表 Audio InfoFrame | 0x84 |
| HB2 | 1 位元組 | DP_SDP_AUDIO_INFOFRAME_HB2 | VESA DP 規格定義，此處為示意值 | 0x08（待查證） |
| HB3 | 1 位元組 | DP 版本 | (dp_version & 0x3f) << 2 | 依 DP 版本而定 |

DP 音訊最多支援 8 通道 LPCM、192kHz、24 位元[^3]。若 FW 不填寫 SDP 標頭（HB1＝InfoFrame 類型、HB2、HB3 含 DP 版本），音訊不會從 Main Link 傳出（待查證：前後敘述不一致）[^2]。

### eARC 與 HPD 狀態機

eARC 支援最高 192kHz、24 位元、非壓縮 5.1/7.1 與 32 通道非壓縮音訊，以及 DTS-HD Master Audio、DTS:X、Dolby TrueHD、Dolby Atmos[^5]。eARC 需要 EDID 中正確宣告音訊能力，且 HPD 要在音訊路徑就緒後才 assert（待查證）。

### 圖 3．eARC HPD assert 時序（示意，非實際晶片規格）

```mermaid
%% 圖 3：eARC HPD assert 時序
sequenceDiagram
    participant FW as 顯示器韌體
    participant Source as 來源端（source）
    FW->>FW: 音訊路徑就緒（audio_path_ready）
    FW->>Source: assert HPD
    Source->>FW: 讀取 EDID（eARC 能力宣告）
    Source->>FW: eARC 握手
    FW->>FW: eARC 音訊回傳路徑開啟
```

若 FW 把 HPD 當 GPIO 準位處理，或 eARC 握手時序錯誤，音響條不會將音訊路由到顯示器，音訊只能從 TV 輸出（待查證：前後敘述不一致）[^5]。

顯示器還可透過 DDC/CI（0x37）的 MCCS VCP 控制音量（0x62）、靜音等。若這些 VCP 沒有正確回應，作業系統音訊控制介面會顯示「裝置未就緒」[^6]。

> **待查證**：VESA DP 規格中音訊 SDP 的 HB2 實際值與 DPCD 音訊 register 位址（VESA 規格多需會員/NDA）；HDMI eARC 具體 HPD 時序與 EDID eARC 能力位元（HDMI 規格全文需 HDMI LA 會員）；CTA-861 Short Audio Descriptor 位元定義；MCCS 2.x 音訊 VCP 碼與 DDC/CI 事務超時數值。

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

一支 4K 顯示器內建揚聲器，透過 HDMI 與 DisplayPort 接收來源端音訊，並支援 HDMI eARC 將音訊回傳給外接音響條。客戶回報三種症狀：

1. HDMI 插入後畫面正常，但揚聲器沒有音訊輸出。
2. DP 音訊剛接入時斷斷續續，幾秒後恢復，或切換解析度後音訊消失。
3. eARC 與音響條握手失敗，音訊只能從 TV 輸出，而非顯示器揚聲器；拔插 HDMI 線後偶爾恢復。

協定層分析：

- 症狀 1 對應 HDMI Audio InfoFrame 未發送或欄位錯誤（type 0x84、長度 10、checksum 總和為 0）[^1][^2]。
- 症狀 2 對應音訊啟用時序與連結訓練未同步：codec 在 link training 收斂前就開啟[^4]。
- 症狀 3 對應 eARC 能力宣告與 HPD 處理：EDID 未正確宣告 eARC，或 HPD assert 時機過早[^5]。

這類問題在系統廠/ODM 量產中常見，根因通常不在揚聲器硬體，而在韌體沒有正確發送音訊 InfoFrame、音訊啟用時序與連結訓練未同步、或 eARC 能力宣告與 HPD 處理有誤。

## 新人避坑指南

1. **不要在連結訓練完成前發送音訊 InfoFrame 或 SDP**。HDMI Audio InfoFrame 必須在 link training 收斂後封裝，checksum 總和為 0 才發送（待查證：前後敘述不一致）；DP 音訊 SDP 的 HB0–HB3 要正確填寫，HB3 含 DP 版本[^1][^2][^3]。
2. **音訊 codec 啟用/停用有嚴格順序**。啟用放在 transcoder 與 port 啟用、連結訓練完成之後；停用放在 transcoder/port 停用之前[^4]。順序反了會聽到雜訊或音訊中斷。
3. **HPD 不是普通 GPIO**。eARC 機種要在音訊路徑就緒後再 assert HPD，給來源端足夠時間讀取 eARC EDID[^5]。
4. **非公開 scaler 暫存器位址一律標註「示意地址，非實際晶片規格」**。量產前必須對照 NDA datasheet 替換，不可把示意位址（例如 0x1F40、0x2000）當成真實晶片規格。
5. **MCCS VCP 音訊指令（音量 0x62、靜音）要有正確回應**，否則作業系統會以為音訊裝置未就緒[^6]。

## 思考題

HDMI Audio InfoFrame 的 checksum 驗證條件是什麼？如果 checksum 不正確，顯示器應該怎麼處理？（答案：整包位元組總和為 0 才可信；不正確則不發送，避免來源端發出雜訊音訊（待查證：前後敘述不一致）。出處：Linux kernel hdmi_audio_infoframe_check()[^2]）

## 常見問題

### Q：HDMI 與 DisplayPort 音訊的差別在哪？
A：HDMI 用 Audio InfoFrame（類型 0x84，長度 10 位元組）隨視訊間歇發送；DisplayPort 用 Secondary-data Packet 填入 HB0–HB3 與 payload，HB1＝0x84 代表音訊 InfoFrame，HB3 含 DP 版本[^1][^2][^3]。

### Q：eARC 必須靠 EDID 宣告嗎？
A：是的。eARC 需要 EDID 中正確宣告音訊能力，且 HPD 要在音訊路徑就緒後才 assert（待查證），否則音響條不會將音訊路由到顯示器（待查證：前後敘述不一致）[^5]。

### Q：DDC/CI 0x37 的 MCCS VCP 與音訊有什麼關係？
A：顯示器透過 DDC/CI（0x37）的 MCCS VCP 可控制音量（0x62）、靜音等。若這些 VCP 沒有正確回應，作業系統音訊控制介面會顯示「裝置未就緒」[^6]。

## 參考資料

[^1]: Linux kernel, `include/linux/hdmi.h`，HDMI InfoFrame 類型與音訊欄位定義（HDMI_INFOFRAME_TYPE_AUDIO = 0x84，HDMI_AUDIO_INFOFRAME_SIZE = 10，hdmi_audio_infoframe 結構）。https://github.com/torvalds/linux/blob/master/include/linux/hdmi.h （官方 Linux kernel 原始碼，非 HDMI LA 規格）

[^2]: Linux kernel, `drivers/video/hdmi.c`，`hdmi_audio_infoframe_init()`、`hdmi_audio_infoframe_pack_payload()`、`hdmi_audio_infoframe_check()`、`hdmi_audio_infoframe_pack_for_dp()` 實作。https://codebrowser.dev/linux/linux/drivers/video/hdmi.c.html （官方 Linux kernel 原始碼）

[^3]: VESA, *DisplayPort Standard Version 1.2*，音訊傳輸：DP 選擇性傳輸數位音訊，最多 8 通道 LPCM，192kHz、24 位元；音訊與 InfoFrame 為 Main Link 上的 Secondary-data。https://glenwing.github.io/docs/DP-1.2.pdf （VESA 規格鏡像，非 vesa.org 官方下載，頁碼待查證）

[^4]: Linux kernel, *High Definition Audio — The Linux Kernel documentation*，Intel 顯示音訊：啟用序列只能在 transcoder 與 port 啟用、連結訓練完成後執行；停用序列必須在停用 transcoder 或 port 之前。https://docs.kernel.org/gpu/intel-display/audio.html （官方 Linux kernel 文件）

[^5]: HDMI LA, *Enhanced Audio Return Channel (eARC)*，eARC 支援最高 192kHz、24 位元、非壓縮 5.1/7.1 與 32 通道非壓縮音訊，DTS-HD Master Audio、DTS:X、Dolby TrueHD、Dolby Atmos。https://www.hdmi.org/spec2sub/enhancedaudioreturnchannel （HDMI LA 官方網頁）

[^6]: MCCS/DDC/CI 音訊 VCP（音量 0x62、靜音等），DCP LLC 規格需會員，公開資料未見完整碼表，標「待查證」。
