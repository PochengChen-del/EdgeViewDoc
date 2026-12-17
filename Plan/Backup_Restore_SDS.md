# SDS-17 備份與還原設計（Backup & Restore Design）

> 文件狀態：設計中（Design）
> 對應需求：[Backup_Restore_SRS.md](Backup_Restore_SRS.md)（FR-BR-001~024、NFR-BR-001~013）
> 影響專案：`wax_nginx_ingress`（system control）、`wax_runtime_proxy`、`wax_metadata-service`、`wax_opcua_agent`、`wxalarmagent`、PostgreSQL、Client（QML）
> 平台策略：**Linux 與 Windows 統一使用 pg_basebackup + pg_verifybackup**
> 相關文件：SDS-02 §3.3（xnginx 服務監督）、SDS-05 §4（WebSocket Hub）、SDS-10 §8（備份與還原）、SDS-08（安全）

---

## 1. 設計目的與範圍

本文件描述 EdgeView 地端「基礎備份（base backup）」與「還原（restore）」功能的**軟體設計**，將 SRS-17 的需求落實為可實作的元件、介面、資料結構、流程與狀態機。

設計涵蓋：

1. `wax_nginx_ingress` system control 的備份/還原編排模組。
2. **統一備份工具抽象**：Linux/Windows 皆使用 pg_basebackup + pg_verifybackup。
3. 兩平台的完整性驗證。
4. `full restore`（僅還原至備份完成點）的編排。
5. 本地檔案系統的備份存放、FS manifest 索引、保留策略。
6. **可設定間隔的定期自動完整備份**（例如每小時、每日）。
7. HTTP 單一大檔的匯出/匯入。
8. `wax_runtime_proxy` WebSocket `maintenance` 通知與內部管理 API。
9. 排他鎖、服務/PostgreSQL 的停止與啟動編排、失敗回滾。
10. 與既有 xnginx 服務監督（watchdog）的整合。

> 本階段不啟用持續 WAL 封存（不設定 `archive_mode`/`archive_command`），不提供 PITR；`pg_basebackup -X stream` 僅附帶該次備份一致性所需 WAL。

---

## 2. 設計總覽

```mermaid
flowchart TB
    subgraph Op["維運人員（瀏覽器）"]
        UI[system UI / REST]
    end

    subgraph NG["wax_nginx_ingress（單一 Go 程序，常駐）"]
        API["HTTP Handler<br/>/system/backup/* /system/restore/*"]
        MGR["BackupManager / RestoreManager"]
        SCH["Scheduler<br/>hourly / daily"]
        LOCK["LockManager<br/>FS lock + advisory lock"]
        TOOL["BackupTool<br/>PgBaseBackupRunner<br/>(Linux/Windows)"]
        MAN["ManifestStore<br/>index.json"]
        PKG["PackageStore<br/>tar+zstd / sha256"]
        SVC["ServiceController<br/>（重用既有 supervisor）"]
        ST["MaintenanceStateStore<br/>maintenance.state"]
        SST["ScheduleStateStore<br/>schedule.state"]
        NOT["MaintenanceNotifier<br/>內部 HTTP client"]
    end

    subgraph RP["wax_runtime_proxy（還原期間部分時間存活）"]
        IAPI["內部管理 API<br/>/internal/maintenance"]
        HUB["SoHub<br/>maintenance topic"]
    end

    subgraph FS["本地檔案系統"]
        BD["backup_dir/&lt;id&gt;/backup.tar.zst"]
        MF["backup_dir/index.json"]
        SF["maintenance.state"]
        SSF["schedule.state"]
        STG["restore-staging/"]
    end

    subgraph SYS["系統"]
        PG[(PostgreSQL)]
        OTH["Metadata / OPC UA Agent / Alarm Agent"]
        NX["nginx"]
    end

    UI -->|HTTPS| API
    API --> MGR
    SCH --> MGR
    MGR --> LOCK
    MGR --> TOOL
    MGR --> MAN
    MGR --> PKG
    MGR --> SVC
    MGR --> ST
    SCH --> SST
    MGR --> NOT
    NOT -->|loopback HTTP| IAPI
    IAPI --> HUB
    HUB -->|WS| Client
    TOOL --> PG
    TOOL --> FS
    MAN --> MF
    PKG --> BD
    ST --> SF
    SST --> SSF
    MGR --> STG
    SVC --> PG
    SVC --> OTH
    SVC --> NX
```

### 2.1 關鍵設計決策

| 決策 | 設計 |
|------|------|
| 備份工具 | **Linux/Windows 統一**：使用 **pg_basebackup + pg_verifybackup**。以 `BackupTool` 介面抽象。 |
| 備份類型 | 僅支援 **full/base backup**；不含 incremental/differential。 |
| 定期自動備份 | system control 內建排程器，依設定間隔（`hourly`/`daily`）自動執行完整 base backup；不啟用持續 WAL 封存。 |
| 備份存放位置 | **本地檔案系統**；每份備份一個子目錄，目錄名即備份 id；binary 不放 DB。 |
| 索引 | **FS manifest**（`index.json`，schemaVersion 3），記錄 id/日期/版本/**平台/工具**/觸發來源/checksum/大小/狀態/備份起訖時間；避免還原覆蓋 DB 時一併遺失。 |
| 排他鎖 | **FS 鎖為主**（Linux flock / Windows LockFileEx，DB 停機期間仍有效），PostgreSQL advisory lock 為輔。排程與手動備份/還原共用同一鎖。 |
| 還原通知 | `wax_runtime_proxy` 新增 `maintenance` topic，透過 system control 的**內部 loopback API** 觸發。 |
| 服務監督 | 還原期間必須**抑制 watchdog 自動重啟**，否則停掉的服務會立刻被拉起。 |
| 維修頁面 | Client **內建 QML**，不依賴 nginx/後端。 |
| 還原方式（兩平台） | 解包並 `pg_verifybackup` 驗證後，停止 DB、保留 `data_directory.bak.<ts>`、整目錄替換至 base backup 內容；僅 full restore。 |
| 上傳限制 | 以設定 `max_upload_bytes`（0=不限制）為主，寫入 staging 前先做**可用磁碟空間預檢**（含原目錄回滾副本）。 |
| Mode 預設 | `SoClient.Mode` 缺省視為 `view`（fail-safe）；正常登入須明確帶 `mode`。 |
| 版本/平台相容 | **PostgreSQL major 必須一致（阻擋）**；manifest 的 `platform`/`tool` 必須與目標系統一致（**禁止跨平台匯入**）；EdgeView 版本差異警告/可設定阻擋，同 major 允許跨 minor/patch。 |
| 內部 token | 優先讀 `EDGEVIEW_INTERNAL_TOKEN`；未設定才以 `SESSION_SECRET` + HKDF（獨立 info）衍生。 |

