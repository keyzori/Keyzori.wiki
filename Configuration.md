# ⚙️ Configuration

> Keyzori reads **only** `KEYZORI_`-prefixed runtime variables.

Copy `.env.example`, replace placeholder secrets, and keep the file out of source control.

> [!CAUTION]
> Configuration is **validated, not defaulted**. Startup throws on placeholder or short admin keys, bad URLs or protocols, out-of-range integers, and invalid proxy CIDRs. A server that starts is a server that was configured correctly.

---

## 🔌 Required services

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_DATABASE_URL` | ✅ | — | PostgreSQL URL using `postgres:` or `postgresql:`. |
| `KEYZORI_REDIS_URL` | ✅ | — | Redis URL using `redis:` or `rediss:`. |
| `KEYZORI_SERVER_HOST` | ➖ | `0.0.0.0` | Bind host. |
| `KEYZORI_SERVER_PORT` | ➖ | `3000` | Bind port. |

## 🔐 Admin access

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_ADMIN_API_KEY` | ✅ | — | Primary `X-Admin-Key`; **at least 32 non-placeholder characters**. |
| `KEYZORI_ADMIN_API_KEYS` | ➖ | Empty | Comma-separated previous/secondary admin keys, for rotation. |

> [!WARNING]
> The admin API key is required only by the authenticated `/admin/*` HTTP routes. Keep it out of client applications and logs.

## 📊 Retention

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_EVENT_RETENTION_DAYS` | ➖ | `30` | Detailed activity retention, **1–365** days. Lifetime totals remain regardless. |

---

## 💳 Optional Stripe synchronization

| Variable | Required | Default | Purpose |
| :-- | :--: | :-- | :-- |
| `KEYZORI_STRIPE_SECRET_KEY` | 🔗 Together | Disabled | Stripe server secret, used only by the operator integration. |
| `KEYZORI_STRIPE_WEBHOOK_SECRET` | 🔗 Together | Disabled | Signing secret for the Keyzori webhook endpoint. |

| Both absent | Only one set | Both set |
| :-- | :-- | :-- |
| ✅ Stripe routes and processing disabled | ❌ **Startup fails clearly** | ✅ Integration enabled |

After enabling, configure Stripe to deliver subscription and invoice lifecycle events to `/webhooks/stripe`.

---

## 🛡️ HTTP and abuse controls

| Variable | Default | Accepted values |
| :-- | :-- | :-- |
| `KEYZORI_OPENAPI_ENABLED` | `true` | `true` or `false` |
| `KEYZORI_RATE_LIMIT_PER_MINUTE` | `60` | Admin per-IP budget, **1–100000** |
| `KEYZORI_LICENSE_RATE_LIMIT_PER_MINUTE` | `30` | Runtime principal budget **per endpoint**, 1–100000 |
| `KEYZORI_RATE_LIMIT_PER_IP_PER_MINUTE` | `6000` | Coarse runtime IP ceiling, **1–1000000** |
| `KEYZORI_MAX_REQUEST_BODY_BYTES` | `65536` | Request body limit, **1024–10485760** |

> [!TIP]
> Runtime budgets are isolated per endpoint, so a burst of usage traffic cannot exhaust heartbeat or deactivation capacity.

---

## 🌍 Trusted proxies

> [!NOTE]
> Proxy headers are **ignored by default**. Nothing below applies until you opt in.

| Variable | Default | Purpose |
| :-- | :-- | :-- |
| `KEYZORI_TRUST_PROXY_HEADERS` | `false` | Enables trusted client-IP headers. |
| `KEYZORI_TRUSTED_PROXY_HEADER` | `x-forwarded-for` | `x-forwarded-for`, `cf-connecting-ip`, `x-real-ip`, or `*` to reconcile all present headers. |
| `KEYZORI_TRUSTED_PROXY_CIDRS` | Empty | **Required** when trust is enabled; comma-separated immediate-proxy CIDRs. |

> [!CAUTION]
> Use `*` for the CIDR value **only** when a firewall makes direct access impossible. Otherwise list the exact reverse-proxy networks, or clients can spoof IP-based limits.

---

## 🗄️ Migration location

<details>
<summary><code>KEYZORI_DRIZZLE_MIGRATIONS_PATH</code> — you almost certainly do not need this</summary>

<br/>

Overrides migration discovery. The compiled image normally finds its embedded `drizzle` directory automatically; use the override only for a deliberate external migration bundle.

</details>

---

## ➡️ Related

[Deployment](Deployment) · [Operations](Operations) · [Troubleshooting](Troubleshooting)
