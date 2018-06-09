## Middleware

所有 HTTP Request 會經過以下幾個主要的 Middleware

1. [Security middleware](#security-middleware)
2. [Raven middleware](#raven-middleware) (只有 production 時才經過)
3. [CORS middleware](#cors-middleware)
4. [Card Reader](#card-reader) (當網址為 `/cardreader` 會轉到 cardreader 頁面)
6. [Subscriptions](#subscriptions) (當網址為 `/websocket` 時經過)

### Security middleware

### Raven middleware

### CORS middleware

### Card Reader

### Subscriptions

## 處理未預期的錯誤

當系統有未預期的錯誤時，系統會傳送錯誤資料到 Sentry。開發者可以透過 sentry.io 查看錯誤訊息。