# 居家鐵捲門控制器 (Wi-Fi + BLE 雙模網頁)

本網頁為 ESP32-C3 鐵捲門控制器的專屬遙控介面，支援 **Wi-Fi 遠端控制（MQTT over TLS）** 與 **斷網近距離藍牙 BLE 備援**。

## 手機使用方式

1. 使用手機開啟 GitHub Pages 網址：
   `https://eric-aicode.github.io/door/`
2. 首次使用請點右上角 **「⚙️ 設定」**，輸入家人專屬安全 PIN 碼並按「儲存並重新連線」（密碼僅儲存在個人手機瀏覽器本機，不會上傳）。
3. **釘選到手機桌面（像原生 App 一樣一鍵開啟）**：
   - **Android (Chrome)**：右上角選單 `⋮` →「加到主畫面」
   - **iPhone (Safari)**：下方分享按鈕 →「加入主畫面」
4. **斷網時使用 🔵 藍牙 BLE 備援**：
   - **Android**：直接在 Chrome 切換到「🔵 藍牙 BLE 備援」連線 `HomeShutter` 即可。
   - **iPhone**：因 iOS Safari 不支援網頁藍牙，請免費安裝 **Bluefy** 瀏覽器開啟相同網址，切換到藍牙模式即可離線控制。
