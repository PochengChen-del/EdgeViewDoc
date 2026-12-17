# SRS-18 Card Mode 圖紙（Grafana 風格 Dashboard）需求規格

> 文件狀態：規劃中（Proposal）
> 影響專案：`wax_hmi-designer-client`（主要）、`wax_metadata-service`（僅驗證，無資料庫結構變更）
> 參考設計：Grafana Dashboard（24 欄 Grid、Card/Panel、響應式堆疊）
> 相關文件：SDS-03（Client 設計）、SDS-06 §5–§7（Data Model / JSON）、SDS-07（Interface）、SDS-09（Key Flows）
> 設計文件：`CardMode_Design.docx`（規劃說明）、`CardMode_SDS.md`（SDS-18 軟體設計）

---

## 1. 文件目的

本文件定義 EdgeView Designer / Viewer 新增的 **Card mode 圖紙類型**。Card mode 是一種以 **Grid System** 為基礎的圖紙：

1. 每個 Widget 在圖紙上呈現為一張 **Card（卡片）**。
2. 卡片之間 **不可重疊**，位置與尺寸以 **Grid 單位** 表示（欄 x、列 y、寬 w、高 h）。
3. 卡片座標與寬高皆為 **Grid Size 的整數倍**。
4. 檢視（View）時依 Client 寬度自動切換：
   - 寬度 ≥ 斷點：以 **24 欄流體網格**隨寬度縮放顯示。
   - 寬度 < 斷點：切換為 **單欄（Single Column）由上到下堆疊**，可垂直捲動。
5. 整體互動與視覺參考 Grafana Dashboard，但 Widget 內容、資料綁定、權限、版本、縮圖等仍沿用 EdgeView 既有機制。

本文件作為產品、設計、前端（Qt/QML）、後端與測試的共同依據；實作細節、檔案配置與資料格式範例見 `CardMode_Design.docx`。

### 1.1 決策摘要（Recommended Decisions）

| 項目 | 建議決策 | 理由 |
|------|----------|------|
| 圖紙類型表示 | 以圖紙 JSON 的 `layoutMode: "card"` 區分，預設 `"free"` | 後端 `Display.content` 為 opaque JSON，無需資料庫遷移；舊圖紙完全不受影響 |
| Grid 欄數 | 預設 24 欄，可由圖紙設定改為 12 / 24 | 與 Grafana 一致，社群熟悉 |
| Grid 列高 | 預設 30（設計單位 px），間距 8，內距 16 | 與 Grafana 常數一致（`GRID_CELL_HEIGHT=30`、`GRID_CELL_VMARGIN=8`、`GRID_COLUMN_COUNT=24`） |
| 寬螢幕縮放 | 預設 Fluid（欄寬隨寬度變化，列高固定） | 與 Grafana 行為一致；另提供 Uniform（整張等比縮放）供像素精準需求 |
| 斷點 | 預設 768 px（可設定） | 一般平板／手機分界；可由圖紙設定覆寫 |
| 資料來源 | 圖紙 JSON 內容（`properties` + 每個 Widget 的 `cardX/cardY/cardW/cardH`） | 沿用現有版本、縮圖、匯出匯入、快取 |
| 後端 API | 不新增 API、不改 `Display` 資料表 | 降低風險；僅前端驗證欄位範圍 |

---

## 2. 範圍與名詞

### 2.1 名詞

| 名詞 | 說明 |
|------|------|
| Card mode 圖紙 | 以 Grid 排版、Widget 呈卡片、不可重疊的圖紙類型。 |
| Free Canvas 圖紙 | 既有圖紙類型；Widget 可自由擺放、可重疊。 |
| Grid（網格） | 由固定欄數（columns）與列高（row height）組成的排版基礎。 |
| Grid 單位（Grid Unit） | 一張卡片的座標與尺寸單位：`x`、`y`、`w`、`h` 皆為整數。 |
| Card（卡片） | 一個 Widget 加上 Card Chrome（外框、標題列、內距、背景）後的呈現單元。 |
| Card Chrome | 卡片的外觀容器：圓角、邊框、陰影、標題列、內容區。 |
| Breakpoint（斷點） | 切換「流體網格」與「單欄堆疊」的 Client 寬度門檻，預設 768 px。 |
| Fluid Grid | 寬度 ≥ 斷點時，欄寬隨容器寬度計算，列高固定；卡片不重疊。 |
| Uniform Scale | 寬度 ≥ 斷點時，整張設計畫布依 `容器寬 / 設計寬` 等比縮放。 |
| Stacked（單欄堆疊） | 寬度 < 斷點時，所有卡片依 `y`、`x` 排序，單欄由上到下排列。 |
| Collision（碰撞） | 兩張卡片的 Grid 區域重疊。 |
| Compaction（緊實化） | 排版後將卡片向上移動到不碰撞的最小 `y`，保持閱讀順序。 |
| Push-down | 移動／縮放造成碰撞時，將被碰撞的卡片向下推，直到不重疊。 |
| 設計寬（Design Width） | 圖紙儲存的邏輯寬度（例如 1920），用於縮圖與相容像素座標。 |
| 執行寬（Runtime Width） | Viewer 實際可用的容器寬度（px）。 |

### 2.2 範圍內

- 新增 Card mode 圖紙的建立、編輯、儲存、版本、縮圖、匯出／匯入、預覽與檢視。
- Grid 座標系統、吸附、碰撞處理、緊實化、卡片外觀。
- 寬螢幕流體縮放與窄螢幕單欄堆疊之響應式行為。
- Card 圖紙內嵌圖紙（`WidgetDrawingRectangle`）與 Model（`WidgetCustomRectangle`）的行為，包含 Card-in-Card、Free-in-Card、Card-in-Free 與 Model 內含內嵌圖紙。
- 與既有 Widget、資料綁定、圖紙設定（時間範圍／更新頻率）、權限、裝置變體（phone/tablet）的整合。
- 舊 Free Canvas 圖紙的完全相容。

### 2.3 範圍外（本階段）

