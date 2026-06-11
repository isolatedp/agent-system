# Agent OS v3.5 → v3.6 升級草稿

> **狀態：已套用（2026-06-11）。** B1–B6 已直接套用至實體檔案（未走 Hot Upgrade 流程）；**B7（validate.py）未採用**。本檔保留作為變更依據紀錄。

---

## A. 修改方向總覽

| # | 方向 | 解決的問題 | 影響檔案 |
|---|------|-----------|----------|
| 1 | **交叉驗證（角色互查）** | 前手角色疲勞遺漏：每個角色 SOP 第 0 步驗證上一角色產出，新 context 注意力最集中 | 4 個角色檔 |
| 2 | **交接憑證（Evidence）** | 宣稱式交接：JSON Block 強制附 `evidence` 欄位，必須引用實際檔案內容，不可憑記憶填寫 | `agent_manager.md` + 4 個角色檔 |
| 3 | **角色檔尾自檢清單** | 規則在 context 中段被稀釋：利用結尾位置效應，交接前逐項輸出 `[x]` 與證據 | 4 個角色檔 |
| 4 | **記錄即閘門** | 小流程跳步（初始紀錄→執行紀錄→驗證紀錄）：範本強制 `## 0. 初始紀錄`，驗證必須貼實際輸出 | `task_template.md`、`doing_task.md` |
| 5 | **可選機械驗證** | 純提示詞無法 100%：新增 stdlib-only `validate.py`，環境可執行時必跑，不可執行時以方向 1–3 代替（優雅降級） | 新增 `system/tools/validate.py`、`agent_manager.md` |
| 6 | **互動模式路由改寫（諮詢預設）** | 討論/確認資訊被誤判為需求：預設諮詢模式（唯讀），建單需明確觸發；加「討論結論→需求單」橋接 | `agent_manager.md` 鐵律 9 |

設計原則：方向 1–4、6 為純 Markdown 修改，任何環境可用；方向 5 為可選增強，不引入硬性環境依賴。

---

## B. 各檔案修改草稿

### B1. `agent_manager.md`

#### B1-1 鐵律 8 改寫（全文取代原「8. 階段驗證閘門」）

```markdown
**8. 階段驗證閘門與交接憑證**
每個角色必須依序通過三道關卡，才得進行狀態交接：

- **關卡一：交叉驗證（入口）** — 每個角色 SOP 的第 0 步，必須先驗證上一角色的產出
  合規（細則見各角色檔）。不合規時依角色檔規定退回，不得繼續執行本角色工作。
- **關卡二：檔尾自檢清單（出口）** — 交接前必須逐項輸出角色檔尾「交接前自檢清單」，
  每項標 `[x]` 並附一句實際證據（引用檔名或內容，非「已確認」三字）。
- **關卡三：交接憑證** — 交接 JSON Block 必須包含 `evidence` 欄位（各角色檔定義其
  必填鍵）。憑證內容必須來自實際讀取的檔案，**禁止憑記憶或推測填寫**。

**機械驗證（可選增強）：** 若執行環境具備 Python，交接前必須執行
`python system/tools/validate.py` 且零違規；環境不可執行指令時，以關卡一～三代替。

各角色完成條件：
- **`analyzing_inbox`：** 需求單具備驗收條件、任務類型標示，且無歧義（模糊條件已向使用者確認）
- **`dispatching_tasks`：** 計畫書內的任務合計覆蓋需求單所有驗收條件，且無跨層任務
- **`doing_task`（單張）：** 依 `## Verification` 級別實際測試通過，且驗證紀錄含實際輸出
- **`doing_task`（需求完成）：** 所有同 Source 任務進入終態後，對照原始需求驗收條件逐一確認，全部通過方可切換回 `idle`
```

#### B1-2 鐵律 9 改寫（全文取代原「9. CLI 隨機需求攔截與路由」）

```markdown
**9. 互動模式路由（諮詢預設）**

**諮詢模式（預設）：**
任何使用者輸入，一律預設以諮詢模式處理：
- **允許：** 讀取任何專案檔案、總結現況、確認專案資訊、討論想法與執行方向、評估方案、回答問題。
- **禁止：** 建立或修改任何實體檔案（含 inbox 需求單）、變更 `agent_state.json`。
- 諮詢模式不進入狀態機：任何 `status` 下均可使用，不觸發分支 B 中斷偵測（因為唯讀，
  不會污染進行中的任務）。

