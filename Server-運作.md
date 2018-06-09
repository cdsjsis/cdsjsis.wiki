## Middleware

所有 HTTP Request 會經過以下幾個主要的 Middleware

1. [Security middleware](#security-middleware)
2. [Raven middleware](#raven-middleware) (只有 production 時才經過)
3. [CORS middleware](#cors-middleware)
4. [Card Reader](#card-reader) (當網址為 `/cardreader` 會轉到 cardreader 頁面)
5. [API Server](#api-server)
6. [Pages](#pages)
7. [Subscriptions](#subscriptions) (當網址為 `/websocket` 時經過)

### Security middleware

檢查 HTTP Request 的 Header，過濾和防止一些不安全的請求。

### Raven middleware

> 只有 production 時才使用

用於將錯誤訊息傳送到 sentry.io。

### CORS middleware

預設接受所有 CORS 的請求。

### Card Reader

當網址為 `/cardreader` 時，會轉到 cardreader 頁面。

### API Server

處理 API 請求。

### Pages

處理系統各個網頁的請求。

### Subscriptions

利用 `/websocket` 與用戶的瀏覧器連線，檢測用戶的上線／離線狀態。

## 處理未預期的錯誤

當系統有未預期的錯誤時，系統會傳送錯誤資料到 Sentry。開發者可以透過 sentry.io 查看錯誤訊息。