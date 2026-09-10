# Deployment

Requires Bun 1.3.14+, PostgreSQL, and Redis. Use a fresh database: legacy databases are refused without deletion. Existing old HTTP and environment contracts are obsolete.

Copy .env.example to .env, set dependency URLs and a random KEYZORI_ADMIN_KEY, then run bun run setup, bun run db:migrate, and bun run start. The one-shot migration command applies core then enabled-plugin migrations under a PostgreSQL lock and exits. It uses the same environment as the server but opens no Redis connection, HTTP listener, or workers. Server startup verifies migration history and refuses pending or modified migrations.

Bun runs the TypeScript source directly with bun src/main.ts serve. There is no compilation, bundling, dist output, or standalone executable. Plugins retain their source and dependency boundaries.

bun run docker:build builds the root Dockerfile. The multi-stage image installs dependencies at build time, runs as the bun user, and supports a read-only filesystem. Docker's entrypoint is bun src/main.ts; its default command is serve.

One compose.yml runs the complete stack with docker compose up --build -d. Set KEYZORI_ADMIN_KEY and a URL-safe KEYZORI_POSTGRES_PASSWORD in .env. PostgreSQL and Redis remain on the private Compose network, with persistent named volumes. Compose supplies their internal URLs. The API binds to localhost; KEYZORI_BIND_ADDRESS and KEYZORI_PORT control its host binding. The Alpine runtime image contains production dependencies and TypeScript source without dev tooling or compiled output.

Compose uses the same image for the one-shot migrate service and server. The migrate service has restart disabled and no healthcheck; server depends on its successful completion. On upgrades or plugin enablement, run docker compose build, docker compose run --rm migrate, then docker compose up -d. Failed migrations exit nonzero; inspect the migrate logs before retrying. Repeated jobs apply only pending migrations. No database is automatically erased. For published images, set KEYZORI_IMAGE, run docker compose pull server migrate, then docker compose up --no-build -d.

Terminate TLS at your reverse proxy and configure only its real IP ranges in KEYZORI_TRUSTED_PROXIES. Limit database/Redis access to the application. Use /ready for readiness and /health for liveness. SIGTERM/SIGINT drains requests, awaits worker cleanup, and closes dependencies.

Test the actual container with bun run docker:smoke. It provisions isolated containers, exercises API/CLI/webhook/restart and the Compose migration failure/retry path, verifies non-root read-only operation, and cleans up. No real Stripe account is contacted. Run bun run test:local for the complete behavioral suite and coverage with isolated PostgreSQL/Redis.
