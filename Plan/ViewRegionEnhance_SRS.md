# SRS-19 EdgeView Header / Footer / Left / Right 區域增強需求規格

> 文件狀態：規劃中（Proposal）
> 影響專案：`wax_hmi-designer-client`（`wa-hmi-designer`，主要）
> 相關文件：SDS-03（Client 設計）、SDS-06 §5–§7（Data Model / JSON）、SDS-07（Interface）、SDS-09（Key Flows）
> 設計文件：[EdgeViewHeaderFooterEnhance_SDS.md](EdgeViewHeaderFooterEnhance_SDS.md)（SDS-19）
> 需求描述：[EdgeViewHeaderFooterEnhance_需求描述.docx](EdgeViewHeaderFooterEnhance_需求描述.docx)
> 關聯規劃：`CardMode_SRS.md` / `CardMode_SDS.md`（**僅共用底層檔案修改點，功能彼此獨立，見 §9**）

---

## 1. 文件目的

本文件定義 EdgeView Designer / Viewer 的 **Header / Footer / Left / Right 區域增強**功能。目標是在既有「圖紙（Drawing）」機制之上，讓一張**主圖紙（Host Drawing）**可以額外指定四張子圖紙，分別顯示於檢視畫面的：

1. **Header**：畫面頂端（ApplicationWindow 的 `header` 槽位）。
2. **Footer**：畫面底端（ApplicationWindow 的 `footer` 槽位）。
3. **Left**：內容區（content）左側。
4. **Right**：內容區（content）右側。

整體構成一個「外框（shell）+ 中心內容（content）」的檢視版面，常用於常駐導覽列、品牌標題列、狀態列、側邊快捷工具列等固定框架，而中央主圖紙切換時，框架保持不變。

本功能同時新增一個巨集函式 **`SendCmd`**，讓任一圖紙的腳本可以對指定區域（header / footer / left / right / content）派送巨集命令，並在該區域圖紙所屬 `WADrawing`（`BaseWidget`）的腳本環境中執行。

### 1.1 決策摘要（Recommended Decisions）

| 項目 | 建議決策 | 理由 |
|------|----------|------|
| 區域目錄名稱 | 於專案根目錄下新增 `$header`、`$footer`、`$left`、`$right` 四個保留目錄 | 沿用既有 `$image` / `$drawio` / `$model` / `$audio` 的保留目錄慣例，後端無需新增型別 |
| 目錄型別 | 以既有 `Define.FileType.Folder` 表示，靠「名稱 + 上層為專案根」辨識 | 不新增 FileType、不改後端資料表 |
| 目錄限制 | 不可刪除、不可更名下、不可於其下新增子目錄；僅允許建立「圖紙」 | 維持區域目錄語意單純 |
| 圖紙屬性 | 在主圖紙（根 `WidgetDrawing`）新增 `headerDrawingId`、`footerDrawingId`、`leftDrawingId`、`rightDrawingId` 與對應尺寸屬性 | 屬性隨主圖紙 content 儲存，沿用版本 / 複製 / 匯出匯入 |
| 屬性型別 | 下拉選單（來源為對應 `$xxx` 目錄內的圖紙）；無可選項時顯示 **Add** | 符合需求；沿用既有屬性面板機制 |
| Header / Footer 尺寸 | 寬度 = Client 寬度（不可設定）；高度可設定 | 讓頂部 / 底部列可依版面調整 |
| Left / Right 尺寸 | 高度 = Client 高度（不可設定）；寬度可設定 | 讓側欄可依版面調整 |
| 顯示時機 | 僅 **View** 與 **Preview** 模式顯示；Edit / Config 模式不顯示（除非日後另立編輯預覽需求） | 避免影響編輯操作與既有版面 |
| 巨集 | `SendCmd(regionEnum, ...macroCommands)`，於目標區域 `WADrawing.asyncRunScript` 執行 | 與既有 `RUNSCR` 機制一致，重用腳本管線 |
| 後端 | 不新增 API、不改資料表；僅沿用 path / display 既有 API | 降低風險，向後相容 |

---

## 2. 範圍與名詞

### 2.1 名詞

