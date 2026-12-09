---
paths:
  - "internal/db/**"
  - "internal/process/**"
  - "internal/analytics/postgres/**"
  - "internal/plugins/postgres/**"
---

# Database

## Gotchas

- **Migrations must stay idempotent** (`IF NOT EXISTS` / `IF EXISTS`), up and down.

## Where to start

- **Change the DB schema**: new goose migration in `internal/db/migrations` (idempotent up and down), then the store in `internal/process/postgres` and, if analytics are affected, `internal/analytics/postgres`.