---

## 3. 模組設計

### 3.1 `wax_nginx_ingress` — system control

建議新增 package `internal/backup`：

```text
internal/backup/
  manager.go       // 高階編排：Backup()/Restore() 流程與狀態機
  scheduler.go     // Scheduler：hourly/daily 排程、補跑、schedule.state、呼叫 BackupManager
  tool.go          // BackupTool 介面：Backup/Verify/Restore/Info
  pgbasebackup.go  // PgBaseBackupRunner（Linux/Windows）：pg_basebackup/pg_verifybackup、目錄替換
  lock.go          // LockManager：FS lock（flock/LockFileEx）+ advisory lock、stale 偵測
  manifest.go      // ManifestStore：index.json（schema v3）讀寫（atomic rename）
  package.go       // PackageStore：tar+zstd 打包/解包、sha256、平台封裝結構
  service.go       // ServiceController：停止/啟動服務、PostgreSQL、health check
  notify.go        // MaintenanceNotifier：呼叫 runtime proxy 內部 API
  state.go         // MaintenanceStateStore：maintenance.state
  handler.go       // HTTP handlers 與路由
  types.go         // 共用型別、錯誤碼、平台/觸發來源常數
```

#### 3.1.1 元件職責

| 元件 | 職責 |
|------|------|
| `BackupManager` | 執行備份：取鎖 → `pg_basebackup` base backup → `pg_verifybackup` → 打包 → 寫 manifest → 依 `keep_copies` 清理 → 支援下載。手動與排程共用同一流程，僅 `trigger` 不同。 |
| `RestoreManager` | 執行還原：取鎖 → 通知 enter → 停服務 → 停 DB → 匯入驗證（含平台/PG major）→ 目錄替換 → 起 DB/服務 → 通知 exit → 清理。 |
| `Scheduler` | 依 `schedule.enabled/interval/at_time` 計算下次執行時間；到時呼叫 `BackupManager`（`trigger=schedule`）；處理重啟補跑、鎖忙碌略過、schedule.state 更新；不與備份流程耦合。 |
| `BackupTool` | 備份工具介面：`Backup`、`Verify`、`Restore`、`Info`。 |
| `PgBaseBackupRunner`（Linux/Windows） | 呼叫 `<postgresql_bin_path>/pg_basebackup`（plain、`-X stream`、`--manifest-checksums=SHA256`）、`pg_verifybackup`、目錄替換還原。 |
| `LockManager` | 取得/釋放 FS 鎖與 advisory lock；非阻塞；stale 鎖偵測（跨平台 PID 檢查）。 |
| `ManifestStore` | 維護 `index.json`（schema v3）；以 temp file + `rename` 原子更新；併發以鎖保護。 |
| `PackageStore` | 將備份產物打包為 `backup.tar.zst`（base backup + `backup_manifest`）；解包到 staging；計算/比對 sha256。 |
| `ServiceController` | 透過既有 supervisor 停止/啟動服務；抑制/恢復 watchdog；`pg_ctl stop/start`；health check。 |
| `MaintenanceStateStore` | 寫入/讀取 `maintenance.state`（供 Runtime 於重連時判斷，含 restore 階段）。 |
| `MaintenanceNotifier` | 呼叫 runtime proxy `/internal/maintenance`（enter/exit），帶內部 token，重試。 |
| `ScheduleStateStore` | 讀寫 `schedule.state`（lastRunAt/lastResult/nextRunAt）；重啟後用於補跑判斷與狀態查詢。 |

### 3.2 `wax_runtime_proxy`

| 元件 | 職責 |
|------|------|
| `maintenance` topic handler | 新增 `maintenance` topic；`enter`/`exit` 由系統廣播，`ack` 由 client 回報。 |
| `SoClient.Mode` | 記錄 client 模式（`view`/`design`）；僅對 `view` 廣播維持通知。 |
| 內部管理 API | `POST /internal/maintenance`（loopback + 內部 token）；觸發 Hub 廣播並更新 in-memory 維護旗標。 |
| 維護狀態讀取 | WS 登入/連線時讀取 `maintenance.state`；若 `active=true` 直接回 `maintenance/enter`。 |
| 讀寫拒絕 | 維護旗標為 true 時，對 `view` client 的 `recorddata` 讀/寫一律回錯誤（見 §10）。 |

> 還原期間 Runtime 會被停止；因此維護狀態**不可只存在記憶體**，須落地於 `maintenance.state`，供重啟後與重連時判斷。

### 3.3 Client（QML）

- 新增內建 QML 維修頁面 `MaintenancePage.qml`（本地資源，不經後端）。
- `maintenance` WS controller：收到 `enter` → 切換維修頁面並記住「原畫面」；收到 `exit` → 返回原畫面。
- WS 重連後若收到 `enter`/登入回應為 maintenance，仍停留維修頁面。
- 管理端備份頁面顯示手動/排程備份歷史、下次排程時間與上次結果；還原僅提供上傳備份檔並確認（無 PITR/時間點選項）。

---

## 4. 儲存設計

### 4.1 目錄結構

```text
<backup_dir>/                          # 例：/var/lib/edgeview/backup；Windows：C:\ProgramData\EdgeView\backup
  index.json                           # FS manifest（schemaVersion 3）
  <id>/                                # 備份 id = 目錄名稱，例：20261203_103000
    backup.tar.zst                     # 單一大檔（base backup + backup_manifest 打包）
    meta.json                          # 該份備份的細節（與 manifest 同步）

<restore-staging>/                     # 上傳暫存與解包
  <task_id>.upload                     # 上傳中的檔
  <task_id>/                           # 解包後暫存
    package-layout: base/ + backup_manifest（Linux/Windows 相同）

<state_dir>/maintenance.state          # 維護狀態（供 Runtime 讀取）
<state_dir>/backup.lock                # 排他鎖檔
<state_dir>/schedule.state             # 排程狀態（last/next run；可重建）
```

