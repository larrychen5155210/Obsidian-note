# 💥 Active Directory 網域資訊列舉 (ad-enumeration)

本文件說明在 Active Directory (AD) 網域環境中，利用 Windows 內建指令、PowerShell 自建 LDAP 查詢腳本，以及 PowerView 滲透模組進行網域使用者、群組、電腦主機、登入工作階段 (Session)、SPN 與網路共享手動列舉的方法。

---

## 🔍 漏洞成因與原理

Active Directory 作為企業核心目錄服務，採用 LDAP (輕量型目錄存取協定)、RPC 與 SMB 提供全域集中式驗證與資源存取。在預設情況下：
- **任意經認證的網域使用者 (Authenticated Users)** 皆擁有讀取絕大多數 AD 物件（如 User、Group、Computer、GPO、SPN 等）的預設權限。
- 透過查詢域控 (Domain Controller) 上的 LDAP 目錄資料庫，攻擊者或滲透人員能夠快速繪製全域網路架構、識別高特權管理員、尋找橫向移動目標主機與尋找潛在攻擊途徑（如 Kerberoasting 目標、弱配置共享）。

---

## 🛠️ 常見利用與繞過技巧

### 1. Windows 內建工具列舉
在不依賴第三方腳本或執行檔的情況下，使用系統內建命令進行快速資訊收集：
```cmd
:: 查詢全域使用者清單
net user /domain

:: 查詢特定網域帳號詳細屬性與所屬群組
net user <username> /domain

:: 查詢網域所有安全性群組
net group /domain

:: 查詢特定群組成員 (如 Sales Department 或 Domain Admins)
net group "<group_name>" /domain

:: 查詢目標主機之共享資源
net view \\<target_host>

:: 使用 WMI 查詢曾在本機登入過的網域使用者與 SID
wmic useraccount get name,domain,sid
```

### 2. PowerShell 自建 LDAP 查詢 (DirectorySearcher)
當環境限制執行 PowerView 或 PowerShell 腳本下載時，可直接使用 .NET 內建的 `System.DirectoryServices` 命名空間自定義函式查詢 LDAP：
```powershell
function LDAPSearch {
    param (
        [string]$LDAPQuery
    )

    $PDC = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain().PdcRoleOwner.Name
    $DistinguishedName = ([adsi]'').distinguishedName
    $DirectoryEntry = New-Object System.DirectoryServices.DirectoryEntry("LDAP://$PDC/$DistinguishedName")
    $DirectorySearcher = New-Object System.DirectoryServices.DirectorySearcher($DirectoryEntry, $LDAPQuery)

    return $DirectorySearcher.FindAll()
}

# 查詢網域使用者 (samAccountType=805306368 為使用者物件精確過濾)
LDAPSearch -LDAPQuery "(samAccountType=805306368)"

# 查詢網域群組 (samAccountType=268435456 為群組物件精確過濾)
LDAPSearch -LDAPQuery "(samAccountType=268435456)"

# 查詢特定物件詳情與群組成員 (member 屬性)
LDAPSearch -LDAPQuery "(cn=Service Personnel)" | select -Expand Properties
LDAPSearch -LDAPQuery "(cn=Service Personnel)" | select member
```

### 3. PowerView 常用列舉指令
[PowerView](https://powersploit.readthedocs.io/en/latest/Recon/) 是 PowerSploit 套件中強大的網域資訊探勘工具：

```powershell
# 載入模組
Import-Module .\PowerView.ps1

# 1. 網域基礎架構
Get-Domain
Get-NetDomainController

# 2. 使用者與群組
Get-DomainUser | select cn, samaccountname
Get-DomainGroup | select cn
Get-DomainGroup -Identity "Service Personnel" -Properties * | select member

# 3. 網域電腦與作業系統
Get-NetComputer | select operatingsystem, dnshostname
Get-NetComputer -dnshostname web04.corp.com -Properties *

# 4. 服務主體名稱 (SPN) - Kerberoasting 偵察
Get-NetUser -SPN | select samaccountname, serviceprincipalname

# 5. 目前登入使用者與工作階段 (Session)
Get-NetSession -ComputerName <target_host> -Verbose
# 配合 Sysinternals 工具查詢
.\PsLoggedon.exe \\<target_host>

# 6. 本機管理員權限搜尋
Find-LocalAdminAccess

# 7. 網域共享檔案列舉
Find-DomainShare
Find-DomainShare -CheckShareAccess
```

> [!TIP]
> `setspn -L <username>` 亦可用於單獨列出特定帳戶註冊的 SPN。

---

# 實戰關聯
*   **靶機應用實例**：
    *   [[Windows Active Directory 列舉]]（在取得網域主機低權限 shell 後，使用 `net user /domain`、自製 `LDAPSearch` 函式以及 `PowerView` 系統性列舉出網域控制器、高權限群組、註冊 SPN 的服務帳戶 `iis_service`，以及開放存取的網域共享 `Important Files`）。
