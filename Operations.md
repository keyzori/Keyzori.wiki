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

Detailed activity and minute buckets are pruned at startup and daily using `KEYZORI_EVENT_RETENTION_DAYS`. Lifetime totals stay. This policy does not delete customer/license records, usage ledgers, or persisted Stripe webhook payloads; manage backup retention and storage growth separately.

For the production Compose deployment:

```powershell
docker compose ps
docker compose logs --tail 100 server
Invoke-RestMethod http://127.0.0.1:3000/ready
docker compose exec server keyzori healthcheck
```

The healthcheck exits 0 for a successful readiness response and 1 on failure. `/health` only proves the process is responding; use `/ready` for dependency availability. If the server failed before listening, neither endpoint will be reachable. Check logs privately and redact secrets before sharing them.

> [!CAUTION]
> Logs and exported telemetry must never contain license keys, admin credentials, database URLs, raw request bodies, or unscoped IP and device IDs.

---

## 💾 Backups

| Store | Holds | What to do |
| :-- | :-- | :-- |
| 🐘 **PostgreSQL** | Customers, key hashes, policy, registrations, meters, ledger, activity, Stripe state | ❗ **Back it up.** Test the restore. |
| ⚡ **Redis** | Sessions and rate-limit counters | Choose persistence and availability according to the outage you can tolerate. Losing it invalidates sessions and clears rate-limit history; it does not delete PostgreSQL license or meter data. |

The supplied Compose configuration persists PostgreSQL in a named volume but gives Redis no persistent volume. A Docker volume is not a backup: keep PostgreSQL backups off the database host and test restoration.

### Create a PostgreSQL backup

For the supplied Compose file, this PowerShell example writes a custom-format backup inside the PostgreSQL container, then copies it to the host. Use a unique destination for each backup:

```powershell
$backupName = "keyzori-$(Get-Date -Format yyyyMMdd-HHmmss).dump"
docker compose exec -T postgres pg_dump -U keyzori -d keyzori -Fc -f "/tmp/$backupName"
# Continue only if pg_dump succeeded.
if ($LASTEXITCODE -ne 0) { throw "PostgreSQL backup failed" }
docker compose cp "postgres:/tmp/$backupName" ".\$backupName"
if ($LASTEXITCODE -ne 0) { throw "Backup copy failed" }
```

Protect the resulting file: it contains customer information, license hashes, access identifiers, and Stripe data. Record the source image digest/version with it. For managed PostgreSQL, use the provider's backup and restore procedure or compatible PostgreSQL client tools. A successful `pg_dump` is not proof of recoverability; restore a copy into an isolated database and test it.

### Restoring

> [!WARNING]
> Order matters. Restoring PostgreSQL while Redis holds older sessions leaves tokens pointing at licenses that may no longer exist.

1. Stop Keyzori instances and operator jobs that can write to the database. Preserve the current database before replacing anything.
2. Restore the chosen backup into an empty, isolated PostgreSQL database using the compatible `pg_restore` tool or your provider's restore operation. Recreate the required database role and access permissions.
3. Point the matching Keyzori release at that restored database. Do not point unrelated applications at it.
4. Use a fresh, dedicated Redis database/instance so sessions from another database state cannot survive. Never clear a Redis instance shared with other applications.
5. Start Keyzori. `serve` applies that release's migrations before listening; wait for `/ready` to return 200, then test a customer lookup and a disposable license activation.
6. Reconcile linked subscriptions using `POST /admin/licenses/LICENSE_ID/actions/sync-stripe`, and check the resulting link state before reopening traffic. Applications that received a fatal session error must establish a new session after recovery.

---

## 🚀 Deploying

**Before:** note the exact image tag, and take a tested PostgreSQL backup.

**During:** start the new image, let it migrate, and send traffic only after `/ready` passes. Check `keyzori admin --help` works.

> [!CAUTION]
> A previous image is not a complete rollback if the database schema changed. Do not assume an older binary can use a newly migrated database. Restore the corresponding pre-upgrade backup when the release is not backward compatible.

**To recover:** stop writes, restore the pre-deployment backup, and run the matching image tag.

---

## 🔄 Rotating secrets

| Secret | How |
| :-- | :-- |
| 🔐 Admin password | Replace `KEYZORI_ADMIN_PASS`, restart the server, and update administrative clients together. |
| 🔑 License key | Use the rotate action. The new key is shown once and every session is dropped. |
| 💳 Stripe webhook secret | Change it in Stripe and Keyzori together, so verification is never skipped. |

For admin rotation, coordinate the environment change across every server instance and administrative caller. After restart, the old password stops working.

For license rotation, use `keyzori admin licenses rotate LICENSE_ID` or `POST /admin/licenses/LICENSE_ID/actions/rotate-key`. Store the returned `licenseKey` immediately and update the affected application. Keyzori invalidates existing sessions; it does not distribute replacement keys for you.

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

Read `GET /admin/licenses/LICENSE_ID/usage-ledger?meter=exports` or `keyzori admin licenses meters ledger LICENSE_ID --meter exports`. Compare the original event ID's SHA-256 hash with consume entries. Use `meters adjust` with an explicit delta and reason for a correction; do not rewrite ledger rows. If a client retried with a new event ID, it represented a new charge to the server.

</details>

<details>
<summary><b>💳 Stripe and Keyzori disagree</b></summary>

<br/>

Trigger a manual sync. It reads the current subscription rather than replaying old webhooks.

</details>

---

## ➡️ Related

[Deployment](Deployment) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [API reference](API-Reference)
