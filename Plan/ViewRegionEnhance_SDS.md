# SDS-19 EdgeView Header / Footer / Left / Right 區域增強設計

> 文件狀態：設計中（Design）
> 對應需求：[EdgeViewHeaderFooterEnhance_SRS.md](EdgeViewHeaderFooterEnhance_SRS.md)（FR-HFE-001~062、NFR-HFE-001~012）
> 影響專案：`wax_hmi-designer-client`（`wa-hmi-designer`）
> 相關文件：SDS-03（Client 設計）、SDS-06 §5–§7（Data Model / JSON）、SDS-07（Interface）、SDS-09（Key Flows）
> 需求描述：[EdgeViewHeaderFooterEnhance_需求描述.docx](EdgeViewHeaderFooterEnhance_需求描述.docx)
> 關聯規劃：`CardMode_SDS.md`（**僅共用檔案修改點，見 §9**）

---

## 1. 設計目的與範圍

本文件將 SRS-19 的 Header / Footer / Left / Right 區域增強需求落實為可實作的軟體設計，涵蓋：

1. 四個保留目錄（`$header` / `$footer` / `$left` / `$right`）的資料辨識、建立、限制與保護。
2. 主圖紙（根 `WidgetDrawing`）新增區域屬性與尺寸屬性，以及其序列化 / 反序列化 / 複製 / 匯出匯入。
3. 屬性面板的下拉選取、無選項時的 **Add** 按鈕、區域圖紙的建立與選取流程。
4. View / Preview 模式下 header / footer / left / right 的版面組合（shell）與響應式尺寸。
5. `SendCmd` 巨集：區域列舉、目標解析、命令編譯、於目標 `WADrawing.asyncRunScript` 執行。
6. 與既有 `main.qml`、`BaseEditor`、`ViewerContent`、`WADrawing`、`BaseWidget`、`WAJavaScriptManager`、`PathManager`、`FileManagementDialog` 的整合點。
7. 錯誤處理、效能、測試、建置與 i18n。

### 1.1 範圍內

- Client 端 QML/JS 的新增與修改。
- `Display.content` JSON 的新欄位（區域 id + 尺寸）與相容策略。
- 既有圖紙版本、裝置變體、縮圖、匯出 / 匯入、快取、權限、主題的沿用。

### 1.2 範圍外

- 新增後端資料表、API、權限模型。
- 編輯（Edit）模式下的區域就地預覽。
- 多層巢狀區域（區域圖紙再定義區域）。
- 以區域外框取代既有 `ViewerMenuBar`。
- Card Mode 的排版設計（另見 `CardMode_SDS.md`）。

---

## 2. 設計總覽

```mermaid
flowchart TB
    subgraph Root["main.qml（單一 ApplicationWindow）"]
        MB["menuBar（既有 ViewerMenuBar）"]
        HD["header 槽 → ViewRegionLoader(Header)"]
        CT["content 區 → 中央 shell"]
        FT["footer 槽 → ViewRegionLoader(Footer)"]
    end

    subgraph Shell["ViewerRegionShell（content 內）"]
        LR["ViewRegionLoader(Left)"]
        CENTER["ViewerContent（主圖紙 content）"]
        RR["ViewRegionLoader(Right)"]
    end

    subgraph Manager["ViewRegionManager（singleton）"]
        STATE["region 設定 / 載入狀態 / WADrawing 參照"]
    end

    subgraph Data["資料與後端"]
        DIRS["$header / $footer / $left / $right（PathManager）"]
        DISP["Display.content + DisplayAPI / WADisplayManager"]
    end

    subgraph Macro["巨集"]
        SCMD["SENDCMD（widget.js）"]
        JSM["WAJavaScriptManager（編譯 / prelude）"]
        BW["WADrawing / BaseWidget.asyncRunScript"]
    end

    MB --> HD
    HD --> CT
    CT --> Shell
    FT --> FT
    Shell --> LR
    Shell --> CENTER
    Shell --> RR
    LR --> Manager
    RR --> Manager
    HD --> Manager
    FT --> Manager
    Manager --> DIRS
    Manager --> DISP
    SCMD --> Manager
    SCMD --> JSM
    JSM --> BW
    Manager --> BW
```

### 2.1 關鍵設計決策

| 決策 | 設計 | 理由 |
|------|------|------|
| 區域目錄表示 | 沿用 `Define.FileType.Folder`，名稱保留 `$header`/`$footer`/`$left`/`$right` | 不新增 FileType / 不改後端；沿用既有 path API |
| 目錄辨識 | 擴充 `Define.systemFolders`（或新增 `viewRegionFolders`）並以「名稱 + 位於專案根」判定 | 與 `$image`/`$drawio` 一致；`isSystem` 可繼承到子孫 |
| 目錄限制 | 區域目錄 `childTypes` 僅含 `Drawing`；刪除/改名/移動加保護 | 目錄語意單純；避免屬性對應失效 |
| 目錄自動建立 | 開啟專案時 `ensureRegionFolders()`：以 `getPathidByFullPathText` 查詢，缺則 `createPath` | 舊專案無痛升級；不重複建立 |
| 屬性儲存 | 主圖紙 `WidgetDrawing` 新增 8 個 property，透過 `waobjectProperties` 註冊即自動序列化 | `waobjectJson` 由屬性註冊驅動，無需另寫序列化 |
| 屬性選取 UI | 新屬性型別 `regionDrawing`，於 `Properties.qml` 分流至 `RegionDrawingSelectDialog` | 可自訂「下拉 + Add」，不受一般 options 限制 |
| Add 流程 | 區域目錄為空 → Add → 重用 `CreateDrawingDialog`（父目錄鎖定為區域目錄）→ 建立後回填屬性 | 沿用既有建立圖紙流程 |
| 檢視外框 | content 內以 `ViewerRegionShell` 組合 left/content/right；header/footer 掛在 `ApplicationWindow.header/footer` | 貼近需求語意，且不破壞既有頁面堆疊 |
| 尺寸 | header/footer 寬 = client 寬；left/right 高 = client 高；尺寸屬性存於主圖紙 | 需求明確；版面可調整 |
| `SendCmd` | 新巨集 + `Define` 列舉；命令經 `jsContentReplace` + `compileBoundGenerator` 後於目標 `asyncRunScript` 執行 | 與 `RUNSCR` 同一管線，重用度高 |
| 模式 | 僅 `view` / `preview` 顯示外框 | 避免影響編輯與登入/專案頁 |

