# SRS-10 備份與還原功能規劃（Backup & Restore）

> 文件狀態：規劃中（Proposal）
> 影響專案：`wax_nginx_ingress`（system control）、`wax_runtime_proxy`、`wax_metadata-service`、`wax_opcua_agent`、`wxalarmagent`、PostgreSQL
> 相關文件：SRS-05（NFR-REL-009）、SRS-03（FR-CLI-010、FR-RT-016、FR-RT-025）、SDS-02 §3.3、SDS-05 §4、SDS-10 §8、SDS-07 §3.18
> 設計文件：[Backup_Restore_SDS.md](Backup_Restore_SDS.md)（SDS-17）

---

## 1. 文件目的

本文件規劃 EdgeView 地端系統的**資料庫備份（Dump）**與**還原（Restore）**功能，涵蓋功能需求、非功能需求、執行流程、系統整合點、排他鎖、完整性保證、HTTP 二進位傳輸與 WebSocket 通知機制。

主要目標：

1. 在 `wax_nginx_ingress` 的 **system control** 下新增 **基礎備份（base backup）** 功能，Linux 與 Windows 統一採用 PostgreSQL 實體備份工具，並確保備份檔案無損毀（integrity）：
   - 兩平台：**pg_basebackup**（base backup）＋ **pg_verifybackup** 校驗。
   - 不啟用持續 WAL 封存（不設定 `archive_mode`/`archive_command`，不維護 WAL 封存目錄）；`pg_basebackup -X stream` 僅附帶該次 base backup 一致性所需 WAL。
2. 新增 **還原（restore）** 功能，採單一 **full restore**（還原至該份備份完成時間點）；不提供 PITR（時間點還原）：
   - 還原前，透過 `wax_runtime_proxy` 的 WebSocket 通知 **View mode** 的 client 需要還原，client 顯示**內建 QML 維修頁面（maintenance page）**（不依賴 nginx）。
   - `wax_nginx_ingress` 停止所有服務（含 nginx）。
   - 停止 PostgreSQL。
   - 將 dump 資料覆蓋 PostgreSQL data directory（兩平台皆先保留 `data_directory.bak.<ts>` 再以驗證後的 base backup 整目錄替換）。
   - 備份與還原皆透過 **HTTP 傳出/匯入 PostgreSQL data 的 binary 資料**（單一大檔）。
   - 還原成功後：啟動 PostgreSQL → 啟動其他服務 → WebSocket 通知 client 恢復之前的畫面。
3. 新增 **定期自動完整備份**：可設定備份間隔（例如每小時或每日），由 system control 排程器自動執行一次完整的 base backup，不需持續記錄 WAL。
4. 備份與還原皆需加上 **exclusive lock**（排他鎖）。

---

## 2. 範圍與名詞

### 2.1 名詞

| 名詞 | 說明 |
|------|------|
| Dump / 備份 | 由 pg_basebackup 產生的一致性資料庫基礎備份，存放於本地檔案系統（每份一個目錄），輸出為 PostgreSQL data directory 的 binary 資料集。 |
| Restore / 還原 | 將備份 binary 資料覆蓋回 PostgreSQL data directory，並重新啟動服務的程序（僅 full restore）。 |
| pg_basebackup | PostgreSQL 內建的基礎備份工具（Linux/Windows 皆使用），產生 base backup、`backup_manifest` 與該次備份所需 WAL。 |
| pg_verifybackup | PostgreSQL 的備份完整性校驗工具（Linux/Windows 皆使用），依 `backup_manifest` 驗證 base backup 檔案。 |
| 排程備份（Scheduled backup） | system control 依設定間隔（例如每小時或每日）自動觸發的完整 base backup，與手動備份共用同一流程與排他鎖。 |
| system control | `wax_nginx_ingress` 的服務管理模組（對外 `/system/`，loopback `system:28888`），負責服務監督、啟動/停止與本功能編排。 |
| Exclusive lock（排他鎖） | 確保同一時間僅允許一個備份或還原作業進行，且期間排斥其他維運操作（含備份、還原、匯入匯出）。 |
| View mode | Client 的檢視模式（Viewer）；本功能只通知 View mode 的 client，Designer 不在通知範圍。 |
| Maintenance page（維修頁面） | Client 內建的 QML 阻斷式畫面，還原期間本地顯示，不依賴 nginx/後端。 |
| Binary 傳輸 | 透過 HTTP 將 PostgreSQL data 的 binary 資料上傳（匯入）或下載（匯出）。 |
| 備份識別碼（Backup ID） | 每份備份的唯一 id，即其備份目錄名稱；API 以 id 取得備份。 |
| FS manifest（索引） | 本地檔案系統上的 JSON 索引（`backup/index.json`），記錄 id、日期、版本、checksum、大小、狀態、觸發來源等。 |

### 2.2 範圍內

