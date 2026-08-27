# 📊 Operations

> *Running Keyzori in production: what to watch, what to back up, and what to do when something breaks.*

---

## 👀 Monitor

Track these signals:

| Category | Watch |
| :-- | :-- |
| 🩺 Health | `/ready`, process restarts |
| 🌐 HTTP | 5xx and 429 rates |
| 🔑 Licensing | Activation rejection reasons |
| 💳 Billing | Stripe synchronization failures |
| 🐘 PostgreSQL | Latency, storage |
| ⚡ Redis | Latency, memory, evictions |

The authenticated [statistics API](API-Reference#-activity-and-statistics) provides lifetime totals, time buckets, filters, and recent detailed events.

Detailed activity is pruned after `KEYZORI_EVENT_RETENTION_DAYS`; **lifetime totals remain**. Heartbeats also update minute buckets.

> [!CAUTION]
> Logs and exported telemetry must **never** contain full license keys, admin credentials, database URLs, raw request bodies, or unscoped IP/device identifiers.

---

## 💾 Back up and restore

| Store | Contains | Backup posture |
| :-- | :-- | :-- |
| 🐘 **PostgreSQL** | Customers, license hashes and policy, access registrations, meters and ledger entries, activity totals, Stripe sync state | ❗ **Required** — tested point-in-time or scheduled recovery |
| ⚡ **Redis** | Runtime sessions, rate-limit state | Recreatable — but losing it invalidates active sessions |

> [!NOTE]
> A Redis loss is survivable. Plan for clients to **activate again** after recovery.

### Restore procedure

> [!WARNING]
> Follow these in order. Restoring PostgreSQL without clearing mismatched Redis state leaves sessions pointing at licenses that may no longer exist.

1. 🛑 Stop write traffic.
2. 🐘 Restore PostgreSQL to a consistent point.
3. 🗄️ Apply committed migrations with the **matching Keyzori release**.
4. ⚡ Clear or replace Redis session data if its state is not from the same point.
5. ▶️ Start Keyzori and wait for `/ready`.
6. 💳 Reconcile linked Stripe subscriptions from current Stripe state.

---

## 🚀 Deploy and recover

**Before every deployment:**

- 📌 Record the exact release image tag.
- 💾 Take a tested PostgreSQL backup.

**During:** start the new image, let it apply its committed migrations, and shift traffic **only after `/ready` succeeds**. Confirm `keyzori admin --help` during the rollout.

> [!CAUTION]
> This release is a clean contract break and provides **no** old API, SDK, CLI, or schema aliases. Do not run an older Keyzori binary against a database migrated by this release.

**Recovery** means stopping writes and restoring the matching pre-deployment database backup with the matching release image tag.

---

## 🔄 Rotate secrets

| Secret | Procedure |
| :-- | :-- |
| 🔐 Admin API key | Put the new value in `KEYZORI_ADMIN_API_KEY` and the previous value **temporarily** in `KEYZORI_ADMIN_API_KEYS`. |
| 🔑 License secret | Use the explicit rotate action. The new full `licenseKey` is shown **once** and all existing runtime sessions are terminated. |
| 💳 Stripe webhook secret | Update Stripe **and** Keyzori together, so signature verification is never silently bypassed. |

---

## 🕵️ Privacy and retention

Activity feeds show only identifiers needed to locate a customer or license. Exact IP and device values are limited to the [authenticated per-license access view](API-Reference#-access-allowlists-and-registrations).

> [!TIP]
> Choose the **shortest** detailed retention period compatible with support and audit needs, and document any export or backup retention separately.

---

## 🚨 Incident actions

<details open>
<summary><b>🔓 Compromised license</b></summary>

<br/>

Rotate or revoke it, and verify session termination.

</details>

<details>
<summary><b>🖥️ Unexpected device/IP exhaustion</b></summary>

<br/>

Inspect registrations, remove the affected slot, and confirm whether an explicit allowlist became restrictive. See [registrations vs. allowlists](Licensing-Model#registrations-vs-allowlists).

</details>

<details>
<summary><b>📊 Meter dispute</b></summary>

<br/>

Inspect the immutable usage ledger and its stored event-ID digest. Adjust **only** with a documented operator reason.

</details>

<details>
<summary><b>💳 Stripe mismatch</b></summary>

<br/>

Request a manual synchronization. It retrieves the **current** subscription rather than replaying old webhook state.

</details>

---

## ➡️ Related

[Deployment](Deployment) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [API reference](API-Reference)
