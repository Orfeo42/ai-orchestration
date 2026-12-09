---
paths:
  - "internal/events/**"
  - "internal/agent/**"
  - "internal/gemini/**"
  - "internal/analytics/**"
  - "internal/memory/**"
  - "config/claude/**"
  - "cmd/worker/**"
---

# Event flow

Claude's `--output-format stream-json` lines = source of truth for AI activity:

```text
claude subprocess stdout (NDJSON)
  → internal/agent/claude.go: runClaudeStream scans line-by-line
  → internal/events/parse.go: ParseClaudeLine(line) → []events.Event
  → events.Sink.Emit (injected per invocation)
  → runstore step handle (XADD to Redis, token usage persisted on step_run)
  → webui WebSocket handler (XRANGE replay → XREAD BLOCK tail)
  → React EventLog component
```

**Add new event kind → start at `internal/events/parse.go`.** Add a `Kind` constant + teach parser; rest of stack flows events through via generic `Event`.

## Token accounting and analytics

Claude `type=result` has `usage` (input/output/cache_creation/cache_read); Gemini returns `resp.UsageMetadata`. Both feed `events.TokenUsage`, accumulated per step run and stored on the `step_run` row. `internal/analytics` (Postgres implementation in `internal/analytics/postgres`) aggregates per workflow (success rate, p50/p95 duration), per step (outcomes, retries, failure rate), tokens (group by day/project/step) and failures (by `error_kind`).

## Gotchas

- **Claude Code CLI auth** via env `CLAUDE_CODE_OAUTH_TOKEN` (subscription token from `claude setup-token`). Workers refuse to start if `ANTHROPIC_API_KEY` is set (would bill API credits); the `claude` queue also requires the token.
- **Claude memory** (`CLAUDE.md`, rules, skills, agents, per-project memory) is mirrored read-only from the claude-memory-sync hub (`MEMORY_SERVER_URL`/`MEMORY_TOKEN`) by `internal/memory` at claude-worker start and before every claude step (hub down: warn, last mirror kept). Headless overlay `config/claude/headless.md` is appended via `--append-system-prompt-file` (`CLAUDE_SYSTEM_PROMPT_FILE`). Per-project memory key = `projects.json` `memory_key`, default the literal prefix `HOME-sviluppo-ionstream-` (`defaultMemoryKeyPrefix` in `internal/projects/projects.go`) followed by the repository name (the part of `repo` after `owner/`).

## Where to start

- **Add new Claude event kind**: `internal/events/{event.go,parse.go,parse_test.go}` → React `web/src/components/EventLog.tsx`.
- **Change Gemini prompts or token parsing**: `internal/gemini/*.go`. Usage emission via `emitUsage` helper in `gemini.go`.
- **Change Claude invocation args or timeout behavior**: `internal/agent/claude.go` — `baseArgs` builds the shared CLI args (tool list per call site, overlay flag from `Runtime.SystemPromptFile`); `runClaudeStream` = single entry point shared by assess, implement, PR description, docs and review.
