# CRA-04 產品安全使用手冊（Product Security User Manual）

> 本手冊提供 EdgeView 的安全部署、設定、操作與維護指引，作為 EU CRA（Cyber Resilience Act）Annex II「使用者資訊與指示」及 IEC 62443-4-2 安全操作要求的證據。對象為系統整合商、IT/OT 管理員與維運人員。

## 1. 文件資訊

| 項目 | 內容 |
|------|------|
| 文件編號 | CRA-04 |
| 文件名稱 | 產品安全使用手冊（Product Security User Manual） |
| 版本 | 1.2 |
| 狀態 | 初稿（隨產品版本更新） |
| 日期 | 2026-11-23 |
| 產品名稱 | EdgeView（HMI/SCADA 圖控設計與執行平台） |
| 適用版本 | EdgeView V4.2.x（OPC UA／WebAccess／EdgeHub-BI／X） |
| 語言 | 繁體中文（技術名詞保留英文） |
| 關聯文件 | [CRA-01 威脅模型](CRA-01_Threat_Modeling.md)、[CRA-02 安全檢查點](CRA-02_Security_Checkpoint.md)、[CRA-03 編碼標準審查紀錄](CRA-03_Coding_Standards_Review_Record.md)、`SDS/08`、`SDS/11`、`SDS/13`、`62443/*` |

## 2. 關於本手冊

- 本手冊說明**如何安全地安裝、設定、操作與維護** EdgeView。
- 產品功能與操作細節仍以《EdgeView 使用手冊（V4.2.x）》為準；本手冊補充**安全設定與責任**。
- 若本手冊與產品行為不一致，請以實際產品行為為準，並透過 §18 聯絡窗口回報。

### 2.1 適用對象

| 對象 | 建議章節 |
|------|----------|
| 系統整合商／安裝工程師 | §5~§16、§21 |
| IT/OT 管理員 | §6~§16、§18 |
| 一般操作員 | §7、§17、§19 |
| 資安／稽核人員 | §3、§11~§18、§20~§21 |

## 3. 產品概述與安全定位

EdgeView 為三層式 HMI/SCADA 平台：

- **Client（Designer/Viewer）**：Qt/QML 桌面、瀏覽器（WASM）與 APP。
- **EdgeView Server**：xnginx（地端入口/TLS）、Metadata Service（設定/授權）、Runtime Proxy（Record/告警摘要）、OPC UA Data Agent（Runtime/History）、OPC UA Alarm Agent、OPC UA 設定 UI。
- **資料層**：PostgreSQL（`waxconfig`/`waxalarm`/`waxlog`）、第三方資料庫、InfluxDB、OPC UA Server、Edge365/EdgeHub。

**安全定位**：EdgeView 提供應用層的認證、授權、Session/CSRF、加密設定、稽核與 OPC UA 安全連線；作業系統、硬體、網路分段與實體安全由資產擁有者負責。

### 3.1 製造商與資產擁有者責任分工

| 項目 | 製造商（Advantech） | 資產擁有者 |
|------|----------------------|------------|
| 產品安全設計與修補 | 負責 | 依指示套用 |
| 安裝包簽章與 SBOM | 負責 | 驗證 |
| 預設安全組態 | 提供 | 依環境調整 |
| OS／韌體／網路設備 | 不負責 | 負責 |
| 帳號、密碼、憑證保管 | 提供機制 | 負責 |
| 網路分段、防火牆、VPN | 不負責 | 負責 |
| 備份、監控、事件應變 | 提供機制 | 負責 |

## 4. 安全假設與部署前提

1. 後端服務僅綁 loopback，對外僅暴露 xnginx。
2. 正式環境僅使用 HTTPS/WSS；關閉 HTTP `8880` 或將其導向 HTTPS `8881`。
3. PostgreSQL 僅限內網，使用最小權限帳號。
4. 作業系統已加固（更新、最小服務、帳號控管）。
5. OPC UA 連線採 **SignAndEncrypt**，並使用受信任憑證。
6. 已完成 NTP 時間同步（影響 Session、CSRF 時間戳與稽核）。
7. 已依 CRA-01 風險登錄完成組織層級的殘餘風險接受。

