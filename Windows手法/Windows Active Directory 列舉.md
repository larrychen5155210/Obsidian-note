# Windows Active Directory 列舉實作筆記

> [!abstract] 相關手法快速連結
> - [[ad-enumeration#💥 Active Directory 網域資訊列舉 (ad-enumeration)|Active Directory 網域資訊列舉]]
> - [[ad-acl-abuse#💥 AD 域內 ACL 權限濫用 (ad-acl-abuse)|AD 域內 ACL 權限濫用]]
> - [[bloodhound#💥 BloodHound 與 SharpHound 網域路徑分析 (bloodhound)|BloodHound 與 SharpHound 網域路徑分析]]
> - 相關主筆記：[[Windows 提權|Windows 提權實作筆記]]、[[Windows 列舉|Windows 系統資訊與環境列舉]]

---

# 手動列舉

> [!tip] 延伸閱讀：[[ad-enumeration#💥 Active Directory 網域資訊列舉 (ad-enumeration)|Active Directory 網域資訊列舉]]
## Windows 工具列舉

> [!tip] 相關指令庫：[[ad-enumeration#1. Windows 內建工具列舉|內建工具列舉]]
```cmd
net user /domain
```
```cmd
C:\Users\stephanie>net user /domain
The request will be processed at a domain controller for domain corp.com.

User accounts for \\DC1.corp.com

-------------------------------------------------------------------------------
Administrator            dave                     Guest
iis_service              jeff                     jeffadmin
jen                      krbtgt                   pete
stephanie
The command completed successfully.
```
```powershell
Get-WmiObject Win32_UserAccount | Select Name,domain,SID
```
```powershell
wmic useraccount get name,domain,sid
```
> [!info]
> 需要 Domain user 曾經在電腦上登入過
```powershell
PS C:\Users\jeff> Get-WmiObject Win32_UserAccount | Select Name,domain,SID

Name               domain   SID
----               ------   ---
Administrator      CLIENT75 S-1-5-21-3361712080-4014456659-608320044-500
DefaultAccount     CLIENT75 S-1-5-21-3361712080-4014456659-608320044-503
Guest              CLIENT75 S-1-5-21-3361712080-4014456659-608320044-501
offsec             CLIENT75 S-1-5-21-3361712080-4014456659-608320044-1001
WDAGUtilityAccount CLIENT75 S-1-5-21-3361712080-4014456659-608320044-504
Administrator      CORP     S-1-5-21-1987370270-658905905-1781884369-500
Guest              CORP     S-1-5-21-1987370270-658905905-1781884369-501
krbtgt             CORP     S-1-5-21-1987370270-658905905-1781884369-502
dave               CORP     S-1-5-21-1987370270-658905905-1781884369-1103
stephanie          CORP     S-1-5-21-1987370270-658905905-1781884369-1104
jeff               CORP     S-1-5-21-1987370270-658905905-1781884369-1105
jeffadmin          CORP     S-1-5-21-1987370270-658905905-1781884369-1106
iis_service        CORP     S-1-5-21-1987370270-658905905-1781884369-1109
pete               CORP     S-1-5-21-1987370270-658905905-1781884369-1123
jen                CORP     S-1-5-21-1987370270-658905905-1781884369-1124
```
```cmd
net user jeffadmin /domain
```
```cmd
C:\Users\stephanie>net user jeffadmin /domain
The request will be processed at a domain controller for domain corp.com.

User name                    jeffadmin
Full Name
Comment
User's comment
Country/region code          000 (System Default)
Account active               Yes
Account expires              Never

Password last set            9/2/2022 4:26:48 PM
Password expires             Never
Password changeable          9/3/2022 4:26:48 PM
Password required            Yes
User may change password     Yes

Workstations allowed         All
Logon script
User profile
Home directory
Last logon                   9/20/2022 1:36:09 AM

Logon hours allowed          All

Local Group Memberships      *Administrators
Global Group memberships     *Domain Users         *Domain Admins
The command completed successfully.
```
```cmd
net group /domain
```
```cmd
C:\Users\stephanie>net group /domain
The request will be processed at a domain controller for domain corp.com.

Group Accounts for \\DC1.corp.com

-------------------------------------------------------------------------------
*Cloneable Domain Controllers
*Debug
*Development Department
*DnsUpdateProxy
*Domain Admins
*Domain Computers
*Domain Controllers
*Domain Guests
*Domain Users
*Enterprise Admins
*Enterprise Key Admins
*Enterprise Read-only Domain Controllers
*Group Policy Creator Owners
*Key Admins
*Management Department
*Protected Users
*Read-only Domain Controllers
*Sales Department
*Schema Admins
The command completed successfully.
```
```cmd
net group "Sales Department" /domain
```
```cmd
C:\Tools> net group "Sales Department" /domain
The request will be processed at a domain controller for domain corp.com.

Group name     Sales Department
Comment

Members

-------------------------------------------------------------------------------
pete                     stephanie
The command completed successfully.
```
```powershell
net view \\web04
```
```powershell
PS C:\Tools> net view \\web04
Shared resources at \\web04



Share name  Type  Used as  Comment

-------------------------------------------------------------------------------
backup      Disk
The command completed successfully.
```

## Powershell 腳本列舉

> [!tip] 相關指令庫：[[ad-enumeration#2. PowerShell 自建 LDAP 查詢 (DirectorySearcher)|PowerShell 自建 LDAP 查詢]]
```powershell
# Store the domain object to the $domainObj variable
$domainObj = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()

# Store the PdcRoleOwner name to the $PDC variable
$PDC = $domainObj.PdcRoleOwner.Name

# Store the Distinguished Name variable into the $DN variable
$DN = ([adsi]'').distinguishedName

# Store the LDAP ADsPath into the $LDAP variable
$LDAP = "LDAP://$PDC/$DN"

$direntry = New-Object System.DirectoryServices.DirectoryEntry($LDAP)

$dirsearcher = New-Object System.DirectoryServices.DirectorySearcher($direntry)
$dirsearcher.filter="samAccountType=805306368"
$result = $dirsearcher.FindAll()

Foreach($obj in $result)
{
    Foreach($prop in $obj.Properties)
    {
        $prop
    }

    Write-Host "-------------------------------"
}
```
- 參數化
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
    ```
    ```powershell
    Import-Module .\function.ps1
    ```
    - 列舉 user
        ```powershell
        LDAPSearch -LDAPQuery "(samAccountType=805306368)"    # 精準度較高
        ```
        ```powershell
        LDAPSearch -LDAPQuery "(objectclass=user)"
        ```
    - 列舉 group
        ```powershell
        LDAPSearch -LDAPQuery "(samAccountType=268435456)"    # 精準度較高
        ```
        ```powershell
        LDAPSearch -LDAPQuery "(objectclass=group)"
        ```
    - 列舉單一 user / group 資訊
        ```powershell
        LDAPSearch -LDAPQuery "(cn=Service Personnel)"
        ```
        ```powershell
        LDAPSearch -LDAPQuery "(distinguishedName=CN=Service Personnel,CN=Users,DC=corp,DC=com)"
        ```
        ```powershell
        LDAPSearch -LDAPQuery "(cn=Service Personnel)" | select -Expand Properties
        ```
        ```powershell
        LDAPSearch -LDAPQuery "(cn=Service Personnel)" | select member
        ```
## PowerView

> [!tip] 相關指令庫：[[ad-enumeration#3. PowerView 常用列舉指令|PowerView 常用列舉指令]]
- **工具下載**：[PowerView.ps1 (PowerShellMafia/PowerSploit GitHub)](https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/PowerView.ps1)
- **官方文檔**：[PowerView Recon Documentation](https://powersploit.readthedocs.io/en/latest/Recon/)

```powershell
Import-Module .\PowerView.ps1
```

### 列舉 Domain 資訊
```powershell
Get-NetDomain
```
```powershell
Get-Domain
```
```powershell
 Get-NetDomainController
```
### 列舉 user
```powershell
Get-NetUser | select cn
```
```powershell
Get-DomainUser | select cn
```
### 列舉 group
```powershell
Get-NetGroup | select cn
```
```powershell
Get-DomainGroup | select cn
```
### 列舉單一 user / group 資訊
```powershell
Get-DomainGroup -Idetity "Service Personnel" -Properties *
```
> [!info]
> - PowerView 第一個參數會自動綁到 -Identity
>     Get-DomainUser xxx 等價於 Get-DomainUser -Identity xxx
> - -Identity 參數支援 : 
>     - cn
>     - samAccountName（最穩）
>     - distinguishedName
>     - ObjectSID
> - PowerView 預設只抓取常用欄位，-Properties * 列出全部 LDAP 屬性
```powershell
Get-DomainGroup -Idetity "Service Personnel" -Properties * | select member
```
### 作業系統列舉
```powershell
Get-NetComputer | select operatingsystem,dnshostname
```
```powershell
Get-NetComputer -dnshostname xxxxx.corp.com -Properties *
```
### 已登入 user 列舉
```powershell
# 通常會 Access is denied | -Verbose 列出詳細錯誤資訊
Get-NetSession -ComputerName files04 -Verbose
```
[PsLoggedOn](https://learn.microsoft.com/en-us/sysinternals/downloads/psloggedon)
```powershell
.\PsLoggedon.exe \\files04
```
```powershell
PS C:\Tools\PSTools> .\PsLoggedon.exe \\files04

PsLoggedon v1.35 - See who's logged on
Copyright (C) 2000-2016 Mark Russinovich
Sysinternals - www.sysinternals.com

Users logged on locally:
     <unknown time>             CORP\jeff
Unable to query resource logons
```

### 服務主體名稱 (SPN) 列舉
> [!info]
> 「某個服務 + 在哪台主機上」的唯一標識
> 與 Active Directory 中的特定服務帳戶關聯
- 列舉所有具有 SPN 的用戶
    ```powershell
    Get-NetUser -SPN | select samaccountname,serviceprincipalname
    ```
    ```powershell
    PS C:\Tools> Get-NetUser -SPN | select samaccountname,serviceprincipalname

    samaccountname serviceprincipalname
    -------------- --------------------
    krbtgt         kadmin/changepw
    iis_service    {HTTP/web04.corp.com, HTTP/web04, HTTP/web04.corp.com:80}
    ```
- 列舉單一用戶 SPN
    ```cmd
    setspn -L iis_service
    ```
    ```cmd
    c:\Tools>setspn -L iis_service
    Registered ServicePrincipalNames for CN=iis_service,CN=Users,DC=corp,DC=com:
            HTTP/web04.corp.com
            HTTP/web04
            HTTP/web04.corp.com:80
    ```
- DNS 解析
```cmd
nslookup.exe web04.corp.com
```

### 權限列舉
- 本地管理員列舉
    ```powershell
    Find-LocalAdminAccess
    ```
- 存取控制清單(ACL)列舉
    ```powershell
    Convert-NameToSid stephanie
    ```
    ```powershell
    Convert-SidToName S-1-5-21-1987370270-658905905-1781884369-1104
    ```
    > [!info]
    > - Get-ObjectAcl -Identity cn / samAccountName / distinguishedName / ObjectSID
    >     ⮕ 誰對這個 user/ group，有什麼權限
    > - Get-ObjectAcl -SecurityIdentifier ObjectSID 🔥
    >     ⮕ 這個 user/ group 對哪一個 user/ group，有什麼權限
    ```powershell
    Get-ObjectAcl -Identity stephanie
    ```
    ```powershell
    Get-ObjectAcl -SecurityIdentifier S-1-5-21-1987370270-658905905-1781884369-1104
    ```
    ```powershell
    Get-ObjectAcl | Where-Object {$_.SecurityIdentifier -eq "S-1-5-21-1987370270-658905905-1781884369-1104"}
    ```
    ```powershell
    Get-ObjectAcl | Where-Object {$_.SecurityIdentifier -eq "S-1-5-21-1987370270-658905905-1781884369-1104"} | select ObjectDN,ObjectSID,AceType,ActiveDirectoryRights
    ```
    ```powershell
    PS C:\Tools> Get-ObjectAcl | Where-Object {$_.SecurityIdentifier -eq "S-1-5-21-1987370270-658905905-1781884369-1104"} | select ObjectDN,ObjectSID,AceType,ActiveDirectoryRights

    ObjectDN                                ObjectSID                                           AceType ActiveDirectoryRights
    --------                                ---------                                           ------- ---------------------
    CN=Management Department,DC=corp,DC=com S-1-5-21-1987370270-658905905-1781884369-1126 AccessAllowed            GenericAll
    ```
- 可利用權限
    |    權限    | 說明 |
    |:----------:|:----:|
    | GenericAll | 完全控制 |
    | WriteDacl | 可修改 ACL |
    | WriteOwner | 可修改擁有者 |

- 其他語法
    ```powershell
    PS C:\Tools> Get-ObjectAcl -Identity "Management Department" | ? {$_.ActiveDirectoryRights -eq "GenericAll"} | select SecurityIdentifier,ActiveDirectoryRights

    SecurityIdentifier                            ActiveDirectoryRights
    ------------------                            ---------------------
    S-1-5-21-1987370270-658905905-1781884369-512             GenericAll
    S-1-5-21-1987370270-658905905-1781884369-1104            GenericAll
    S-1-5-32-548                                             GenericAll
    S-1-5-18                                                 GenericAll
    S-1-5-21-1987370270-658905905-1781884369-519             GenericAll
    ```
    ```powershell
    PS C:\Tools> "S-1-5-21-1987370270-658905905-1781884369-512","S-1-5-21-1987370270-658905905-1781884369-1104","S-1-5-32-548","S-1-5-18","S-1-5-21-1987370270-658905905-1781884369-519" | Convert-SidToName
    CORP\Domain Admins
    CORP\stephanie
    BUILTIN\Account Operators
    Local System
    CORP\Enterprise Admins
    ```

### Domain shares 列舉
```powershell
Find-DomainShare
```
```powershell
Find-DomainShare -CheckShareAccess
```
```powershell
PS C:\Tools> Find-DomainShare -CheckShareAccess

Name                  Type Remark                 ComputerName
----                  ---- ------                 ------------
NETLOGON                 0 Logon server share     DC1.corp.com
SYSVOL                   0 Logon server share     DC1.corp.com
docshare                 0 Documentation purposes FILES04.corp.com
Important Files          0                        FILES04.corp.com
Users                    0                        FILES04.corp.com
ADMIN$          2147483648 Remote Admin           client74.corp.com
C$              2147483648 Default share          client74.corp.com
ADMIN$          2147483648 Remote Admin           client75.corp.com
C$              2147483648 Default share          client75.corp.com
```
```powershell
PS C:\Tools> ls '\\FILES04.corp.com\Important Files'


    Directory: \\FILES04.corp.com\Important Files


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         3/28/2026   1:35 AM             78 proof.txt
```

# 自動列舉

> [!tip] 延伸閱讀：[[bloodhound#💥 BloodHound 與 SharpHound 網域路徑分析 (bloodhound)|BloodHound 與 SharpHound 網域路徑分析]]
- [SharpHound](https://github.com/SpecterOps/SharpHound/releases) : 收集 AD 數據
- BloodHound : 分析 AD 數據

## SharpHound
```powershell
Import-Module .\Sharphound.ps1
```
```powershell
Get-Help Invoke-BloodHound
```
```powershell
# -OutputPrefix zip檔名前綴
Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\Users\stephanie\Desktop\ -OutputPrefix "VM1"
```
- 其他方法
    bloodhound-python (kali 內建工具)
    ```bash
    sudo bloodhound-python -u stephanie -p 'LegmanTeamBenzoin!!' -d corp.com -ns 192.168.189.70 -c all
    # -ns, nameserver 通常是 Domain Controller
    ```
    
## BloodHound
```bash
sudo apt install bloodhound
```
```bash
sudo neo4j start
```
```bash
# 預設 username / password
neo4j / neo4j    # 改密碼為 password
```
```bash
sudo vim /etc/bhapi/bhapi.json
```
```bash
{
  "database": {
    "addr": "localhost:5432",
    "username": "_bloodhound",
    "secret": "bloodhound",
    "database": "bloodhound"
  },
  "neo4j": {
    "addr": "localhost:7687",
    "username": "neo4j",
    "secret": "password"
  },
  "default_admin": {
    "principal_name": "admin",
    "password": "admin",
    "first_name": "Bloodhound",
    "last_name": "Kali"
  }
}
```
```bash
bloodhound    # admin / admin
```
# Lab 補充
- GenericAll
```cmd
net user robert password /domain
```
```cmd
net group "Management Department" stephanie /add /domain
```

---

## 🔗 資料來源 (References)
- [HackMD 原始筆記 - Windows Active Directory 列舉](https://hackmd.io/@5JVAxiEFSz-M2n3hGZoxgQ/S15EzCAq-l)
- [PowerView.ps1 - PowerShellMafia/PowerSploit GitHub 倉庫](https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/PowerView.ps1)