- 地端部署（xnginx 模式，Linux 與 Windows）的 PostgreSQL 完整資料（`waxconfig`、`waxalarm`、`waxlog`、Session）。
- 基礎備份（full/base backup）的手動觸發、**定期排程觸發**、執行、完整性驗證與 binary 匯出。
- 兩平台統一使用 pg_basebackup + pg_verifybackup（Linux/Windows）。
- 備份存放於本地檔案系統（每份一個目錄，目錄名稱即備份 id），索引採用 FS manifest。
- 還原的觸發、通知、停服務、覆蓋資料、啟動與通知恢復。
- 排他鎖與並行控制。
- 與 Runtime Proxy WebSocket、xnginx 服務監督、PostgreSQL 生命週期的整合。

### 2.3 範圍外（本階段）

- 持續 WAL 封存（`archive_mode`/`archive_command`/archive helper）與 PITR（時間點還原）。
- 雲端 EdgeHub（K8s Ingress）模式的備份/還原。
- Designer 模式的還原通知。
- 多副本/叢集（PgBouncer、replication）的備份策略。
- 個別專案匯入匯出（既有 FR-META-041 的 object/project export 不變）。

---

## 3. 需求總覽

| 類別 | 編號範圍 | 說明 |
|------|----------|------|
| 功能需求（備份） | FR-BR-001 ~ FR-BR-010、FR-BR-022 ~ FR-BR-024 | 基礎備份、備份工具、完整性、定期自動備份、binary 匯出、排他鎖 |
| 功能需求（還原） | FR-BR-011 ~ FR-BR-021 | 通知、維修頁面、停服務、覆蓋、binary 匯入、啟動、通知恢復、排他鎖 |
| 非功能需求 | NFR-BR-001 ~ NFR-BR-013 | 可靠度、一致性、平台相容、安全、可觀測、效能 |

優先級：**Must**（必要）、**Should**（建議）、**Could**（選項）。

---

## 4. 功能需求

### 4.1 備份（Dump）

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-BR-001 | 備份入口 | Must | 在 `wax_nginx_ingress` system control 提供「備份（dump）」操作，供維運人員手動觸發；排程器亦透過同一備份流程觸發。 | `/system` 介面可觸發備份；API 亦可呼叫；排程可自動觸發。 |
| FR-BR-002 | 基礎備份執行 | Must | 執行一致性**基礎備份（full/base backup）**，範圍涵蓋 `waxconfig`/`waxalarm`/`waxlog`，非 `pg_dump`。**Linux 與 Windows 統一使用 pg_basebackup**（`--manifest-checksums=SHA256`、`-X stream`）。`-X stream` 僅附帶該次備份一致性所需 WAL，不啟用持續 WAL 封存。不含 incremental/differential。 | 兩平台皆產生 base backup 與 `backup_manifest`；工具與平台可於 log/manifest 追溯。 |
| FR-BR-003 | 備份完整性 | Must | 備份完成後執行 `pg_verifybackup`（依 `backup_manifest`）校驗，並驗證打包檔 SHA-256，確保產出無損毀；失敗則標記為失敗並不得列為可用備份。 | 校驗通過才回報備份成功；損毀或 manifest 不符時回報失敗。 |
| FR-BR-004 | Binary 匯出 | Must | 備份存放於本地檔案系統（每份一個目錄），以**備份 id（目錄名稱）**經 HTTP 下載（export）單一 binary 檔案給操作者；該檔由客戶自行保管，內含 base backup 與 `backup_manifest`。 | 可經 `/system/backup/download/:id` 取得單一完整檔；大小與 checksum 一致、可再匯入。 |
| FR-BR-005 | 備份一致性 | Must | 備份需在資料庫一致狀態下進行（兩平台皆由 pg_basebackup 保證 page-level consistency；僅包含該次備份所需 WAL）。 | 備份後可還原且資料一致。 |
| FR-BR-006 | 備份中不影響完整性 | Must | 備份期間不允許資料目錄被其他程序寫入/覆蓋（受排他鎖保護）。 | 併發備份/還原被拒；備份期間無外部變更。 |
| FR-BR-007 | 備份元資料 | Must | 備份索引以 **FS manifest**（本地 JSON）記錄：備份 id（目錄名稱）、日期、版本、平台/工具、備份起訖時間、`systemIdentifier`、觸發來源（手動/排程）、checksum、大小、操作者、結果。 | 可查詢備份清單（含日期/版本/平台/工具/checksum/觸發來源）。 |
| FR-BR-008 | 備份進度 | Should | 提供進度/狀態查詢（進行中、完成、失敗、百分比）。 | 可輪詢取得狀態。 |
| FR-BR-009 | 備份取消 | Could | 允許在備份進行中取消（受排他鎖解除）。 | 取消後回到可再備份狀態。 |
| FR-BR-010 | 備份保留 | Must | 系統本機最多保留 3 份成功備份（保留份數可由 yaml 設定），超過時自動刪除最舊的一份，避免佔用過多硬碟空間；失敗/取消的備份不列入保留數。 | 保留份數不超過設定值；最舊的備份自動清理。 |
| FR-BR-022 | 定期自動備份 | Must | 提供可設定的定期自動備份：依設定間隔（至少支援每小時、每日）自動執行一次完整 base backup；同一時間僅允許一個備份，與還原共用排他鎖；觸發來源記錄為 `schedule`。 | 可設定為每小時或每日自動產生完整備份；備份清單可區分手動/排程；重疊時不併發執行。 |
| FR-BR-023 | 排程設定與狀態 | Must | 以設定檔設定 `schedule.enabled`、`schedule.interval`（`hourly`/`daily`）與 `schedule.at_time`（daily 的執行時刻，本地時間）；可查詢下次排程時間與上次排程結果。 | 變更設定後可正確計算下次執行時間；重啟後排程仍生效。 |
| FR-BR-024 | 排程失敗處理 | Should | 排程備份失敗（含校驗失敗、工具異常、鎖忙碌）需記錄 log/告警；不影響 system control 運作；下一個排程週期仍會嘗試執行。 | 失敗可於 log/狀態查得；後續週期可正常備份。 |