## 5. 系統需求與部署前檢查

| 項目 | 需求 |
|------|------|
| 伺服器 | 64 位元；Windows 10 1607+/11、Ubuntu 22.04/24.04、麒麟 V10 SP1；建議 4 GB RAM；1 GB 安裝空間 |
| 桌面 Client | Windows 10 1809+/11、Ubuntu 24.04；OpenGL 3.3+／DirectX 11；建議 1080p；500 MB |
| 瀏覽器 | 8 GB RAM；WebGL 2.0；Chrome/Edge/Firefox 最新版本 |
| 資料庫 | PostgreSQL 12+ |
| 網路 | 地端 xnginx `8880/8881`；OPC UA Data Agent `28886/28887`；Alarm Agent `28889` |
| 時間 | NTP 同步 |

**部署前檢查清單**

- [ ] 已規劃網段與防火牆（僅開放必要埠）。
- [ ] 已準備 TLS 憑證（可由 EdgeView 建立或上傳）。
- [ ] 已準備資料庫連線資訊與專用帳號（非預設）。
- [ ] 已設定 `SESSION_SECRET`（至少 32 bytes）或確認 `aes_secret` 由 KeyMigrator 建立。
- [ ] 已備份既有資料庫與設定。
- [ ] 已確認版本相容（Client/Server 主次版相同）。

## 6. 安裝與初始安全設定

### 6.1 安裝來源驗證

- 安裝包具電子簽章（Advantech + DigiCert、SHA-256、RFC 3161 時間戳）。
- 僅從官方通路取得安裝包；安裝前驗證簽章與雜湊。
- 透過 HTTPS 傳輸安裝包，避免中間人替換。

### 6.2 必做的初始設定

1. **變更預設密碼**：首次登入後立即變更管理者密碼；系統會要求修改後才能後續操作。
2. **建立專用帳號**：避免多人共用管理帳號；依角色建立 Admin/Power/General/Restricted。
3. **設定資料庫帳密**：以環境變數或 Secret 提供，**不得沿用預設帳密**。
4. **設定 Session 金鑰**：`SESSION_SECRET`（≥32 bytes）或由 `aes_secret` 派生；多服務需一致。
5. **設定 TLS**：見 §9；停用 HTTP 或導向 HTTPS。
6. **設定 NTP**：確保時間正確。
7. **設定備份**：見 §15。
8. **設定稽核**：確認登入、設定變更、匯入匯出皆留痕。

> 注意：若未設定 `SESSION_SECRET` 且資料庫無 `aes_secret`，服務會依設計**啟動失敗**（fail-closed），請依部署文件完成金鑰設定。

## 7. 帳號、角色與存取控制

### 7.1 角色

| 角色 | 工程列表 | 繪圖 | 瀏覽 | 配置 | 使用者管理 |
|------|----------|------|------|------|------------|
| Admin | 全部 | 全部 | 全部 | 全部 | P/G/R |
| Power | 限定 | 限定 | 限定 | 限定 | G/R |
| General | 限定 | 不允許 | 限定 | 不允許 | 不允許 |
| Restricted | 限定 | 不允許 | 限定頁面 | 不允許 | 不允許 |

### 7.2 安全區域與級別

- 安全區域：0–63（64 區）。
- 安全級別：0–127。
- 低級別使用者修改高級別資料需切換具權限帳號。

### 7.3 密碼與鎖定

- 預設登入失敗 **3 次鎖定 10 分鐘**。
- 密碼重設由具權限者配發啟動碼，登入後強制設定新密碼；系統無法讀回舊密碼。
- **建議**：使用高強度密碼、定期更換、避免重複使用；管理帳號建議搭配外部 MFA（見 §7.4）。

### 7.4 多因子驗證（MFA）

- 產品**未內建 MFA**。若需符合較高安全等級，請於反向代理或外部 IdP（OAuth2/OIDC/SSO）整合 MFA。
- 未整合 MFA 時，應以網路分段、限制來源 IP、嚴格鎖定與監控補償。

