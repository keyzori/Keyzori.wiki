# Configuration

When running Bun from the repository root, put settings in `.env` or set them in the process environment. Start with `.env.example`. Restart the server after changing settings.

These names belong to the rebuild. Older environment variable names are not supported.

## Server settings

| Variable | Default | Meaning and allowed values |
| --- | --- | --- |
| `KEYZORI_ADMIN_KEY` | Required | Secret for admin API requests. At least 32 characters; send it as `X-Admin-Key`. |
| `KEYZORI_DATABASE_URL` | Required | PostgreSQL connection URL, starting with `postgres://` or `postgresql://`. Use a fresh database for first setup. |
| `KEYZORI_REDIS_URL` | Required | Redis connection URL, starting with `redis://` or `rediss://`. |
| `KEYZORI_HOST` | `0.0.0.0` | Address the Bun server listens on. Use `127.0.0.1` for local-only access. |
| `KEYZORI_PORT` | `3000` | Listening port, from `0` to `65535`. With Bun, `0` asks the system to choose a port. |
| `KEYZORI_SESSION_TTL` | `60` | Seconds a session lasts after activation or heartbeat. Range: `5–3600`. |
| `KEYZORI_ACTIVITY_RETENTION_DAYS` | `30` | Days to keep activity records. Range: `1–3650`. |
| `KEYZORI_RATE_LIMIT` | `120` | Requests allowed per IP and request group in a 60-second window. Range: `1–100000`. |
| `KEYZORI_TRUSTED_PROXIES` | Empty | Comma-separated proxy IPs or CIDR network ranges, such as `127.0.0.1,10.0.0.0/24`. |
| `KEYZORI_PLUGINS` | Empty | Comma-separated installed plugin names, such as `stripe`. Plugins load alphabetically. Duplicate names are rejected. |

The rate limiter uses separate groups for paths beginning with `/admin` and other application routes. Plugin routes use the latter group, including plugin admin routes. `/health`, `/ready`, `/docs`, and `/openapi.json` are exempt.

Generate an admin key locally, then save the result in `.env`:

```powershell
bun -e 'console.log(crypto.randomUUID()+crypto.randomUUID())'
```

Keep this key on the server or admin machine. Applications using licenses should never receive it.

## Docker Compose settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `KEYZORI_POSTGRES_PASSWORD` | Required | Password for Compose's PostgreSQL user. Use a URL-safe random value. |
| `KEYZORI_BIND_ADDRESS` | `127.0.0.1` | Host address where Compose exposes the API. |
| `KEYZORI_PORT` | `3000` | Host port where Compose exposes the API. |
| `KEYZORI_IMAGE` | `keyzori:local` | Image name used by the server and migration service. |

Compose fixes the container's listening address to `0.0.0.0:3000` and supplies internal PostgreSQL and Redis URLs. Other `.env` settings, including plugin settings, are passed into the application containers.

The database password initializes a new PostgreSQL volume. Changing this value alone does not change the password inside an existing database.

## CLI and healthcheck

`KEYZORI_URL` is the server address, such as `https://licenses.example.com`. The CLI defaults to `http://127.0.0.1:3000`; the healthcheck defaults to localhost and `KEYZORI_PORT`.

For the CLI, use an HTTP or HTTPS origin with no path, query, or credentials. Admin commands also need `KEYZORI_ADMIN_KEY`. Enable plugin commands with `KEYZORI_PLUGINS`. The CLI does not need direct PostgreSQL or Redis access.

If Compose maps a different host port, use that port for a CLI running on the host. A CLI inside the server container still connects to port `3000`.

## Proxy addresses

Keyzori normally uses the IP of the connecting client. It reads `X-Forwarded-For` only when that connection comes from a trusted proxy. It checks the header from right to left and stops at the first untrusted address. Other forwarded-IP headers are ignored.

List only your real proxies. Trusting every address would let direct clients claim another IP. If Keyzori cannot determine the connection IP, it rejects the request.

## Plugins and tests

The Stripe plugin needs `KEYZORI_STRIPE_SECRET_KEY` and `KEYZORI_STRIPE_WEBHOOK_SECRET` when `stripe` is enabled. See [Plugins](Plugins).

Tests use `KEYZORI_TEST_DATABASE_URL` and `KEYZORI_TEST_REDIS_URL`. Point them at isolated test services. They do not fall back to the server's database URLs.
