# 🩺 Troubleshooting

Start with the error message/code and the relevant section below. For a source checkout, these checks do not need live PostgreSQL or Redis:

```powershell
bun run typecheck
bun run test
bun run db:check
```

`bun run db:check` validates migration files; it does not confirm that a live database has those migrations applied. Live integration tests write test data and require disposable PostgreSQL and Redis services. Do not run them against production just to investigate a problem. See [Configuration](Configuration#compose-and-test-variables) for the opt-in variables.

| Symptom | Go to |
| :-- | :-- |
| Server will not start | [Startup](#-startup) |
| Activation refused | [Activation is rejected](#-activation-is-rejected) |
| Session dies too soon | [Sessions expiring](#sessions-expiring) |
| Usage calls fail | [Usage fails](#-usage-fails) |
| Stripe is out of sync | [Stripe](#-stripe) |
| Migration will not apply | [Migrations](#migrations) |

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
- Once the server is listening, `/ready` returns `503` when either dependency is unavailable. An initial connection or migration failure can stop startup before any HTTP route exists.
- Make sure the `drizzle` directory sits next to the binary.

</details>

<details>
<summary><b>❌ Client IPs are wrong</b></summary>

<br/>

Leave proxy trust off unless requests can only arrive through your proxies. When on, list those proxy networks in `KEYZORI_TRUSTED_PROXY_CIDRS` — a wrong value breaks IP limits.

</details>

---

## 🔑 Licenses and sessions

### 🚫 Activation is rejected

Read the error code:

| Code | Fix |
| :-- | :-- |
| `LICENSE_INVALID` / `LICENSE_REVOKED` / `LICENSE_EXPIRED` | Check the key and the status. |
| `IP_NOT_ALLOWED` / `DEVICE_NOT_ALLOWED` | Check the allowlists. |
| `IP_REGISTRATION_LIMIT` / `DEVICE_REGISTRATION_LIMIT` | Free a slot or raise the limit. |
| `CONCURRENT_SESSION_LIMIT` | Stop unwanted clients or explicitly terminate their sessions. A session expires within 45 seconds of its last refresh; a client that keeps heartbeating will not release its slot just because you wait. |

> [!TIP]
> Type and policy changes apply on the next activation or heartbeat. Nothing to restart.

### Sessions expiring

Heartbeat, usage, and deactivate need the token from activation, the same `deviceId`, and the same source IP.

A session dies on any of these:

- 🔴 a revoke
- 🔑 a key rotation
- 🛑 a terminate-sessions call
- ⚡ Redis loss
- ⏳ no successful server refresh within the 45-second TTL

Send heartbeats before the 45-second TTL expires. After a fatal session or license error, stop protected application work, fix the cause, and establish a new session. A revoked license must be restored; a rotated key must be replaced.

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

## Migrations

Before a release: back up PostgreSQL and run `bun run db:check`.

> [!CAUTION]
> Never use `db:push` in production.

Use the migration files shipped with the intended release. `serve` runs them before opening the HTTP port. For an upgrade from an older schema, test a copy of the database first and inspect the migration error before changing rows. Preserve a backup of the failing state. Do not delete migration records or edit data blindly to make startup pass.

> [!WARNING]
> Never edit migration history after it has shipped.

---

## ➡️ Related

[Operations](Operations) · [Configuration](Configuration) · [API reference](API-Reference)
