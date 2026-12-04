# TEST_REPORT — V3.4.33

- 版本：3.4.33（build 2026-12-05 04:48）
- 基準：V3.4.32 完整安裝包（原始包保留不動）。
- 本次功能：在新增／編輯收藏的「外部圖片網址」欄位，貼上指定 X／Twitter 貼文網址或 YouTube 網址，自動取得圖片／影片封面；多媒體提供複選視窗。
- 修改範圍：`index.html`、`package.json`、`README.md`、`CHANGELOG.md`、`USER_GUIDE.md`、`DEPLOY.md`、本測試報告。舊版 `TEST_REPORT.md` 改名保留為 `TEST_REPORT-V3.4.32.md`。
- 沒有修改 Vercel Functions、環境變數、OAuth、Google 權限或 Google Sheets schema。

## 測試結果摘要

| 測試層級 | 結果 | 說明 |
|---|---:|---|
| Node 純函式／mock 測試 | 37 項斷言通過 | X／YouTube 網址解析、Fx／Vx 回應解析、fallback、媒體順序、預選、圖片檢查、8 秒 timeout、直接 CORS fetch 設定 |
| Chromium 瀏覽器 UI fixture | 13 個情境通過 | 使用本版實際選圖視窗 HTML／CSS／事件處理碼；API 回應與 Image 載入為 mock |
| Inline JavaScript 語法 | 15／15 區塊通過 | Node `--check` |
| 桌機版選圖格數 | 4 欄 | Chromium 模擬 1280×900 |
| 手機寬度選圖格數 | 2 欄 | Chromium 模擬 412×915；不是實體手機 |
| UTF-8／亂碼 | 通過 | 檢查本次交付文字檔與 ZIP 檔名，無 U+FFFD |
| ZIP CRC | 通過 | 全部項目完整性檢查 |

## Node 純函式／mock 測試（37 項斷言）

- X／Twitter 支援 `x.com`、`twitter.com`、`mobile.twitter.com`、`fxtwitter.com`、`vxtwitter.com`、`fixupx.com`，可解析 `/status/<數字>`，包含 query string，以及 `/photo/2`、`/video/1`。
- YouTube 支援 `watch?v=`、`youtu.be`、`shorts`、`live`、`embed`。
- FxTwitter `tweet.media.all` 的 photo／video／gif 解析；影片及 GIF 使用 `thumbnail_url`，照片使用圖片 URL，媒體順序保留。
- FxTwitter 失敗時改呼叫 VxTwitter `media_extended`；兩個服務均失敗時回報失敗。
- 無媒體的成功回應回傳空清單；非 `pbs.twimg.com` 的推文媒體 URL 不納入。
- `/photo/2` 與 `/video/1` 預選依媒體類型的序號定位。
- YouTube `maxresdefault.jpg` 可用時採用；120×90 佔位圖時改試 `hqdefault.jpg`；兩種封面均不可用時不回傳圖片網址。
- API 使用瀏覽器 CORS `fetch`、不帶 credentials，每個 API request 設 8 秒 timeout；此模組沒有呼叫 Vercel API 路徑。

## Chromium 瀏覽器 UI fixture（13 個情境）

使用本版實際 `#xmi` 選圖視窗標記、CSS 及貼上事件處理程式建立獨立 fixture；Fx／Vx API 回應和圖片載入均使用 mock，不代表真實第三方服務連線。

1. 桌機 1280×900：四欄顯示、影片手繪 SVG 播放符號、`/photo/2` 預選正確。
2. 按「取消」：視窗關閉，`xims` 未增加資料。
3. 多張媒體複選兩張：按「加入（2）」後按原貼文順序加入。
4. 「全選／取消全選」切換正常。
5. 單一影片：直接加入封面，不開選圖視窗。
6. 單一照片：直接加入，不開選圖視窗。
7. API 回傳媒體但圖片無法載入：顯示失敗提示，不加入壞網址。
8. 推文沒有媒體：顯示「這篇推文沒有圖片或影片」，不加入。
9. Fx／Vx 均失敗：顯示「抓不到這篇推文的圖片，請改貼圖片網址」，不加入。
10. 手機寬度 412×915：兩欄顯示，複選及加入數量正常。
11. YouTube 五種網址格式皆能解析並直接加入封面；mock maxres 為 120×90 時 fallback 到 hq。
12. YouTube maxres／hq 封面均載入失敗：顯示提示、不加入。
13. 一般圖片網址不被 X／YouTube 貼上處理器攔截，保留原本手動加入流程。

截圖：`v3433-picker-desktop.png`、`v3433-picker-mobile-412.png`（瀏覽器模擬畫面）。

## 待實機／尚未驗收

- 正式站瀏覽器能否直接跨來源連線 `api.fxtwitter.com` 與 `api.vxtwitter.com`（CORS、DNS、服務可用性）；本次執行環境無法連到這兩個外部 API 網域，沒有宣稱已實測。
- 真實公開 X／Twitter 貼文的 API 欄位完整性、不同帳號／不同媒體組合、刪文及鎖帳情況。
- 真實 `pbs.twimg.com` 圖片與影片封面載入情況。
- 真實 YouTube 影片的 maxres／hq 封面差異及佔位圖案例。
- 使用者實際 Chrome／Edge 桌面瀏覽器、實體手機（包含 412px 寬度手機）的實機操作。
- 真實 Google Sheets 儲存、重新整理後讀回 `ximgs` 的端到端驗收。

若正式站無法直接呼叫 FxTwitter／VxTwitter，請開啟 F12 → Console，截取紅色 CORS／網路錯誤；依需求不改為經 Vercel 代理。第三方服務失敗時，畫面會提示改貼圖片網址，不會將失效 URL 加入收藏。

## 既有行為保留

- 一般圖片網址仍走原有 `XIMG.valid`／`XIMG.probe` 手動加入流程。
- 取得後只把 `pbs.twimg.com`／`i.ytimg.com` 圖片網址加入既有 `ximgs`；之後顯示圖片不會再次呼叫 FxTwitter／VxTwitter。
- 不下載圖片、不上傳 Google Drive、不新增 Vercel Function 呼叫。
- V3.4.32 原本功能與歷史測試報告保留。