### 2.2 與現況架構的落差說明

需求描述以「`main.qml` ApplicationWindow 的 `header` / `footer`，以及 content 的 left / right」表述。現況架構為：

- 全 App 僅有一個 `ApplicationWindow`（`main.qml:15`），以 `qrc:/main.qml` 靜態載入（`main.cpp:289`、`:625`）。
- 目前**未使用** `ApplicationWindow.header` / `footer` 槽；內容頁（Editor）掛在 `rootItem`（`main.qml:774-794`），由 `Global.gotoPage` 動態建立（`Common/Global.qml:1037-1067`）。
- 檢視實際透過 `BaseEditor.openModeHandler` 建立 `ViewerContent` 於 `editorLayout.content`（`ui/page/Editor/module/BaseEditor.qml:873-919`）。

因此設計採「**分層落地**」：

1. **Header / Footer**：直接使用 `main.qml` 的 `ApplicationWindow.header` 與 `footer` 槽，內容為 `ViewRegionLoader`；以 `ViewRegionManager` 控制其可見性與來源。這與需求字面一致。
2. **Left / Right**：於 Editor content 內新增 `ViewerRegionShell`，包住既有 `ViewerContent`，左右各放 `ViewRegionLoader`。因為 content 由 page 動態建立，left/right 掛在此 shell 最為自然，且不影響 `menuBar` 與 header/footer。
3. 若未來部署用的 runtime 為獨立 `main.qml`（以 `ApplicationWindow.header/footer` + content 組合），同一組 `ViewRegionManager` / `ViewRegionLoader` / `ViewerRegionShell` 可直接沿用。

---

## 3. 模組設計

### 3.1 Client 模組結構（新增 / 修改）

```text
wa-hmi-designer/
  Common/
    Define.qml                          // 新增 viewRegionFolders、ViewRegion enum、SendCmd 提示
    PathManager.qml                     // 既有；輔助查詢區域目錄（可新增 helper）
    Api/path.js                         // 既有；沿用 getPathidByFullPathText / addfolder / getnextlevelbyid
    WAJavaScriptManager.qml             // 修改：prelude 注入區域列舉；無其他行為變更
    macro/
      widget.js                         // 修改：metadata 新增 SENDCMD + sendCmd 實作
  ui/
    component/
      widgets/
        WADrawing.qml                   // 修改：新增 8 個區域屬性
        BaseWidget.qml                  // 不變（重用 asyncRunScript）
      viewregion/                       // 新增
        ViewRegionManager.qml           // singleton：設定、載入、WADrawing 參照、SendCmd 目標解析
        ViewRegionLoader.qml            // 單一區域載入器（載入 drawingId → WADrawing）
        ViewerRegionShell.qml           // content 內 left / content / right 佈局
        RegionDrawingSelectDialog.qml   // 區域圖紙選取 + Add 對話框
        regionLayout.mjs                // 純函式：尺寸/縮放/邊界計算
    global/
      waobjectProperties.js             // 修改：WidgetDrawing 新增 regions group、widgetPropertyOptions
      waobjectJson.js                   // 通常不變（屬性驅動序列化）
    page/Editor/
      module/
        BaseEditor.qml                  // 修改：view/preview 設定 ViewRegionManager
        content/
          ViewerContent.qml             // 修改：被 ViewerRegionShell 包覆 / 載入時機
        right/
          Properties.qml                // 修改：支援 regionDrawing 型別
      component/dialog/
        FileManagementDialog.qml        // 修改：區域目錄保護（刪除/子目錄/改名/移動）
        CreateDrawingDialog.qml         // 修改/重用：可鎖定父目錄
  main.qml                              // 修改：ApplicationWindow.header / footer + content shell
  qml.qrc                               // 註冊新增檔案
```

### 3.2 區域目錄（`$header` / `$footer` / `$left` / `$right`）

#### 3.2.1 常數與辨識

現況保留目錄集中於 `Common/Define.qml:1848-1853`：

```qml
readonly property var systemFolders: [
    { name: "$image",  childTypes: [Define.FileType.Folder, Define.FileType.Image] },
    { name: "$drawio", childTypes: [Define.FileType.Folder, Define.FileType.Image] },
    { name: "$model",  childTypes: [Define.FileType.Folder, Define.FileType.Model] },
    { name: "$audio",  childTypes: [Define.FileType.Folder, Define.FileType.Audio] }
]
```

設計新增（獨立清單以利區隔 Card 與其他功能）：

```qml
readonly property var viewRegionFolders: [
    { name: "$header", region: "header", axis: "width",  childTypes: [Define.FileType.Drawing] },
    { name: "$footer", region: "footer", axis: "width",  childTypes: [Define.FileType.Drawing] },
    { name: "$left",   region: "left",   axis: "height", childTypes: [Define.FileType.Drawing] },
    { name: "$right",  region: "right",  axis: "height", childTypes: [Define.FileType.Drawing] }
]
```

- `childTypes` 僅含 `Drawing`：**自然達成「底下無法新增目錄」與「僅接受圖紙」**，因為 Add 選單由 `childTypes` 驅動（`FileManagementDialog.qml:194-247`）。
- 保留 `systemFolders` 供既有功能使用；另於辨識函式合併 `systemFolders` 與 `viewRegionFolders`，或將 `viewRegionFolders` 併入 `systemFolders`（建議後者，讓既有 `isSystem` 邏輯一次涵蓋）。若併入，需保留 `region`/`axis` 額外欄位（既有邏輯只讀 `name`/`childTypes`，不影響）。

#### 3.2.2 自動建立

新增 helper（可置於 `Common/PathManager.qml` 或獨立 `ViewRegionManager.qml`）：

