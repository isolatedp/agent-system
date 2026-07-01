# Agent OS Changelog

## v1.0 — 2026-07-01

初始版本。

### 架構
- `core/` vs `runtime/` 目錄層級隔離，取代逐檔 gitignore
- 移除 `system` 特殊專案概念，所有專案統一路由邏輯
- 移除 `projects/<name>/agent/` 子目錄，專案目錄扁平化

### 新增欄位
- inbox 範本加入 `Operation-Context: maintain | develop`（觸發來源）
- inbox 範本加入 `Cross-Projects`（操作範圍，支援跨專案協調）
- `memory.md` 加入 `Memory-Version`，boot 啟動時自動比對並提供遷移路徑

### 系統不變量
- 系統升級一致性：修改 core/ 時須同步確認記憶、歷程、說明與實作
- 系統自洽性：角色、範本、路由表、交接欄位彼此一致
- 待自舉狀態：clone 後無需手動前置設定，runtime/ 自動建立
- 需求完成一致性：收尾作業強制四項核查（memory / changelog / README / instance_log）
