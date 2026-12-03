# SDS-17 Webhook 功能規劃

> 文件狀態：規劃中（Design Proposal）  
> 影響專案：`wax_metadata-service`、`wax_rutime_proxy`  
> 相關文件：SDS-02 系統架構、SDS-04 Metadata Service、SDS-05 Runtime Proxy、SDS-08 安全設計、SDS-11 設計決策與風險

## 1. 文件目的

本文件規劃 EdgeView 的 **Webhook 事件通知**機制，讓外部系統（SIEM、MES、ERP、告警平台、自動化流程等）能在下列事件發生時收到即時通知：

1. `wax_metadata-service` 新增 **Action Log**。
2. `wax_metadata-service` 新增 **Audit Log**。
3. `wax_rutime_proxy` 執行 **Record SQL Command / SQL 查詢**。

Webhook 由系統主動以 HTTP(S) POST 呼叫「已註冊的 API 端點」，並提供簽章、重試、過濾與可觀測性。

## 2. 範圍與名詞

| 名詞 | 說明 |
|------|------|
| Webhook Endpoint | 外部註冊的 HTTP(S) 接收端（URL + secret + 訂閱事件）。 |
| Event | 系統產生的一筆標準化事件（信封 + payload）。 |
| Dispatcher | 非同步事件派送器（佇列 + worker + 重試）。 |
| Registry | Webhook 端點註冊資料（靜態 config 或 DB 動態註冊）。 |
| Delivery | 一次對某 endpoint 的 HTTP 投遞嘗試。 |
| 簽章 | 以 endpoint secret 對 request body 做 HMAC-SHA256，供接收端驗證來源與完整性。 |

**不在本階段範圍**：Webhook 管理 UI、事件回放、雙向指令、gRPC 推播。Webhook 僅單向通知，不改變原始交易結果。

## 3. 需求

### 3.1 功能需求

| 編號 | 需求 |
|------|------|
| WR-01 | Metadata 成功寫入 Action Log 後發出 `metadata.actionlog.created` 事件。 |
| WR-02 | Metadata 成功寫入 Audit Log（同步/非同步）後發出 `metadata.auditlog.created` 事件。 |
| WR-03 | Runtime Proxy 執行 Record SQL（含 `SQLCommand`）後發出 `runtime.sql.executed` 事件，失敗可發 `runtime.sql.failed`。 |
| WR-04 | 支援多個 endpoint、每個 endpoint 可訂閱不同事件類型與過濾條件。 |
| WR-05 | 非同步派送，不得阻塞原始 API 交易或 SQL 執行。 |
| WR-06 | 支援 HMAC 簽章、時間戳與自訂 header。 |
| WR-07 | 支援失敗重試（指數退避）與逾時控制。 |
| WR-08 | 支援啟停、佇列上限與丟棄策略。 |
| WR-09 | Metadata 提供 Webhook 註冊 CRUD API；Runtime Proxy 可讀取同一份註冊資料。 |

### 3.2 非功能需求

| 面向 | 目標 |
|------|------|
| 延遲 | 正常情況事件於 1 秒內送出；不影響原交易 P99。 |
| 可靠度 | 至少一次（at-least-once）投遞；接收端以 `Event-Id` 去重。 |
| 吞吐 | 預設單服務 4 workers、佇列 1024；可設定。 |
| 安全 | 簽章驗證、TLS、敏感欄位遮罩、SSRF 防護。 |
| 可維護 | 派送邏輯與業務邏輯解耦，集中於獨立 package。 |

## 4. 整體架構

