# ⚙️ Configuration

This page lists Keyzori's server settings, plus the variables used by Compose, migrations, and tests. Run commands from the repository root unless a guide says otherwise. Copy `.env.example` to `.env`, replace its credential placeholders, and keep that file out of git.

> [!CAUTION]
> Required settings must be supplied. Optional settings use the defaults below. Startup rejects invalid values, but successful validation does not prove that your firewall, TLS, backups, or external services are configured correctly.

The Bun source commands load environment files through Bun. Compose passes application settings from `.env`; its YAML contains only local service wiring. Standalone containers can use `docker run --env-file .env`. For a native deployment, supply variables through your service manager. Restart the server after changing its environment.

---

## 🔌 Services

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_DATABASE_URL` | ✅ | — | PostgreSQL URL, `postgres:` or `postgresql:`. |
| `KEYZORI_REDIS_URL` | ✅ | — | Redis URL, `redis:` or `rediss:`. |
| `KEYZORI_SERVER_HOST` | ➖ | `0.0.0.0` | Bind host. |
| `KEYZORI_SERVER_PORT` | ➖ | `3000` | Bind port, an integer from 1 to 65535. |

Example service URLs for a source process running on the same host as its databases:

```ini
KEYZORI_DATABASE_URL=postgresql://keyzori:URL_ENCODED_PASSWORD@127.0.0.1:5432/keyzori
KEYZORI_REDIS_URL=redis://127.0.0.1:6379
```

Create that PostgreSQL role and database separately. Reserved characters in a URL password must be percent-encoded. These loopback URLs do not reach your host from inside a container.

The supplied Compose file sets the server's host to `0.0.0.0`, port to `3000`, and service URLs to its internal `postgres` and `redis` services. Changing those four variables in `.env` does not override the Compose definitions. Use a separate Compose override when using external services.

## 🔐 Admin access

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_ADMIN_PASS` | ✅ | — | Password accepted through the `X-Admin-Key` header. |

> [!WARNING]
> Only the `/admin/*` routes need this. Keep it out of client apps and logs.

## 📊 Retention

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_EVENT_RETENTION_DAYS` | ➖ | `30` | Retention for detailed activity and minute buckets, **1–365** days. Startup and daily pruning leave lifetime totals intact. This does not prune usage ledgers or Stripe webhook records. |

---

## 💳 Stripe

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_STRIPE_SECRET_KEY` | 🔗 Both | Off | Stripe secret, used only by the operator integration. |
| `KEYZORI_STRIPE_WEBHOOK_SECRET` | 🔗 Both | Off | Signing secret for the webhook endpoint. |

| Neither set | One set | Both set |
| :-- | :-- | :-- |
| ✅ Stripe is off | ❌ **Startup fails** | ✅ Stripe is on |

Once on, point Stripe's subscription and invoice events at `/webhooks/stripe`. See [Stripe setup](Deployment#-stripe) for event selection and linking. The configured key and webhook signing secret must belong to the intended Stripe account and test/live environment.

---

## 🛡️ Rate limits and body size

| Variable | Default | Range |
| :-- | :-- | :-- |
| `KEYZORI_OPENAPI_ENABLED` | `true` | `true` or `false` |
| `KEYZORI_RATE_LIMIT_PER_MINUTE` | `60` | Admin, per IP. 1–100000 |
| `KEYZORI_LICENSE_RATE_LIMIT_PER_MINUTE` | `30` | Runtime, per caller **per endpoint**. 1–100000 |
| `KEYZORI_RATE_LIMIT_PER_IP_PER_MINUTE` | `6000` | Shared non-health application-route ceiling per IP, including runtime, admin, and webhook routes. 1–1000000 |
| `KEYZORI_MAX_REQUEST_BODY_BYTES` | `65536` | 1024–10485760 |

> [!TIP]
> The per-caller budget separates endpoints: activation is grouped by license key and device ID; other runtime requests are grouped by session token. All runtime endpoints also share the per-IP ceiling, so exhausting that ceiling can still block heartbeats.

---

## 🌍 Proxies

> [!NOTE]
> Proxy headers are ignored unless you turn them on.

| Variable | Default | Purpose |
| :-- | :-- | :-- |
| `KEYZORI_TRUST_PROXY_HEADERS` | `false` | Turns on trusted client-IP headers. |
| `KEYZORI_TRUSTED_PROXY_HEADER` | `x-forwarded-for` | Or `cf-connecting-ip`, `x-real-ip`, or `*` to reconcile all present headers. |
| `KEYZORI_TRUSTED_PROXY_CIDRS` | Empty | **Required** when trust is on. Your proxy networks, comma-separated. |

> [!CAUTION]
> These two settings have different meanings: `KEYZORI_TRUSTED_PROXY_HEADER=*` reconciles supported headers. `KEYZORI_TRUSTED_PROXY_CIDRS=*` trusts every connecting peer. Use the latter only when network controls restrict connections to your trusted proxies. Prefer explicit proxy CIDRs such as `127.0.0.1/32` for a local proxy, or the actual proxy subnet for a container deployment.

The proxy must overwrite client-supplied forwarding headers. Incorrect headers can make all clients appear to share one IP or cause existing sessions to fail their IP binding.

---

## 🗄️ Migrations

<details>
<summary><code>KEYZORI_DRIZZLE_MIGRATIONS_PATH</code> — you probably do not need this</summary>

<br/>

First location checked for migrations. If it does not exist, the resolver tries `drizzle` beside the executable and then under the working directory. The image finds its bundled directory. Use an explicit path only for a deliberate external bundle, and verify that the directory exists.

</details>

## Compose and test variables

| Variable | Used by | Meaning |
| :-- | :-- | :-- |
| `KEYZORI_POSTGRES_PASS` | Compose | Required URL-safe password shared by the server and PostgreSQL service. |
| `KEYZORI_PORT` | Compose | Optional host port bound on `127.0.0.1`; defaults to `3000`. |
| `KEYZORI_LIVE_TEST_ENABLED` | Live integration test | Set to `true` only when intentionally testing with disposable PostgreSQL and Redis services. Also supply the database URL, Redis URL, and admin password. |
---

## ➡️ Related

[Deployment](Deployment) · [Operations](Operations) · [Troubleshooting](Troubleshooting)