| 名詞 | 說明 |
|------|------|
| 主圖紙（Host Drawing） | 目前被檢視 / 預覽的圖紙；區域屬性即設定在此圖紙上。 |
| 區域圖紙（Region Drawing） | 被指定為 header / footer / left / right 的子圖紙。 |
| 區域（Region） | header、footer、left、right 四個顯示區域之一；`content` 指中央主圖紙本身。 |
| `$header` / `$footer` / `$left` / `$right` | 專案根目錄下的四個保留目錄，分別存放對應區域可選的圖紙。 |
| 保留目錄（System Folder） | 既有 `$image` / `$drawio` / `$model` / `$audio` 等名稱固定、功能受限的目錄；本功能再加入四個區域目錄。 |
| Client 寬度 / 高度 | Viewer 可視內容區的邏輯寬 / 高（px 或 DIP），隨視窗大小、裝置、全螢幕變動。 |
| Content | 中央主圖紙的顯示區；夾在 left 與 right 之間。 |
| Shell（外框） | 由 header + footer + left + content + right 組成的檢視版面。 |
| `SendCmd` | 新增巨集函式，於指定區域圖紙的腳本環境執行一或多條巨集命令。 |
| 巨集命令（Macro Command） | 一段可使用既有巨集（如 `SETVAL`、`GETVAL`、`GETWIDGET`、`RUNSCR`…）的腳本文字。 |
| 區域列舉（Region Enum） | `SendCmd` 的第一個參數，列舉 Header / Footer / Left / Right / Content。 |

### 2.2 範圍內

- 新增 `$header`、`$footer`、`$left`、`$right` 四個保留目錄之建立、辨識、限制與生命週期。
- 主圖紙新增 `header` / `footer` / `left` / `right` 選取屬性與尺寸屬性。
- 屬性面板的下拉選取與「Add（新增區域圖紙）」流程。
- View / Preview 模式下 Header / Footer / Left / Right 的版面組合與顯示。
- 區域圖紙的尺寸規則（寬度隨 Client / 高度隨 Client）與縮放策略。
- `SendCmd` 巨集與其區域列舉、目標解析、`asyncRunScript` 執行、錯誤處理。
- 與既有圖紙版本、裝置變體、複製、匯出 / 匯入、快取、權限、主題、i18n 的整合。
- 舊專案 / 舊圖紙的完全相容（未設定區域即不顯示）。

### 2.3 範圍外（本階段）

- 以 Header / Footer / Left / Right 取代既有 `ViewerMenuBar` / `menuBar`（本功能為額外的可選外框，不置換既有選單列）。
- 編輯（Edit）模式下的區域圖紙就地編輯（本階段僅在 View / Preview 顯示；編輯區內不顯示）。
- 多層巢狀區域（例如 header 圖紙自身再指定 header/footer/left/right）。
- 區域圖紙的即時熱重載 / 無縫切換動畫。
- 後端新增資料表、API、權限模型或索引。
- 手機（phone）專屬的區域版面最佳化（沿用響應式規則，但不另立手機設計）。
- Card Mode 專屬的區域行為（區域與 Card 為獨立功能，見 §9）。

---

## 3. 需求總覽

| 類別 | 編號範圍 | 說明 |
|------|----------|------|
| 特殊目錄 | FR-HFE-001 ~ FR-HFE-009 | 建立、辨識、不可刪除、不可新增子目錄、僅放圖紙、自動確保存在、保護移動/改名、權限 |
| 圖紙屬性與選取 | FR-HFE-010 ~ FR-HFE-021 | 屬性、下拉選單、無選項時 Add、新增流程、持久化、循環防護、尺寸屬性 |
| 尺寸與縮放 | FR-HFE-030 ~ FR-HFE-037 | Header/Footer 寬度、高度、Left/Right 高度、寬度、縮放策略、響應式 |
| View / Preview 顯示 | FR-HFE-040 ~ FR-HFE-049 | 顯示時機、header/footer 槽、content 左右、置中、切換更新、不佔空間 |
| SendCmd 巨集 | FR-HFE-050 ~ FR-HFE-059 | 函式、區域列舉、命令參數、asyncRunScript 執行、content 對應、非同步、錯誤處理 |
| 共用修改點 | FR-HFE-060 ~ FR-HFE-062 | 與 Card Mode 共用檔案的隔離與相容 |
| 非功能需求 | NFR-HFE-001 ~ NFR-HFE-012 | 效能、相容、可靠、安全、可用性、可維護、可測試、i18n |

優先級：**Must**（必要）、**Should**（建議）、**Could**（選項）。

---

## 4. 功能需求

