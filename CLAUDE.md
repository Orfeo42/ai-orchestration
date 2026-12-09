# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A durable workflow engine for AI-driven development work. Workflows (stored in Postgres, edited in the UI, seeded from `workflows/*.yaml`) describe a graph of steps; triggers (Forgejo polling or plugin events) turn subjects into processes; River workers execute the steps, either compiled-in steps or actions of HTTP plugins (`pluginapi`); a web UI shows and controls everything live.

- **Postgres** is the source of truth: `workflow_version` (immutable versions), `workflow` (name → current version), `process`, `step_run`, `plugin` (registry) tables (goose migrations in `internal/db/migrations`) plus River's own tables. A **process** is one run of a workflow for one subject (a Forgejo issue); a **step_run** is one attempt of one step.
- **Redis** only holds ephemeral/live data: stream-json event streams per step run, control pub/sub (cancel/inject), the worker registry. Losing Redis loses live logs, never process state.
- **`cmd/migrate`** one-shot: goose migrations + River migrations (`DATABASE_URL`). Runs before everything else (compose `migrate` service).
- **`cmd/trigger`** polls Forgejo for each workflow's trigger (`trigger.forgejo`: repos + label), maps the issue to a project via `projects.json` `label`, starts a process, and resumes processes waiting on an issue comment. On start it imports `WORKFLOWS_DIR` files only for workflow names not in the DB yet (after that the DB, edited from the UI, is the source). Every poll it also refreshes plugin manifests/health and runs the plugin job watchdog.
- **`cmd/worker`** River worker, `--queues=claude,default`. The `claude` queue runs one step at a time per worker (Claude CLI + git + Go toolchain for tests, memory mirror); the `default` queue runs `DEFAULT_QUEUE_MAX_WORKERS` concurrent steps (tracker calls, no Claude).
- **`cmd/webui`** embedded React SPA + REST/WebSocket server (`127.0.0.1:8080`) and the core API plugins call (job callbacks, triggers). Requires `DATABASE_URL`, `CALLBACK_SECRET`, `FORGEJO_URL`, `FORGEJO_TOKEN`; `PROJECTS_CONFIG` (default `/config/projects.json`) and `REDIS_URL` (default `redis://redis:6379`) have defaults.
- **Plugin env**: worker needs `CORE_PUBLIC_URL` (base URL plugins reach the webui at, compose `http://webui:8080`) and `CALLBACK_SECRET` (HMAC key of callback URLs, same value in webui); every binary that talks to plugins reads `PLUGIN_<NAME>_TOKEN` (`-` → `_`, upper case; never stored in the DB) and `PLUGIN_REFRESH_INTERVAL` (catalog reload, default `30s`).

Scale claude workers with `just scale-claude n=3` (each replica mirrors the Claude memory on its own start; no shared `/state/memory` volume).

## Build / test / run

Use `justfile` — every workflow has a recipe (`just --list`).

- `just build-up` — `docker compose up --build -d` (postgres, redis, migrate, trigger, worker-claude, worker-default, webui). Needs `.env` (copy `.env.example`) and `projects.json` (copy `projects.example.json`).
- `just migrate` / `just run-migrate` — apply migrations in docker / against the local postgres (`127.0.0.1:5432`, published by compose).
- `just run-{migrate,trigger,worker,webui}` — run one binary locally. `run-worker queues="claude,default"` points `CLAUDE_CONFIG_DIR` at `.cache/claude`, `MEMORY_STATE_DIR` at `.cache/memory` and `PROJECTS_ROOT` at `.cache/projects`, so a local run never touches `~/.claude`. Export `CLAUDE_CODE_OAUTH_TOKEN`, `MEMORY_SERVER_URL`, `MEMORY_TOKEN`, `FORGEJO_URL`, `FORGEJO_TOKEN` first.
- `just worker-restart`, `just trigger-restart`, `just webui-restart` — rebuild + restart one service group.
- `just web-dev` — Vite dev server on `:5173`, proxies `/api` + `/ws` to `:8080`. `just web-test`, `just web-lint` — Vitest / ESLint.
- `just go-test` — `go test -short ./...` (unit tests, miniredis, no docker).
- `just go-test-integration pkg="./..."` — full `go test -count=1`, includes integration tests (Postgres/River via Docker; needs a running Docker daemon).
- `just generate` — regen moq mocks after interface edits. `just check` — vet + test.

