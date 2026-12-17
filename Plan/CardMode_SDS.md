# SDS-18 Card Mode 圖紙設計（Grafana-style Dashboard）

> 文件狀態：設計中（Design）
> 對應需求：[CardMode_SRS.md](CardMode_SRS.md)（FR-CARD-001~049、NFR-CARD-001~012）
> 影響專案：`wax_hmi-designer-client`（主要）、`wax_metadata-service`（僅確認 content 相容，無資料庫結構變更）
> 相關文件：SDS-03（Client 設計）、SDS-06 §5–§7（Data Model / JSON）、SDS-07（Interface）、SDS-09（Key Flows）
> 設計規劃：[CardMode_Design.docx](CardMode_Design.docx)

---

## 1. 設計目的與範圍

本文件將 SRS-18 的 Card Mode 需求落實為可實作的軟體設計，涵蓋：

1. Card 圖紙的資料格式、序列化／反序列化與向下相容。
2. Grid 排版引擎（座標換算、碰撞、Push-down、緊實化、響應式排序）。
3. Designer 的 Grid 疊層、拖曳／縮放吸附、Card Chrome、屬性面板與 Undo/Redo。
4. Viewer 的 Fluid Grid、Uniform Scale、單欄堆疊與斷點重排。
5. 與既有 `EditorContent` / `ViewerContent` / `WADrawing` / `BaseWidget` / `waobjectJson` 的整合點。
6. 效能、錯誤處理、測試與建置設定。

### 1.1 範圍內

- Client 端 QML/JS 的新增與修改。
- `Display.content` JSON 的新欄位與相容策略。
- 既有 Widget、資料綁定、圖紙設定、版本、縮圖、匯出／匯入、快取、權限的沿用。

### 1.2 範圍外

- 新增後端資料表、API、權限模型。
- Grafana JSON 匯入、Grafana DataSource / Query / Transformation。
- 卡片內嵌套 Card 圖紙。
- Grafana Row / Section、Panel Repeat（列為後續 Could）。
- Free Canvas 行為變更。

---

## 2. 設計總覽

```mermaid
flowchart TB
    subgraph Designer["Designer（wa-hmi-designer）"]
        CD["CreateDrawingDialog<br/>選擇 Free / Card"]
        EC["EditorContent<br/>load / save / template"]
        CE["CardEditorCanvas<br/>Grid overlay + overlay layer"]
        CO["CardEditOverlay<br/>move / resize handles"]
        CC["CardLayoutController<br/>commit / undo / normalize"]
    end

    subgraph Viewer["Viewer（wa-hmi-designer）"]
        VC["ViewerContent<br/>load / device variant"]
        CV["CardViewerCanvas<br/>viewport + breakpoint"]
    end

    subgraph Shared["共用"]
        ENG["CardLayoutEngine<br/>cardLayout.mjs（pure JS）"]
        CH["CardChrome<br/>background / header / menu"]
        JSON["waobjectJson.js<br/>serialize / deserialize"]
        WAD["WADrawing<br/>root config properties"]
        BW["BaseWidget<br/>cardX/Y/W/H + card title"]
    end

    subgraph Store["儲存"]
        META["wax_metadata-service<br/>Display.content (opaque JSON)"]
    end

    CD --> EC
    EC --> CE
    CE --> CO
    CE --> CC
    CC --> ENG
    CO --> ENG
    CE --> CH
    CV --> ENG
    CV --> CH
    VC --> CV
    EC --> JSON
    VC --> JSON
    JSON --> WAD
    JSON --> BW
    EC --> META
    VC --> META
```

### 2.1 關鍵設計決策

| 決策 | 設計 | 理由 |
|------|------|------|
| 圖紙類型表示 | `WADrawing.layoutMode`：`"free"`（預設）/ `"card"` | content 為 opaque JSON；不新增 FileType / DB 欄位；舊圖紙零遷移 |
| 排版依據 | 每個 Widget 的 `cardX/cardY/cardW/cardH`（整數格） | 可序列化、可複製、可 Undo；與 Widget 生命週期一致 |
| 像素座標 | 由 Grid 推算後寫入既有 `x/y/width/height` | 舊版 Client / 非 Card 路徑 fallback；縮圖穩定 |
| 排版引擎 | 純 JS `cardLayout.mjs` | Designer 與 Viewer 共用；可單元測試 |
| 卡片呈現 | `CardChrome` 作為背景層，Widget 仍為 `WADrawing` 子項 | 不破壞既有 Widget 樹、綁定、選取與序列化 |
| 編輯互動 | `CardEditOverlay` 處理移動／縮放，停用自由像素拖曳 | 將所有變更收斂到 Grid 與 Undo |
| 響應式 | Viewer 專用 `CardViewerCanvas`，不使用舊 `Scale` transform | 可實現 Fluid 與單欄自然尺寸；避免整張縮小 |
| 後端 | 不改 `Display` / `DisplayMobile` / API | 降低風險；content 向後相容 |

---

## 3. 模組設計

### 3.1 Client 模組結構

```text
wa-hmi-designer/
  Common/
    Define.qml                      // LayoutMode / CardScaleMode / GridCompact / 預設常數
    WADisplayManager.qml            // 既有 display 快取（不變）
  ui/
    component/
      card/                         // 新增
        CardCanvas.qml              // 共用畫布：viewport、item 管理、layout 套用
        CardViewerCanvas.qml        // Viewer 專用：斷點、Fluid/Uniform/Stacked；亦供內嵌使用
        CardEditorCanvas.qml        // Designer 專用：Grid 疊層、overlay、preview
        CardEmbedHost.qml           // 內嵌 Card host：viewport、Flickable、scroll、chrome 控制
        CardChrome.qml              // 卡片背景、邊框、圓角、陰影、標題列、選單
        CardEditOverlay.qml         // 編輯用移動／縮放控制與目標格預覽
        CardGridOverlay.qml         // 欄／列線、ruler、座標提示
      widgets/
        WADrawing.qml               // 新增 card config properties
        BaseWidget.qml              // 新增 cardX/Y/W/H、cardTitle 等
    global/
      cardLayout.mjs                // 新增：純函式排版引擎
      cardLayoutController.qml      // 新增：狀態、commit、Undo/Redo、normalize
      waobjectJson.js               // 序列化／反序列化 card 欄位與 cardMode filter
      waobjectProperties.js         // WidgetDrawing / Widget 的 Card 屬性
    page/Editor/
      component/dialog/
        CreateDrawingDialog.qml     // 圖紙類型與 Grid 預設值
        CardSettingsDialog.qml      // 進階 Grid / 響應式設定（新增）
      module/
        DrawingInfo.qml             // 可選：cardConfig 快取（若採 top-level 方案）
        content/
          EditorContent.qml         // 分支：CardEditorCanvas
          ViewerContent.qml         // 分支：CardViewerCanvas
        right/Properties.qml        // Card 幾何欄位
        EditorFunction.qml          // 儲存、複製、匯出／匯入、Undo
        ViewerFunction.qml          // 檢視、全螢幕、縮放
  qml.qrc                           // 註冊新增檔案
```

### 3.2 `CardLayoutEngine`（`ui/global/cardLayout.mjs`）

排版引擎為**無狀態純函式模組**，不直接操作 QML Item。輸入為 config 與 item 清單，輸出為幾何與新 item 清單。

#### 3.2.1 資料型別

```js
// config
{
  columns: 24,
  rowHeight: 30,
  gap: 8,
  padding: 16,
  compact: "vertical",      // "vertical" | "none"
  breakpoint: 768,
  scaleMode: "fluid",       // "fluid" | "uniform"
  defaultW: 8,
  defaultH: 10,
  minHeight: 120,
  maxRows: 1000
}

// item
{
  id: "WaWidget_xxx",       // waName
  x: 0, y: 0, w: 8, h: 10   // grid units
}

// rect（像素）
{ x, y, width, height }
```

#### 3.2.2 公開 API

| 函式 | 說明 |
|------|------|
| `normalizeConfig(raw)` | 套用預設值、clamp 範圍、去除非法欄位。 |
| `normalizeItems(items, cfg)` | clamp x/y/w/h、移除超出欄數、修正重疊、限制 `maxRows`。 |
| `findFreeSlot(items, w, h, cfg)` | 由左上掃描第一個可容納位置；找不到回傳 `{x:0, y:maxBottom}`。 |
| `detectCollisions(a, items)` | 回傳與 rect `a` 重疊的 item 清單。 |
| `pushDown(items, moving, target, cfg)` | 將 moving 放到 target，碰撞項目向下推，回傳新 items。 |
| `compactVertical(items, cfg)` | 依 y/x 升冪向上緊實，回傳新 items。 |
| `layoutFluid(items, viewportWidth, cfg)` | 回傳 `{ rects, contentWidth, contentHeight }`。 |
| `layoutUniform(items, viewportWidth, designWidth, cfg)` | 整張等比縮放的 rects。 |
| `layoutStacked(items, viewportWidth, cfg)` | 單欄堆疊的 rects 與 contentHeight。 |
| `sortStack(items)` | 依 `y` 升冪、`y` 相同依 `x` 升冪。 |
| `toPixelRect(item, cfg, metrics)` | 單一 item 的像素 rect。 |
| `applyToItems(items, rects)` | 將像素 rect 映射回 item（僅用於 fallback 寫入）。 |