```text
ensureRegionFolders(projId, projPathId):
  for each f in Define.viewRegionFolders:
    id = await PathAPI.getPathidByFullPathText(projId, f.name)   // Common/Api/path.js:106-109
    if (!id 或 id <= 0):
      await PathManager.createPath(projPathId, Define.FileType.Folder,
              { parentpathid: projPathId, foldername: f.name })  // PathManager.qml:348-378
```

- 呼叫時機：`BaseEditor` 初始化（`layoutCompletedHandler` 或 `init` 後）與「開啟區域選擇對話框前」。
- 參考既有 `$drawio` 的延遲建立模式（`ui/page/Editor/component/dialog/DrawioDialog.qml:77-86`）。
- 建立後更新 `PathManager` 快取；若為 view 模式且無編輯權限導致無法建立，則記錄警告並降級（區域目錄不存在時下拉為空、顯示 Add 但停用）。

#### 3.2.3 保護規則（刪除 / 改名 / 移動 / 子目錄）

現況保護點（研究確認）：

| 行為 | 現況檔案:行 | 需補強 |
|------|-------------|--------|
| 辨識 `isSystem`/`systemName` | `FileManagementDialog.qml:1078-1094`、`FileList.qml:256-270`、`SearchFile.qml:90-104` | 併入 `viewRegionFolders` |
| 改名阻擋（專案根保留目錄） | `FileManagementDialog.qml:1029-1036`、`:2650-2670`、`FileList.qml:1725-1731`、`:1907-1919` | 已涵蓋（若併入 `systemFolders`） |
| 移動阻擋（移入系統目錄/跨系統目錄/把系統名移到根） | `FileManagementDialog.qml:655-662`、`:671-678`、`:2086-2106` | 需新增「系統目錄本身不可移動」 |
| 刪除 | `FileManagementDialog.qml:1791-1900`、`deleteEnabled` `:1017-1026`、`FileList.qml:966-1029` | **目前未檢查 `isSystem`，需補** |
| Add 子目錄 | Add 選單由 `childTypes` 驅動（`FileManagementDialog.qml:194-247`） | 由 `childTypes` 排除 Folder 達成 |
| 改名後重新解析 system 狀態 | `FileManagementDialog.qml:2683` 有可疑比較式 | 順手修正或確保不影響 |

設計補強：

1. `deleteHandler` / `deleteEnabled`：若 `model.isSystem`（且為區域目錄本身）→ 阻擋，提示「保留目錄不可刪除」。
2. `moveHandler` / drag-drop：若被移動節點是區域目錄本身（`isSystem && parentPathId === projPathId`）→ 阻擋。
3. `renameHandler`：既有已阻擋專案根系統目錄；確認 `viewRegionFolders` 一併涵蓋。
4. Add：因 `childTypes=[Drawing]`，不顯示 Folder；若程式路徑直接呼叫建立 Folder，於 `asyncAddFile` 再檢核一次。
5. 後端仍是唯一真相來源；前端保護為第一道，後端若拒絕則沿用既有錯誤提示。

### 3.3 圖紙屬性與序列化（`WADrawing.qml` + `waobjectProperties.js`）

#### 3.3.1 新增屬性

於 `ui/component/widgets/WADrawing.qml` 既有屬性區（`WADrawing.qml:22-35`）新增：

```qml
property int headerDrawingId: 0
property int headerHeight: 80

property int footerDrawingId: 0
property int footerHeight: 80

property int leftDrawingId: 0
property int leftWidth: 220

property int rightDrawingId: 0
property int rightWidth: 220
```

- 命名以 `xxxDrawingId` 表示 display id（與 `WADrawingRectangle.drawingId` 語意一致）。
- `0` 表示未設定。
- 尺寸單位為 px（設計邏輯像素），僅在對應 id > 0 時有效。

#### 3.3.2 屬性註冊（屬性面板 + 序列化）

`ui/global/waobjectProperties.js` 的 `widgetAllProperties(componentId, ...)`（`waobjectProperties.js:84` 起）；在 `componentId === "WidgetDrawing"` 區塊（`waobjectProperties.js:105-128`）加入獨立 `regions` group：

```js
properties.push({ group: "regions", name: "header",  title: "Header",  type: "regionDrawing", region: "header" });
properties.push({ group: "regions", name: "headerHeight", title: "HeaderHeight", unit: "px", minVal: "0", maxVal: "512" });

properties.push({ group: "regions", name: "footer",  title: "Footer",  type: "regionDrawing", region: "footer" });
properties.push({ group: "regions", name: "footerHeight", title: "FooterHeight", unit: "px", minVal: "0", maxVal: "512" });

properties.push({ group: "regions", name: "left",    title: "Left",    type: "regionDrawing", region: "left" });
properties.push({ group: "regions", name: "leftWidth", title: "LeftWidth", unit: "px", minVal: "0", maxVal: "2048" });

properties.push({ group: "regions", name: "right",   title: "Right",   type: "regionDrawing", region: "right" });
properties.push({ group: "regions", name: "rightWidth", title: "RightWidth", unit: "px", minVal: "0", maxVal: "2048" });
```

> 注意：屬性 `name` 為 `header`/`footer`/`left`/`right` 時，面板顯示的「值」是 `headerDrawingId` 等；可用 `getData`/`setData` 映射（見 §3.4）。若希望 panel 的 property name 直接對應 `headerDrawingId`，可改為 `name: "headerDrawingId"`、`title: "Header"`、`type: "regionDrawing"`、`region: "header"`，較不改動核心取值邏輯。**建議採用後者（name=xxxDrawingId）**。

序列化：

- `ui/global/waobjectJson.js` 的 `waobjectToJsonObject`（`waobjectJson.js:13-125`）以 `WAObjProperties.widgetAllProperties(...)`（`:23`）決定要寫入的屬性；因此只要在 `waobjectProperties.js` 註冊，即會自動寫入 `content.properties`，無需修改 `waobjectJson.js`。
- 反序列化 `waobjectFromJsonObject`（`waobjectJson.js:147-213`）以 `jsonObjectPropertiesFilter(properties)` 作為 `props` 建立 widget（`:160`、`:197`）並逐項指派，故新增屬性同樣自動還原。
- 舊圖紙缺欄位時，widget 屬性使用 QML 預設值（0 / 80 / 220），達到相容。

