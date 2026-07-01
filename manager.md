# Agent OS 詳細流程手冊 v1.0

> 本檔由 Agent 在特定流程觸發時按需讀取，不作為每次會話的系統提示入口。
> 每次會話請使用 `boot.md`。

---

## 外部專案引入流程

當分支 A 收到「引入專案」或同義表達時，依序執行：

1. 若使用者未提供程式碼根目錄路徑，詢問並等待輸入。
2. 詢問是否有需要連結的關聯專案（Cross-Projects）。
3. 建立 `projects/<name>/` 完整子目錄結構：`inbox/`、`tasks/todo/`、`tasks/doing/`、`tasks/done/`、`tasks/blocked/`、`tasks/failed/`、`requirements/`、`plans/`。
4. **掃描專案：** 遞迴掃描 `<CODE_ROOT>`，找出：
   - **Manifest 檔：** `package.json`（排除 `node_modules/`）、`go.mod`、`requirements.txt`、`Cargo.toml`、`*.csproj`、`pom.xml`、`build.gradle`，依所在目錄分組識別服務邊界。
   - **容器與基礎設施：** `Dockerfile`、`docker-compose*.yml`、`k8s/`、`helm/` 下的 yaml。
   - **環境設定：** `.env.example`、`.env.*.example`。
   - **說明文件：** 根目錄 `README.md` 及各服務目錄的 `README.md`。
5. **草擬 `memory.md`：** 依 `core/templates/memory_template.md` 格式填寫，包含 `Memory-Version: 1`、`Project Type: external`、`Project Root: <使用者提供路徑>`、`Cross-Projects: <確認值>`，輸出草稿供使用者確認。
6. 確認後寫入 `projects/<name>/memory.md`、空白 `projects/<name>/changelog.md`、空白 `projects/<name>/instance_log.md`。
7. 回報完成訊息，**不修改 `runtime/state.json`**，保持 `status: idle`。

---

## 互動升級流程

### 升級條件

升級為建單僅限以下兩種情況：
- a. 使用者明確說出執行意圖觸發詞（「建單」「立案」「執行這個」「照這個做」）。
- b. 對話已收斂出具體可執行需求時，主動詢問「是否要立案為需求單？」，**取得明確同意**。

模糊地帶一律留在諮詢模式。`[Q]` 前綴保留為強制諮詢保險。

### 橋接（討論結論 → 需求單）

使用者要求「把剛才的討論整理成需求單」時，將對話結論收斂為符合 `core/templates/inbox_template.md` 的需求單（含 Operation-Context、Cross-Projects、驗收條件與任務類型），再走以下建單流程。

### 建單流程（僅於升級後執行）

1. **防呆鎖定：** 絕對禁止直接給出解決方案、撰寫程式碼或修改系統設定。
   **若當前 `status` 為執行中狀態：** 禁止在此切換 `runtime/state.json`。告知使用者請自行建立 Inbox 需求單，系統將於下次啟動時由 Branch B 中斷偵測接手。
2. **專案判定：** 若無法從對話辨識出具體專案名稱，立即詢問使用者，取得確認後才允許建單。Cross-Projects 非空時，確認所有列舉專案均已存在於 `projects/`。
3. **狀態切換：** 需求單建立後，更新 `runtime/state.json`：`status` → `analyzing_inbox`、`current_project` → 對應專案名稱、`current_focus` → 需求單路徑、`last_updated` → 當前 ISO 8601 時間。
4. **輸出與中斷：** 輸出狀態交接 JSON Block 與 `[WAITING_FOR_USER_INPUT]`，**隨後立即停止**。

---

## 附錄：標準範本

實體檔案存放於 `core/templates/`：
- `inbox_template.md` — 需求單格式（含 Operation-Context、Cross-Projects）
- `plan_template.md` — 計畫書格式
- `task_template.md` — 任務單格式
- `memory_template.md` — 專案記憶體格式（含 Memory-Version）