### 7.5 來源差異

| 來源 | 使用者管理 |
|------|------------|
| EdgeHub（BI） | 全部為 Power |
| WebAccess | 可於 WA/EV 管理並同步 |
| OPC UA | 於 EVS 設定頁管理 |

## 8. 網路與連接埠

### 8.1 連接埠

| 服務 | 埠 | 暴露建議 |
|------|----|----------|
| xnginx HTTP | 8880 | 關閉或 301 導向 8881 |
| xnginx HTTPS | 8881 | 對使用者開放（僅必要網段） |
| OPC UA Data Agent（Runtime） | 28886 | 僅經 xnginx `/ua`；勿直接對外 |
| OPC UA Data Agent（History） | 28887 | 僅經 xnginx `/uadb` |
| OPC UA Alarm Agent | 28889 | 僅經 xnginx `/uaam`（預設值已統一為 28889） |
| PostgreSQL | 5432 | 僅內網 |

### 8.2 網路分段

1. 將 EdgeView Server 置於 OT/控制網段，與 IT 網段以防火牆隔離。
2. 僅開放使用者必要的 `8881`；後端與 DB 不對外。
3. 遠端維護使用 VPN／跳板機，避免直接暴露管理介面。
4. EdgeHub/BI 走 K8s Ingress（HTTPS），地端走 xnginx。
5. 對不支援驗證/加密的 Driver Protocol（如部分 Modbus 部署），必須以 VPN 或專用網路隔離。

### 8.3 不安全的通訊

- Web API/WebSocket 應全程 HTTPS/WSS。
- 明文或無認證的第三方協定**不在產品保護範圍**，請以網路補償控制處理。

### 8.4 偵錯與 API 文件

- Swagger API 文件由 xnginx top-level `enable_swagger` 統一控制，**預設 `false`**。
- 關閉時各服務不註冊 `/swagger`，且 xnginx 對 `/<prefix>/swagger(/|$)` 回 404。
- 僅在受控的開發/診斷環境短暫開啟；完成後恢復 `false` 並重啟 xnginx。
- OPC UA Alarm Agent 目前未提供 Swagger。

## 9. TLS 與憑證管理

### 9.1 伺服器憑證

- 支援三種方式：**Built-in**（內建自簽）、**Create**（建立）、**Upload**（上傳）。
- 內建自簽憑證的 SAN 含主機名與 IP；瀏覽器可能對自簽或名稱不符提出警告。
- 正式環境建議上傳由企業 CA 或公開 CA 簽發的憑證。

### 9.2 用戶端驗證

- 瀏覽器/Client 應驗證伺服器憑證；不要略過憑證警告。
- 若使用自簽憑證，請將根憑證匯入受信任儲存區。

### 9.3 外部連線

- 與第三方資料源、Edge365、OPC UA Server 連線應使用受信任 CA。
- 避免停用 TLS 驗證；若必須使用自簽，請匯入指定 CA。
- 產品已移除全域停用 TLS 驗證；個別 client 若仍停用，請於升級後改為系統 CA／指定 CA。

## 10. OPC UA 子系統安全設定

| 設定 | 建議 |
|------|------|
| Security Mode | SignAndEncrypt |
| Security Policy | Basic256Sha256 或更強 |
| 使用者身分 | 專用帳號 + 強密碼；避免匿名 |
| 應用憑證（PFX） | 由受信任 CA 簽發；妥善保管私鑰 |
| 憑證驗證 | 預設關閉「Trust all server certificates」；以 Server Trust List 逐筆信任 |
| SHA1 | 保持關閉「Accept SHA1 signed certificates」（預設拒絕） |
| 連線逾時/重連 | 依現場調整；斷線回 Bad Quality |
| 稽核 | 登入、設定變更、Ack/Process 需留痕 |

設定入口：`https://<host>:8881/sc/opcua`。