### 4.2 FS manifest（`index.json`）

```json
{
  "schemaVersion": 3,
  "backups": [
    {
      "id": "20261203_103000",
      "directory": "/var/lib/edgeview/backup/20261203_103000",
      "packageFile": "backup.tar.zst",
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
      "operator": "admin",
      "operationId": "b1e2..."
    }
  ]
}
```

- `id`：格式 `YYYYMMDD_HHMMSS`，即目錄名稱，唯一；同一秒內之排程/手動衝突由鎖序列化。
- `status`：`in_progress` / `completed` / `failed`。
- `trigger`：`manual` / `schedule`；排程備份的 `operator` 可為 `scheduler`。
- `platform`：`linux` / `windows`；`tool`：`pg_basebackup`；還原前必須與目標系統一致。
- `backupStartTime`/`backupStopTime`/`systemIdentifier`/`postgresVersion` 供清單顯示與相容性判斷；不記錄 LSN/timeline/WAL 範圍/PITR 欄位。
- 寫入一律「temp + `os.Rename`」原子替換，避免半寫入。

### 4.3 保留策略

- 依 `keep_copies`（預設 3）由新到舊保留**成功**備份。
- 超出時：刪除最舊目錄（整個 `<id>/`）→ 更新 manifest。
- 清理須在持鎖下進行，且不得刪除 `in_progress` 的備份；`failed` 備份於失敗流程中清理或標記後移除，不列入保留數。
- 無 WAL 封存目錄，故不需 WAL 保留/清理。

### 4.4 打包格式

- `tar` + `zstd`：`backup.tar.zst`，單一大檔，由客戶保管。
- **Linux/Windows 相同**：內含 plain base backup、`backup_manifest` 及 `-X stream` 為該次備份一致性所附帶的 WAL（非持續封存）。
- 匯出時直接串流此檔；匯入時解包回 staging，以 `pg_verifybackup` 驗證後替換目錄。
- `sha256` 於打包完成後計算並寫入 manifest；下載以 header `X-Backup-Sha256` 提供。
- 封裝內附 `meta.json`（含 platform/tool/trigger/backupStartTime/backupStopTime/systemIdentifier/postgresVersion），匯入時優先核對。

---

## 5. 介面設計

### 5.1 對外 HTTP API（system control，經 xnginx `/system/`，`needAuth`）

| Method | Path | 說明 | 重點 |
|--------|------|------|------|
| POST | `/system/backup` | 手動觸發備份（async） | 取鎖失敗回 `409 busy`；成功回 `taskId`；`trigger=manual` |
| GET | `/system/backup/list` | 列出備份 | 讀 manifest；回 id/日期/版本/平台/工具/大小/checksum/status/trigger；亦可附排程 `nextRunAt`/`lastRun` |
| GET | `/system/backup/status/:taskId` | 查備份進度 | `id` 為 **task id** |
| GET | `/system/backup/download/:id` | 下載單一大檔 | `id` 為**備份 id（目錄名）**；`Content-Disposition` + checksum header |
| POST | `/system/restore` | 觸發還原（multipart 上傳） | 僅上傳單一備份 binary；先取鎖；上傳至 staging；回 `taskId` |
| GET | `/system/restore/status/:taskId` | 查還原進度 | 階段（verify/restore/starting）+ 百分比 + 結果 |
| POST | `/system/restore/cancel/:taskId` | 取消（僅覆蓋前） | 只在 `pre-check` 階段可取消 |

> 排程設定由 `xnginx.yaml` 的 `backup.schedule` 提供（見 §11）；變更設定後由 system control 重載/重啟套用並重算 `nextRunAt`。

#### 5.1.1 回應格式

沿用既有 `{error, reason, result}`：

```json
{ "error": 0, "reason": "", "result": { "taskId": "b1e2...", "id": "20261203_103000" } }
```

#### 5.1.2 下載串流

- 以 `http.ServeContent` 或 `io.Copy` 串流檔案，避免整檔載入記憶體。
- Header：`Content-Type: application/octet-stream`、`X-Backup-Sha256`、`Content-Length`。

#### 5.1.3 上傳

- `multipart/form-data`，單檔；以 `http.MaxBytesReader` 套用 `max_upload_bytes`（預設 `0`＝不限制，交由部署層／xnginx `client_max_body_size` 控管）。
- 不收 `mode`/`targetTime` 等 PITR 參數；還原固定為 full restore。
- **寫入 staging 前先做可用磁碟空間預檢**：需求空間 ≈ 上傳檔大小 × `disk_space_safety_factor`（預設 `2.5`，涵蓋解包與 `data_directory.bak.<ts>` 回滾備份；整目錄替換需額外容納原 data_directory）。空間不足直接拒絕（`BR-1007`），避免寫到一半撐爆磁碟。
- 邊收邊寫 staging 並計算 sha256；收完後比對 client 提供 checksum（可選）。
- 匯入檢查順序：SHA-256 → 解包/讀 `meta.json` → 平台/工具一致性（`BR-2008`）→ PostgreSQL major（`BR-2007`）→ `pg_verifybackup` 校驗，全數通過才停服務/替換。
- 不採固定小上限：備份為全庫實體 dump（含 `waxconfig`、`waxalarm`、`waxlog`），資料量因場域差異大，過小上限易誤殺合法大檔。

### 5.2 內部 API（system control → runtime proxy，loopback）

| Method | Path | 說明 |
|--------|------|------|
| POST | `/internal/maintenance` | body：`{ "action": "enter"\|"exit", "operationId": "...", "estimatedSeconds": 120 }` |

- 僅綁 `127.0.0.1`（loopback）；需 `X-Internal-Token`。
- **Token 來源優先序**：
  1. 獨立設定／環境變數 `EDGEVIEW_INTERNAL_TOKEN`（建議正式部署採用，便於輪替與權限隔離，不影響既有 session）。
  2. 未設定時，以 `SESSION_SECRET` 經 **HKDF** 衍生：使用獨立 info 字串 `edgeview-internal-maintenance-token`，不可與其他用途共用同一組金鑰材料。