#### 3.2.3 不變式

- `item.x ≥ 0`、`item.y ≥ 0`、`item.w ≥ 1`、`item.h ≥ 1`。
- `item.x + item.w ≤ cfg.columns`。
- 任兩 item 的 grid rect 交集為空。
- `layout*` 回傳的 rects 不得超出 `contentWidth/contentHeight`。
- `sortStack` 的順序即 Viewer 的顯示順序。

### 3.3 `CardCanvas.qml`

共用的 QML 畫布，負責：

- 管理 `cardChromeLayer`（背景）、`contentLayer`（Widget 樹）、`overlayLayer`（編輯）。
- 接收 `viewportWidth`、`config`、`items`，呼叫 `CardLayoutEngine` 取得 rects。
- 監聽視窗尺寸變化，重新排版（Viewer）。
- 提供 `itemRect(waName)`、`relayout()`、`preview(target)`、`commit()`。
- 不直接修改 Widget 綁定或資料；只改幾何。

```qml
Item {
    id: canvas
    property real viewportWidth: width
    property var config
    property var items: []
    property bool editMode: false

    Item { id: chromeLayer }                 // z: 0
    Item { id: contentLayer }                // z: 1，內含 WADrawing
    Item { id: overlayLayer; visible: editMode } // z: 2

    function relayout() {
        const result = engine.layout(items, viewportWidth, config);
        applyRects(result.rects);
        width = result.contentWidth;
        height = result.contentHeight;
    }
}
```

### 3.4 `CardChrome.qml`

每張卡片建立一個 `CardChrome` 實例，放在 `chromeLayer`，位於 Widget 後方：

| 子元件 | 說明 |
|--------|------|
| `background` | 圓角矩形、背景色、邊框、陰影。 |
| `header` | 標題列：標題、描述、右側選單；高度可設定。 |
| `bodyHost` | 只是一個視覺區域（不承载 Widget）；用來計算內距。 |
| `shadow` | 使用 `MultiEffect` 或既有 `CustomRectangularShadow`，可依主題關閉。 |
| `menuButton` | View 模式的卡片選單（全螢幕、檢視資訊，Could）。 |

`CardChrome` 不擁有 Widget；Widget 仍是 `WADrawing` 的子項，幾何由 `CardCanvas` 設定到 `bodyRect`。

### 3.5 `CardEditOverlay.qml`

編輯器每張卡片一個 overlay，負責：

- 標題列區域：拖曳移動。
- 外框八向：縮放。
- 顯示目前 `x/y/w/h` 與目標格 ghost。
- 產生 `preview`，放開後交給 `CardLayoutController.commit()`。
- 若目標非法（超出欄數、超過 maxRows），顯示紅色並在放開時回滾。

> 設計要點：Card Mode 下停用既有 Widget 自由拖曳／縮放，避免兩套幾何邏輯競爭。Widget 本體仍可被點選（選取由 `EditorSelectManager` 處理）。

### 3.6 `CardLayoutController`

集中管理所有 Card 幾何變更與 Undo/Redo：

| 方法 | 說明 |
|------|------|
| `load(config, items)` | 載入並 normalize。 |
| `applyConfig(newCfg, record)` | 套用 Grid 設定，重新 normalize + relayout，記錄 Undo。 |
| `addItem(widget, w, h)` | 找空位、加入、relayout。 |
| `moveItem(id, x, y)` | Push-down + compact。 |
| `resizeItem(id, w, h)` | 碰撞處理 + compact。 |
| `removeItem(id)` | 移除 + compact。 |
| `previewMove(id, x, y)` | 只回傳預覽 rects，不改資料。 |
| `commitPreview()` | 套用預覽並記錄 Undo。 |
| `relayout()` | 依目前 viewport / config 重新計算像素幾何。 |

#### 3.6.1 Undo/Redo 命令

沿用 `WidgetManager.records` 與既有 `widget update multi` 命令。所有受影響的 Widget（包含被推擠者）集中在同一筆 record：

```text
undoCmds:
  widget update multi ["waNameA {"cardX":0,"cardY":0,"cardW":8,"cardH":10,"x":16,"y":16,"width":624,"height":372}",
                       "waNameB {"cardX":8,...}"]
  widget update <rootWaName> {"gridColumns":24,"gridRowHeight":30,...}   // 僅設定變更時
redoCmds:
  同上，填入新值
```

若變更包含新增／刪除，沿用既有 `widget create` / `widget delete` 命令，並在同一 record 內先後排列，確保 Undo 能完整還原。

### 3.7 `EditorContent.qml` 整合

- 載入時：解析 `jsonObject` 後，若 `properties.layoutMode === "card"`：
  - 建立 `CardEditorCanvas`，將 `currentDrawing` 置入 `contentLayer`。
  - 讀取每張 Widget 的 `cardX..`，套用 `normalizeItems` 修正。
  - 依設計寬（`drawing.width`）計算初始像素幾何。
- 儲存時（`saveTempDrawing`）：
  - 先由 `CardLayoutController` 取得目前的 `items`。
  - 將每張 Widget 的 `cardX..` 與由 Grid 推算的 `x/y/width/height` 寫回 Widget 屬性。
  - `jsonData.properties` 由 `waobjectToJsonObject` 自動帶出 Card 設定（若採 root property 方案）。
- 切換圖紙／關閉：銷毀 Card Canvas 與 Chrome，避免殘留。

### 3.8 `ViewerContent.qml` 整合

- `_continueLoadCurrentDrawing()` 建立 `currentDrawing` 後，若為 Card mode：
  - 不套用既有 `scaleForScaling` 的整張縮放路徑。
  - 建立 `CardViewerCanvas`，以 `view.width` 作為 `viewportWidth`，依 `breakpoint` 選擇 `Fluid` / `Uniform` / `Stacked`。
  - 將 `currentDrawing` 放入 `contentLayer`，並依 rects 設定每個 Widget 幾何。
- 視窗尺寸變化：debounce 100 ms 後呼叫 `relayout()`；若跨斷點，重排但不重建 Widget。
- 縮放：Card mode 停用舊的 `zoomSettings.magnification` 縮放控制；可選擇全螢幕卡片（Could）。
- 裝置變體：沿用 `WADisplayManager` 的 `phone` / `tablet` content；Card Canvas 只負責排版。

### 3.9 `wax_metadata-service`

| 項目 | 設計 |
|------|------|
| 資料表 | 不變更。 |
| API | 不變更。 |
| content | 視為 opaque JSON；不解析 Card 欄位。 |
| 版本 / 縮圖 / 匯出匯入 / 權限 / 快取 | 沿用既有流程。 |
| 可選防護 | 存檔時檢查 content 大小上限；不檢查 Card 幾何。 |

### 3.10 內嵌圖紙與 Model

本節定義兩種「卡片內容」：

- **內嵌圖紙**：`WidgetDrawingRectangle`（屬性 `drawingId`），引用另一張 `Display`。
- **Model**：`WidgetCustomRectangle`（屬性 `modelId`），引用一個 `DataModel`。

兩者在外層 Card 圖紙中都只佔用**一張卡片的 Grid 區域**；其內部內容不參與外層 Grid。

#### 3.10.1 共用契約

| 契約 | 設計 |
|------|------|
| 外層卡片 | `WidgetDrawingRectangle` / `WidgetCustomRectangle` 與一般 Widget 一樣有 `cardX/Y/W/H`、`cardTitle`。 |
| 內部佈局 | 由內嵌內容自己的 `layoutMode` / Model 佈局決定，外層不介入。 |
| 邊界 | 卡片 body 為 clip 邊界；內容不得覆蓋外層其他卡片。 |
| 載入 | 使用既有 `WADisplayManager.getNewestDisplay` / `DataModelAPI` 流程；外層 content 不內嵌其內容。 |
| 版本 | 內嵌目標各自版本化；外層只保存 `drawingId` / `modelId`。 |
| 裝置變體 | 預設繼承最近父圖紙的 `deviceType`；可由 `embedDeviceType` 覆寫。 |
| 循環 | 傳遞 `ancestry`（drawingId / modelId）；重複即拒絕。 |
| 深度 | `embedMaxDepth` 預設 8；超過即顯示錯誤 placeholder。 |

#### 3.10.2 `WADrawingRectangle` 分支

