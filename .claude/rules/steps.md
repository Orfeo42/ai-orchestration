---
paths:
  - "internal/step/**"
  - "internal/steps/**"
  - "internal/pipeline/**"
  - "internal/testrunner/**"
---

# Steps

`internal/step/step.go` defines `Def` (name, description, queue, declared outcomes, input schema and plugin for plugin actions), the `Catalog` interface (`Lookup`, `Build`, `Defs`, `HasTrigger`), `Registry` (compiled steps), `Step` (`Run(ctx, step.Context) (step.Result, error)`) and `Result` (`Outcome`, `Vars` merged into process vars, optional `Wait`). The catalog is `internal/steps/deps.go` `RegisterAll`: `claude.assess`, `tracker.ask_clarification`, `claude.implement`, `pr.describe`, `ai.review`, `docs.readme`, `tracker.labels`, `human.approve`. Step logic reuses `internal/pipeline/*` processors and `internal/agent`, `internal/gemini`, `internal/gitops`. Dependencies are injected through `steps.Deps`; trigger/webui register with empty `Deps{}` (they only need names and outcomes), workers with real ones.

## Where to start

- **Add a step**: new file in `internal/steps` (params struct with `validate` tags, struct implementing `step.Step`, outcome constants) + register it in `RegisterAll` (`internal/steps/deps.go`) with its queue and declared outcomes + tests + use it from a workflow YAML.
