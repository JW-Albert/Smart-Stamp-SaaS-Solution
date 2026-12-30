# 安裝與部署

本頁依 repo 內的腳本整理，尚未在實機上驗證，專案也未經公開部署審查。所有指令都從專案根目錄執行。

## 腳本

| 腳本 | 作用 |
| --- | --- |
| `scripts/install.sh` | 以 apt 安裝 MariaDB、Node.js、Python 3.13 等套件，啟用 MariaDB 服務，建立兩個虛擬環境並安裝相依套件 |
| `scripts/quick_setup.sh` | 建立資料表與帳號，並詢問是否寫入測試資料；需以參數傳入資料庫 root 密碼，密碼可能留在 shell 紀錄中 |
| `scripts/generate_keys.sh` | 產生 RS256 金鑰對，並把公鑰複製給示範網站；會覆蓋既有金鑰 |
| `scripts/start_all.sh`、`status.sh`、`stop_all.sh` | 啟動、查看與停止四個服務，日誌在 `scripts/logs/` |

## 資料庫

以下兩種方式擇一：

```bash
sudo mysql < database/init.sql
```

```bash
sudo mysql < scripts/setup_tables.sql
sudo mysql < scripts/setup_users.sql
```

第一種會同時寫入測試資料，其中的測試印章無法通過驗證。使用前請為 `verifier_app` 與 `admin_dashboard` 設定自己的密碼，並透過下方的環境變數傳入連線字串。

## 環境變數

兩個 Python 後端只讀取行程的環境變數，不會載入 `.env` 檔，請在啟動前以 `export` 設定。

| 服務 | 變數 | 說明 |
| --- | --- | --- |
| 驗證伺服器 | `DATABASE_URL_CORE`、`DATABASE_URL_BUSINESS` | 兩個資料庫的連線字串 |
| 驗證伺服器 | `PRIVATE_KEY_PATH` | 預設 `keys/private_key.pem`；檔案不存在時自動產生暫時的金鑰 |
| 驗證伺服器 | `VERIFICATION_TOLERANCE_MSE` | 預設 `0.0001` |
| 驗證伺服器 | `VERIFICATION_TOLERANCE_MAX` | 預設 `0.01` |
| 管理後台 API | `DATABASE_URL` | `stamp_core_db` 的連線字串 |

連線字串格式：

```text
mysql+pymysql://<帳號>:<密碼>@localhost/<資料庫>?charset=utf8mb4
```

## 手動啟動

每個服務各用一個終端機：

```bash
cd stamp-server && venv/bin/python -m app.main
```

```bash
cd manager/backend && venv/bin/python -m app.main
```

```bash
cd manager/frontend && npm run dev
```

```bash
cd customer/demo && npm start
```

若驗證伺服器回報缺少 `greenlet`，執行 `stamp-server/venv/bin/pip install greenlet`。

## 串接示範網站

1. 在管理後台的 `/calibration` 登錄印章。沒有實體印章時可用滑鼠點 5 下。
2. 在 `/clients` 建立客戶，並在同一頁為該客戶綁定印章。
3. 建立 `customer/demo/.env`，填入該客戶的 API Key：

   ```text
   STAMP_SERVER_URL=http://localhost:8000/api/v1/verify
   API_KEY=<客戶的 API Key>
   PORT=3001
   ```

4. 重新啟動示範網站，開啟 <http://localhost:3001>。

因為座標基準不同，這個流程目前通常會得到「指紋不匹配」，見 [README 的限制](../README.md#限制)。
