# 💥 DirtyPipe 本地特權提升 (dirtypipe)

本文件說明 Linux 核心漏洞 DirtyPipe (CVE-2022-0847) 的漏洞成因、檢測方法以及提權利用步驟。

---

## 🔍 漏洞成因與原理

**DirtyPipe (CVE-2022-0847)** 是 Linux 核心中的一個本地特權提升漏洞。漏洞存在於 Linux 核心的管道（pipe）快取機制中，允許未授權用戶向唯讀檔案寫入任意資料。

其成因主要是在管道緩衝區結構（`pipe_buffer`）中，負責標記寫入權限的 `PIPE_BUF_FLAG_CAN_MERGE` 旗標未被正確重設。當攻擊者利用 `splice()` 系統呼叫將唯讀檔案的快取頁面導入管道，接著向管道寫入新資料時，核心會錯誤地允許將這些資料合併寫入該快取頁面，進而修改磁碟上的唯讀檔案。

最常見的提權方式是藉此篡改具備 **SUID** 權限的二進位檔（例如 `/usr/bin/mount`），向其中寫入特權代碼或以 root 權限寫入惡意庫，從而引導執行並獲取 Root 權限。

---

## 🛠️ 常見利用與繞過技巧

### 1. 漏洞檢測 / 資訊收集
漏洞受影響核心版本：`5.8 <= Linux Kernel < 5.16.11`、`5.15.25`、`5.10.102`。

列出當前系統的核心版本：
```bash
uname -r
```

### 2. 基本利用方法
若核心版本在受影響範圍內，可透過 Exploit-DB 中的 `50808` 或相關 PoC 進行提權。

1. **下載與編譯漏洞利用源碼**：
   在攻擊機編譯（若目標機器缺少 gcc，可使用 `-static` 靜態編譯）：
   ```bash
   gcc 50808.c -o exploit -static -s -O3
   ```
2. **尋找本機 SUID 程式**：
   ```bash
   find / -perm -4000 -type f 2>/dev/null
   ```
3. **執行漏洞利用程式**：
   將編譯好的 `exploit` 上傳至目標機器的 `/tmp`，並傳入一個 SUID 程式作為參數：
   ```bash
   chmod +x ./exploit
   ./exploit /usr/bin/mount
   ```
4. **取得 Root 權限**：
   漏洞利用程式會暫時修改該 SUID 程式，執行後成功彈回 root shell。

---

# 實戰關聯
*   **靶機應用實例**：
    *   [[OSCP-B]]（在 192.168.x.149 獨立主機上，透過 `linpeas` 發現核心版本 `5.9.0-generic` 適用 DirtyPipe。上傳編譯好的靜態 exploit，並以 SUID 二進位檔 `/usr/bin/mount` 作為參數執行，成功獲取 Root 權限並讀取 `proof.txt`）。