#### 3.3.3 複製 / 匯出 / 匯入 / 版本

- 複製圖紙（`Save As New` / `copyObject`）沿用 content 複製，新屬性自動包含。
- 匯出 / 匯入沿用 Display content，不新增必要欄位。
- 版本由既有機制遞增（`Display.version`），不變。

### 3.4 屬性面板選取與 Add 流程

#### 3.4.1 屬性型別 `regionDrawing`

`ui/page/Editor/module/right/Properties.qml` 依 `propertyTypeName` 分流（`Properties.qml:2017-2091`）。新增分支：

```text
else if (_propertyTypeName === "regionDrawing")
    sourceComponent = regionDrawingComponent;   // 自訂 Loader/元件
```

`regionDrawingComponent` 顯示兩態：

1. 有可選圖紙 → 顯示 **下拉（WASelect）**，來源為對應區域目錄的圖紙。
2. 無可選圖紙 → 顯示 **Add 按鈕**（復用 `waAddWidget` 的視覺樣式，但行為改為開圖紙建立流程）。

#### 3.4.2 選項來源

於 `waobjectProperties.js` 的 `widgetPropertyOptions`（`waobjectProperties.js:3784` 起）新增：

```js
if (componentId === "WidgetDrawing" && propName === "headerDrawingId") {
    const folderId = ViewRegionManager.getFolderPathId(param.projId, "header");
    return (PathManager.getStorageChildren(folderId, Define.FileType.Drawing) || [])
        .map(p => ({ value: Number(p.objectid ?? p.id), text: p.objectname }));
}
```

- `param.projId` / `param.projPathId` 由 `Properties.qml:774/781/1001` 傳入（既有 `templateId` 即用此模式，`waobjectProperties.js:3800-3806`）。
- 需確保區域目錄 children 已載入（可用 `PathManager.getPathChildren` 或先 `ensureRegionFolders`）。
- 排序沿用 `WaUtil.sortString`。

#### 3.4.3 無選項 → Add（`RegionDrawingSelectDialog.qml`）

新增 `ui/component/viewregion/RegionDrawingSelectDialog.qml`：

- 列出對應目錄圖紙（縮圖 / 名稱），可選取 → 回填 `xxxDrawingId`。
- 若清單為空（或使用者按 Add）：
  1. 呼叫 `ViewRegionManager.ensureFolder(region)` 取得區域目錄 pathId。
  2. 以 `editor.editorFunction.fnFile.createDrawing()` 的既有流程開啟 `CreateDrawingDialog`，並**鎖定父目錄 = 區域目錄**（見 §3.4.4）。
  3. 建立成功後取得新圖紙 display id，回填屬性並關閉對話框。
- 若屬性面板希望「直接在面板內顯示 Add」，則 `regionDrawingComponent` 在無選項時顯示 Add 按鈕，直接觸發上述流程。

#### 3.4.4 建立圖紙時鎖定父目錄

`ui/page/Editor/component/dialog/CreateDrawingDialog.qml` 目前讓使用者以 `FileList` 選資料夾（研究：`:234-261`）。新增可選屬性：

```qml
property int lockedParentPathId: -1   // -1 = 不鎖定
```

- 當 `lockedParentPathId > 0`：隱藏/停用資料夾瀏覽，固定父目錄；標題顯示「在 $header 新增圖紙」。
- 建立成功後回傳新 drawing 的 `displayid` / `pathid`。
- 重用既有 `DisplayAPI.saveDrawing`（`Common/Api/display.js:31-34`）與 `PathManager.createPath` 的 Drawing 分支（`PathManager.qml:315-347`）。

#### 3.4.5 尺寸屬性連動

- `headerHeight` / `footerHeight` 僅在 `headerDrawingId` / `footerDrawingId` > 0 時可編輯；可用 `readonly: function(widget){ return !widget || widget.headerDrawingId <= 0; }`（參考 `waobjectProperties.js` 既有 readonly 用法）。
- `leftWidth` / `rightWidth` 同理。

### 3.5 View / Preview 外框（`main.qml` + `ViewerRegionShell`）

#### 3.5.1 `main.qml`：ApplicationWindow 的 header / footer

現況 `main.qml` 的 `ApplicationWindow`（`main.qml:15-20`）未使用 header/footer。新增（僅示意，實作需符合既有 WA 元件習慣）：

```qml
header: ViewRegionLoader {
    region: "header"
    visible: Global.isViewMode || Global.isPreviewMode
    width: parent.width
    height: visible ? ViewRegionManager.headerHeight : 0
}

footer: ViewRegionLoader {
    region: "footer"
    visible: Global.isViewMode || Global.isPreviewMode
    width: parent.width
    height: visible ? ViewRegionManager.footerHeight : 0
}
```

- `ViewRegionLoader` 由 `ViewRegionManager` 取得對應 `drawingId`；`0` 時 `visible=false`、`height=0`（FR-HFE-037）。
- 放在 `header`/`footer` 後，Qt Quick Controls 會自動將其排於 content 之上/之下；`menuBar` 仍在最上（FR-HFE-049）。
- 需注意 `rootItem.height`（`main.qml:787`）目前以 `root.menuBar.height` 扣减；新增 header/footer 後，若 `rootScrollView` 仍 `anchors.fill: parent`，Controls 會自動縮減 contentItem 高度，通常無需再手動扣减，但需驗證 safe area 與 `rootItem` 綁定。

#### 3.5.2 `ViewerContent` 外層：`ViewerRegionShell`

由於 `ViewerContent` 被加入 `editorLayout.content`（`BaseEditor.qml:898-900`），left/right 應包在此層。設計：

- 在 `BaseEditor.openModeHandler` 建立 `ViewerContent` 前，先建立 `ViewerRegionShell`（或由 `Layout.content` 內包一層）。
- `ViewerRegionShell.qml` 佈局：

