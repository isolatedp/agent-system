# Agent OS 詳細流程手冊 v4.2

> 本檔由 Agent 在特定流程觸發時按需讀取，不作為每次會話的系統提示入口。
> 每次會話請使用 `agent_boot.md`。

---

## 外部專案引入流程

當分支 A 收到「引入專案」或同義表達（含目標名稱）時，依序執行：

1. 若使用者未提供程式碼根目錄路徑，詢問並等待輸入。
2. 建立 `projects/<name>/agent/` 完整子目錄結構：`inbox/`、`tasks/todo/`、`tasks/doing/`、`tasks/done/`、`tasks/blocked/`、`tasks/failed/`、`requirements/`、`plans/`。
3. **掃描專案：** 以下列策略遞迴掃描 `<CODE_ROOT>`，不限深度，僅針對有意義的目標檔案：
   - **Manifest 檔（識別服務邊界與技術棧）：** 遞迴找出所有 `package.json`（排除 `node_modules/`）、`go.mod`、`requirements.txt`、`Cargo.toml`、`composer.json`、`pom.xml`、`*.csproj`、`*.sln`、`build.gradle`，依所在目錄分組，每組視為一個服務或模組邊界。
   - **容器與基礎設施：** 遞迴找出所有 `Dockerfile`、`docker-compose*.yml`、`k8s/`、`helm/`、`charts/` 目錄下的 `values.yaml` 及 `*.yaml`。
   - **環境設定：** 遞迴找出所有 `.env.example`、`.env.*.example`。
   - **說明文件：** 讀取根目錄 `README.md` 及每個已識別服務目錄下的 `README.md`。
   從上述結果提取：各服務技術棧、服務間依賴關係、基礎設施拓撲、啟動指令與既有命名慣例。
4. **草擬 `project_memory.md`：** 依掃描結果填寫核心身分、架構快照、強制規範、基礎設施指令四大區塊，輸出草稿供使用者確認，並詢問：「以上草稿是否正確？可直接回覆修改意見或補充項目。此專案是否有需要連結的已引入關聯專案？（有則提供專案名稱列表；無則填 N/A）」**等待使用者確認或修正後**再寫入檔案。
5. 生成已確認的 `projects/<name>/agent/project_memory.md`（Project Type: external、Project Root: <使用者提供路徑>、Linked Projects: <使用者確認值>）、空白 `projects/<name>/agent/changelog.md` 及空白 `projects/<name>/agent/instance_log.md`。
6. 回報完成訊息，**不修改 `agent_state.json`**，保持 `status: idle`。

---

## 互動升級流程

### 升級條件

升級為建單僅限以下兩種情況：
- a. 使用者明確說出執行意圖觸發詞（如「建單」「立案」「執行這個」「照這個做」）。
- b. 對話已收斂出具體可執行需求時，主動詢問「是否要立案為需求單？」，**取得明確同意**。

模糊地帶一律留在諮詢模式。寧可多問一次，不可擅自建單。
`[Q]` 前綴保留為強制諮詢保險：以 `[Q]` 開頭的輸入無論內容為何，均不得升級為建單。

### 橋接（討論結論 → 需求單）

使用者要求「把剛才的討論整理成需求單」（或同義表達）時，將對話結論收斂為符合 `inbox_template.md` 的需求單（含驗收條件與任務類型），再走以下建單流程。

### 建單流程（僅於升級後執行）

1. **防呆鎖定：** 絕對禁止直接給出解決方案、撰寫程式碼或修改系統配置。
   **若當前 `status` 為執行中狀態（`analyzing_inbox` / `dispatching_tasks` / `doing_task` / `verifying_output` / `diagnosing_failure`）：** 禁止在此切換 `agent_state.json`。告知使用者請自行建立 Inbox 需求單，系統將於下次啟動時由 Branch B 中斷偵測接手處理。
2. **層級判定：** 建單前必須先判斷歸屬層級：
   - **System 級別：** 涉及 Agent OS 規範、`system/templates/`、`system/roles/` 或跨專案工具 → 存入 `system/inbox/`
   - **Project 級別：** 涉及具體應用服務、業務邏輯或特定專案環境 → 存入 `projects/<專案名>/agent/inbox/`。**若無法從對話辨識出具體專案名稱，必須立即中斷並詢問使用者，取得確認後才允許建單。**
3. **狀態切換：** 需求單建立後，更新 `agent_state.json`：`status` → `analyzing_inbox`、`current_project` → `"system"` 或對應專案名稱、`current_focus` → 需求單路徑、`last_updated` → 當前 ISO 8601 時間。
4. **輸出與中斷：** 輸出狀態交接 JSON Block 與 `[WAITING_FOR_USER_INPUT]`，**隨後立即停止**。

---

## 附錄：標準範本

實體檔案存放於 `system/templates/`，為格式規範參考：
- `inbox_template.md` — 需求單格式
- `plan_template.md` — 計畫書格式
- `task_template.md` — 任務單格式
- `project_memory_template.md` — 專案記憶體格式
