---
paths:
  - "cmd/webui/**"
  - "web/**"
  - "internal/control/**"
---

# Web UI

REST (`cmd/webui/server.go`): `GET/POST /api/processes`, `GET /api/processes/{id}`, `POST /api/processes/{id}/{cancel,retry,signal}`, `GET /api/step-runs/{id}` + `/events` + `/diff`, `POST /api/step-runs/{id}/{cancel,inject}`, `GET /api/workflows[/{name}]`, `POST /api/workflows`, `DELETE /api/workflows/{name}`, `GET /api/catalog` (steps + plugin triggers for the editor), `GET/POST /api/plugins`, `POST /api/plugins/{name}/refresh`, `DELETE /api/plugins/{name}`, `GET /api/analytics/{workflows,steps,tokens,failures}`, `GET /healthz`, WebSocket `GET /ws/step-runs/{id}` (`process_handlers.go`, `plugin_handlers.go`). Plugin-facing (`pluginapi.APIError` bodies): `POST /api/v1/jobs/{id}/{result,progress}` (signed URL), `POST /api/v1/triggers`. Pages (`web/src/pages`): process list/board, process detail (step timeline, live event log, cancel/retry/inject/signal, diff), workflow list/detail (graph, edit, delete), workflow editor (`lib/workflowEditor.ts` holds the definition ⇄ form state logic), plugins, analytics.

## Cancel / inject protocol

UI click → REST → Redis `PUBLISH ctrl:{stepRunID}` → `RunHandle.handleControl` goroutine → `context.CancelFunc` fires → `exec.CommandContext` SIGKILLs Claude. Injected notes drained by the implement step on next loop iteration and prepended to the next prompt.

## Gotchas

- **`cmd/webui/dist/index.html` must exist** even w/o frontend build, because `//go:embed all:dist` in `cmd/webui/assets.go` fails compilation if dir empty. `just clean` preserves it.
- **Vite outputs to `../cmd/webui/dist`** (configured in `web/vite.config.ts`), _not_ `web/dist`. So `go:embed` picks it up from the Go binary's own package.
- **No request-logging middleware** in webui (it logged every request at Debug). Any future `http.ResponseWriter` wrapper must pass `http.Hijacker` through or WebSocket upgrades break.
- **`coder/websocket` not `gorilla/websocket`** — small, context-aware, maintained.

## Where to start

- **Add new REST endpoint**: `cmd/webui/process_handlers.go` (or `handlers.go`) + route in `cmd/webui/server.go` + handler test. Client in `web/src/api.ts`.