### 4.2 還原（Restore）

| ID | 名稱 | 優先級 | 描述 | 驗收條件 |
|----|------|--------|------|----------|
| FR-BR-011 | 還原入口 | Must | 在 `wax_nginx_ingress` system control 提供「還原（restore）」操作，需上傳 binary 備份檔。 | `/system` 可觸發還原並上傳檔。 |
| FR-BR-012 | Binary 匯入 | Must | 還原所需的 PostgreSQL data 以**單一 binary 檔案**透過 HTTP 上傳（import/replace）。 | 可上傳單一完整檔並暫存；上傳檔內平台/工具資訊須與目標系統一致，不符時阻擋匯入。 |
| FR-BR-013 | 還原前通知 | Must | 還原前透過 `wax_runtime_proxy` WebSocket 通知 **View mode** 的 client。 | View mode client 收到進入維修通知；Designer 不受影響。 |
| FR-BR-014 | 維修頁面 | Must | 收到通知的 client 顯示**內建 QML 維修頁面**（不依賴後端/nginx），停止即時資料與操作。 | 還原期間 client 本機顯示維修頁面且不可操作。 |
| FR-BR-015 | 停止服務 | Must | `wax_nginx_ingress` 停止所有服務（Metadata、Runtime、OPC UA Agent/History、Alarm Agent 與 nginx）；維修頁面由 client 內建 QML 提供，不需保留 nginx。 | 還原前所有服務（含 nginx）已停止。 |
| FR-BR-016 | 停止 PostgreSQL | Must | 停止 PostgreSQL 服務，確保資料目錄可被覆蓋。 | 還原前 PostgreSQL 已停止（`pg_ctl stop`）。 |
| FR-BR-017 | 覆蓋資料目錄 | Must | 將匯入的 dump 資料覆蓋 PostgreSQL data directory。兩平台皆先保留 `data_directory.bak.<ts>`，再將 `pg_verifybackup` 驗證通過的 base backup 整目錄替換至 data_directory。 | 資料目錄被正確覆蓋；`pg_verifybackup` 通過；失敗可回滾至原目錄。 |
| FR-BR-018 | 還原後啟動 | Must | 還原成功後依序啟動 PostgreSQL → 其他服務。 | PostgreSQL 先啟動並通過健康檢查，再啟動其他服務。 |
| FR-BR-019 | 恢復通知 | Must | 還原成功後以 WebSocket 通知 client 恢復之前的畫面。 | View mode client 離開維修頁面並回復原畫面。 |
| FR-BR-020 | 還原失敗回復 | Should | 還原失敗時保留原始資料目錄備份並可回滾，且通知 client 維修結束（失敗原因）。 | 失敗可回復；client 得到明確原因。 |
| FR-BR-021 | 還原排他鎖 | Must | 還原全程持有排他鎖，排斥其他備份/還原/維運操作（含排程備份）。 | 併發還原被拒。 |

---

## 5. 非功能需求

