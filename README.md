# 工作紀錄

個人使用的工作管理工具，包含兩個頁面：

- **工作待辦**：記錄工作事項、期限、狀態與追蹤進度
- **轉子規格申請**：記錄規格申請資料、各項審核日期與 Golden Sample 數值，可輸出 Excel

## 資料存放

- 所有資料只存在使用者瀏覽器的 localStorage，不會上傳到任何伺服器。
- 頁面以 Content Security Policy 禁止對外連線。
- 換電腦、換瀏覽器或清除瀏覽資料後，紀錄不會跟著過去。請定期按「備份」下載 JSON 檔，需要時按「匯入」還原。
- 請勿把備份檔上傳到這個 repository。

## 使用的套件

[ExcelJS](https://github.com/exceljs/exceljs) 4.4.0（MIT），放在 `lib/`。
