# 東涌田野資料 → QGIS 互動地圖：一步步製作指南

本指南對應你已完成的五份分析表（T0303、T03D02、T03D06、T03D08、T03D04），目標是做出像你提供的範例網頁那樣、**可依村落／人物／事件種類篩選**的互動地圖。

---

## 0. 先打開現成原型（建議第一步）

檔案：`QGIS_MapData/qgis_filter_map.html`

直接在 WorkBuddy 預覽或瀏覽器開啟，可立即測試：

1. 點「村落」標籤：只顯示某一村的人物紀錄。
2. 點「事件種類」標籤：只看宗教祭祀、宗族制度、工作生計等。
3. 在「人物」搜尋框輸入人名，或勾選特定人物。
4. 點「關鍵詞 tag cloud」的字（如 侯王寶誕、妖精、官地）：只留下原文提到該詞的人物。
5. 點地圖上的村落圖釘：查看符合紀錄的人名摘要。
6. 點右側卡片：展開完整欄位（居住、家庭、工作、信仰、頁碼、來源）。
7. 關閉詳細資料視窗有四種方式：點視窗右上角 `Close ✕`、點視窗底部的 `Close` 按鈕、點視窗外的灰色背景、或按 `Esc`。
   - 關閉事件已改為在程式最前端註冊，即使地圖 SDK 載入失敗也能關閉彈窗。
   - 若你是直接以 `file://` 開啟本機 HTML，修改檔案後請用 `Cmd+Shift+R` 強制重新載入，或關閉分頁再開，避免 Safari 使用快取的舊檔。

這個原型已經把五份 Excel 的資料整理成一組可直接餵給 QGIS 的 CSV。**接下來的工作是把「原型」變成你自己的 QGIS / qgis2web 成果。**

---

## 1. 地圖底圖合規提醒（重要）

你提供的範例頁使用 **Leaflet + OpenStreetMap 圖磚**，並在頁尾標示 OSM。正式成果請不要沿用這類來源：

- 不合規來源：Google Maps、Apple Maps、Bing 海外版、Mapbox、OpenStreetMap 海外圖磚、未具資質的第三方圖源。
- 可用的合規來源：**騰訊地圖、高德地圖、百度地圖、國家地理資訊公共服務平台（天地圖）**。
- 本原型使用騰訊地圖 GL JS，金鑰由 WorkBuddy 代理提供，前端沒有放任何 key。
- 若你在 QGIS 桌面或 qgis2web 中使用天地圖，請自行到天地圖開放平台申請 `tk`，並把金鑰放在後端或本機設定中；不要把有效金鑰寫死在公開網頁的原始碼裡。市場上常見的 `tk=請自行申請並替換` 只是佔位字串。

---

## 2. 已產生的資料檔與欄位說明

資料夾：`/Users/liyue/Desktop/Moduel2/OCR/QGIS_MapData/`

| 檔案 | 用途 | 內容 |
|---|---|---|
| `persons_master.csv` | 人物主表（點圖層或表格） | 39 人；每人一列，含村落、年齡、屋號、居住、家庭、工作、信仰、關鍵詞、事件種類、頁碼、來源 |
| `events_long.csv` | 事件長表（關聯用） | 159 列；「人物 × 事件種類」一對多，方便做事件篩選與統計 |
| `villages.csv` | 村落點位 | 5 個村落 + 近似經緯度 + 人數 |
| `qgis_filter_map.html` | 已完成的篩選原型 | 可直接使用，或作為 qgis2web 輸出頁的改版範本 |

### 主要欄位

