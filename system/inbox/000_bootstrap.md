# 需求單：[SYS-000] 自舉 Agent OS 基礎框架與全域範本初始化

**Type:** Infra

## 1. 需求描述 (Description)
這是一個全域系統自舉需求。由於系統升級至 Agent OS v4.3 規範，狀態機為五階段流轉（分析、調度、執行、驗證、診斷）並引入獨立角色設定檔機制、外部代理開關（agent_config.json）與對抗驗證者（verifying_output），同時加入失敗診斷、blocked 狀態、中介計畫書與三道交接關卡。v4.1 新增 agent_boot.md 啟動腦拆分、Linked Projects 跨服務感知、專案遞迴掃描引入、強制記憶核查機制。v4.2 新增 instance_log 拆離、agent_state schema 版本管理。v4.3 新增 agent_config.default.json，agent_config.json 改為 instance 持有。本需求旨在引導 Agent 進入 `analyzing_inbox` 狀態，補齊全域系統層、角色設定層、專案隔離層的標準目錄結構，並初始化系統核心 DNA（範本檔與角色檔）。

## 2. 驗收條件 (Acceptance Criteria)

### (1) 補齊 System 全域系統層 (`system/`)
- [ ] 建立全域任務流五大目錄：`system/tasks/todo/`, `system/tasks/doing/`, `system/tasks/done/`, `system/tasks/blocked/`, `system/tasks/failed/`
- [ ] 建立全域歸檔目錄：`system/requirements/`（需求單）與 `system/plans/`（計畫書）
- [x] 確認 `system/changelog.md` 存在（已為 seed file，內含版本歷史）
- [x] 確認 `agent_state.default.json` 存在（已為 seed file，含 schema_version）
- [ ] 若 `agent_state.json` 不存在，從 `agent_state.default.json` 複製建立
- [x] 建立全域範本目錄：`system/templates/`
- [x] 建立角色設定目錄：`system/roles/`
- [x] 生成 `system/roles/analyzing_inbox.md`（系統分析師）
- [x] 生成 `system/roles/dispatching_tasks.md`（任務調度員）
- [x] 生成 `system/roles/doing_task.md`（任務執行者）
- [x] 生成 `system/roles/verifying_output.md`（輸出驗證者）
- [x] 生成 `system/roles/diagnosing_failure.md`（失敗診斷員）
- [x] 確認 `system/agent_config.default.json` 存在（已為 seed file，含外部代理預設結構）
- [ ] 若 `system/agent_config.json` 不存在，從 `system/agent_config.default.json` 複製建立

### (2) 建立專案隔離標準結構範本 (`projects/_template/`)
在 `projects/` 下建立一個 `_template/` 資料夾，作為未來所有新專案複製的基石，內含：
- [ ] 專屬入口：`projects/_template/agent/inbox/`
- [ ] 專屬歸檔：`projects/_template/agent/requirements/`, `projects/_template/agent/plans/`
- [ ] 專屬任務流五大目錄：`projects/_template/agent/tasks/todo/`, `projects/_template/agent/tasks/doing/`, `projects/_template/agent/tasks/done/`, `projects/_template/agent/tasks/blocked/`, `projects/_template/agent/tasks/failed/`
- [ ] 專案核心記憶體：依 `system/templates/project_memory_template.md` 格式生成 `projects/_template/agent/project_memory.md`（含 Linked Projects 欄位，所有欄位保留佔位符）
- [ ] 變更日誌：生成空白的 `projects/_template/agent/changelog.md`
- [ ] 執行記錄：生成空白的 `projects/_template/agent/instance_log.md`

### (3) 流水線收尾與歸檔
- [ ] 任務執行完畢並通過驗證後，將本原始需求 `system/inbox/000_bootstrap.md` 搬移至 `system/requirements/`、產出的計畫書搬移至 `system/plans/` 歸檔。

## 3. 參考資訊 (Context / References)
- 請嚴格參照《Agent OS v4.3》的 `agent_boot.md`（主路由與核心鐵律）、`agent_manager.md`（詳細流程）、`system/roles/`（各角色 SOP）與 `system/templates/`（標準範本）進行實作。