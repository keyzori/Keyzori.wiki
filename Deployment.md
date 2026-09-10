# Deployment

Choose Docker Compose for a complete local stack, or run Bun against your own PostgreSQL and Redis services.

The rebuild needs a **fresh PostgreSQL database** on first setup. It refuses an older Keyzori database without deleting it. Later updates to this rebuild use the normal migration steps below.

## Docker Compose

From the repository root, copy the example settings:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and replace these placeholders:

| Setting | What to enter |
| --- | --- |
| `KEYZORI_ADMIN_KEY` | A random secret of at least 32 characters. |
| `KEYZORI_POSTGRES_PASSWORD` | A random URL-safe password; hexadecimal characters work. |

Start the stack:

```powershell
docker compose up --build -d
docker compose ps -a
docker compose logs migrate server
```

Compose starts PostgreSQL 18, Redis 8, and Keyzori. The `migrate` service applies database changes and should exit with code `0`. The server waits for that success before starting.

Open `http://localhost:3000/docs` for the API reference. To view admin commands:

```powershell
docker compose exec server bun src/main.ts admin --help
```

PostgreSQL and Redis stay inside the Compose network. Their data is stored in named volumes. Compose supplies the internal connection URLs, so the localhost URLs in `.env` are not used by these containers.

The API binds to `127.0.0.1:3000` on the host by default. Change `KEYZORI_BIND_ADDRESS` or `KEYZORI_PORT` if needed. The port inside the container stays `3000`.

## Run with Bun

Install Bun 1.3.14 or newer and start your PostgreSQL and Redis services. Then:

```powershell
Copy-Item .env.example .env
```

Edit `KEYZORI_DATABASE_URL`, `KEYZORI_REDIS_URL`, and `KEYZORI_ADMIN_KEY` in `.env`. The database must already exist, and its user must be able to create tables and schemas.

```powershell
bun run setup
bun run db:migrate
bun run start
```

`setup` installs the locked server and plugin dependencies. `db:migrate` applies database changes and exits. `start` checks those migrations before accepting requests. For development, use `bun run dev` to restart when source files change.

Bun runs the TypeScript source directly. There is no binary to compile or `dist` directory to deploy.

## Updates and plugin changes

Back up PostgreSQL before an update. Use code or an image built for this rebuild, and keep the same settings for migration and server startup.

For Compose builds, after updating the source or adding a plugin:

```powershell
docker compose build
docker compose run --rm migrate
# Continue only if migration succeeded.
docker compose up -d
```

For Bun:

```powershell
bun run setup
bun run db:migrate
# Restart your running server after migration succeeds.
bun run start
```

When using a prebuilt image, set `KEYZORI_IMAGE` to the exact image tag or digest you intend to deploy. Confirm it contains the rebuild and your plugins; an older release is not compatible.

```powershell
docker compose pull server migrate
docker compose run --rm --no-build migrate
# Continue only if migration succeeded.
docker compose up --no-build -d
```

Repeated migration runs apply only pending changes. If migration fails, inspect its logs and fix the cause before retrying. Do not edit applied migration files or delete data to force startup.

## HTTPS and network access

Put an HTTPS reverse proxy in front of a public server. Configure `KEYZORI_TRUSTED_PROXIES` with only the proxy addresses or network ranges that actually connect to Keyzori. This lets the server identify the application's IP correctly. See [Configuration](Configuration).

Keep PostgreSQL and Redis private. Use `/health` to check whether the server responds and `/ready` to check its database connections. Compose uses `/ready` for its container healthcheck.

The image runs as a non-root user, and Compose gives it a read-only filesystem. On shutdown, Keyzori stops serving requests, waits for cleanup, and closes its database connections.

See [Operations](Operations) for backups and [Troubleshooting](Troubleshooting) for startup errors.
