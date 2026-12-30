# API

兩個後端啟動後，都可在 `/docs` 查看 OpenAPI 文件。

## 驗證伺服器（連接埠 8000）

### `POST /api/v1/verify`

```bash
curl -X POST http://localhost:8000/api/v1/verify \
  -H 'X-API-Key: <客戶的 API Key>' \
  -H 'Content-Type: application/json' \
  -d '{"points": [[100, 80], [220, 60], [300, 170], [180, 260], [70, 190]]}'
```

`points` 必須剛好 5 組座標，且 x 與 y 要使用相同的單位。

```json
{
  "status": "valid",
  "stamp_id": 1,
  "jwt_token": "<JWT>",
  "message": "印章驗證成功"
}
```

| 狀態碼 | 情況 |
| --- | --- |
| 200 | 驗證成功 |
| 400 | 指紋不匹配 |
| 403 | API Key 無效，或客戶沒有可用的印章 |
| 422 | 請求格式錯誤，例如不是 5 個點 |
| 500 | 伺服器錯誤 |

`GET /` 與 `GET /health` 回報服務狀態，不會檢查資料庫。

## 管理後台（連接埠 8001）

| 方法與路徑 | 用途 |
| --- | --- |
| `POST /admin/stamps/calibrate` | 以 5 點座標登錄印章 |
| `GET /admin/stamps`、`GET /admin/stamps/{id}` | 查詢印章 |
| `DELETE /admin/stamps/{id}` | 刪除印章 |
| `POST /admin/clients` | 建立客戶並產生 API Key |
| `GET /admin/clients`、`GET /admin/clients/{id}` | 查詢客戶 |
| `PUT /admin/clients/{id}/toggle` | 啟用或停用客戶 |
| `POST /admin/permissions` | 綁定客戶與印章，重複綁定回 400 |
| `GET /admin/permissions` | 查詢權限，可用 `client_id` 與 `stamp_id` 篩選 |
| `DELETE /admin/permissions/{id}` | 移除權限 |
