# Agent OS

一套以 Markdown 檔案為核心、驅動 AI Agent 有序執行開發任務的輕量級作業系統骨架。

---

## 啟動方式

每次對話開始時，將 `agent_boot.md` 的內容作為系統提示貼入，或輸入以下啟動指令：

```
讀取 agent_boot.md，進入角色後說明當前系統狀態，等待指令。
```

Agent 會依序完成：
1. 讀取 `agent_boot.md` — 載入路由邏輯與核心鐵律
2. 讀取 `system/agent_config.json` — 建立本次可用外部代理清單（檔案不存在則略過）
3. 讀取 `agent_state.json` — 確認 `status` / `current_project` / `current_focus`
4. 依 `status` 分流：
   - `idle` / `pending_initialization` / `blocked` → 輸出精簡摘要，等待使用者指令
   - `analyzing_inbox` / `dispatching_tasks` / `doing_task` / `verifying_output` / `diagnosing_failure` → 載入 `system/roles/` 對應角色 SOP 並執行

---

## CLI 整合

Agent OS 的設計以 **每次對話讀一份短檔案** 為核心，兼容任何支援系統提示或文件載入的 AI CLI，不需要改變既有操作習慣。

### Claude Code

在專案根目錄建立 `CLAUDE.md`，內容只需一行：

```
@agent_boot.md
```

Claude Code 每次啟動時會自動載入 `CLAUDE.md`，Agent OS 即自動就位，無需額外輸入任何啟動指令。

### Gemini CLI

在專案根目錄建立 `GEMINI.md`，貼入 `agent_boot.md` 的完整內容，Gemini CLI 啟動時會自動載入。

或於每次對話開始時執行：

```bash
gemini --system-prompt "$(cat agent_boot.md)"
```

### OpenAI Codex CLI

於每次對話開始時執行：

```bash
codex --instructions "$(cat agent_boot.md)"
```

或在 Codex 支援的設定檔（`AGENTS.md`）中貼入 `agent_boot.md` 的完整內容。

### 其他 CLI

任何支援系統提示的 CLI，通用啟動指令為：

```
讀取 agent_boot.md，進入角色後說明當前系統狀態，等待指令。
```

> **會話邊界原則：** 每個 workflow 階段（分析 / 調度 / 執行 / 驗證 / 診斷）完成後，Agent 會輸出 `[WAITING_FOR_USER_INPUT]` 並停止。建議在此重新開啟對話並重貼系統提示，讓模型從乾淨狀態繼續，避免長上下文導致規則稀釋。`agent_boot.md` 僅 71 行，重貼成本極低。

---

## 核心問題與解決方案

### P1｜AI 的工作記憶問題
每次對話結束，AI 失去所有專案脈絡：架構決策、命名慣例、技術棧限制。下次執行時從零開始，容易做出與前次矛盾的決策，架構隨時間悄悄漂移。

**解法：** `project_memory.md` 作為「當前真相」快照（強制在任務前讀取，有架構變動即覆寫）；`instance_log.md` 保存任務完成歷史；每次需求完成後強制重讀 memory 逐區塊核查，確保快照不過期。

---

### P2｜長對話後 AI 退化為問答模式
對話越長，早期的系統提示被後續內容稀釋，AI 開始依賴對話慣性而非規範，從有序執行退化為隨意回答，任務邊界消失。

**解法：** `agent_boot.md` 僅 71 行，包含完整路由邏輯與 4 條核心鐵律，每次對話重貼即可從乾淨狀態啟動；角色細節（`system/roles/`）按需載入，不佔用核心上下文；每個 workflow 階段完成後停止，建議重開對話繼續。

---

### P3｜AI 自我驗證等同沒有驗證
執行者與驗證者為同一個 AI、同一個 context，傾向相信自己做對了。「看起來沒問題」不等於真的通過驗收條件，確認偏誤是結構性缺陷，無法靠提示詞解決。

