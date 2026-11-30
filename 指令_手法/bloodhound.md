# 💥 BloodHound 與 SharpHound 網域路徑分析 (bloodhound)

本文件說明利用 SharpHound 收集 Active Directory 網域關係數據，並配合 BloodHound / Neo4j 圖形化資料庫進行最短特權提升與橫向移動路徑分析的原理與實務操作。

---

## 🔍 漏洞成因與原理

Active Directory 環境隨著組織架構擴展，常累積錯綜複雜的群組巢狀關聯、物件委派權限 (DACL)、本機管理員存取權與工作階段 (Session)。單純依靠人工文字查詢極難看出跨越多層跳板的最短攻擊路徑。

**BloodHound** 將 AD 中的使用者、電腦、群組、GPO、OU 等物件抽象化為「節點 (Nodes)」，並將物件之間的控制權限（如 `MemberOf`、`AdminTo`、`GenericAll`、`WriteDacl`、`HasSession` 等）抽象化為「邊 (Edges)」，利用圖論演算法（Graph Theory）快速找出從低權限網域帳號通往「Domain Admins」的最短路徑。

---

## 🛠️ 常見利用與繞過技巧

### 1. SharpHound 數據收集 (目標機端)

*   **PowerShell 模組收集**：
    ```powershell
    Import-Module .\Sharphound.ps1

    # 收集全部數據 (All Collection Methods)
    Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\Users\Public\ -OutputPrefix "VM1"
    ```
    執行完畢後會於指定目錄生成含有多個 JSON 檔案的 `.zip` 壓縮檔。

*   **使用 bloodhound-python (Kali 攻擊機遠端收集)**：
    若無法直接在目標主機上執行 SharpHound，且具備一組有效網域帳密，可直接從攻擊機遠端透過 LDAP/SMB 收集數據：
    ```bash
    sudo bloodhound-python -u <username> -p '<password>' -d <domain.com> -ns <DC_IP> -c all
    ```

### 2. Neo4j 資料庫配置與啟動 (攻擊機端)

BloodHound 依賴 Neo4j 圖形資料庫存放關聯圖譜：
```bash
# 1. 啟動 Neo4j 服務
sudo neo4j start

# 2. 開啟瀏覽器訪問 http://localhost:7474
# 預設帳號/密碼為 neo4j / neo4j，首次登入需修改密碼 (如改為 password)
```

若使用較新版 BloodHound (CE) 或特定版本 API，需配置 `/etc/bhapi/bhapi.json`：
```json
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

### 3. BloodHound 圖形化分析
1. 於終端機啟動主程式：
   ```bash
   bloodhound
   ```
2. 輸入憑證登入後，將收集產生的 `.zip` 檔案拖曳進介面完成上傳導入。
3. 常用內建查詢分析：
   - `Find Shortest Paths to Domain Admins`（尋找通往域管理員的最短路徑）
   - `Find Principals with DCSync Rights`（查詢具備 DCSync 權限的帳戶）
   - `Shortest Paths to High Value Targets`（尋找高價值目標路徑）

---

# 實戰關聯
*   **靶機應用實例**：
    *   [[Windows Active Directory 列舉]]（在獲得一般域帳戶 `stephanie` 後，使用 SharpHound 全面收集網域物件與連線資訊，並將數據傳回 Kali 端 BloodHound 進行關聯分析，成功發掘當前用戶對 `Management Department` 群組具備 `GenericAll` 控制權限的提權鏈路）。
