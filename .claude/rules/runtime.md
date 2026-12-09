---
paths:
  - "internal/runtime/**"
  - "cmd/*/main.go"
---

# `internal/runtime`

Shared main.go boilerplate: `InitLogger`, `ShutdownContext` (SIGINT/SIGTERM), `NewEventStore`/`NewControl`, `OpenPlatform` (Postgres + River + plugin catalog/clients/signer + engine wiring; `RefreshPlugins` loop), `MustEnv/EnvOr`, `ConfigureGit`, `CloseAll`, `Die`.