- `enter`：Hub 對所有 `view` client 廣播 `maintenance/enter`，設定記憶體維護旗標。
- `exit`：廣播 `maintenance/exit`，清除旗標。

### 5.3 WebSocket `maintenance` 訊息

```json
{ "topic": "maintenance", "action": "enter", "error": 0, "reason": "restore in progress", "result": { "operationId": "b1e2...", "estimatedSeconds": 120 } }
```

```json
{ "topic": "maintenance", "action": "exit", "error": 0, "reason": "", "result": { "status": "success" } }
```

- 僅對 `SoClient.Mode == view` 發送；未提供 `Mode` 時**預設為 `view`**（fail-safe，避免還原期間誤放行）。
- 正常 Client 於 `Login` 明確帶入 `mode`（`view`/`design`）；僅舊版或異常連線才 fallback 至 `view`。
- 未登入連線不比對維護狀態（登入後才加入廣播集合）。

### 5.4 備份工具呼叫（Linux/Windows 相同：pg_basebackup + pg_verifybackup）

> 下列工具皆自 `postgresql_bin_path` 解析：Linux 預設 `/opt/advantech/webaccess/pgsql/bin`，Windows 預設 `C:\postgresql\postgresql\bin`。

| 動作 | 命令（示意） |
|------|--------------|
| 備份 | `pg_basebackup -D <staging/base> -Fp -X stream --manifest-checksums=SHA256 --checkpoint=fast --progress --verbose -h 127.0.0.1 -U edgeview_repl`（密碼經 `PGPASSFILE`） |
| 驗證 | `pg_verifybackup --manifest-path=<staging/base/backup_manifest> <staging/base>` |
| 還原 | 停止 DB → 保留 `data_directory.bak.<ts>` → 將已驗證 base backup 整目錄替換至 `data_directory` → 啟動 |

- 以 `exec.CommandContext(ctx, ...)` 執行，context 逾時控制；路徑含空白須正確引用，不使用 shell 字串拼接使用者輸入。
- stdout/stderr 寫入 log（去識別化；不記錄 replication 密碼），錯誤碼映射至 §10。
- `-X stream` 僅附帶該次 base backup 一致性所需 WAL；不設定 `archive_mode`、`archive_command`，不建立 `wal_archive`。
- **兩平台皆採整目錄替換**：無 delta 工具；停服務與 DB 後將驗證通過的 base backup 移入 `data_directory`（原目錄 rename 為 `data_directory.bak.<ts>`），保留 `.bak` 回滾副本（見 §6.4）。
- 還原後直接啟動 PostgreSQL，無 recovery 設定、promote 或 timeline 處理。

---

## 6. 流程設計

### 6.1 備份流程與狀態機

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Locking: POST /system/backup 或排程觸發
    Locking --> Busy: lock 不可得
    Busy --> [*]
    Locking --> Running: lock 取得
    Running --> Verifying: base backup 完成（Linux/Windows pg_basebackup）
    Verifying --> Failed: verify 失敗（pg_verifybackup）
    Verifying --> Packaging: verify 通過（封裝 base backup + backup_manifest）
    Packaging --> Completed: manifest 寫入 + 清理超量
    Running --> Failed: backup 失敗
    Failed --> Idle: 釋放鎖
    Completed --> Idle: 釋放鎖
```

要點：

- **備份不需停服務**（兩平台皆為線上實體備份）；僅取鎖避免與還原/匯入匯出衝突。
- 不需 `archive_mode=on` 或 WAL 持續封存；`-X stream` 僅用於單次一致性備份。
- 手動與排程備份共用同一流程；`trigger` 由呼叫端傳入並寫入 manifest。
- 產出目錄先寫 `<id>.tmp/`，完成後 `rename` 為 `<id>/`，避免清單出現半成品。
- 完成後計算 sha256、寫 manifest（schema v3，無 PITR 欄位）、依 `keep_copies` 清理成功備份。
- 排程觸發遇鎖忙碌時不建立 task，僅記錄 `schedule skip` 並等待下一週期。

### 6.2 還原流程與狀態機

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Locking: POST /system/restore（上傳）
    Locking --> Busy: lock 不可得
    Busy --> [*]
    Locking --> Notifying: lock 取得
    Notifying --> StoppingServices: enter 已廣播 + grace 到期
    StoppingServices --> StoppingDB: 服務已停
    StoppingDB --> VerifyingPkg: DB 已停
    VerifyingPkg --> Failed: checksum/verify/平台/PG major 失敗
    VerifyingPkg --> Restoring: 驗證通過
    Restoring --> StartingDB: restore 完成
    StartingDB --> StartingServices: DB healthy
    StartingServices --> NotifyingExit: 服務已起
    NotifyingExit --> Completed: exit 已廣播
    Failed --> Rollback: 還原失敗
    Rollback --> Idle: 回復原狀並通知失敗
    Completed --> Idle: 釋放鎖
```

詳細順序見 §6.3；失敗回滾見 §6.4。還原僅有 full restore，無模式參數與目標時間驗證。

### 6.3 服務停止/啟動順序

| 階段 | 動作 |
|------|------|
| 1 通知 | `POST /internal/maintenance {enter}`；等待 `grace_period_ms`（讓 client 顯示維修頁） |
| 2 停服務 | 抑制 watchdog → 停 Runtime → Metadata → OPC UA Agent/History → Alarm Agent → 停 nginx |
| 3 停 DB | `pg_ctl stop -m fast`，等待結束 |
| 4 還原 | 解包並驗證（`pg_verifybackup`）→ 建立 `data_directory.bak.<ts>` → 以已驗證 base backup 整目錄替換 `data_directory`（Linux/Windows 相同） |
| 5 起 DB | `pg_ctl start`；`pg_isready` 等到 healthy |
| 6 起服務 | Metadata → Runtime → OPC UA Agent/History → Alarm Agent → nginx；恢復 watchdog |
| 7 健康檢查 | 各服務 `/ping`、`/foo/serverTime` 等 |
| 8 通知 | `POST /internal/maintenance {exit}`；清除 `maintenance.state` |

> 停止順序：先對外（Runtime/nginx）後資料庫；啟動順序：先 DB 後服務、nginx 最後。watchdog 必須在停服務前抑制，起服務後恢復。