| 欄名 | 說明 |
|---|---|
| `record_id` | 唯一識別碼，例如 `T03D06-P04`；跨表關聯用 |
| `village` | 標準化村落名：`下嶺皮村`／`上嶺皮村`／`石榴埔村`／`莫家村`／`村落不詳` |
| `person` | 人名（按原表，不作匿名改寫） |
| `event_types` | 以「；」分隔的事件種類：`宗教祭祀`、`宗族制度`、`工作生計`、`遷移居住`、`地方傳說`、`村落土地`、`婚姻家庭`、`其他／不詳` |
| `lat_gcj02_approx` / `lon_gcj02_approx` | 村落層級近似座標，**不是住家座標** |
| `coord_confidence` | 一律為 `LOW-村落近似`；正式成果須以田調 GPS 或政府地籍資料校正 |
| `evidence` | 由原表各欄位串接的文字，供關鍵詞搜尋與事件判定追溯 |

### 資料量檢查點

- 人物：39 人（下嶺皮村 7、上嶺皮村 7、石榴埔村 8、莫家村 4、黃家圍 12、村落不詳 1）
- 事件：159 筆（婚姻家庭 36、宗教祭祀 33、工作生計 27、宗族制度 25、遷移居住 22、村落土地 14、地方傳說 2、其他／不詳 0）
- 關鍵詞標籤：32 個（取自五份表的「地圖展示詞」工作表，並確認在人物資料中實際出現）
- 村落不詳：T0303 的 `孔照臨`，原表沒有村落，原型中可篩選但不落在地圖上

---

## 3. 在 QGIS 建立專案（詳細版）

> 本節所有 QGIS 功能名稱均採用**英文介面（English UI）**的原文。若你的 QGIS 目前是中文或其他語言，請先執行步驟 3.0 切換，之後就能照著下面的英文 menu / option 逐項操作。

### 步驟 3.0 把 QGIS 介面切換成英文

1. 開啟 QGIS。
2. `Settings` → `Options…`。
3. 在左側選 `General`，找到 `Locale` 區塊。
4. 勾選 `Override system locale`，右側下拉選 `English (United States)`（或 `English (United Kingdom)`）。
5. 按 `OK`，**重新啟動 QGIS** 才會生效。
6. 重新開啟後，確認主選單顯示 `Project`、`Edit`、`View`、`Layer`、`Settings`、`Plugins`、`Vector`、`Raster`、`Database`、`Web`、`Processing`、`Help`。

### 步驟 3.1 新增專案並設定 CRS

1. `Project` → `New`（快捷鍵 `Ctrl+N`）。若出現是否儲存現有專案的對話框，按你的需求選擇。
2. `Project` → `Properties…`。
3. 在左側選 `CRS`。
4. 在右上方的搜尋框輸入 `4326`，篩選結果中選取 `WGS 84 (EPSG:4326)`。
   - 畫面下方的 `Description` / `Parameters` 應該顯示 `Geographic CRS`、橢球 `WGS 1984`、單位 `degree`。
5. 先不要關閉 `Project Properties`，切到左側 `General`，把 `Project title` 設為 `Tung Chung Field Notes Map`，方便日後辨識。
6. 按 `OK` 離開對話框。
7. `Project` → `Save As…`，存到 `QGIS_MapData/tungchung_fieldmap.qgz`。
   - 之後每完成一個小節就按 `Ctrl+S` 儲存，避免遺失設定。

**座標提醒（務必閱讀）**：`villages.csv` 與 `persons_master.csv` 的座標是**村落層級近似值**，以 GCJ-02 概念給予。把圖層 CRS 設為 `EPSG:4326` 只是為了讓 QGIS 能正確讀取經緯度並顯示；它不代表這些點已通過實測校正。村落尺度（數百公尺誤差）可接受，若要精確定位，必須另外取得田調 GPS 或政府地籍資料，並在 `coord_confidence` 欄記錄新的信心水準。

### 步驟 3.2 載入村落點圖層（villages.csv）

