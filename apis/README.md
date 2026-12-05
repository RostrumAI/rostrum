# apis

Backend services (Bun workspaces). Each service has its own entrypoint, starts independently, and may share code from `packages/`. The services communicate only through the shared Postgres database. User-facing applications live in `apps/`.

- `control-api/` creates, edits, and publishes workflows, shows runs and events, and applies database migrations on startup.
- `intake/` receives external events and run requests, stores them, and returns `202 Accepted`.
- `worker/` claims queued work from Postgres, executes it, and advances runs. Any number of replicas can run.
