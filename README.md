# Wuthering Waves Performance Lab 1.0

## 內容
- `index.html`: 可互動的 iPhone 優先網頁原型
- `manifest.webmanifest`: 加入主畫面所需的 PWA 設定
- `sw.js`: 基本離線快取

## iPhone 測試
1. 將整個資料夾部署到支援 HTTPS 的靜態網站主機。
2. 用 iPhone Safari 開啟網站。
3. 點選分享 -> 加入主畫面。
4. 開啟主畫面上的 WWPL。

本原型不需要 Mac、Xcode 或付費 Apple Developer Program。要啟用 PWA 離線快取，必須透過 HTTPS 網站提供檔案，直接用 `file://` 開啟不會啟用 Service Worker。

## 目前能力與限制
- 可以保存使用者輸入的測試紀錄、輸出 JSON、根據紀錄提供調整建議。
- 不會直接讀取鳴潮遊戲程序、即時 FPS、GPU/CPU 負載或內部溫度，也不能替遊戲強制設定畫質、幀率或控制 iOS 散熱。
- 目前建議是測試起點，不代表已在該裝置完成實測驗證。
- 不修改遊戲檔案、不注入遊戲、不繞過反作弊。

## 下一階段
在真機收集 20/30/45 分鐘測試紀錄後，建立場景化建議、Wi-Fi/5G 比較及熱穩定性分析。所有自動化能力以 iOS 公開 API 和遊戲允許的方式為界。