`WADrawingRectangle.loadCurrentDrawing()` 在取得 `jsonObject` 後，依 `jsonObject.properties.layoutMode` 分支：

```text
if (targetLayoutMode === "card" && embedScaleMode !== "contain"):
    host = create CardEmbedHost(parent=drawContentItem)
    host.viewportWidth  = bodyWidth
    host.viewportHeight = bodyHeight
    host.hostScale      = getEffectiveScaleX(drawItem)
    host.scrollEnabled  = embedScroll
    host.chromeMode     = embedChrome

    jsonObject.properties.scale = 1                 // 不使用 contain
    nestedDrawing = create(parent=host.canvas.contentLayer, ...)
    host.canvas.attachDrawing(nestedDrawing)        // 接管 children，跑 Card layout
    host.contentHeight = host.canvas.layoutContentHeight
else:
    // 既有 Free 行為
    scaleW = bodyWidth / designWidth
    scaleH = bodyHeight / designHeight
    jsonObject.properties.scale = min(scaleW, scaleH)
    nestedDrawing = create(parent=drawContentItem, ...)
```

- `setDrawScale()` 也需分支：
  - Card responsive：`host.setViewport(bodyWidth, bodyHeight, hostScale)`；不設定 contain scale。
  - Free / contain：維持 `setProperty("scale", min(scaleW, scaleH))`。
- 內嵌 Card 的高度：`CardViewerCanvas.layoutContentHeight` 即內容高；`CardEmbedHost` 的 `Flickable.contentHeight` 使用它，view height 固定為 `bodyHeight`。
- `embedScroll=false`：`CardEmbedHost` 以 `clip` 截斷，不提供捲動。
- `embedChrome=false/hide`：`CardViewerCanvas` 不建立 `CardChrome`，只排版 Widget。

#### 3.10.3 `WACustomRectangle`（Model）

- 既有行為：`xScaleFit = width / contentCustom.width`、`yScaleFit = height / contentCustom.height`（延展）。
- Card Mode 不改變上述行為；Model 內部 Widget 仍是 Free 佈局。
- Model 內的 `WidgetDrawingRectangle` 仍走 3.10.2；其 `hostScale` 需乘上 Model 的 `xScaleFit`（水平）與外層 host scale。
- Model 不支援 Card 排版（`layoutMode` 不適用）；若未來要支援，另立需求。

#### 3.10.4 有效縮放（Host Scale）

新增 helper（`cardLayout.mjs` 或 `BaseWidget`）：

```text
getEffectiveScaleX(item):
    s = 1
    p = item
    while (p):
        if (p has xScaleFit) s *= p.xScaleFit
        else if (p has scale) s *= p.scale
        p = p.parentWidget
    // 最外層 Viewer/Editor scale 亦需乘入
    return s * rootViewScale
```

- Free 根圖紙：`rootViewScale = scaleForScaling.xScale`（既有 Viewer 縮放）。
- Card 根圖紙：`rootViewScale = 1`。
- 內嵌 Card 的 breakpoint 以 `bodyWidth * getEffectiveScaleX(drawItem)` 判斷。
- 幾何以 `bodyWidth`（邏輯）計算，避免坐標系混用。

#### 3.10.5 循環與深度

- 載入前檢查 `ancestry.includes(targetId)`。
- 將目前 `drawingId` / `modelId` 加入 ancestry 後再載入子層。
- 超過 `embedMaxDepth` 或循環：建立 `CardEmbedError` placeholder（顯示原因），不建立子 Widget。
- 錯誤不影響外層其他卡片。

---

## 4. 資料結構設計

### 4.1 圖紙根層（root properties）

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
  }
}
```

這些屬性定義在 `WADrawing.qml`，並加入 `waobjectProperties.js` 的 `WidgetDrawing` 屬性清單，讓 `waobjectToJsonObject` / `waobjectFromJsonObject` 自動處理。

### 4.2 Widget 卡片屬性

在 `BaseWidget.qml` 新增（所有 Widget 共用）：

```qml
property int cardX: 0
property int cardY: 0
property int cardW: 8
property int cardH: 10
property string cardTitle: ""
property bool cardShowTitle: true
property string cardDescription: ""
```

並在 `waobjectProperties.js` 透過共用 helper 加入所有 Widget 的 `layouts` / `contents` 屬性群組；在非 Card 圖紙時以 filter 跳過序列化，避免 JSON 膨脹。

#### 4.2.1 內嵌 runtime 屬性

內嵌 Card 由 `CardEmbedHost.qml`（新）承载，內含一個 `CardViewerCanvas`；`WADrawing` 本身維持既有結構，不需要 embed 專用屬性。

`CardEmbedHost.qml` / `CardViewerCanvas.qml` 新增（runtime，不需長期保存）：

| 屬性 / 方法 | 型別 | 說明 |
|-------------|------|------|
| `embed` | bool | `true` 表示內嵌模式（非根 Viewer）。 |
| `viewportWidth` | real | 內嵌容器的邏輯寬（px）。 |
| `viewportHeight` | real | 內嵌容器的邏輯高（px）。 |
| `hostScale` | real | 祖先縮放（Free 畫布／Model／Card host）。 |
| `scrollEnabled` | bool | 高度溢出時是否垂直捲動。 |
| `chromeMode` | string | `inherit` / `show` / `hide`。 |
| `layoutContentWidth` | real | Card layout 計算出的內容寬（唯讀）。 |
| `layoutContentHeight` | real | Card layout 計算出的內容高（唯讀）。 |
| `attachDrawing(drawing)` | method | 接管已建立的 `WADrawing` 與其 children。 |
| `setViewport(w, h, hostScale)` | method | 更新 viewport 並重排；回傳 `layoutContentHeight`。 |

`WidgetDrawingRectangle.qml` / `WidgetCustomRectangle.qml` 新增：

```qml
property string embedScaleMode: "auto"   // auto / responsive / contain
property bool embedScroll: true
property string embedChrome: "inherit"   // inherit / show / hide
property string embedDeviceType: "inherit"
property int embedMaxDepth: 8
```

> 這些屬性需加入 `waobjectProperties.js` 對應的 Widget 屬性清單，並在非 Card／非內嵌情境下以預設值跳過序列化。

### 4.3 序列化與 Card Mode Filter

`waobjectToJsonObject(waobject, containTemp, useTemp)` 目前會遞迴序列化所有 Widget。設計調整：

1. 於 `EditorContent` / `ViewerContent` 呼叫時，先判斷根 `WADrawing.layoutMode`。
2. 將 `cardMode` 傳入序列化流程（新增可選參數或 module-level context）。
3. 當 `cardMode === false` 時，filter 掉 `cardX/cardY/cardW/cardH/cardTitle/cardShowTitle/cardDescription`。
4. 當 `cardMode === true` 時，正常寫出。

> 反序列化端不需要 filter：`waobjectFromJsonObject` 會把 JSON 中存在的屬性直接設給 QML 物件；若舊資料沒有 card 欄位，使用 QML 預設值。

### 4.4 Pixel Fallback

儲存 Card 圖紙時，除了 Grid 幾何，還同步寫入：

```text
x      = padding + cardX * (colW + gap)
y      = padding + cardY * (rowHeight + gap)
width  = cardW * colW + (cardW - 1) * gap
height = cardH * rowHeight + (cardH - 1) * gap
```

其中 `colW` 以設計寬（`drawing.width`）計算。這些像素值供：

- 舊版 Client（不認識 `layoutMode`）靜態顯示。
- 縮圖擷取與非 Card 路徑。
- 除錯與匯出預覽。

### 4.5 正規化（Normalize）

載入或設定變更時，`normalizeConfig` 與 `normalizeItems` 執行：

| 檢查 | 處理 |
|------|------|
| 缺少 `layoutMode` | 視為 `"free"`。 |
| columns / rowHeight / gap / padding 超界 | clamp 到合法範圍。 |
| `cardW/cardH < 1` | 設為 1（或預設 8×10）。 |
| `cardX/cardY < 0` | 設為 0。 |
| `cardX + cardW > columns` | 將 `cardX` 移到 `columns - cardW`。 |
| 兩卡重疊 | 依 y/x 排序，將後者移到下一個空位。 |
| 超過 maxRows | 將超出的卡片往上緊實或截斷並記錄警告。 |
| 未知 item（waName 不存在） | 忽略。 |

正規化結果需寫入 log（`console.warn` 或 `debuglogger`），方便定位異常 content。

### 4.6 範本、複製、匯出／匯入

| 流程 | 設計 |
|------|------|
| 建立範本 | 由 Card 圖紙建立範本時，Grid 設定（root properties）隨 `WidgetDrawing` 屬性寫入；載入範本時套用。 |
| 由範本建立 | `CreateDrawingDialog` 讀取範本 properties 的 Card 欄位；若無則用預設值。 |
| 複製圖紙 | 既有 `CopyDisplay` 複製 content，Card 欄位自然包含。 |
| 匯出／匯入 | 既有 Display 匯出／匯入格式不變；content 原樣傳遞。 |
| 裝置變體 | `DisplayMobile` 的 content 各自包含 Card 設定；無變體時回退 Default。 |

---

## 5. 排版演算法設計

### 5.1 座標換算

寬螢幕 Fluid：

```text
colW = (viewportWidth - 2*padding - (columns-1)*gap) / columns
outerX = padding + cardX * (colW + gap)
outerY = padding + cardY * (rowHeight + gap)
outerW = cardW * colW + (cardW-1) * gap
outerH = cardH * rowHeight + (cardH-1) * gap

