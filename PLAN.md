# Rostrum rebuild plan

This plan records the target architecture and the order of work for rebuilding Rostrum's backend. It is a working document: update it as decisions are made, and keep settled decisions separate from open ones.

## Target architecture

Rostrum runs as three services that share one Postgres database. Rostrum is offered as SaaS and is also self-hosted by tenants, so every decision below must work on a single host and across separate machines, without relying on the tenant's CI.

| Service | Responsibility | Does not |
| --- | --- | --- |
| **Control API** | Creates, edits, validates, publishes, and shows workflows. Shows runs and events. Applies database migrations on startup. | Execute workflows or receive external events. |
| **Intake** | Receives external events and run requests. Authenticates each one, enforces size limits, stores it, and returns `202 Accepted` with an ID the caller can query. | Match triggers, prepare publications, or run workflow logic. |
| **Workers** | Match events to triggers, prepare publications, create runs, execute steps, and advance runs. Any number of identical replicas can run. | Accept inbound HTTP traffic, except for an optional health endpoint. |

The services communicate only through Postgres. None of them holds run state in memory beyond the work it is currently executing, so any process can restart without losing a run.

### Why this shape

- **Replaces the stateful daemon.** The previous design kept run state in one long-running process, so a restart lost every run and execution could not scale past one process.
- **Separate intake.** Public event traffic is isolated from authoring: a Control API deploy or outage doesn't stop events from being accepted, and intake can sit on the public edge while the Control API stays internal. The cost is that run-start errors are asynchronous, so callers query the returned ID for the outcome.
- **Considered and not chosen:** folding intake into the Control API (two services, but public and authoring traffic share a process), one binary that picks its role at startup (weaker boundaries; Compose already gives one-command startup), and an external workflow platform such as Temporal (overlaps with Rostrum's core and hides how execution works).

## Settled decisions

### Packaging

- Each service has its own entrypoint. Shared code lives in `packages/*`.
- The default distribution is a Docker Compose file that runs Postgres and all three services on one host.
- Tenants can run each service on a different machine. `docker compose up --scale worker=N` scales workers on one host. Across hosts, tenants run more worker containers.
- Workers are long-running processes started by the tenant's process supervisor (Compose, systemd, or an orchestrator). Nothing in Rostrum launches them.

### Queue

- Postgres is the queue. Workers claim work with `SELECT … FOR UPDATE SKIP LOCKED`.
- Workers poll for work and back off while idle. `LISTEN/NOTIFY` can be added later to wake them sooner, with polling kept as the fallback.

### Database migrations (copied from n8n)

- **The Control API migrates on startup**, the way n8n's main instance does. Kysely's migration lock makes concurrent Control API replicas safe. A setting (for example `ROSTRUM_AUTO_MIGRATE=false`) turns this off for operators who migrate explicitly.
- **Intake and workers never migrate.** At startup, each one compares the applied schema version with the version it requires:
  - *Schema behind:* the service reports not-ready, logs what the operator must do, and checks again periodically.
  - *Schema ahead, within the supported range:* the service starts normally.
  - *Schema ahead, beyond the supported range:* the service refuses to start.
- **Every image ships a `migrate` command**, so an operator can apply migrations by hand from any machine that can reach the database.
- **The waiting happens inside each service, not in the deployment tooling.** Ordering through Compose `depends_on` or Helm hooks breaks under tools Rostrum does not control (see Airflow's Helm chart). Because each service waits for the schema itself, upgrade order across machines doesn't matter.
- Migrations are forward-only for tenants. Rolling back means restoring a backup, and the upgrade documentation says to back up first.

## Open decisions

- **Database tables for the queue:** events, runs, visits, and work items, plus their states and indexes.
- **Leases:** how long a claim lasts, how a long task renews it, and how expired claims are recovered.
- **Run advancement:** confirm that the worker finishing a step promotes the next steps and completes the run in the same transaction.
- **Idempotency:** a deduplication key for incoming events, and idempotency keys for task operations with side effects, since tasks can run more than once under leases.
- **Version compatibility:** must all services run the same release (simple, like n8n and Windmill), or can they overlap within a declared schema range? The startup checks above assume a range; same-release-only is a valid simpler start.
- **Upgrade stops:** which older releases each release can upgrade from directly, and whether `migrate` refuses to skip required releases, the way Sentry does.
- **Intake security:** how event senders authenticate (signatures, per-source secrets) and the per-source rate limits.
- **What to keep from the current code:** candidates are the workflow package (format, validation, publication), preparation checks, input bindings, task result validation, step execution nodes, and the `TaskWorkItem` contract. The in-memory run state and the daemon's process model are replaced.

## Work order

1. Clean up the repository: close open PRs and delete stale branches and worktrees.
2. Design the queue tables and lease rules (open decisions above).
3. Build the worker loop against the new tables, reusing preparation and execution logic where it fits.
4. Build the intake service, starting from the daemon's HTTP and auth hardening.
5. Add run creation and run and event status to the Control API, plus migration on startup.
6. Ship the Compose distribution and the schema-version startup checks.

## Status

- Architecture, packaging, queue, and migration approach decided.
- Step 1 done: open PRs closed, branches and worktrees deleted, the repository reduced to tooling plus empty `control-api`, `intake`, and `worker` entrypoints, and the separate dev-docs repository dropped in favor of this plan.
- Next: step 2, queue tables and lease rules.
