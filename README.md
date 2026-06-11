# Agent OS

一套以 Markdown 檔案為核心、驅動 AI Agent 有序執行開發任務的輕量級作業系統骨架。

---

## 啟動方式

在 CLI 對話框輸入以下指令，讓 Agent 讀取規範並進入角色：

```
讀取 agent_manager.md，進入角色後說明當前系統狀態，等待指令。
```

Agent 應依序完成：
1. 讀取 `agent_manager.md` — 載入核心鐵律與主路由規則
2. 讀取 `agent_state.json` — 確認 `status` / `current_project` / `current_focus`
3. 依 `status` 分流：
   - `idle` / `pending_initialization` / `blocked` → 輸出精簡摘要，等待使用者指令
   - `analyzing_inbox` / `dispatching_tasks` / `doing_task` / `diagnosing_failure` → 載入 `system/roles/` 對應角色 SOP 並執行

---

## 核心需求 (Core Requirements)

1. **中斷與當機恢復**：系統重啟後能精準接續進度，絕對不重複做白工。
2. **歷程絕對可追查**：Agent 的決策與工作軌跡必須留下實體紀錄。
3. **模糊需求轉化**：具備「分析師」大腦，面對模糊需求能先暫停並向人類對齊，確認後先產出計畫書，再切分為具體任務單。
4. **系統與專案完全隔離**：全域系統 (system) 與業務專案 (projects) 的任務流必須物理隔離，互不污染。
5. **嚴守專案規範**：處理專案時，強制讀取專屬的專案記憶與規範，禁止越權。
6. **四階段分工協作**：分析師負責理解需求並產出計畫書；調度員依計畫書建立任務單；執行者 (Worker) 只能切換角色執行，禁止擅自變更架構或生出新任務；診斷員在任務失敗後分類根因，決定重試或升級人工介入。
7. **現況核對（冪等性）**：導入 IaC 精神，執行前必須先檢查實際狀態，目標達成即打勾，防止重複執行。
8. **系統自我升級 (Hot Upgrade)**：系統擴充功能時不需重新自舉，透過全域任務單讓 Agent 自己改寫自己的規則。
9. **極簡自舉 (Genesis Bootstrap)**：僅需 11 個實體檔案作為種子（`agent_manager.md`、`agent_state.json`、`system/inbox/000_bootstrap.md`、`system/roles/` 下四個角色設定檔，以及 `system/templates/` 下四個標準範本），讓系統自己把完整目錄結構蓋出來。
10. **角色職責強制隔離 (Role Boundary Enforcement)**：每個執行角色的唯一目標與絕對禁止事項，必須以獨立實體檔案定義，不得混寫於主規範，確保角色邊界在載入時即被強制執行。

---

## 需求對應解決方法 (Architecture Mapping)

| 核心需求 | 系統解決方法 |
|----------|-------------|
| 1. 中斷恢復 | **狀態指針 + 節點即時存檔**：`agent_state.json` 記住當前關注點；任務執行時將 `[ ]` 打勾為 `[x]` 並即時存檔，重啟後只挑未打勾的執行。 |
| 2. 歷程追查 | **雙軌歷程**：任務依序從 `todo/` → `doing/` → `done/` 物理流轉；需求單與計畫書分別歸檔至 `requirements/` 與 `plans/`；完成摘要追加至 `changelog.md`，三層記錄互補。 |
| 3. 模糊需求轉化 | **四階段分工（Analyze → Dispatch → Execute → Diagnose）**：所有需求統一進入 `inbox/`，Agent 強制先理解並確認「驗收條件」與「任務類型」，主動掃描模糊點後產出中介計畫書，再由調度員轉化為標準任務單。 |
| 4. 系統與專案隔離 | **`current_project` 顯式路由**：`agent_state.json` 的 `current_project` 欄位明確標示作業層級（專案名 / `"system"` / `null`）；所有任務產出必須落在對應層級目錄下，路徑與歸屬雙重鎖定。 |
| 5. 嚴守專案規範 | **主路由依 `current_project` 強制讀取**：啟動時主路由直接依 `current_project` 決定是否載入 `project_memory.md`；若為專案層級則讀取後才能繼續，不讀不動。 |
| 6. 四階段分工協作 | **委派式模型（Analyze → Dispatch → Execute → Diagnose）**：分析師產出計畫書；調度員生成任務單；執行者依 `doing_task.md` 執行驗證；診斷員在失敗時分類根因，決定重試路徑或升級人工介入。 |
| 7. 現況核對 | **宣告式核對（Reality Check）**：Worker 執行 `[ ]` 前必須先確認實際現況；若目標已達成，直接標記 `[x]`，提供最強防呆保護。 |
| 8. 自我升級 | **全域收件匣（Global Inbox）**：升級需求丟入全域 `inbox/`，系統轉化為 `SYS-` 任務，Agent 依規則修改自己的 `agent_manager.md`。 |
| 9. 極簡自舉 | **元需求種子（Meta-Requirement）**：11 個種子檔案（角色設定檔 × 4、範本 × 4、核心規範、狀態指針、自舉需求單）作為起點，Agent 走完一次完整生命週期後，OS 骨架即建置完成。 |
| 10. 角色職責強制隔離 | **獨立角色設定檔（`system/roles/`）**：各執行角色各自存為獨立 Markdown 檔，強制列出「唯一目標」與「絕對禁止」；主路由啟動時動態載入對應角色，職責邊界在讀取瞬間即被套用，無法被其他角色的規則污染。 |