### 6.4 失敗回滾

- **覆蓋前失敗**（通知/停服務/停 DB/驗證/平台檢查）：不更動資料；重啟已停的服務；通知 `exit{failed}`。
- **覆蓋中/還原失敗**：還原前將 data_directory 以檔案快照或 rename 備份為 `data_directory.bak.<ts>`；失敗時還原該目錄並重啟。
- **目錄替換回滾（Linux/Windows）**：先 `rename data_directory → data_directory.bak.<ts>`，再將驗證後的 base backup 移入 `data_directory`；任何失敗以 rename 換回 `.bak`。需先停服務與 DB 以免檔案鎖（Linux/Windows 相同）。
- **啟動失敗**：保留 `data_directory.bak.<ts>` 與 log；通知 `exit{failed}`；提供人工處置。
- 全部失敗路徑皆**釋放鎖**、更新 manifest 狀態（若涉及備份）。

---

## 7. 排他鎖設計

```go
// 概念示意
type LockManager struct { /* ... */ }

// 1) FS 鎖（主）：跨行程、DB 停機仍有效
//    使用 O_CREATE|O_EXCL 或 OS flock（如 gofrs/flock）
//    內容：{ pid, operation, startedAt, operationId }
// 2) advisory lock（輔）：DB 可用時額外協調
//    SELECT pg_try_advisory_lock($key)
```

- **主鎖為 FS 鎖**：因還原期間 PostgreSQL 會被停止，advisory lock 所在連線會中斷而釋放；FS 鎖全程有效。
  - Linux：`flock`（`gofrs/flock`）或 `O_CREATE|O_EXCL`。
  - Windows：`LockFileEx`（`gofrs/flock` 支援）或排他建立；不依賴 POSIX flock 語意。
- advisory lock 僅在 DB 可用時作為輔助；DB 停機期間由 FS 鎖持續有效。
- 取得採**非阻塞**；不可得回 `BR-1001 busy`；排程觸發則略過並記錄。
- **stale 偵測**：鎖檔存在時檢查 `pid` 是否存活（Linux `/proc`/signal 0；Windows OpenProcess）與 `startedAt` 是否逾時；逾時且 pid 不存在則視為 stale 並清除（需記錄 warning）。
- 釋放：以 defer 保證成功/失敗/取消/逾時皆釋放。

---

## 8. 狀態與一致性

### 8.1 `maintenance.state`

```json
{
  "active": true,
  "phase": "restore",
  "operationId": "b1e2...",
  "startedAt": "2026-12-03T10:40:00Z",
  "reason": "restore in progress"
}
```

- system control 於通知 `enter` 前寫入 `active=true`；`exit` 後清除。
- `phase` 可為 `pre-check`/`stopping`/`restoring`/`starting`。
- Runtime 啟動時與 WS 登入時讀取；`active=true` 即回 `maintenance/enter`。

### 8.2 開機/重連恢復

- Runtime 重啟（還原後）會讀到尚未清除的 `maintenance.state`，新連線仍進維修頁。
- system control 待所有健康檢查通過才清除狀態並送 `exit`。
- 若 system control 異常重啟：啟動時若偵測到 `maintenance.state.active=true`，嘗試完成或回復（依 `phase`），避免卡在維修。

### 8.3 排程狀態（`schedule.state`）

```json
{
  "enabled": true,
  "interval": "daily",
  "atTime": "02:00",
  "nextRunAt": "2026-12-04T02:00:00+08:00",
  "lastRunAt": "2026-12-03T02:00:03+08:00",
  "lastResult": "completed",
  "lastBackupId": "20261203_020003"
}
```

- 排程時間以系統本地時區計算；`nextRunAt` 以 RFC3339（含時區）保存。
- system control 啟動時讀取 `schedule.state` 並與目前時間比較：
  - 若 `nextRunAt` 已過（停機期間錯過），且設定仍啟用：立即觸發一次補跑（`trigger=schedule`），成功/鎖忙碌後再計算下一次；只補跑一次，不追補多個週期。
  - 若狀態檔缺失或設定變更：依目前時間與設定重算 `nextRunAt`。
- 每次排程觸發前後更新 `lastRunAt`/`lastResult`/`nextRunAt`；狀態檔以 temp+rename 寫入。

---

## 9. 完整性驗證

| 階段 | 驗證 |
|------|------|
| 備份後（Linux/Windows） | `pg_verifybackup` 對 `backup_manifest` 驗證 + 打包檔 sha256 |
| 匯出 | 下載 header 附 `X-Backup-Sha256`，client 可比對 |
| 匯入 | 上傳完成後比對 sha256；解包後 `pg_verifybackup` 校驗（Linux/Windows 相同） |
| 還原前 | 平台/工具一致（`BR-2008`）、PostgreSQL major（`BR-2007`）、EdgeView 版本政策 |
| 還原後 | 起 DB 後關鍵表 `SELECT count(*)`/schema 檢查（可選） |

驗證失敗 → `BR-1004`（verify failed）或 `BR-1005`（checksum mismatch），中止並回滾；所有還原皆須通過驗證才啟動 DB。

### 9.1 版本/平台相容檢查

| 對象 | 規則 | 行為 |
|------|------|------|
| PostgreSQL | **major version 必須一致**（如 16.x vs 17.x） | 不一致直接**阻擋**（`BR-2007`）；實體 data_directory 跨 major 不相容，強行還原會導致 DB 無法啟動。 |
| 平台/工具 | manifest/`meta.json` 的 `platform` 與 `tool` 必須與目標系統一致（Linux/Windows 皆 `tool=pg_basebackup`） | 不一致直接**阻擋**（`BR-2008`）；平台資料目錄/路徑環境不同，禁止跨平台匯入。 |
| EdgeView / Schema | 比對 manifest `edgeviewVersion` 與目前版本 | **同 major 允許跨 minor/patch 還原**；不同時記錄告警並於 API/UI 提示確認。是否阻擋由 `edgeview_version_policy` 決定（`warn`／`block`，預設 `warn`）。 |