### 4.1 特殊目錄（Region Folders）

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-HFE-001 | 建立區域目錄 | Must | 專案根目錄下提供四個保留目錄：`$header`、`$footer`、`$left`、`$right`，用途分別存放 header / footer / left / right 可選圖紙。 | 四個目錄存在於專案根目錄；名稱精確（含 `$` 前綴）。 |
| FR-HFE-002 | 區域目錄辨識 | Must | 區域目錄以「名稱 + 直接位於專案根目錄」辨識；其子孫節點可被判定屬於該區域目錄（與既有 `isSystem` 行為一致）。 | 於檔案管理中可辨識；屬性選單只列出對應目錄的圖紙。 |
| FR-HFE-003 | 不可刪除 | Must | `$header`、`$footer`、`$left`、`$right` 四個目錄本身不可刪除；刪除按鈕 / 右鍵刪除 / 鍵盤 Delete 皆須被阻擋並提示。 | 對四個目錄執行刪除一律失敗並顯示原因；其他一般目錄不受影響。 |
| FR-HFE-004 | 不可新增子目錄 | Must | 區域目錄底下不可新增目錄（Folder）；Add 選單不提供「Folder」，直接呼叫新增 Folder API 亦應被前端阻擋。 | 區域目錄內無法建立子目錄；僅能建立圖紙。 |
| FR-HFE-005 | 僅接受圖紙 | Must | 區域目錄底下僅允許建立與存在「圖紙（`Define.FileType.Drawing`）」；不允許 Script / Image / Model / Audio / Template / ThreeD / 子目錄。 | Add 選單僅有「圖紙」；其他型別被拒。 |
| FR-HFE-006 | 自動確保存在 | Must | 開啟專案（進入 Editor / View / Preview）時，若四個區域目錄不存在，系統自動建立；已存在則不重複建立。 | 舊專案首次開啟後自動出現四個目錄；重複開啟不產生重複目錄。 |
| FR-HFE-007 | 不可改名 / 不可移動 | Must | 區域目錄本身不可改名、不可移動（剪下 / 拖曳）到其他位置，避免屬性對應失效。 | 改名 / 移動被阻擋並提示；內容圖紙可正常移動或改名（見 FR-HFE-008）。 |
| FR-HFE-008 | 內容圖紙可管理 | Should | 區域目錄內的**圖紙**可正常改名、移動、刪除、複製；但若該圖紙正被某主圖紙引用，刪除需提示影響。 | 區域圖紙可管理；被引用時刪除有提示（見 FR-HFE-018）。 |
| FR-HFE-009 | 與既有保留目錄並存 | Must | 新區域目錄不影響既有 `$image` / `$drawio` / `$model` / `$audio` 行為。 | 既有保留目錄回歸測試通過。 |

### 4.2 圖紙屬性與選取

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-HFE-010 | 新增區域屬性 | Must | 主圖紙（根 `WidgetDrawing`）屬性面板新增 `header`、`footer`、`left`、`right` 四個屬性。 | 屬性面板可看到四個區域屬性。 |
| FR-HFE-011 | 下拉選取來源 | Must | 每個區域屬性以下拉選單呈現，選項為對應目錄（`$header` / `$footer` / `$left` / `$right`）下的圖紙清單。 | 下拉清單與目標目錄內容一致。 |
| FR-HFE-012 | 未選取狀態 | Must | 每個區域屬性可為「未選取（None）」，表示不顯示該區域。 | 選擇 None 後對應屬性為 0，檢視時不顯示。 |
| FR-HFE-013 | 無可選項時顯示 Add | Must | 當對應目錄沒有任何可選圖紙時，該屬性顯示 **Add** 按鈕（而非空下拉）。 | 目錄為空時屬性顯示 Add；有圖紙時顯示下拉。 |
| FR-HFE-014 | Add 建立並開啟圖紙 | Must | 按下 Add 後，於對應區域目錄建立一張新圖紙並開啟供編輯；建立完成後該屬性自動選取新圖紙。 | Add 後新圖紙出現在對應目錄並被選取；屬性值更新。 |
| FR-HFE-015 | 選擇後即時反映 | Should | 在編輯器內選擇 / 變更區域圖紙後，若當前為預覽狀態，應即時反映；後續儲存後於 View 生效。 | 預覽即時更新；儲存後 View 正確顯示。 |
| FR-HFE-016 | 屬性持久化 | Must | 四個區域屬性與尺寸屬性隨主圖紙 `content` 儲存；版本遞增、複製、匯出 / 匯入皆保留。 | 重開、複製、匯出匯入後設定一致。 |
| FR-HFE-017 | 裝置變體 | Should | 區域屬性屬主圖紙 content 的一部分，裝置變體（phone / tablet / default）各自保存；未設定時回退 Default。 | 切換變體載入對應區域設定。 |
| FR-HFE-018 | 引用與刪除保護 | Must | 若區域圖紙被引用，刪除該圖紙時需提示「已被 N 張圖紙引用」；刪除後引用端載入時顯示錯誤佔位（不崩潰）。 | 刪除有提示；引用端不崩潰並顯示佔位。 |
| FR-HFE-019 | 循環引用防護 | Must | 區域圖紙不得造成循環（例如 A 的 header 指向 A，或 A→B→A 的區域鏈）。載入時偵測並中止惡性循環，顯示佔位。 | 循環案例不崩潰、不無限遞迴。 |
| FR-HFE-020 | 尺寸屬性 | Must | 提供 `headerHeight`、`footerHeight`（px）與 `leftWidth`、`rightWidth`（px）四個尺寸屬性，僅在對應區域已選取時可編輯。 | 未選取時尺寸屬性停用；已選取時可調整並持久化。 |
| FR-HFE-021 | 尺寸預設與範圍 | Should | 提供合理預設（例如 header/footer 高度 80 px、left/right 寬度 220 px）與範圍限制；非法值需提示並拒絕。 | 預設值合理；超界值被拒。 |

