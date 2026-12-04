---
title: "OTA 更新沒寫 image OK，就等於沒寫成功？USB/PC tool 與 DDC/CI 的更新設計"
date: 2026-11-21
tags: [OTA, firmware-release, MCUboot, USB DFU, DDC/CI, image OK, security counter, rollback]
level: intermediate
prerequisites: ["posts/2026-11-17-fw-release-management-versioning-rollback.md"]
series: "從零成為顯示器架構師"
topic_track: C
roadmap_stage: practitioner
sources_checked: 2026-11-21
description: "顯示器韌體 OTA 更新：MCUboot 的 test swap／perm swap／revert 與 image OK commit，Linux firmware upload progress／error code，SemVer 與 anti-rollback 的取捨。"
seo_title: "OTA 更新、Image OK 與 Rollback 設計"
---

> **重點摘要**：OTA 更新就像把備用倉庫的貨先放 secondary，測試沒過就繼續放 secondary，等 self-test 過了，才把 image OK 寫成 0x01，才永久換位；PC tool 也要看 FW_UPLOAD_PROG_* 與 FW_UPLOAD_ERR_*。

## 前置知識

想像你管理一個倉庫，每次進新貨都直接把舊貨丟掉、把新貨放上去，沒有備份、沒有標籤。一旦新貨有問題，你既不知道上一批是什麼，也拿不回上一批。顯示器韌體的 release 管理就是這個倉庫的管理規則：版本號是標籤、A/B bank 是備份、rollback 是拿回上一批的機制。

本篇接續前一篇的 release management，聚焦在「更新」本身：MCUboot 怎麼把新 image 換上來，以及換上來之前該驗什麼。

## 技術核心

### OTA 是怎麼跑：MCUboot 的 swap types

MCUboot 的升級是兩步走。先以 test swap 把新 image 載入 secondary；新 image 必須在 self-test 通過後把 image OK 旗標寫成 0x01，bootloader 才會 perm swap。swap type 有六個值：

- BOOT_SWAP_TYPE_NONE：通常情況，直接 boot primary。
- BOOT_SWAP_TYPE_TEST：test swap，未確認則 revert。
- BOOT_SWAP_TYPE_PERM：perm swap，永久換位。
- BOOT_SWAP_TYPE_REVERT：之前 test swap 沒確認，改回舊 image。
- BOOT_SWAP_TYPE_FAIL：swap 失敗，因為 image 無效。
- BOOT_SWAP_TYPE_PANIC：swap 遇到不可恢復錯誤。

### Image OK commit：test swap 到 perm swap

兩個關鍵旗標：

- copy done：image 是否搬完。
- image OK：image 是否被確認可用（0x01 = confirmed；0xff = not confirmed）。

正確順序是：新 image self-test 通過 → 寫 image OK → perm swap。任一步沒過，bootloader 就 revert，device 不會變磚。

### Update state machine：progress 與 error code

Linux kernel Firmware Upload API 定義了明確的 state 與 error：

- progress：`FW_UPLOAD_PROG_IDLE`、`FW_UPLOAD_PROG_RECEIVING`、`FW_UPLOAD_PROG_PREPARING`、`FW_UPLOAD_PROG_TRANSFERRING`、`FW_UPLOAD_PROG_PROGRAMMING`、`FW_UPLOAD_PROG_MAX`。
- error：`FW_UPLOAD_ERR_NONE`、`FW_UPLOAD_ERR_HW_ERROR`、`FW_UPLOAD_ERR_TIMEOUT`、`FW_UPLOAD_ERR_CANCELED`、`FW_UPLOAD_ERR_BUSY`、`FW_UPLOAD_ERR_INVALID_SIZE`、`FW_UPLOAD_ERR_RW_ERROR`、`FW_UPLOAD_ERR_WEAROUT`、`FW_UPLOAD_ERR_FW_INVALID`。

PC tool 若只靠「完成」判斷，就撐不住毫秒到分鐘的實際 transfer；timeout、busy、wearout 都要有對應處理。

### Anti-rollback：security counter

NIST SP 800-193 把韌體韌性拆成 protect / detect / recover 三層。MCUboot 用 `IMAGE_TLV_SEC_CNT`（security counter，TLV type 0x50）拒絕低於已記錄 security counter 的 image。但每版都加 counter 就回不去上一版 release，與 release manifest 的 `rollback_to` 會互相矛盾。

