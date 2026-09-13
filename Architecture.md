# Architecture

Keyzori runs as one Bun application. PostgreSQL stores long-term data; Redis holds short-lived sessions and request counters. Plugins add optional features such as Stripe billing.

## Entry points

All entry points use `src/main.ts`:

| Command | Purpose |
| --- | --- |
| `bun src/main.ts serve` | Start the HTTP server and enabled plugin workers. |
| `bun src/main.ts migrate` | Apply database changes and exit. |
| `bun src/main.ts admin --help` | Show the HTTP admin CLI. |
| `bun src/main.ts healthcheck` | Check the server's `/ready` endpoint. |

Bun runs TypeScript directly. There is no compile step or separate executable. The CLI talks to the HTTP API, so an admin machine does not need database access.

## Code layout

| Location | Contents |
| --- | --- |
| `src/customers`, `src/licenses`, `src/access` | Customer records, license rules, and access controls. |
| `src/sessions`, `src/meters`, `src/activity` | Active sessions, usage tracking, and activity history. |
| `src/application` | Connects the parts of the server and handles startup/shutdown. |
| `src/database` | Database connections, table relationships, and migrations. |
| `src/cli` | Admin commands and their shared HTTP client. |
| `src/shared` | Common settings, authentication, errors, and security helpers. |
| `plugins/<name>` | Each plugin's routes, settings, storage, and workers. |
| `tests` | Unit tests and tests using real PostgreSQL and Redis. |

Each feature keeps its routes, input schemas, service classes, repository classes, and tables together. A **schema** describes valid input. A **service** applies the feature's rules. A **repository** reads and writes its data.

Elysia handles HTTP requests. ArkType validates input. Drizzle describes database tables and queries, using Bun's SQL connection. Route handlers pass validated input to small service classes. Classes receive their dependencies through their constructors.

## Data and simultaneous requests

PostgreSQL stores customers, licenses, access rules, registrations, meters, usage receipts, and activity. Plugin tables and migration history live there too.

Redis stores session records and request counters. Losing Redis data requires clients to activate again, but does not erase licenses or usage receipts.

Operations that change or use a license coordinate through a database lock on that license. This keeps overlapping activation, policy, and usage requests from applying conflicting changes. Redis scripts check and reserve session slots together so concurrent activations cannot bypass the limit.

Each server also queues runtime work before opening SQL transactions: one operation runs per license, with at most 64 admitted operations per license and 1,024 across the process. Activation uses a separate queue keyed by the license-key digest. Excess work returns `503 UNAVAILABLE`. This prevents one busy license from occupying every database connection while waiting for its row lock. Database locks still coordinate different server replicas and administrative changes; the local queue does not replace them.

Each license has a policy revision: a number increased when its settings change. Sessions remember the revision they activated against. A mismatch makes an old session unusable, even if it has not yet expired.

Usage totals and their receipts are saved together in one database transaction. An operation either saves both or neither. Event IDs let a client safely retry an uncertain usage request.

## Startup and migrations

The migration command validates enabled plugins, takes a database lock, applies core migrations followed by plugin migrations, then exits. It does not start an HTTP listener, Redis connection, or background worker.

The server takes the same database lock, checks applied migration names and contents, and applies pending core and enabled-plugin migrations before starting workers or listening. Missing or changed migration history and migration failures prevent startup. Core and plugins keep separate history tables in `keyzori_migrations`.

A first setup needs a fresh database. An older Keyzori database is refused without deleting its data.

## Plugins and shutdown

Plugins return their own Elysia application under `/plugins/<name>`. They own their dependencies, settings, tables, migrations, workers, and optional CLI commands. Plugin admin routes use the shared admin-key check.

Startup validates plugins and waits for their startup work before listening. Shutdown stops serving requests, waits for cleanup, and closes Redis and PostgreSQL. See [Plugins](Plugins) for the development contract.
