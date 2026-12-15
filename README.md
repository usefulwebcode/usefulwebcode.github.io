# 🏔️ 台灣山區 72 小時氣象與觀星預報儀表板

單一靜態檔案（零外部套件相依）的山區露營與觀星氣象儀表板，直接透過 [Open-Meteo](https://open-meteo.com/) 抓取即時數值氣象預報，適合部署於 **GitHub Pages**，並可隨時匯出離線快照 HTML 於無網路山區離線檢視。

## ✨ 主要功能

- **多數值氣象模式切換：** 支援 `Best Match`、`ECMWF IFS HRES 9km`、`ECMWF IFS 0.25°`、`GFS`、`JMA`，單一模式缺漏欄位自動無縫補齊。
- **三日摘要總覽與 24hr 互動大圖：** 涵蓋最高霧況與露點差（反潮提醒）、夜間最佳觀星時段、24 小時降雨機率條與三日統一刻度雙層均風／陣風條；點擊迷你條即可展開 24 小時互動大圖視窗（支援左右鍵切換日期）。
- **72 小時多維度趨勢圖與逐時詳細表：** 自由切換高／中／低分層雲量、氣溫／露點／濕度、降雨／風速陣風／觀星指數；逐時表固定左側時間欄並內建蒲福氏風級與動態風向箭頭。
- **🔀 多模式差異比對面板：** 同步比較 **ECMWF 9km、GFS、JMA、ICON** 四大模式，提供：
  - ☁️ 雲層熱力共識帶（加權／低／中／高雲＋共識列）
  - 🌧️ 降雨時段甘特條＋72 小時累積雨量曲線
  - 💨 風速與陣風比對（蒲福風級帶＋`km/h` / `m/s` 雙軸曲線）
  - 📊 模式分歧包絡圖（Min–Max 區間＋中位數線）
- **地點與日期便利工具：**
  - 剪貼簿智慧拆分貼上經緯度（支援 Google Maps 座標與連結）＋雙來源自動反查中文地名（OSM Nominatim / BigDataCloud 備援）
  - 起始日期鎖定（未鎖定時預設今日）、前後微調 1 天（`◀`／`▶`）、最近期週末（五–日）快選
  - 營地與行程收藏清單（`localStorage` 持久化＋JSON 匯出入）、自訂預設地點與「另存預設 HTML」
  - 網址參數同步（URL Query Sync）與一鍵複製分享連結
- **離線快照與資料匯出：** 一鍵匯出單檔離線 HTML（內嵌完整 72hr 與多模式資料）及 UTF-8 CSV。

## 🔗 網址參數分享格式

上架 GitHub Pages 後，可透過以下 Query 參數直接指定地點、日期與模式並分享給同行夥伴：

```text
https://<你的帳號>.github.io/<專案名稱>/?name=尖石新樂&lat=24.73889&lon=121.274025&date=2026-12-18&model=ecmwf_ifs
```

| 參數 | 說明 | 範例 |
|---|---|---|
| `name` | 自訂地點名稱（選填，未填時自動依座標反查） | `新竹縣尖石鄉新樂村` |
| `lat` | 緯度（-90 至 90） | `24.73889` |
| `lon` | 經度（-180 至 180） | `121.274025` |
| `date` | 起始日期（`YYYY-MM-DD`，選填，預設為今日） | `2026-12-18` |
| `model` | 數值模式（選填：`best_match` / `ecmwf_ifs` / `ecmwf_ifs025` / `gfs_seamless` / `jma_seamless`） | `ecmwf_ifs` |

## 🚀 GitHub Pages 上架步驟

1. 在 GitHub 建立新的公開儲存庫（Repository，例如 `mountain-weather-stargazing`）。
2. 將本壓縮包解壓縮後的全部檔案（`index.html`、`README.md`、`.nojekyll`、`.gitignore`）上傳至儲存庫根目錄（可使用網頁版 **Add file → Upload files** 或 `git push`）。
3. 進入儲存庫的 **Settings → Pages**：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main`（資料夾維持 `/ (root)`）後點選 **Save**。
4. 等待約 1–2 分鐘，即可於 `https://<你的帳號>.github.io/<儲存庫名稱>/` 開啟使用。

## 📡 資料來源

- 氣象預報：[Open-Meteo Forecast API](https://open-meteo.com/)（免 API Key）
- 反向地理編碼：[OpenStreetMap Nominatim](https://nominatim.openstreetmap.org/)（主要）與 [BigDataCloud](https://www.bigdatacloud.com/)（備援）