**解法：** `verifying_output` 角色以對抗立場獨立審查：context 刻意被切小（只讀驗收標準、輸出摘要、固定對抗清單，禁讀執行過程），消除確認偏誤；可接入不同廠商 AI CLI 作為 verifier，從模型層面隔離偏誤來源。

---

### P4｜模糊需求直接進入執行
沒有明確驗收條件就開始執行，AI 自行填補歧義、選擇技術方向，等做完才發現方向錯誤，大量返工。

**解法：** `analyzing_inbox` 角色在執行前強制澄清：被動校驗（驗收條件與任務類型必填）+ 主動掃描歧義（歧義驗收條件、未指定技術方向、邊界不清楚）；產出計畫書作為人工審核的中介產物，確認後才進入執行。

---

### P5｜任務中斷後狀態不明，難以精準接續
對話關閉、系統重啟或上下文超限後，不清楚哪些步驟已完成、哪些還沒執行，容易重複執行或遺漏，無法安全接續。

**解法：** `agent_state.json` 記錄精確的恢復指針（status / current_project / current_focus）；任務單物理流轉（`todo/` → `doing/` → `done/`）確保狀態可觀察；`[ ]` 步驟即時打勾存檔，重啟後只執行未完成的步驟（冪等性）。

---

### P6｜多服務開發的跨服務盲點
修改 Service A 的程式碼時，AI 不知道 Service B 的介面契約，容易產生靜默的破壞性變更，直到整合測試才發現問題。

**解法：** `project_memory.md` 的 `Linked Projects` 欄位指定關聯服務；Agent 載入主專案後自動讀取關聯服務 memory 作為唯讀背景脈絡，執行時遵守其介面契約；跨服務修改需求必須拆分為各自獨立需求單，確保邊界清晰。

---

### P7｜異質 AI 工具各自為政，無統一工作流
Claude 負責分析、Codex 執行程式碼、Gemini 做驗證，各自獨立使用，沒有協調機制，驗證者與執行者來自同一廠商時偏誤來源相同。

**解法：** `system/agent_config.json` 統一管理所有外部 AI CLI，按角色（executor / verifier）啟用；`verifying_output` 優先調用外部 verifier（不同廠商 → 偏誤來源獨立），CLI 失敗時自動 fallback；`CLAUDE.md` / `GEMINI.md` / `AGENTS.md` 讓各 CLI 無縫銜接同一套工作流。

---

### P8｜現有大型程式碼庫難以快速納入 AI 工作流
手動描述企業級程式碼庫的技術棧、服務邊界、基礎設施往往費時且不完整，AI 在認知殘缺的情況下開始執行，風險極高。

**解法：** 「引入專案」指令觸發遞迴掃描：自動找出所有 manifest 檔（`package.json`、`go.mod`、`*.csproj` 等）、容器設定、環境設定與各層 `README.md`，依目錄分組識別服務邊界，草擬 `project_memory.md` 後等待人工確認，不強制接受掃描結果。

---

## 專案結構