- 從 Grafana JSON 直接匯入 Dashboard 或 Panel。
- Grafana 的 DataSource / Query / Transformation / Alert 規則模型。
- 以 Card mode 取代既有 Free Canvas；Free Canvas 仍為預設。
- 全新的後端資料表、API 或權限模型。
- Grafana 的 Row / Section 群組、Panel Repeat（列為後續 Could）。
- 3D 圖紙專屬排版（Card mode 內可放 `WidgetThreedViewer` 作為單一卡片）。
- 讓 Model 本身變成 Card 排版（Model 內部仍維持既有 Free 佈局與縮放；但 Model 內可再內嵌 Card 圖紙）。

---

## 3. 需求總覽

| 類別 | 編號範圍 | 說明 |
|------|----------|------|
| 圖紙類型與資料 | FR-CARD-001 ~ FR-CARD-009 | 建立、辨識、儲存、相容、版本、縮圖、匯出匯入、範本 |
| Grid 排版 | FR-CARD-010 ~ FR-CARD-019 | Grid 定義、幾何倍數、不可重疊、新增／刪除、碰撞、緊實化、最小尺寸、排序 |
| Designer 編輯 | FR-CARD-020 ~ FR-CARD-029 | 網格疊層、吸附拖曳、縮放、屬性編輯、卡片外觀、預覽、限制 |
| Viewer 響應式 | FR-CARD-030 ~ FR-CARD-039 | 流體縮放、單欄堆疊、斷點、重排、捲動、縮放、全螢幕、裝置變體 |
| 資料與整合 | FR-CARD-040 ~ FR-CARD-049 | 資料綁定、時間範圍、更新、權限、稽核、離線快取、i18n |
| 內嵌圖紙與 Model | FR-CARD-050 ~ FR-CARD-061 | 內嵌 Free/Card 圖紙、Card-in-Card、Model 卡片、縮放差異、循環偵測 |
| 非功能需求 | NFR-CARD-001 ~ NFR-CARD-013 | 效能、相容、可靠、安全、可用性、可維護、可測試、巢狀效能 |

優先級：**Must**（必要）、**Should**（建議）、**Could**（選項）。

---

## 4. 功能需求

### 4.1 圖紙類型與資料

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-CARD-001 | 建立 Card 圖紙 | Must | 在「建立圖紙」對話框新增「圖紙類型」選項：`Free Canvas`（既有）與 `Card Mode`。選擇 Card Mode 後，新圖紙以 Card 模式建立。 | 建立後重新開啟，圖紙被辨識為 Card mode；Free Canvas 行為不變。 |
| FR-CARD-002 | 圖紙類型辨識 | Must | 圖紙類型以內容 JSON 的 `properties.layoutMode` 表示：`"free"` 或 `"card"`；缺省視為 `"free"`。 | 舊圖紙（無此欄位）載入為 Free Canvas。 |
| FR-CARD-003 | 向後相容 | Must | 新版 Client 可開啟舊圖紙；舊版 Client 開啟 Card 圖紙時，至少能以儲存的像素座標靜態顯示，不得崩潰或資料損毀。 | 以舊版開啟 Card 圖紙可見內容；再次存檔不遺失 Card 設定（若舊版未改寫未知欄位）。 |
| FR-CARD-004 | 儲存與版本 | Must | Card 圖紙沿用 `Display.content` 與 `Display.version`；每次儲存遞增版本，內容包含 Grid 設定與每張卡片的 Grid 幾何。 | 版本遞增；重新載入幾何一致。 |
| FR-CARD-005 | 縮圖 | Should | Card 圖紙的縮圖以設計寬度（例如 1920）擷取；窄螢幕不影響縮圖。 | 縮圖可辨識卡片排版。 |
| FR-CARD-006 | 匯出／匯入 | Must | 沿用既有 Display 匯出／匯入格式；Card 設定與幾何隨 `content` 一併匯出／匯入，不新增必要欄位。 | 匯出後在另一專案匯入，Card 排版一致。 |
| FR-CARD-007 | 範本 | Should | 以 Card 圖紙建立範本時，Grid 設定（欄數、列高、間距、斷點、預設卡片尺寸）一併保存並可套用。 | 由範本建立的新 Card 圖紙保留 Grid 設定。 |
| FR-CARD-008 | 裝置變體 | Must | Card mode 與既有 `phone` / `tablet` 裝置變體正交；裝置變體可各自儲存不同 Card 內容。 | 切換裝置變體載入對應內容；無變體時回退 Default。 |
| FR-CARD-009 | 複製圖紙 | Should | 複製 Card 圖紙時，Grid 設定、卡片幾何與卡片屬性完整複製。 | 複製後排版與原圖一致。 |

### 4.2 Grid 排版

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-CARD-010 | Grid 定義 | Must | 圖紙具備 `columns`（預設 24）、`rowHeight`（預設 30）、`gap`（預設 8）、`padding`（預設 16）。 | 設定值可讀寫；超出範圍被拒絕（見 FR-CARD-018）。 |
| FR-CARD-011 | 幾何為 Grid 倍數 | Must | 每張卡片的 `x`、`y`、`w`、`h` 必須為整數 Grid 單位；渲染像素由 Grid 計算得出。 | 拖曳、縮放、屬性輸入後皆為整數；不存在小數格。 |
| FR-CARD-012 | 不可重疊 | Must | 同一圖紙內任兩張啟用中的卡片，其 Grid 區域不得重疊。 | 以重疊檢測驗證所有卡片交集為空。 |
| FR-CARD-013 | 新增卡片 | Must | 新增 Widget 至 Card 圖紙時，自動配置到第一個可容納預設尺寸（預設 `8 x 10`）的空位；若無空位則加在最下方。 | 新卡片自動出現且不與既有卡片重疊。 |
| FR-CARD-014 | 刪除卡片 | Must | 刪除卡片後，其他卡片可依緊實化設定自動上移，不得留下不必要空洞。 | 刪除後版面無重疊、順序合理。 |
| FR-CARD-015 | 移動碰撞處理 | Must | 移動卡片至已佔用區域時，採 Push-down：被碰撞卡片向下推，隨後垂直緊實化；若超過最大列數則拒絕移動並還原。 | 移動後無重疊；非法移動可還原。 |
| FR-CARD-016 | 縮放碰撞處理 | Must | 放大卡片造成碰撞時，行為與 FR-CARD-015 相同；縮小時可觸發緊實化。 | 縮放後無重疊。 |
| FR-CARD-017 | 緊實化 | Should | 支援 `vertical`（預設，向上緊實）與 `none`（不自動緊實）兩種模式。 | 切換模式後排版符合設定。 |
| FR-CARD-018 | 幾何範圍驗證 | Must | `columns` 1–48；`rowHeight` 10–200；`gap` 0–64；`padding` 0–128；卡片 `w`、`h` ≥ 1；`x`、`y` ≥ 0；最大列數可設定（預設 1000）。非法值需提示並拒絕。 | 邊界值與非法值測試通過。 |
| FR-CARD-019 | 卡片排序 | Must | Viewer 的單欄堆疊順序依 `y` 升冪、`y` 相同時依 `x` 升冪；編輯器大綱與 Tab 順序一致。 | 堆疊順序與編輯器大綱一致。 |

