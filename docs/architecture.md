# 架構與指紋計算

## 指紋

`get_normalized_fingerprint` 接受剛好 5 個座標：

1. 計算 5 點的質心。
2. 計算每一點到質心的距離。
3. 全部除以最大距離，得到 0 到 1 的比例。
4. 由小到大排序。

因此正常指紋的最大值一定是 1。程式在 `stamp-server/app/core/math_utils.py` 與 `manager/backend/app/core/math_utils.py` 各有一份，修改時必須同步，否則已登錄的印章會無法比對。

## 驗證流程

1. 檢查 API Key，且客戶必須是啟用狀態。
2. 把座標轉為指紋。
3. 取出該客戶有權使用的印章，找出均方誤差（MSE）最小的一枚。
4. MSE 小於 0.0001，且單一數值的最大誤差小於 0.01 時才算符合。
5. 符合時簽發 JWT，並寫入紀錄；不符合時寫入失敗紀錄並回 400。

兩個容差可用環境變數調整，見[部署說明](deployment.md#環境變數)。預設值是否適合實體印章尚未驗證。

JWT 內容為 `stamp_id`、`status`、`nonce`、`iat` 與 `exp`。

## 資料庫

| 資料庫 | 資料表 | 內容 |
| --- | --- | --- |
| `stamp_core_db` | `api_clients` | 客戶與 API Key |
| `stamp_core_db` | `stamp_registry` | 印章名稱與指紋 |
| `stamp_core_db` | `stamp_permissions` | 客戶可使用的印章 |
| `app_business_db` | `stamping_logs` | 驗證紀錄：結果、指紋、錯誤訊息、來源位址與 User-Agent |

| 帳號 | 權限 |
| --- | --- |
| `verifier_app` | 讀取 `stamp_core_db`；新增 `stamping_logs` |
| `admin_dashboard` | `stamp_core_db` 的完整權限 |

刪除客戶或印章時，相關的權限設定會一併刪除。