bodyX = outerX + bodyPadding
bodyY = outerY + headerHeight
bodyW = outerW - 2*bodyPadding
bodyH = outerH - headerHeight - bodyPadding
```

Uniform：

```text
scale = viewportWidth / designWidth
outer = designRect * scale
```

單欄堆疊：

```text
ordered = sort(items, y asc, x asc)
cursorY = padding
for item in ordered:
    outerX = padding
    outerW = viewportWidth - 2*padding
    outerH = max(minHeight, item.h * rowHeight + (item.h-1)*gap)
    outerY = cursorY
    cursorY += outerH + gap
contentHeight = cursorY
```

### 5.2 碰撞判定

```text
overlap(A, B) =
    A.x < B.x + B.w &&
    A.x + A.w > B.x &&
    A.y < B.y + B.h &&
    A.y + A.h > B.y
```

以整數 grid rect 判定，避免浮點誤差。

### 5.3 佔用表

- 使用 `Map<"x,y", id>` 或二維陣列 `occupied[y][x]`。
- 大圖紙（maxRows 1000 × columns 48）以稀疏 Map 較省記憶體。
- 每次 layout 重建；100 張卡片約 100 × w×h 格，成本可接受。

### 5.4 Push-down

```text
function pushDown(items, movingId, target, cfg):
    next = clone(items)
    next[movingId] = target
    collided = detectCollisions(target, next without moving)
    sort collided by y asc, then x asc
    for c in collided:
        while detectCollisions(next[c], next without c):
            next[c].y += 1
        if next[c].y + next[c].h > cfg.maxRows:
            return { ok: false, items: original }
    return { ok: true, items: next }
```

### 5.5 垂直緊實化

```text
function compactVertical(items, cfg):
    ordered = sort(items, y asc, x asc)
    for item in ordered:
        while item.y > 0 and no collision with (item.y - 1):
            item.y -= 1
    return items
```

- 只往上移動，不改變水平順序。
- `compact === "none"` 時跳過。
- 被推擠的卡片順序保持相對穩定。

### 5.6 新增卡片

```text
function findFreeSlot(items, w, h, cfg):
    for y in 0..maxRows-h:
        for x in 0..columns-w:
            candidate = {x, y, w, h}
            if no collision(candidate, items):
                return candidate
    return { x: 0, y: maxBottom(items), w, h }  // 超出時記錄警告
```

### 5.7 縮放

- 縮放只改變 `cardW/cardH`，`cardX/cardY` 不變（除非超出欄數）。
- 放大造成碰撞 → Push-down。
- 縮小 → 可選 compact。
- 最小尺寸：`w ≥ 1`、`h ≥ 1`；UI 可依 Widget 類型建議最小值（例如圖表 4×6），但不強制阻擋。

### 5.8 響應式選擇

```text
function layout(items, viewportWidth, cfg):
    if viewportWidth >= cfg.breakpoint:
        if cfg.scaleMode == "uniform":
            return layoutUniform(items, viewportWidth, designWidth, cfg)
        return layoutFluid(items, viewportWidth, cfg)
    return layoutStacked(items, viewportWidth, cfg)
```

- `layoutFluid` 回傳 `contentWidth = viewportWidth`、`contentHeight = max bottom + padding`。
- `layoutStacked` 回傳 `contentWidth = viewportWidth`、`contentHeight` 依序累加。
- `layoutUniform` 回傳 `contentWidth = designWidth * scale`、`contentHeight = designHeight * scale`。

### 5.9 複雜度

| 操作 | 複雜度 | 說明 |
|------|--------|------|
| 單次 layout | O(N × W × H) 最壞；實務 O(N × 局部面積) | N=卡片數，W/H=卡片格數。 |
| 碰撞偵測（單卡） | O(N) | 線性掃描。 |
| Push-down | O(N²) 最壞 | 通常碰撞卡片很少。 |
| Compact | O(N²) 最壞 | 依 y 排序後區域掃描。 |
| 100 張卡片 | 目標 < 32 ms | 只更新幾何，不重建 Widget。 |

---

## 6. 編輯器設計

### 6.1 元件樹

```qml
CardEditorCanvas {
    Item { id: chromeLayer }                 // CardChrome × N
    Item { id: contentLayer }                // WADrawing（Widget 樹）
    Item { id: overlayLayer }                // CardGridOverlay + CardEditOverlay × N
}
```

### 6.2 Grid 疊層

`CardGridOverlay` 繪製：

- 24 條垂直欄線（每格一條，每 4 格加粗）。
- 每列水平線。
- 頂部欄索引與左側列索引。
- 拖曳中的目標格高亮與 `x/y/w/h` tooltip。
- 可切換顯示（View 選單／快捷鍵）。

### 6.3 互動狀態機

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Hover: mouse enter card
    Hover --> Pressed: mouse down header/handle
    Pressed --> Dragging: move > threshold
    Dragging --> Preview: target rect changed
    Preview --> Dragging: continue move
    Dragging --> Commit: mouse up (valid)
    Dragging --> Cancel: mouse up (invalid)
    Commit --> Idle
    Cancel --> Idle
```

- `Pressed` 階段鎖定目前 rect 作為 undo 起點。
- `Dragging` 階段只更新 ghost / preview，不改 Widget 資料。
- `Commit` 才寫入 `cardX..`、執行 Push-down/compact、記錄 Undo。
- `Esc` 取消；`Ctrl+Z` 取消或 Undo。

### 6.4 吸附

- 一律吸附到最近整數格，不提供像素定位。
- 拖曳時 `targetX = round((mouseX - padding) / (colW + gap))`。
- 縮放時 `targetW = max(1, round((mouseX - outerX + gap) / (colW + gap)))`。
- 若 `viewportWidth` 太小導致 `colW < minColW`，仍以整數格計算；由斷點切換處理可讀性。

### 6.5 碰撞回饋

- 綠色 ghost：合法。
- 紅色 ghost：超出欄數 / maxRows / 目標被鎖定。
- 碰撞時即時顯示被推擠卡片的預覽位置（半透明）。
- 放開後若仍非法則回滾並提示。

### 6.6 Undo/Redo 覆蓋範圍

| 操作 | 記錄內容 |
|------|----------|
| 移動 | 所有受影響卡片的舊/新 `card*` 與像素幾何。 |
| 縮放 | 同上。 |
| 新增 | `widget create` + 受影響卡片更新。 |
| 刪除 | `widget delete` + compact 後更新。 |
| 設定變更 | root `widget update` + 所有卡片重新排版。 |
| 貼上 | `widget create` + 排版。 |

### 6.7 屬性面板

Card Mode 下顯示：

| 欄位 | 型別 | 驗證 |
|------|------|------|
| Card X (col) | int | 0 ≤ x < columns |
| Card Y (row) | int | ≥ 0 |
| Card W (cols) | int | 1 ≤ w ≤ columns - x |
| Card H (rows) | int | ≥ 1 |
| Card Title | string | 可空 |
| Show Title | bool | — |
| Description | string | 可空 |

自由像素 `x/y/width/height` 在 Card Mode 下隱藏或唯讀。

### 6.8 編輯限制

- 停用自由 Z 軸、旋轉、翻轉。
- 不允許 `WidgetDrawing`、`WidgetGroup` 等容器型 Widget 作為卡片。
- 不允許卡片重疊。
- 不允許負座標或超出欄數。
- 不允許在 Card Mode 使用「任意像素」的批次對齊；對齊工具需以 Grid 為單位。

---

## 7. Viewer 設計

### 7.1 元件樹

```qml
CardViewerCanvas {
    Item { id: chromeLayer }
    Item { id: contentLayer }       // WADrawing
    ScrollBar / Flickable           // 單欄或內容超出時
}
```

### 7.2 生命週期

1. `ViewerContent._continueLoadCurrentDrawing` 建立 `currentDrawing`。
2. 若 `layoutMode === "card"`，建立 `CardViewerCanvas`。
3. Canvas 以 `view.width` 計算 layout，套用 rects。
4. 監聽 `view.width` / `height` / `Screen.orientation`，debounce 後重排。
5. 銷毀時釋放 Chrome 與 Canvas；Widget 由既有 `WidgetManager.wgc` 管理。