> 憑證信任（R-027 已修）：Data Agent 預設不接受未受信任的伺服器憑證。設定入口「Server Trust」提供：
> - **Trust all server certificates**：預設關閉；僅在隔離網路且無法維護清單時才短期開啟。
> - **Accept SHA1 signed certificates**：預設關閉（拒絕 SHA1）；不建議開啟。
> - **Server Trust List**：以 server host（IP／主機名）逐筆設定 Trust／Deny。
> - **Deny Server List**：列出連線時偵測到但被拒絕的憑證，可檢視 Subject／指紋／有效期限後選擇 Trust 或 Deny。
>
> 信任設定變更後，Metadata 會通知 Data Agent 失效快取並重連受影響伺服器。CORS 與時間戳中介層（R-025/R-026）亦已修正。

## 11. Session、CSRF 與時間

| 項目 | 說明 |
|------|------|
| Session | 儲存於 PostgreSQL `http_sessions`；預設有效期 7 天 |
| Cookie | `Secure`/`HttpOnly`/`SameSite`（依部署與版本） |
| CSRF | 狀態變更請求需帶 `csrfToken` |
| WebSocket 登入 | 以 handshake 的 `graphicSession` 綁定；只比對該 Session 的 `csrfToken`，不掃描全部 Session（R-007） |
| DB 連線 | 由 `ENSAAS_SERVICES`/`LOG_ENV`/`VCAP_SERVICES` 提供；Windows 可用 `RegisterDBEnv.reg`（R-018/R-028） |
| SQL 輸入 | 識別字跳脫/白名單、值參數化、UpdateValue 欄位驗證（R-019） |
| 時間戳 | 寫入操作需 `packetTimestamp`，預設容許 300 秒 |
| 逾時 | WebSocket 連線需於 10 秒內完成登入 |
| 金鑰輪替 | 以 `SESSION_SECRET_PREVIOUS` 保留至少一個 session timeout |

**建議**：縮短 Session 有效期、啟用 HTTPS、確保 NTP 同步、登出後確認 Session 失效。

## 12. 資料保護

| 資料 | 保護方式 | 使用者注意 |
|------|----------|------------|
| 資料源密碼/敏感設定 | AES-256 加密 | 金鑰不得外洩；備份需保護 |
| 使用者密碼 | 雜湊儲存 | Argon2id（隨機鹽 + pepper）；舊 SHA-256 登入即升級（R-004） |
| 傳輸 | HTTPS/TLS | 禁止明文 |
| 匯出檔 | 依權限匯出 | 匯出檔含設定，需加密保存 |
| 日誌 | 稽核 checksum | 避免記錄密碼/Token |

**建議**：資料庫與備份採加密儲存（TDE／磁碟加密）；匯出檔存放於受限目錄；定期檢視存取權限。

## 13. 日誌與稽核

- 稽核事件：登入成功/失敗、登出/逾時、設定變更、使用者/權限變更、匯入/匯出、DB 操作、API 拒絕、稽核查詢。
- 稽核記錄含 SHA3-256 checksum，可驗證未被竄改。
- 可於 UI 查詢與匯出稽核日誌。

**建議**：

1. 將日誌集中至 SIEM 或外部儲存。
2. 限制可刪除日誌的角色。
3. 設定容量與保留期限告警。
4. 定期抽查 checksum 與異常登入。

## 14. 更新與修補

### 14.1 更新原則

- 僅使用官方簽章安裝包（Advantech + DigiCert、SHA-256、RFC 3161）。
- 更新前備份資料庫與設定。
- 於測試環境驗證後再套用至正式環境。
- 產品**不阻擋降版**；請依 Release Note 確認漏洞修正版本，避免降回含漏洞版本。

### 14.2 更新步驟（建議）

1. 閱讀 Release Note 與安全公告。
2. 備份 `waxconfig`/`waxalarm`/`waxlog` 與憑證。
3. 驗證安裝包簽章與雜湊。
4. 停止服務（依服務管理順序）。
5. 安裝更新並確認版本。
6. 啟動服務並執行煙霧測試（登入、畫面、Record、OPC UA、告警）。
7. 檢查日誌與服務狀態。

### 14.3 修補 SLA（建議）

