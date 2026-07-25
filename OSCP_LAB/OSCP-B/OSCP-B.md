---
title: "OSCP B 簡介"
date: "2026-07-24"
tags:
  - oscp-lab
  - active-directory
  - windows
  - linux
  - rce
  - suid
  - snmp
  - seimpersonateprivilege
  - service-binary-replacement
  - kerberoasting
  - dirtypipe
  - text4shell
  - jdwp-exploitation
  - freeswitch-rce
  - uac-bypass
status: completed
difficulty: hard
---

# OSCP B 簡介

本筆記摘要自詳細報告 [[OSCP-B-Walkthrough]]。這是一個包含多台外網獨立主機與內網 AD 網域結構的綜合滲透測試模擬環境，以下是該環境的快速滲透路徑：

## 1. 偵察與列舉 (Reconnaissance)
*   **外網主機與連接埠掃描**：
    *   `192.168.x.147 (MS01 - Windows / AD 主機)`：開啟 21 (FTP), 22 (SSH), 135, 139, 445 (SMB), 5040, 5985 (WinRM), 8000, 8080, 8443, 47001 Port。
    *   `192.168.x.149 (Linux 獨立主機)`：開啟 21 (FTP), 22, 80 (HTTP), 以及 UDP 161 (SNMP) Port。
    *   `192.168.x.150 (Linux 獨立主機)`：開啟 22 (SSH), 8080 (HTTP) Port。
    *   `192.168.x.151 (Windows 獨立主機)`：開啟 80 (HTTP), 3389 (RDP), 8021 (FreeSWITCH) Port。
*   **NXC 憑證驗證**：
    *   使用已知域帳密 `Eric.Wallows:EricLikesRunning800` 爆破外網主機，確認其擁有 `192.168.x.147` (MS01) 的 WinRM 存取權限。

## 2. 初始存取與外網接管 (Initial Access & DMZ Compromise)
*   **Linux 獨立主機 (192.168.x.149)**：
    *   使用 [[snmp#💥 SNMP 資訊收集與敏感憑證洩漏 (snmp)|SNMP 資訊收集]] 獲取 `NET-SNMP-EXTEND-MIB` 物件，發現 password 重設腳本。利用弱密碼列表爆破 FTP 成功取得 `kiero:kiero`，下載 john 的 `id_rsa` 並 SSH 登入取得 `local.txt`。
*   **Linux 獨立主機 (192.168.x.150)**：
    *   目錄爆破發現 `/CHANGELOG`，確認為 Apache Commons Text 1.8 服務。利用 [[text4shell#💥 Apache Commons Text 遠端代碼執行 (text4shell)|Text4Shell (CVE-2022-42889)]] 繞過字串限制取得反彈 Shell，獲取 `dev` 權限與 `local.txt`。
*   **Windows 獨立主機 (192.168.x.151)**：
    *   Nmap 發現 8021 port 運行 FreeSWITCH。利用 [[freeswitch-rce#💥 FreeSWITCH Event Socket 遠端代碼執行 (freeswitch-rce)|FreeSWITCH RCE]] 漏洞腳本執行 Powershell 取得 `oscp\chris` 權限 Shell 與 `local.txt`。

## 3. 本地特權提升 (Privilege Escalation)
*   **Linux 獨立主機 (192.168.x.149)**：
    *   使用 `linpeas` 發現核心版本適用 [[dirtypipe#💥 DirtyPipe 本地特權提升 (dirtypipe)|DirtyPipe (CVE-2022-0847)]]。編譯漏洞利用程式並劫持 SUID 二進位檔 `/usr/bin/mount`，取得 `root` 權限與 `proof.txt`。
*   **Linux 獨立主機 (192.168.x.150)**：
    *   發現以 root 運行的 Java 程序在本地 8000 Port 開啟 JDWP。透過 chisel 將 8000 Port 轉回攻擊機，利用 [[jdwp-exploitation#💥 JDWP 除錯埠漏洞利用 (jdwp-exploitation)|JDWP Shellifier]] 觸發斷點注入惡意代碼，成功反彈 `root` Shell 並取得 `proof.txt`。
*   **Windows 獨立主機 (192.168.x.151)**：
    *   發現 `KiteService` 服務以 `LocalSystem` 權限運行，且 `oscp\chris` 具備對其二進位檔 `KiteService.exe` 的寫入修改權限。利用 [[service-binary-replacement#💥 服務二進位檔替換提權 (service-binary-replacement)|本地服務二進位檔替換]] 覆寫為惡意 `msfvenom` 反彈 Shell，重啟服務取得 `SYSTEM` 權限與 `proof.txt`。

## 4. 內網穿透與網域接管 (Pivoting & Domain Compromise)
*   **外網 AD 進入點 (192.168.x.147 - MS01)**：
    *   使用 `Eric.Wallows:EricLikesRunning800` WinRM 登入 MS01。
    *   列舉權限發現具備 `SeImpersonatePrivilege` 特權。使用 [[seimpersonateprivilege#💥 SeImpersonatePrivilege 與 PrintSpoofer 提權 (seimpersonateprivilege)|PrintSpoofer64]] 提權至 `nt authority\system`。
    *   經 `ipconfig` 發現雙網卡介面，在 MS01 啟動 `agent.exe` 建置 [[ligolo-ng#💥 Ligolo-ng 內網隧道與跳板建立 (ligolo-ng)|Ligolo-ng 內網隧道]]，路由通往內網網段 `10.10.63.0/24`。
*   **內網橫向移動 (10.10.x.148 - MS02)**：
    *   向內網域控 DC01 發起 [[kerberoasting#💥 域內 Kerberoasting 攻擊 (kerberoasting)|Kerberoasting 攻擊]]，導出並離線破解 MSSQL 服務帳號的憑證，取得 `oscp.exam\sql_svc:Dolphin1`（以及 `web_svc:Diamond1`）。
    *   登入 MS02 的 MSSQL，發現 `sql_svc` 具備 `sysadmin` 特權，啟用 `xp_cmdshell`。
    *   發現權限具備 `SeImpersonatePrivilege`。因內網網路通訊限制，在 MS01 的 Ligolo Agent 新增連接埠轉發監聽 `listener_add` 將流量回傳。
    *   利用 `PrintSpoofer64.exe` 以 SYSTEM 權限建立本機管理員 `admin`，並利用 [[uac-bypass#💥 Remote UAC 註冊表繞過 (uac-bypass)|Remote UAC 註冊表修改]] 設定 `LocalAccountTokenFilterPolicy` 允許 PsExec 連入。
    *   利用 `impacket-psexec` 登入 MS02 取得 `nt authority\system`，並使用 `impacket-secretsdump` 轉儲 SAM/SYSTEM 密鑰，成功取得域管理員憑證：`OSCP.exam\Administrator:7Tg9M9MZbzAokR9`。
*   **網域接管 (10.10.x.146 - DC01)**：
    *   使用網域管理員憑證配合 `impacket-psexec` 登入域控 DC01 (`10.10.63.146`)，成功取得最高 SYSTEM 控制權限與最終 `proof.txt`。

## 🔗 資料來源 (References)
* [OSCP B - HackMD](https://hackmd.io/@5JVAxiEFSz-M2n3hGZoxgQ/ByRX-vVlfg)