### 4.3 Designer 編輯

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-CARD-020 | 網格疊層 | Must | 編輯器顯示 24 欄垂直線與列高水平線；可切換顯示／隱藏。 | 疊層對齊 Grid；不影響卡片渲染。 |
| FR-CARD-021 | 拖曳吸附 | Must | 卡片拖曳時即時預覽目標格，放開後吸附到最近整數格；顯示目前 `x, y, w, h`。 | 拖曳結果必為整數格。 |
| FR-CARD-022 | 縮放吸附 | Must | 卡片八向控制點縮放時吸附至 Grid；遵守最小尺寸與不可重疊。 | 縮放結果必為整數格且無重疊。 |
| FR-CARD-023 | 屬性編輯 | Must | 屬性面板在 Card mode 顯示 `Card X (col)`、`Card Y (row)`、`Card W (cols)`、`Card H (rows)`，並隱藏或停用自由像素 `x`、`y`、`width`、`height`。 | 修改屬性後卡片位置/尺寸正確。 |
| FR-CARD-024 | 卡片外觀 | Should | 可設定標題、是否顯示標題列、描述、背景色、邊框、圓角、內容內距、陰影；預設值來自主題。 | 外觀設定即時反映並持久化。 |
| FR-CARD-025 | 預覽 | Must | Designer 提供 Card mode 預覽；可切換寬螢幕（Fluid）與窄螢幕（Stacked）預覽，或使用既有裝置模擬尺寸。 | 預覽結果與 Viewer 一致（誤差 ≤ 1 px）。 |
| FR-CARD-026 | 禁止自由重疊 | Must | Card mode 停用自由 Z 軸、旋轉、翻轉與任意像素定位；卡片順序由 Grid 決定。 | 相關控制項不可用或有明確提示。 |
| FR-CARD-027 | 卡片內容 Widget 限制 | Must | Card mode **允許** `WidgetDrawingRectangle`（內嵌圖紙）與 `WidgetCustomRectangle`（Model）作為卡片；**不允許** `WidgetDrawing`、`WidgetCustom`（圖紙／Model 根容器）直接作為卡片；`WidgetGroup` 可作為單一不透明卡片，但其內部不套用 Grid。拖入禁止項目時提示並拒絕。 | 可加入內嵌圖紙與 Model；根容器與非法項目被拒。 |
| FR-CARD-028 | 復原／重做 | Must | 新增、刪除、移動、縮放、屬性修改、碰撞推擠、緊實化皆須支援 Undo/Redo。 | 連續操作後 Undo/Redo 結果一致。 |
| FR-CARD-029 | 對齊與分佈 | Could | 在 Card mode 提供「對齊 Grid 左／右／上／下」與等寬／等高工具；本質仍為 Grid 對齊。 | 操作後幾何仍為整數格。 |

### 4.4 Viewer 響應式

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-CARD-030 | 寬螢幕流體網格 | Must | 當執行寬 `Wc ≥ breakpoint`，採用 Fluid Grid：欄寬依容器寬計算，列高固定；卡片隨寬度放大/縮小，不得重疊。 | 調整視窗寬度時卡片連續縮放且不重疊。 |
| FR-CARD-031 | 窄螢幕單欄堆疊 | Must | 當 `Wc < breakpoint`，切換為單欄：每張卡片寬度 = `Wc - 2 * padding`，依 `y`、`x` 由上到下排列，垂直捲動。 | 窄螢幕下每列僅一張卡片，可捲動看完所有卡片。 |
| FR-CARD-032 | 斷點切換 | Must | 跨越斷點時即時重排（可 100 ms debounce），不得閃爍或遺失 Widget 狀態。 | 視窗跨斷點連續來回，內容與資料狀態保留。 |
| FR-CARD-033 | 動態尺寸 | Must | 視窗大小、全螢幕切換、行動裝置旋轉皆觸發重排。 | 旋轉後版面正確。 |
| FR-CARD-034 | 縮放策略 | Should | 支援 `fluid`（預設）與 `uniform`（整張等比縮放）兩種；可由圖紙設定選擇。 | 兩種策略皆可正確顯示。 |
| FR-CARD-035 | 卡片最小高度 | Should | 單欄模式下卡片高度 = `max(cardMinHeight, h * rowHeight + (h-1) * gap)`；`cardMinHeight` 預設 120。 | 小卡片不會被壓縮到不可讀。 |
| FR-CARD-036 | 全螢幕卡片 | Could | 檢視時可將單一卡片放大為全螢幕，關閉後回到原位置與捲動位置。 | 進出全螢幕狀態一致。 |
| FR-CARD-037 | Viewer 縮放 | Should | Card mode 下停用既有「整張畫布縮放」控制；若需放大，使用瀏覽器/系統縮放或全螢幕卡片。 | 不因縮放破壞響應式排版。 |
| FR-CARD-038 | 效能 | Must | 100 張卡片於一般 PC 上拖曳／縮放維持 ≥ 30 FPS；視窗重排 < 100 ms。 | 效能測試達標。 |
| FR-CARD-039 | 無重疊保證 | Must | Viewer 任何寬度下皆不得出現卡片重疊；若資料異常（手動改 JSON），載入時自動修正並記錄警告。 | 異常 JSON 載入後仍不重疊。 |