---

## 專案結構

```
/ (Root)
├── agent_state.json            # 全域狀態指針：status / current_project / current_focus
├── agent_manager.md            # 核心運作規範：主路由、核心鐵律、附錄範本索引
│
├── system/                     # 全域系統層：負責 Agent OS 本身的運作與升級
│   ├── inbox/                  # 全域收件匣：系統級別的需求（自舉、熱更新等）
│   ├── roles/                  # 角色設定檔：狀態機各階段的獨立 SOP
│   │   ├── analyzing_inbox.md   # 分析師：校對需求、產出計畫書
│   │   ├── dispatching_tasks.md # 調度員：將計畫書落地為任務單
│   │   ├── doing_task.md        # 執行者：純執行與驗證，禁止修改架構
│   │   └── diagnosing_failure.md# 診斷員：分類失敗原因，決定重試或升級人工介入
│   ├── tasks/
│   │   ├── todo/               # 待執行的系統任務單
│   │   ├── doing/              # 執行中的任務（具備即時存檔機制）
│   │   ├── done/               # 已完成任務（含執行結論與時間）
│   │   ├── blocked/            # 因依賴未解除而卡關的任務
│   │   └── failed/             # 驗證失敗的任務（附錯誤日誌，退回 analyzing_inbox 重新評估）
│   ├── requirements/           # 已歸檔的需求單
│   ├── plans/                  # 已歸檔的計畫書
│   ├── changelog.md            # 系統變更日誌：每次系統任務完成後追加
│   └── templates/              # 標準範本目錄
│       ├── inbox_template.md   # 需求單範本
│       ├── plan_template.md    # 拆解計畫書範本
│       ├── task_template.md    # 任務單範本
│       └── project_memory_template.md  # 專案記憶體範本
│
└── projects/                   # 業務專案層：所有實際開發專案的掛載點
    └── <project-name>/
        ├── agent/                  # Agent 管理層（任務流與專案記憶）
        │   ├── project_memory.md   # 架構快照：技術規範、API 規則（穩定不增長）
        │   ├── changelog.md        # 變更日誌：每次需求完成後追加（可無限延伸）
        │   ├── inbox/              # 專案收件匣
        │   ├── requirements/       # 已歸檔的需求單
        │   ├── plans/              # 已歸檔的計畫書
        │   └── tasks/
        │       ├── todo/
        │       ├── doing/
        │       ├── done/
        │       ├── blocked/
        │       └── failed/
        └── <專案名>_<角色>/        # 程式碼產出（服務子目錄，例：cs3_backend）
```

---

## 新增業務專案 (Project Onboarding)

當需要讓 Agent OS 管理一個新的業務專案時，依序執行以下步驟：

### 步驟一：建立專案目錄

將 `projects/_template/` 完整複製，並以專案名稱重命名：