```text
Row {
  ViewRegionLoader { region: "left";  width: leftWidth;  height: parent.height }
  Item { Layout.fillWidth: true; /* ViewerContent 掛此 */ }
  ViewRegionLoader { region: "right"; width: rightWidth; height: parent.height }
}
```

- 中央 content 為既有 `ViewerContent`；shell 只負責左右留白與載入，不改 `ViewerContent` 內部縮放邏輯。
- 為降低對 `BaseEditor` 的侵入，另一方案：在 `ViewerContent.qml` 的根 `ScrollView`/`contentItem` 外層加 left/right，但會牽動較多內部尺寸；**建議採用 `ViewerRegionShell` 包裝**。

#### 3.5.3 `ViewRegionManager`（singleton）

`ui/component/viewregion/ViewRegionManager.qml`（`pragma Singleton`）職責：

| 成員 | 說明 |
|------|------|
| `headerDrawingId` / `footerDrawingId` / `leftDrawingId` / `rightDrawingId` | 目前主圖紙的區域設定（由 `BaseEditor` 於載入主圖紙後設定） |
| `headerHeight` / `footerHeight` / `leftWidth` / `rightWidth` | 尺寸 |
| `contentWaid` / `headerWaid` / `footerWaid` / `leftWaid` / `rightWaid` | 各區域 `WADrawing` 實例的 waid（供 `SendCmd` 解析） |
| `active` | 是否為 view/preview 且有主圖紙 |
| `setFromDrawing(drawInfo)` | 從主圖紙屬性載入設定並觸發重載 |
| `clear()` | 離開 view/preview 時清空 |
| `resolveTarget(regionEnum)` | 回傳目標 `WADrawing` 實例（或 null） |
| `getFolderPathId(projId, region)` | 解析區域目錄 pathId（含 ensure） |

- `resolveTarget`：`Content` → `ResourceManager.getObject(contentWaid)`；其餘 → 對應 `xxxWaid`。若 waid 為空或物件不存在，回傳 null 讓 `SendCmd` 回報錯誤。
- 由 `ViewRegionLoader` 在成功建立 `WADrawing` 後回報 waid（`onLoaded(waid)`）給 manager。
- 由 `BaseEditor` 於 `openModeHandler`（view/preview）載入主圖紙後呼叫 `setFromDrawing`；於離開 view/preview 或切換圖紙時 `clear()` 再設定。

#### 3.5.4 `ViewRegionLoader.qml`

- 輸入：`region`（列舉 / 字串）、`drawingId`、目標寬高。
- 載入：重用既有圖紙載入管線。兩個可選實作：
  - **A（建議）**：以 `WidgetDrawingRectangle`（`ui/component/widgets/WADrawingRectangle.qml`）的內嵌載入能力，設定 `drawingId`，並在載入完成後取其內層 `WADrawing` 的 waid 回報。此路徑與「內嵌圖紙」一致，縮放 / 腳本 / 變數皆已支援。
  - **B**：仿 `ViewerContent` 以 `WADisplayManager.getNewestDisplay` + `cppcontroller.uncompressString` + `WAObjJson.waobjectFromJsonObject` 建立獨立 `WADrawing`。較貼近 View 語意但重複程式較多。
- 尺寸：由外層設定 width/height；內部以 §3.6 縮放策略呈現。
- 載入失敗：顯示佔位（文字含原因），並回報 manager（不阻塞其他區域）。

### 3.6 尺寸與縮放策略

#### 3.6.1 區域尺寸公式

令 Client content 可視寬高為 `Wc` / `Hc`（扣除 menuBar、safe area；若使用 ApplicationWindow.header/footer，Controls 會自動扣除 header/footer 高度供 content 使用）。

```text
contentW = Wc - (leftVisible ? leftWidth : 0) - (rightVisible ? rightWidth : 0)
contentH = Hc                                    // header/footer 已由 ApplicationWindow 扣除
headerW  = Wc
headerH  = clamp(headerHeight, 0, Hc * maxHeaderRate)
footerW  = Wc
footerH  = clamp(footerHeight, 0, Hc * maxFooterRate)
leftW    = leftWidth
leftH    = contentH
rightW   = rightWidth
rightH   = contentH
```

- 邊界：若 `contentW < contentMinWidth`，優先縮小 left/right（依比例或先右後左），仍不足則停用該側區域（FR-HFE-036）。
- `maxHeaderRate` / `maxFooterRate`（例如 0.4）避免 header/footer 吃掉全部高度。
- 純函式置於 `regionLayout.mjs`，可單元測試。

#### 3.6.2 縮放策略

`ViewRegionLoader` 內部提供兩種：

- `contain`（預設）：依區域寬高與圖紙設計寬高取 `min(regionW/designW, regionH/designH)` 等比縮放並置中，不變形。
- `stretch`：直接將圖紙拉伸填滿區域（可能變形）。

策略來源：主圖紙可選屬性（例如 `regionScaleMode: "contain" | "stretch"`，預設 `contain`）或全域設定。若本階段要簡化，可先固定 `contain`。

> 註：需求「寬度隨著 client 寬度」指區域框寬度，不是內容變形；以 `contain` 可避免 header 內容被拉寬變形，同時區域框仍隨 client 寬。

### 3.7 `SendCmd` 巨集

#### 3.7.1 區域列舉

於 `Common/Define.qml` 新增（建議放在 `ScalingType` / `FileType` 等 enum 附近，約 `Define.qml:1883-1944`）：

```qml
enum ViewRegion {
    Header = 0,
    Footer = 1,
    Left = 2,
    Right = 3,
    Content = 4
}
```

並讓腳本可引用（見 §3.7.4）。

#### 3.7.2 巨集註冊與實作（`Common/macro/widget.js`）

- `metadata()`（`widget.js:26-62`）新增：
  ```js
  "SENDCMD": { name: "sendCmd", returnPromise: true },
  ```
  因 `returnPromise: true`，呼叫端會被改寫為 `yield SENDCMD(...)`（`WAJavaScriptManager.qml:370-394`）。
- 實作（示意）：