### 4.5 資料與整合

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-CARD-040 | 資料綁定不變 | Must | 卡片內 Widget 的 Tag / Variable / Record 綁定、事件、腳本與 Free Canvas 完全一致。 | 同一 Widget 在兩種圖紙行為一致。 |
| FR-CARD-041 | 時間範圍與更新 | Must | 沿用圖紙 `settings`（`rangeFrom`、`rangeTo`、`interval`、`refreshEnabled` 等）與 `WidgetTimeController`。 | Card 圖紙可正確查詢與更新。 |
| FR-CARD-042 | Dashboard 工具列 | Could | 可選擇在 Card 圖紙頂部顯示標題、時間範圍選擇、更新按鈕、變數選擇器（參考 Grafana）。 | 工具列可開關且不遮擋卡片。 |
| FR-CARD-043 | 權限 | Must | 沿用 Display 權限與 UserAcc；Card mode 不新增權限種類。 | 無權限使用者無法開啟或編輯。 |
| FR-CARD-044 | 稽核 | Should | 建立／儲存／刪除 Card 圖紙寫入既有 ActionLog/AuditLog。 | 稽核紀錄可查詢。 |
| FR-CARD-045 | 離線快取 | Must | 沿用 `WADisplayManager` 的 display 快取、版本比對與裝置變體快取。 | 斷線後可載入最近快取。 |
| FR-CARD-046 | 多語系 | Must | 新增 UI 文字使用 `qsTr()` 並納入既有 i18n；卡片標題可為靜態文字或既有變數。 | 切換語言後 UI 文字正確。 |
| FR-CARD-047 | 主題 | Should | Card Chrome 顏色、圓角、陰影跟隨系統／View 主題；可被圖紙或卡片覆寫。 | 切換主題後外觀正確。 |
| FR-CARD-048 | 匯出縮圖 | Should | 匯出／匯入與縮圖流程不因 Card mode 改變。 | 匯出檔可還原。 |
| FR-CARD-049 | 相容 Pixel Fallback | Must | 儲存時同步寫入由 Grid 推算的像素 `x/y/width/height`，供舊版 Client 或非 Card 模式路徑使用。 | 舊版可見靜態內容；新舊欄位一致。 |

### 4.6 內嵌圖紙與 Model

> 本節定義「Card 圖紙內含內嵌圖紙／Model」與「Free 圖紙內含 Card 圖紙」的行為。重點：**內嵌 Card 圖紙不使用 Free 圖紙的 contain 縮放，而是依內嵌容器的可用寬度重新排版**。

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-CARD-050 | 允許內嵌圖紙與 Model | Must | Card 圖紙可加入 `WidgetDrawingRectangle`（引用另一張圖紙）與 `WidgetCustomRectangle`（引用 Model）作為卡片。 | 兩者可加入、儲存、重載並正常顯示。 |
| FR-CARD-051 | 內嵌 Free 圖紙行為 | Must | Card 圖紙內的 `WidgetDrawingRectangle` 若引用 **Free Canvas** 圖紙，維持既有行為：以 `min(容器寬/設計寬, 容器高/設計高)` 等比 contain 縮放，不重新排版。 | 與既有 Free 內嵌 Free 的視覺一致。 |
| FR-CARD-052 | 內嵌 Card 圖紙行為 | Must | **無論外層是 Free 或 Card 圖紙**，`WidgetDrawingRectangle` 若引用 **Card 圖紙**，**不得**使用 contain 縮放；應以容器可視寬度作為 viewport，依內嵌圖紙的 `cardBreakpoint` 選擇 Fluid 或 Stacked，並由內嵌圖紙自身的 Grid 排版。外層 Free 畫布既有的整張縮放仍可套用，但不得取代內嵌 Card 的 responsive 排版。 | 容器或外層畫布變窄時，內嵌 Card 會重排（非整張縮小）；卡片不重疊。 |
| FR-CARD-053 | 內嵌 Card 縮放基準 | Must | 內嵌 Card 的斷點判斷使用「有效可視寬度」＝容器邏輯寬 × 祖先縮放（Free 畫布縮放、Model 的 `xScaleFit`、Card host scale）。排版幾何仍以容器邏輯座標計算，避免破壞外層 WYSIWYG。 | 在 Free 畫布縮放 50% 時，內嵌 Card 依實際視覺寬度選擇模式；幾何與外框一致。 |
| FR-CARD-054 | 內嵌 Card 高度溢出 | Must | 內嵌 Card 內容高度超過容器時，預設在容器內**垂直捲動**（`embedScroll=true`）；不得撐破卡片或與其他卡片重疊。 | 高度不足時可捲動看完內容；外層卡片邊界不變。 |
| FR-CARD-055 | Card-in-Card | Must | 允許 Card 圖紙內再嵌入 Card 圖紙（可多層），但需有深度上限與循環偵測。 | 巢狀顯示正確；A→B→A 被拒並提示。 |
| FR-CARD-056 | Model 卡片行為 | Must | `WidgetCustomRectangle`（Model）作為卡片時，Model 內部維持既有 Free 佈局與 `xScaleFit/yScaleFit` 縮放；外層 Grid **不**套用到 Model 內部 Widget。Model 內可再內嵌 Card 圖紙（依 FR-CARD-052）。 | Model 卡片可正常縮放；內部 Widget 不被外層 Grid 重排。 |
| FR-CARD-057 | 卡片邊界與不重疊 | Must | 內嵌圖紙／Model 各自視為**一張卡片**，只佔用外層一個 Grid 區域；其內部內容不得影響外層其他卡片的排版。 | 外層碰撞檢測只考量卡片矩形；內嵌內容不產生額外卡片。 |
| FR-CARD-058 | 裝置變體繼承 | Should | 內嵌圖紙預設繼承最接近的父圖紙 `deviceType`（phone/tablet/default）；可選擇以 `embedDeviceType` 覆寫。 | 在 phone 模式下內嵌圖紙載入 phone 變體（若存在）。 |
| FR-CARD-059 | 獨立載入與版本 | Must | 內嵌圖紙／Model 使用各自的 content、版本、快取與載入流程；外層 content 不內嵌其內容。 | 更新內嵌圖紙後，外層無需重新儲存即可載入新版本（依快取規則）。 |
| FR-CARD-060 | 循環與深度保護 | Must | 內嵌圖紙／Model 載入時需偵測循環引用（A→B→A）並限制巢狀深度（預設 8）；超過時顯示錯誤 placeholder，不崩潰。 | 循環與超深案例可安全顯示錯誤。 |
| FR-CARD-061 | 內嵌錯誤/空白狀態 | Should | 內嵌目標不存在、無權限、載入失敗或循環時，卡片顯示明確 placeholder（含原因），外層其他卡片仍正常運作。 | 單一內嵌失敗不影響整張圖紙。 |