| ID | 面向 | 需求 | 目標 |
|----|------|------|------|
| NFR-BR-001 | 一致性 | 備份/還原需以 page-level consistency 保證，不得產生 torn page 或半寫入；兩平台皆由 pg_basebackup/pg_verifybackup 保證。 | `pg_verifybackup` 校驗通過。 |
| NFR-BR-002 | 完整性 | 備份產出與還原前皆驗證 checksum，確保無損毀；以 `backup_manifest`（`--manifest-checksums=SHA256`）搭配 `pg_verifybackup`，並附單檔 SHA-256。 | 校驗失敗即中止，不列為可用備份、不啟動 DB。 |
| NFR-BR-003 | 排他 | 備份與還原共用單一 exclusive lock；以跨行程 FS 鎖為主（Windows 以 `LockFileEx`/排他建立），PostgreSQL advisory lock 為輔。 | 併發操作回傳忙碌錯誤。 |
| NFR-BR-004 | 可靠 | 還原中任何步驟失敗須可回復或明確中止，不留下不一致狀態；兩平台皆以目錄替換與 `data_directory.bak.<ts>` 回滾。 | 失敗後系統可重啟至前狀態。 |
| NFR-BR-005 | 安全 | 備份/還原操作需登入與授權（管理員）；binary 傳輸需 TLS（經 xnginx HTTPS）；replication 憑證不得寫入 log。 | 未授權呼叫被拒；傳輸加密。 |
| NFR-BR-006 | 稽核 | 所有備份/還原操作寫入稽核日誌（含 checksum、操作者、觸發來源、結果）。 | 可查詢稽核紀錄。 |
| NFR-BR-007 | 可觀測 | 提供狀態、進度、錯誤訊息與 log（含排程觸發、下次排程時間、上次執行結果）。 | 可追蹤每個階段。 |
| NFR-BR-008 | 效能 | 備份/還原期間不拖垮其他（未受影響）服務；停止/啟動有逾時控制；整目錄替換需空間預檢。 | 操作有超時與明確狀態。 |
| NFR-BR-009 | 相容 | 還原資料與目前 PostgreSQL **major** 版本必須一致；備份檔的**平台/工具**必須與目標系統一致，禁止跨平台匯入；EdgeView 版本差異依政策提示或阻擋。 | PG major 或平台不符時阻擋（409）。 |
| NFR-BR-010 | 儲存 | 備份/還原皆為單一大檔，暫存於受控目錄；備份檔由客戶保管；還原需額外空間放原目錄回滾副本。 | 目錄容量受控；空間預檢不足時拒絕（507）。 |
| NFR-BR-011 | 通知可靠性 | WebSocket 通知需覆蓋已登入 View mode client；斷線者重連後仍顯示維修頁面。 | 還原期間重連 client 仍停留維修頁面。 |
| NFR-BR-012 | 保留 | 系統本機最多保留 3 份備份（份數可由 yaml 設定）；超過時自動清理最舊一份。 | 保留份數不超過設定值；硬碟空間受控。 |
| NFR-BR-013 | 排程可靠度 | 排程器需維持下次執行時間；重啟後可恢復排程；遇鎖忙碌或系統不在可備份狀態時略過該次並記錄，不影響服務；失敗不終止後續排程。 | 排程可持續運作；略過/失敗可查得。 |

---

## 6. 架構與整合點

### 6.1 元件責任

```mermaid
flowchart TB
    subgraph Op["維運人員"]
        UI[瀏覽器 / system UI]
    end

    subgraph Local["地端 EdgeView Server（Linux / Windows）"]
        NG["wax_nginx_ingress<br/>xnginx + system control :28888<br/>（含排程器）"]
        BT["BackupTool 抽象<br/>Linux/Windows: pg_basebackup + pg_verifybackup"]
        PG[(PostgreSQL<br/>waxconfig/waxalarm/waxlog)]
        RP["wax_runtime_proxy :28884<br/>WebSocket Hub"]
        META["wax_metadata-service :28883"]
        AG["wax_opcua_agent / wxalarmagent"]
    end

    subgraph Client["View mode Client"]
        V[Viewer]
    end

    UI -->|HTTPS /system| NG
    NG -->|編排/啟動停止| META
    NG -->|編排/啟動停止| RP
    NG -->|編排/啟動停止| AG
    NG -->|執行 backup/verify/restore| BT
    NG -->|stop/start| PG
    BT -->|page-level 備份/還原| PG
    RP -->|WebSocket 通知| V
    NG -->|binary export/import| UI
```

### 6.2 責任分界

| 元件 | 責任 | 不負責 |
|------|------|--------|
| `wax_nginx_ingress` system control | 備份/還原編排、排他鎖、**定期排程觸發**、HTTP binary 匯出/匯入、備份存放與 FS manifest 管理、服務與 PostgreSQL 停止/啟動 | 實際資料備份（交由平台工具） |
| BackupTool（Linux/Windows：pg_basebackup + pg_verifybackup） | 一致性基礎備份、校驗、還原/目錄替換 | HTTP 傳輸、服務編排、UI 通知 |
| `wax_runtime_proxy` | WebSocket 通知（進入/離開維修） | 備份/還原本身 |
| `wax_metadata-service` | 停/啟動受控；維護期間拒絕寫入 | 備份執行 |
| PostgreSQL | 資料來源/目標；提供 advisory lock | — |
| View mode Client | 接收通知、切換**內建 QML 維修頁面**/恢復畫面 | 後端資料操作 |

---

## 7. 排他鎖（Exclusive Lock）設計

### 7.1 設計

- **主鎖為跨行程 FS 鎖**（Linux：`flock`/`O_CREATE|O_EXCL`；Windows：`LockFileEx` 或排他建立），因還原期間 PostgreSQL 會停止，DB 連線鎖不可靠。
- **輔助鎖為 PostgreSQL advisory lock**（DB 可用時額外協調），DB 停機期間由 FS 鎖持續有效。
- `wax_nginx_ingress` system control 程序內另以 mutex 做進程內互斥。
- 鎖的取得為 **非阻塞（try lock）**：無法取得時直接回傳「忙碌（operation in progress）」，而非排隊；排程觸發遇忙碌時略過該次並記錄。
- 備份與還原共用同一 lock key/file，彼此互斥；同時排斥既有匯入匯出（`/api/setting/export|import`）與維運操作。
- stale 偵測：檢查持有者 PID 是否存活與 startedAt 是否逾時；逾時且 PID 不存在則清除並記錄 warning。

### 7.2 鎖的生命週期