```
projects/
└── <your-project-name>/   ← 從 _template/ 複製後重命名
    └── agent/
        ├── inbox/
        ├── requirements/
        ├── plans/
        ├── tasks/
        │   ├── todo/
        │   ├── doing/
        │   ├── done/
        │   ├── blocked/
        │   └── failed/
        ├── project_memory.md   ← 需填寫（見步驟二）
        └── changelog.md
```

### 步驟二：填寫 `project_memory.md`

依 `system/templates/project_memory_template.md` 格式填寫，內容只放**穩定不變動**的架構快照：

- **核心身分**：專案定位、主要語言 / 框架
- **架構快照**：服務拆分、目錄結構
- **基礎設施**：資料庫、容器、外部 API
- **命名與開發慣例**：服務子目錄命名（格式：`<專案名>_<角色>`）、API 風格、分支策略

> 禁止寫入歷史紀錄或除錯日誌，這些應進入 `changelog.md`。

### 步驟三：建立第一張需求單並啟動流程

1. 依 `system/templates/inbox_template.md` 格式，在 `projects/<your-project-name>/agent/inbox/` 建立第一張需求單。
2. 更新 `agent_state.json`，將 `current_project` 設為專案名稱、`status` 設為 `analyzing_inbox`、`current_focus` 指向該需求單。
3. 啟動 Agent，系統將自動進入分支 B 執行。

```json
{
  "status": "analyzing_inbox",
  "current_project": "your-project-name",
  "current_focus": "projects/your-project-name/agent/inbox/REQ-001.md",
  "last_updated": "YYYY-MM-DDTHH:MM:SSZ"
}
```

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
- **雙軌記憶**拆分職責：`project_memory.md` 僅保留架構快照（穩定不增長）；每次任務完成的摘要改追加至 `changelog.md`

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
| 記憶體管理 | `project_memory.md` 持續追加 | 雙軌（快照覆寫 + changelog 追加）|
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
- **三道交接關卡（鐵律 8 改寫）**：
  - 交叉驗證（入口）— 每個角色 SOP 第 0 步驗證上一角色產出，利用新 context 的集中注意力互相查核
  - 檔尾自檢清單（出口）— 各角色檔結尾新增 3–6 項清單，交接前逐項標 `[x]` 並附實際證據（位置效應：結尾最不易被遺忘）
  - 交接憑證 — JSON Block 強制 `evidence` 欄位，必須引用實際檔案內容，禁止憑記憶填寫（不寫入 `agent_state.json`，state 檔維持四欄位）
- **記錄即閘門**：`task_template.md` 新增 `## 0. 初始紀錄`（未填寫禁止執行步驟）與「驗證紀錄」（必須貼實際指令輸出，僅寫「已通過」視為未驗證）；下一步的輸入即上一步的紀錄，跳步在結構上不可行

#### 問題六：諮詢與確認資訊被誤判為需求，觸發建單

**v2.3**：CLI 互動預設「使用者輸入 = 需求」，諮詢需靠 `[Q]` 前綴或 Agent 自行猜測豁免，負擔在使用者、判斷靠猜測。

**v3.6 改動（鐵律 9 改寫為「互動模式路由」）**：
- 預設反轉：諮詢模式（唯讀）為常態，任何 `status` 下可用、不進狀態機、不觸發中斷偵測
- 建單僅限明確觸發詞，或 Agent 詢問後取得明確同意；模糊地帶一律留在諮詢
- 新增橋接：「把討論結論整理成需求單」可將對話收斂為標準需求單再走建單流程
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
| 標準範本數量 | 2 個（inbox、task）| 4 個（新增 plan、project_memory）|
| `agent_state.json` 欄位數 | 2 | 3（新增 `current_project`）|
| 交接查核 | 輸出 JSON Block 即可 | 三道關卡（交叉驗證 / 自檢清單 / 交接憑證）|
| 角色互查 | 無 | 四角色 SOP 均有入口交叉驗證 |
| 任務小流程 | 依賴執行者自覺 | 初始紀錄 / 驗證紀錄為範本強制區塊，記錄即閘門 |
| 驗證證明 | 無格式要求 | 必須貼實際指令輸出 |
| CLI 互動預設 | 預設視為需求，`[Q]` 豁免 | 預設諮詢（唯讀），明確觸發才建單 |
| 討論轉需求 | 無定義 | 橋接機制（討論結論 → 標準需求單）|