```
/ (Root)
├── agent_state.default.json    # Schema 種子（origin 管理）：schema_version + 欄位預設值
├── agent_state.json            # 全域狀態指針（instance 持有，gitignore）：status / current_project / current_focus / schema_version
├── agent_boot.md               # 會話入口（每次對話貼入）：路由邏輯 + 核心鐵律
├── agent_manager.md            # 詳細流程手冊（按需載入）：外部專案引入、建單流程、範本索引
│
└── system/                     # 全域系統層：負責 Agent OS 本身的運作與升級
    ├── agent_config.default.json # 外部代理設定種子（origin 管理）：代理結構預設值
    ├── agent_config.json       # 外部代理開關（instance 持有，gitignore）：enabled / command / roles
    ├── instance_log.md         # 系統任務執行記錄（instance 持有，gitignore）
    ├── inbox/                  # 全域收件匣：系統級別的需求（自舉、熱更新等）
    ├── roles/                  # 角色設定檔：狀態機各階段的獨立 SOP
    │   ├── analyzing_inbox.md   # 分析師：校對需求、主動掃描模糊點、產出計畫書
    │   ├── dispatching_tasks.md # 調度員：將計畫書落地為任務單
    │   ├── doing_task.md        # 執行者：純執行與驗證，可委派外部 executor 代理
    │   ├── verifying_output.md  # 驗證者：對抗裁判，優先調用外部 verifier 代理
    │   └── diagnosing_failure.md# 診斷員：分類失敗原因，決定重試或升級人工介入
    ├── tasks/
    │   ├── todo/               # 待執行的系統任務單
    │   ├── doing/              # 執行中的任務（具備即時存檔機制）
    │   ├── done/               # 已完成任務（含執行結論與驗證裁決）
    │   ├── blocked/            # 因依賴未解除而卡關的任務（不含失敗任務）
    │   └── failed/             # 驗證失敗的任務（附錯誤日誌，退回 analyzing_inbox）
    ├── requirements/           # 已歸檔的需求單
    ├── plans/                  # 已歸檔的計畫書
    ├── changelog.md            # 系統版本歷史（origin 維護，僅記錄版本升級）
    └── templates/              # 標準範本目錄
        ├── inbox_template.md            # 需求單範本
        ├── plan_template.md             # 拆解計畫書範本（含 Preferred-Executor 欄位）
        ├── task_template.md             # 任務單範本（含輸出摘要與驗證裁決區塊）
        └── project_memory_template.md   # 專案記憶體範本（含 Project Type / Project Root / Linked Projects）

projects/                       # 業務專案層：所有實際開發專案的掛載點
└── <project-name>/
    ├── agent/                  # Agent 管理層（任務流與專案記憶，永遠在系統內）
    │   ├── project_memory.md   # 架構快照：技術規範、Project Root、Linked Projects（關聯服務唯讀感知）
    │   ├── changelog.md        # 專案版本日誌（人工維護，記錄重大版本變更）
    │   ├── instance_log.md     # 任務執行記錄：每次需求完成後追加（gitignore，不納入版控）
    │   ├── inbox/              # 專案收件匣
    │   ├── requirements/       # 已歸檔的需求單
    │   ├── plans/              # 已歸檔的計畫書
    │   └── tasks/
    │       ├── todo/
    │       ├── doing/
    │       ├── done/
    │       ├── blocked/
    │       └── failed/
    └── <專案名>_<角色>/        # 程式碼產出（internal 專案，服務子目錄例：cs3_backend）
                                # external 專案時，程式碼位於 project_memory.Project Root
```

---

## 新增業務專案 (Project Onboarding)

### 方式一：Internal 專案（程式碼在系統目錄內）

適合新建專案，或希望把整個專案放進 Agent OS 管理的情況。

**步驟一：建立專案目錄**

```
projects/
└── <your-project-name>/
    └── agent/
        ├── inbox/
        ├── requirements/
        ├── plans/
        ├── tasks/{todo,doing,done,blocked,failed}/
        ├── project_memory.md   ← 需填寫（見步驟二）
        └── changelog.md
```

**步驟二：填寫 `project_memory.md`**

依 `system/templates/project_memory_template.md` 格式填寫：

```markdown
**Project Type:** internal
**Project Root:** N/A
**Linked Projects:** N/A
```

其餘欄位填入架構快照（核心身分、服務拆分、基礎設施、命名慣例）。禁止寫入歷史紀錄或除錯日誌。
若此專案需感知其他已引入服務（如共用 Auth 服務），在 `Linked Projects` 填入對應專案名稱（逗號分隔）。

---

### 方式二：External 專案（程式碼在系統目錄外）

適合程式碼已存在於其他路徑、不想搬移的情況。只有 Agent 管理記憶放進系統，程式碼原地不動。

**步驟：使用「引入專案」指令**

在 Agent idle 狀態下輸入：

```
引入專案 <name>
```