| 階段 | 動作 |
|------|------|
| 開始 | 取得 FS lock +（DB 可用時）advisory lock + 進程 mutex |
| 備份（手動或排程） | 全程持鎖；完成/失敗後釋放 |
| 還原 | 從通知、停服務、覆蓋、啟動到恢復通知全程持鎖 |
| 釋放 | 成功、失敗、取消、逾時皆釋放 |

### 7.3 並行行為

| 情境 | 行為 |
|------|------|
| 備份中再備份 | 回傳忙碌（409/busy）；排程則略過並記錄 |
| 備份中還原 | 回傳忙碌 |
| 還原中備份 | 回傳忙碌；排程則略過並記錄 |
| 還原中還原 | 回傳忙碌 |
| 備份/還原中匯入匯出 | 被拒 |

---

## 8. 備份流程

```mermaid
sequenceDiagram
    participant Op as 維運人員 / 排程器
    participant NG as system control
    participant L as Exclusive Lock
    participant BT as BackupTool<br/>(Linux/Windows: pg_basebackup)
    participant PG as PostgreSQL
    participant HTTP as HTTP(binary)

    Op->>NG: 觸發備份 /system/backup 或排程觸發
    NG->>L: try acquire lock
    alt lock 不可得
        NG-->>Op: busy（排程則略過並記錄）
    else lock 取得
        NG->>BT: backup（Linux/Windows: pg_basebackup --manifest-checksums=SHA256 -X stream）
        BT->>PG: 讀取資料目錄（線上一致性備份）
        BT-->>NG: base backup 完成（含 backup_manifest）
        NG->>BT: verify（pg_verifybackup）
        alt 校驗失敗
            NG-->>Op: 備份失敗（損毀/不完整）
        else 校驗通過
            NG->>HTTP: 打包單一大檔（base backup + backup_manifest）
            NG->>NG: 寫入 FS manifest（含觸發來源、起訖時間）
            Op->>NG: GET /system/backup/download/:id
            NG-->>Op: binary 下載（附 checksum）
            NG-->>Op: 備份成功（checksum）
        end
        NG->>L: release lock
    end
```

---

## 9. 還原流程

```mermaid
sequenceDiagram
    participant Op as 維運人員
    participant NG as system control
    participant L as Exclusive Lock
    participant RP as runtime_proxy
    participant V as View mode Client
    participant SV as 後端服務
    participant PG as PostgreSQL
    participant BT as BackupTool<br/>(Linux/Windows: pg_basebackup)

    Op->>NG: 觸發還原 + 上傳 binary /system/restore
    NG->>L: try acquire lock
    alt lock 不可得
        NG-->>Op: busy
    else lock 取得
        NG->>RP: 通知進入維修
        RP->>V: WebSocket {topic:maintenance, action:enter}
        V->>V: 顯示維修頁面
        V-->>RP: ack
        NG->>NG: 上傳驗證（SHA-256、平台/工具、PG major）
        NG->>SV: 停止所有服務（含 nginx）
        NG->>PG: 停止 PostgreSQL
        NG->>BT: 覆蓋資料目錄（先保留 data_directory.bak.<ts>，再以已驗證 base backup 整目錄替換）
        alt 覆蓋/校驗失敗
            NG->>PG: 還原失敗回復（保留原目錄）
            NG->>SV: 重啟服務
            NG->>RP: 通知維修結束（失敗）
            RP->>V: {action:exit, status:failed}
        else 覆蓋成功
            NG->>PG: 啟動 PostgreSQL（health check）
            NG->>SV: 啟動其他服務
            NG->>RP: 通知恢復
            RP->>V: WebSocket {topic:maintenance, action:exit}
            V->>V: 恢復之前的畫面
            NG-->>Op: 還原成功
        end
        NG->>L: release lock
    end
```

---

## 10. WebSocket 通知設計

### 10.1 新增 topic：`maintenance`

沿用 Runtime Proxy 的 topic/action 模型（SDS-05 §4），新增 `maintenance` topic，只針對 **View mode**（檢視模式）client 廣播。

| Topic | Action | 認證 | 方向 | 用途 |
|-------|--------|------|------|------|
| `maintenance` | `enter` | 是（登入） | Server → Client | 通知進入維修頁面（還原即將開始） |
| `maintenance` | `exit` | 是 | Server → Client | 通知還原完成/失敗，恢復畫面 |
| `maintenance` | `ack` | 是 | Client → Server | 回報已進入維修頁面（可選） |

### 10.2 訊息範例

進入維修：

```json
{
  "topic": "maintenance",
  "action": "enter",
  "error": 0,
  "reason": "restore in progress",
  "result": { "estimatedSeconds": 120 }
}
```

離開維修（成功/失敗）：

```json
{
  "topic": "maintenance",
  "action": "exit",
  "error": 0,
  "reason": "",
  "result": { "status": "success" }
}
```

### 10.3 規則

- 僅廣播給已登入（`AlreadyLogin()`）且為 View mode 的 client；Designer 不收。
- `enter` 後、`exit` 前，Runtime 對該 client 的其他 topic（`recorddata` 等）停止推送；重連的 client 在還原期間仍回 `enter`。
- 還原期間 Runtime 對 View mode client 的**讀取與寫入全部拒絕**（回 `-500` 或維修中錯誤）。
- `exit` 必須在服務與 PostgreSQL 皆恢復後才廣播。

