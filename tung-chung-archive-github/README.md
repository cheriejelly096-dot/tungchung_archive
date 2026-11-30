# 東涌田野檔案室｜公開網站

以東涌五份口述歷史分析表（T0303、T03D02、T03D04、T03D06、T03D08）為基礎的靜態展示網站。包含三種進入方式：

- **首頁** `index.html`：相機觀景窗 → 快門 → 檔案夾中的兩張紙
- **地圖搜索** `qgis_filter_map.html`：村落／事件／人物／關鍵詞篩選，人物資料卡與四個分析分頁
- **主題步道** `主題步道.html`：5 條主題步道、31 個停靠點，以及村落比較

39 位人物的完整分析頁在 `voyant/`，可從地圖資料卡或步道停靠點連結進入。

## 直接上架

完整步驟請看 **[GITHUB上傳指南.md](GITHUB上傳指南.md)**。最簡流程：

1. 建立一個新的 GitHub repo（不要初始化 README）。
2. 把本資料夾**裡面的內容**拖入 Upload files（保留 `voyant/`、`data/`、`docs/` 與 `.nojekyll`）。
3. Commit to `main`。
4. Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save。
5. 開啟 `https://<帳號>.github.io/<repo>/`。

## 地圖金鑰

不填也可上傳：篩選與分析功能完整可用，地圖區會顯示設定提示。
要顯示底圖時，在 `config.js` 填入騰訊地圖 JavaScript API GL 金鑰，並把 Pages 網域加入金鑰白名單。

## 資料說明

- `data/` 保留三份 CSV 供查考；網站資料已內嵌在 HTML 中，不需伺服器讀取。
- 座標僅到村落層級近似位置，非個人住址。
- 詞頻統計來自既有分析表，不代表全部受訪者。