### 7.3 斷點與重排

- `viewportWidth >= breakpoint`：Fluid / Uniform。
- `viewportWidth < breakpoint`：Stacked。
- 跨越斷點時：
  - 不重建 Widget。
  - 只更新 `CardChrome` 與 Widget 幾何。
  - 保留綁定、動畫、輸入狀態、捲動位置（盡量）。
- debounce：100 ms；連續 resize 只執行最後一次。

### 7.4 狀態保留

- Widget 實例不重建；`currentDrawing` 保持不變。
- 卡片順序由 `sortStack` 決定，不依 QML children 順序。
- 若使用 `Flickable`，重排後依卡片 id 還原捲動位置（Could）。

### 7.5 縮放與全螢幕

- Card mode 停用「整張畫布縮放」（`zoomSettings`），避免破壞響應式。
- 可選擇全螢幕單卡：
  - 點擊卡片標題列選單 → 全螢幕。
  - 以 overlay 顯示同一 Widget 實例或 clone；建議使用同一實例並暫時改變幾何，避免重建。
  - 關閉後還原 rect 與捲動位置。
- 瀏覽器／系統縮放仍由平台處理。

### 7.6 裝置變體

- `phone` / `tablet` 的 content 由 `WADisplayManager` 取得。
- 若裝置變體不存在，回退 Default；若 Default 也沒有，顯示空圖紙。
- Card Canvas 不區分裝置，只依 `viewportWidth` 排版。

### 7.7 內嵌 Card 圖紙的檢視

內嵌 Card 圖紙可能出現在：

1. **Free 圖紙**（`WidgetDrawingRectangle`）。
2. **Card 圖紙**（卡片內容）。
3. **Model**（Model 內的 `WidgetDrawingRectangle`）。

#### 7.7.1 viewport 與縮放

| 情境 | 內嵌圖紙 `scale` | 排版 viewport | 斷點基準 |
|------|------------------|----------------|----------|
| Free 內嵌 Free | `min(sw, sh)` contain | 不重排 | 不適用 |
| Free 內嵌 Card | `1`（不額外縮放；外層 Free 仍縮放） | `bodyWidth`（邏輯） | `bodyWidth × hostScale` |
| Card 內嵌 Free | `min(sw, sh)` contain | 不重排 | 不適用 |
| Card 內嵌 Card | `1` | `bodyWidth` | `bodyWidth`（hostScale=1） |
| Model 內嵌 Card | `1` | `bodyWidth` | `bodyWidth × model.xScaleFit × outerHostScale` |

#### 7.7.2 高度溢出

- `embedScroll = true`：`CardEmbedHost` 內含 `Flickable` / `ScrollView`，`contentHeight = CardViewerCanvas.layoutContentHeight`，view height = `bodyHeight`。
- `embedScroll = false`：`clip: true`，超出部分裁切。
- 外層卡片高度不因內嵌內容而改變（Grid 幾何固定）。
- 內嵌 Card 的 `CardChrome` 由 `CardViewerCanvas` 自己的 `chromeLayer` 建立，不混入外層圖層。

#### 7.7.3 內嵌 Chrome

- `embedChrome = inherit`：跟隨內嵌圖紙自己的設定（預設顯示 Card Chrome）。
- `embedChrome = hide`：隱藏內嵌 Card 的 Chrome，只顯示內容（適合外層已有卡片外框）。
- `embedChrome = show`：強制顯示。

#### 7.7.4 載入與失敗

- 內嵌圖紙由 `WADisplayManager.getNewestDisplay(drawingId, deviceType, ...)` 載入。
- 失敗／無權限／循環／超深：顯示 `CardEmbedError` placeholder；外層其他卡片不受影響。
- 內嵌圖紙的 Widget 綁定使用其自己的 `drawingWaid` / page context（沿用既有機制）。

### 7.8 Model 卡片的檢視

- `WidgetCustomRectangle` 以 `modelId` 載入 `DataModel`。
- Model 內部維持 Free 佈局；`WACustom` 以 `xScaleFit/yScaleFit` 延展到卡片 body。
- 外層 Card 的 Grid 不套用到 Model 內部 Widget；Model 內部的重疊由其自身設計決定。
- Model 內的 `WidgetDrawingRectangle` 走 §7.7；其 host scale 需乘上 Model 的 `xScaleFit`。
- Model 載入失敗／無權限：顯示 placeholder，不影響外層。

---

## 8. Card Chrome 設計

### 8.1 視覺規格

| 項目 | 預設 | 說明 |
|------|------|------|
| 圓角 | 8 px（主題可覆寫） | `Rectangle.radius`。 |
| 邊框 | 1 px，主題 `border` 色 | 可關閉。 |
| 背景 | 主題 `surface` 色 | 可被卡片覆寫。 |
| 陰影 | 主題 `shadow`，可關閉 | 使用 `MultiEffect` / `CustomRectangularShadow`。 |
| 標題列高度 | 40–48 px | 依主題與字級。 |
| 標題字級 | `subtitle2` | 與 EdgeView 既有字型一致。 |
| 描述字級 | `caption` | 可選。 |
| 內容內距 | 8–12 px | body 四周。 |
| 選單 | 三點按鈕 | View 模式顯示；Edit 模式顯示拖曳提示。 |

### 8.2 主題對應

- 使用 `WATheme` 的 `viewStyle` / `systemThemeName`。
- 卡片背景、邊框、文字、陰影皆取主題變數，不硬編碼顏色。
- 支援深／淺主題與自訂主題。
- 卡片層級可覆寫：圖紙預設 → 單卡覆寫。

### 8.3 標題與描述

- `cardTitle` 空值時使用 Widget 的 `waName` 或 `Define` 的顯示名稱。
- `cardShowTitle = false` 時不顯示標題列；此時卡片高度全部給內容，並在編輯器提供「拖曳整個卡片」的操作。
- `cardDescription` 可為空；顯示於標題下方，最多一行，超出省略。
- i18n：`cardTitle` 可為純文字；若需多語，使用既有變數或 JS 設定（列為 Could）。

### 8.4 Edit 模式 vs View 模式

| 模式 | 標題列 | 選單 | 拖曳 | 縮放 |
|------|--------|------|------|------|
| Edit | 顯示名稱與座標 | 無（或顯示鎖定） | 標題列拖曳 | 八向 handles |
| View | 顯示標題／描述 | 全螢幕 / 檢視資訊（Could） | 無 | 無 |

---

## 9. 資料流與時序

### 9.1 建立與儲存

```mermaid
sequenceDiagram
    actor U as User
    participant CD as CreateDrawingDialog
    participant EC as EditorContent
    participant CE as CardEditorCanvas
    participant CLC as CardLayoutController
    participant JSON as waobjectJson
    participant META as Metadata API

    U->>CD: 選 Card Mode，設定 Grid
    CD->>EC: 建立圖紙（layoutMode=card）
    EC->>CE: 建立 CardEditorCanvas
    CE->>CLC: load(config, items=[])
    U->>CE: 拖入 Widget
    CE->>CLC: addItem(widget, defaultW, defaultH)
    CLC-->>CE: 新 items + rects
    U->>EC: 儲存
    EC->>CLC: 取得最終 items（含 pixel fallback）
    EC->>JSON: waobjectToJsonObject(currentDrawing, cardMode=true)
    JSON-->>EC: content JSON
    EC->>META: POST /api/createdisplay
    META-->>EC: version
```

### 9.2 載入與檢視

```mermaid
sequenceDiagram
    actor U as User
    participant VC as ViewerContent
    participant META as Metadata API
    participant JSON as waobjectJson
    participant CV as CardViewerCanvas
    participant ENG as CardLayoutEngine

    U->>VC: 開啟 Card 圖紙
    VC->>META: getdisplaydetail
    META-->>VC: content(JSON)
    VC->>JSON: waobjectFromJsonObject(...)
    JSON-->>VC: currentDrawing + card items
    VC->>CV: 建立 CardViewerCanvas(viewportWidth)
    CV->>ENG: layout(items, viewportWidth, config)
    ENG-->>CV: rects
    CV->>CV: 套用 rects 到 Widget 與 CardChrome
```

### 9.3 視窗尺寸變化

```mermaid
sequenceDiagram
    participant W as Window
    participant CV as CardViewerCanvas
    participant ENG as CardLayoutEngine
    participant CH as CardChrome

    W->>CV: widthChanged
    CV->>CV: debounce(100ms)
    CV->>ENG: layout(items, newWidth, config)
    ENG-->>CV: new rects
    CV->>CH: 更新 outer rect
    CV->>CV: 更新 Widget body rect
    Note over CV: Widget 實例不重建，狀態保留
```

