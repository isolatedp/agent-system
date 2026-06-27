> ⚠️ 這是專案的當前真相，請勿記錄歷史過程，有變更請直接覆寫更新。

**Project Type:** [internal / external]
**Project Root:** [N/A（internal 時）/ 程式碼根目錄的絕對路徑（external 時）]
**Linked Projects:** [N/A / 以逗號分隔的關聯專案名稱，如 auth-service, user-service]

# 1. 核心身分 (Core Identity)
- [例如：Laravel 10 Backend / Angular 17+ Frontend]
- [系統主要業務目的]

# 2. 架構快照 (Architecture Snapshot)
- **Services:** [例如：HTTP API, Supervisor Workers]
- **Storage/Queue:** [例如：MySQL, Redis]
- **Auth:** [例如：Passport, Google reCAPTCHA v3]

# 3. 強制規範 (Non-Negotiable Rules)
- [例如：禁止跨層呼叫、Repository Pattern Required]
- [例如：所有 Queue 任務必須設計為可 Retry]

# 4. 基礎設施與指令 (Infra & Commands)
- [例如：docker compose up -d]
- [例如：php artisan queue:work]
