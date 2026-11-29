# APK / ZIP 專案架構分析器

以純前端方式檢視 ZIP、APK、AAB、JAR 封裝內的檔案路徑、容量分布、常見 SDK 特徵，並提供 GitHub 上傳風險提示與 `.gitignore` 範本。

## 線上使用

部署到 GitHub Pages 後，直接開啟網站即可使用，不需要自己的伺服器或資料庫。

## 功能

- 上傳或拖放 `.zip`、`.apk`、`.aab`、`.jar`
- 顯示檔案總數、容量、最大檔案與副檔名分布
- 目錄樹、關鍵字搜尋、副檔名篩選
- 常見 Android／第三方 SDK 特徵提示
- 單檔大小提示與 `.gitignore` 範本複製
- 預設模擬資料僅供展示介面，並非真實 APK 的完整檔案清單

## 本機執行

直接以瀏覽器開啟 `index.html` 即可。需要網路連線載入 Tailwind CSS、JSZip 與 Google Fonts CDN。

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的 Repository。
2. 將本專案中的 `index.html`、`README.md`、`.gitignore`、`LICENSE` 上傳到 Repository 根目錄。
3. 開啟 Repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/(root)`，按下 **Save**。
6. 等待 GitHub Pages 部署完成，頁面網址會顯示在 Pages 設定頁。

## 隱私與安全

- 檔案由瀏覽器讀取；本工具沒有實作檔案上傳 API，也不會主動把選取的封裝檔傳到自有伺服器。
- 頁面會從 CDN 載入前端程式庫與字型，因此瀏覽器仍會向 CDN 發出網路請求。
- 請勿將含有個資、帳密、金鑰、憑證或未獲授權的商業內容公開到 GitHub。
- 分析結果是依檔名、路徑與簡單特徵規則推測，不是完整逆向分析，也不能保證偵測結果正確。
- GitHub 大檔案提示與版權風險提示僅供參考，不構成法律意見或上傳許可判定。
- ZIP/APK 可能包含大量壓縮資料；本工具設有 500 MiB 壓縮檔大小上限，但這不等於完整防範所有 ZIP bomb 或惡意封裝。只分析可信來源的檔案。

## 技術

- HTML / CSS / JavaScript
- Tailwind CSS CDN
- JSZip 3.10.1 CDN
- GitHub Pages

## License

本專案程式碼以 MIT License 授權；此授權不涵蓋使用者上傳的 APK、遊戲素材、第三方 SDK 或其他外部內容。