```js
function sendCmd(region, ...cmds) {
    const mgr = WaCommon.ViewRegionManager;      // 或 Global.viewRegionManager
    const target = mgr ? mgr.resolveTarget(region) : null;
    if (!target || typeof target.asyncRunScript !== "function")
        return Promise.reject(Define.scriptRunTimeError.WidgetNotFound + ":region");

    const waid = this.waid;
    const life = ScrCommon.beginScriptAsyncLife(waid);
    WAJavaScriptManager.clearLastError();

    let p = Promise.resolve();
    for (const cmd of cmds) {
        if (typeof cmd !== "string" || cmd.length === 0) continue;
        p = p.then(() => {
            if (ScrCommon.isScriptLifeDead(life)) return;
            const scrFunc = target._jsClasses && target._jsClasses.obj;
            if (!scrFunc) throw "region script context not ready";

            const compressed = cppcontroller.compressString(
                WAJavaScriptManager.jsContentReplace(cmd));
            const gen = WAJavaScriptManager.compileBoundGenerator(
                compressed, WaNetwork.FormData, scrFunc, target.waid);
            if (!gen) throw "compile failed";
            return target.asyncRunScript(gen);
        });
    }
    return p;
}
```

要點：

- **目標解析**：`ViewRegionManager.resolveTarget(region)` 回傳目標 `WADrawing`（`content` 為主圖紙，其餘為區域圖紙）。
- **命令編譯**：`jsContentReplace` 會做 `$變數` 改寫與巨集前置（`WAJavaScriptManager.qml:343-393`）；`compileBoundGenerator` 產生綁定 generator（`:467-474`）。因此命令內可使用所有既有巨集。
- **執行**：`target.asyncRunScript(gen)`（`BaseWidget.qml:4892`），以目標的 `ScriptFunc` 為上下文（`CURWIDGET()`、`$變數`、`GETWIDGET` 等均以目標區域為準，FR-HFE-053）。
- **Content**：`resolveTarget(Define.ViewRegion.Content)` 回傳主圖紙 `WADrawing`（由 `ViewRegionManager.contentWaid` 取得）。
- **錯誤策略**：預設「遇錯即中止並 reject」；可加參數 `{continueOnError}` 或將錯誤收集後回傳，文件化即可（FR-HFE-058）。

#### 3.7.3 目標未載入

- Edit / Config 模式或區域未設定時，`resolveTarget` 回傳 null → `sendCmd` reject 明確原因（FR-HFE-056）。
- 若區域正在載入，可選擇等待載入完成（例如 manager 提供 `whenRegionReady(region)` Promise）；本階段可先回報「未就緒」，列為 Should。

#### 3.7.4 腳本引用列舉

使用者的腳本無法直接取用 `Define`；為讓呼叫端能寫出 `SENDCMD(ViewRegion.Header, ...)`，於 `WAJavaScriptManager` 產生腳本時注入唯讀常數（與 `macroFunctionsString` 同層 prelude，`WAJavaScriptManager.qml:35-58`、`:370-393`）：

```js
const ViewRegion = { Header:0, Footer:1, Left:2, Right:3, Content:4 };
```

- 由 `Define.ViewRegion` 產生，避免數值漂移。
- 不改變既有巨集行為；只新增全域名稱，需確認不與使用者變數衝突（`ViewRegion` 少見，風險低）。

#### 3.7.5 巨集提示

- 於 `Common/Define.qml` 的 `jsEditorFunctionList`（`Define.qml:1097-1146`）新增 `SENDCMD` 提示（第一參數選項：Header/Footer/Left/Right/Content；其餘為文字）。
- 於 `JavaScriptEditorDialog` / `EventTriggerEditorDialog` 的提示比對（研究：`JavaScriptEditorDialog.qml:740-882`、`EventTriggerEditorDialog.qml:855-858`）補上。

### 3.8 i18n

- 新增 UI 文字（Header / Footer / Left / Right / Add / 保留目錄提示 / 錯誤訊息）以 `qsTr()` 包裹。
- 更新 `i18n/i18n_*.ts`：`$header` 等技術名稱不翻譯；標題與提示需翻譯。

---

## 4. 資料結構與序列化

### 4.1 `content.properties` 新增欄位

見 SRS §6.2 / §6.3。重點：

- 8 個欄位（4 個 id + 4 個尺寸）。
- 缺省：id=0、height=80、width=220。
- 由 `widgetAllProperties` 註冊驅動序列化（`waobjectJson.js:23`），反序列化自動還原（`:160`、`:197`）。

### 4.2 區域目錄資料

沿用 path object schema（`Common/PathManager.qml:11-27`）：

```json
{
  "id": 501,
  "objectname": "$header",
  "fullpathtext": "MyProject/$header",
  "fullpath": "12.501",
  "objecttype": 3,
  "objectid": "501",
  "parentPathId": 12,
  "projid": 12
}
```

- `region` / `axis` 不落後端，由名稱解析。

### 4.3 相容策略

| 情境 | 行為 |
|------|------|
| 舊圖紙無區域欄位 | 全部視為 0；不顯示外框 |
| 舊 Client 開新圖紙 | content 多出未知欄位；既有 `waobjectJson` 讀取時已知屬性才指派，未知欄位被忽略；不崩潰 |
| 區域目錄不存在 | 自動建立；無權限則降級 |
| 引用的區域圖紙被刪 | 載入失敗顯示佔位 |

---

## 5. 主要流程

### 5.1 設定區域（Designer）

```mermaid
flowchart TD
    A[選取主圖紙] --> B[屬性面板 regions group]
    B --> C{headerDrawingId > 0?}
    C -- 否 --> D[顯示 Add / 空下拉]
    D --> E[Add: ensure $header 目錄]
    E --> F[CreateDrawingDialog 鎖定父目錄]
    F --> G[建立圖紙]
    G --> H[回填 headerDrawingId 並選取]
    C -- 是 --> I[下拉選取 / 清除]
    H --> J[設定 headerHeight]
    I --> J
    J --> K[標記 dirty / 儲存]
```

### 5.2 載入並顯示（Viewer / Preview）

