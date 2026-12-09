---
paths:
  - "internal/trigger/**"
  - "cmd/trigger/**"
  - "internal/projects/**"
  - "projects.example.json"
---

# Trigger

`internal/trigger`: `StartFromEvent` (behind `POST /api/v1/triggers`, plugin bearer token + `X-Plugin-Name`, payload validated against the trigger's `payload_schema`) starts every current workflow whose `plugin`/`event`/`match` fits, with the payload as `vars.trigger`. Forgejo polling: for each current workflow version and each repo in `trigger.forgejo.repos`, list issues with the trigger label (optionally filtered by `assignee`), skip issues already labeled `done`, map the issue to a project key through `projects.json` `label` (`repo/billing-BE` → `billing-backend`; no match → warning, skipped), and start a process with the issue as subject (`owner/repo#number`; re-polling is idempotent because a subject never gets a second process for the same workflow). Projects without `label` can never be triggered (warned at start).

## Gotchas

- **`projects.json` is local and gitignored**; `projects.example.json` is the tracked template. Each project needs `label` (the Forgejo repo label the trigger matches).