Agent 會詢問程式碼根目錄路徑，接著自動執行：
1. 建立 `projects/<name>/agent/` 完整子目錄結構
2. **遞迴掃描專案**：找出所有 manifest 檔（`package.json`、`go.mod`、`*.csproj` 等）、容器設定（`Dockerfile`、`docker-compose*.yml`）、環境設定（`.env.example`）及各層 `README.md`，依目錄分組自動辨識服務邊界
3. 草擬 `project_memory.md` 並輸出供確認，同時詢問是否有需要連結的關聯專案（Linked Projects）
4. 確認後寫入 `project_memory.md` 與空白 `changelog.md`

完成後，將需求單放入 `projects/<name>/agent/inbox/` 即可開始。

**Linked Projects（跨服務感知）：**

若多個獨立服務需要互相感知（例如 API Gateway 需要了解下游服務的介面），可在引入時指定關聯：

```markdown
**Project Type:** external
**Project Root:** /Users/Kevin/source_code/api-gateway
**Linked Projects:** auth-service, user-service
```

Agent 執行 `api-gateway` 任務時，會同時讀取 `auth-service` 與 `user-service` 的 `project_memory.md` 作為唯讀背景脈絡，確保不產生跨服務衝突。各服務仍保持獨立任務佇列，互不干涉。

---

### 啟動流程（兩種方式共用）

1. 依 `system/templates/inbox_template.md` 格式，在 `projects/<name>/agent/inbox/` 建立第一張需求單。
2. 更新 `agent_state.json`：

```json
{
  "status": "analyzing_inbox",
  "current_project": "your-project-name",
  "current_focus": "projects/your-project-name/agent/inbox/REQ-001.md",
  "last_updated": "YYYY-MM-DDTHH:MM:SSZ"
}
```

3. 啟動 Agent，系統將自動進入分支 B 執行。

---

## 外部代理設定 (External Agents)

編輯 `system/agent_config.json` 新增代理條目：

```json
{
  "external_agents": {
    "codex": {
      "enabled": true,
      "command": "codex",
      "roles": ["verifier"],
      "description": "OpenAI Codex CLI，用於對抗驗證"
    }
  }
}
```

| 欄位 | 說明 |
|------|------|
| `enabled` | `true` 啟用，`false` 停用，修改後下次喚醒即生效 |
| `command` | CLI 可執行的命令名稱 |
| `roles` | `verifier`：擔任對抗裁判；`executor`：擔任程式碼執行者；可同時指定兩者 |
| `description` | 人類可讀描述，不影響執行 |

**Verifier 代理**：`verifying_output` 啟動時自動偵測，優先使用外部代理審查，CLI 失敗或回應無法解析時自動 fallback 至內建自行審查流程。

**Executor 代理**：在任務單 `Preferred-Executor` 欄位填入代理名稱，`doing_task` 執行步驟時委派給該 CLI，輸出結果套用後繼續後續流程。

---

## 版本演進

### v1.0 → v2.3

#### 問題一：任務「完成」缺乏驗證

**v1.0**：任務步驟打完 `[x]` 即搬入 `done/`，無任何機制確認程式碼真的正確。

**v2.3 改動**：
- 任務單新增強制 `## Verification` 區塊，需對應 inbox 的驗收條件
- Code 類型細分兩級：**輕量驗證（Static/Build）** 適用環境未啟動時；**完整驗證（Runtime/E2E）** 適用服務運行時
- 驗證失敗不得生成新任務，必須填入錯誤日誌 → 移至 `tasks/failed/` → 退回重新評估

#### 問題二：project_memory.md 持續膨脹

**v1.0**：每完成一個需求就往 `project_memory.md` 追加，架構說明與工作日誌混雜，context 壓力隨時間遞增。

**v2.3 改動**：
- **雙軌記憶**拆分職責：`project_memory.md` 僅保留架構快照（穩定不增長）；每次任務完成的摘要改追加至 `instance_log.md`（不納入版控）

#### 問題三：inbox 無結構，驗收標準不明確

**v1.0**：inbox 由對話人工總結，格式不固定，部分需求缺乏可測試的驗收標準。

