# 上架到 GitHub Pages — 操作指南

這個資料夾已經整理成「可直接上傳」的靜態網站。首頁是 `index.html`，所有連結都是相對路徑，不需要資料庫、不需要後端、不需要額外安裝套件。

---

## 一、資料夾內容

```
tung-chung-archive-github/
├── index.html                 首頁／模式選擇（相機觀景窗）
├── qgis_filter_map.html       互動地圖＋篩選＋人物分析分頁
├── 主題步道.html               主題步道／村落比較
├── config.js                  地圖金鑰設定（選填，預設留空也可上傳）
├── .nojekyll                  讓 GitHub Pages 原樣輸出檔案
├── data/                      三份原始 CSV（供查考，網站本身不依賴）
│   ├── persons_master.csv
│   ├── events_long.csv
│   └── villages.csv
├── voyant/                    39 位人物的完整分析頁＋索引
│   └── index.html
└── docs/
    ├── QGIS_互動地圖_製作指南.md
    └── 教育導覽文案草稿.md
```

上傳時請把**資料夾裡面的內容**（連同子資料夾）放進 repo，不要在 GitHub 上再多包一層同名資料夾；`index.html` 必須在 repo 根目錄，Pages 才會自動抓到首頁。

---

## 二、建立 repo 並上傳（網頁操作，大約 5 分鐘）

1. 登入 GitHub → 右上角 **＋** → **New repository**。
2. Repository name 建議用英文，例如 `tung-chung-archive`。
   - 可選 Public（任何人都能看）或 Private。
   - **不要**勾選 “Add a README file” / “Add .gitignore” / “Choose a license”，避免之後合併衝突。
3. 進入新 repo 後按 **Add file → Upload files**。
4. 在本機打開 `tung-chung-archive-github`，**全選所有檔案與子資料夾**（包含隱藏檔 `.nojekyll`；macOS 可按 `Cmd + Shift + .` 顯示隱藏檔），拖入上傳區。
   - 若拖入時只出現一個外層資料夾，請點進去把內容移到根目錄，確保根目錄看得到 `index.html`。
5. 在 **Commit changes** 輸入訊息，例如 `Initial site upload`，選 **Commit directly to the main branch** → **Commit changes**。
6. 等進度跑完（約 1–2 分鐘），確認網頁上看得到 `index.html`、`主題步道.html`、`voyant/`。

> 小提醒：中文檔名（`主題步道.html`）可以正常上傳；瀏覽器會自動做 URL 編碼，連結不用改。

---

## 三、開啟 GitHub Pages

1. 在 repo 上方點 **Settings**。
2. 左側選 **Pages**。
3. **Build and deployment** 設定：
   - Source：`Deploy from a branch`
   - Branch：`main`，資料夾選 `/ (root)`
4. 按 **Save**。
5. 等 1–2 分鐘，上方會出現網址，格式為：

   ```
   https://<你的帳號>.github.io/<repo名稱>/
   ```

   例：`https://liyue.github.io/tung-chung-archive/`

6. 開啟該網址，點相機快門 → 兩張紙其一進地圖／步道，另一進人物分析，確認導覽正常。

---

## 四、地圖底圖：要不要申請金鑰？

### 情況 A：先不要金鑰（可直接上傳）

- 預設 `config.js` 的 `tmapKey` 是空的，頁面上會出現一張「地圖底圖尚未設定」的卡片。
- **篩選、搜尋、結果卡片、人物四個分析分頁、關係圖、完整分析頁連結全部仍可使用**。
- 適合先公開內容、之後再補地圖。

### 情況 B：要顯示地圖底圖

1. 到騰訊位置服務控制台申請金鑰：
   https://lbs.qq.com/dev/console/key/manage
2. 建立 Key 時選擇 **JavaScript API GL** 類型，並在**網域白名單**填入你的 Pages 網域，例如 `yourname.github.io`（不用加 `https://` 與路徑）。
3. 在 GitHub 上開啟 `config.js` → 鉛筆圖示 → 把金鑰貼入：

   ```js
   window.SITE_CONFIG = {
     tmapKey: '你的金鑰'
   };
   ```

4. Commit 變更，等 Pages 重新發佈，再整理瀏覽器快取（Cmd+Shift+R）。
5. 若貼上金鑰但仍沒有地圖：多半是白名單網域不符，請確認 Pages 實際網域與控制台設定一致。

> 這個金鑰是瀏覽器公開金鑰，只靠網域白名單保護。請勿把 WebService 伺服器密鑰貼在前端檔案。

---

## 五、本機先測試（選擇性）

在資料夾內執行：

```bash
cd /Users/liyue/Desktop/Moduel2/tung-chung-archive-github
python3 -m http.server 8000
```

瀏覽器打開 `http://localhost:8000/`。用本地伺服器而不是直接雙擊 HTML，行為才會跟 GitHub Pages 一致。

---

## 六、日後更新內容

- 改單一檔案：在 GitHub 網頁直接點該檔案 → 鉛筆 → 編輯 → Commit。
- 改很多檔案：在本機覆蓋對應檔案，再到 repo 按 **Add file → Upload files**，勾選 `Overwrite existing files` 後 commit。
- 每次 commit 後 Pages 會自動重新發佈，通常 1–2 分鐘。
- 若只想改地圖金鑰，改 `config.js` 即可，其他檔案不用動。

---

## 七、上傳前檢查表

- [ ] repo 根目錄看得到 `index.html`
- [ ] `voyant/` 子資料夾一起上傳（39 個人物頁＋index）
- [ ] `data/` 三份 CSV 一起上傳
- [ ] 隱藏檔 `.nojekyll` 有上傳（macOS 需顯示隱藏檔）
- [ ] Pages 設定為 `main` / `/ (root)`
- [ ] 打開公開網址後，快門 → 地圖／步道兩條路徑都能走
- [ ] 若填了地圖金鑰：白名單已包含 Pages 網域

---

## 八、內容與授權提醒

- 地圖座標只到**村落層級近似位置**，不是受訪者住址；頁尾已註明。
- 詞頻是依既有分析表統計，不代表母體全貌。
- 訪談原文與分析表為研究資料，公開前請確認是否符合受訪者同意與單位授權規範。