```mermaid
flowchart LR
    subgraph Metadata
        ALC[ActionLogController] --> ALW[ActionLog.Write]
        AUD[PersistAuditLog / WriteAuditLogSync] --> AUW[AuditLog.Write]
        ALW -.emit.-> MWD[Webhook Dispatcher]
        AUW -.emit.-> MWD
        MREG[(waxconfig.webhook)] --> MWD
    end

    subgraph RuntimeProxy
        RC[RecordController<br/>Preview / RunRecordCommand / QueryDataLog]
        WS[RecordDataPolling<br/>WS 查詢 / 寫值]
        RC -.emit.-> RWD[Webhook Dispatcher]
        WS -.emit.-> RWD
        MREG --> RWD
    end

    MWD -->|HTTP POST + HMAC| EXT1[外部 Webhook API]
    RWD -->|HTTP POST + HMAC| EXT2[外部 Webhook API]
```

設計要點：

- **單一出口**：每個服務內僅有一個 Dispatcher，所有事件經同一佇列，便於限流與觀測。
- **業務層掛鉤**：在「已取得完整業務上下文」的位置發事件（controller / application service），**不**在低階 SQL 管理器攔截所有 SQL，避免把內部 `waxconfig` 查詢也送出。
- **註冊共用**：註冊資料存於 `waxconfig.webhook`，Metadata 負責 CRUD，Runtime Proxy 週期性載入快取；`config.yaml` 可作為 bootstrap/fallback。

## 5. 事件模型

### 5.1 標準信封

所有事件共用信封，`data` 依事件類型不同：

```json
{
  "id": "3f1c9e0a-8b6d-4c2e-9f7a-1d2e3f4a5b6c",
  "type": "metadata.auditlog.created",
  "version": "1.0",
  "source": "metadata",
  "occurredAt": "2026-12-02T10:15:30.123Z",
  "projectId": 12,
  "data": { }
}
```

| 欄位 | 說明 |
|------|------|
| `id` | 事件唯一識別碼（UUID），接收端去重與追蹤用。 |
| `type` | 事件類型，見 5.2。 |
| `version` | payload 版本，利於日後演進。 |
| `source` | `metadata` 或 `runtime-proxy`。 |
| `occurredAt` | 事件發生時間（UTC，RFC3339 ms）。 |
| `projectId` | 專案 id（若適用，否則 0）。 |
| `data` | 事件內容。 |

### 5.2 事件類型

| type | 來源 | 觸發點 |
|------|------|--------|
| `metadata.actionlog.created` | Metadata | Action Log 寫入成功 |
| `metadata.auditlog.created` | Metadata | Audit Log 寫入成功 |
| `runtime.sql.executed` | Runtime Proxy | Record SQL 執行成功 |
| `runtime.sql.failed` | Runtime Proxy | Record SQL 執行失敗（可選，預設關閉） |

### 5.3 Action Log payload

```json
{
  "logId": 10231,
  "projectId": 12,
  "datetimeUTC": 1764666930123,
  "actionType": 3,
  "tagName": "Line1.Motor.Speed",
  "username": "operator01",
  "ip": "10.1.2.30",
  "paramJSON": { "value": 120 }
}
```

> `paramJSON` 由字串解析為 JSON 物件；解析失敗時以原字串傳遞。

### 5.4 Audit Log payload

沿用 `model/log/AuditLogModel.go` 的 `AuditLogDetail` 欄位：

```json
{
  "eventId": "b7e2...",
  "unixTsMs": 1764666930123,
  "projectId": 12,
  "categoryId": 3,
  "actionId": 42,
  "userId": 7,
  "userName": "admin",
  "userRoleId": 1,
  "clientHost": "10.1.2.30",
  "target": "Line1\\Motor",
  "changes": { "enabled": { "old": false, "new": true } },
  "statusId": 1,
  "reasonId": 0,
  "checksum": "9f86d0..."
}
```

### 5.5 SQL Executed payload

```json
{
  "recordId": 88,
  "recordName": "ProductionSummary",
  "projectId": 12,
  "source": "SQLServer",
  "driver": "sqlserver",
  "trigger": "runrecordcmd",
  "sql": "SELECT TOP 100 * FROM dbo.Production WHERE Line = @p1",
  "sqlHash": "sha256:ab12...",
  "paramCount": 1,
  "durationMs": 37,
  "rowCount": 100,
  "success": true,
  "error": "",
  "user": "operator01",
  "clientHost": "10.1.2.30"
}
```