### 4.3 尺寸與縮放

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-HFE-030 | Header/Footer 寬度隨 Client | Must | Header / Footer 圖紙的寬度固定等於 Client 內容寬度，不由圖紙設定值決定，也不可於屬性面板設定寬度。 | 調整視窗寬度時 header/footer 寬度同步；屬性面板無寬度欄位。 |
| FR-HFE-031 | Header/Footer 高度可設定 | Must | Header / Footer 的高度由主圖紙的 `headerHeight` / `footerHeight` 決定，可設定。 | 修改高度後檢視立即反映（或儲存後生效，依 FR-HFE-015）。 |
| FR-HFE-032 | Left/Right 高度隨 Client | Must | Left / Right 圖紙的高度固定等於 Client 內容高度，不由圖紙設定值決定，也不可於屬性面板設定高度。 | 調整視窗高度時 left/right 高度同步；屬性面板無高度欄位。 |
| FR-HFE-033 | Left/Right 寬度可設定 | Must | Left / Right 的寬度由主圖紙的 `leftWidth` / `rightWidth` 決定，可設定。 | 修改寬度後檢視反映。 |
| FR-HFE-034 | 縮放策略 | Should | 區域圖紙於其區域框內縮放，支援「等比 contain（預設）」與「stretch（填滿）」兩種策略；可為全域預設或逐圖紙設定。 | 兩種策略皆可正確顯示；預設不變形。 |
| FR-HFE-035 | 響應式更新 | Must | 視窗大小變更、全螢幕切換、裝置旋轉、safe area 變更時，區域尺寸即時重算。 | 上述事件後版面正確、無殘影。 |
| FR-HFE-036 | 邊界與重疊 | Must | Header + Footer 高度、Left + Right 寬度不得使 content 區域小於最小值；超出時依規則收斂（縮小區域或停用該區域）。 | 極端尺寸下 content 仍可見、不重疊、不崩潰。 |
| FR-HFE-037 | 隱藏時不佔空間 | Must | 未設定或載入失敗的區域不佔用版面空間（寬或高為 0）。 | 未設定區域時 content 使用完整可用空間。 |

### 4.4 View / Preview 顯示

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-HFE-040 | 僅 View / Preview 顯示 | Must | 區域外框僅在 View 與 Preview 模式顯示；Edit / Config / Login / Project 等頁面不顯示。 | 各模式切換時外框正確顯示 / 隱藏。 |
| FR-HFE-041 | Header 顯示於頂端槽 | Must | 於 View / Preview，主圖紙的 header 區域圖紙顯示於 `main.qml` ApplicationWindow 的 **header** 槽位（畫面內容頂端）。 | header 圖紙出現在頂端，寬度隨視窗。 |
| FR-HFE-042 | Footer 顯示於底端槽 | Must | 主圖紙的 footer 區域圖紙顯示於 ApplicationWindow 的 **footer** 槽位（畫面內容底端）。 | footer 圖紙出現在底端，寬度隨視窗。 |
| FR-HFE-043 | Left/Right 顯示於 content 兩側 | Must | 主圖紙的 left / right 區域圖紙分別顯示於中央 content 的左側與右側。 | left / right 出現在 content 左右，高度隨視窗。 |
| FR-HFE-044 | Content 置中 | Must | 中央 content（主圖紙）在扣除 left / right 後置中並填滿剩餘空間。 | content 區域正確置中、不與側欄重疊。 |
| FR-HFE-045 | 以主圖紙設定為準 | Must | 區域設定以「當前顯示的主圖紙」為準；切換到沒有設定區域的主圖紙時，外框顯示為空。 | 不同主圖紙切換時外框依各自設定變化。 |
| FR-HFE-046 | 切換即時更新 | Must | 主圖紙切換、頁面前後導覽、重新載入時，四個區域隨之重新載入與更新。 | 切換頁面後區域內容正確對應。 |
| FR-HFE-047 | 載入失敗佔位 | Should | 區域圖紙載入失敗（不存在 / 無權限 / 循環）時，該區域顯示明確佔位或空白，不影響中央 content 與其他區域。 | 單一區域失敗不影響整體。 |
| FR-HFE-048 | 全螢幕 / 裝置變體 | Should | 全螢幕與各裝置變體下，區域尺寸與 safe area 規則一致運作。 | 全螢幕與變體下版面正確。 |
| FR-HFE-049 | 與既有選單列共存 | Must | 區域外框不破壞既有 `ViewerMenuBar`（menuBar）；header 位於選單列之下、content 之上。 | 選單列仍可用；版面順序正確。 |