1. `Layer` → `Add Layer` → `Add Delimited Text Layer…`（這是分隔文字檔的正確入口，不要誤用 `Add Vector Layer`）。
2. 在 `Create a layer from a delimited text file` 對話框中：
   - `File name`：點 `Browse…` → 選 `QGIS_MapData/villages.csv`。
   - `File format`：選 `CSV (comma separated)`。
   - 勾選 `First record has field names`（第一列是欄名）。
   - `Encoding`：選 `UTF-8`（欄名含中文，不能選系統預設）。
   - `Geometry definition`：選 `Point coordinates`。
   - `X field`：`lon_gcj02_approx`（經度，數值約 113.94）。
   - `Y field`：`lat_gcj02_approx`（緯度，數值約 22.29）。
     - 若 X / Y 填反，點會落到完全不同的地方；請對照對話框下方的 `Sample` 預覽表檢查。
   - `Geometry CRS`：點右側 `Select CRS…` → 搜尋 `4326` → 選 `WGS 84 (EPSG:4326)` → `OK`。
3. 確認 `Sample` 預覽出現 5 列資料，且欄位名稱包含 `village`、`person_count`、`lat_gcj02_approx`、`lon_gcj02_approx`。
4. 按 `Add`，再按 `Close`。
5. 在 `Layers` 面板確認出現圖層 `villages`。若地圖上看不到點，右鍵圖層 → `Zoom to Layer(s)`。
6. 右鍵 `villages` → `Open Attribute Table`，確認有 5 列（5 個村落）與 `person_count` 欄。
7. 加上標籤：右鍵 `villages` → `Properties…` → `Labels`：
   - 下拉選 `Single labels`。
   - `Value` 選 `village`。
   - 若想同時顯示人數，改為選擇 `Expression`，按右側 `ε` 按鈕開啟 Expression Builder，輸入：
     ```sql
     "village" || '\n' || "person_count" || ' people'
     ```
   - 按 `OK` → `Apply` → `OK`。
8. 再次 `Ctrl+S` 儲存專案。

### 步驟 3.3 載入人物圖層（做法 A / B 二選一）

**做法 A（建議，最接近你提供的範例）：人物也成為點圖層**

1. `Layer` → `Add Layer` → `Add Delimited Text Layer…`。
2. 檔案選 `QGIS_MapData/persons_master.csv`。
3. 設定與 3.2 相同：
   - `File format` = `CSV (comma separated)`
   - 勾選 `First record has field names`
   - `Encoding` = `UTF-8`
   - `Geometry definition` = `Point coordinates`
   - `X field` = `lon_gcj02_approx`
   - `Y field` = `lat_gcj02_approx`
   - `Geometry CRS` = `WGS 84 (EPSG:4326)`
4. **欄位類型檢查**：在 `Sample` 預覽下方有一個 `Detect field types` 選項。
   - 若勾選，請確認 `record_id`（例如 `T03D06-P04`）、`village`、`person` 仍被辨識為文字（String）。
   - 若 `record_id` 被誤判為數值或日期，請**取消勾選** `Detect field types`，讓所有欄位以文字載入，避免關聯失效。
5. 按 `Add` → `Close`。
6. 右鍵 `persons_master` → `Open Attribute Table`，確認有 39 列。
7. 因為所有人共享村落座標，同一村落的人物點會完全重疊；這是正常的。稍後在步驟 4 可用 `Point displacement` renderer 散開，或在 qgis2web 使用 cluster。
8. **隱私提醒**：公開版本只可停留在村落尺度，絕對不要把 X / Y 換成受訪者住家或屋號座標。
9. `Ctrl+S` 儲存。

**做法 B：人物只作為 attribute table（不顯示點）**

1. 同樣走 `Layer` → `Add Layer` → `Add Delimited Text Layer…`，選 `persons_master.csv`。
2. `Geometry definition` 改選 `No geometry (attribute only table)`。
3. `Encoding` 仍是 `UTF-8`，並勾選 `First record has field names`。
4. 按 `Add` → `Close`。
5. 在 `Layers` 面板中，此圖層會顯示表格圖示而非點圖示；右鍵 → `Open Attribute Table` 確認 39 列。
6. 適用情境：你只想讓村落點的彈窗列出人物，不想在地圖上放人物點。
7. `Ctrl+S` 儲存。