**升級為建單，僅限以下兩種情況：**
a. 使用者明確說出執行意圖觸發詞（如「建單」「立案」「執行這個」「照這個做」）。
b. 對話已收斂出具體可執行需求時，主動詢問「是否要立案為需求單？」，**取得明確同意**。

模糊地帶一律留在諮詢模式。寧可多問一次，不可擅自建單。
`[Q]` 前綴保留為強制諮詢保險：以 `[Q]` 開頭的輸入無論內容為何，均不得升級為建單。

**橋接（討論結論 → 需求單）：**
使用者要求「把剛才的討論整理成需求單」（或同義表達）時，將對話結論收斂為符合
`inbox_template.md` 的需求單（含驗收條件與任務類型），再走以下建單流程。

**建單流程（僅於升級後執行）：**
1. **防呆鎖定：** 禁止直接給出解決方案、撰寫程式碼或修改系統配置。
   若當前 `status` 為執行中狀態（`analyzing_inbox` / `dispatching_tasks` / `doing_task` /
   `diagnosing_failure`）：禁止切換 `agent_state.json`，告知使用者請自行建立 Inbox 需求單，
   系統將於下次啟動時由分支 B 中斷偵測接手。
2. **層級判定：**
   - **System 級別：** 涉及 Agent OS 規範、範本、核心角色或跨專案工具 → 存入 `system/inbox/`
   - **Project 級別：** 涉及具體應用服務、業務邏輯或特定專案環境 → 存入
     `projects/<專案名>/agent/inbox/`。無法辨識專案名稱時，必須中斷詢問，確認後才允許建單。
3. **狀態切換：** 需求單建立後更新 `agent_state.json`（`status` → `analyzing_inbox`，
   `current_focus` 指向需求單，`last_updated` 為當前 ISO 8601 時間）。
4. **輸出與中斷：** 輸出狀態交接 JSON Block 與 `[WAITING_FOR_USER_INPUT]`，立即停止。
```

---

### B2. `system/templates/task_template.md`（全文取代）

```markdown
# 任務單：[{REQ-ID}-TASK-XXX] [任務標題]

**Source:** [REQ-XXX]
**Type:** [Code / Doc / Infra]
**Assignee:** [Backend / Frontend / DevOps 等]
**Dependencies:** [無 / TASK-XXX]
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

## 3. 執行結果 (Result)
> ⚠️ 驗證失敗時禁止生成新任務，填妥後移至 `tasks/failed/`。

- **Status:** [Pending / Success / Failed]
- **Log / Note:**
  [結論摘要或 Error Log]
```

---

### B3. `system/roles/analyzing_inbox.md`

**修改點 1 — 「前置：輸入來源判斷」之後新增第 0 步：**

```markdown
0. **交叉驗證（入口）：** 開始分析前，先確認：
   - `current_focus` 指向的檔案實際存在，且與模式判斷（A/B/C）一致。
   - 模式 A：需求單含 `Type` 與「驗收條件」區塊（原 1-1 被動校驗的入口化；缺漏即向使用者發問並中斷）。
   - 模式 C：任務單確實位於 `failed/`，且 `## Result` 含 Error Log。若 Error Log 缺漏，
     修復計畫的第一個任務必須是「重新執行驗證並記錄實際輸出」。
   任一不合規且無法就地修正者，輸出說明並停止，等待人工介入。
```

**修改點 2 — 步驟 5 的 JSON Block 增加 `evidence` 欄位：**

```json
{
  "status": "dispatching_tasks",
  "current_project": "<專案名 | system>",
  "current_focus": "<AGENT_ROOT>inbox/<計畫書實際檔名>",
  "last_updated": "<ISO 8601 當前時間>",
  "evidence": {
    "plan_file": "<實際生成的計畫書檔名>",
    "task_ids": "<計畫書內任務 ID 範圍，如 TASK-001~004>",
    "coverage": "<驗收條件數> 條驗收條件 / <任務數> 個任務全覆蓋"
  }
}
```

**修改點 3 — 檔尾新增：**

```markdown
---

## 交接前自檢清單
> 輸出交接 JSON 前，逐項標 `[x]` 並附一句實際證據（引用檔名或內容）。