**v2.3 改動**：
- 所有需求單與任務單強制標示 **任務類型（Code / Doc / Infra）**
- inbox 必須包含「驗收條件（可測試、可觀察）」，否則分析師暫停提問
- 新增 `system/templates/` 標準範本（`inbox_template.md`、`task_template.md`），統一格式

#### v1.0 vs v2.3 對照表

| 項目 | v1.0 | v2.3 |
|------|------|------|
| 強制驗證 | 無 | `## Verification` 兩級（Static / Runtime）|
| 記憶體管理 | `project_memory.md` 持續追加 | 雙軌（快照覆寫 + instance_log 追加）|
| 任務可追溯性 | 無 | 任務單新增 `Source: REQ-XXX` 欄位 |
| 架構層隔離 | 無 | 單張任務不可跨越不同架構層 |
| 驗證失敗出口 | 無定義 | `tasks/failed/` + 退回重評估 |
| 標準範本 | 無 | `inbox_template.md`、`task_template.md` |

---

### v2.3 → v3.6

#### 問題一：單一狀態職責過重，SOP 全部內嵌

**v2.3**：`processing_inbox` 單一狀態同時負責理解需求、產出計畫、建立任務單、執行程式碼，職責過重；所有 SOP 內嵌於 `agent_manager.md`，隨迭代持續膨脹。

**v3.6 改動**：
- `processing_inbox` 拆分為四個獨立角色，各自職責嚴格隔離：
  - `analyzing_inbox`（分析師）— 只產出計畫書，禁止建立任務單
  - `dispatching_tasks`（調度員）— 只落地任務單，禁止分析判斷
  - `doing_task`（執行者）— 只執行與驗證，禁止修改架構或生成新任務
  - `diagnosing_failure`（診斷員）— 只分類失敗原因，決定重試或升級
- 每個角色的 SOP 抽離為獨立實體檔案 `system/roles/*.md`，`agent_manager.md` 僅保留主路由

#### 問題二：需求模糊直接進入執行，無中介審閱點

**v2.3**：需求直接轉任務單，無中介產物可供人工審閱；模糊需求的偵測僅靠欄位是否齊全（被動校驗）。

**v3.6 改動**：
- 新增計畫書 `REQ-XXX_plan.md` 作為分析與調度的中介產物，可供人工審閱後再繼續
- `analyzing_inbox` Step 1 新增主動模糊度掃描：偵測歧義驗收條件、未指定技術方向、邊界不清楚，任一成立即中斷提問

#### 問題三：失敗路由缺乏診斷，`blocked/` 語義混亂

**v2.3**：驗證失敗直接退回重新分析，無診斷分類；`blocked/` 混放依賴未就緒與執行失敗的任務；Retry ≥ 3 直接鎖定無明確紀錄。

**v3.6 改動**：
- 新增 `diagnosing_failure` 角色，失敗後先分類再路由：執行問題（Retry < 3）→ `analyzing_inbox` 產修復計畫；邏輯問題或超過重試上限 → 標記 `[ESCALATE]`，輸出 `blocked`
- `blocked/` 語義純化：**僅存放依賴未就緒的任務**，失敗任務統一留在 `failed/`

#### 問題四：專案歸屬依賴路徑隱式推斷

**v2.3**：專案歸屬從路徑隱式推斷，Agent 行為不一致；`agent_state.json` 無專案欄位。

**v3.6 改動**：
- `agent_state.json` 新增 `current_project` 欄位（專案名 / `"system"` / `null`），顯式標示歸屬層級
- Memory 鐵律三子規則：絕對優先讀取、覆寫取代疊加、Log 分離

#### 問題五：流程遵循純靠提示詞紀律，長 context 下大小流程仍會被遺漏

**v2.3**：鐵律全靠「告訴 LLM 要遵守」，無任何結構性查核；角色交接僅輸出 JSON 宣稱完成，無憑證；任務的初始紀錄、執行紀錄、驗證紀錄依賴執行者自覺。