### 步驟 3.4 建立關聯（Relations）

1. `Project` → `Properties…` → 左側選 `Relations`。
2. 按 `Add relation…`，建立**第一個關聯**（人物 → 事件）：
   - `Name`：`persons_to_events`
   - `Referenced layer (parent)`：`persons_master`
   - `Referencing layer (child)`：`events_long`
   - `Field reference`：`record_id` → `record_id`
   - 類型保持 `One-to-many`（一位人物可有多筆事件）。
   - 按 `OK`。
3. 再按一次 `Add relation…`，建立**第二個關聯**（村落 → 人物）：
   - `Name`：`villages_to_persons`
   - `Referenced layer (parent)`：`villages`
   - `Referencing layer (child)`：`persons_master`
   - `Field reference`：`village` → `village`
   - 類型 `One-to-many`（一個村落有多位人物）。
   - 按 `OK`。
4. 回到 `Project Properties` 按 `OK` 離開。
5. **先載入事件表**：若 `events_long` 還沒出現在 `Layers` 面板，用 `Layer` → `Add Layer` → `Add Delimited Text Layer…` 載入，`Geometry definition` 選 `No geometry (attribute only table)`，`Encoding` = `UTF-8`。
6. **測試關聯**：
   - 在 `Attributes` 工具列按 `Identify Features`，點擊任一村落點。
   - 在 `Identify Results` 面板展開 `villages_to_persons`，應可看到該村的人物；再點其中一位人物展開 `persons_to_events`，應可看到事件種類。
   - 若展開後是空的，通常是欄位類型不一致：`record_id` 或 `village` 一邊被讀成數字、一邊被讀成文字。回到 3.3 步驟 4 取消 `Detect field types` 後重新載入。
7. `Ctrl+S` 儲存專案。

完成步驟 3 後，`Layers` 面板至少有：`villages`（點）、`persons_master`（點或表）、`events_long`（表），且兩個 relation 可在 Identify 面板中展開。

**步驟 3 的兩個檢查點（常見錯誤）**

1. **專案是否已儲存**：QGIS 視窗標題必須是 `tungchung_fieldmap.qgz — QGIS`。若顯示 `*Untitled Project — QGIS`（前面有 `*`），代表還沒執行 `Project` → `Save As…`；請立即存檔，否則前面的 relation 與樣式都不會保留。
2. **兩個 relation 是否都出現**：
   - 點村落點：`Identify Results` 應出現 `persons_master through (7)` 之類的節點，展開後看到 `T0303-P01` 等 record_id。
   - 點人物點：應同時出現 `events_long through (n)`（事件）與 `villages through [1]`（所屬村落）。
   - 若人物點只看見 `villages through [1]` 而沒有 `events_long through (n)`，請回到 `Project` → `Properties…` → `Relations`，確認 `persons_to_events` 的 `Referenced layer (parent)` 是 `persons_master`、`Referencing layer (child)` 是 `events_long`、欄位對應是 `record_id` → `record_id`；家長／子女設反就不會顯示。
   - 若 relation 節點是收合的，點左側三角形展開；QGIS 3.40 以上才會顯示「反向」relation（例如人物點底下的 `villages through [1]`）。

---

## 4. 樣式設定：讓村落與事件種類一眼分開

1. 右鍵村落圖層 → `Properties…` → `Symbology` → `Categorized`，用 `village` 欄分四種顏色；`村落不詳` 設灰色。
2. 人物圖層若採做法 A：
   - 用 `Rule-based` renderer，規則範例：
     - `"event_types" LIKE '%宗教祭祀%'` → 藍色
     - `"event_types" LIKE '%宗族制度%'` → 綠色
     - `"event_types" LIKE '%地方傳說%'` → 紫色
   - 或直接用 `village` 分類，讓不同村有不同顏色。
