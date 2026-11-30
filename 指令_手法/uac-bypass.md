# 💥 Remote UAC 註冊表繞過 (uac-bypass)

本文件說明 Windows 中 Remote UAC (User Account Control) 機制造成的限制，以及如何透過修改註冊表進行繞過與接管利用。

---

## 🔍 漏洞成因與原理

在 Windows 環境中，當遠端用戶使用本機系統管理員帳戶（非網域管理員）透過網路連線（如 SMB/WMI/PsExec/WinRM）存取主機時，會受到 **Remote UAC (User Account Control) 限制過濾** 的阻擋。

即使該帳戶屬於本地 `Administrators` 群組，Windows 預設會將該連接的安全權限 Token 限制為普通用戶等級（即 Remote UAC 啟用），這會導致遠端管理連線（如 `impacket-psexec` 寫入 `ADMIN$` 或 `C$` 共享）時被拒絕訪問，出現 `share ADMIN$ is not writable` 的錯誤。

要放寬此限制，必須使 Windows 信任本地管理員的網絡登入權限。這可以透過修改註冊表鍵值 `LocalAccountTokenFilterPolicy` 來實現：
*   若值為 `0` (預設值或未設定)：啟用遠端 UAC 限制（阻擋非 RID 500 本地管理員的遠端高權限登入）。
*   若值為 `1`：停用遠端 UAC 限制（允許所有本地管理員組帳戶透過網絡連線直接獲得完整權限 Token）。

> [!CAUTION]
> 停用此限制是極高的安全隱患，通常用於滲透測試中的後門配置或權限維護。

---

### 🛡️ 橫向移動與協定對 Remote UAC 的行為差異
在內網滲透橫向移動時，不同的工具與通訊協定受 Remote UAC 的影響有所不同：
*   **WMI / SMB / PsExec**：
    *   受 Remote UAC 限制。
    *   **本機管理員 (RID 500 `Administrator`)**：不受限制，可直接獲得高權限存取。
    *   **網域使用者 (Domain User 且為本地管理者群組)**：不受限制，直接擁有完整管理員權限。
    *   **本機一般管理員 (非 RID 500)**：會被過濾權限（無法寫入 `ADMIN$`、無法遠端執行高權限命令），需透過修改 `LocalAccountTokenFilterPolicy=1` 解除限制。
*   **WinRM (PowerShell Remoting / Evil-WinRM)**：
    *   **預設不受 Remote UAC 限制**。只要該帳號名列於目標主機的 `BUILTIN\Administrators` 或 `Remote Management Users` 群組中，皆可直接連入並具備完整特權。

---

## 🛠️ 常見利用與繞過技巧

### 1. 漏洞檢測 / 資訊收集
*   **查詢註冊表狀態**：
    在具有 SYSTEM 或高權限的本地命令行環境下，查詢遠端 UAC 註冊表鍵值：
    ```cmd
    reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v LocalAccountTokenFilterPolicy
    ```
    *若系統提示找不到對應的鍵值，代表使用預設設定（即值為 0，Remote UAC 限制生效）。*

---

### 2. 基本利用方法 (修改註冊表繞過 UAC)
當透過本地提權漏洞（如 PrintSpoofer、Potato 等）獲得 SYSTEM 權限後，若需要從外部以其他本地管理員用戶進行 `psexec` 橫向移動接管，可修改此鍵值：

1. **添加/修改註冊表值為 1**：
   ```cmd
   reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f
   ```
2. **驗證遠端存取**：
   此時，攻擊機可再次使用先前建立的本地管理員帳密透過 `impacket-psexec` 成功獲得 SYSTEM 控制權：
   ```bash
   impacket-psexec <USERNAME>:<PASSWORD>@<TARGET_IP>
   ```

---

# 實戰關聯
*   **靶機應用實例**：
    *   [[Windows Active Directory 橫向移動]]（在進行 WMI 與 PsExec 橫向移動時，分析 Remote UAC 限制對 Domain User 與 Local Administrator 的不同行為模式，並選擇使用不受限制的 WinRM 或修改註冊表達成遠端執行）。
    *   [[OSCP-B]]（在內網橫向移動至 MS02 `10.10.63.148` 時，透過 MSSQL `xp_cmdshell` 配合 `PrintSpoofer64.exe` 以 SYSTEM 權限建立了本地管理員 `admin:password`。但嘗試在攻擊機使用 `impacket-psexec` 登入時遭到 Remote UAC 限制阻擋（提示 `ADMIN$` 不可寫）。利用 PrintSpoofer 修改 MS02 註冊表 `LocalAccountTokenFilterPolicy` 為 `1` 後，順利以 `impacket-psexec` 接管 MS02 SYSTEM 權限並轉儲 SAM/SYSTEM hashes）。