---

## 5. 非功能需求

| ID | 面向 | 需求 | 目標 |
|----|------|------|------|
| NFR-CARD-001 | 效能 | 卡片拖曳／縮放不應每帧重建 Widget；僅更新幾何。 | 100 張卡片 ≥ 30 FPS；重排 < 100 ms。 |
| NFR-CARD-002 | 相容 | 不改動既有 Free Canvas 行為與資料格式語意。 | 回歸測試全數通過。 |
| NFR-CARD-003 | 可靠 | 任何非法幾何、碰撞、超界資料載入時需自動修正，不得崩潰。 | 異常 JSON fuzz 測試通過。 |
| NFR-CARD-004 | 安全 | 不新增網路端點；卡片文字以純文字呈現，避免 HTML/JS 注入。 | 安全掃描無高風險項目。 |
| NFR-CARD-005 | 可用性 | 斷點切換與堆疊行為需可預期，且提供編輯器預覽。 | 使用者無需實機即可驗證。 |
| NFR-CARD-006 | 可維護 | Grid 計算、碰撞、緊實化抽為純函式（JS module），可單元測試。 | 核心演算法覆蓋率 ≥ 80%。 |
| NFR-CARD-007 | 可測試 | 提供固定 JSON 測資與視窗寬度案例（320/375/768/1024/1920）。 | 自動化或手動測試可重現。 |
| NFR-CARD-008 | 可存取 | 卡片可鍵盤聚焦，Tab 順序依 `y,x`；標題可被螢幕閱讀器讀取。 | 基本無障礙檢查通過。 |
| NFR-CARD-009 | 視覺一致 | Card Chrome 與現有主題（WATheme）一致，不硬編碼顏色。 | 深/淺主題皆正確。 |
| NFR-CARD-010 | 檔案大小 | 卡片額外欄位（4 個整數 + 少量字串）不得顯著增加 content 大小。 | 100 卡片增加 < 5%。 |
| NFR-CARD-011 | 可觀測 | 載入/儲存 Card 圖紙失敗時記錄明確 log（含 drawId、原因）。 | 可從 log 定位問題。 |
| NFR-CARD-012 | 可回溯 | 所有需求可對應設計文件章節與程式檔案。 | Traceability 表格完整。 |
| NFR-CARD-013 | 巢狀效能 | 內嵌 Card／Model 只在其 viewport 或設定變更時重排；外層 resize 需傳遞 viewport，但不得造成內層每帧重建。 | 兩層巢狀、共 100 張卡片仍 ≥ 30 FPS。 |

---

## 6. 資料模型與格式

### 6.1 圖紙根層（`Display.content` 解壓後）

```json
{
  "componentId": "WidgetDrawing",
  "properties": {
    "width": 1920,
    "height": 1080,
    "layoutMode": "card",
    "gridColumns": 24,
    "gridRowHeight": 30,
    "gridGap": 8,
    "gridPadding": 16,
    "gridCompact": "vertical",
    "cardBreakpoint": 768,
    "cardScaleMode": "fluid",
    "cardDefaultW": 8,
    "cardDefaultH": 10,
    "cardMinHeight": 120
  },
  "settings": {
    "rangeFrom": "now-1h",
    "rangeTo": "now",
    "interval": 25,
    "intervalType": "S",
    "basicInterval": 25,
    "blinkingMultiple": 20,
    "variableInterval": 100,
    "refreshEnabled": true
  },
  "children": [
    {
      "componentId": "WidgetTrend",
      "properties": {
        "waName": "trend1",
        "x": 16,
        "y": 16,
        "width": 624,
        "height": 372,
        "cardX": 0,
        "cardY": 0,
        "cardW": 8,
        "cardH": 10,
        "cardTitle": "產線溫度",
        "cardShowTitle": true,
        "cardDescription": "最近一小時"
      },
      "children": []
    }
  ]
}
```

說明：

- `layoutMode` 缺省 = `"free"`；舊資料不需遷移。
- `cardX/cardY/cardW/cardH` 為 **唯一排版依據**（整數 Grid 單位）。
- `x/y/width/height` 為 **由 Grid 推算的像素值**，用於舊版 Client fallback、縮圖與非 Card 路徑；載入 Card mode 時會被重新計算。
- `cardTitle`、`cardShowTitle`、`cardDescription` 為 Card Chrome 顯示用；未設定時使用 Widget 名稱或主題預設。
- 其餘 `settings`、`layerSettings`、`usedJS`、`scBatch`、`bindings` 等沿用既有格式。

### 6.2 欄位定義

| 欄位 | 型別 | 預設 | 範圍 | 說明 |
|------|------|------|------|------|
| `layoutMode` | string | `"free"` | `"free"` / `"card"` | 圖紙排版模式 |
| `gridColumns` | int | 24 | 1–48 | 欄數 |
| `gridRowHeight` | int | 30 | 10–200 | 每列高度（設計 px） |
| `gridGap` | int | 8 | 0–64 | 卡片間距 |
| `gridPadding` | int | 16 | 0–128 | 圖紙內距 |
| `gridCompact` | string | `"vertical"` | `"vertical"` / `"none"` | 緊實化模式 |
| `cardBreakpoint` | int | 768 | 320–4096 | 單欄切換門檻（執行 px） |
| `cardScaleMode` | string | `"fluid"` | `"fluid"` / `"uniform"` | 寬螢幕縮放策略 |
| `cardDefaultW` | int | 8 | 1–48 | 新卡片預設寬（欄） |
| `cardDefaultH` | int | 10 | 1–1000 | 新卡片預設高（列） |
| `cardMinHeight` | int | 120 | 0–2048 | 單欄卡片最小高度（px） |
| `cardX` | int | 0 | 0–47 | 卡片左上角欄索引 |
| `cardY` | int | 0 | 0–999 | 卡片左上角列索引 |
| `cardW` | int | 8 | 1–48 | 卡片寬（欄） |
| `cardH` | int | 10 | 1–1000 | 卡片高（列） |
| `cardTitle` | string | "" | — | 卡片標題；空值使用 Widget 名稱 |
| `cardShowTitle` | bool | true | — | 是否顯示標題列 |
| `cardDescription` | string | "" | — | 卡片描述（可選） |

