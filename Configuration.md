# Configuration

Start with [`.env.example`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/.env.example). Keep secrets out of Git and logs.

## Which process gets what?

| Setting | Where it goes |
| --- | --- |
| `KZ_MASTER_KEY` | Server. Generate it with `bun run master-key`. |
| `KZ_DATABASE_URL` | Server. Use the restricted database role. |
| `KZ_MIGRATION_DATABASE_URL` | Migration job. Do not give it to the server. |
| `KZ_REDIS_URL` | Server. Keep Redis private. |
| `KZ_WEBHOOK_ENCRYPTION_KEY` | Server, if using webhooks. A separate 32-byte key in hex. Keep it with backups. |

## Network defaults

- **Compose:** only `127.0.0.1:6284` is published to the host.
- **Source:** the server defaults to `0.0.0.0:6284`; the example env sets loopback. Set `KZ_API_HOST` explicitly if running outside Compose.
- **Remote access:** use HTTPS. Only trust the proxies that actually connect to Keyzori.

[All settings and defaults](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#environment) ? [Deployment](Deployment)