- [ ] 計畫書實體檔案已存在於 `<AGENT_ROOT>inbox/`，命名符合 `<識別碼>_plan.md`
- [ ] 計畫書任務 ID 連續，且未與該需求歷史任務重複
- [ ] 每條驗收條件至少對應一個任務（逐條列出對應關係）
- [ ] 本次未生成任何任務單、未修改任何程式碼
- [ ] 新狀態已實際寫入 `agent_state.json`（非僅輸出 JSON Block）
```

---

### B4. `system/roles/dispatching_tasks.md`

**修改點 1 — 原步驟 1 標題改為「交叉驗證（入口）：讀取與校驗計畫」**（格式校驗、覆蓋率校驗邏輯不變，正式定位為交叉驗證關卡）。

**修改點 2 — 步驟 3 補充一句：**

```markdown
3. **生成任務單：** 依計畫書清單在 `<AGENT_ROOT>tasks/todo/` 生成任務單，套用
   `task_template.md` 格式。精準填寫 Assignee，包含具體 `[ ]` 步驟與 `## Verification`
   （標明驗證級別）。**`## 0. 初始紀錄` 保留空白（填「未開工」），由 doing_task 開工時填寫。**
```

**修改點 3 — 步驟 5 的 JSON Block 增加 `evidence` 欄位：**

```json
{
  "status": "doing_task",
  "current_project": "<專案名 | system>",
  "current_focus": "<AGENT_ROOT>tasks/todo/<ID 最小的任務檔名>",
  "last_updated": "<ISO 8601 當前時間>",
  "evidence": {
    "todo_listing": "<todo/ 實際檔名列表>",
    "archived": "<歸檔後 requirements/ 與 plans/ 內的實際檔名>"
  }
}
```

**修改點 4 — 檔尾新增：**

```markdown
---

## 交接前自檢清單
> 輸出交接 JSON 前，逐項標 `[x]` 並附一句實際證據。

- [ ] `todo/` 中任務單數量 = 計畫書任務拆解清單的任務數
- [ ] 每張任務單含 `## 0. 初始紀錄`（空白）、`[ ]` 執行步驟、`## Verification`（含 Level）
- [ ] 需求單與計畫書已分別歸檔至 `requirements/` 與 `plans/`，inbox/ 中已無該需求相關檔案
- [ ] `current_focus` 指向 `todo/` 中任務 ID 最小的任務單
- [ ] 新狀態已實際寫入 `agent_state.json`
```

---

### B5. `system/roles/doing_task.md`

**修改點 1 — 步驟 1 之前新增第 0 步：**

```markdown
0. **交叉驗證（入口）：** 確認任務單格式完整：含 `## 0. 初始紀錄` 區塊、至少一個 `[ ]`
   執行步驟、`## Verification` 且標明 Level。若有缺漏，**不得執行**，退回調度員補單：
   先寫入狀態再輸出 JSON 區塊，**隨後立即停止**。

   ```json
   {
     "status": "dispatching_tasks",
     "current_project": "<當前 current_project>",
     "current_focus": "<AGENT_ROOT>plans/<對應計畫書檔名>",
     "last_updated": "<ISO 8601 當前時間>",
     "evidence": { "reject_reason": "<缺漏的區塊名稱>", "task_file": "<任務檔名>" }
   }
   ```
```

**修改點 2 — 步驟 2 之後新增步驟 2.5：**

```markdown
2.5 **填寫初始紀錄：** 在任務單 `## 0. 初始紀錄` 填入 Started At（ISO 8601）與現況核對
    結果，立即存檔。**本區塊未填寫前，禁止執行任何 `[ ]` 步驟。**
```

**修改點 3 — 步驟 5 開頭補充：**

```markdown
5. **強制驗證閉環：** 依 `## Verification` 級別執行測試，**將實際指令輸出（或其關鍵段落）
   貼入「驗證紀錄」**。僅寫「已通過」視為未驗證，不得搬移至 done/。
```

**修改點 4 — 步驟 7-3 的兩個 JSON Block 增加 `evidence` 欄位：**

```json
// 成功交接（兩種出口通用）
"evidence": {
  "task_final_path": "<任務單最終物理位置，如 done/TASK-003.md>",
  "verification_excerpt": "<驗證紀錄中實際輸出的首行>",
  "changelog_appended": "<是 / 否（需求未完成）>"
}

// 失敗路由（步驟 5 失敗分支的 JSON 同樣附上）
"evidence": {
  "task_final_path": "failed/<任務檔名>",
  "error_excerpt": "<Error Log 首行>",
  "retry_count": "<+1 後的值>"
}
```

**修改點 5 — 檔尾新增：**

```markdown
---

## 交接前自檢清單
> 輸出交接 JSON 前，逐項標 `[x]` 並附一句實際證據。