---

## 11. HTTP Binary 傳輸介面

> 對外經 xnginx HTTPS（`/system/`）；system control 為實際處理端。備份/還原皆以**單一大檔**（base backup + `backup_manifest` 打包，例如 tar/zstd）傳輸，非逐行 SQL、非分塊/續傳。

| Method | Path | 用途 | 說明 |
|--------|------|------|------|
| POST | `/system/backup` | 手動觸發備份 | 回傳 task id；排他鎖不可得回 busy |
| GET | `/system/backup/list` | 列出備份 | 依 FS manifest 回傳 id、日期、版本、平台/工具、大小、checksum、觸發來源；另可附排程下次執行時間 |
| GET | `/system/backup/status/:id` | 查詢備份狀態/進度 | 進行中/完成/失敗/百分比（`id` 為 task id） |
| GET | `/system/backup/download/:id` | 下載備份 binary | `id` 為備份 id（目錄名稱）；附 checksum 標頭 |
| POST | `/system/restore` | 觸發還原（multipart 上傳 binary） | 上傳單一備份 binary；回傳 task id |
| GET | `/system/restore/status/:id` | 查詢還原狀態 | 各階段進度（含 verify/restore/starting） |
| POST | `/system/restore/cancel/:id` | 取消還原（僅覆蓋前） | Could |

> `id` 有兩種語意：`/status/:id` 的 `id` 是**作業編號（task id）**；`/download/:id` 的 `id` 是**備份 id（目錄名稱）**，兩者不同。

### 11.1 驗證與安全

- 皆需登入 + 管理員授權（`needAuth` + 角色檢查）。
- 傳輸採 HTTPS（TLS）；binary 檔附 SHA-256 checksum 供比對。
- 單一大檔上傳，需依備份大小設定 `client_max_body_size` 上限。
- 還原前檢查：manifest 的 `platform`/`tool` 須與目標系統一致（禁止跨平台匯入）；PostgreSQL major 須一致；`pg_verifybackup` 須通過。
- 備份/還原命令僅由設定與工具路徑產生，不拼接使用者輸入。

---

## 12. 設定與資料庫變更

### 12.1 `xnginx.yaml` / system control 設定

```yaml
backup:
  enabled: true
  tool: pg_basebackup                          # Linux/Windows 統一使用 pg_basebackup + pg_verifybackup
  postgresql_bin_path: /opt/advantech/webaccess/pgsql/bin  # Linux 預設；Windows 預設 C:\postgresql\postgresql\bin
  output: single_file                          # 單一大檔（tar/zstd，base backup + backup_manifest），由客戶保管
  keep_copies: 3                               # 本機最多保留備份份數（可設定）
  backup_dir: /var/lib/edgeview/backup         # 備份存放目錄；每份一個子目錄（目錄名稱即備份 id）
  manifest_path: /var/lib/edgeview/backup/index.json  # FS manifest（含平台/工具/觸發來源）
  data_directory: /var/lib/postgresql/data      # 依實際部署
  staging_path: /var/lib/edgeview/restore-staging
  verify_after_backup: true
  verify_before_restore: true
  keep_nginx_on_restore: false                  # 還原時連 nginx 一起停；維修頁面由內建 QML 提供
  service_timeout_ms: 60000                     # 停止/啟動逾時
  db_start_timeout_ms: 120000
  schedule:
    enabled: true                              # 是否啟用定期自動備份
    interval: daily                            # hourly | daily
    at_time: "02:00"                           # interval=daily 的執行時刻（本地時間）；hourly 於每小時整點執行
  pg_basebackup:                               # Linux/Windows 共用
    format: plain                              # 先 plain 驗證，再打包
    wal_method: stream                         # 僅附帶該次 base backup 所需 WAL，不持續封存
    manifest_checksums: SHA256
    replication_user: edgeview_repl
    passfile: /var/lib/edgeview/pgpass.conf    # Windows 例：C:\ProgramData\EdgeView\pgpass.conf
```

### 12.2 稽核

- 備份/還原操作寫入既有稽核日誌（Audit Log），記錄：操作、操作者、觸發來源（manual/schedule）、checksum、大小、起訖時間、結果、失敗原因。
- 對應 SDS-10 §8 與 NFR-REL-009，強化 CR 7.03（備份）與 CR 7.04（還原）。

### 12.3 備份索引（FS manifest）

備份 binary 存放於本地檔案系統（`backup_dir`，每份一個目錄），索引採用 **FS manifest**（`manifest_path` 的 JSON 檔），不存於 DB（避免還原覆蓋 DB 時連索引一併被抹除）。

```json
{
  "schemaVersion": 3,
  "backups": [
    {
      "id": "20261203_103000",
      "directory": "/var/lib/edgeview/backup/20261203_103000",
      "createdAt": "2026-12-03T10:30:00Z",
      "platform": "linux",
      "tool": "pg_basebackup",
      "backupType": "full",
      "trigger": "manual",
      "edgeviewVersion": "1.2.3",
      "postgresVersion": "16.4",
      "systemIdentifier": "745...",
      "backupStartTime": "2026-12-03T10:30:05Z",
      "backupStopTime": "2026-12-03T10:30:20Z",
      "checksum": "sha256:ab12...",
      "sizeBytes": 2147483648,
      "status": "completed",
      "operator": "admin"
    }
  ]
}
```

