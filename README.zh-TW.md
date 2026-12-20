# KOReader 閱讀統計編輯器

[English](README.md) | [繁體中文](README.zh-TW.md)

這是一個 **100% 離線、單一檔案、適合手機操作的網頁工具**，內建純 JavaScript 撰寫的 SQLite3 讀寫引擎，讓你在瀏覽器裡直接編輯、清理與合併電子書閱讀統計資料。全程本機處理、零上傳、不需伺服器，載入後免連網即可使用。

支援 **Android、iPhone、iPad 與電腦瀏覽器**，並可與 **KOReader Wrapped** 無縫搭配使用。

---

## 主要功能

- **完全本機離線運作**：所有解析、編輯、合併與 SQLite3 寫入都在單一 `index.html` 檔案內於本機完成。
- **新增閱讀時數**：選擇現有書籍或新增書目，輸入小時／分鐘，可記錄為單日或平均分散至指定日期區間。程式會自動產生合理間隔的 `page_stat_data` 紀錄並重算總計，讓行事曆、連續天數與 Wrapped 都能正確顯示。
- **編輯、合併與刪除書籍**：修改書名、作者、系列、語言、頁數、劃線與筆記數量；合併重複書籍（自動去除重複頁面與時間）；或刪除書籍，並支援一鍵「復原」。
- **異常長停留偵測與清理**：自動標示單頁停留超過 **10 分鐘（600 秒）** 的紀錄（常見於忘了休眠螢幕）。可逐筆刪除、單筆縮短為 5 分鐘，或一鍵將所有異常紀錄縮短為 5 分鐘。
- **多裝置統計合併**：一次選取或拖放多個 KOReader `.sqlite3` 檔案（或在開啟後點擊「**合併 .sqlite3**」）。依 `md5`（或標準化書名＋作者）配對書籍，依 `(id_book, page, start_time)` 去重（重疊時保留較長時數），並顯示合併摘要。
- **Kobo（`KoboReader.sqlite`）混合式匯入**：自動偵測 Kobo 資料庫並提供安全的**單向匯入**，轉換為 KOReader 格式。
- **安全匯出與備份**：匯出符合 KOReader 結構（`user_version = 20221111`）的 `statistics.sqlite3`，並提供原始檔案備份下載與摘要 CSV 匯出。
- **雙語介面與深色模式**：支援 **English / 繁體中文** 即時切換及淺／深色主題，偏好設定會自動儲存在本機瀏覽器中。

---

## 格式支援與限制說明

| 平台 | 檔案／來源 | 支援程度 | 限制說明 |
| --- | --- | --- | --- |
| **KOReader** | `statistics.sqlite3` | 完整雙向讀寫 | 精確保留每頁時間戳記與停留秒數。覆蓋回裝置前請務必**強制關閉 KOReader**，以免記憶體中的舊資料蓋過修改。 |
| **Kobo** | `KoboReader.sqlite` | **僅支援單向匯入** | 不支援回寫 `KoboReader.sqlite`，避免損毀 Kobo 內部索引或資料庫。若 `AnalyticsEvents` 尚未被 Wi-Fi 同步清除，會優先讀取真實單日閱讀紀錄；已清除的舊書時數則依 `TimeSpentReading` 搭配 `DateLastRead` 回推補齊。 |
| **Boox NeoReader** | 不支援直接匯入 | 僅手動補登 | NeoReader 將閱讀時間存於 Android 私有空間，沒有內建統計匯出功能。建議使用「**+ 新增時數**」手動補登，或在 Boox 上安裝 KOReader。 |

---

## 使用步驟（安全替換 `statistics.sqlite3`）

1. **找到檔案位置**（以 Android 為例）：`/storage/emulated/0/koreader/settings/statistics.sqlite3`
2. **先強制關閉 KOReader**，再複製檔案出來或覆蓋回去（KOReader 會將近期翻頁暫存在記憶體，每 50 頁、關閉書籍或休眠時才寫入）。
3. 用瀏覽器開啟 `index.html`（或你的 GitHub Pages 網址），選擇或拖放一個以上的檔案。
4. 編輯完成後，在「**匯出**」視窗確認修改前後差異，建議先下載「**下載原始備份**」，再下載編輯後的 `statistics.sqlite3`。
5. 將新檔案放回 `koreader/settings/statistics.sqlite3` 並重新開啟 KOReader。

---

## 部署至 GitHub Pages

1. 在 GitHub 建立一個新的公開儲存庫（例如 `koreader-stats-editor`）。
2. 上傳本壓縮檔解壓後的所有檔案（`index.html`、`README.md`、`README.zh-TW.md`、`LICENSE`、`.gitignore`）。
3. 前往 **Settings → Pages → Build and deployment**。
4. 將 **Source** 設為 **Deploy from a branch**，分支選擇 `main`、資料夾選擇 `/ (root)`，點擊 **Save**。
5. 等待約 1 分鐘即可透過 `https://<你的帳號>.github.io/<儲存庫名稱>/` 使用。

---

## 隱私保護

所有資料處理皆於你的裝置瀏覽器端完成。隨附的 `.gitignore` 已預設排除 `*.sqlite`、`*.sqlite3` 與 `*.db` 檔案，避免不小心將個人閱讀紀錄提交至 GitHub。

## 授權條款

MIT License — 詳見 [LICENSE](LICENSE)。
