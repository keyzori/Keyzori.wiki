# 🩺 Troubleshooting

Find your symptom, then the fix.

```powershell
bun run typecheck
bun run test
bun run db:check
$env:KEYZORI_LIVE_TEST_ENABLED="true"
bun run test:live
```

| Symptom | Go to |
| :-- | :-- |
| Server will not start | [Startup](#-startup) |
| Activation refused | [Activation is rejected](#-activation-is-rejected) |
| Session dies too soon | [Sessions expiring](#-sessions-expiring) |
| Usage calls fail | [Usage fails](#-usage-fails) |
| Stripe is out of sync | [Stripe](#-stripe) |
| Migration will not apply | [Migrations](#-migrations) |

---

## 🚀 Startup

<details open>
<summary><b>❌ Only one Stripe variable is set</b></summary>

<br/>

Set both `KEYZORI_STRIPE_SECRET_KEY` and `KEYZORI_STRIPE_WEBHOOK_SECRET`, or neither.

> [!NOTE]
> Keyzori refuses half-configured Stripe rather than exposing a webhook it cannot reconcile.

</details>

<details>
<summary><b>❌ PostgreSQL or Redis will not connect</b></summary>

<br/>

- Check the URL, credentials, TLS, DNS, and firewall.
- Inside a container, `localhost` means that container.
- `/ready` returns `503` when either one is down.
- Make sure the `drizzle` directory sits next to the binary.

</details>

<details>
<summary><b>❌ Client IPs are wrong</b></summary>

<br/>

Leave proxy trust off unless requests can only arrive through your proxies. When on, list those proxy networks in `KEYZORI_TRUSTED_PROXY_CIDRS` — a wrong value breaks IP limits.

</details>

---

## 🔑 Licenses and SDK

### 🚫 Activation is rejected

Read the error code:

| Code | Fix |
| :-- | :-- |
| `LICENSE_INVALID` / `LICENSE_REVOKED` / `LICENSE_EXPIRED` | Check the key and the status. |
| `IP_NOT_ALLOWED` / `DEVICE_NOT_ALLOWED` | Check the allowlists. |
| `IP_REGISTRATION_LIMIT` / `DEVICE_REGISTRATION_LIMIT` | Free a slot or raise the limit. |
| `CONCURRENT_SESSION_LIMIT` | Terminate sessions or wait 45 seconds. |

> [!TIP]
> Type and policy changes apply on the next activation or heartbeat. Nothing to restart.

### ⏱️ Sessions expiring

Heartbeat, usage, and deactivate need the token from activation, the same `deviceId`, and the same source IP.

A session dies on any of these:

- 🔴 a revoke
- 🔑 a key rotation
- 🛑 a terminate-sessions call
- ⚡ Redis loss
- ⏳ a missed 45-second heartbeat

Fix the cause, then activate again.

### 📊 Usage fails

| Code | Fix |
| :-- | :-- |
| `METER_NOT_FOUND` | Check the meter name. Names cannot change. |
| `METER_ARCHIVED` | Use an active meter. |
| `METER_EXHAUSTED` | Top up or adjust the balance, with a reason. |
| `USAGE_EVENT_CONFLICT` | You reused an `eventId` with different data. Use a new ID per event; reuse it only for retries. |

> [!IMPORTANT]
> Activation and heartbeat never spend a meter. If a balance is dropping, something is calling `/v1/usage`.

### 🔓 A key was lost

> [!WARNING]
> Keys cannot be recovered from a hash.

Rotate the license, deliver the new key securely, and let Keyzori drop the old sessions.

---

## 💳 Stripe

<details open>
<summary><b>❌ Signature verification fails</b></summary>

<br/>

- Use that endpoint's own `whsec_...` secret.
- Make sure the proxy does not rewrite the body.
- Point Stripe at `/webhooks/stripe`.

> [!CAUTION]
> Never turn signature verification off.

</details>

<details>
<summary><b>❌ Access does not match a recent event</b></summary>

<br/>

Call `POST /admin/licenses/:id/actions/sync-stripe`. It reads the current subscription, so replaying old webhooks will not help.

> [!NOTE]
> A manual revocation always wins. A recovered payment clears only a Stripe revocation.

</details>

---

## 🗄️ Migrations

Before a release: back up PostgreSQL and run `bun run db:check`.

> [!CAUTION]
> Never use `db:push` in production.

The vocabulary migration keeps legacy keys and data, turns old usage balances into a default `usage` meter, and turns legacy mixed trials into the standalone trial policy with their remaining time.

If validation stops on bad legacy values, fix those rows and rerun.

> [!WARNING]
> Never edit migration history after it has shipped.

---

## ➡️ Related

[Operations](Operations) · [Configuration](Configuration) · [API reference](API-Reference) · [SDK reference](SDK-Reference)
