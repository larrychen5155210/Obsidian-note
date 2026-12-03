# 💥 Web 模糊測試與網頁路徑爆破 (web-fuzzing)

本文件彙整滲透測試中常用的 Web 模糊測試 (Fuzzing) 與網頁路徑／目錄爆破工具（包含 `feroxbuster`、`gobuster`、`dirsearch` 與 `ffuf`）之原理、常用參數、字典選擇策略與實戰應用。

---

## 🔍 漏洞成因與原理

在滲透測試中，Web 應用程式常會存在未在首頁連結中公開的隱藏目錄、備份檔案、管理後台、API 端點，或是未公開的輸入參數（例如 LFI 本地檔案包含所使用的參數）。為了識別這些隱藏的攻擊面，需透過字典進行大量 HTTP 請求探測，並依據伺服器回傳的 **HTTP 狀態碼**（如 `200`、`301`、`302`、`403`）與 **回應大小 (Response Size)** 等特徵，過濾雜訊並篩選出有效的路徑或參數。

> [!NOTE]
> * **`feroxbuster`**：基於 Rust 開發，支援自動遞迴掃描（`-d`），適合深度列舉多層目錄結構。
> * **`gobuster`**：基於 Go 語言開發，支援目錄爆破（`dir` 模式），執行輕量快速，參數直覺。
> * **`dirsearch`**：Python 開發的網頁路徑掃描工具，內建豐富副檔名處理與狀態碼篩選（`-i`）。
> * **`ffuf` (Fuzz Faster U Fool)**：基於 Go 語言的高效能通用 Web Fuzzer，除了目錄與檔案爆破外，更擅長針對 `GET`/`POST` 參數、Cookie 或 Header 中的 `FUZZ` 關鍵字進行精準模糊測試與回應大小過濾（`-fs`）。

---

## 🛠️ 常見利用與繞過技巧

### 1. 網頁目錄與檔案爆破 (Directory / File Fuzzing)

#### A. Feroxbuster
基本目錄爆破並僅顯示 HTTP 200 回應：
```bash
feroxbuster -u http://<Target-IP>/ -t 50 -s 200
```

指定字典、常見副檔名與遞迴深度（`-d 2`）：
```bash
feroxbuster -u http://<Target-IP>/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 50 -d 2 -s 200
```

針對已發現的子目錄進行二次爆破：
```bash
feroxbuster -u http://<Target-IP>/election/ -w /usr/share/wordlists/dirb/common.txt -x php -s 200 -t 50 -d 2
```
*   `-u` / `--url`：指定目標 URL。
*   `-w`：指定字典路徑。
*   `-x`：指定要附加探測的副檔名（如 `php,txt,html`）。
*   `-t`：設定並行執行緒數量（如 `50`）。
*   `-s`：僅顯示指定 HTTP 狀態碼（如 `200`）。
*   `-d`：設定遞迴掃描深度（預設會持續遞迴，實戰中常設為 `2` 以控制掃描時間）。

#### B. Gobuster
基本目錄爆破：
```bash
gobuster dir -u http://<Target-IP>/ -w /usr/share/wordlists/dirb/common.txt -t 50
```

指定副檔名並排除無效／未授權狀態碼（`-b 403,404`）：
```bash
gobuster dir -u http://<Target-IP>/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 50 -b 403,404
```

當小字典無結果時，改用較大型或全小寫字典進行掃描：
```bash
gobuster dir -u http://<Target-IP>/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -b 403,404 -t 50
```
```bash
gobuster dir -u http://<Target-IP>/ -w /usr/share/wordlists/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-medium.txt -x php,txt,html -t 50
```
*   `dir`：啟用目錄／檔案爆破模式。
*   `-x`：指定探測的副檔名。
*   `-b`：黑名單排除特定狀態碼（如 `403,404`）。

#### C. Dirsearch
使用內建字典並只顯示指定狀態碼（`-i 200`，支援 HTTP 與 HTTPS）：
```bash
dirsearch -u https://<Target-IP>:12380/ -i 200
```

指定自訂字典進行目錄爆破：
```bash
dirsearch -u http://<Target-IP>/ -w /usr/share/wordlists/dirb/common.txt
```
*   `-i`：Include 僅顯示指定的 HTTP 狀態碼。

#### D. ffuf（目錄與檔案爆破）
搭配副檔名與狀態碼白名單匹配（`-mc`）：
```bash
ffuf -u "http://<Target-IP>/FUZZ" -w /usr/share/wordlists/dirb/common.txt -e .php,.txt,.html -mc 200,301,302
```

使用 `-fc` 排除特定狀態碼雜訊：
```bash
ffuf -u "http://<Target-IP>/FUZZ" -w /usr/share/wordlists/dirb/common.txt -fc 404,403
```
*   `-e`：指定要爆破的檔案副檔名（需包含 `.`）。
*   `-mc`：Match Code，僅保留指定狀態碼的回應。
*   `-fc`：Filter Code，過濾並隱藏指定狀態碼的回應。

