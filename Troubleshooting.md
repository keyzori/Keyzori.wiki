# 🩺 Troubleshooting

> *Symptom first. Find your symptom below, then the fix.*

Start with focused verification:

```powershell
bun run typecheck
bun run test
bun run db:check
$env:KEYZORI_LIVE_TEST_ENABLED="true"
bun run test:live
```

| Symptom | Section |
| :-- | :-- |
| Server will not start | [Startup](#-startup) |
| Activation is refused | [Activation is rejected](#-activation-is-rejected) |
| Session dies too soon | [Session expires unexpectedly](#️-session-expires-unexpectedly) |
| Usage calls fail | [Usage fails](#-usage-fails) |
| Stripe is out of sync | [Stripe](#-stripe) |
| Migration will not apply | [Migrations](#️-migrations) |

---

## 🚀 Startup

<details open>
<summary><b>❌ Stripe configuration is partial</b></summary>

<br/>

Set **both** `KEYZORI_STRIPE_SECRET_KEY` and `KEYZORI_STRIPE_WEBHOOK_SECRET`, or remove both.

> [!NOTE]
> Keyzori intentionally refuses partial configuration instead of exposing a webhook or controls that cannot reconcile safely.

</details>

<details>
<summary><b>❌ PostgreSQL or Redis is unavailable</b></summary>

<br/>

- Verify URL, credentials, TLS requirements, DNS, and firewall rules.
- Remember that `localhost` **inside a container refers to that container**.
- Check `/ready` — it returns `503` when either dependency fails.
- Confirm the committed `drizzle` directory is beside the compiled executable.

</details>

<details>
<summary><b>❌ Forwarded IPs are wrong</b></summary>

<br/>

Leave proxy trust disabled unless requests can arrive **only** through known proxies. When enabled, list the immediate proxy networks in `KEYZORI_TRUSTED_PROXY_CIDRS` — an incorrect value affects IP limits.

</details>

---

## 🔑 Licenses and SDK

### 🚫 Activation is rejected

Use the stable error code:

| Code | Fix |
| :-- | :-- |
| `LICENSE_INVALID` / `LICENSE_REVOKED` / `LICENSE_EXPIRED` | Inspect the secret and effective status. |
| `IP_NOT_ALLOWED` / `DEVICE_NOT_ALLOWED` | Inspect explicit **allowlists**. |
| `IP_REGISTRATION_LIMIT` / `DEVICE_REGISTRATION_LIMIT` | Release a registered slot, or raise the corresponding limit. |
| `CONCURRENT_SESSION_LIMIT` | Terminate sessions, or wait for the advertised TTL. |

> [!TIP]
> Type and policy changes apply on the **next** activation or heartbeat — there is nothing to restart.

### ⏱️ Session expires unexpectedly

Heartbeat, usage, and deactivation must use the server-issued token from activation **and** the same bound IP/device context.

Any of these invalidates a session:

- 🔴 a revoke
- 🔑 a secret rotation
- 🛑 explicit session termination
- ⚡ Redis loss
- ⏳ a missed TTL

Activate again after resolving the cause.

### 📊 Usage fails

| Code | Fix |
| :-- | :-- |
| `METER_NOT_FOUND` | Verify the **immutable** meter name. |
| `METER_ARCHIVED` | Create or use another active meter. |
| `METER_EXHAUSTED` | Top up or adjust the balance with an operator reason. |
| `USAGE_EVENT_CONFLICT` | The same `eventId` was reused with different meter or units. Generate an ID per logical event; keep it unchanged **only** for retries. |

> [!IMPORTANT]
> Activation and heartbeat **never** debit a meter. If a balance is dropping unexpectedly, something is calling `/v1/usage`.

### 🔓 A full secret was lost

> [!WARNING]
> Full secrets **cannot** be recovered from a hash.

Rotate the license, securely provision the new one-time `licenseKey`, and let Keyzori terminate existing sessions.

---

## 💳 Stripe

<details open>
<summary><b>❌ Signature verification fails</b></summary>

<br/>

- Confirm the endpoint uses **its own** `whsec_...` signing secret.
- Confirm the proxy does not transform the body.
- Confirm Stripe targets `/webhooks/stripe`.

> [!CAUTION]
> Never disable signature verification.

</details>

<details>
<summary><b>❌ Access does not match a recent event</b></summary>

<br/>

Request synchronization through `POST /admin/licenses/:id/actions/sync-stripe`. Keyzori retrieves **current** subscription state, so duplicate or out-of-order webhook delivery is not resolved by manually replaying event payloads.

> [!NOTE]
> Manual revocation always wins. Payment recovery clears only a Stripe-originated revocation.

</details>

---

## 🗄️ Migrations

**Before every release:** back up PostgreSQL, run `bun run db:check`.

> [!CAUTION]
> Never use `db:push` in production.

The vocabulary migration:

- ✅ preserves legacy secrets and data
- ✅ converts prior usage balance into a default `usage` meter
- ✅ converts legacy mixed trials into the standalone trial policy, with their remaining duration

If migration validation stops on invalid legacy values, repair those rows **deliberately** and rerun.

> [!WARNING]
> Do not edit migration history after shared deployment.

---

## ➡️ Related

[Operations](Operations) · [Configuration](Configuration) · [API reference](API-Reference) · [SDK reference](SDK-Reference)
