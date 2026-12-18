# 城市天氣查詢（OpenWeatherMap）

自動定位目前位置（也可以輸入城市名稱），用 OpenWeatherMap API 讀取目前天氣和未來 24 小時預報。純 HTML + JavaScript，不需要安裝任何東西。

## 使用的 API（都在免費方案內）

- 目前天氣：`https://api.openweathermap.org/data/2.5/weather?q={城市}&appid={KEY}&units=metric&lang=zh_tw`
- 5 天 / 3 小時預報：`https://api.openweathermap.org/data/2.5/forecast?q={城市}&appid={KEY}&units=metric&lang=zh_tw&cnt=8`

## 用 GitHub Pages 驗證

1. 到 repo 的 **Settings → Pages**
2. Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save
3. 等 1～2 分鐘，打開 `https://<你的帳號>.github.io/<repo 名稱>/`
4. 第一次開啟時貼上 API Key（到 https://home.openweathermap.org/api_keys 取得）

## 注意

- **API Key 不要寫進程式碼或 commit 到 GitHub。** 這個頁面把 Key 存在你自己瀏覽器的 localStorage，不會上傳。
- 新申請的 Key 可能要等 10 分鐘到 2 小時才會生效，期間會出現 401 錯誤。
- 正式整合到資材管理 app 時，建議改由後端呼叫 API，Key 放在伺服器的環境變數裡。
