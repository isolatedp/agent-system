# 任務單：[{REQ-ID}-TASK-XXX] [任務標題]

**Source:** [REQ-XXX]
**Type:** [Code / Doc / Infra]
**Assignee:** [Backend / Frontend / DevOps 等]
**Dependencies:** [無 / TASK-XXX]
**Preferred-Executor:** [none / <agent-name>（需符合 agent_config.json 中已啟用的 executor 代理；建議只用於孤立、自包含的步驟（單一函式/設定檔/腳本），跨檔案或需讀取現有複雜業務邏輯的步驟請填 none）]
**Retry Count:** 0

## 0. 初始紀錄 (Initial Record)
> ⚠️ 本區塊未填寫前，禁止執行任何 `[ ]` 步驟。由 doing_task 於開工時填寫。

- **Started At:** [ISO 8601 / 未開工]
- **現況核對 (Reality Check):** [逐項確認實體狀態；已達成的步驟在此說明並直接打 `[x]` / 未開工]

## 1. 執行步驟 (Execution Steps)
> ⚠️ 每完成一步立即打 `[x]` 並存檔，不可批次補打。
- [ ] 步驟一：[檔案路徑與具體邏輯]
- [ ] 步驟二：[新增或調整的設定]

## 2. 驗證標準 (Verification)
> ⚠️ Code/Infra 必須標明驗證級別。

**Level:** [輕量驗證 (Static/Build) / 完整驗證 (Runtime/E2E) / N/A]

**驗證項目與預期結果：**
- 執行指令：`[指令]`
- 預期結果：`[預期輸出]`

**驗證紀錄 (Verification Log)：**
> ⚠️ 必須貼上實際指令輸出或其關鍵段落。僅寫「已通過」視為未驗證。

[實際輸出 / 未驗證]

## 2.5 輸出摘要 (Output Summary)
> ⚠️ 由 `doing_task` 於執行驗證通過後填寫，作為 `verifying_output` 的唯一判斷依據。勿包含執行過程敘述，只填實際產出與數據。

| AC 條目 | 實際產出 / 驗證數據 | 對應驗證指令輸出摘錄 |
|---------|-------------------|-------------------|
| [AC 1]  | [具體結果，如：回傳 200、檔案存在於路徑 X] | [指令輸出關鍵行] |

## 驗證裁決 (Verdict)
> ⚠️ 由 `verifying_output` 填寫，禁止其他角色修改。

[未驗證 / PASS + 各 AC 通過依據 / FAIL: 見 Result]

## 3. 執行結果 (Result)
> ⚠️ 驗證失敗時禁止生成新任務，填妥後移至 `tasks/failed/`。

- **Status:** [Pending / Success / Failed]
- **Log / Note:**
  [結論摘要或 Error Log]