3. `tolerance`／叢集半徑可調到村落點不會完全重疊；在 qgis2web 輸出時設定 `Cluster`。

---

## 5. 在 QGIS 桌面先測試三種過濾

右鍵圖層 → `Filter…`，輸入以下 expression（可即時預覽結果）：

```sql
-- 只看石榴埔村
"village" = '石榴埔村'

-- 只看宗教祭祀相關人物
"event_types" LIKE '%宗教祭祀%'

-- 只看指定人物
"person" IN ('羅錦輝（原名羅金帶）','李老太（本姓鄭）','莫樹齡')

-- 村落 + 事件種類複合條件
"village" IN ('上嶺皮村','下嶺皮村') AND "event_types" LIKE '%宗族制度%'
```

這一步的目的：確認欄位值與你想像一致，再把同樣邏輯搬到網頁。

---

## 6. 用 qgis2web 輸出互動網頁

### 步驟 6.1 安裝與基本輸出

1. `Plugins` → `Manage and Install Plugins…` → 搜尋 `qgis2web` → 安裝並啟用。
2. `Web` → `qgis2web` → `Export to web map`。
3. 簡單設定：
   - `Export format`：Leaflet。
   - 只勾選要公開的圖層（村落點、人物點；事件表格通常不匯出）。
   - `Extent`：限制在香港／東涌範圍，避免地圖可隨意平移到境外。
   - `Accuracy`：點位精度提示可設為 `LOW-村落近似`。
4. 输出到 `QGIS_MapData/qgis2web_export/`。

### 步驟 6.2 替換底圖為合規來源

qgis2web 预设會加入 OSM 圖磚，必須移除：

1. 在 QGIS 先加入天地圖 XYZ 圖層（金鑰自行申請並替換佔位字串）：
   ```
   https://t0.tianditu.gov.cn/vec_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=vec&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=請自行申請並替換
   ```
2. 在 qgis2web 的 `Appearance` / `Base layers` 中取消 OSM，改選該圖層。
3. 重新輸出，並在瀏覽器檢查頁尾不再出現 OpenStreetMap / Mapbox / Google。

若你不打算自己申請金鑰，最省事的路徑是：**沿用本套件提供的 `qgis_filter_map.html`（騰訊地圖代理模式），把 QGIS 匯出的 GeoJSON 特徵替換進去**，不需要處理 qgis2web 的底圖設定。

---

## 7. 在匯出的網頁加上 filter system

qgis2web 會產生 `index.html`、`layers.js`、`data/` 等檔案；圖層特徵通常存放在 `json_圖層名.features`，Leaflet 圖層變數為 `layer_圖層名`。把原型左側面板的 HTML 貼到 `index.html`，再加上這段邏輯（**變數名請改成你匯出檔的實際名稱**）：

```javascript
const allFeatures = json_persons_master.features.slice();   // 改成實際圖層變數
const selVillage = new Set(), selEvent = new Set(), selPerson = new Set();

function applyFilters(){
  const fc = {
    type: 'FeatureCollection',
    features: allFeatures.filter(f => {
      const p = f.properties;
      const ev = String(p.event_types || '').split('；');
      return (!selVillage.size || selVillage.has(p.village)) &&
             (!selEvent.size || ev.some(e => selEvent.has(e))) &&
             (!selPerson.size || selPerson.has(p.record_id));
    })
  };
  layer_persons_master.clearLayers();        // 改成實際圖層變數
  layer_persons_master.addData(fc);
  document.getElementById('resultCount').textContent =
    fc.features.length + ' / ' + allFeatures.length + ' 筆';
}

// 三組 filter 按鈕共用同一邏輯
document.addEventListener('click', e => {
  const b = e.target.closest('button[data-group]');
  if (!b) return;
  const set = {village: selVillage, event: selEvent, person: selPerson}[b.dataset.group];
  const key = b.dataset.key;
  set.has(key) ? set.delete(key) : set.add(key);
  b.classList.toggle('on', set.has(key));
  applyFilters();
});
```

