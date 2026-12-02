# V3.4.31 安裝包檔名編碼修復紀錄

- 修復性質：僅修正 ZIP 內 `brand-assets/` 中文檔名的編碼，不升版，仍為 V3.4.31。
- 應用程式程式碼、圖片／SVG 內容、歷史測試報告及其他檔案內容均未修改。
- ZIP 檔名統一以 UTF-8 標記寫入，避免 Windows／GitHub 將中文檔名顯示為亂碼。

## 還原的品牌素材檔名

- `brand-assets/Fav小.png`
- `brand-assets/SNS文章收藏夾-主.png`
- `brand-assets/SNS文章收藏夾-主題適應版-淺色.png`
- `brand-assets/SNS文章收藏夾-主題適應版-深色.png`
- `brand-assets/SNS文章收藏夾-主題適應版-自訂背景.png`
- `brand-assets/猴子Logo.png`
- `brand-assets/SNS_Bookmark_Brand_Palette.png`
- `brand-assets/素材清單.md`
- `brand-assets/map-icon/map-icon-02x06-B.svg`

## 驗證

- 原始 ZIP CRC：通過。
- 修復後 ZIP CRC：通過。
- `package.json` 與 `index.html` 版本：3.4.31。
- `brand-assets/` 檔案數量：9，名稱與素材清單一致。
- 所有原有檔案的解壓後 SHA-256：與修復前逐一相同。
- 本次未修改程式碼、功能、資料結構或 Vercel 部署設定。