### 6.3 Grid 與像素換算

寬螢幕（`Wc ≥ breakpoint`）：

```
pad  = gridPadding
gap  = gridGap
N    = gridColumns
colW = (Wc - 2*pad - (N-1)*gap) / N
rowH = gridRowHeight

cardPixelX(widget) = pad + cardX * (colW + gap)
cardPixelY(widget) = pad + cardY * (rowH + gap)
cardPixelW(widget) = cardW * colW + (cardW - 1) * gap
cardPixelH(widget) = cardH * rowH + (cardH - 1) * gap
```

`uniform` 模式：

```
scale = Wc / designWidth
cardPixelX = cardX_design * scale
cardPixelY = cardY_design * scale
cardPixelW = cardW_design * scale
cardPixelH = cardH_design * scale
```

窄螢幕（`Wc < breakpoint`）：

```
order = sort(items, by cardY asc, then cardX asc)
each card:
  width  = Wc - 2*gridPadding
  height = max(cardMinHeight, cardH * gridRowHeight + (cardH - 1) * gridGap)
  y      = 累加前一張卡片高度 + gridGap
```

### 6.4 碰撞與緊實化

- 佔用表：`occupied[row][col] = waName`，範圍 `0 ≤ col < columns`、`0 ≤ row < maxRows`。
- 碰撞判定：兩矩形 `rectA`、`rectB` 滿足
  `A.x < B.x + B.w && A.x + A.w > B.x && A.y < B.y + B.h && A.y + A.h > B.y`。
- 移動／縮放流程：
  1. 計算目標 rect。
  2. 若超出 `[0, columns)` 或 `row + h > maxRows`，拒絕。
  3. 找出所有與目標 rect 碰撞的卡片。
  4. 依 `y` 升冪，將碰撞卡片向下推到不碰撞（Push-down）。
  5. 執行 `gridCompact == "vertical"` 時，依 `y`、`x` 升冪將卡片上移直到碰到其他卡片或頂端。
  6. 驗證無重疊；若失敗則回滾。
- 新增流程：由 `y=0`、`x=0` 開始掃描，找第一個可容納 `cardDefaultW × cardDefaultH` 的位置；找不到則放 `y = maxBottom`。

### 6.5 內嵌圖紙與 Model 的資料與縮放規則

#### 6.5.1 內嵌 Widget 屬性

`WidgetDrawingRectangle`（內嵌圖紙）新增：

| 欄位 | 型別 | 預設 | 說明 |
|------|------|------|------|
| `embedScaleMode` | string | `"auto"` | `auto`（依目標圖紙 `layoutMode`）／`responsive`（強制 Card 響應式）／`contain`（強制等比 contain） |
| `embedScroll` | bool | true | 內嵌 Card 高度溢出時是否垂直捲動 |
| `embedChrome` | string | `"inherit"` | `inherit` / `show` / `hide`：內嵌 Card 是否顯示自身 Card Chrome |
| `embedDeviceType` | string | `"inherit"` | `inherit` / `default` / `phone` / `tablet` |
| `embedMaxDepth` | int | 8 | 巢狀深度上限（可由圖紙覆寫） |

`WidgetCustomRectangle`（Model）沿用既有 `modelId`、`addlProps`、`variableBind`；新增可選：

| 欄位 | 型別 | 預設 | 說明 |
|------|------|------|------|
| `embedChrome` | string | `"inherit"` | 若 Model 內含 Card 圖紙，控制其 Card Chrome |
| `embedScroll` | bool | true | 若 Model 內含 Card 圖紙，控制其垂直捲動 |

#### 6.5.2 縮放行為矩陣（重要）

| 外層容器 | 內嵌內容 | 內層排版 | 內層縮放 | 斷點基準 | 高度溢出 |
|----------|----------|----------|----------|----------|----------|
| Free 圖紙 | Free 圖紙 | Free（不變） | `min(容器寬/設計寬, 容器高/設計高)` contain | 不適用 | 依 contain 縮放 |
| Free 圖紙 | **Card 圖紙** | **Card 響應式** | **不額外 contain（scale=1）** | 容器邏輯寬 × 外層 hostScale | 內部垂直捲動（`embedScroll`） |
| Card 圖紙 | Free 圖紙 | Free（不變） | contain | 不適用 | 依 contain 縮放 |
| Card 圖紙 | **Card 圖紙** | **Card 響應式** | **不額外 contain（scale=1）** | 卡片 body 寬（hostScale=1） | 內部垂直捲動 |
| 任意 | Model（DataModel） | Free（Model 內部） | `xScaleFit/yScaleFit` 延展 | 不適用 | 依 Model 內容與縮放 |
| Model 內 | Card 圖紙 | Card 響應式 | 不額外 contain | 容器寬 × Model `xScaleFit` × 外層 hostScale | 內部垂直捲動 |

> 關鍵差異：Free 圖紙內嵌 Free 圖紙是「整張等比縮小／放大」；Card 圖紙內嵌 Card 圖紙是「依容器寬度重新排版」。兩者不可混用。

#### 6.5.3 有效可視寬度

```
effectiveViewportWidth =
    embeddedContainerLogicalWidth
    × ancestorScaleX（Free 畫布縮放 / Model xScaleFit / Card host scale）
```

- 內層 `CardLayoutEngine` 以 `effectiveViewportWidth` 與 `cardBreakpoint` 選擇 Fluid / Stacked。
- 幾何計算仍使用 `embeddedContainerLogicalWidth`（邏輯座標），避免破壞外層 WYSIWYG。
- 若 `embedScaleMode="contain"`，忽略上述規則，改用 contain。

#### 6.5.4 循環與深度

