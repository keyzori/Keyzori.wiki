# 📊 Operations

What to watch, what to back up, and what to do when something breaks.

---

## 👀 Monitor

| Area | Watch |
| :-- | :-- |
| 🩺 Health | `/ready`, process restarts |
| 🌐 HTTP | 5xx and 429 rates |
| 🔑 Licensing | Why activations get rejected |
| 💳 Billing | Stripe sync failures |
| 🐘 PostgreSQL | Latency, storage |
| ⚡ Redis | Latency, memory, evictions |

The [statistics API](API-Reference#-activity-and-statistics) gives lifetime totals, time buckets, filters, and recent events.

Detailed activity is pruned after `KEYZORI_EVENT_RETENTION_DAYS`. Lifetime totals stay.

> [!CAUTION]
> Logs and exported telemetry must never contain license keys, admin credentials, database URLs, raw request bodies, or unscoped IP and device IDs.

---

## 💾 Backups

| Store | Holds | What to do |
| :-- | :-- | :-- |
| 🐘 **PostgreSQL** | Customers, key hashes, policy, registrations, meters, ledger, activity, Stripe state | ❗ **Back it up.** Test the restore. |
| ⚡ **Redis** | Sessions and rate-limit counters | Nothing. Losing it just means apps activate again. |

### Restoring

> [!WARNING]
> Order matters. Restoring PostgreSQL while Redis holds older sessions leaves tokens pointing at licenses that may no longer exist.

1. 🛑 Stop writes.
2. 🐘 Restore PostgreSQL.
3. 🗄️ Run migrations with the **matching Keyzori release**.
4. ⚡ Clear Redis if its state is from a different point.
5. ▶️ Start Keyzori, wait for `/ready`.
6. 💳 Re-sync linked Stripe subscriptions.

---

## 🚀 Deploying

**Before:** note the exact image tag, and take a tested PostgreSQL backup.

**During:** start the new image, let it migrate, and send traffic only after `/ready` passes. Check `keyzori admin --help` works.

> [!CAUTION]
> This release breaks the old contract and ships no aliases. Never run an older binary against a database this release has migrated.

**To recover:** stop writes, restore the pre-deployment backup, and run the matching image tag.

---

## 🔄 Rotating secrets

| Secret | How |
| :-- | :-- |
| 🔐 Admin key | Put the new one in `KEYZORI_ADMIN_API_KEY` and the old one in `KEYZORI_ADMIN_API_KEYS` until clients catch up. |
| 🔑 License key | Use the rotate action. The new key is shown once and every session is dropped. |
| 💳 Stripe webhook secret | Change it in Stripe and Keyzori together, so verification is never skipped. |

---

## 🕵️ Privacy

Activity feeds show only enough to find a customer or license. Exact IPs and device IDs live in the [per-license access view](API-Reference#-access-allowlists-and-registrations).

> [!TIP]
> Keep the shortest retention window your support and audit needs allow. Track export and backup retention separately.

---

## 🚨 Incidents

<details open>
<summary><b>🔓 A key leaked</b></summary>

<br/>

Rotate or revoke it, then confirm the sessions are gone.

</details>

<details>
<summary><b>🖥️ Device or IP slots full</b></summary>

<br/>

Check the registrations, free the stale slot, and check whether an allowlist entry turned that dimension restrictive. See [registrations and allowlists](Licensing-Model#registrations-and-allowlists-are-different-things).

</details>

<details>
<summary><b>📊 A customer disputes usage</b></summary>

<br/>

Read the usage ledger and its stored event-ID hash. Adjust only with a written reason.

</details>

<details>
<summary><b>💳 Stripe and Keyzori disagree</b></summary>

<br/>

Trigger a manual sync. It reads the current subscription rather than replaying old webhooks.

</details>

---

## ➡️ Related

[Deployment](Deployment) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [API reference](API-Reference)
