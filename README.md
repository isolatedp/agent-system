# Agent OS v1.0

一套以 Markdown 檔案為核心、驅動 AI Agent 有序執行開發任務的輕量級作業系統骨架。

---

## 啟動方式

每次對話開始時，將 `boot.md` 的內容作為系統提示貼入，或輸入以下啟動指令：

```
讀取 boot.md，進入角色後說明當前系統狀態，等待指令。
```

### Claude Code

在專案根目錄建立 `CLAUDE.md`，內容只需一行：

```
@boot.md
```

Claude Code 每次啟動時會自動載入，Agent OS 即自動就位。

### Gemini CLI

```bash
gemini --system-prompt "$(cat boot.md)"
```

或在 `GEMINI.md` 中貼入 `boot.md` 的完整內容。

### OpenAI Codex CLI

```bash
codex --instructions "$(cat boot.md)"
```

或在 `AGENTS.md` 中貼入 `boot.md` 的完整內容。

> **會話邊界原則：** 每個 workflow 階段完成後，Agent 會輸出 `[WAITING_FOR_USER_INPUT]` 並停止。建議在此重新開啟對話並重貼系統提示，讓模型從乾淨狀態繼續。`boot.md` 設計精簡，重貼成本極低。

---

## 專案結構

```
agent-system-v2/
├── boot.md                      # 會話入口：路由邏輯 + 核心鐵律
├── manager.md                   # 詳細流程手冊（按需載入）
│
├── core/                        # Agent OS 規則層（版本控制）
│   ├── config.default.json      # Schema 種子：schema_version、memory_version、agents 結構
│   ├── roles/                   # 五個角色 SOP
│   │   ├── analyzing_inbox.md   # 分析師：校對需求、掃描歧義、產出計畫書
│   │   ├── dispatching_tasks.md # 調度員：計畫書落地為任務單
│   │   ├── doing_task.md        # 執行者：純執行與驗證
│   │   ├── verifying_output.md  # 驗證者：對抗裁判，可接外部 CLI
│   │   └── diagnosing_failure.md# 診斷員：分類失敗原因，決定重試或升級
│   └── templates/               # 標準範本
│       ├── inbox_template.md    # 需求單（含 Operation-Context、Cross-Projects）
│       ├── plan_template.md     # 拆解計畫書
│       ├── task_template.md     # 任務單
│       └── memory_template.md   # 專案記憶體（含 Memory-Version）
│
├── runtime/                     # 機器狀態層（gitignore 整體）
│   ├── state.json               # 全域狀態指針（自動建立）
│   └── agents.json              # 本地外部代理設定（自動建立）
│
└── projects/
    ├── _template/               # 新專案複製基石
    └── <project-name>/          # 業務專案
        ├── memory.md            # 架構快照（含 Memory-Version）
        ├── changelog.md         # 專案版本日誌
        ├── instance_log.md      # 任務執行記錄（gitignore）
        ├── inbox/               # 收件匣
        ├── requirements/        # 已歸檔需求單
        ├── plans/               # 已歸檔計畫書
        └── tasks/
            ├── todo/
            ├── doing/
            ├── done/
            ├── blocked/         # 僅存依賴未就緒的任務
            └── failed/          # 驗證失敗任務（附錯誤日誌）
```

---

## 核心設計

### core/ vs runtime/ 分離

| 目錄 | 性質 | Git |
|------|------|-----|
| `core/` | Agent OS 規則，升版時更新 | 版本控制 |
| `runtime/` | 機器狀態，各機器獨立 | gitignore 整體 |
| `projects/` | 專案記憶與任務歷程 | 版本控制 |

**升版只需 `git pull`**：`core/` 更新，`runtime/` 完全不受影響，無需重新導入專案。

### 工作流狀態機

```
analyzing_inbox → dispatching_tasks → doing_task → verifying_output
                                                          │ 失敗
                                               diagnosing_failure
                                                    │           │
                                             retry < 3     blocked
                                                    │
                                           analyzing_inbox（修復計畫）
```

### inbox 需求單欄位

**`Operation-Context: maintain | develop`**（觸發來源）
- `maintain`：由 Agent OS 維護需求觸發（升級設定、專案格式遷移）
- `develop`：由業務需求觸發（功能開發、修復、文件）

**`Cross-Projects: N/A | project-a, project-b`**（操作範圍）
- 非 N/A 時，`analyzing_inbox` 載入所有列舉專案的 memory 作為上下文，計畫書標注各任務的 `Target-Project`，任務分發至各專案的 `tasks/todo/`

### Memory-Version 版本追蹤

`memory.md` 含 `Memory-Version` 欄位。`boot.md` 啟動時自動比對，版本不符時提供遷移選項（自動遷移 / 手動處理 / 略過），無需重新導入專案。

---

## 新增業務專案

### 方式一：引入外部專案（程式碼在系統目錄外）

在 idle 狀態下輸入：

```
引入專案 <name>
```