```mermaid
sequenceDiagram
    participant BE as BaseEditor
    participant VC as ViewerContent
    participant M as ViewRegionManager
    participant L as ViewRegionLoader
    participant D as DisplayAPI/WADisplayManager

    BE->>VC: openFile(main drawing)
    VC->>VC: loadFile → 建立主圖紙 WADrawing
    BE->>M: setFromDrawing(drawInfo)
    M->>M: 讀取 header/footer/left/right 設定
    M->>L: 載入各區域(drawingId)
    L->>D: 取得區域圖紙 content
    D-->>L: content JSON
    L->>L: 建立區域 WADrawing
    L->>M: onLoaded(region, waid)
    M-->>BE: contentWaid / region waids 就緒
```

### 5.3 `SendCmd`

見 SRS §7.3 與 §3.7.2 實作。

---

## 6. 與既有元件的整合點

| 元件 | 檔案:行 | 整合方式 |
|------|---------|----------|
| 根視窗 | `main.qml:15-20`、`:774-794` | 新增 `header` / `footer` 槽；確認 content 高度扣减 |
| 頁面切換 | `Common/Global.qml:1037-1067` | 不需改；Editor 仍為 currentPage |
| 模式切換 / 檢視 | `ui/page/Editor/module/BaseEditor.qml:873-919`、`:921-945` | view/preview 時建立 shell 並 `setFromDrawing`；離開時 `clear` |
| 檢視內容 | `ui/page/Editor/module/content/ViewerContent.qml:294-515`、`:638-899` | 由 shell 包覆；載入完成後回報主圖紙 waid |
| 版面槽位 | `ui/page/Editor/module/Layout.qml:12-21`、`:33` | content 為 shell 掛載點；header/left/right 為編輯器自身 UI，與本功能分離 |
| 圖紙屬性 | `ui/component/widgets/WADrawing.qml:22-35` | 新增 8 屬性 |
| 屬性註冊 | `ui/global/waobjectProperties.js:84-128`、`:3784+` | 新增 `regions` group 與 options |
| 屬性面板 | `ui/page/Editor/module/right/Properties.qml:2017-2091` | 新增 `regionDrawing` 分支 |
| 序列化 | `ui/global/waobjectJson.js:13-125`、`:147-213` | 屬性驅動，無需改 |
| 目錄辨識 / 保護 | `FileManagementDialog.qml:1017-1094`、`:1791-1900`、`:2037-2173`、`:2643-2697`；`FileList.qml:966-1029`、`:1725-1930`；`SearchFile.qml:90-104` | 併入 `viewRegionFolders`；補刪除 / 移動保護 |
| 目錄建立 | `Common/PathManager.qml:312-378`、`Common/Api/path.js:20-23`、`:106-109` | `ensureRegionFolders` |
| 巨集註冊 | `Common/macro/widget.js:26-62` | 新增 `SENDCMD` |
| 腳本管線 | `Common/WAJavaScriptManager.qml:343-474` | 命令編譯 / prelude 注入列舉 |
| 執行 | `BaseWidget.qml:4892-4944` | 重用 `asyncRunScript` |
| 目標解析 | `Common/ResourceManager.qml:104-141` | 以 waid 取得實例 |

---

## 7. 邊界與錯誤處理

| 情境 | 處理 |
|------|------|
| 區域目錄不存在且無法建立 | 屬性下拉為空 / Add 停用；記錄警告 |
| 區域目錄內無圖紙 | 顯示 Add（FR-HFE-013） |
| 選擇的圖紙已被刪除 | 載入顯示佔位；屬性值保留待使用者修正 |
| 區域 id 無效 / 無權限 | 佔位 + log；不影響 content |
| 循環引用（A→B→A） | 載入深度上限 + 訪問集合偵測；超限顯示佔位 |
| content 可用空間不足 | 收斂 left/right 或停用；保底 contentMinWidth |
| `SendCmd` 目標未就緒 | reject 明確原因 |
| `SendCmd` 命令語法錯誤 | 捕捉、記錄、回報 |
| 腳本被中止（life dead） | 停止後續命令 |
| 舊資料缺欄位 | 使用預設值 |

---

## 8. 效能與可靠性

- 區域載入為非同步；主圖紙先顯示（NFR-HFE-001）。
- 重用 `WADisplayManager` 快取與版本比對，避免重複下載。
- `ViewRegionManager` 僅在主圖紙或區域設定變更時重載，resize 只重算尺寸（純函式），不重建 widget（FR-HFE-035）。
- `regionLayout.mjs` 為無狀態純函式，易測試。
- 載入失敗不影響其他區域與 content（FR-HFE-047）。

---

## 9. 與 Card Mode 的共用修改點（隔離設計）

> 本功能與 Card Mode 為獨立規劃。本章僅列出「共同會修改到的檔案」與建議的隔離方式，避免合併衝突；不描述 Card 行為。

| 共用檔案 | 本功能修改 | 隔離建議 |
|----------|------------|----------|
| `Common/Define.qml` | `viewRegionFolders`、`ViewRegion` enum、`SENDCMD` 提示 | 獨立區塊；不覆寫 Card 的 `layoutMode`/Grid enum |
| `ui/component/widgets/WADrawing.qml` | 8 個區域屬性 | 集中於一區塊；Card 屬性另放 |
| `ui/global/waobjectProperties.js` | `regions` group + `regionDrawing` options | Card 用其 group（如 `card*`）；group 名稱分離 |
| `ui/global/waobjectJson.js` | 通常不改 | 兩者皆屬性驅動序列化；若 Card 新增 filter，於 filter 加分支 |
| `main.qml` | `header`/`footer` + content shell | Card 通常不直接改 main.qml |
| `ui/page/Editor/module/BaseEditor.qml` | view/preview 設定 manager | 在 `openModeHandler` 各自分支，不互相覆蓋 |
| `ui/page/Editor/module/content/ViewerContent.qml` | 被 shell 包覆；載入回報 | Card 改內部排版；本功能改外層，分層清楚 |
| `Common/WAJavaScriptManager.qml` | prelude 注入 `ViewRegion` | 僅新增常數，不動 Card |
| `ui/component/widgets/BaseWidget.qml` | 不變 | 僅呼叫 `asyncRunScript` |
| `Common/macro/widget.js` | 新增 `SENDCMD` | metadata 與函式皆獨立 |

