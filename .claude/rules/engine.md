---
paths:
  - "internal/engine/**"
  - "internal/process/**"
  - "internal/runstore/**"
  - "internal/workerreg/**"
---

# Engine semantics

`internal/engine`: a step run is a River job (`StepArgs`) on the step's queue.
- Step returns an outcome → `workflow.Definition.Next(step, outcome)` → next step is enqueued in the same transaction that records the step_run result, merges its vars and completes the River job, or the process ends (`end` → succeeded, `fail` → failed with `error_kind=business`). An outcome the step did not declare is an internal failure.
- Step returns an error → the step_run is recorded `failed` and River retries the same job (`MaxAttempts = retry + 1`, each attempt is a new step_run). After the last attempt the process becomes `failed` with `error` + `error_kind`: `upstream` when the error wraps `step.ErrUpstream` (Forgejo/Claude/Gemini failures, logged at Warn), otherwise `internal` (logged at Error). Worker shutdown or River timeout mid-step records the step_run `failed` and leaves the job to River's retry/rescue.
- Step returns an error wrapping `step.ErrPermanent` (bad input, unresolved expression, plugin contract violation) → the process fails at once as `internal`, no retry.
- Async plugin action → the step returns a `job` wait: the step_run stays `running`, the process goes `waiting` with `waiting_for.job` (step run id, plugin, attempt, heartbeat, deadline), the River job completes. `engine.CompleteJob` (result callback or watchdog) closes the step run and, in one tx, stores the output under `vars.<step_id>` and advances; an error result is retried with a new River job (`StepArgs.AttemptBase` keeps one attempt budget of `retry + 1` across sync and async attempts), the last one fails the process with its `error_kind`. `engine.JobProgress` (progress callback) touches `step_run.heartbeat_at`, phase and usage; once the step run is closed both return `ErrNotActive` (→ `410` to the plugin). Cancel of a job-waiting process cancels the step run and calls the plugin's `cancel`.
- Step returns a `Wait` (`comment` or `signal`) → process goes `waiting`. `comment`: the trigger's `ResumeWaiting` resumes it when a comment by someone other than the bot appears after the wait started. `signal`: `POST /api/processes/{id}/signal` resumes it with the given outcome. The resume outcome picks the next transition.
- Cancel (`POST /api/processes/{id}/cancel`) marks the process `cancelled`, cancels its River job (River cancels the job context remotely, the worker records the step_run `cancelled`) and publishes on Redis `ctrl:{stepRunID}` so the running Claude subprocess is killed. Retry (`POST .../retry` with optional `step`, default the current step) re-enqueues a failed/cancelled process. Inject (`POST /api/step-runs/{id}/inject`) appends a note and interrupts only the current Claude call (`RunHandle.Interruptible`); the implement loop re-runs that attempt with the note, the step keeps running.
- Process statuses: `pending running waiting succeeded failed cancelled`. At most one process ever per `(workflow_name, subject_key)`: `CreateProcess` skips a subject that already has a process in any status (the partial unique index on active processes guards the concurrent-insert race). A failed or cancelled process is never re-triggered by polling; restart it with retry.
- `STEP_DEFAULT_TIMEOUT` applies when a step sets no `timeout`; `JOB_RESCUE_AFTER` (must be greater) is River's stuck-job rescue window.

## Where to start

- **Change engine transitions, retries or waits**: `internal/engine/engine.go` and `worker.go`; integration coverage in `internal/engine/integration_test.go` (`just go-test-integration ./internal/engine/...`). Plugin job path end to end (trigger → sync + async plugin steps → callbacks → retry/cancel, real Postgres + River + `pluginapi/server`): `cmd/webui/e2e_test.go`.