- 載入內嵌圖紙／Model 時傳遞 `ancestry = [drawingId/modelId, ...]`。
- 若目標 id 已在 `ancestry` 中，拒絕載入並顯示 `E_CARD_EMBED_CYCLE` placeholder。
- 巢狀深度超過 `embedMaxDepth`（預設 8）時，顯示 `E_CARD_EMBED_DEPTH` placeholder。
- 錯誤只影響該內嵌卡片，不影響外層其他卡片。

---

## 7. 介面與系統整合

### 7.1 前端（`wax_hmi-designer-client`）

| 區域 | 檔案/模組 | 變更 |
|------|-----------|------|
| 常數與列舉 | `Common/Define.qml` | 新增 `LayoutMode`、`CardScaleMode`、`GridCompact` 等 enum／預設值與i18n |
| 圖紙建立 | `ui/page/Editor/component/dialog/CreateDrawingDialog.qml` | 新增「圖紙類型」選項、Card 預設 Grid 設定 |
| 圖紙屬性 | `ui/page/Editor/module/right/Properties.qml`、`waobjectProperties.js` | Card mode 顯示 Grid 幾何欄位；新增圖紙與 Widget 的 Card 屬性 |
| 編輯器內容 | `ui/page/Editor/module/content/EditorContent.qml` | 依 `layoutMode` 切換 Card Editor Canvas |
| Viewer 內容 | `ui/page/Editor/module/content/ViewerContent.qml` | 依 `layoutMode` 切換 Card Viewer Canvas |
| 建立/儲存 | `EditorContent.qml`、`EditorFunction.qml`、`waobjectJson.js` | 序列化／反序列化 Grid 設定與卡片幾何；儲存 pixel fallback |
| Card 元件 | 新 `ui/component/card/*.qml` | `CardCanvas`、`CardGrid`、`CardItem`、`CardChrome`、`CardGridOverlay` |
| 內嵌圖紙 | `ui/component/widgets/WADrawingRectangle.qml` | 依目標 `layoutMode` 切換 contain / responsive；設定 viewport、scroll、deviceType、循環偵測 |
| 內嵌 Model | `ui/component/widgets/WACustomRectangle.qml` | 維持 Model 內部 Free 佈局與 `xScaleFit/yScaleFit`；傳遞 host scale 給內含 Card 圖紙 |
| 排版演算法 | 新 `ui/global/cardLayout.mjs` | 純函式：座標換算、碰撞、Push-down、緊實化、響應式排序、有效視寬換算 |
| 資源 | `qml.qrc`（及平台 qrc） | 註冊新 QML/JS 檔案 |
| 圖示 | `Assets/icons` | Card 圖紙／Card 模式圖示 |

### 7.2 後端（`wax_metadata-service`）

| 項目 | 變更 |
|------|------|
| `Display` / `DisplayMobile` 資料表 | **無結構變更**；`content` 仍為 opaque JSON |
| `/api/createdisplay`、`/api/getdisplaydetail` 等 | **無 API 變更** |
| 驗證 | 後端不需解析 Card 設定；由 Client 驗證。若未來需伺服器端檢查，可於存檔時驗證 JSON 大小與基本欄位 |
| 匯出／匯入 | 無變更（content 隨檔傳遞） |
| 縮圖 | 無變更（Client 上傳） |

> 若產品要求「Card 圖紙」在檔案樹有獨立類型或可被查詢篩選，才需評估新增 `ObjectPath.objecttype` 或 `Display` 欄位；本規劃不建議，以避免遷移與相容風險。

### 7.3 與 Grafana 的對照

| Grafana | EdgeView Card Mode |
|---------|--------------------|
| Dashboard | Card 圖紙（`Display`） |
| Panel | Card（Widget + Card Chrome） |
| `GRID_COLUMN_COUNT = 24` | `gridColumns = 24` |
| `GRID_CELL_HEIGHT = 30` | `gridRowHeight = 30` |
| `GRID_CELL_VMARGIN = 8` | `gridGap = 8` |
| Panel `gridPos {x,y,w,h}` | `cardX/cardY/cardW/cardH` |
| Drag/resize snap | 拖曳／縮放吸附 Grid |
| No overlap / push-down | 不可重疊 / Push-down |
| Mobile stacked | 單欄堆疊 |
| Panel header/menu | Card Chrome 標題列／選單 |
| Time picker / variables | 沿用 `settings` / `WidgetTimeController`（工具列為 Could） |

---

## 8. 驗收情境（Given / When / Then）

1. **建立與相容**
   - Given 既有 Free Canvas 圖紙；When 以新版開啟；Then 行為與版面完全不變。
   - Given 新建 Card 圖紙；When 儲存後重開；Then `layoutMode=card` 且 Grid 幾何一致。

2. **Grid 幾何**
   - Given Card 圖紙；When 拖曳卡片到任意位置；Then 放開後 `x/y` 為整數且不重疊。
   - Given 卡片 `w=8, h=10`；When 縮放；Then `w/h` 為整數且不與他卡重疊。

3. **碰撞**
   - Given A 卡在 `(0,0,8,10)`、B 卡在 `(8,0,8,10)`；When 將 A 移到 `(4,0)`；Then B 被向下推且最終兩卡不重疊。

4. **響應式**
   - Given `breakpoint=768`；When 視窗寬 1024；Then 顯示 24 欄流體網格，卡片隨寬度縮放。
   - When 視窗寬 600；Then 切換單欄，每列一張卡，可垂直捲動。
   - When 由 600 拉回 1024；Then 回到流體網格且資料狀態保留。

5. **資料**
   - Given 卡片內有 Tag 綁定；When 切換寬窄模式；Then 數值持續更新且不中斷。

6. **效能**
   - Given 100 張卡片；When 拖曳與調整視窗；Then 不低於 30 FPS、重排 < 100 ms。

7. **異常資料**
   - Given 手動將兩卡設為重疊；When 載入；Then 自動修正並記錄警告，不崩潰。

8. **Free 內嵌 Card 圖紙（縮放差異）**
   - Given 一張 Free 圖紙內含 `WidgetDrawingRectangle`，引用一張 Card 圖紙；When 容器寬度由 900 縮到 500（有效視寬 < 768）；Then 內嵌 Card 切換為單欄堆疊，**不是**整張等比縮小；When 再放大回 900；Then 回到 Fluid Grid，內層捲動位置盡量保留。
   - Given 內嵌 Card 內容高度大於容器；When 預覽；Then 容器內可垂直捲動，外層 Free 圖紙幾何不變。

