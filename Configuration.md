# ⚙️ Configuration

Keyzori reads only `KEYZORI_` variables. Copy `.env.example`, replace the placeholders, and keep the file out of git.

> [!CAUTION]
> Settings are validated, not defaulted. Startup fails on placeholder or short admin keys, bad URLs, out-of-range numbers, and invalid proxy CIDRs. If it starts, it is configured.

---

## 🔌 Services

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_DATABASE_URL` | ✅ | — | PostgreSQL URL, `postgres:` or `postgresql:`. |
| `KEYZORI_REDIS_URL` | ✅ | — | Redis URL, `redis:` or `rediss:`. |
| `KEYZORI_SERVER_HOST` | ➖ | `0.0.0.0` | Bind host. |
| `KEYZORI_SERVER_PORT` | ➖ | `3000` | Bind port. |

## 🔐 Admin access

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_ADMIN_API_KEY` | ✅ | — | Your `X-Admin-Key`. **32+ characters**, no placeholders. |
| `KEYZORI_ADMIN_API_KEYS` | ➖ | Empty | Old keys, comma-separated, so you can rotate without downtime. |

> [!WARNING]
> Only the `/admin/*` routes need this. Keep it out of client apps and logs.

## 📊 Retention

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_EVENT_RETENTION_DAYS` | ➖ | `30` | How long detailed activity is kept, **1–365**. Lifetime totals stay forever. |

---

## 💳 Stripe

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_STRIPE_SECRET_KEY` | 🔗 Both | Off | Stripe secret, used only by the operator integration. |
| `KEYZORI_STRIPE_WEBHOOK_SECRET` | 🔗 Both | Off | Signing secret for the webhook endpoint. |

| Neither set | One set | Both set |
| :-- | :-- | :-- |
| ✅ Stripe is off | ❌ **Startup fails** | ✅ Stripe is on |

Once on, point Stripe's subscription and invoice events at `/webhooks/stripe`.

---

## 🛡️ Rate limits and body size

| Variable | Default | Range |
| :-- | :-- | :-- |
| `KEYZORI_OPENAPI_ENABLED` | `true` | `true` or `false` |
| `KEYZORI_RATE_LIMIT_PER_MINUTE` | `60` | Admin, per IP. 1–100000 |
| `KEYZORI_LICENSE_RATE_LIMIT_PER_MINUTE` | `30` | Runtime, per caller **per endpoint**. 1–100000 |
| `KEYZORI_RATE_LIMIT_PER_IP_PER_MINUTE` | `6000` | Runtime ceiling per IP. 1–1000000 |
| `KEYZORI_MAX_REQUEST_BODY_BYTES` | `65536` | 1024–10485760 |

> [!TIP]
> Runtime budgets are per endpoint, so a flood of usage calls cannot starve heartbeats.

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
> Use `*` only when a firewall makes direct access impossible. Otherwise list your proxy networks, or clients can fake their IP and dodge IP limits.

---

## 🗄️ Migrations

<details>
<summary><code>KEYZORI_DRIZZLE_MIGRATIONS_PATH</code> — you probably do not need this</summary>

<br/>

Overrides where migrations are found. The image finds its own `drizzle` directory. Use this only for a deliberate external bundle.

</details>

---

## ➡️ Related

[Deployment](Deployment) · [Operations](Operations) · [Troubleshooting](Troubleshooting)