- 檢查以 manifest 的 `postgresVersion`/`edgeviewVersion`/`platform`/`tool` 為依據；缺少欄位時視為未知並阻擋（避免誤用）。
- PG major 與平台/工具的阻擋不可由設定放行，屬硬性限制；EdgeView 版本則保留維運在升級/降級情境下的彈性。

### 9.2 排程時間計算

- `interval=hourly`：下次執行時間為下一個整點（本地時區）。
- `interval=daily`：下次執行時間為下一個 `at_time`（本地時區；若今日時刻已過則為次日）。
- 排程觸發前先檢查 `enabled` 與設定是否變更；設定變更後重算 `nextRunAt`。
- 若排程觸發時排他鎖忙碌或系統處於還原中：記錄 `schedule skip`，不建立 task，安排下一週期。
- 排程備份失敗：更新 `lastResult=failed` 與 log/告警，仍計算下一次執行時間。

---

## 10. 錯誤處理與錯誤碼

| 代碼 | 名稱 | HTTP | 說明 |
|------|------|------|------|
| BR-1001 | busy | 409 | 排他鎖未取得（有作業進行中） |
| BR-1002 | invalidId | 400 | 備份 id/格式錯誤 |
| BR-1003 | notFound | 404 | 備份或檔案不存在 |
| BR-1004 | verifyFailed | 422 | `pg_verifybackup` 校驗失敗（Linux/Windows） |
| BR-1005 | checksumMismatch | 422 | sha256 不符 |
| BR-1006 | uploadTooLarge | 413 | 上傳超過上限 |
| BR-1007 | insufficientDiskSpace | 507 | staging／回滾備份可用空間不足（預檢失敗） |
| BR-1008 | invalidScheduleConfig | 400 | `schedule.interval`/`schedule.at_time` 格式錯誤 |
| BR-1009 | backupToolUnavailable | 500 | 備份工具缺失或版本不支援（pg_basebackup/pg_verifybackup） |
| BR-2001 | stopServiceFailed | 500 | 服務停止失敗 |
| BR-2002 | stopDbFailed | 500 | PostgreSQL 停止失敗 |
| BR-2003 | restoreFailed | 500 | 還原執行失敗（目錄替換／檔案複製） |
| BR-2004 | dbStartTimeout | 504 | DB 啟動逾時 |
| BR-2005 | startServiceFailed | 500 | 服務啟動失敗 |
| BR-2006 | notifyFailed | 502 | Runtime 通知失敗（enter/exit） |
| BR-2007 | unsupportedVersion | 409 | PostgreSQL major／EdgeView 版本不相容 |
| BR-2008 | platformMismatch | 409 | 備份平台/工具與目標系統不符（禁止跨平台匯入） |

- 維護期間 Runtime 對 `view` client 的資料請求回既有錯誤格式（`error != 0`，`reason=maintenance`）。

---

## 11. 設定設計

```yaml
backup:
  enabled: true
  platform: auto                               # auto：依 OS 判斷 linux|windows
  tool: pg_basebackup                          # Linux/Windows 統一使用 pg_basebackup + pg_verifybackup
  postgresql_bin_path: /opt/advantech/webaccess/pgsql/bin  # Linux 預設；Windows 預設 C:\postgresql\postgresql\bin
  output: single_file
  keep_copies: 3
  backup_dir: /var/lib/edgeview/backup         # Windows 例：C:\ProgramData\EdgeView\backup
  manifest_path: /var/lib/edgeview/backup/index.json
  state_dir: /var/lib/edgeview/state           # maintenance.state / backup.lock / schedule.state（Windows 例：C:\ProgramData\EdgeView\state）
  data_directory: /var/lib/postgresql/data     # Windows 例：C:\Program Files\PostgreSQL\16\data
  staging_path: /var/lib/edgeview/restore-staging
  max_upload_bytes: 0                          # 0=不限制；亦可由部署/xnginx client_max_body_size 控管
  disk_space_safety_factor: 2.5                # staging 預檢：需求空間 ≈ 上傳大小 × factor（另需容納原 data_directory）
  edgeview_version_policy: warn                # warn | block：EdgeView/schema 版本不一致時的處置
  verify_after_backup: true
  verify_before_restore: true
  keep_nginx_on_restore: false
  grace_period_ms: 10000                       # enter 後等 client 切換維修頁
  service_timeout_ms: 60000
  db_start_timeout_ms: 120000
  schedule:
    enabled: true                              # 是否啟用定期自動完整備份
    interval: daily                            # hourly | daily
    at_time: "02:00"                           # interval=daily 的執行時刻（本地時間）；hourly 於每小時整點執行
  pg_basebackup:                               # Linux/Windows 共用
    format: plain                              # 先 plain 驗證，再打包
    wal_method: stream                         # 僅附帶該次 base backup 所需 WAL，不持續封存
    manifest_checksums: SHA256
    checkpoint: fast
    replication_user: edgeview_repl
    passfile: /var/lib/edgeview/pgpass.conf    # Windows 例：C:\ProgramData\EdgeView\pgpass.conf
  internal:
    runtime_url: http://127.0.0.1:28884
    token: ${EDGEVIEW_INTERNAL_TOKEN}          # 優先使用獨立 Secret
    token_hkdf_info: edgeview-internal-maintenance-token  # 未設定 token 時由 SESSION_SECRET 衍生
```

- 內部 token：**優先** `EDGEVIEW_INTERNAL_TOKEN`；未設定才以 `SESSION_SECRET` + HKDF（獨立 info `edgeview-internal-maintenance-token`）衍生，避免與其他用途共用金鑰材料。
- `max_upload_bytes` 僅為安全上限，真正風險多為磁碟不足；`disk_space_safety_factor` 於寫 staging 前預檢（不足回 `BR-1007`）。
- 服務清單與啟停方式沿用既有 xnginx supervisor 設定，不另行硬編碼。
- PostgreSQL 工具目錄由 `postgresql_bin_path` 指定：Linux 預設 `/opt/advantech/webaccess/pgsql/bin`，Windows 預設 `C:\postgresql\postgresql\bin`；`pg_basebackup`、`pg_verifybackup`、`pg_ctl`、`pg_isready` 等皆以 `<postgresql_bin_path>/<tool>` 解析；目錄/工具缺失時回 `BR-1009`。
- 排程設定：`schedule.enabled` 關閉時不自動備份；`interval=hourly` 於每小時整點觸發；`interval=daily` 於本地時區 `at_time` 觸發；`at_time` 必須為 `HH:MM`（00:00~23:59），否則回 `BR-1008` 且不啟用排程。
- `schedule.state` 僅為排程中繼狀態，遺失可重算；不影響備份檔案與 manifest。
- replication 憑證放 `passfile`（限制 ACL），runner 以 `PGPASSFILE` 環境變數提供，不寫入 log。