`trigger` 列舉：

| trigger | 說明 |
|---------|------|
| `preview` | `/record/preview` |
| `runrecordcmd` | `/record/runrecordcmd`（SQLCommand） |
| `querydatalog` | `/record/querydatalog` |
| `ws_poll` | WebSocket Record 輪詢 |
| `write` | WebSocket 寫值 |

**敏感資料原則**：

- 預設**不傳送** SQL 參數值（只傳 `paramCount`）。
- `sql` 可設定 `includeSql: false` 或長度上限（例如 2 KB）與遮罩規則。
- Audit `changes` 與 Action `paramJSON` 需套用遮罩清單（password、token、secret、connection string）。

## 6. Webhook 註冊模型

### 6.1 來源優先序

1. **DB Registry**（`waxconfig.webhook`）— 主要來源，Metadata CRUD 管理，Runtime 週期載入。
2. **`config.yaml` 的 `webhook.endpoints`** — bootstrap/離線 fallback；與 DB 合併（DB 同 `name` 覆蓋）。

> 若 `webhook.registry.enabled=false`，僅使用 `config.yaml`。

### 6.2 資料表（`waxconfig`）

```sql
CREATE TABLE IF NOT EXISTS webhook (
    id            BIGSERIAL PRIMARY KEY,
    name          VARCHAR(128) NOT NULL,
    enabled       BOOLEAN      NOT NULL DEFAULT TRUE,
    url           TEXT         NOT NULL,
    events        JSONB        NOT NULL DEFAULT '[]'::jsonb,
    secret        VARCHAR(256) NOT NULL DEFAULT '',
    headers       JSONB        NOT NULL DEFAULT '{}'::jsonb,
    filter        JSONB        NOT NULL DEFAULT '{}'::jsonb,
    timeout_ms    INTEGER      NOT NULL DEFAULT 5000,
    max_retries   INTEGER      NOT NULL DEFAULT 3,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT uq_webhook_name UNIQUE (name)
);

CREATE INDEX IF NOT EXISTS idx_webhook_enabled ON webhook (enabled);
```

`filter` 範例：

```json
{
  "projectIds": [12, 13],
  "actionTypes": [1, 3],
  "auditCategories": [2, 3],
  "sources": ["SQLServer"],
  "triggers": ["runrecordcmd"],
  "minDurationMs": 0
}
```

空陣列或未設定代表不限制。

### 6.3 Metadata CRUD API

沿用現有 `routes.RegisterInstance().AddAction` 與 `needAuth=true`：

| Method | Path | 說明 |
|--------|------|------|
| GET | `/api/webhook` | 列出註冊（secret 不回傳，僅回 `hasSecret`）。 |
| POST | `/api/webhook` | 新增。 |
| PUT | `/api/webhook/:id` | 更新。 |
| DELETE | `/api/webhook/:id` | 刪除。 |
| POST | `/api/webhook/:id/test` | 發送測試事件 `webhook.test`。 |

- 所有變更透過 `app.PersistAuditLog(...)` 寫入稽核（新增 `AdCategorySystem` / 對應 action id）。
- URL 驗證：僅允許 `http`/`https`；`allowPrivateNetworks=false` 時拒絕 loopback/private/link-local。
- secret 以 write-only 方式處理；回應不揭露明文。

### 6.4 Runtime Proxy 載入

- 啟動時載入一次，之後每 `reloadIntervalSeconds`（預設 60s）重新查詢 `webhook WHERE enabled=true`。
- 以 `name` 為鍵做 atomic 快取替換，避免讀取中斷。
- DB 讀取失敗時沿用上一版快取並記錄 warning。

## 7. 傳遞機制（Dispatcher）

### 7.1 元件

