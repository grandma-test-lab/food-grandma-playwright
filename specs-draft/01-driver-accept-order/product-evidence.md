# 外送員接單功能現況線索

狀態：現況線索，尚待查核。

## UI 線索

- 外送員可接取訂單的畫面稱為「可接訂單」。
- 進行中配送畫面可由 `/driver/delivery` 開啟，畫面使用中文標示。
- 接單操作名稱為「接取訂單」。
- 配送中的訂單提供「確認已送達」操作。
- 接單成功後應能在進行中配送畫面看到該筆訂單。
- 舊規格文件記錄的 API 訊息為 `Your outstanding order is not delivered yet.`，與需求草稿預期的中文接單上限訊息不同。目前 UI 與 API 使用的訊息尚待查核。

## API 線索

- 既有文件記錄的接單 API 候選為 `POST /api/driver/orders/{order_id}/claim`。
- 既有文件記錄此 API 以 form 欄位傳入 `access_token`。
- 接單 API 的路徑、請求格式、回應格式與錯誤狀態均尚待查核。

## 證據限制

- 本資料夾沒有附上畫面截圖或 API 執行紀錄。