**v3.6 改動**：
- **三道交接關卡（鐵律 8 改寫）**：交叉驗證（入口）、檔尾自檢清單（出口）、交接憑證（`evidence` 欄位）
- **記錄即閘門**：`task_template.md` 新增 `## 0. 初始紀錄`（未填寫禁止執行步驟）與「驗證紀錄」（必須貼實際指令輸出）

#### 問題六：諮詢與確認資訊被誤判為需求，觸發建單

**v2.3**：CLI 互動預設「使用者輸入 = 需求」，諮詢需靠 `[Q]` 前綴或 Agent 自行猜測豁免。

**v3.6 改動（鐵律 9 改寫為「互動模式路由」）**：
- 預設反轉：諮詢模式（唯讀）為常態，任何 `status` 下可用
- 建單僅限明確觸發詞，模糊地帶一律留在諮詢
- `[Q]` 前綴保留為強制諮詢保險

#### v2.3 vs v3.6 對照表

| 項目 | v2.3 | v3.6 |
|------|------|------|
| 執行角色數量 | 1 個（`processing_inbox`）| 4 個（分析 / 調度 / 執行 / 診斷）|
| 角色 SOP 位置 | 內嵌於 `agent_manager.md` | 獨立於 `system/roles/` |
| 需求模糊偵測 | 被動校驗（欄位齊全即過）| 主動掃描（歧義 / 未指定方向 / 邊界不清）|
| 中介產出物 | 無 | 計畫書 `REQ-XXX_plan.md`（可人工審閱）|
| 失敗診斷 | 無，直接退回重分析 | `diagnosing_failure` 分類後路由 |
| `blocked/` 語義 | 混放依賴未就緒與失敗任務 | 純化為「依賴未就緒」，失敗留 `failed/` |
| 專案歸屬判斷 | 從路徑隱式推斷 | `current_project` 欄位顯式標示 |
| 交接查核 | 輸出 JSON Block 即可 | 三道關卡（交叉驗證 / 自檢清單 / 交接憑證）|
| CLI 互動預設 | 預設視為需求，`[Q]` 豁免 | 預設諮詢（唯讀），明確觸發才建單 |

---

### v3.6 → v4.0

#### 問題一：執行者自我驗證存在確認偏誤

**v3.6**：`doing_task` 自行執行並自行驗證，同一個 context、同一個模型，傾向相信自己做對了。

**v4.0 改動**：
- 新增第五個角色 **`verifying_output`（輸出驗證者）**，在 `doing_task` 與 `done/` 之間插入獨立審查關卡
- **對抗裁判設計**：驗證者的 context 刻意被切小，只能讀三個輸入（驗收標準、輸出摘要、固定對抗清單），無法繼承執行者的確認偏誤
- **固定對抗清單（A~E）**：AC 覆蓋率、驗證品質、邊界條件、範圍符合、副作用——五個方向逐一套用，等效 Tekton Build Day 專案的「20 個測試」
- 任務單新增 `## 2.5 輸出摘要` 區塊（執行者填寫，強迫結構化自我審閱）與 `## 驗證裁決 (Verdict)` 區塊（驗證者填寫，禁止其他角色修改）

#### 問題二：驗證固定由同廠商 AI 執行，存在模型層面偏誤

**v3.6**：所有角色均由啟動 Agent OS 的同一個 AI 執行，Claude 審查 Claude 的輸出，偏誤來源相同。

**v4.0 改動**：
- 新增 **`system/agent_config.json`** 外部代理開關，支援任何安裝於本機的 AI CLI（Codex、Gemini CLI 等）
- `verifying_output` 優先使用外部 verifier 代理執行對抗審查（不同廠商模型 → 偏誤來源獨立），CLI 失敗時自動 fallback 至內建流程
- `doing_task` 支援將執行步驟委派給外部 executor 代理，任務單透過 `Preferred-Executor` 欄位指定

#### 問題三：業務專案必須整體搬入系統目錄

**v3.6**：所有專案的程式碼都必須放在 `projects/<name>/` 下，與 Agent OS 綁定，限制靈活性。