### 9.4 移動與碰撞

```mermaid
sequenceDiagram
    actor U as User
    participant OV as CardEditOverlay
    participant CLC as CardLayoutController
    participant ENG as CardLayoutEngine
    participant REC as WidgetManager.records

    U->>OV: 拖曳卡片 A
    OV->>CLC: previewMove(A, target)
    CLC->>ENG: pushDown(items, A, target)
    ENG-->>CLC: preview items
    CLC-->>OV: ghost rects（含被推擠卡片）
    U->>OV: 放開
    OV->>CLC: commitPreview()
    CLC->>REC: addRecord(undo, redo)
    CLC->>CLC: 套用最終 rects
```

---

## 10. 介面設計

### 10.1 `CardLayoutEngine` API

| 名稱 | 輸入 | 輸出 | 備註 |
|------|------|------|------|
| `normalizeConfig` | raw | config | 套預設與 clamp |
| `normalizeItems` | items, cfg | items | 修正重疊/超界 |
| `findFreeSlot` | items, w, h, cfg | slot | 新卡片放置 |
| `detectCollisions` | rect, items | items[] | 碰撞清單 |
| `pushDown` | items, id, target, cfg | result | `{ok, items}` |
| `compactVertical` | items, cfg | items | 向上緊實 |
| `layoutFluid` | items, Wc, cfg | result | `{rects, contentWidth, contentHeight}` |
| `layoutUniform` | items, Wc, designW, cfg | result | 等比 |
| `layoutStacked` | items, Wc, cfg | result | 單欄 |
| `sortStack` | items | items | y, x 排序 |
| `toPixelRect` | item, cfg, metrics | rect | 單卡 |
| `resolveEmbedMode` | targetLayoutMode, embedScaleMode | `"contain"` / `"responsive"` | `auto` 決策 |
| `effectiveViewportWidth` | bodyWidth, hostScale | number | 內嵌 Card 斷點基準 |
| `layoutEmbedded` | items, bodyWidth, hostScale, cfg | result | 內嵌 Card layout |
| `validate` | config/items | `{ok, errors}` | 載入/存檔前檢查 |

### 10.2 `CardLayoutController` API

| 名稱 | 說明 |
|------|------|
| `load(config, items)` | 載入並 normalize。 |
| `config` | 目前設定（readonly）。 |
| `items` | 目前卡片清單（readonly）。 |
| `applyConfig(newCfg, record)` | 套用設定，重新排版。 |
| `addItem(widget, w, h)` | 新增卡片。 |
| `moveItem(id, x, y)` | 移動卡片。 |
| `resizeItem(id, w, h)` | 縮放卡片。 |
| `removeItem(id)` | 刪除卡片。 |
| `previewMove(id, x, y)` | 預覽移動（不改資料）。 |
| `previewResize(id, w, h)` | 預覽縮放。 |
| `commitPreview()` | 提交預覽並記錄 Undo。 |
| `cancelPreview()` | 取消預覽。 |
| `relayout(viewportWidth)` | 重新計算像素幾何。 |
| `toJson()` | 輸出 items（供序列化）。 |

### 10.3 既有 Metadata API

| API | 用途 | 變更 |
|-----|------|------|
| `/api/createdisplay` | 建立/更新圖紙 content | 無 |
| `/api/getdisplaydetail/{id}` | 取得 content + 手機/平板版本 | 無 |
| `/api/getdisplaydetail/{id}/{type}` | 取得裝置變體 | 無 |
| `/api/getdisplayversionlist/{projId}` | 版本比對 | 無 |
| `/api/disdmlist` | 批次 display metadata | 無 |

### 10.4 i18n Keys（新增）

| Key | 說明 |
|-----|------|
| `CardMode` | 圖紙類型名稱 |
| `CardModeDescription` | 類型說明 |
| `GridColumns` / `GridRowHeight` / `GridGap` / `GridPadding` | Grid 設定 |
| `CardBreakpoint` | 斷點設定 |
| `CardScaleMode` / `Fluid` / `Uniform` | 縮放策略 |
| `CardX` / `CardY` / `CardW` / `CardH` | 幾何欄位 |
| `CardTitle` / `CardShowTitle` / `CardDescription` | 卡片外觀 |
| `CardCollisionRejected` | 無法放置提示 |
| `CardOverflowRejected` | 超出範圍提示 |
| `CardInvalidContent` | 異常 content 已修正提示 |

---

## 11. 錯誤處理與邊界

### 11.1 錯誤碼與處理

| 代碼 | 情境 | 處理 |
|------|------|------|
| `E_CARD_INVALID_CONFIG` | 設定缺漏或非法 | 套預設、clamp、log warning。 |
| `E_CARD_INVALID_ITEM` | 單卡幾何非法 | 修正 x/y/w/h、log warning。 |
| `E_CARD_COLLISION` | 載入時重疊 | 重新放置、log warning。 |
| `E_CARD_OVERFLOW` | 超出 columns / maxRows | 移到最近合法位置；無法則截斷。 |
| `E_CARD_ITEM_LIMIT` | 卡片數超過上限（預設 500） | 拒絕新增/載入，提示使用者。 |
| `E_CARD_CONTAINER_NOT_ALLOWED` | 拖入不允許的容器 Widget（`WidgetDrawing` / `WidgetCustom` 根容器） | 拒絕並提示。 |
| `E_CARD_COMMIT_FAILED` | Undo/redo 或套用失敗 | 回滾、顯示錯誤、保留原 content。 |
| `E_CARD_EMBED_CYCLE` | 內嵌圖紙／Model 循環引用 | 顯示 placeholder、log warning、中止子載入。 |
| `E_CARD_EMBED_DEPTH` | 巢狀深度超過 `embedMaxDepth` | 顯示 placeholder、log warning。 |
| `E_CARD_EMBED_NOT_FOUND` | 內嵌目標不存在／無權限／載入失敗 | 顯示 placeholder，外層其他卡片照常。 |
| `E_CARD_EMBED_VIEWPORT` | 內嵌 viewport 無效（寬高 ≤ 0） | 使用最小 1px，稍後重試或顯示 placeholder。 |

### 11.2 異常 JSON 修復策略

1. 解析失敗 → 顯示錯誤，保留上一版 content；不覆寫。
2. 解析成功但 Card 欄位非法 → normalize；若可修復則載入並提示。
3. 卡片 waName 不存在 → 忽略該 item；不影響其他卡片。
4. 卡片數超過上限 → 只載入前 N 張，記錄警告。
5. 修復後若幾何大幅改變 → 記錄 diff 供除錯。

### 11.3 邊界值

| 欄位 | 最小值 | 最大值 | 備註 |
|------|--------|--------|------|
| columns | 1 | 48 | 建議 12/24 |
| rowHeight | 10 | 200 | px |
| gap | 0 | 64 | px |
| padding | 0 | 128 | px |
| cardW / cardH | 1 | columns / maxRows | 整數 |
| cardX / cardY | 0 | columns-1 / maxRows-1 | 整數 |
| maxRows | 1 | 10000 | 預設 1000 |
| breakpoint | 320 | 4096 | px |
| item count | 0 | 500 | 效能保護 |

### 11.4 Logging

- `console.warn("[CardLayout] ...")` 於 normalize 修正時。
- `debuglogger` 記錄載入/儲存失敗、item 丟棄、設定變更。
- 不在 log 中輸出完整 content（避免過大/敏感）。

---

## 12. 相容性設計

### 12.1 舊圖紙 → 新 Client

- 無 `layoutMode` → `"free"`，走既有路徑。
- 無 card 欄位 → QML 預設值，不影響 Free Canvas。

### 12.2 新 Card 圖紙 → 舊 Client

- 舊 Client 忽略未知 `layoutMode` 與 card 欄位。
- 使用儲存的像素 `x/y/width/height` 靜態顯示。
- 幾何仍為合法像素值，不會崩潰。
- 若舊 Client 重新存檔，未知欄位可能被移除；文件建議升級或備份 content。

### 12.3 範本

- 範本 content 只包含 `WidgetDrawing` properties（既有行為）。
- Card 設定需在建立範本時一併寫入；若範本不含 Card 欄位，套用後為 Free Canvas 或使用預設 Grid。
- `CreateDrawingDialog` 需處理舊範本（無 card 欄位）。

### 12.4 匯出／匯入

- 使用既有 `DisplayExport` / `DisplaySystemFile`；content 原樣傳遞。
- 不新增必要欄位，舊版仍可匯入（顯示為 Free Canvas）。

### 12.5 裝置變體

- `DisplayMobile` content 各自獨立。
- 舊版若無 phone/tablet，回退 Default；Card Canvas 不改變此邏輯。

### 12.6 內嵌圖紙與 Model

