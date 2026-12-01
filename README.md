# 商品成本查詢網站｜部署包
架構：GitHub Pages（前端）＋ Cloudflare Workers（API）＋ Cloudflare D1（資料庫）。

## 檔案
- `index.html`：網站前端（保留原有介面與功能）。
- `worker.js`：Cloudflare Worker API。
- `schema.sql`：D1 資料表初始化 SQL。
- `wrangler.toml`：選用的 Wrangler CLI 設定範本。

## 重要提醒
這個系統依需求完全免登入、免密碼，任何取得網站或 API 網址的人都可能新增、修改、刪除商品及設定。商品成本資料也不是私密資料。請勿存放個人資料、帳密或不希望公開的內容，並定期匯出 Excel 備份。

`ALLOWED_ORIGINS` / CORS 只限制一般瀏覽器跨網域讀取，不是身份驗證，也不能阻止 curl、伺服器程式或其他非瀏覽器客戶端直接呼叫公開 API。記憶體內 IP 計數器只是盡力而為的單一執行環境限制，不是全域、持久或保證有效的防護。

## 一、建立 D1
1. 登入 Cloudflare Dashboard，開啟 Workers & Pages / D1。
2. 建立資料庫，名稱建議 `product-cost-db`。
3. 進入資料庫的 Console，貼上 `schema.sql` 全文並執行。
4. 確認 `products`、`app_settings` 兩張表已建立。

## 二、建立 Worker
1. Cloudflare Dashboard → Workers & Pages → Create → Worker，名稱建議 `product-cost-api`。
2. 建立後進入 Worker 的 Settings → Bindings，新增 D1 database binding：
   - Variable name：`DB`
   - Database：選擇剛建立的 `product-cost-db`
3. 在 Settings → Variables and Secrets 新增 Text 變數：
   - Name：`ALLOWED_ORIGINS`
   - Value：`https://你的GitHub帳號.github.io`
   - 不要加儲存庫路徑，也不要在結尾加 `/`。
   若使用自訂網域，請填實際網站來源；多個來源用半形逗號分隔。
4. 開啟 Worker 的 Edit code，把 `worker.js` 全文貼上並 Deploy。
5. 測試 `https://你的-worker-網址/api/health`，應回傳 JSON 且 `ok` 為 `true`。

## 三、設定前端並部署 GitHub Pages
1. 用文字編輯器開啟 `index.html`。
2. 搜尋 `const API_BASE_URL =`，將值改成你的 Worker 根網址，例如：
   `const API_BASE_URL = "https://product-cost-api.你的子網域.workers.dev";`
   只填 Worker 根網址，不要加 `/api`，也不要在結尾加 `/`。
3. 在 GitHub 建立公開 Repository（例如 `product-cost`）。
4. 將 `index.html` 上傳至 Repository 根目錄並 Commit changes。
5. Repository → Settings → Pages：
   - Source：Deploy from a branch
   - Branch：`main`
   - Folder：`/(root)`
   - Save
6. 等待 GitHub Pages 部署完成。網址通常是：
   `https://你的GitHub帳號.github.io/product-cost/`
7. 確認 Worker 的 `ALLOWED_ORIGINS` 填的是 `https://你的GitHub帳號.github.io`，不是上面含 Repository 名稱的完整頁面網址。

## 四、部署後測試
1. 開啟 GitHub Pages，確認頁面可載入且狀態顯示雲端同步。
2. 新增測試商品，再修改成本及備註。
3. 用另一台裝置或手機行動網路開啟同一網址，確認資料一致。
4. 測試刪除、回收區還原及永久刪除。
5. 測試 Excel 匯入、匯出；匯入前先備份。
6. 測試兩個瀏覽器視窗同時修改同一筆商品，後提交者應收到衝突提示並重新載入。

## 五、限制與維護
- 前端會在分頁可見時每 45 秒輪詢一次；寫入後會立即更新。這不是 WebSocket 即時推播。
- Worker 匯入 API 限制單次最多 2,000 筆、請求本文最多 2MB；一般 API 本文最多 100KB。
- IP 計數器存在 Worker 記憶體中，跨執行環境不共享，可能重置；不能保證每個 IP 在所有節點合計每分鐘不超過 90 次。
- D1 / Workers 免費方案額度與 Cloudflare 方案可能調整，請以 Cloudflare Dashboard 當下顯示為準，不要依賴本文件中的舊額度數字。
- `wrangler.toml` 的 `database_id` 是範本佔位符；若使用 CLI，必須換成實際 Database ID。若只透過 Dashboard 部署，可以不使用此檔。
- 任何人都可直接呼叫公開 API。若未來要防止陌生人惡意修改，必須加入身份驗證或其他後端授權機制；單靠 CORS 無法達成。