按鈕 HTML 示範：

```html
<button data-group="village" data-key="石榴埔村">石榴埔村</button>
<button data-group="event" data-key="宗教祭祀">宗教祭祀</button>
<button data-group="person" data-key="T03D06-P04">羅錦輝</button>
<div id="resultCount"></div>
```

設計建議（對應你貼的 AO3 截圖）：

- 村落：用圓角膠囊按鈕，旁邊顯示筆數。
- 事件種類：同款膠囊，可多選。
- 人物：用可搜尋的勾選清單，依村落分組。
- 關鍵詞：用 tag cloud，字級依出現次數放大，點一下即過濾。
- 固定提供「全部選取／清除篩選」，避免使用者卡在空結果。

---

## 8. 發佈上線（仿照你提供的 GitHub Pages 網址）

1. 在 GitHub 建立一個 repo，例如 `ANTH3323Moduel1`。
2. 把 `qgis2web_export/` 內所有檔案（`index.html`、`layers.js`、`data/`、CSS/JS）上傳。
3. `Settings` → `Pages` → `Build and deployment` → Source 選 `Deploy from a branch`，選 `main` / `/root`。
4. 等待部署完成，開啟 `https://<帳號>.github.io/<repo>/`。
5. 檢查：篩選是否作用、彈窗是否正常、底圖是否合規、手機版是否可讀。

---

## 9. 公開前的最後檢查清單

- [ ] 所有位置只到村落層級；沒有屋號或受訪者住家座標。
- [ ] `coord_confidence` 欄在彈窗中顯示為 `LOW-村落近似`。
- [ ] 人名/屋號已確認是否可公開，必要時先做匿名化。
- [ ] 底圖為騰訊／高德／百度／天地圖之一；頁尾沒有 OSM／Mapbox／Google。
- [ ] 沒有在前端原始碼中放入任何有效地圖 API key。
- [ ] 三種 filter（村落、人物、事件種類）可單獨與組合使用。
- [ ] 「清除篩選」可回到 39 筆完整資料。
- [ ] 村落不詳的 1 筆仍可在清單中找到，但不會錯誤落到地圖上。
- [ ]  Maps 範圍限制在香港／東涌，右側說明欄標明資料來源為五份 T03xx 分析表。

---

## 10. 當資料要更新時

五份 Excel 是唯一來源；若修改了分析表，重新執行資料夾內的 `python3 build_map_package.py` 即可同步 CSV 與原型。事件種類是根據關鍵詞字典自動判定，字典定義在整理腳本中；新增詞彙時，請同步更新字典並重新產生 `events_long.csv`，避免网页與 Excel 不一致。

---

## 11. 每人一份 Voyant-style 分析頁（可嵌入 QGIS 資料頁）

- 示範檔：`QGIS_MapData/voyant/T03D02-P04.html`（李老太）。
- 四個分頁：`Word cloud`、`Frequency table`、`Concordance`、`Network`。
- `Network` 仿 VOSviewer 的兩層關係：**村莊關係**（內圈四個村落，村落之间連線代表共享詞數）與**人物關係**（外圈最多 16 位其他人物，連到所屬村落；與中心人物的連線粗細代表共享詞數）。連線粗細按關聯性（共享詞次）排序，越粗代表關係越強；可用 `Both layers` / `Village layer` / `Person layer` 切換，滑過節點看相連關係，節點可直接拖曳移動，`Reset layout` 還原位置。
- 所有詞頻與共現均由該人物在 `persons_master.csv` 的文字重新計算；候選詞與主題來自五份分析表的「高頻詞」工作表。
- 外觀：採用「溫暖田野檔案室」風格（軟木板、檔案索引、馬尼拉資料夾、柔和紅章），保留檔案室語彙但沒有壓迫感。
- 39 份人物檔已全部生成於 `voyant/`，檔名為 `record_id.html`；`voyant/index.html` 是依村落分組的總索引，左側索引也可在各人物間直接切換。
- 產生器：`voyant/build_voyant_one.py`，用法 `python3 build_voyant_one.py <record_id>`；介面脚本放在 `voyant/voyant_ui.js`，產生 HTML 時會內嵌，不需要外部連線；`voyant/build_index.py` 可重建總索引。
- 嵌入 QGIS 彈窗或資料頁：`&lt;iframe src="voyant/T03D02-P04.html" width="100%" height="620" frameborder="0"&gt;&lt;/iframe&gt;`。

