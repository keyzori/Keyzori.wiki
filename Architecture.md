# Architecture

Keyzori is one root Bun application. `src/main.ts serve` starts HTTP; `migrate` applies migrations and exits; `admin` runs an HTTP client; `healthcheck` queries readiness. There are no standalone binaries or workspace applications.

Feature folders under `src` own routes, ArkType schemas, services, repositories, and Drizzle tables. Elysia handlers pass validated values to constructor-injected classes. Core services use concrete repositories and explicit transaction boundaries. No controller inheritance, generic repository, or DI framework is required.

PostgreSQL through Bun SQL and matched Drizzle ORM/Kit `1.0.0-rc.5-ab785fc` stores durable state. RC `defineRelations` configures relational queries. JSON is limited to metadata. UUIDs, timezone-aware timestamps, foreign keys, uniqueness, and checks enforce storage invariants.

Every admission, policy mutation, and runtime operation locks the license row. Redis scripts atomically manage session limits and expiration. Session data binds the token hash to license, device hash, canonical IP, and persisted policy revision. Type changes discard the former type configuration. Usage ledger entries remain durable historical receipts.

The one-shot migrate command validates plugins, takes a PostgreSQL lock, verifies history, applies core then enabled-plugin migrations, and exits without HTTP, Redis connections, or workers. Server startup verifies the required migration names/hashes under the same lock, then runs lifecycle hooks and listens. Pending or modified migrations prevent startup. An existing legacy database is refused without erasing data. Core and each plugin have independent journals in `keyzori_migrations`.

Shutdown stops accepting requests, waits for requests and plugin cleanup, then closes Redis/PostgreSQL. Lifecycle promises are explicitly awaited because the pinned Elysia Bun adapter does not await them itself.

Plugins default-export a class with `name` and synchronous `create(context)`. Context exposes database/Redis, core services, environment, logging, and the shared admin guard. Returned Elysia instances declare `prefix: "/plugins/<name>"`. Nested administrative instances declare `prefix: "/admin"` and use the guard. The loader mounts with `.use(instance)`; it never rewrites paths. Duplicate registrations are audited synchronously before Elysia can replace them.

Plugins own dependencies, configuration, migrations, tables, CLI extensions, and lifecycle workers. There is no hot reload or dependency graph. Stripe follows this same contract; core contains no Stripe-specific application code.

See [Plugins](Plugins), [Runtime Flow](Runtime-Flow), and [Deployment](Deployment).
