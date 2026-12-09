---
paths:
  - "**/*.go"
---

# Code style (project-specific additions to user's global CLAUDE.md)

- Agent/Gemini methods accept `events.Sink` as last param — every AI call must pipe events through the sink for UI display.
- Claude methods return `agent.AssessResult` or `agent.ImplementResult` (never bare tuples) — stays within the 2-return-values rule.
- Mocks generated w/ `moq -rm`, not handwritten. After interface change: `just generate`.
- Tests use explicit `t.Run` subtests, not loops over slice-of-struct fixtures.
- Each step lives in its own small struct in `internal/steps`; no monolithic run functions.