**v4.0 改動**：
- **雙路徑拆分**：`<AGENT_ROOT>`（`projects/<name>/agent/`，永遠在系統內）與 `<CODE_ROOT>`（程式碼實際位置）分離
- `project_memory.md` 新增 `Project Type`（internal / external）與 `Project Root`（external 時為絕對路徑）欄位
- idle 狀態新增 **「引入專案」** 指令：一行指令自動建立 `agent/` 目錄結構與初始 project_memory，程式碼原地不動

#### v3.6 vs v4.0 對照表

| 項目 | v3.6 | v4.0 |
|------|------|------|
| 執行角色數量 | 4 個 | 5 個（新增 `verifying_output`）|
| 驗證方式 | 執行者自行驗證 | 獨立驗證者對抗審查（context 隔離）|
| 驗證偏誤 | 同模型確認偏誤 | 可接入不同廠商 AI 消除模型層偏誤 |
| 外部代理支援 | 無 | `agent_config.json` 管理，逐一開關 |
| 任務單區塊數 | 4 個 | 6 個（新增輸出摘要、驗證裁決）|
| 計畫書欄位 | 6 欄 | 7 欄（新增 Preferred-Executor）|
| 專案程式碼位置 | 必須在系統目錄內 | 支援 external（CODE_ROOT 指向外部路徑）|
| 引入既有專案 | 手動建立目錄結構 | `引入專案` 指令一步完成 |
| 種子檔案數量 | 11 個 | 13 個（新增 `verifying_output.md`、`agent_config.json`）|
| CLI 失敗保護 | 無外部代理 | 外部 CLI 失敗自動 fallback 自行審查 |

---

### v4.0 → v4.1

#### 問題一：規範體積過大，長上下文下 Agent 退化為問答模式

**v4.0**：`agent_manager.md` 同時承載路由邏輯與詳細流程，約 160 行，需在整個對話生命週期中持續記住，長上下文後模型開始依賴對話慣性而非規範。

**v4.1 改動**：
- **拆分啟動腦**：路由邏輯與 4 條核心鐵律抽離為 `agent_boot.md`（71 行），每次對話貼入；詳細流程（外部專案引入、建單流程）留於 `agent_manager.md` 按需載入
- **會話邊界原則**：每個階段完成後 Agent 輸出 `[WAITING_FOR_USER_INPUT]` 停止，重新對話重貼 `agent_boot.md` 可從乾淨狀態繼續
- **跨 CLI 整合說明**：新增 CLI 整合章節，涵蓋 Claude Code（`CLAUDE.md`）、Gemini CLI（`GEMINI.md`）、Codex CLI，使用者不需改變操作習慣

#### 問題二：引入外部專案時 project_memory 為空白，需手動填寫

**v4.0**：「引入專案」指令建立空白 `project_memory.md`，使用者需自行填寫技術棧與架構，容易遺漏或不完整。

**v4.1 改動**：
- **遞迴掃描引入**：自動遞迴搜尋所有 manifest 檔（`package.json`、`go.mod`、`*.csproj` 等，排除 `node_modules/`）、容器設定、環境設定與各層 README，依目錄分組識別服務邊界
- 草擬 `project_memory.md` 後輸出供使用者確認，**確認後才寫入**，不強制接受

#### 問題三：project_memory、changelog 未隨任務完成更新

**v4.0**：`doing_task` 僅在「涉及架構變動時」才更新 `project_memory.md`，由 Agent 自行判斷是否更新，實際上幾乎不更新。

**v4.1 改動**：
- **強制記憶核查**：每次需求完成後，`doing_task` 必須重新讀取 `project_memory.md` 逐區塊核查，有差異即覆寫；核查結論（「無變動」或「已更新 X 區塊」）一併寫入 `instance_log.md`

#### 問題四：多服務專案缺乏跨服務感知機制

**v4.0**：各專案完全隔離，處理 A 服務任務時無法感知 B 服務的介面契約與技術棧，容易產生跨服務衝突。