- [ ] `## 0. 初始紀錄` 已填寫（Started At + 現況核對結果）
- [ ] 所有 `[x]` 為逐步即時打勾存檔，非批次補打
- [ ] 「驗證紀錄」含實際指令輸出，非僅「已通過」
- [ ] 任務單物理位置與 Result Status 一致（Success → done/ 或待並行批次；Failed → failed/）
- [ ] 需求完成時：已逐條核對 `requirements/` 原始需求驗收條件，changelog.md 已追加摘要
- [ ] 新狀態已實際寫入 `agent_state.json`
```

---

### B6. `system/roles/diagnosing_failure.md`

**修改點 1 — 步驟 1 之前新增第 0 步：**

```markdown
0. **交叉驗證（入口）：** 確認 `current_focus` 指向的任務單實際位於 `<AGENT_ROOT>tasks/failed/`，
   且 `## Result` 含 Error Log。若 Error Log 缺漏：於 `## Result` 註記「Error Log 缺漏」，
   一律按「執行問題」路由至 `analyzing_inbox`（Mode C），修復計畫的第一個任務必須是
   「重新執行驗證並記錄實際輸出」。
```

**修改點 2 — 步驟 3 的三個 JSON Block 增加 `evidence` 欄位（通用格式）：**

```json
"evidence": {
  "classification": "<執行問題 / 邏輯問題>",
  "retry_count": "<讀取到的當前值>",
  "error_excerpt": "<Error Log 首行>",
  "escalated": "<是 / 否>"
}
```

**修改點 3 — 檔尾新增：**

```markdown
---

## 交接前自檢清單
> 輸出交接 JSON 前，逐項標 `[x]` 並附一句實際證據。

- [ ] 已實際讀取任務單的 Error Log（引用首行）
- [ ] 分類結論已實際寫入任務單 `## Result`
- [ ] 任務單仍留在 `failed/`，未搬移
- [ ] `Retry Count` 僅讀取，未修改
- [ ] 新狀態已實際寫入 `agent_state.json`
```

---

### B7. 新增 `system/tools/validate.py`（stdlib-only，零外部依賴）

定位：**可選增強**。環境具備 Python 時，每次交接前必跑；不可執行時以 B3–B6 的 Markdown 關卡代替。只驗「流程結構完整性」，不驗工作品質。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Agent OS 機械驗證器（stdlib-only）。
用法：python system/tools/validate.py
退出碼：0 = 零違規；1 = 有違規（違規項逐條列印）。
只驗證流程結構完整性（檔案位置、必填區塊、狀態一致性），不驗證工作品質。
"""
import json
import re
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parents[2]   # system/tools/ -> repo root
VALID_STATUS = {
    "idle", "pending_initialization", "blocked",
    "analyzing_inbox", "dispatching_tasks", "doing_task", "diagnosing_failure",
}
errors, warnings = [], []


def err(msg):  errors.append(msg)
def warn(msg): warnings.append(msg)


def read(p: Path) -> str:
    try:
        return p.read_text(encoding="utf-8")
    except Exception as e:
        err(f"{p}: 無法讀取 ({e})")
        return ""


def check_state():
    sp = ROOT / "agent_state.json"
    if not sp.exists():
        err("agent_state.json 不存在")
        return None
    try:
        s = json.loads(sp.read_text(encoding="utf-8"))
    except json.JSONDecodeError as e:
        err(f"agent_state.json 非合法 JSON：{e}")
        return None
    for k in ("status", "current_project", "current_focus", "last_updated"):
        if k not in s:
            err(f"agent_state.json 缺少欄位：{k}")
    if s.get("status") not in VALID_STATUS:
        err(f"status 不合法：{s.get('status')!r}")
    focus = s.get("current_focus")
    if focus and not (ROOT / focus).exists():
        err(f"current_focus 指向的檔案不存在：{focus}")
    return s


def agent_roots():
    """回傳所有需掃描的 agent 管理目錄（system + 各專案）。"""
    roots = [ROOT / "system"]
    pdir = ROOT / "projects"
    if pdir.is_dir():
        for p in sorted(pdir.iterdir()):
            if not p.is_dir() or p.name.startswith(("_", ".")):
                continue
            roots.append(p / "agent" if (p / "agent").is_dir() else p)
    return [r for r in roots if (r / "tasks").is_dir()]


def check_tasks(aroot: Path):
    tasks = aroot / "tasks"

    for f in sorted((tasks / "done").glob("*.md")) if (tasks / "done").is_dir() else []:
        t = read(f)
        if re.search(r"^\s*-\s*\[ \]", t, re.M):
            err(f"{f.relative_to(ROOT)}: 位於 done/ 但仍有未打勾步驟")
        if not re.search(r"Status:\**\s*\[?Success", t):
            err(f"{f.relative_to(ROOT)}: 位於 done/ 但 Result Status 非 Success")
        if "驗證紀錄" in t and re.search(r"驗證紀錄[\s\S]{0,200}?未驗證", t):
            err(f"{f.relative_to(ROOT)}: 位於 done/ 但驗證紀錄為「未驗證」")

    for f in sorted((tasks / "failed").glob("*.md")) if (tasks / "failed").is_dir() else []:
        t = read(f)
        m = re.search(r"Log / Note:\**\s*\n([\s\S]{0,120})", t)
        if not m or len(m.group(1).strip()) < 10:
            err(f"{f.relative_to(ROOT)}: 位於 failed/ 但 Error Log 缺漏或過短")

    for sub in ("todo", "doing"):
        for f in sorted((tasks / sub).glob("*.md")) if (tasks / sub).is_dir() else []:
            t = read(f)
            if "Source:" not in t:
                err(f"{f.relative_to(ROOT)}: 缺少 Source 欄位")
            if "初始紀錄" not in t:
                err(f"{f.relative_to(ROOT)}: 缺少 `## 0. 初始紀錄` 區塊")
            if "Level:" not in t:
                err(f"{f.relative_to(ROOT)}: Verification 缺少 Level")
            if not re.search(r"^\s*-\s*\[[ x]\]", t, re.M):
                err(f"{f.relative_to(ROOT)}: 沒有任何執行步驟 checkbox")
            if sub == "doing" and re.search(r"Started At:\**\s*\[?未開工", t):
                err(f"{f.relative_to(ROOT)}: 位於 doing/ 但初始紀錄未填寫")
            if sub == "todo" and re.search(r"^\s*-\s*\[x\]", t, re.M) \
                    and not re.search(r"現況核對[\s\S]{0,300}已達成", t):
                warn(f"{f.relative_to(ROOT)}: 位於 todo/ 但已有打勾步驟（確認是否現況核對所致）")

    done_ids = {f.stem for f in (tasks / "done").glob("*.md")} \
        if (tasks / "done").is_dir() else set()
    for f in sorted((tasks / "blocked").glob("*.md")) if (tasks / "blocked").is_dir() else []:
        t = read(f)
        m = re.search(r"Dependencies:\**\s*(.+)", t)
        deps = [d.strip() for d in re.split(r"[,、]", m.group(1)) if d.strip()] if m else []
        deps = [d for d in deps if d not in ("無", "N/A", "None")]
        if deps and all(any(d in did for did in done_ids) for d in deps):
            warn(f"{f.relative_to(ROOT)}: blocked 任務的依賴均已完成，可移回 todo/")


