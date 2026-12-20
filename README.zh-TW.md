# KOReader 閱讀統計編輯器

[English](README.md) | [繁體中文](README.zh-TW.md)

免責聲明：本工具完全由 Gemini 開發，使用者僅負責提供方向與指導。

這是一個 **100% 離線、單一檔案、適合手機操作的網頁工具**，內建純 JavaScript 撰寫的 SQLite3 讀寫引擎，讓你在瀏覽器裡直接編輯、清理與合併電子書閱讀統計資料。全程本機處理、零上傳、不需伺服器，載入後免連網即可使用。

支援 **Android、iPhone、iPad 與電腦瀏覽器**，並可與 **KOReader Wrapped** 無縫搭配使用。

---

## 畫面預覽

![KOReader Stats Editor 總覽](screenshots/overview.png)

| 新增閱讀時數 | 書籍清單 |
| :---: | :---: |
| ![新增閱讀時數](screenshots/add-hours.png) | ![書籍清單](screenshots/books.png) |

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

## 使用方式

1. **準備統計檔案**
   - **KOReader（Android）：** 檔案位於 `/storage/emulated/0/koreader/settings/statistics.sqlite3`。複製前請先**強制關閉 KOReader**，確保近期翻頁紀錄已寫入檔案。
   - **Kobo：** 透過 USB 取得 `.kobo/KoboReader.sqlite`（僅支援單向匯入）。
2. **開啟編輯器**
   - 在 Chrome、Safari 或 Firefox 開啟 `index.html`（離線也可用），或先點「**試用範例書庫**」體驗介面。
   - 選取或拖放**一個或多個檔案**；同時選取兩個以上檔案時會自動合併。
3. **編輯與清理資料**
   - **+ 新增時數：** 為現有或新增的書籍補登閱讀時間（可選單日或分散至多日）。
   - **書籍：** 點擊任意書籍即可修改書名、作者、頁數、劃線／筆記數、合併重複書籍或刪除。
   - **紀錄：** 可依書籍或日期篩選，或切換至「**異常長停留 (> 10 分/頁)**」刪除誤觸紀錄或統一縮短為 5 分鐘。
   - 隨時可點擊上方「**復原**」還原上一步操作。
4. **安全匯出與覆蓋**
   - 點擊「**匯出**」檢視修改前後的差異。
   - 建議先點「**下載原始備份**」，再下載編輯後的 `statistics.sqlite3`。
   - 確認 **KOReader 已強制關閉**後，將新檔案覆蓋回 `koreader/settings/statistics.sqlite3`，再重新開啟 KOReader。

---

## 格式支援與限制說明

| 平台 | 檔案／來源 | 支援程度 | 限制說明 |
| --- | --- | --- | --- |
| **KOReader** | `statistics.sqlite3` | 完整雙向讀寫 | 精確保留每頁時間戳記與停留秒數。覆蓋回裝置前請務必**強制關閉 KOReader**，以免記憶體中的舊資料蓋過修改。 |
| **Kobo** | `KoboReader.sqlite` | **僅支援單向匯入** | 不支援回寫 `KoboReader.sqlite`，避免損毀 Kobo 內部索引或資料庫。若 `AnalyticsEvents` 尚未被 Wi-Fi 同步清除，會優先讀取真實單日閱讀紀錄；已清除的舊書時數則依 `TimeSpentReading` 搭配 `DateLastRead` 回推補齊。 |
| **Boox NeoReader** | 不支援直接匯入 | 僅手動補登 | NeoReader 將閱讀時間存於 Android 私有空間，沒有內建統計匯出功能。建議使用「**+ 新增時數**」手動補登，或在 Boox 上安裝 KOReader。 |

---

## 授權條款

MIT License — 詳見 [LICENSE](LICENSE)。
