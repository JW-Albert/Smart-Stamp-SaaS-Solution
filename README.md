# Smart Stamp SaaS Solution

給想把實體印章用於線上驗證的網站：印章底部的 5 個觸點壓在觸控螢幕上，系統以觸點的相對位置辨識是哪一枚印章，並回傳可驗證的簽章結果。包含驗證伺服器、管理後台、網頁 SDK 與示範網站。

> **目前狀態：原型。** 各元件可以個別執行，但從登錄印章到 SDK 驗證的完整流程還走不通，原因見[限制](#限制)。尚未以實體印章驗證，也未經公開部署審查。

## 快速開始

腳本以 Ubuntu 為對象，會用 `sudo apt` 安裝 MariaDB、Node.js 與 Python 3.13：

```bash
git clone https://github.com/JW-Albert/Smart-Stamp-SaaS-Solution.git && cd Smart-Stamp-SaaS-Solution
./scripts/install.sh
stamp-server/venv/bin/pip install greenlet
sudo mysql < database/init.sql
./scripts/generate_keys.sh
./scripts/start_all.sh
```

第二行補上 `requirements.txt` 漏列的套件，少了它驗證伺服器無法啟動。

| 服務 | 網址 |
| --- | --- |
| 管理後台 | <http://localhost:3000> |
| 示範網站 | <http://localhost:3001> |
| 驗證伺服器 | <http://localhost:8000/docs> |
| 管理後台 API | <http://localhost:8001/docs> |

接著在後台登錄印章、建立客戶並綁定兩者，再把客戶的 API Key 寫入 `customer/demo/.env`，步驟見[部署說明](docs/deployment.md#串接示範網站)。停止服務用 `./scripts/stop_all.sh`。

以模擬資料測試：在 Python 3.11 上以 FastAPI 測試用戶端搭配 SQLite，測過驗證伺服器與管理後台 API；管理後台前端已完成 `npm run build`。上方的安裝腳本、MariaDB 與瀏覽器操作尚未驗證。

## 架構

```mermaid
flowchart LR
    P[實體印章] --> K[客戶網頁<br/>SDK]
    K -->|5 點座標| B[客戶後端<br/>customer/demo]
    B -->|API Key 與座標| V[驗證伺服器<br/>stamp-server]
    V -->|RS256 JWT| B
    V -->|讀取印章與權限| C[(stamp_core_db)]
    V -->|寫入紀錄| L[(app_business_db)]
    M[管理後台<br/>manager] -->|登錄印章、客戶、權限| C
```

| 目錄 | 用途 |
| --- | --- |
| `stamp-server/` | 比對指紋並簽發 JWT |
| `manager/` | 管理後台的前端與後端 |
| `customer/` | 網頁 SDK 與示範網站 |
| `database/`、`scripts/` | 建表、安裝與啟停腳本 |

## 關鍵設計決策

**以觸點到質心的距離比例當作指紋**
- 問題：每次蓋印的位置、角度與螢幕解析度都不同，不能直接比對座標。
- 選擇：計算 5 點到質心的距離，除以最大值後排序，得到不受平移、旋轉與等比縮放影響的 5 個數值。
- 代價：沒有保留角度資訊，不同的觸點排列可能得到相同的指紋。

**驗證結果以 RS256 JWT 回傳**
- 問題：客戶後端需要確認結果確實來自驗證伺服器。
- 選擇：伺服器以私鑰簽章，客戶只需持有公鑰即可驗證，效期 60 分鐘。
- 代價：需要管理金鑰；未設定私鑰時伺服器每次啟動都會產生新的，先前發出的公鑰隨之失效。

**驗證與管理使用不同的服務和資料庫帳號**
- 問題：驗證伺服器面對客戶流量，不應有能力修改印章資料。
- 選擇：驗證端的帳號對印章資料只能讀，對紀錄只能新增；管理端才有完整權限。
- 代價：要維護兩個後端，指紋計算程式也各有一份，修改時必須同步。

## 限制

- **登錄與驗證的座標基準不同。** 後台登錄時送出像素座標，SDK 則把 x 與 y 分別除以區域的寬與高。區域不是正方形時形狀會變形：以同一組點、1200×500 的區域測試，伺服器回 400 指紋不匹配；兩邊都用像素座標則驗證成功。
- **SDK 無法建置。** `npm run build` 會停在 TypeScript 錯誤，因為 `src/index.ts` 匯入了不存在的具名匯出 `createSmartStamp`。示範網站使用另一份 JavaScript 版本，不受影響。
- **示範後端缺少公鑰時會直接結束**，而不是如訊息所說略過 JWT 驗證，請先執行 `generate_keys.sh`。
- **內建的測試印章無法通過驗證。** 它們的指紋最大值不是 1，實際計算不可能產生這種結果，請從後台重新登錄。
- 需要能同時辨識 5 個觸點的裝置。
- API Key 無效或沒有任何印章權限的請求不會寫入驗證紀錄。
- 沒有自動化測試。

## 文件

- [架構與指紋計算](docs/architecture.md)
- [安裝與部署](docs/deployment.md)
- [API](docs/api.md)
- [SDK 與客戶端整合](docs/sdk.md)

## 授權

[MIT](LICENSE)
