## 欄位

- `id`: Document ID
- `createdAt`: Document 創建時間
- `startDate`: 該出席規則記錄的開始日期，如由 2017-09-01 日開始
- `endDate`: 該出席規則記錄的結束日期，如至 2018-08-30 日結束
- `startTime`: 該出席規則記錄的開始時間，如由 07:00 開始
- `endTime:` 該出席規則記錄的結束時間，如至 17:00 結束
- `days`: 該出席規則記錄接納的星期數，如 `[1, 2, 3, 4, 5]` 代表接受星期一至五
- `section`: 該出席規則記錄所屬的時段，如 1 代表上午，2 代表下午
- `lates`: 該出席規則記錄內拍卡時應記錄的用戶遲到次數
- `unexcusedAbsences`: 該出席規則記錄內拍卡時應記錄的用戶曠課節數
- `remarks`: 備註說明
- `priority`: 該出席規則的優先權
- `groups`: 該出席規則記錄接納的用戶群組，如 `["students"]`
- `userIds`: 該出席規則記錄接納的用戶 id
- `communityIds`: 該出席規則記錄接納的班級 id