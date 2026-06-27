# Changelog

---

## [v4.3] — 2026-06-27

### 新增功能
1. **`agent_config.default.json` 設定種子**：`system/agent_config.json` 改為 instance 持有（gitignore），origin 改用 `system/agent_config.default.json` 作為外部代理設定的種子；啟動時若 `agent_config.json` 不存在，自動從 default 複製建立，消除 instance 客製設定與 origin 升版的衝突

### 修正
- `agent_boot.md` Step 1：補入 `agent_config.default.json` 讀取與 `agent_config.json` 存在性檢查，不存在時自動複製建立
- `.gitignore` 新增 `system/agent_config.json`
- `000_bootstrap.md`：AC(1) 移除舊的 `agent_config.json` 生成項，改為 `agent_config.default.json` 確認項與 `agent_config.json` 複製建立項；版本描述更新至 v4.3
- `agent_boot.md` / `agent_manager.md` 標題更新為 v4.3

### 架構異動
- instance 持有的檔案清單擴展為三類：`agent_state.json`、`system/agent_config.json`、`system/instance_log.md`（均 gitignore）
- origin 對應的 default seed：`agent_state.default.json`、`system/agent_config.default.json`
- 升版 pull 不再觸發 agent_config 衝突

---

## [v4.2] — 2026-06-27

### 新增功能
1. **`instance_log.md` 拆離**：`system/changelog.md` 僅保留 origin 版本歷史；任務執行完成記錄改寫入各層 `instance_log.md`（gitignore，不納入版控），徹底消除升版時 changelog 衝突
2. **`agent_state.json` Schema 版本管理**：新增 `agent_state.default.json`（origin 管理，含 `schema_version`）；`agent_state.json` 改為 instance 持有（gitignore）；啟動時自動比對 schema 版本，版本不符時詢問使用者選擇遷移方式（A 自動遷移 / B 手動處理 / C 略過）
3. **Fresh clone 自舉強化**：`agent_boot.md` Step 1 加入 `agent_state.json` 存在性檢查，不存在時自動從 `agent_state.default.json` 複製建立

### 修正
- `doing_task.md` Step 6：寫入目標 `changelog.md` → `instance_log.md`；交接 JSON 欄位 `changelog_appended` → `instance_log_appended`；自檢清單同步更新
- `agent_manager.md` 外部專案引入 Step 5：生成清單新增空白 `instance_log.md`
- `000_bootstrap.md`：AC (1) 補入 `agent_state.default.json` 確認項與 `agent_state.json` 複製建立項；AC (2) 補入 `instance_log.md` 生成項
- `.gitignore` 新增 `agent_state.json` 與 `system/instance_log.md`

### 架構異動
- 檔案歸屬明確化：origin 擁有 `changelog.md`（版本歷史）與 `agent_state.default.json`（schema）；instance 擁有 `instance_log.md`（執行記錄）與 `agent_state.json`（運行狀態），後者不參與 git merge
- `agent_state.json` schema_version 欄位起始值：`"4.2"`

---

## [v4.1] — 2026-06-27

### 新增功能
1. **`agent_boot.md` 啟動腦拆分**：將主路由邏輯與 4 條核心鐵律（單點指揮、專案隔離、即時存檔、諮詢預設）抽離為 71 行的會話入口檔；`agent_manager.md` 改為詳細流程手冊（按需載入），解決長上下文下規範稀釋問題
2. **Linked Projects 跨服務感知**：`project_memory.md` 新增 `Linked Projects` 欄位；Agent 載入主專案後自動讀取關聯服務 memory 作為唯讀上下文；嚴禁對關聯專案執行任何寫入，跨服務需求必須拆分為獨立需求單
3. **外部專案遞迴掃描引入**：「引入專案」指令改為遞迴搜尋 manifest 檔（`package.json`、`go.mod`、`*.csproj` 等，排除 `node_modules/`）、容器設定（`Dockerfile`、`docker-compose*.yml`）、環境設定（`.env.example`）與各層 `README.md`，依目錄分組自動辨識服務邊界；草擬 `project_memory.md` 並等待使用者確認（含 Linked Projects 詢問）後才寫入
4. **強制記憶核查**：`doing_task` 需求完成收尾時必須重新讀取 `project_memory.md` 逐區塊核查（`current_project` 非 `"system"` 時），有差異即覆寫；核查結論（「無變動」或「已更新 X 區塊」）一併寫入 instance_log
5. **CLI 整合說明**：新增 Claude Code（`CLAUDE.md @agent_boot.md`）、Gemini CLI（`GEMINI.md`）、Codex CLI（`--instructions`）整合方式與會話邊界原則