- `id` 即目錄名稱；`createdAt`/`edgeviewVersion` 記錄備份日期與版本。
- `platform`/`tool` 用於阻擋跨平台還原；`trigger` 區分 `manual`/`schedule`；`backupStartTime`/`backupStopTime`/`systemIdentifier` 記錄備份時中繼資料。
- `keep_copies` 超過上限時，刪除最舊的備份目錄並同步更新 manifest；失敗/取消的備份不列入保留數。

---

## 13. 安全

| 項目 | 設計 |
|------|------|
| 授權 | 備份/還原僅限管理員；system control API `needAuth`。 |
| 傳輸 | HTTPS（TLS），binary 不經明文 HTTP。 |
| 完整性 | SHA-256 checksum + `backup_manifest` + `pg_verifybackup`（Linux/Windows）；匯入前驗證。 |
| 排他 | 跨行程 FS 鎖（Windows `LockFileEx`）為主、advisory lock 為輔，防併發與競爭。 |
| 相容 | 還原前檢核 PostgreSQL major 與 manifest 的 `platform`/`tool`；禁止跨平台匯入。 |
| 參數安全 | 排程/備份/還原命令僅由設定與工具路徑產生，不拼接使用者輸入；備份 ID 僅允許安全字元。 |
| 稽核 | 操作全紀錄（含觸發來源）；不可被一般使用者觸發。 |
| 儲存 | 暫存/備份目錄權限最小化（Windows ACL 僅服務帳號）；備份檔不暴露於靜態目錄。 |
| 敏感資料 | binary 含加密設定/憑證（AES 加密於 DB），備份檔視為敏感，需保護存取；replication 密碼使用 `pgpass` 檔且不寫入 log。 |

---

## 14. 可觀測性

| 類別 | 內容 |
|------|------|
| Log | `backup started/verify/package/finish/failed`、`restore notify/stop db/verify/overwrite/start/finish/failed`、`schedule trigger/skip/fail/next`、`lock busy/stale`。 |
| 狀態 | task id + phase + progress（備份/通知/停服務/停 DB/驗證/覆蓋/啟動/通知恢復），含觸發來源與平台工具。 |
| 稽核 | 每次操作一筆，含 checksum、觸發來源與結果。 |
| 告警 | 備份校驗失敗、排程備份失敗、還原失敗、停/啟動逾時告警。 |

---

## 15. 驗收與測試計畫

| 類型 | 內容 |
|------|------|
| 平台矩陣 | Linux/Windows 皆使用 pg_basebackup + pg_verifybackup；各自完成備份→list→download→上傳→還原全鏈路。 |
| 功能 | 基礎備份成功、binary 可下載、checksum 正確；full restore 成功、畫面恢復。 |
| 完整性 | 兩平台 `pg_verifybackup` 通過；損毀檔/竄改 manifest 匯入被拒；還原後資料一致（行數/關鍵表比對）。 |
| 排程 | 設定每小時/每日可自動觸發完整備份；重啟後排程仍生效；與手動備份/還原重疊時不併發（略過並記錄）；排程失敗可觀測且下一週期仍執行；可查詢下次執行時間。 |
| 通知 | View mode client 收到 `enter`/`exit`；Designer 不收；重連仍維修頁面。 |
| 排他 | 併發備份/還原回 busy；還原中匯入匯出被拒；Linux/Windows 鎖檔行為。 |
| 異常 | 停 DB 失敗、覆蓋失敗、啟動逾時 → 回滾/明確失敗與通知。 |
| 效能 | 大量資料備份時間、整目錄替換與空間預檢、binary 傳輸、服務停/啟動時間。 |
| 安全 | 未授權被拒、TLS、跨平台匯入被拒、路徑/參數注入防護、稽核紀錄。 |

---

## 16. 風險與設計決策

### 16.1 決策

| 決策 | 選擇 | 理由 | 影響 |
|------|------|------|------|
| 備份工具 | Linux/Windows 統一：pg_basebackup + pg_verifybackup | PostgreSQL 內建、跨平台一致，減少外部相依 | 需 replication 設定 |
| 備份類型 | 僅 full/base backup | 符合需求、簡化驗證與封裝 | 不含 incremental/differential |
| 排程備份 | 可設定 `hourly`/`daily` 間隔，由 system control 觸發 | 免去持續 WAL 封存與 PITR 複雜度，仍可定期保全資料 | 僅能還原至最近一次備份完成點，RPO 取決於備份間隔 |
| 還原覆蓋 | 兩平台：停 DB → 保留 `.bak` → 目錄替換 → 啟動 | 避免寫入中覆蓋造成損毀、流程一致且可回滾 | 整目錄替換停機/RTO 較長，需空間預檢 |
| 傳輸 | HTTP 單一大檔（base backup + `backup_manifest`） | 簡單、由客戶保管單一檔案 | 需處理大檔與 checksum |
| 通知 | Runtime WS `maintenance` topic | 既有 Hub 廣播能力 | 需新增 topic/action 與 View mode 判斷 |
| 排他鎖 | 跨行程 FS 鎖（主）+ advisory lock（輔） | DB 停機期間仍有效 | Windows 需 LockFileEx；需 stale 偵測 |
| 停止 nginx | 還原期間連 nginx 一起停 | 維修頁面為 client 內建 QML，不依賴後端 | 停止後無法再經 nginx 查詢狀態，改由本地 QML 呈現 |
| 跨平台匯入 | 阻擋 | 兩平台資料目錄/路徑與環境不同，避免誤用 | 需 manifest 記錄 platform/tool |

