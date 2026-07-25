---
title: "OSCP A 簡介"
date: "2026-07-24"
tags:
  - oscp-lab
  - active-directory
  - windows
  - linux
  - rce
  - suid
  - seimpersonateprivilege
  - sudo-exploitation
  - git-leakage
  - wifi-mouse-rce
  - aerospike-rce
  - hash-cracking
status: completed
difficulty: hard
---

# OSCP A 簡介

本筆記摘要自詳細報告 [[OSCP-A-Walkthrough]]。這是一個包含多台外網獨立主機與內網 AD 網域結構的綜合滲透測試模擬環境，以下是該環境的快速滲透路徑：

## 1. 偵察與列舉 (Reconnaissance)
*   **外網主機與連接埠掃描**：
    *   `192.168.x.141 (MS01 - Windows / AD 主機)`：開啟 22 (SSH), 80, 81, 135, 139, 445 (SMB), 3306, 5985 (WinRM) Port。
    *   `192.168.x.143 (Linux 獨立主機)`：開啟 21 (FTP), 22, 80, 81, 443, 3000, 3001, 3003, 3306, 5432 Port。
    *   `192.168.x.144 (Linux 獨立主機)`：開啟 21 (FTP), 22 (SSH), 80 (HTTP) Port。
    *   `192.168.x.145 (Windows 獨立主機)`：開啟 21, 80, 135, 139, 445, 1978 (WiFi Mouse), 3389 (RDP) Port。
*   **NXC 憑證驗證**：
    *   使用已知域帳密 `Eric.Wallows:EricLikesRunning800` 爆破外網主機，確認其擁有 `192.168.x.141` (MS01) 的 SSH 與 WinRM 存取權限。

## 2. 初始存取與外網接管 (Initial Access & DMZ Compromise)
*   **Linux 獨立主機 (192.168.x.143)**：
    *   使用 `feroxbuster` 目錄爆破發現 `/api/heartbeat` 端點運行 `aerospike` 服務。利用 [[aerospike-rce#💥 Aerospike UDF 遠端代碼執行 (aerospike-rce)|Aerospike UDF RCE (CVE-2020-13151)]] 註冊惡意 UDF，成功取得 `aero` 權限 Shell 與 `local.txt`。
*   **Linux 獨立主機 (192.168.x.144)**：
    *   Nmap 掃描發現 `.git` 儲存庫洩漏。使用 `wget` 下載 `.git` 目錄後，透過 [[git-leakage#💥 Git 儲存庫洩漏與提交歷史紀錄洩漏 (git-leakage)|Git 儲存庫洩漏與歷史 Commit 檢視]]，在已被刪除的 `database.php` commit 中找到憑證 `stuart:BreakingBad92`，成功 SSH 登入取得 `local.txt`。
*   **Windows 獨立主機 (192.168.x.145)**：
    *   對 1978 Port 利用 [[wifi-mouse-rce#💥 WiFi Mouse 遠端代碼執行 (wifi-mouse-rce)|WiFi Mouse RCE]] 漏洞腳本觸發 `msfvenom` 生成之 `shell.exe` 反彈 Shell，取得 `oscp\offsec` 權限 Shell 與 `local.txt`。

## 3. 本地特權提升 (Privilege Escalation)
*   **Linux 獨立主機 (192.168.x.143)**：
    *   經 SUID 枚舉發現 `/usr/bin/screen-4.5.0` 具備 SUID 屬性。利用 [[suid#💥 GNU Screen 4.5.0 SUID 權限逃逸 (screen-4.5.0)|GNU Screen 4.5.0 SUID 提權]] 漏洞，在 Kali 編譯 `libhax.so` 與 `rootshell` 寫入 `/etc/ld.so.preload`，成功提權至 `root` 並取得 `proof.txt`。（亦可用 CVE-2026-43284 提權）。
*   **Linux 獨立主機 (192.168.x.144)**：
    *   使用 `linpeas` 發現敏感備份 `/opt/backup/sitebackup3.zip`，利用 [[hash-cracking#💥 密碼與雜湊值破解 (hash-cracking)|zip2john + john 離線密碼破解]] 破解出壓縮檔密碼 `codeblue`。解壓後在 `joomla/configuration.php` 獲得憑證 `chloe:Ee24zIK4cDhJHL4H`。切換帳號 `su chloe` 後，利用 [[sudo#💥 Sudo 權限配置錯誤與利用 (sudo -l)|Sudo 權限切換]] 發現具備 `(ALL : ALL) ALL` 權限，執行 `sudo su` 取得 `root` 權限與 `proof.txt`。
*   **Windows 獨立主機 (192.168.x.145)**：
    *   執行 Winpeas 掃描發現 PuTTY Session 機碼洩漏明文憑證 `zachary:Th3R@tC@tch3r`。利用 xfreerdp3 登入 RDP 後確認 `zachary` 隸屬於 `Administrators` 管理員組，取得最高權限與 `proof.txt`。

## 4. 內網穿透與網域接管 (Pivoting & Domain Compromise)
*   **外網 AD 進入點 (192.168.x.141 - MS01)**：
    *   使用 `Eric.Wallows:EricLikesRunning800` 登入 SSH/WinRM，確認 `whoami /priv` 具備 `SeImpersonatePrivilege` 特權且 `spooler` 服務正在運行。
    *   上傳並執行 [[seimpersonateprivilege#💥 SeImpersonatePrivilege 與 PrintSpoofer 提權 (seimpersonateprivilege)|PrintSpoofer64.exe]] 成功提權至 `nt authority\system`。
    *   使用 `mimikatz` 進行 RAM / SAM 憑證轉儲取得域帳戶 `celia.almeda:7k8XHk3dMtmpnC7` 與 `Mary.Williams:69jHwjGN2bPQFvJ`。
*   **內網隧道建置 (MS01)**：
    *   在 MS01 執行 `agent.exe` 連回 Kali 攻擊機，利用 [[ligolo-ng#💥 Ligolo-ng 內網隧道與跳板建立 (ligolo-ng)|Ligolo-ng 隧道建置]] 配置 TUN 網卡與 `10.10.178.0/24` 路由，打通內網。
*   **內網橫向移動 (10.10.x.142 - MS02)**：
    *   使用 `celia.almeda:7k8XHk3dMtmpnC7` 透過 `evil-winrm` 登入內網主機 MS02。
    *   枚舉發現舊系統目錄 `C:\windows.old\Windows\System32\` 下留存有 `SAM` 與 `SYSTEM` 備份檔。
    *   下載至 Kali 使用 `impacket-secretsdump -sam SAM -system SYSTEM LOCAL` 導出本機 SAM，轉儲出網域管理員 `tom_admin` 的 NTLM 雜湊：`4979d69d4ca66955c075c41cf45f24dc`。
*   **網域接管 (10.10.x.140 - DC01)**：
    *   使用 `tom_admin` NTLM 雜湊配合 `impacket-psexec` 登入網域控制器 DC01 (`10.10.178.140`)，成功取得 SYSTEM 最高權限與域控 `proof.txt`。

## 🔗 資料來源 (References)
* [OSCP A - HackMD](https://hackmd.io/@5JVAxiEFSz-M2n3hGZoxgQ/HybXr0ZeGl)