Agent 會詢問程式碼根目錄路徑，自動遞迴掃描並草擬 `memory.md` 供確認後寫入。

### 方式二：建立內部專案（程式碼在系統目錄內）

1. 複製 `projects/_template/` 為 `projects/<name>/`
2. 依 `core/templates/memory_template.md` 格式填寫 `projects/<name>/memory.md`，設定 `Project Type: internal`
3. 依 `core/templates/inbox_template.md` 格式在 `projects/<name>/inbox/` 建立第一張需求單
4. 更新 `runtime/state.json`：

```json
{
  "schema_version": "1.0",
  "status": "analyzing_inbox",
  "current_project": "your-project-name",
  "current_focus": "projects/your-project-name/inbox/REQ-001.md",
  "last_updated": "YYYY-MM-DDTHH:MM:SSZ"
}
```

5. 啟動 Agent，系統自動進入執行流程。

---

## 外部代理設定

編輯 `runtime/agents.json`，新增並啟用代理條目：

```json
{
  "external_agents": {
    "codex": {
      "enabled": true,
      "command": "codex",
      "roles": ["verifier"],
      "description": "OpenAI Codex CLI，用於對抗驗證",
      "timeout": {
        "verifier": 30,
        "executor": 120
      }
    }
  }
}
```

- `verifier`：`verifying_output` 優先使用此代理進行對抗審查，CLI 失敗時自動 fallback 至內建審查
- `executor`：在任務單 `Preferred-Executor` 欄位填入代理名稱，`doing_task` 委派對應步驟執行

---

## 系統不變量

這四條不變量是 Agent OS 的設計基礎，無論升版或日常使用均不得違反。

### 1. 系統升級一致性

每次修改 `core/` 下的任何檔案時，必須同步確認以下四者彼此一致：

| 對象 | 位置 | 說明 |
|------|------|------|
| 系統記憶 | `core/config.default.json` | schema_version、memory_version 與實際欄位結構一致 |
| 系統歷程 | `core/changelog.md` | 記錄每次規則異動的版本與摘要 |
| 系統說明 | `README.md`、`boot.md`、`manager.md` | 描述的行為、路徑、欄位與實作相符 |
| 實作 | `core/roles/`、`core/templates/` | 角色 SOP 引用的路徑與範本欄位與實體檔案一致 |

> **修改 `core/` 後的自查清單：** boot.md 的路由表是否正確？角色檔引用的範本名稱是否存在？README 描述的結構是否仍反映現況？

### 2. 系統自洽性

Agent OS 內部不得存在矛盾。具體要求：

- `boot.md` 狀態路由表中的角色檔路徑，必須對應 `core/roles/` 的實體檔案
- 角色 SOP 內引用的範本（如 `core/templates/task_template.md`）必須存在且格式一致
- `core/config.default.json` 的 `schema_version` 與 `boot.md` 讀取邏輯的欄位預期必須對齊
- 交接 JSON Block 的欄位與接收角色的入口驗證邏輯必須一致

### 3. 待自舉狀態

Agent OS 的 repository 必須隨時維持「可直接使用」的狀態：

- 新使用者 clone 後，只需載入 `boot.md` 即可啟動，不需要任何手動前置設定
- `runtime/state.json` 與 `runtime/agents.json` 若不存在，`boot.md` 自動從 `core/config.default.json` 建立
- `projects/` 目錄為空時系統正常運作，不依賴任何預先建立的專案

### 4. 需求完成一致性

每當一個需求（REQ）經狀態機流轉至完成時，`doing_task` 的收尾作業必須確保以下四者與實作一致（詳見 `core/roles/doing_task.md` 步驟 6）：

| 對象 | 位置 | 更新方式 |
|------|------|---------|
| 專案記憶 | `projects/<name>/memory.md` | 有差異直接覆寫（快照取代，非追加） |
| 專案歷程 | `projects/<name>/changelog.md` | 對外可見變更才追加版本條目 |
| 專案說明 | `<CODE_ROOT>/README.md`（若存在）| 過時描述就地更新 |
| 執行記錄 | `projects/<name>/instance_log.md` | 每次需求完成後追加摘要與核查標記 |

---

## 與 agent-system（舊版）的差異

| 項目 | 舊版 | v1.0 |
|------|------|------|
| Origin/Instance 隔離 | 逐檔 gitignore | `runtime/` 目錄整體 gitignore |
| 升版後重新導入 | 必要 | 不需要 |
| 操作分類 | `current_project: "system"` 隱式推斷 | `Operation-Context` 欄位顯式宣告 |
| 跨專案支援 | 無結構，人工拆單 | `Cross-Projects` 欄位 + 計畫書分發 |
| 升版遷移路徑 | 無 | `Memory-Version` 比對 + 三選遷移 |
| 系統層特例 | `current_project: "system"` 特殊路由 | 無，所有專案統一路由邏輯 |
| 專案目錄結構 | `projects/<name>/agent/`（含 agent 子目錄）| `projects/<name>/`（扁平） |