```text
webhook/
  event.go       // 信封與各事件 payload 組裝
  registry.go    // config + DB 註冊載入與快取
  filter.go      // 事件/endpoint 比對
  signer.go      // HMAC 簽章
  dispatcher.go  // 佇列、worker、重試、關閉
  client.go      // 共用 HTTP client、SSRF 檢查
```

> 兩個服務各自內嵌一份（模組獨立、無共用 Go module）。內容保持同步，差異僅在「事件來源掛鉤」。

### 7.2 執行流程

```mermaid
sequenceDiagram
    participant Biz as 業務流程
    participant D as Dispatcher
    participant Q as Queue(chan)
    participant W as Worker
    participant R as Registry
    participant E as Endpoint

    Biz->>D: Emit(event)
    D->>D: 快速比對 endpoint（filter）
    D->>Q: 非阻塞 enqueue
    alt 佇列已滿
        D-->>Biz: drop + warning（不阻塞）
    end
    W->>Q: dequeue
    W->>R: 取得 endpoint 設定
    W->>E: POST + HMAC
    alt 2xx
        E-->>W: OK
    else 5xx/429/網路錯誤
        W->>W: 指數退避重試
    end
```

### 7.3 行為定義

| 項目 | 規則 |
|------|------|
| 非阻塞 | `Emit` 只做過濾與入列；佇列滿採 `select default` 丟棄並計數。 |
| 重試 | 僅網路錯誤、`5xx`、`429` 重試；`4xx`（除 429）視為永久失敗。 |
| 退避 | `retryBackoffMs * 2^n` + jitter；尊重 `Retry-After`。 |
| 逾時 | 每次嘗試 `timeoutMs`；整體不超過 `timeoutMs * (maxRetries+1)`。 |
| 順序 | 不保證跨事件順序；以 `occurredAt`/`id` 供接收端排序去重。 |
| 關閉 | `Close(ctx)` 停止入列，於 grace period 內排空佇列。 |
| 併發 | worker 數固定；每個 endpoint 可選併發上限（Phase 3）。 |

### 7.4 簽章與 headers

```http
POST /hooks/edgeview HTTP/1.1
Content-Type: application/json
X-EdgeView-Event: metadata.auditlog.created
X-EdgeView-Delivery: 3f1c9e0a-8b6d-4c2e-9f7a-1d2e3f4a5b6c
X-EdgeView-Timestamp: 1764666930
X-EdgeView-Signature: t=1764666930,v1=<hex hmac_sha256(secret, "1764666930."+rawBody)>
User-Agent: EdgeView-Webhook/1.0
```

接收端驗證建議：

1. 檢查 `X-EdgeView-Timestamp` 與本地時間差（例如 ±5 分鐘）。
2. 以 `secret` 重算 HMAC，常數時間比對。
3. 以 `X-EdgeView-Delivery` 去重。

## 8. Metadata 整合點

### 8.1 Action Log

**位置**：`wax_metadata-service/controller/log/ActionLogController.go:110-118`

```go
controller.app.WithActionLog(c, func(sqlmanager repository.ISQLManager) {
    ac := logModel.NewActionLog(sqlmanager)
    newLogID = ac.Write(data)
})

if newLogID > 0 {
    service.Webhook().EmitActionLog(c, newLogID, data)
}

c.JSON(200, gin.H{...})
```

- 事件於交易提交後發出（`WithActionLog` 回傳後）。
- 取得 `projId`、`username`、`ip`、`actionType`、`paramJSON`。
- 若寫入失敗（`newLogID <= 0`）不發事件。

### 8.2 Audit Log（非同步）

**位置**：`wax_metadata-service/service/app.go:547-566`（`PersistAuditLog`）

```go
go func() {
    defer recover()
    app.withRepoSilent(..., func(sm repository.ISQLManager) {
        _ = logmodel.NewAuditLog(sm).Write(payload)
        service.Webhook().EmitAuditLog(payload)
    })
}()
```

