# SDK 與客戶端整合

SDK 監聽網頁上某個區域的觸控事件，同時出現 5 個觸點時回傳座標。它不直接呼叫驗證伺服器：座標應先送到自己的後端，由後端帶上 API Key 轉發，避免 API Key 出現在瀏覽器。

## 取得 SDK

`customer/sdk` 是 TypeScript 原始碼，但目前 `npm run build` 會因 `createSmartStamp` 的匯出錯誤而失敗。在修正之前，可參考示範網站使用的 `customer/demo/SmartStamp.js`，它另外支援以滑鼠點擊模擬觸點。

## 前端

```javascript
import { SmartStamp } from './SmartStamp.js'

const stamp = new SmartStamp({
  targetElement: '#stamp-area',
  onCoordinates: async (points) => {
    await fetch('/api/verify', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ points })
    })
  },
  onError: (error) => console.error(error)
})

stamp.start()
```

| 選項 | 說明 |
| --- | --- |
| `targetElement` | 觸控區域，可以是元素或 CSS 選擇器；找不到時會拋出錯誤 |
| `touchPoints` | 觸點數，預設 5；驗證伺服器只接受 5 點 |
| `onCoordinates` | 收到座標時呼叫，格式為 `[{ x, y }]` |
| `onError` | 處理座標發生錯誤時呼叫 |

方法有 `start()`、`stop()` 與 `destroy()`。觸控區域也會發出 `smartstamp:start`、`smartstamp:stop`、`smartstamp:coordinates` 與 `smartstamp:error` 事件；`smartstamp:coordinates` 的 `detail` 同時包含 `points` 與 `rawPoints`。

## 座標格式

`points` 是除以區域寬與高之後的比例，`rawPoints` 是像素座標。管理後台以像素座標登錄，因此區域不是正方形時，`points` 會因形狀變形而無法比對。整合時請確認登錄與驗證使用相同的座標基準。

## 後端

`customer/demo/server.js` 是參考實作：

1. 檢查收到的是 5 個點，並把 `{ x, y }` 轉為 `[x, y]`。
2. 帶上 `X-API-Key` 轉發到 `/api/v1/verify`。
3. 以公鑰驗證回傳的 JWT，演算法限定 RS256。
4. 回傳驗證結果給前端。

公鑰預設讀取 `customer/demo/keys/public_key.pem`，可用 `PUBLIC_KEY_PATH` 改變。