| 嚴重度 | 目標 |
|--------|------|
| Critical | 盡速評估並提供修補或補償控制 |
| High | 依版本排程修補 |
| Medium/Low | 納入定期版本 |

> 實際 SLA 依產品支援政策與合約為準。

## 15. 備份與還原

| 項目 | 建議 |
|------|------|
| 備份範圍 | PostgreSQL（`waxconfig`/`waxalarm`/`waxlog`）、憑證、設定檔、匯出專案 |
| 頻率 | 依變更頻率；重大變更前必備份 |
| 保存 | 異地/離線；加密保存 |
| 還原演練 | 定期演練並驗證完整性 |
| 權限 | 備份檔僅限授權人員存取 |

## 16. 服務管理與可用性

- 可於 `/system` 檢視/開關服務：EdgeView、Action log maintain agent、Record proxy service、OPC UA client agent、OPC UA client agent (history)。
- 服務支援自動啟動；異常崩潰由 watchdog 重啟。
- xnginx 提供限流；高負載時請調整門檻並監控。

**建議**：設定健康檢查、告警與容量監控；避免單一帳號同時大量連線；定期檢視 `[recorddata] stats`。

## 17. 安全操作建議（給操作員）

1. 不使用共用帳號；離開座位請登出或鎖定。
2. 不開啟來源不明的專案、腳本、插件或模型。
3. 不下載/執行未經授權的程式或檔案。
4. 不將密碼寫在便條或共用文件。
5. 發現異常（不明登入、畫面異常、告警異常）立即通報管理者。
6. 不擅自變更網路、憑證或安全設定。

## 18. 事件回應與漏洞通報

### 18.1 漏洞通報（VDP）

請提供：產品版本、受影響元件、重現步驟、影響說明、聯絡方式。請勿公開揭露未修補漏洞。

| 管道 | 資訊 |
|------|------|
| 安全聯絡窗口 | （由製造商填寫，例如 security@…） |
| 支援入口 | （由製造商填寫） |
| 公開公告 | （由製造商填寫） |

### 18.2 事件回應（資產擁有者）

1. 隔離受影響主機與網段。
2. 保留日誌與證據（勿刪除）。
3. 變更相關帳號密碼與憑證。
4. 依製造商指示套用修補或補償控制。
5. 依組織與法規要求通報（CRA Article 14：24 小時早期預警、72 小時通報、14 天最終報告）。

## 19. 已知限制與殘餘風險

以下為已知限制，請以部署與流程補償（詳 CRA-01 §9、CRA-02 §9）：

| 項目 | RID-EV | 影響 | 補償建議 |
|------|--------|------|----------|
| 未內建 MFA | RID-EV-008 | 帳號遭竊風險 | 外部 IdP/反向代理 MFA |
| 舊帳號尚未登入前仍為 SHA-256 雜湊 | RID-EV-009 | 離線破解風險（僅限未升級列） | 已改 Argon2id（R-004），登入即升級；限制 DB 存取、使用強密碼 |
| 無同時 Session 上限 | RID-EV-010 | Session 濫用 | 監控、縮短有效期 |
| 稽核日誌可被管理者刪除 | RID-EV-053 | 滅證風險 | 外部 SIEM/WORM、分權 |
| 部分服務仍可用 HTTP `8880` | RID-EV-039 | 明文傳輸 | 關閉或導向 HTTPS |
| 個別外部 client 停用 TLS 驗證 | RID-EV-040 | 中間人風險 | 改指定 CA；網路隔離 |
| Data Agent 憑證生命週期（自動接受已修 R-027） | RID-EV-028、045、046 | 憑證到期、輪替與撤銷仍需人工維運 | 納入憑證清冊與到期監控；信任清單由 Server Trust UI 管理 |
| 預設 DB 帳密（已修） | RID-EV-002、065 | 已移除預設密碼；未設定環境變數時連線失敗 | 確認 `RegisterDBEnv.reg` 或 Secret 已套用，並輪替預設密碼 |
| 明文第三方 Driver Protocol | RID-EV-027、039 | 竊聽/重放 | VPN／專用網路 |
| 無容器化/硬體加密模組 | RID-EV-029、046 | 隔離/金鑰保護有限 | OS 硬化、憑證存放區、CSPRNG |

