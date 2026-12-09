---
paths:
  - "pluginapi/**"
  - "plugins/**"
  - "internal/plugins/**"
  - "cmd/webui/plugin_*.go"
  - "go.mod"
  - "go.work"
  - "**/Dockerfile"
  - "docker-compose.yml"
  - ".github/workflows/publish.yml"
---

# Plugins

`pluginapi/` is a separate Go module (`github.com/Orfeo42/ai-orchestration/pluginapi`, wired through `go.work`) holding the plugin protocol v1: `PROTOCOL.md` (spec), `openapi.yaml` (HTTP contract), Go types (`Manifest`, `ActionSpec`, `JobRequest`, `Result`, `Progress`, `TriggerEvent`, …), the `Action`/`Reporter` interfaces, schema helpers (`CompileSchema`, `SchemaFor`), and subpackages `client` (`Plugin`: core → plugin, `Core`: plugin → core), `server` (`New`/`Serve`: the HTTP side every Go plugin uses) and `conformance` (`Run`: the mandatory suite). Target: the core only manages workflows and processes; AI, Forgejo, memory and notification become plugins that import `pluginapi` only. Plugins never import the core. Lint the spec with `npx @redocly/cli lint pluginapi/openapi.yaml`.

Core side, `internal/plugins`:
- `Catalog` implements `step.Catalog`: compiled steps from `*step.Registry` plus every registered plugin action as `<plugin>/<action>` (queue `default`), from an in-memory snapshot of the `plugin` table (`Refresh`; binaries reload it every `PLUGIN_REFRESH_INTERVAL`). Engine, workflow validation and the editor catalog all read it.
- `Registry` (register/refresh/remove a plugin: fetch + validate manifest, health → status; remove refused while a current workflow uses it), `Clients` (token lookup, constant-time trigger auth, job cancel), `Signer` (HMAC-signed per-job callback URLs `/api/v1/jobs/{id}/{result,progress}?exp&sig`), `Callbacks` (validate a result against the action contract, hand it to `engine.CompleteJob` / `JobProgress`), `Watchdog` (stale or expired jobs → `GET /v1/jobs/{id}` → deliver, touch heartbeat or fail upstream).
- Plugin step (`step.go`): resolves `with` expressions (`internal/template`: `${vars.<step>.x}`, `${subject.key}`, `${process.id}`; whole-string expression keeps the JSON type), validates input, calls `StartJob` (job id = step run id). Sync → result in place; async → job wait.
- `plugins/echo` is the reference plugin (own module, imports only `pluginapi`, passes `conformance`): sync `echo`, async `wait`, trigger `ping`. Compose profile `echo` (`docker compose --profile echo up`), token `PLUGIN_ECHO_TOKEN`, register it in the UI with base URL `http://echo:8090`.

## Gotchas

- **Root `go.mod` requires `pluginapi v0.0.0` with `replace => ./pluginapi`**, so builds work with and without `go.work`; Dockerfiles copy `pluginapi/go.mod` + `go.sum` before `go mod download`. `plugins/*` modules do the same with `../../pluginapi` and build with `GOWORK=off`.

## Where to start

- **Add a plugin**: new module under `plugins/<name>` importing only `pluginapi` (copy `plugins/echo`: actions implement `pluginapi.Action`, `server.Serve`, `conformance.Run` test), a Dockerfile, a compose service, a `publish.yml` matrix entry and a `dependabot.yml` gomod directory; then set `PLUGIN_<NAME>_TOKEN` on both sides and register it in the UI.