- 內嵌圖紙維持既有 `drawingId` / 版本 / 快取機制；外層 content 不內嵌其內容。
- 內嵌 Free 圖紙在 Card 內仍使用既有 contain 縮放，行為與 Free 內嵌 Free 相同。
- 內嵌 Card 圖紙在 Free/Card 內使用 responsive；舊版 Client 不支援此行為，會以 contain 或像素座標顯示，需在文件中標示。
- Model 維持既有 Free 佈局與縮放；不因外層 Card 改變。
- 循環與深度保護為新增行為，不影響既有合法巢狀。

---

## 13. 效能設計

### 13.1 目標

| 指標 | 目標 |
|------|------|
| 拖曳／縮放 | ≥ 30 FPS（100 張卡片，一般 PC） |
| 視窗重排 | < 100 ms |
| 載入 Card 圖紙 | 與同數量 Free Canvas 差異 < 15% |
| 記憶體 | 額外 < 10 MB（100 張卡片） |

### 13.2 策略

- **只改幾何**：拖曳/重排不重建 Widget，只更新 `x/y/width/height` 與 Chrome。
- **純函式**：`cardLayout.mjs` 不碰 QML，避免 binding 連鎖。
- **debounce**：resize 100 ms；拖曳 preview 以 16 ms 節流。
- **稀疏佔用表**：以 Map 取代大二維陣列。
- **局部更新**：只更新受影響卡片（移動、被推擠、compact 過的）。
- **避免 JavaScript 字串拼接**：序列化時一次產生 JSON。
- **大量卡片**：超過 200 張時，可只建立可視區域的 CardChrome（虛擬化，Could）。

### 13.3 反模式

- 不要在 `onXChanged` / `onWidthChanged` 中同步重排所有卡片。
- 不要在拖曳每一帧呼叫 `waobjectToJsonObject`。
- 不要在 layout 內建立/銷毀 QML 物件。
- 不要用 `Qt.binding` 將每個 Widget 的 x/y/w/h 綁到 layout 函式（會造成連鎖求值）。

---

## 14. 安全與權限

| 面向 | 設計 |
|------|------|
| 權限 | 沿用 Display / UserAcc；不新增角色。 |
| 輸入驗證 | Card config 與 items 由 Client normalize；伺服器不解析。 |
| 文字 | 卡片標題/描述以純文字顯示；不解析 HTML。 |
| 資源 | item 上限、maxRows、content 大小上限，避免 DoS。 |
| 傳輸 | 經既有 xnginx HTTPS；不新增端點。 |
| 稽核 | 沿用 ActionLog / AuditLog；Card 圖紙建立/儲存/刪除照常記錄。 |

---

## 15. 可觀測性

- 在 `CardLayoutController` 與 `CardCanvas` 加 debug tag（例如 `[CardLayout]`）。
- 記錄：
  - 載入時 normalize 修正的項目數。
  - 被丟棄的無效 item。
  - 設定變更（columns/rowHeight/breakpoint）。
  - 排版耗時（開發模式）。
- 不在正式環境輸出完整 item 清單。

---

## 16. 測試設計

### 16.1 單元測試（`cardLayout.mjs`）

| 類別 | 案例 |
|------|------|
| config | 缺漏、超界、非法型別、預設值。 |
| normalizeItems | 負座標、超欄、重疊、超 maxRows、未知 id。 |
| collision | 邊界相接（不重疊）、部分重疊、完全包含。 |
| pushDown | 單一碰撞、多卡碰撞、推到底部、不可行回滾。 |
| compact | 空洞上移、順序保持、none 模式。 |
| findFreeSlot | 左上優先、跳過障礙、無空位。 |
| layoutFluid | 24 欄、不同 Wc、contentHeight。 |
| layoutStacked | 排序、minHeight、contentHeight。 |
| layoutUniform | scale 正確、內容尺寸。 |
| embedMode | auto / responsive / contain 的 resolve 結果。 |
| effectiveViewportWidth | Free scale、Model xScaleFit、Card hostScale 組合。 |

### 16.2 整合測試

- 建立 Card 圖紙 → 加入 3 個 Widget → 儲存 → 重開 → 幾何一致。
- 修改 Grid 設定 → 重新排版 → 儲存/重開。
- 匯出 → 匯入 → Card 排版一致。
- 裝置變體切換。
- 舊圖紙開啟（Free Canvas）不受影響。
- 舊版 Client 開啟 Card 圖紙（fallback）。
- Free 圖紙內嵌 Card 圖紙：容器寬跨 768 時重排（非整張縮小）。
- Card 圖紙內嵌 Free 圖紙：維持 contain。
- Card 圖紙內嵌 Card 圖紙：responsive、內部捲動、不重疊。
- Model 卡片：內部 Free 佈局與 `xScaleFit/yScaleFit` 不變；內含 Card 圖紙可重排。
- 循環 A→B→A：顯示 `E_CARD_EMBED_CYCLE`，外層正常。
- 深度超過 8：顯示 `E_CARD_EMBED_DEPTH`。
- 內嵌目標刪除／無權限：顯示 placeholder，外層正常。

### 16.3 UI / 視覺測試

- Grid 疊層顯示/隱藏。
- 拖曳吸附、縮放吸附、非法目標紅色提示。
- 屬性面板 Card 幾何欄位。
- Card Chrome 在深/淺主題下的外觀。
- Undo/Redo 連續操作。

### 16.4 響應式矩陣

| Wc | 預期 |
|----|------|
| 320 | 單欄、可捲動、卡片不重疊 |
| 375 | 單欄 |
| 600 | 單欄 |
| 768 | Fluid Grid（邊界） |
| 1024 | Fluid Grid |
| 1440 | Fluid Grid |
| 1920 | Fluid Grid |
| 2560 | Fluid Grid |

並測試視窗連續縮放、旋轉、全螢幕切換。

### 16.5 效能測試

- 100 張卡片：拖曳、resize、斷點來回切換、載入/儲存。
- 500 張卡片：載入上限與錯誤提示。
- 兩層巢狀（外層 Card + 內嵌 Card，共 100 張卡片）：外層 resize 時內層只重排一次。
- 記錄 FPS、排版耗時、記憶體。

### 16.6 相容性回歸

- Free Canvas 既有測試全數通過。
- Display 匯出/匯入格式不變。
- 縮圖、版本、快取、權限流程不變。

---

## 17. 部署與建置

### 17.1 新檔案註冊

在 `qml.qrc`（與各平台 qrc，如 `assets_web.qrc`）加入：

```xml
<file>ui/component/card/CardCanvas.qml</file>
<file>ui/component/card/CardViewerCanvas.qml</file>
<file>ui/component/card/CardEditorCanvas.qml</file>
<file>ui/component/card/CardEmbedHost.qml</file>
<file>ui/component/card/CardChrome.qml</file>
<file>ui/component/card/CardEditOverlay.qml</file>
<file>ui/component/card/CardGridOverlay.qml</file>
<file>ui/global/cardLayout.mjs</file>
<file>ui/global/cardLayoutController.qml</file>
```

> 若使用 CMake 的 QML module 掃描，確認新增目錄被納入；否則以 qrc 為準。

### 17.2 圖示與 i18n

- 新增 Card 圖紙 / Card 模式圖示至 `Assets/icons`。
- 新增 i18n key 至 `i18n` 對應 `.ts` / `.qm` 流程。

### 17.3 發布策略

- **Feature flag（建議）**：`cardModeEnabled`（設定或編譯期）控制是否顯示 Card 類型。
- 第一階段先開啟 Designer 與 Preview，確認無誤後再開 Viewer。
- 保留 Free Canvas 為預設，降低使用者風險。

### 17.4 回溯

- Card 圖紙為 content 層級功能，回溯只需關閉入口；既有 Card content 仍可被 Free Canvas 以像素座標顯示。
- 後端無需回溯。

---

## 18. 與現有架構整合點

| 檔案 / 模組 | 整合方式 | 風險 |
|-------------|----------|------|
| `Common/Define.qml` | 新增 enum、預設常數、i18n | 低 |
| `WADrawing.qml` | 新增 card config properties | 低（僅 root） |
| `BaseWidget.qml` | 新增 card 幾何/標題 properties；Card mode 停用自由拖曳 | 中（核心檔案，需回歸） |
| `waobjectProperties.js` | 加入 Card 屬性與 filter | 中（序列化） |
| `waobjectJson.js` | cardMode filter、pixel fallback | 中（所有圖紙序列化） |
| `EditorContent.qml` | 分支 CardEditorCanvas、儲存幾何 | 中（載入/儲存主流程） |
| `ViewerContent.qml` | 分支 CardViewerCanvas、停用舊縮放 | 中（檢視主流程） |
| `EditorFunction.qml` | 儲存、複製、Undo/Redo、預覽 | 中 |
| `ViewerFunction.qml` | 全螢幕、縮放、選單 | 低 |
| `Properties.qml` | Card 幾何欄位 | 低 |
| `CreateDrawingDialog.qml` | 圖紙類型與 Grid 設定 | 低 |
| `WADrawingRectangle.qml` | 內嵌圖紙：contain / responsive 分支、viewport、scroll、deviceType、循環偵測 | 高（巢狀載入核心） |
| `WACustomRectangle.qml` | Model 卡片：維持 Free 佈局與延展；傳遞 host scale 給內含 Card | 中 |
| 新 `CardEmbedHost.qml` | 內嵌 Card host：Flickable / clip、viewport、chrome 控制 | 中 |
| `WADisplayManager.qml` | 不變（沿用快取） | 低 |
| `wax_metadata-service` | 不變 | 低 |