### 4.5 SendCmd 巨集

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-HFE-050 | 新增 SendCmd | Must | 於 `Common/macro/` 新增巨集函式 `SendCmd`，並註冊於巨集清單（`metadata()` / `Define.jsEditorFunctionList`）。 | 腳本編輯器可提示 `SENDCMD`；可正常呼叫。 |
| FR-HFE-051 | 第一參數為區域列舉 | Must | `SendCmd` 第一個參數為列舉，表示目標區域：Header / Footer / Left / Right / Content。 | 傳入列舉可正確選定目標區域。 |
| FR-HFE-052 | 其餘參數為巨集命令 | Must | 第一個參數之後的參數為一或多條「巨集命令」（字串）；可一次派送多條，依序執行。 | 可傳入多條命令並依序執行。 |
| FR-HFE-053 | 於目標 WADrawing 執行 | Must | 命令丟到對應區域圖紙的 `WADrawing`（`BaseWidget`）之 `asyncRunScript` 執行，並以該區域的腳本環境（`ScriptFunc`、`drawWaid`、`FormData`、`variable`）為上下文。 | 命令中 `CURWIDGET()` / `$變數` / `GETWIDGET` 以目標區域為準。 |
| FR-HFE-054 | Content 對應主圖紙 | Must | 當區域列舉為 Content 時，目標為當前主圖紙（中央 content）的 `WADrawing`。 | 對 Content 派送命令作用於主圖紙。 |
| FR-HFE-055 | 非同步回傳 | Must | `SendCmd` 回傳 Promise；所有命令執行完畢後 resolve，發生錯誤時 reject 或 resolve 並記錄（依錯誤策略）。 | 呼叫端可 `yield SENDCMD(...)` 等待完成。 |
| FR-HFE-056 | 目標未載入處理 | Must | 目標區域尚未載入（例如在 Edit 模式、或該區域未設定）時，`SendCmd` 需明確處理（拒絕並回報原因），不得崩潰。 | 未載入時回傳明確錯誤 / 空完成，不崩潰。 |
| FR-HFE-057 | 命令編譯與巨集 | Must | 命令文字需經既有巨集前置（`yield` 改寫、巨集包裝）與腳本編譯流程，使命令可使用所有既有巨集。 | 命令中可使用 `SETVAL` / `GETVAL` / `GETWIDGET` 等。 |
| FR-HFE-058 | 錯誤處理與日誌 | Should | 命令語法錯誤或執行期錯誤需被捕捉，記錄 `SendCmd` 目標與錯誤訊息，並回報呼叫端。 | 錯誤可從日誌定位；不影響其他命令（可設定中止或續行）。 |
| FR-HFE-059 | 文件與提示 | Should | 於腳本編輯器提示與 i18n 文件補上 `SendCmd` 用法與區域列舉說明。 | 提示可顯示參數與列舉意義。 |

### 4.6 與 Card Mode 的共用修改點

> 本功能與 Card Mode 為**獨立規劃**；此節僅列出「若同一時間實作，會共同修改到的檔案」，以利合併時避免衝突。功能行為不互相依賴。

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-HFE-060 | 共用檔案盤點 | Must | 共同可能修改的檔案至少包含：`ui/component/widgets/WADrawing.qml`、`ui/global/waobjectProperties.js`、`ui/global/waobjectJson.js`、`main.qml`、`ui/page/Editor/module/BaseEditor.qml`、`ui/page/Editor/module/content/ViewerContent.qml`、`Common/WAJavaScriptManager.qml`、`ui/component/widgets/BaseWidget.qml`、`Common/macro/widget.js`、`Common/Define.qml`。 | 合併清單完整，且各檔案修改區塊可清楚區隔。 |
| FR-HFE-061 | 不改變 Card 行為 | Must | 本功能不得改變 Card Mode 的排版、序列化與檢視行為；反之亦然。 | Card Mode 回歸測試與本功能回歸測試皆通過。 |
| FR-HFE-062 | 屬性區塊隔離 | Should | `waobjectProperties.js` 中，區域屬性使用獨立 group（例如 `regions`），Card 屬性使用其原有 group；避免覆寫。 | 兩者屬性同時存在且互不干擾。 |