### 修正
- `dispatching_tasks.md` Step 2：新增建立 `requirements/` 與 `plans/` 目錄（原只建 `tasks/` 子目錄），修正 fresh clone 自舉時 Step 4 歸檔失敗的問題
- `diagnosing_failure.md`：移除多餘的 `<CODE_ROOT>` 路徑初始化（此角色不涉及程式碼操作）
- `doing_task.md` Step 6：強制記憶核查移至 changelog 寫入前，確保一次性寫入（原為先寫 changelog 再回頭補標記）
- `000_bootstrap.md`：版本描述更新為 v4.1，`system/changelog.md` checkbox 改為「確認存在」，`project_memory_template.md` 生成方式改為依模板格式（含 Linked Projects 欄位）
- `agent_boot.md` / `agent_manager.md`：標題版本更新為 v4.1

### 架構異動
- 主路由規範拆為兩層：`agent_boot.md`（每次對話載入）+ `agent_manager.md`（按需載入）
- Seed 檔案增至 14 個（新增 `agent_boot.md`）

### 文件調整
- `README.md` 核心需求重構：原 12 條功能性需求（問題與設計原則混寫）改寫為 8 個使用者痛點（P1~P8），每條說明問題根因與對應解法，移除實作細節描述（五階段分工、冪等性、角色隔離等設計原則改為隱含在解法中）

---

## [v4.0] — 2026-06-21

### 新增功能
1. **`verifying_output` 角色**：引入對抗性驗證裁判，以隔離上下文（僅讀 3 項輸入）消除確認偏誤，A~E 五項對抗清單覆蓋 AC 覆蓋率、驗證品質、邊界條件、範圍符合度、副作用
2. **外部代理支援（可開關）**：`agent_config.json` 統一管理外部 AI CLI（如 Codex、Gemini），可按角色（executor/verifier）啟用，`Preferred-Executor` 欄位控制每張任務單的委派對象；per-role timeout（verifier: 30s、executor: 120s）
3. **Executor 上下文注入**：外部代理委派前，強制注入 `project_memory.md` 核心身分/技術棧、強制規範區塊與 CODE_ROOT 相關檔案清單，避免生成與專案不相容的程式碼
4. **Executor 使用限制**：`task_template.md` 與 `doing_task.md` 雙層標注，Preferred-Executor 僅適用孤立、自包含步驟；跨檔案或依賴複雜業務邏輯的步驟填 `none`
5. **CODE_ROOT / AGENT_ROOT 分離**：`project_memory.md` 新增 `Project Type`（internal/external）與 `Project Root` 欄位，支援程式碼根目錄與代理管理目錄分離
6. **引入專案（adopt project）指令**：在本系統建立外部專案的代理記憶，無需將程式碼搬入系統目錄
7. **`task_template.md` 新增區塊**：`## 2.5 輸出摘要`（doing_task 填寫）與 `## 驗證裁決`（verifying_output 填寫），形成完整任務生命週期紀錄

### 修正
- 統一所有角色檔案區塊引用名稱：`## Verification` → `## 2. 驗證標準`、`## Result` → `## 3. 執行結果`
- `doing_task.md` Step 5 成功路徑：原「移入 done/」改為「交接 verifying_output」
- `agent_manager.md` 執行態清單補入 `verifying_output`
- `doing_task.md` Step 7 evidence 欄位：`verification_excerpt` → `verdict_excerpt`

### 架構異動
- 執行階段由四態擴充為五態：`doing_task` → `verifying_output` → `done/`
- Seed 檔案增至 13 個
