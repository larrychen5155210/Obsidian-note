---
title: "Tre 簡介"
date: "2026-12-02"
tags:
  - pg-play
  - linux
  - fuzzing
  - rce
  - sudo-exploitation
  - suid
  - gtfobins
  - writable-etc-passwd
status: completed
difficulty: intermediate
---

# Tre 簡介

本筆記摘要自詳細報告 [[Tre-Walkthrough]]。以下是該靶機的快速滲透路徑：

## 1. 偵察與列舉 (Reconnaissance)
*   **連接埠掃描**：開放 `22 (SSH)`、`80 (HTTP / Apache)` 與 `8082 (HTTP / Nginx)`。
*   **服務與目錄列舉**：
    *   使用 `feroxbuster` / `ffuf` 進行 [[web-fuzzing#💥 Web 模糊測試與網頁路徑爆破 (web-fuzzing)|目錄爆破]]，發現 `/mantisbt/config/a.txt`（洩漏資料庫帳號密碼 `mantissuser:password@123AS`）以及 `/adminer.php` 資料庫管理介面。
    *   另發現 `/cms/vendor/bin/jp.php`（BigTree CMS），經確認為干擾用的兔子洞。

## 2. 初始存取 (Initial Access)
*   **方法 A（資料庫憑證外洩 -> SSH 登入）**：
    *   透過 `/adminer.php` 使用洩漏的憑證登入 `mantis` 資料庫，於 `mantis_user_table` 中取得使用者 `tre` 的密碼 `Tr3@123456A!`。
    *   直接利用 `tre:Tr3@123456A!` 透過 SSH 登入系統，取得 `local.txt`。
*   **方法 B（MantisBT RCE -> `www-data` -> `tre`）**：
    *   針對 MantisBT 2.3.0 利用 [[mantisbt-rce#💥 MantisBT 未授權密碼重設與命令注入 RCE (mantisbt-rce)|MantisBT RCE (CVE-2017-7615 + CVE-2019-15715)]]：先未授權重設 `administrator` 密碼，再串聯命令注入漏洞取得 `www-data` 反彈 Shell 並讀取 `local.txt`，隨後再以資料庫密碼登入 `tre`。

## 3. 特權提升 (Privilege Escalation)
*   **權限提升向量**：
    *   執行 `sudo -l` 發現 `tre` 可免密碼以 `root` 權限執行 `/sbin/shutdown`。
    *   使用 `linpeas.sh` 或 `pspy64` 列舉，發現全域可寫腳本 `/usr/bin/check-system`（`-rw----rw-`）會由 `root` 定期／開機執行。
*   **取得 Root**：
    *   利用 [[sudo#💥 可寫系統腳本配合 Sudo Shutdown 提權|可寫系統腳本配合 Sudo Shutdown 提權]]，將 `chmod +s /usr/bin/find`（或 `chmod +s /usr/bin/nano`）寫入 `/usr/bin/check-system`，再執行 `sudo /sbin/shutdown -r now` 重啟靶機觸發。
    *   重啟後透過 [[suid#💥 find / nano SUID 權限逃逸 (GTFOBins)|SUID find / nano 權限逃逸]] 執行 `find . -exec /bin/sh -p \; -quit`，或以 SUID `nano` [[writable-etc-passwd#💥 可寫系統密碼檔提權 (writable-etc-passwd)|修改 /etc/passwd 與 /etc/shadow]] 新增 UID `0` 帳號 `root2`，成功取得 `root` 權限與 `proof.txt`。

## 🔗 資料來源 (References)
* [Proving Grounds Play: Tre – Pranqster's Lair](https://pranqsterslair.com/tre/)
* [Tre Walkthrough - OffSec Proving Grounds Play (optimusprime7)](https://medium.com/@optimusprime7/tre-walkthrough-offsec-proving-grounds-play-a9f3ade2448)
* [Tre - PG Play Writeup (InfoSec Write-ups)](https://infosecwriteups.com/tre-pg-play-writeup-d83bf75e83af)
* [Offensive Security Proving Grounds Walk-through: Tre (vivek-kumar)](https://medium.com/@vivek-kumar/offensive-security-proving-grounds-walk-through-tre-f75ec6dbcbab)
* [Offensive Security Proving Grounds - Tre (jamarir)](https://jamarir.hashnode.dev/offensive-security-proving-grounds-tre)