**v4.1 改動**：
- **Linked Projects**：`project_memory.md` 新增 `Linked Projects` 欄位，列出關聯服務名稱
- Agent 載入主專案 memory 後自動讀取關聯服務的 memory 作為唯讀上下文；關聯服務的介面契約與技術棧邊界納入任務執行的約束條件
- 嚴格唯讀原則：關聯服務僅感知，任何跨服務修改需求必須拆分為各自獨立需求單

#### v4.0 vs v4.1 對照表

| 項目 | v4.0 | v4.1 |
|------|------|------|
| 每次對話必讀規範 | `agent_manager.md`（160 行）| `agent_boot.md`（71 行）|
| 詳細流程位置 | 混於核心規範 | `agent_manager.md` 按需載入 |
| 外部專案引入 | 空白 `project_memory.md` | 遞迴掃描後草擬，確認才寫入 |
| project_memory 更新 | 自行判斷，多數不更新 | 每次需求完成強制核查 |
| 多服務感知 | 無 | Linked Projects 唯讀上下文 |
| 種子檔案數量 | 13 個 | 14 個（新增 `agent_boot.md`）|

---

### v4.1 → v4.2

#### 問題：origin 升版與 instance 執行記錄產生 merge 衝突

**v4.1**：`system/changelog.md` 同時承擔版本歷史（origin 寫入）與任務執行記錄（instance 寫入）；`agent_state.json` 由 origin 種子與 instance 運行狀態共用同一個檔案，每次 pull 升版必然衝突。

**v4.2 改動**：
- **instance_log 拆離**：任務執行記錄改寫入 `instance_log.md`（gitignore），`changelog.md` 純留版本歷史由 origin 維護，兩者不再共用同一個寫入位置
- **agent_state schema 版本化**：新增 `agent_state.default.json`（origin 管理 schema 種子）；`agent_state.json` 改為 instance 持有並加入 `schema_version` 欄位；啟動時自動比對版本，不符時詢問使用者選擇遷移方式

#### v4.1 vs v4.2 對照表

| 項目 | v4.1 | v4.2 |
|------|------|------|
| 任務執行記錄 | 寫入 `changelog.md`（與版本歷史共用）| 寫入 `instance_log.md`（gitignore，不參與 merge）|
| agent_state 管理 | origin seed + instance 共用一個檔案 | 拆為 `default.json`（schema）+ `agent_state.json`（instance，gitignore）|
| schema 版本感知 | 無 | `schema_version` 欄位，啟動時自動比對並詢問遷移方式 |
| 升版 merge 衝突 | changelog 與 agent_state 必衝突 | 消除：兩個衝突根源均移出 merge 路徑 |
| 種子檔案數量 | 14 個 | 15 個（新增 `agent_state.default.json`）|

---

### v4.2 → v4.3

#### 問題：instance 客製的 agent_config.json 與 origin 升版衝突

**v4.2**：`system/agent_config.json` 為 origin seed（版控），instance 完成 SYS-001（加入 Codex 代理）後客製此檔，pull 升版時與 origin 版本衝突。

**v4.3 改動**：
- **agent_config.default.json**：origin 改用 `system/agent_config.default.json` 作為外部代理設定種子；`system/agent_config.json` 改為 instance 持有（gitignore）；啟動時若不存在則自動從 default 複製建立

#### v4.2 vs v4.3 對照表

| 項目 | v4.2 | v4.3 |
|------|------|------|
| agent_config 管理 | origin seed + instance 共用一個檔案 | 拆為 `default.json`（seed）+ `agent_config.json`（instance，gitignore）|
| instance 持有檔案 | agent_state.json、instance_log.md | 新增 system/agent_config.json |
| origin default seeds | agent_state.default.json | 新增 system/agent_config.default.json |
| 升版 merge 衝突 | agent_config 客製後升版必衝突 | 消除 |
| 種子檔案數量 | 15 個 | 16 個（新增 `system/agent_config.default.json`）|