### DDC/CI Save Current Settings

ddcutil 官方文件列出 `scs` 命令（Save Current Settings），與 `getvcp`／`setvcp`／`dumpvcp`／`loadvcp` 並列。OTA 更新後，DUT 的 DDC/CI settings persistence 要一起驗收。

### 韌體修正原始碼

以下程式碼為示意，非實際晶片規格。

```c
/* 示意地址，非實際晶片規格 */
typedef enum {
    FWUP_PROG_IDLE = 0,
    FWUP_PROG_RECEIVING,
    FWUP_PROG_PREPARING,
    FWUP_PROG_TRANSFERRING,
    FWUP_PROG_PROGRAMMING,
    FWUP_PROG_MAX,
} fwup_prog_t;

typedef enum {
    FWUP_ERR_NONE = 0,
    FWUP_ERR_HW_ERROR,
    FWUP_ERR_TIMEOUT,
    FWUP_ERR_CANCELED,
    FWUP_ERR_BUSY,
    FWUP_ERR_INVALID_SIZE,
    FWUP_ERR_RW_ERROR,
    FWUP_ERR_WEAROUT,
    FWUP_ERR_FW_INVALID,
} fwup_err_t;
```

```c
/* 示意地址，非實際晶片規格 */
#define IMG_OK_FLAG       0x01
#define BANK_PRIMARY      0
#define BANK_SECONDARY    1

/* test swap：寫 primary.copy_done = 1、secondary.image_ok = unset；
 * perm swap：寫 primary.image_ok = 0x01。未寫 image OK 時下次 boot revert。 */
```

```python
# 示意：CI 產生 release manifest，綁定版本號、build hash、rollback_to
def make_manifest(fw_bin_path, test_report_path):
    import hashlib, json
    with open(fw_bin_path, "rb") as f:
        fw_hash = hashlib.sha256(f.read()).hexdigest()
    return {
        "version": "1.4.2",
        "security_cnt": 14,
        "fw_sha256": fw_hash,
        "test_report": test_report_path,
        "rollback_to": "1.4.1",
    }
```

```python
# ddcutil scs 已查證（ddcutil 官方文件 Command Overview）；其餘參數以文件為準
import subprocess

def save_current_settings():
    r = subprocess.run(["ddcutil", "scs"], capture_output=True, text=True, timeout=30)
    if r.returncode != 0:
        raise RuntimeError(f"ddcutil scs failed: {r.stderr}")
    return r.stdout
```

## 真實血淚案例

情境模擬（依公開規格推演），非真實客戶或產品事件。

某 ODM 的 27 吋 4K 顯示器進入 PVT 階段。DVT 已交付一版修正 DP Alt Mode 回授的 firmware build，PC tool（USB DFU）與 DDC/CI 兩條路徑都要過 PVT。PVT 第一天，一台 DUT 在 OTA 更新後開機進入 loop：bootloader 以 test swap 載入新 image，新 image self-test 未過，MCUboot revert；PC tool 回報 update failed；客訴（Claim）開始爆。

## 新人避坑指南

- OTA 的 commit 條件要明確：self-test 通過 → image OK → perm swap；未通過 → revert。
- PC tool 要看 FW_UPLOAD_PROG_* 與 FW_UPLOAD_ERR_*，不能只靠「完成」。
- Anti-rollback 只在需要時加 security counter，避免與 rollback_to 矛盾。
- DDC/CI scs 與 OTA 更新後 settings persistence 一起驗收。

## 思考題

如果 PC tool 與 bootloader 用兩套 state 命名，PVT 階段如何避免「PC tool 認為已 perm swap，實際 bootloader 還在 test swap」？

## 參考資料

- Linux kernel, Firmware Upload API（官方 kernel 文件）：https://www.kernel.org/doc/html/latest/driver-api/firmware/fw_upload.html
- ddcutil, Command Overview（官方文件）：https://www.ddcutil.com/commands/
- MCUboot design documentation（開源專案文件）：https://docs.mcuboot.com/design.html
- NIST SP 800-193, Platform Firmware Resiliency Guidelines（官方）：https://csrc.nist.gov/pubs/sp/800/193/final