9. **Card 內嵌 Free/Card/Model**
   - Given Card 圖紙加入 `WidgetDrawingRectangle`（Free 圖紙）；Then 以 contain 縮放，行為與既有 Free 內嵌 Free 一致。
   - Given Card 圖紙加入 `WidgetDrawingRectangle`（Card 圖紙）；Then 以卡片 body 寬度重排，不使用 contain；內容過高時可捲動。
   - Given Card 圖紙加入 `WidgetCustomRectangle`（Model）；Then Model 內部維持 Free 佈局與 `xScaleFit/yScaleFit`，外層 Grid 不重排 Model 內部。
   - Given Model 內含 Card 圖紙；Then 內含 Card 依有效視寬重排，且不影響外層卡片。

10. **循環與深度**
    - Given A 內嵌 B、B 內嵌 A；When 載入 A；Then B 顯示循環錯誤 placeholder，A 其他卡片正常。
    - Given 巢狀深度超過 8；Then 顯示深度錯誤 placeholder，不崩潰。

---

## 9. 風險與限制

| 風險 | 影響 | 對策 |
|------|------|------|
| 新舊 Client 對未知欄位處理不一致 | 舊版存檔可能遺失 Card 設定 | 同步寫入像素 fallback；必要時在 metadata 保留原始 content 備份 |
| 卡片內 Widget 對極端寬高比不適應 | 圖表文字重疊或空白 | 提供最小尺寸建議與編輯器警告；Card Chrome 內建 padding 與 clip |
| 巢狀容器（內嵌圖紙／Model）行為不一致 | 內外縮放規則衝突、內容重疊 | 以 §6.5 縮放矩陣明確定義；內嵌 Card 一律 responsive、Free 一律 contain；Model 維持 Free |
| 內嵌 Card 高度溢出 | 內容被裁切或撐破卡片 | `embedScroll=true` 內部垂直捲動；必要時 clip |
| 循環引用／過深巢狀 | 無限載入或崩潰 | ancestry 偵測 + `embedMaxDepth`（預設 8）+ 錯誤 placeholder |
| 100+ 卡片效能 | 拖曳卡頓 | 純幾何更新、避免重建、必要時虛擬化（Could） |
| 斷點與既有縮放衝突 | Viewer 行為不一致 | Card mode 停用舊縮放；以 Card Canvas 專用排版；內嵌 Card 以有效視寬判斷 |
| Uniform 模式字體過小 | 可讀性差 | 預設 Fluid；Uniform 僅供特殊需求 |

---

## 10. 實作階段（建議）

| 階段 | 內容 | 產出 |
|------|------|------|
| P0 | Grid 資料格式、`cardLayout.mjs` 純函式、單元測試 | 可驗證的排版核心 |
| P1 | Create/Properties/儲存載入、Card Editor Canvas、Grid 疊層、吸附 | 可建立與編輯 Card 圖紙 |
| P2 | 碰撞 Push-down、緊實化、Undo/Redo、卡片外觀 | 完整編輯體驗 |
| P3 | Card Viewer Canvas、斷點/堆疊/流體縮放、裝置變體 | 可正式檢視 |
| P4 | 預覽、匯出匯入/範本驗證、效能優化、i18n、無障礙 | 可發布 |
| P5（Could） | Dashboard 工具列、全螢幕卡片、Row/Section、Panel Repeat | 進階功能 |

---

## 11. 待確認事項（Open Questions）

1. 圖紙類型要以「content 屬性」區分（本文件建議），或新增獨立 `FileType` / `objecttype`？
2. 預設欄數固定 24，或允許使用者在建立時選 12/24？
3. 預設縮放策略為 Fluid（建議）或 Uniform？
4. 斷點 768 px 是否符合實際場域（Kiosk/平板/手機）？是否需依裝置類型覆寫？
5. `WidgetGroup` 是否允許作為單一不透明卡片？（`WidgetDrawing` / `WidgetCustom` 根容器已確定不允許。）
6. 卡片標題是否需要支援 i18n 多語與變數插值？
7. 是否需要 Grafana 風格 Row/Section 與 Panel Repeat（本階段列 Could）？
8. 窄螢幕單欄模式下，卡片高度應保留原列高比例，或統一固定高度？
9. 內嵌 Card 的 `embedScaleMode` 預設 `auto` 是否足夠？是否需要 UI 讓使用者強制 contain？
10. 內嵌 Card 是否預設顯示自身的 Card Chrome，或由外層卡片統一外觀（`embedChrome`）？
11. Model 本身是否也需要 Card 排版（本階段列範圍外）？

---

## 12. 可回溯性（Traceability）

| 需求 | 設計文件章節 | 主要程式區域 |
|------|--------------|--------------|
| FR-CARD-001~009 | 設計文件 §3、§4 | `CreateDrawingDialog.qml`、`WADisplayManager.qml`、`DisplayModel.go`（唯讀） |
| FR-CARD-010~019 | 設計文件 §5 | `cardLayout.mjs`、`CardCanvas.qml`、`CardGridOverlay.qml` |
| FR-CARD-020~029 | 設計文件 §6 | `EditorContent.qml`、`EditorFunction.qml`、`Properties.qml` |
| FR-CARD-030~039 | 設計文件 §7 | `ViewerContent.qml`、`CardViewerCanvas.qml`、`CardItem.qml` |
| FR-CARD-040~049 | 設計文件 §8 | `waobjectJson.js`、`WADisplayManager.qml`、`WATheme` |
| FR-CARD-050~061 | 設計文件 §5.5、§5.6；SDS §3.10、§7.7、§7.8 | `WADrawingRectangle.qml`、`WACustomRectangle.qml`、`CardEmbedHost.qml`、`CardViewerCanvas.qml`、`cardLayout.mjs` |
| NFR-CARD-001~013 | 設計文件 §9 | 全體 |

---

> 本 SRS 與 `CardMode_Design.docx`、`CardMode_SDS.md` 為同一規劃版本；若衝突，以 SRS 的需求編號與驗收條件為準，SDS 提供實作細節，設計文件提供示意與說明。