合併原則：**同一檔案的修改集中成獨立區塊，group / enum / metadata 名稱不重用**；合併後兩個功能的回歸測試皆須通過（FR-HFE-061）。

---

## 10. 測試計畫

| 類型 | 項目 | 方法 |
|------|------|------|
| 單元 | `regionLayout.mjs` 尺寸/邊界 | 固定 Wc/Hc 與區域尺寸案例 |
| 單元 | 區域目錄辨識 / childTypes | 模擬 path objects |
| 整合 | 目錄自動建立、刪除/移動保護 | QML 手動 / UI 測試 |
| 整合 | 屬性下拉 / Add / 建立圖紙 | 手動流程 |
| 整合 | View / Preview 版面 | 視窗尺寸 320/375/768/1024/1920 |
| 整合 | `SendCmd` 各區域 | 腳本呼叫並驗證作用目標 |
| 回歸 | 舊圖紙、`$image` 等既有目錄 | 回歸套件 |
| 回歸 | 與 Card Mode 同時建置 | 兩功能案例交錯 |
| 錯誤 | 循環、刪除引用、未載入呼叫 | 負向測試 |

---

## 11. 建置與檔案清單

| 動作 | 路徑 |
|------|------|
| 新增 | `ui/component/viewregion/ViewRegionManager.qml` |
| 新增 | `ui/component/viewregion/ViewRegionLoader.qml` |
| 新增 | `ui/component/viewregion/ViewerRegionShell.qml` |
| 新增 | `ui/component/viewregion/RegionDrawingSelectDialog.qml` |
| 新增 | `ui/component/viewregion/regionLayout.mjs` |
| 修改 | `main.qml` |
| 修改 | `Common/Define.qml` |
| 修改 | `Common/WAJavaScriptManager.qml` |
| 修改 | `Common/macro/widget.js` |
| 修改 | `ui/component/widgets/WADrawing.qml` |
| 修改 | `ui/global/waobjectProperties.js` |
| 修改 | `ui/page/Editor/module/BaseEditor.qml` |
| 修改 | `ui/page/Editor/module/content/ViewerContent.qml` |
| 修改 | `ui/page/Editor/module/right/Properties.qml` |
| 修改 | `ui/page/Editor/component/dialog/CreateDrawingDialog.qml` |
| 修改 | `ui/page/Editor/component/dialog/FileManagementDialog.qml`（及 `FileList.qml` / `SearchFile.qml` 保護） |
| 修改 | `qml.qrc`（註冊新增 QML / JS） |
| 修改 | `CMakeLists.txt`（若新增檔案需列入 qml module） |
| 修改 | `i18n/i18n_*.ts` |

> 注意：`qml.qrc` 與 `CMakeLists.txt` 需同步；`Define.qml` 等為 singleton，新增 enum/list 不需改註冊。

---

## 12. 可回溯性（Traceability）

| 需求 | 本文件章節 |
|------|------------|
| FR-HFE-001~009 | §3.2 |
| FR-HFE-010~021 | §3.3、§3.4 |
| FR-HFE-030~037 | §3.6 |
| FR-HFE-040~049 | §2.2、§3.5 |
| FR-HFE-050~059 | §3.7 |
| FR-HFE-060~062 | §9 |
| NFR-HFE-001~012 | §7、§8、§10 |

---

## 附錄 A：完整 `content.properties` 範例

```json
{
  "componentId": "WidgetDrawing",
  "properties": {
    "width": 1920,
    "height": 1080,
    "waName": "MainPage",
    "theme": "none",

    "headerDrawingId": 3001,
    "headerHeight": 80,
    "footerDrawingId": 3002,
    "footerHeight": 48,
    "leftDrawingId": 3003,
    "leftWidth": 220,
    "rightDrawingId": 0,
    "rightWidth": 220,

    "regionScaleMode": "contain"
  },
  "children": [
    {
      "componentId": "WidgetLabel",
      "properties": { "waName": "title", "x": 20, "y": 20, "width": 400, "height": 40 },
      "children": []
    }
  ]
}
```

> `regionScaleMode` 為選用；若本階段不實作，預設 `contain` 即可。

## 附錄 B：`SendCmd` 呼叫範例

```js
// 在任一圖紙腳本中（主圖紙 content 或某區域圖紙）
yield SENDCMD(ViewRegion.Header, 'SETVAL("siteName", "Line A")');
yield SENDCMD(ViewRegion.Content, 'SAY("refresh")');
yield SENDCMD(ViewRegion.Left, 'SHOWPAGE(3020)');

// 一次多條，依序執行
yield SENDCMD(ViewRegion.Footer,
    'SETVAL("status", 1)',
    'NOTIFY("info", "Status", "OK")');
```

> 實際可用巨集依 `Define.jsEditorFunctionList` 與 `metadata()` 而定；`SENDCMD` 的第一參數為 `ViewRegion` 列舉，其餘為字串命令。

## 附錄 C：風險與待確認

| 項目 | 說明 | 建議 |
|------|------|------|
| header/footer 是否真的掛在 `ApplicationWindow.header/footer` | 現況該槽未使用，需驗證與 `menuBar`、safe area、`rootItem` 高度的互動 | 以 `ViewerRegionShell` 為備援；必要時改為 content 內上下佈局 |
| 區域圖紙縮放 | `contain` 不變形 vs `stretch` 填滿 | 預設 `contain`，保留 `regionScaleMode` 擴充 |
| Add 流程 | 重用 `CreateDrawingDialog` 鎖定父目錄 | 若成本高，先實作 `RegionDrawingSelectDialog` 內建簡易建立 |
| 未載入時 `SendCmd` | reject 或等待 | 先 reject；列為後續 `whenRegionReady` |
| 權限 | View 模式可能無建立目錄 / 圖紙權限 | 降級為唯讀 / Add 停用並提示 |