Single test: `go test -run TestParseClaudeLine/assistant_tool_use ./internal/events/...`.

CI is `.github/workflows/ci.yml` (GitHub Actions): `go` (gofmt, vet, unit tests, `pluginapi` and `plugins/echo` tests with `-race`), `go-integration` (full `go test`, testcontainers on the runner's Docker), `web` (lint, typecheck, Vitest, build) on every push to `main` and every PR. `.github/workflows/publish.yml` runs on a published GitHub release (tag `vX.Y.Z`): it first runs `ci.yml` as a reusable workflow (`workflow_call`) on the release ref, and only when every CI job passes (`needs: [ci]`) it builds `linux/amd64` images `ghcr.io/orfeo42/ai-orchestration-{worker,trigger,migrate,webui,plugin-echo}` tagged `X.Y.Z`, `X.Y` and `latest` (prereleases get only `X.Y.Z`). Merging to `main` publishes nothing. New deployable components (plugins) get a matrix entry in `publish.yml`. Dependabot (`.github/dependabot.yml`) opens one grouped weekly PR per ecosystem: Go modules (root, `pluginapi`, `plugins/echo`, `.tools/*`), npm (`web`), GitHub Actions, Dockerfile base images, compose images.

## Project-specific gotchas

- **LSP diagnostics go stale** during big refactors (errors about old interface signature after regen mocks). Trust `go build ./...` + `go test ./...`, not IDE squiggles.
- **No cross-step session continuity.** Steps run in different processes; `agent.ClaudeAgent.ImplementIssue` can pass `--resume`, but the implement processor (`internal/pipeline/impl`) always passes an empty session id, so no session is ever resumed. Each step rebuilds context from issue body + comments + process vars.

## Rules by area

Each file under `.claude/rules/` loads by itself when a file matching its paths is read or edited; before creating a NEW file in an area not touched yet in the session, read the matching rule file first.

| Rule file | Loads for | Covers |
| --- | --- | --- |
| `.claude/rules/plugins.md` | `pluginapi/**`, `plugins/**`, `internal/plugins/**` … | plugin protocol, core plugin side, go modules and Dockerfiles |
| `.claude/rules/workflows.md` | `workflows/**`, `internal/workflow/**`, `web/src/lib/workflowEditor.ts` … | workflow schema, validation, versioning |
| `.claude/rules/steps.md` | `internal/step/**`, `internal/steps/**`, `internal/pipeline/**` … | step catalog and step interfaces |
| `.claude/rules/engine.md` | `internal/engine/**`, `internal/process/**`, `internal/runstore/**` … | engine transitions, retries, waits, cancel |
| `.claude/rules/trigger.md` | `internal/trigger/**`, `cmd/trigger/**`, `internal/projects/**` … | Forgejo and plugin triggers, projects.json |
| `.claude/rules/ai-events.md` | `internal/events/**`, `internal/agent/**`, `internal/gemini/**` … | Claude/Gemini invocation, event flow, tokens, memory mirror |
| `.claude/rules/webui.md` | `cmd/webui/**`, `web/**`, `internal/control/**` | REST/WebSocket server, SPA, cancel and inject |
| `.claude/rules/runtime.md` | `internal/runtime/**`, `cmd/*/main.go` | shared main.go boilerplate |
| `.claude/rules/db.md` | `internal/db/**`, `internal/process/**`, `internal/analytics/postgres/**` … | schema and migrations |
| `.claude/rules/go-style.md` | `**/*.go` | Go code style additions |