- 在既有 async goroutine 內、寫入後發出，維持非阻塞。
- 若需精確成功語意，可讓 `AuditLog.Write` 回傳 error（後續增強）。

### 8.3 Audit Log（同步）

**位置**：`wax_metadata-service/service/app.go:569-584`（`WriteAuditLogSync`）

```go
err := app.withRepoSync(dsn, app.auditLogSchema(), func(sm repository.ISQLManager) {
    out = logmodel.NewAuditLog(sm).Write(payload)
})
if err == nil {
    service.Webhook().EmitAuditLog(out)
}
return out, err
```

### 8.4 初始化與生命週期

- 於 `NewApplication`（`service/app.go:174`）建立 Dispatcher，掛入 `app.cancelFuncs`。
- 於 `app.Close()`（`service/app.go:273`）呼叫 `dispatcher.Close(ctx)` 排空佇列。
- 設定載入於 `config.InitConfig()`（`config/config.go:253`）新增 `viper.UnmarshalKey("webhook", ...)`。

## 9. Runtime Proxy 整合點

### 9.1 為何不掛在低階 SQLManager

`repository.SQLManager.ExecuteQueryMultiResult`（`repository/sqlmanager.go:254`）是所有外部查詢的共同底層，但同時包含 `waxconfig` 設定查詢與無業務上下文的語句。若在此攔截：

- 無法取得 `Record`、`Project`、`User`、`Trigger`。
- 會產生大量非預期事件。
- 難以過濾與遮罩。

因此採「**業務層掛鉤 + 共用 helper**」。

### 9.2 建議 helper

```go
type SQLExecInfo struct {
    RecordID   int
    RecordName string
    ProjectID  int
    Source     string
    Driver     string
    Trigger    string
    User       string
    ClientHost string
    SQL        string
    ParamCount int
    StartedAt  time.Time
}

func TrackSQLExec(info SQLExecInfo) func(err error, rowCount int)
```

`TrackSQLExec` 回傳 closure，於 `defer` 呼叫時計算耗時並 `Emit`。

### 9.3 REST 掛鉤點

| 端點 | 檔案/行 | trigger |
|------|---------|---------|
| `RunRecordCommand`（SQLCommand） | `controller/RecordController.go:422` | `runrecordcmd` |
| `Preview` | `controller/RecordController.go:297` | `preview` |
| `QueryDataLog` | `controller/RecordController.go:691` | `querydatalog` |

範例（`RunRecordCommand`，`controller/RecordController.go:480-491`）：

```go
service.WithDB(c, *rcData, func(sqlmanager repository.ISQLManager) {
    done := service.TrackSQLExec(service.SQLExecInfo{
        RecordID: rcData.ID, RecordName: rcData.Name, ProjectID: rcData.ProjID,
        Source: rcData.Source, Driver: sqlmanager.GetDriverName(),
        Trigger: "runrecordcmd", User: currentUser(c), ClientHost: c.ClientIP(),
        SQL: cmd,
    })
    res, err := service.DatabaseQueryData(sqlmanager, cmd, nil, make(map[string]service.DatabaseColumn))
    done(err, countRows(res))
    ...
})
```

### 9.4 WebSocket 掛鉤點（Phase 3）

| 行為 | 檔案/行 | trigger |
|------|---------|---------|
| Record 輪詢查詢 | `service/RecordDataPolling.go:905`（`RecordRegister.Query`）→ `:1075` | `ws_poll` |
| 寫值 | `service/RecordDataPolling.go:1279`（`UpdateValue`） | `write` |

WS 高頻輪詢預設**不**送 webhook，需以 endpoint `filter.triggers` 明確開啟並可加取樣。

### 9.5 初始化與生命週期

- 於 `NewApplication`（`service/app.go:104`）建立 Dispatcher。
- 於 `app.Close()`（`service/app.go:117`）排空關閉。
- 設定載入於 `config.InitConfig()`（`config/config.go:310`）。
- 註冊來源：啟動後啟動 registry reload goroutine（掛 `cancelFuncs`）。

