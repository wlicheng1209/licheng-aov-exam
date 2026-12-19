立丞｜會考戰績中心 PWA 安裝包

內容：
- index.html：主程式（含啟動畫面）
- manifest.webmanifest：桌面／主畫面安裝設定
- sw.js：離線快取
- icons：App 圖示

Android 安裝方式：
1. 將整個資料夾部署到支援 HTTPS 的靜態網站空間（例如 GitHub Pages）。
2. 用 Android Chrome 開啟網站網址。
3. 點右上角 ⋮，選「安裝應用程式」或「新增至主畫面」。
4. 安裝後，桌面會出現「立丞戰績」圖示；開啟時會顯示啟動畫面，並以獨立 App 視窗執行。

重要：
- PWA 的正式安裝與離線快取需要 HTTPS 網址（localhost 除外）；單純從手機「檔案」開啟 HTML，不能完整啟用安裝功能。
- 成績資料保存在瀏覽器本機，請定期使用程式內的「匯出 CSV」備份。