---

## 12. 安全設計

| 面向 | 設計 |
|------|------|
| 授權 | 備份/還原 API 需管理員權限；system control 對外經 xnginx HTTPS。 |
| 傳輸 | 匯出/匯入皆 TLS；備份大檔以串流處理，限制上傳大小與錯誤回應不洩漏內部路徑。 |
| 完整性 | sha256 + `backup_manifest` + `pg_verifybackup`（Linux/Windows）；匯入前驗證。 |
| 路徑安全 | `id` 僅允許 `[0-9A-Za-z_-]`，避免路徑跳脫；下載以 id 查 manifest，不直接拼接使用者輸入；Windows 路徑驗證磁碟機/UNC 與保留字元。 |
| 憑證 | replication 密碼使用 `PGPASSFILE` 並限制檔案 ACL；不寫入 log/稽核。 |
| 檔案權限 | `backup_dir`/`state_dir`/`staging` 僅服務帳號可讀寫（Windows 以 ACL 限制）；不置於靜態目錄。 |
| 命令安全 | 工具路徑來自設定（`postgresql_bin_path`），不以 shell 拼接使用者輸入；`exec.CommandContext` 直接帶參數陣列。 |
| 稽核 | 操作寫入 Audit Log（操作者、id、checksum、觸發來源、結果）。 |
| 敏感資料 | 備份含加密設定/憑證，視為敏感；下載需授權。 |

---

## 13. 效能設計

- 備份為線上操作，不阻斷服務；僅與其他備份/還原/匯入匯出互斥。Linux/Windows 的 `pg_basebackup` 皆為線上基礎備份。
- 大檔下載/上傳串流處理，不整檔載入記憶體；sha256 邊傳邊算。
- 打包使用 tar + zstd 串流；`pg_basebackup --checkpoint=fast` 縮短備份一致性等待。
- 還原為整目錄替換（Linux/Windows）：空間需求約為 base backup 展開 + `data_directory.bak.<ts>`；`disk_space_safety_factor` 預檢需涵蓋；採同磁碟 rename 以降低搬移成本。
- 排程備份為背景非同步執行，不阻塞 HTTP/UI；遇排他鎖忙碌直接略過。

---

## 14. 併發與可靠性

- 單一 exclusive lock 貫穿備份（手動/排程）與還原，避免同時寫入/替換資料目錄。
- 排程器僅有一個 goroutine timer；每次觸發不重入，並以 lock 作第二道保護。
- 服務與 PostgreSQL 停止/啟動有 timeout 控制與狀態回報。
- manifest/schedule.state/maintenance.state 皆原子寫入。
- 失敗不留下損毀資料目錄：base backup 驗證後才替換，並保留 `.bak` 回滾。

---

## 15. 與既有系統整合

| 整合點 | 檔案/模組 | 說明 |
|------|-----------|------|
| system control API | `wax_nginx_ingress` 既有 HTTP router | 新增 `/system/backup*`、`/system/restore*`；沿用既有 auth/回應格式 |
| 服務監督 | 既有 nginx supervisor/watchdog | 還原前抑制、完成後恢復 |
| PostgreSQL 生命週期 | `internal/backup/service.go` | `pg_ctl` 由 `postgresql_bin_path` 解析 |
| Runtime Proxy 通知 | `wax_runtime_proxy` `/internal/maintenance` | loopback + internal token |
| Client 維修頁 | QML `MaintenancePage.qml` | 內建本地畫面，不依賴後端 |
| 排程器 | `internal/backup/scheduler.go` | 與 system control 同程序，使用 `schedule` 設定與 `schedule.state` |

---

## 16. 測試設計

| 類型 | 內容 |
|------|------|
| 單元 | lock 取得/stale（Linux/Windows）、manifest v3 原子寫入、sha256、ID 驗證、平台/工具相容檢查、排程時間計算（hourly/daily、at_time 邊界）、設定驗證 |
| 整合（Linux） | pg_basebackup→pg_verifybackup→打包→上傳→目錄替換→full restore（`pg_ctl`/`pg_isready`） |
| 整合（Windows） | pg_basebackup→pg_verifybackup→打包→上傳→目錄替換→full restore（`pg_ctl`/`pg_isready`） |
| 排程 | hourly/daily 自動觸發；重啟後 schedule.state 恢復；錯過排程補跑一次；鎖忙碌略過；排程失敗下一週期仍執行；停用排程不執行 |
| 相容 | 跨平台封裝（Linux↔Windows）匯入被拒（`BR-2008`）；PG major 不符被拒（`BR-2007`） |
| 併發 | 同時觸發 backup/restore 回 busy；排程與手動備份重疊不併發；Linux/Windows 檔案鎖/鎖檔行為 |
| 異常 | 停 DB 失敗、覆蓋失敗、verify 失敗、啟動逾時、checksum 不符 → 回滾與通知；目錄替換失敗回滾 `.bak`（Linux/Windows） |
| 效能 | 大檔串流記憶體占用、備份期間既有服務不受影響、整目錄替換時間與空間預檢 |
| 安全 | 未授權被拒、路徑跳脫、內部 token 驗證、ACL/pgpass 不落 log、備份/還原命令不經 shell 拼接 |

---

## 17. 追溯性（SRS → SDS）