### 18.1 關鍵整合注意事項

1. **序列化順序**：`waobjectToJsonObject` 會遞迴 children；Card mode filter 必須傳遞到所有層級，避免子 Widget 遺漏 card 欄位。
2. **反序列化**：`waobjectFromJsonObject` 直接將 JSON properties 設給 QML；card 屬性必須存在於 `BaseWidget`，否則會被忽略。
3. **選取與座標**：Card 幾何套用後，`EditorSelectManager` 的 select box 需以 Widget 實際 rect 更新；不可假設 `contentTopItem` 的座標。
4. **圖層**：`CardChrome` 不可放入 `WADrawing.children`，否則會被序列化；必須是 `WADrawing` 的 sibling layer。
5. **縮放**：Viewer 的舊 `scaleForScaling` 不可套用在 Card mode；需走專用 Canvas。
6. **Undo**：所有多卡變更必須包成一筆 record，否則 Undo 會只還原部分卡片。
7. **裝置變體**：Card config 存在各 content；切換裝置時需重新載入對應 config 與 items。
8. **內嵌縮放分流**：`WADrawingRectangle.setDrawScale()` 必須先讀取目標 `layoutMode`；Card 目標不可套用 contain，否則會違反 FR-CARD-052。
9. **有效視寬**：內嵌 Card 的斷點需用「邏輯寬 × 祖先縮放」；不可只用 container 邏輯寬，否則 Free 畫布縮小後內嵌 Card 不會切換單欄。
10. **Host scale 鏈**：Model / Free / Card 的縮放需累乘（`scale`、`xScaleFit`）；建立 `getEffectiveScaleX()` 並加單元測試。
11. **內層重排節流**：外層 resize 時，內嵌 Card 只在有效視寬跨越斷點或 viewport 尺寸變化時重排；避免每帧重排。
12. **Chrome 圖層**：內嵌 Card 的 Chrome 必須在內嵌 `WADrawing` 自己的圖層；不可混入外層 `chromeLayer`，避免坐標與序列化問題。

---

## 19. 風險與緩解

| 風險 | 影響 | 緩解 |
|------|------|------|
| 修改 `waobjectJson` 影響 Free Canvas | 全圖紙序列化異常 | Card mode filter 僅在 cardMode=true 生效；完整回歸測試。 |
| 修改 `BaseWidget` 造成既有 Widget 行為改變 | 大範圍回歸 | 新屬性預設值不影響既有；Card mode 才啟用幾何限制。 |
| Widget 內容超出卡片邊界 | 視覺破版 | 設定 body rect、必要時使用 clip/mask；動畫溢出列為已知限制。 |
| 舊版 Client 未知欄位 | Card 設定遺失 | pixel fallback；文件建議升級；必要時備份 content。 |
| 100+ 卡片效能 | 拖曳卡頓 | 幾何局部更新、debounce、虛擬化（Could）。 |
| 巢狀容器（內嵌圖紙／Model）行為不一致 | 內外縮放規則衝突、內容重疊 | §3.10 / §7.7 的縮放矩陣；Free→contain、Card→responsive、Model→Free |
| 內嵌 Card 高度溢出 | 內容被裁切或撐破卡片 | `embedScroll` 內部捲動；必要時 clip |
| 循環引用／過深巢狀 | 無限載入或崩潰 | ancestry + `embedMaxDepth` + placeholder |
| 內嵌 Card 每帧重排 | 效能下降 | 只在大幅尺寸變化或跨斷點時重排；debounce |
| 斷點與舊縮放衝突 | 行為不一致 | Card mode 專用 Canvas；內嵌 Card 用有效視寬 |
| Uniform 字體過小 | 可讀性 | 預設 Fluid；Uniform 為選項。 |

---

## 20. 待確認事項（設計層）

1. Card 設定最終於 root `properties`（本文件）或 top-level `cardConfig`？若改為 top-level，需調整序列化與 SRS。
2. `CardChrome` 是否要對內容做圓角裁切（clip / mask）？會增加 GPU 成本。
3. `WidgetGroup` 是否允許作為單一不透明卡片？（`WidgetDrawing` / `WidgetCustom` 根容器確定禁止；`WidgetDrawingRectangle` / `WidgetCustomRectangle` 確定允許。）
4. 是否要在第一階段提供 Dashboard 工具列（時間範圍、更新、變數）？
5. 是否需要全螢幕單卡？若需要，使用同一 Widget 實例或 clone？
6. 卡片數上限（500）是否符合實際專案？
7. 是否需要在舊版 Client 偵測 Card content 並提示升級？
8. 是否要提供「由 Free Canvas 轉 Card Mode」的精靈？本階段列 Could。
9. 內嵌 Card 預設 `embedScaleMode=auto` 是否足夠？是否需要 UI 強制 contain？
10. 內嵌 Card 預設顯示自身 Chrome，或由外層卡片統一外觀（`embedChrome`）？
11. Model 本身是否也需要 Card 排版（本階段列範圍外）？

---

## 21. 可回溯性（SRS → SDS → 實作）

| SRS 需求 | SDS 章節 | 主要實作 |
|----------|----------|----------|
| FR-CARD-001~009（類型/資料） | §3.1、§4、§8、§12 | `Define.qml`、`WADrawing.qml`、`CreateDrawingDialog.qml`、`waobjectJson.js` |
| FR-CARD-010~019（Grid/碰撞） | §5 | `cardLayout.mjs`、`cardLayoutController.qml` |
| FR-CARD-020~029（Editor） | §6 | `CardEditorCanvas.qml`、`CardEditOverlay.qml`、`CardGridOverlay.qml`、`Properties.qml` |
| FR-CARD-030~039（Viewer） | §7 | `CardViewerCanvas.qml`、`ViewerContent.qml` |
| FR-CARD-040~049（整合） | §3.9、§9、§12、§14 | `waobjectJson.js`、`WADisplayManager.qml`、`WATheme` |
| FR-CARD-050~061（內嵌/Model） | §3.10、§4.2.1、§7.7、§7.8 | `WADrawingRectangle.qml`、`WACustomRectangle.qml`、`CardEmbedHost.qml`、`CardViewerCanvas.qml`、`cardLayout.mjs` |
| NFR-CARD-001~013 | §11、§13、§16 | 全體 |

---

## 22. 名詞對照

| 名詞 | 英文 | 說明 |
|------|------|------|
| 圖紙 | Display / Drawing | EdgeView 的畫面單位。 |
| 卡片 | Card | Widget 加上 Card Chrome 的呈現單元。 |
| 網格 | Grid | 由欄數與列高組成的排版系統。 |
| 格單位 | Grid Unit | 卡片座標與尺寸的整數單位。 |
| 斷點 | Breakpoint | 切換 Fluid 與 Stacked 的寬度門檻。 |
| 流體網格 | Fluid Grid | 欄寬隨容器寬度變化、列高固定的排版。 |
| 單欄堆疊 | Stacked | 所有卡片由上到下單欄排列。 |
| 碰撞 | Collision | 兩張卡片 Grid 區域重疊。 |
| 緊實化 | Compaction | 將卡片向上移動到不碰撞的最小位置。 |
| Push-down | Push-down | 碰撞時將其他卡片向下推。 |
| 內嵌圖紙 | Embedded Drawing | 以 `WidgetDrawingRectangle` 引用另一張 Display。 |
| 內嵌 Card | Embedded Card | 被引用的目標圖紙為 `layoutMode=card`，使用響應式排版而非 contain。 |
| Model 卡片 | Model Card | 以 `WidgetCustomRectangle` 引用 DataModel，內部維持 Free 佈局。 |
| 有效視寬 | Effective Viewport Width | 內嵌容器邏輯寬乘上祖先縮放，用於內嵌 Card 的斷點判斷。 |
| 像素回退 | Pixel Fallback | 以 Grid 推算的像素座標供舊版使用。 |

---

> 本 SDS 與 `CardMode_SRS.md`、`CardMode_Design.docx` 為同一規劃版本。若設計與 SRS 衝突，以 SRS 的需求編號與驗收條件為準；本文件提供實作細節。