---

## 5. 非功能需求

| ID | 面向 | 需求 | 目標 |
|----|------|------|------|
| NFR-HFE-001 | 效能 | 區域載入不應阻塞主圖紙顯示；區域重用既有快取與非同步載入。 | 主圖紙可先顯示；區域在合理時間內補上。 |
| NFR-HFE-002 | 相容 | 舊專案 / 舊圖紙（無區域屬性）行為完全不變。 | 舊資料回歸測試通過。 |
| NFR-HFE-003 | 可靠 | 區域載入失敗、循環引用、目錄缺失不得導致崩潰。 | 異常案例安全降級。 |
| NFR-HFE-004 | 安全 | 區域屬性與 `SendCmd` 不新增網路端點；沿用既有權限與腳本安全邊界。 | 未授權無法載入 / 執行。 |
| NFR-HFE-005 | 可用性 | 區域設定需可在屬性面板直覺完成（下拉 + Add）；檢視所見即所得。 | 使用者無需改 JSON。 |
| NFR-HFE-006 | 可維護 | 區域列舉、目錄常數、尺寸預設集中於 `Define`；佈局與尺寸計算可抽為純函式。 | 易於擴充與測試。 |
| NFR-HFE-007 | 可測試 | 提供固定測資（JSON）與視窗尺寸案例（例如 320/375/768/1024/1920）。 | 可重現測試。 |
| NFR-HFE-008 | i18n | 所有新增 UI 文字使用 `qsTr()` 並納入既有翻譯流程。 | 切換語系文字正確。 |
| NFR-HFE-009 | 主題 | 區域外框不硬編碼顏色；沿用既有主題與 `WATheme`。 | 深 / 淺主題皆正確。 |
| NFR-HFE-010 | 可觀測 | 區域載入 / `SendCmd` 錯誤記錄明確 log（含圖紙 id、區域、原因）。 | 可從 log 定位。 |
| NFR-HFE-011 | 可回溯 | 每條需求可對應 SDS 章節與程式檔案。 | Traceability 完整。 |
| NFR-HFE-012 | 無障礙 / 焦點 | 區域不搶走主 content 焦點；鍵盤操作與既有行為一致。 | 基本焦點測試通過。 |

---

## 6. 資料模型與格式

### 6.1 區域目錄（專案根目錄下）

```text
<ProjectRoot>/
  $header/     // 僅能放圖紙（Drawing）
  $footer/     // 僅能放圖紙
  $left/       // 僅能放圖紙
  $right/      // 僅能放圖紙
```

- 目錄本身以既有 `Define.FileType.Folder` 表示，靠名稱辨識。
- 目錄本身不可刪除、不可改名、不可移動；其下不可新增子目錄，只能新增圖紙。
- 由系統於開啟專案時自動確保存在（缺則建立）。

### 6.2 主圖紙 `content.properties` 新增欄位

```json
{
  "componentId": "WidgetDrawing",
  "properties": {
    "width": 1920,
    "height": 1080,
    "waName": "MainPage",

    "headerDrawingId": 1001,
    "headerHeight": 80,

    "footerDrawingId": 0,
    "footerHeight": 80,

    "leftDrawingId": 1002,
    "leftWidth": 220,

    "rightDrawingId": 0,
    "rightWidth": 220
  },
  "children": []
}
```

說明：

- `headerDrawingId` / `footerDrawingId` / `leftDrawingId` / `rightDrawingId`：區域圖紙的 display id；`0` 表示未選取。
- `headerHeight` / `footerHeight`：header / footer 區域高度（px），寬度由 Client 決定。
- `leftWidth` / `rightWidth`：left / right 區域寬度（px），高度由 Client 決定。
- 其餘既有欄位不變；未帶此四組欄位的舊圖紙視為全部未設定。

### 6.3 欄位定義