| SRS 需求 | SDS 對應 |
|----------|----------|
| FR-BR-001~006（備份/完整性/匯出） | §3.1、§4、§6.1、§9、§5.4 |
| FR-BR-002/003（Linux/Windows pg_basebackup+pg_verifybackup） | §3.1、§5.4、§9 |
| FR-BR-007（FS manifest） | §4.2、§3.1 `ManifestStore` |
| FR-BR-010（保留 3 份） | §4.3、§11 |
| FR-BR-011~012（還原入口/匯入） | §5.1、§5.1.3 |
| FR-BR-013~014（通知/維修頁面） | §3.2、§3.3、§5.2、§5.3 |
| FR-BR-015~018（停/替換/啟動） | §6.3、§6.4、§5.4 |
| FR-BR-019/020（失敗回復/通知） | §6.4 |
| FR-BR-021（排他） | §7、§5.1 |
| FR-BR-022~024（定期自動備份/排程設定/失敗處理） | §3.1 `Scheduler`、§5.1、§6.1、§8.3、§9.2、§11、§16 |
| NFR-BR-001~013 | §8、§9、§11、§12、§13、§14 |

---

## 18. 已確認決策

| # | 項目 | 決策 | 落地位置 |
|---|------|------|----------|
| 1 | 還原覆蓋方式（Linux/Windows） | 採整目錄替換：保留 `data_directory.bak.<ts>` 作為回滾，再將已驗證 base backup 移入 `data_directory`；停服務與 DB 後執行以避開檔案鎖。 | §5.4、§6.3、§6.4 |
| 2 | 上傳大小上限 | 以設定 `max_upload_bytes` 固定上限為主（預設 `0`＝不限制，交由部署/xnginx `client_max_body_size` 控管），並於寫入 staging 前檢查可用磁碟（`disk_space_safety_factor`，預設 2.5x；另含原目錄回滾副本），不足回 `BR-1007`。 | §5.1.3、§10、§11 |
| 3 | `SoClient.Mode` 預設 | 未提供時預設 `view`（fail-safe）；正常 Client 於 `Login` 明確帶入 `mode`，僅舊版/異常連線 fallback 至 `view`。 | §3.2、§5.3 |
| 4 | 版本相容檢查 | PostgreSQL **major 必須一致（硬性阻擋，`BR-2007`）**；EdgeView/schema 版本差異時告警並提示確認，是否阻擋由 `edgeview_version_policy`（`warn`／`block`，預設 `warn`）決定，同 major 允許跨 minor/patch。 | §9.1、§10、§11 |
| 5 | 內部 token 來源 | 優先讀獨立設定/環境變數 `EDGEVIEW_INTERNAL_TOKEN`；未設定才由 `SESSION_SECRET` 以 HKDF（獨立 info `edgeview-internal-maintenance-token`）衍生。API 僅監聽 `127.0.0.1`。 | §5.2、§11、§12 |
| 6 | 平台工具統一 | Linux/Windows 統一使用 **pg_basebackup + pg_verifybackup**；以 `BackupTool` 抽象；僅支援 full/base backup。 | §3.1、§5.4、§16 |
| 7 | 還原目錄替換 | 驗證後保留 `data_directory.bak.<ts>` 再整目錄替換；停服務與 DB 後執行以避開檔案鎖（Linux/Windows 相同）。 | §5.4、§6.3、§6.4 |
| 8 | 排程自動備份 | system control 內建 Scheduler；以 `schedule.enabled/interval/hourly|daily/at_time` 設定；與手動備份共用排他鎖；支援重啟補跑一次、忙碌略過、失敗告警與下一週期重試。 | §3.1、§8.3、§9.2、§11、§16 |
| 9 | 不納入 PITR/WAL 封存 | 不啟用 `archive_mode`/`archive_command`，不維護 `wal_archive`；`pg_basebackup -X stream` 僅附帶該次備份一致性所需 WAL；還原僅 full restore。 | §1、§2.1、§5.4、§11 |
| 10 | 跨平台匯入 | **阻擋**（`BR-2008`）：manifest/`meta.json` 的 `platform`/`tool` 必須與目標系統一致。 | §9.1、§10、§11 |
| 11 | 單檔封裝內容 | 內含 base backup 與 `backup_manifest`（及該次備份所需 WAL）；封裝 `meta.json` 記錄 platform/tool/trigger/備份起訖時間/systemIdentifier。 | §4.4、§4.2、§5.4 |

### 18.1 決策理由摘要

1. **整目錄替換 vs 清空目錄**：先 `rename data_directory → data_directory.bak.<ts>`，再將已驗證 base backup 移入；不需先清空 data_directory，還原中斷或失敗可立即換回 `.bak`，避免原資料先行消失。`pg_verifybackup` 確保替換前檔案完整。
2. **上傳上限**：備份為全庫實體 dump，場域資料量差異大，寫死過小上限易誤殺合法大檔；實務最常出事的是磁碟空間（解包 + staging + 回滾備份），故以空間預檢補強。
3. **Mode 預設 `view`**：還原期間 DB 停機且資料會被覆蓋，未帶 mode 的 client 若被誤判為 `design` 而不切維修頁，將出現連線失敗/寫入報錯/畫面異常；預設 `view` 屬安全側。
4. **版本精細度**：PG 實體資料檔跨 major 不相容（必擋）；EdgeView 小版號/非破壞性 schema 差異在升級/降級情境下常需跨版本還原，故採「PG major 硬擋、EdgeView 可設定」兼顧安全與彈性。
5. **Token 來源**：獨立 Secret 便於輪替與權限隔離且不影響既有 session；HKDF fallback 降低初次部署設定負擔，但務必使用獨立 info 字串避免金鑰材料共用。
6. **平台工具統一**：Linux/Windows 皆採用 PostgreSQL 內建 `pg_basebackup` + `pg_verifybackup`，減少外部相依與兩套流程維護成本。
7. **整目錄替換**：兩平台皆採停止 DB 後保留 `.bak` 再替換，以一致性與可回滾優先；透過空間預檢與 rename 同磁碟替換降低風險與停機時間。
8. **定期自動備份取代持續 WAL/PITR**：需求僅需定期產出完整備份（例如每日或每小時），不要求任意時間點還原；以 system control 排程器定時執行完整 base backup，可避免 `archive_mode`、WAL 封存監控、鏈結驗證與 recovery/promote 的複雜度與故障面。
9. **排程補跑策略**：停機期間錯過的排程於啟動後補跑一次，避免長時間無備份；不追補多個週期，避免啟動時連續執行多份備份造成資源壓力。
10. **跨平台阻擋**：兩平台資料目錄與路徑環境不同（Linux vs Windows），manifest 記錄 `platform`/`tool` 並在匯入前阻擋，避免誤用造成不可預期結果。
