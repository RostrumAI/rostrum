# Rostrum

Rostrum is a platform for defining and executing workflows. This repository contains the implementation: shared libraries in `packages/`, backend services in `apis/`, and user-facing applications in `apps/`. `PLAN.md` holds the target architecture and the order of work.

## Prerequisites

- [Bun](https://bun.sh) 1.x — runtime, package manager, and test runner
- [Python](https://www.python.org) 3.8 or later — staged-file handling for the pre-commit hook
- [Docker](https://www.docker.com) — local Postgres for development

## Setup

```bash
bun install
bun run db:up
```

`bun install` creates `node_modules` from the committed `bun.lock` and installs
the repository's Git hooks. Use `bun install --frozen-lockfile` to fail instead
of modifying the lockfile.

The pre-commit hook runs `bun run lint:staged`. It reformats the staged content
of every changed file, applying import organization and safe fixes, and rejects
a commit whose staged content Biome cannot parse. Editing below the index is
left alone: a partially staged file keeps its unstaged changes, and the commit
carries only the formatted staged lines. Non-fixable lint diagnostics are CI's
responsibility, not the hook's. Skip the hook with `git commit --no-verify`.

`bun run db:up` starts the Postgres service defined in `docker-compose.yml`
and waits until it is healthy. The service is reachable at
`postgres://rostrum:rostrum@127.0.0.1:5432/rostrum`.

## Commands

| Command | What it does |
| --- | --- |
| `bun run check` | Typechecks every workspace package with `tsc --noEmit` |
| `bun run format` | Formats all files with Biome |
| `bun run lint:staged` | Reformats staged content and rejects staged files Biome cannot parse, leaving unstaged working-tree changes untouched |
| `bun run lint` | Lints all files with Biome |
| `bun run test` | Runs unit and integration tests with `bun test` |
| `bun run db:up` | Starts the local Postgres service |
| `bun run db:down` | Stops the local Postgres service |

The repository has no build step: Bun runs TypeScript directly. Continuous
integration (`.github/workflows/ci.yml`) runs the same commands.

## Services

Rostrum runs three backend services that share one Postgres database:

- the **Control API** authors and publishes workflows, shows runs and events, and applies database migrations on startup;
- the **intake** service receives external events and run requests and queues them;
- **workers** execute queued work and advance runs.

Start a service with:

```bash
bun run --filter @rostrum/control-api start
bun run --filter @rostrum/intake start
bun run --filter @rostrum/worker start
```

Each service is currently an empty entrypoint.