def main():
    state = check_state()
    for aroot in agent_roots():
        check_tasks(aroot)
    if state and state.get("status") == "doing_task":
        focus = state.get("current_focus") or ""
        if "/tasks/" in focus and "/todo/" not in focus and "/doing/" not in focus:
            err(f"status=doing_task 但 current_focus 不在 todo/ 或 doing/：{focus}")

    for w in warnings:
        print(f"[WARN] {w}")
    if errors:
        for e in errors:
            print(f"[FAIL] {e}")
        print(f"\n驗證未通過：{len(errors)} 項違規。修正後重跑，未通過不得交接。")
        sys.exit(1)
    print(f"驗證通過（{len(warnings)} 項警告）。")
    sys.exit(0)


if __name__ == "__main__":
    main()
```

---

## C. 套用順序建議

1. **先套 B2（task_template）+ B5（doing_task）** — 「記錄即閘門」是小流程跳步的直接解，影響面最小。
2. **再套 B1-2（鐵律 9 諮詢預設）** — 獨立修改，立即解決諮詢誤建單的困擾。
3. **再套 B1-1 + B3/B4/B6（三道關卡）** — 四個角色檔需同批修改，保持一致。
4. **最後放入 B7（validate.py）** — 可選增強，放入後在 `system/changelog.md` 記錄啟用。

注意事項：
- 既有 `done/`、`failed/` 中的舊任務單沒有 `## 0. 初始紀錄`，validate.py 對 todo/doing 才強制此區塊，舊歸檔不受影響。
- `evidence` 欄位是交接輸出的一部分，**不**寫入 `agent_state.json` 實體檔案（保持 state 檔四欄位不變），僅在 JSON Block 中輸出供人工與下一角色查核。
- 版本號從 v3.5 升至 v3.6，`agent_manager.md` 標題與 README 版本演進章節同步更新。

