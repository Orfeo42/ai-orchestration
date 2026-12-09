---
paths:
  - "workflows/**"
  - "internal/workflow/**"
  - "web/src/lib/workflowEditor.ts"
  - "web/src/pages/Workflow*.tsx"
---

# Workflows

`workflows/*.yaml`, schema and validation in `internal/workflow/workflow.go` (`Parse` YAML, `ParseJSON`, `Definition.YAML()` round-trip, `Validate(step.Catalog)`). Strict: unknown fields rejected, every outcome a step declares must have an `on` entry, every `on` key must be a declared outcome, every `on` target must be a step or `end`/`fail`, every step reachable from `start`, `end`/`fail` are reserved ids. Trigger: none (manual start only), `forgejo` (repos as `owner/repo` + label), or `plugin` + `event` (must exist in the catalog) + optional `match` (dot path into the payload → expected JSON value); never both. Step fields: `description`, `uses`, `with` (compiled steps: validated against the params struct; plugin actions: against `input_schema` when expression-free), `timeout`, `retry`, `on`.

Every save (`POST /api/workflows` from the editor) validates against the catalog, stores a new `workflow_version` (hash = sha256 of the generated YAML) and points `workflow.current_version_id` at it in one tx; `DELETE /api/workflows/{name}` drops the `workflow` row and keeps the versions. `trigger.Service.SyncWorkflows` only seeds names missing from `workflow`, so editing a YAML file after the first import has no effect (delete the workflow in the UI to re-import it). A process is **pinned** to the `workflow_version` it started with: edits only affect processes started afterwards. `LatestWorkflowVersions` = the current versions.

## Where to start

- **Add or change a workflow**: in the UI editor (Workflows → New/Edit), or a new YAML file in `workflows/` for a name not in the DB yet (validated by `workflow.LoadDir`, see `internal/workflow/load_test.go`). Running processes keep their pinned version.