## 20. 停用與資料處置

1. 匯出並備份必要專案與稽核資料。
2. 撤銷使用者帳號、Session、API Token 與裝置推播 Token。
3. 移除憑證與私鑰（含 PFX）。
4. 依組織政策刪除資料庫與備份（含 `waxconfig`/`waxalarm`/`waxlog`）。
5. 確認快照/備份/暫存檔一併清除。
6. 設備報廢前執行資料抹除並留存紀錄。

## 21. 快速安全加固檢查清單

- [ ] 已變更預設密碼，建立專用帳號與角色。
- [ ] 已設定 `SESSION_SECRET` 或 `aes_secret`，且多服務一致。
- [ ] 已停用 HTTP `8880` 或導向 HTTPS `8881`。
- [ ] 已上傳受信任 TLS 憑證，未略過憑證警告。
- [ ] 後端僅綁 loopback；DB 僅內網；防火牆僅開必要埠。
- [ ] OPC UA 採 SignAndEncrypt、受信任憑證、拒絕 SHA1。
- [ ] 已設定 NTP 時間同步。
- [ ] 已啟用稽核並集中日誌。
- [ ] 已設定備份與還原演練。
- [x] 已以環境變數/Secret 覆寫預設 DB 帳密（R-018/R-028 已修）。
- [ ] 已評估 MFA、Session 上限、SIEM/WORM 等補償控制。
- [ ] 已閱讀 Release Note 並套用安全更新。

## 22. 合規與標準對照

| 標準／法規 | 對照 |
|------------|------|
| EU CRA Annex I | 設計安全、預設安全、漏洞處理、攻擊面、機密性/完整性、可用性、資訊 |
| EU CRA Annex II | 本手冊（使用者資訊、操作指示、支援期間、通報管道） |
| IEC 62443-4-2 | FR1 認證、FR2 使用控制、FR3 完整性、FR4 機密性、FR5 資料流、FR6 事件、FR7 可用性 |
| EN 18031-1/-2/-3 | 網路安全、隱私、交易控制對照（見 CRA-01 §11） |
| B-03-F01 安全合規檢視表 | SC1~SC2、EU CRA Annex I (a)~(g)、IEC 62443-4-2 FR1~FR7、OPC-1~OPC-8 |
| ISO/IEC 27001（組織） | 資產、存取、日誌、事件、備份 |

> 逐條狀態與缺口見 `62443/EdgeView_IEC62443-4-2_OPCUA.md` 與 CRA-02。

## 23. 支援與聯絡

| 項目 | 資訊 |
|------|------|
| 產品支援 | （由製造商填寫） |
| 安全通報 | （由製造商填寫） |
| 文件版本 | 1.2（2026-11-23） |
| 支援期間/EOL | （依產品生命週期政策填寫） |

## 24. 版本紀錄

| 版本 | 日期 | 變更 |
|------|------|------|
| 1.0 | 2026-11-19 | 初版，依 CRA/SDS/SRS/62443 建立 |
| 1.1 | 2026-11-23 | 對齊 CRA-01 v2.0：§19 加入 RID-EV、補 B-03-F01 對照與版本資訊 |
| 1.2 | 2026-11-23 | §11 補充 WS 登入以 `graphicSession` 綁定 Session（R-007） |
| 1.3 | 2026-11-23 | §11/§19/§21 更新 DB 環境變數、預設 DB 帳密與動態 SQL 修復狀態（R-018/R-019/R-028） |

## 25. 追溯

| 來源 | 對應章節 |
|------|----------|
| `SDS/08` | §6~§13、§19 |
| `SDS/10`、`SDS/13` | §6、§9、§11、§14、§15 |
| `SDS/11` | §19 |
| `SRS/05`、`SRS/08` | §5、§7、§17、§21 |
| `62443/*` | §10、§22 |
| CRA-01／CRA-02／CRA-03 | §3、§19、§21 |
| B-03-F01 | §22 |