| 欄位 | 型別 | 預設 | 範圍 | 說明 |
|------|------|------|------|------|
| `headerDrawingId` | int | 0 | 0 或有效 drawing id | header 區域圖紙；0=未設定 |
| `headerHeight` | int | 80 | 0–512（建議） | header 高度（px） |
| `footerDrawingId` | int | 0 | 0 或有效 drawing id | footer 區域圖紙；0=未設定 |
| `footerHeight` | int | 80 | 0–512（建議） | footer 高度（px） |
| `leftDrawingId` | int | 0 | 0 或有效 drawing id | left 區域圖紙；0=未設定 |
| `leftWidth` | int | 220 | 0–2048（建議） | left 寬度（px） |
| `rightDrawingId` | int | 0 | 0 或有效 drawing id | right 區域圖紙；0=未設定 |
| `rightWidth` | int | 220 | 0–2048（建議） | right 寬度（px） |

### 6.4 區域列舉（`SendCmd` 第一參數）

| 名稱 | 建議值 | 說明 |
|------|--------|------|
| Header | 0 | 頂端區域 |
| Footer | 1 | 底端區域 |
| Left | 2 | content 左側 |
| Right | 3 | content 右側 |
| Content | 4 | 中央主圖紙 |

---

## 7. 使用者流程

### 7.1 設定 Header 圖紙

```mermaid
flowchart TD
    A[開啟圖紙屬性面板] --> B{主圖紙?}
    B -- 否 --> Z[不顯示區域屬性]
    B -- 是 --> C[顯示 header/footer/left/right 屬性]
    C --> D{對應目錄有圖紙?}
    D -- 有 --> E[下拉選取區域圖紙]
    D -- 無 --> F[顯示 Add 按鈕]
    F --> G[於對應目錄建立新圖紙並開啟]
    G --> H[建立完成自動選取]
    E --> I[設定尺寸 height/width]
    H --> I
    I --> J[儲存主圖紙]
```

### 7.2 View / Preview 顯示

```mermaid
flowchart TD
    A[進入 View/Preview] --> B[載入主圖紙 content]
    B --> C{主圖紙有區域設定?}
    C -- 無 --> D[僅顯示 content]
    C -- 有 --> E[載入 header/footer/left/right 區域圖紙]
    E --> F[header 置於 ApplicationWindow header]
    E --> G[footer 置於 ApplicationWindow footer]
    E --> H[left/right 置於 content 左右]
    F --> I[依 Client 寬高與尺寸屬性排版]
    G --> I
    H --> I
    I --> J[content 置中填滿剩餘空間]
```

### 7.3 `SendCmd` 執行

```mermaid
sequenceDiagram
    participant S as 主圖紙腳本
    participant M as SendCmd 巨集
    participant R as ViewRegionManager
    participant W as 目標區域 WADrawing
    S->>M: SENDCMD(Region, cmd1, cmd2, ...)
    M->>R: 解析 Region → 目標 WADrawing
    R-->>M: 目標實例 / 未載入錯誤
    loop 每條 cmd
        M->>M: 巨集前置 + 編譯為 generator
        M->>W: asyncRunScript(generator)
        W-->>M: Promise 完成
    end
    M-->>S: resolve / reject
```

---

## 8. 驗收與測試案例

| 編號 | 對應需求 | 測試案例 | 預期結果 |
|------|----------|----------|----------|
| TC-HFE-001 | FR-HFE-001/006 | 開啟未有區域目錄的舊專案 | 自動建立四個 `$xxx` 目錄 |
| TC-HFE-002 | FR-HFE-003 | 對 `$header` 執行刪除 | 被阻擋並提示 |
| TC-HFE-003 | FR-HFE-004/005 | 在 `$footer` 內按 Add | 僅能新增圖紙，不能新增目錄 |
| TC-HFE-004 | FR-HFE-007 | 改名 / 移動 `$left` | 被阻擋 |
| TC-HFE-005 | FR-HFE-011 | 於 `$header` 放 3 張圖紙 | header 下拉顯示 3 張 |
| TC-HFE-006 | FR-HFE-013/014 | 清空 `$right` 後查看屬性 | 顯示 Add；按下後建立並選取新圖紙 |
| TC-HFE-007 | FR-HFE-016 | 設定區域後重開 / 複製 / 匯出匯入 | 設定完整保留 |
| TC-HFE-008 | FR-HFE-019 | 造 A→B→A 區域循環 | 不崩潰，顯示佔位 |
| TC-HFE-009 | FR-HFE-030/031 | 調整視窗寬度、修改 headerHeight | 寬度同步、高度依設定 |
| TC-HFE-010 | FR-HFE-032/033 | 調整視窗高度、修改 leftWidth | 高度同步、寬度依設定 |
| TC-HFE-011 | FR-HFE-040~044 | View / Preview | header/footer/left/right 正確位置；Edit 不顯示 |
| TC-HFE-012 | FR-HFE-045/046 | 切換有 / 無區域設定的主圖紙 | 外框依設定即時變化 |
| TC-HFE-013 | FR-HFE-047 | 刪除被引用的區域圖紙後檢視 | 顯示佔位，不崩潰 |
| TC-HFE-014 | FR-HFE-050~054 | `SENDCMD(Header, 'SETVAL(...)')` | 命令於 header 環境執行 |
| TC-HFE-015 | FR-HFE-056 | Edit 模式下呼叫 `SENDCMD` | 明確錯誤，不崩潰 |
| TC-HFE-016 | FR-HFE-057 | 命令中使用 `GETWIDGET` / `$var` | 以目標區域解析 |
| TC-HFE-017 | FR-HFE-058 | 命令語法錯誤 | 記錄 log 並回報 |
| TC-HFE-018 | FR-HFE-060~062 | 與 Card Mode 同時建置 | 兩功能互不干擾，回歸通過 |