---

## 12. 原型新增的地圖導覽功能

`qgis_filter_map.html` 右上角新增兩個按鈕，地圖行為也作了限制：

- `← 返回`：回到上一次地圖視圖。它會同時還原當時的篩選條件、搜尋字串、中心點與縮放層級；沒有可返回記錄時按鈕會自動停用。
- `⌂ 主頁`：清除所有篩選，並以 `fitBounds()` 回到東涌全貌（約 zoom 14）。
- **東涌範圍限制**：初始化時使用 `boundary: TUNG_CHUNG_BOUNDS`，邊界約為西南 `22.2760, 113.9280`、東北 `22.3060, 113.9600`；另設 `minZoom 13`、`maxZoom 17`，避免拖出東涌或縮放到村落層級以外。
- **點擊資訊自動定位**：點擊右側人物卡片或地圖上的村落標記，會先將該村落 `panTo()` 置中、再 `zoomTo(15)` 放大，然後才開啟詳情；詳情視窗內另有 `在地圖中顯示` 可重新定位。
- 重新產生：`python3 build_map_package.py`。此事項已寫入產生器模板，重建原型時不會遺失。

---

## 13. 使用體驗改善（指引與彈窗）

- **使用指引**：地圖右上角 `? 指引`，或左側 `使用指引`，可開啟/收合操作提示（篩選、標記顏色、卡片行為、返回/主頁、Esc）。按 Esc 也會關閉指引。
- **目前篩選**：左側數字下方會列出已套用的村落／事件／人物／關鍵詞／搜尋，點任一標籤可單獨移除；沒有篩選時顯示「未套用篩選」。
- **標記圖例**：地圖左下提示加入綠色（有符合紀錄）／灰色（沒有）圖例，搜尋框改為「搜尋人物或關鍵詞…」。
- **彈窗不再重疊**：開啟人物詳情時會先關閉地圖資訊氣泡與指引；點地圖標記時會先關閉人物詳情。詳情改為「固定標題列＋可捲動內文＋固定底部 Close」，Close 不会隨內文捲走。
- **動畫可見**：點人物卡片後先執行地圖置中放大，約 0.4 秒後才開啟詳情；若其間點了返回/主頁或另一張卡片，舊的詳情不會再弹出。
- **窄螢幕**：寬度小於 1100px 時右側結果欄會變成可開闔抽屜，由右上角 `結果` 按鈕控制；點卡片會自動收起抽屜，讓地圖動畫可見。

---

## 14. 與人物分析頁共用同一套 UI

地圖原型已套用 `voyant/` 人物檔案頁的「溫暖田野檔案室」視覺語言：

- 全域改用軟木板底色、Manila 資料夾面板、紙張內頁、膠帶／萬字夾、柔和紅色 `已歸檔`／`篩選卡` 印章，字體改為 STKaiti／KaiTi。
- 頂端新增檔案室標頭（`東涌田野檔案室 · FIELD MAP / CASE 2026-11`），與人物頁的 CASE 標頭一致。
- 左側篩選、右側結果、地圖紙框與詳情視窗都用同一組色票（board/paper/folder/ink/red/line），卡片也保留微微傾斜的釘紙效果。
- 所有互動邏輯（篩選、返回、主頁、範圍限制、點擊定位、指引、彈窗互斥）完全不變；這些樣式已寫入 `build_map_package.py`，重建時不會遺失。