## 10. 安全性

| 項目 | 設計 |
|------|------|
| 傳輸 | 預設要求 `https`；`http` 僅在 `allowInsecureHttp=true` 時允許（內網相容）。 |
| 簽章 | HMAC-SHA256 + timestamp；secret 每 endpoint 獨立。 |
| 重放 | 接收端檢查 timestamp 視窗；可加 `X-EdgeView-Delivery` 去重。 |
| SSRF | 解析 URL host，`allowPrivateNetworks=false` 時阻擋 loopback/private/link-local/metadata IP；DNS 解析後再檢查。 |
| 敏感資料 | SQL 參數預設不送；欄位遮罩清單（password/token/secret/connStr）；payload 大小上限。 |
| Secret 儲存 | DB 欄位加密或由環境變數注入（`${ENV_VAR}` 展開）；API 不回傳明文。 |
| 權限 | CRUD 需登入；變更寫 Audit Log。 |
| 濫用 | 佇列上限、每 endpoint 併發上限、可停用。 |

## 11. 可觀測性

**Log（klog）**

- 入列/丟棄：`webhook enqueue dropped event=<type> reason=queue_full`
- 投遞失敗：`webhook delivery failed endpoint=<name> attempt=<n> status=<code> err=<...>`
- 註冊載入：`webhook registry loaded count=<n>`

**Metrics（建議 Phase 3）**

| 指標 | 型別 | 標籤 |
|------|------|------|
| `webhook_enqueued_total` | counter | `event` |
| `webhook_dropped_total` | counter | `event`, `reason` |
| `webhook_delivery_total` | counter | `endpoint`, `status` |
| `webhook_delivery_duration_ms` | histogram | `endpoint` |
| `webhook_queue_depth` | gauge | — |

**Delivery Log（選用）**：`webhook_delivery` 表記錄每次投遞結果，供除錯與重放。建議 Phase 3，避免 Phase 1 增加 DB 負擔。

## 12. 設定與資料庫變更

### 12.1 `config.yaml`（兩個服務相同區塊）

```yaml
webhook:
  enabled: false
  queueSize: 1024
  workers: 4
  timeoutMs: 5000
  maxRetries: 3
  retryBackoffMs: 500
  allowPrivateNetworks: true
  allowInsecureHttp: false
  insecureSkipVerify: false
  includeSql: true
  sqlMaxLength: 2048
  registry:
    enabled: true
    reloadIntervalSeconds: 60
  endpoints: []
```

`endpoints` 範例：

```yaml
  endpoints:
    - name: siem
      enabled: true
      url: https://siem.example.com/hooks/edgeview
      secret: ${EDGEVIEW_WEBHOOK_SECRET}
      events:
        - metadata.auditlog.created
        - runtime.sql.executed
      headers:
        X-Tenant: edgeview
      timeoutMs: 3000
      maxRetries: 2
```

### 12.2 資料庫

- 新增 `waxconfig.webhook`（見 6.2）。
- 由 Metadata 於 `service/SQLInit.go` 的初始化流程建立（幂等 `CREATE TABLE IF NOT EXISTS`）。
- 選用：`webhook_delivery`（Phase 3）。

### 12.3 部署

- 兩服務讀取同一 `waxconfig` schema；確認 Runtime Proxy 的 `CurrentDatabaseSchema` 與 Metadata 一致。
- secret 建議以環境變數或部署平台 secret 注入，避免寫入版控。

## 13. 實作分期

### Phase 1：核心派送與靜態設定（MVP）

1. 新增 `webhook` package（event/registry/filter/signer/dispatcher/client）。
2. 兩服務新增 `webhook` config 解析。
3. Metadata 掛鉤 Action Log、Audit Log（sync/async）。
4. Runtime 掛鉤 `RunRecordCommand`、`Preview`、`QueryDataLog`。
5. 基本簽章、重試、逾時、非阻塞佇列。
6. 單元測試 + httptest 整合測試。