---

### 2. 參數模糊測試 (Parameter Fuzzing)

當懷疑某個動態頁面（例如登入後的後台頁面）存在未公開的 GET 參數（如可能觸發 LFI 的參數），可使用 `ffuf` 搭配 SecLists 的參數名稱字典進行模糊測試：
```bash
ffuf -u "http://<Target-IP>/welcome.php?FUZZ=../../../../../../etc/passwd" -w /usr/share/wordlists/seclists/Discovery/Web-Content/burp-parameter-names.txt -b "PHPSESSID=xxxxxxxx" -fs <預設回應大小>
```
*   `FUZZ`：放置於欲測試的參數名稱位置。
*   `-w`：使用常見參數字典（如 `burp-parameter-names.txt` 或 `common.txt`）。
*   `-b`：攜帶已登入的 Session Cookie，繞過身份驗證限制。
*   `-fs`：Filter Size，過濾掉預設無效回應的固定位元組大小（先不加 `-fs` 觀察預設大小，再帶入過濾），僅顯示回應長度異常的有效參數。

---

### 3. 進階技巧與字典選擇策略

1. **字典漸進切換策略**：
   * 第一階段建議先以 `/usr/share/wordlists/dirb/common.txt` 快速探測常見目錄與檔案。
   * 若小字典掃描無果，務必更換為較大的字典（如 `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` 或 `seclists` 中的 `DirBuster-2007_directory-list-lowercase-2.3-medium.txt`），避免遺漏非典型命名目錄。
2. **二次列舉與深度控制**：
   * 若在根目錄掃描到 `/robots.txt` 或特定子目錄（如 `/election`），應針對該路徑進行二次爆破，或於 `feroxbuster` 使用 `-d 2` 進行遞迴列舉。
3. **雜訊過濾**：
   * 遇到大量 `403` / `404` 或統一重導向頁面時，應善用狀態碼過濾（`-s 200`、`-b 403,404`、`-fc`、`-i 200`）或回應長度過濾（`-fs`）快速定位有效端點。

---

# 實戰關聯
*   **靶機應用實例**：
    *   [[OSCP-A]]（使用 `feroxbuster` 目錄爆破發現 `/api/heartbeat` 端點，進而利用 Aerospike UDF RCE 取得 Shell）。
    *   [[OSCP-B]]（目錄爆破發現 `/CHANGELOG`，識別為 Apache Commons Text 1.8 並利用 Text4Shell 漏洞取得 Shell）。
    *   [[OSCP-C]]（對 8000 Port 使用 `feroxbuster` 列舉出 `/partner/db` SQLite 資料庫檔案，導出憑證並破解密碼）。
    *   [[Amaterasu]]（使用 `gobuster` 對 33414 Port 進行目錄爆破，發現 `/help` 洩漏 API 接口）。
    *   [[Blogger]]（使用 `gobuster` 爆破目錄發現 `/assets/fonts/blog/` 底下架設的 WordPress 網站）。
    *   [[DC-9]]（先以 `gobuster` 爆破目錄，後於登入狀態下使用 `ffuf` 攜帶 `PHPSESSID` 與 `-fs` 爆破出 `file` GET 參數，觸發 LFI 讀取 `/etc/knockd.conf`）。
    *   [[Election1]]（從 `/robots.txt` 發現 `/election` 後，使用 `feroxbuster` 對該目錄進行二次爆破，尋獲 `/election/card.php` 與 `/election/admin/`）。
    *   [[Gaara]]（預設 `common.txt` 無果後，改用 `gobuster` 搭配 `directory-list-2.3-medium.txt` 成功發現隱藏目錄 `/Cryoserver`）。
    *   [[InsanityHosting]]（使用 `dirsearch` 目錄爆破發現 `/news/`、`/monitoring/` 與 `/webmail/`）。
    *   [[Potato]]（使用 `gobuster` 爆破發現敏感目錄 `/admin` 管理員登入頁面）。
    *   [[SoSimple]]（使用 `feroxbuster` 搭配 `-d 2 -s 200` 爆破出 WordPress 目錄結構與特有路徑）。
    *   [[Stapler]]（使用 `dirsearch` 對 HTTPS 12380 Port 掃描發現 `/robots.txt`，進而找出 `/blogblog/` WordPress 網站）。
    *   [[Tre]]（使用 `feroxbuster` / `ffuf` 目錄爆破發現 `/mantisbt/config/a.txt` 資料庫設定檔與 `/adminer.php` 登入介面）。
    *   [[Vegeta1]]（使用 `gobuster` 搭配 `DirBuster-2007_directory-list-lowercase-2.3-medium.txt` 發現隱藏路徑 `/bulma/`）。
