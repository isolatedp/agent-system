# Changelog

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