---

## 15. 詳情視窗加入高頻詞與關係圖

- `build_map_package.py` 會讀取 `voyant/<record_id>.html` 內嵌的 `const D = {...}`，把每位人物的 `results`、`concordance`、`network` 一併寫入地圖的 `DATA.persons[].analysis`。
- 點人物卡片開啟詳情後，可切換四個分頁：
  - **基本資料**：原有欄位＋「在地圖中顯示」＋「開啟完整分析頁」連結。
  - **高頻詞統計**：詞語剪報與頻率表（含次數、主題、橫條），資料與人物頁完全相同。
  - **關係圖**：兩層村落／人物 network，`Both layers` / `Village layer` / `Person layer` 切換、線寬按共享詞次、節點可拖曳、`Reset layout` 還原。
  - **對照片段**：每個高頻詞的前後文，高亮詞語。
- 關係圖邏輯內嵌於地圖 HTML，不依賴外部 `voyant_ui.js`；若尚未產生人物頁，分析資料會是空陣列，介面仍可正常運作。
- 重建順序建議：先 `voyant/build_voyant_one.py` 產生 39 份人物頁，再執行 `python3 build_map_package.py`。

---

## 16. 按鈕點擊失效的修復

- 原因：騰訊地圖 SDK 會在 `#map` 內產生 `z-index:1000` 的透明覆蓋層，原本詳情視窗（`z-index:50`）與地圖按鈕（`20/30`）都被它蓋住，因此滑鼠點擊攔截、資料視窗「開不了」。
- 修復：把 UI 層級提高到地圖覆蓋層之上——`#mapnote 1001`、`#mapnav 1002`、`#helpPanel 1003`、窄螢幕結果抽屜 `1004`、`#detail 10000`。
- 已用瀏覽器實測：人物卡片可開詳情、四個分頁可切換、關係圖 21 節點／60 連線可見、Village/Person 圖層切換與 Reset 正常、Close／Esc 可關、指引可開合、返回／主頁、篩選標籤移除、清除篩選、完整分析頁連結目標皆存在。

---

## 17. 模式選擇主頁

- 新增 `index.html` 作為進入點；使用者先選擇「地圖搜索」或「主題步道」，再進入對應模式。
- 「地圖搜索」連結至 `qgis_filter_map.html`；「主題步道」連結至 `主題步道.html`（由原先的教育導覽樣品改名而來）。
- 兩個模式頁的頂端都有「⌂ 模式選擇」連結返回 `index.html`；此連結已寫入 `build_map_package.py` 範本，重建地圖時不會消失。
- `主題步道.html` 保留步道路線與村落比較兩個分頁；原文句子按草稿保留，後加說明以「後加」標示。草稿檔本身沒有改動。
- 舊檔名 `教育導覽_樣品.html` 保留為轉址頁，避免既有書籤或預覽分頁失效。
- 重新同步到 qgis2web 匯出資料夾時，請一併複製 `index.html`、`主題步道.html`、`教育導覽_樣品.html` 與更新後的 `qgis_filter_map.html`。
- 主題步道 UI 導向：頁首增加預設展開的「如何操作 · 按鍵用途對照」，並在路線欄、站點欄、村落比較欄加入步驟編號與滑鼠提示；路線按鈕顯示「目前路線／點選切換」，人物連結改為「開啟此人物完整分析」，詞語膠囊可點並顯示發言者查詢結果。
- 最終主頁已改用「相機方案 A」：觀景窗對準村落 → 按快門與 Flash → 照片轉成檔案夾，夾內兩張紙分別連結 `qgis_filter_map.html` 與 `主題步道.html`；可按「↺ 再拍一次」回到相機畫面。`ui_options/camera_concepts/` 保留方案比較與示範檔，正式站點只使用 `index.html`。