---

## 9. 與既有規劃（含 Card Mode）的關係

本功能為**獨立規劃**，不併入 Card Mode 的 SRS/SDS。兩者關係如下：

### 9.1 功能獨立

- Card Mode 改變「圖紙內 Widget 的排版方式」。
- 本功能改變「檢視畫面的外框結構（header/footer/left/right）」。
- 兩者可同時存在：Card Mode 圖紙可作為 content 主圖紙，也可作為區域圖紙（依一般圖紙載入）。

### 9.2 僅共用「檔案修改點」

若兩功能同一時間實作，可能同時修改以下檔案，需以獨立區塊合併：

| 共用檔案 | 本功能用途 | 與 Card Mode 的隔離方式 |
|----------|------------|--------------------------|
| `Common/Define.qml` | 新增區域目錄常數、區域列舉 | 各自新增 enum/list，不覆寫 |
| `ui/component/widgets/WADrawing.qml` | 新增區域屬性 | 各自新增 property 區塊 |
| `ui/global/waobjectProperties.js` | 新增 `regions` group 屬性 | Card 用其原 group；本功能用 `regions` |
| `ui/global/waobjectJson.js` | 序列化（由屬性註冊驅動，通常無需改） | 皆走既有屬性驅動序列化 |
| `main.qml` | header/footer/left/right shell | Card 通常不直接改 main.qml |
| `ui/page/Editor/module/BaseEditor.qml` | 區域載入 / 模式切換 | 各自在 openModeHandler 分支 |
| `ui/page/Editor/module/content/ViewerContent.qml` | 區域外框 / 載入時機 | Card 改排版；本功能改外層 shell，彼此分層 |
| `Common/WAJavaScriptManager.qml` | `SendCmd` 命令編譯 / 列舉注入 | 只新增 prelude 內容，不動 Card |
| `ui/component/widgets/BaseWidget.qml` | 重用 `asyncRunScript` | 不修改，僅呼叫 |
| `Common/macro/widget.js` | 新增 `SENDCMD` 巨集 | 只新增 metadata 與函式 |

### 9.3 合併順序建議

1. 先合併 `Define` 常數 / 列舉（無衝突）。
2. 再合併 `WADrawing` 與 `waobjectProperties` 的屬性區塊。
3. 最後合併 `main.qml` / `BaseEditor` / `ViewerContent` 的顯示層。

---

## 10. 可回溯性（Traceability）

| 需求 | SDS 章節 | 主要檔案 |
|------|----------|----------|
| FR-HFE-001~009 | SDS §3.2 | `Common/Define.qml`、`ui/page/Editor/component/dialog/FileManagementDialog.qml`、`Common/PathManager.qml`、`Common/Api/path.js` |
| FR-HFE-010~021 | SDS §3.3、§3.4 | `ui/component/widgets/WADrawing.qml`、`ui/global/waobjectProperties.js`、`ui/page/Editor/module/right/Properties.qml` |
| FR-HFE-030~037 | SDS §3.6 | `main.qml`、`ViewerRegionShell.qml`、`ViewRegionManager.qml` |
| FR-HFE-040~049 | SDS §3.5 | `main.qml`、`ui/page/Editor/module/BaseEditor.qml`、`ViewerContent.qml` |
| FR-HFE-050~059 | SDS §3.7 | `Common/macro/widget.js`、`Common/Define.qml`、`Common/WAJavaScriptManager.qml`、`BaseWidget.qml`、`ui/component/widgets/WADrawing.qml` |
| FR-HFE-060~062 | SDS §9 | 見 §9.2 共用檔案清單 |
| NFR-HFE-001~012 | SDS §8、§10 | 全體 |