### 16.2 主要風險

| 風險 | 影響 | 緩解 |
|------|------|------|
| 還原中斷造成資料目錄損毀 | 高 | 覆蓋前保留 `data_directory.bak.<ts>`；兩平台皆以 `pg_verifybackup` 先驗。 |
| 通知遺漏（client 斷線） | 中 | 還原期間重連回 `enter`；維修狀態由 server 端維持。 |
| 排他鎖依賴 DB 連線 | 中 | 停 DB 前先取鎖；以跨行程 FS 鎖為主，DB 不可連仍有效。 |
| 排程重疊或系統忙碌 | 中 | 共用排他鎖；鎖忙碌時略過該次並記錄，下一週期再執行。 |
| 排程備份失敗/磁碟不足 | 中 | 空間預檢、失敗告警、保留策略；失敗不更新可用備份。 |
| 大檔 HTTP 傳輸失敗 | 中 | checksum 驗證、重試；單一檔由客戶端重傳。 |
| 整目錄替換時間長/檔案鎖 | 中 | 停服務與 DB 後再替換目錄；空間預檢（含 `.bak`）；逾時與回滾。 |
| 停/啟動逾時 | 中 | 逾時控制與明確錯誤；保留 log 與回滾副本。 |
| 版本/平台不符還原 | 中 | 還原前檢查 PostgreSQL major、manifest platform/tool。 |

---

## 17. 追溯性

| 本文件需求 | 對應既有需求/設計 |
|------------|------------------|
| FR-BR-001~010、022~024 備份/排程 | NFR-REL-009（SRS-05）、SDS-10 §8、CR 7.03 |
| FR-BR-011~021 還原 | NFR-REL-001/004（SRS-05）、SDS-10 §8/§11、CR 7.04 |
| FR-BR-002/003 平台工具與完整性 | NFR-PORT-002（Server Linux/Windows）、SDS-10 §8 |
| FR-BR-013/014/019 WebSocket | FR-RT-016（systeminfo）、SDS-05 §4 |
| FR-BR-015/016/018 停/啟動 | FR-RT-025 優雅關閉、SDS-02 §3.3 xnginx 服務監督 |
| FR-BR-014 維修頁面 | FR-CLI-010 Session 逾時/鎖定畫面 |
| 稽核 | FR-META-042、NFR-AUD-001~005 |

---

## 18. 已確認決策

| 項目 | 決策 |
|------|------|
| 1. 備份範圍 | 涵蓋 `waxlog`（操作/稽核日誌），即 `waxconfig`/`waxalarm`/`waxlog` 完整備份。 |
| 2. 還原時 nginx | 可不保留（`keep_nginx_on_restore` 預設 `false`）；維修頁面使用 client 內建 QML 頁面，不需後端/nginx。 |
| 3. binary 傳輸 | 單一大檔（非分塊/續傳）。 |
| 4. 備份產物 | 產出為**單一檔案**（含 base backup 與 `backup_manifest`），由客戶自行保管；API 只負責匯出（export）與匯入（import/replace）。 |
| 5. 排程自動備份 | 納入本次規劃：可設定備份間隔（`hourly`/`daily`），由 system control 定期執行完整 base backup。 |
| 6. 通知對象 | 僅 View mode；不含 Designer。 |
| 7. 還原期間讀寫 | 全部拒絕（讀取與寫入皆拒絕）。 |
| 8. 備份保留 | 本機最多保留 3 份（`keep_copies` 可由 yaml 設定），超過自動刪除最舊一份，避免佔用硬碟空間。 |
| 9. 備份存放與索引 | binary 存放於本地檔案系統（每份一個目錄，目錄名稱即備份 id）；以 id 取得備份；索引採用 **FS manifest**，記錄日期/版本/checksum/大小/狀態、平台/工具與觸發來源。 |
| 10. 備份工具 | **Linux 與 Windows 統一使用 pg_basebackup + pg_verifybackup**；僅支援基礎備份（full/base）。 |
| 11. 不納入 PITR/WAL 封存 | 本階段不啟用持續 WAL 封存，不提供時間點還原；`-X stream` 僅帶該次備份一致性所需 WAL。 |
| 12. 還原模式 | 僅 full restore（還原至備份完成點），無 `mode`/`targetTime` 參數。 |
| 13. 跨平台匯入 | 阻擋（manifest `platform`/`tool` 必須與目標系統一致）。 |
| 14. 單檔封裝內容 | 內含 base backup 與 `backup_manifest`；不含持續封存 WAL，亦無 PITR 目標。 |