### Phase 2：動態註冊

1. `waxconfig.webhook` 建表與模型。
2. Metadata CRUD API 與 Audit Log。
3. Runtime registry 週期載入與 atomic 快取。
4. `POST /api/webhook/:id/test`。

### Phase 3：強化

1. WS `ws_poll` / `write` 事件（取樣/過濾）。
2. Delivery log / Dead-letter / 手動重放。
3. Metrics 與告警。
4. 每 endpoint 併發限制、circuit breaker。
5. 管理 UI（選用）。

## 14. 測試計畫

| 類型 | 內容 |
|------|------|
| 單元 | 簽章計算、filter 比對、重試退避、URL/SSRF 驗證、遮罩。 |
| 整合 | `httptest.Server` 接收 Action/Audit/SQL 事件，驗證 payload、header、簽章、2xx。 |
| 失敗 | 回傳 500/429/逾時，驗證重試次數與最終放棄。 |
| 邊界 | 佇列滿丟棄、payload 過大、SQL 遮罩、secret 未設定。 |
| 效能 | 高頻 SQL 事件下原 API 延遲與記憶體。 |
| 安全 | 私網 URL 阻擋、timestamp 過期、簽章錯誤。 |

## 15. 風險與設計決策

### ADR-001 非同步、至少一次投遞

| 項目 | 內容 |
|------|------|
| 決策 | 事件經有界佇列非同步派送，失敗重試。 |
| 理由 | 不阻塞交易；外部端點不可靠。 |
| 影響 | 可能重複投遞，接收端需以 `Event-Id` 去重。 |

### ADR-002 註冊資料存於 `waxconfig.webhook`

| 項目 | 內容 |
|------|------|
| 決策 | Metadata 管理 CRUD，Runtime 讀同表快取。 |
| 理由 | 兩服務已共用 `waxconfig`；避免設定漂移。 |
| 影響 | 需處理快取延遲與跨服務版本相容。 |

### ADR-003 HMAC-SHA256 簽章

| 項目 | 內容 |
|------|------|
| 決策 | `t=<ts>,v1=<hmac(secret, ts.body)>`。 |
| 理由 | 業界慣例、易實作、可防竄改與重放。 |
| 影響 | 接收端需保存 secret 並實作驗證。 |

### ADR-004 業務層掛鉤而非 SQLManager

| 項目 | 內容 |
|------|------|
| 決策 | 在 controller/service 取得 Record 上下文後發事件。 |
| 理由 | 可帶專案/使用者/觸發來源，避免內部查詢噪音。 |
| 影響 | 需逐一遷移查詢入口；WS 高頻需額外過濾。 |

### 主要風險

| 風險 | 影響 | 緩解 |
|------|------|------|
| 敏感資料外洩（SQL 參數、audit changes） | 高 | 預設不送參數、遮罩、payload 上限。 |
| 外部端點不可用 | 中 | 重試、退避、丟棄上限、可停用。 |
| 佇列滿導致事件遺失 | 中 | 監控 drop 指標、調整 queue/workers。 |
| SSRF | 高 | URL/host 驗證、私網開關、DNS 後檢查。 |
| Secret 外洩 | 高 | 環境變數注入、不回傳明文、加密儲存。 |
| 高頻 SQL 事件造成負載 | 中 | 預設僅關鍵入口、filter、取樣。 |

## 16. 待確認事項

1. Webhook 註冊是否需提供 UI，或僅 API/設定檔即可？
2. Runtime SQL 事件是否需涵蓋所有 SELECT，或僅 `SQLCommand`？
3. 是否允許 `http`（非 TLS）內網端點？預設開關值。
4. Secret 儲存方式：DB 加密欄位、外部 KMS，或環境變數？
5. 是否需要 Delivery Log / 重放功能（影響 Phase 3 範圍）？
6. 事件保留與稽核需求（是否需長期保存投遞紀錄）？
