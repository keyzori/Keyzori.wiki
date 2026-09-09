# 🏗️ Architecture

One image. One compiled binary. Three ways to run it.

| Command | Does |
| :-- | :-- |
| `keyzori serve` | Runs the API, applies migrations, prunes activity, syncs Stripe if configured. |
| `keyzori admin ...` | Operator commands against PostgreSQL and Redis, without calling the HTTP API. It does not apply migrations. |
| `keyzori healthcheck` | Hits the server's readiness endpoint. |

---

## 🗺️ System map

```mermaid
flowchart LR
    Product["💻 Your app"] -->|activate, heartbeat,<br/>usage, deactivate| HTTP["🌐 Keyzori"]
    Operator["👤 You"] --> AdminAPI["🔐 Admin API"]
    Operator --> CLI["💾 keyzori admin"]
    AdminAPI --> Services["⚙️ Services"]
    CLI --> Services
    HTTP --> Services
    Services --> Postgres[("🐘 PostgreSQL")]
    Services --> Redis[("⚡ Redis")]
    Stripe["💳 Stripe"] --> Services
    Services --> Activity["📊 Activity"]
    Activity --> Postgres

    style Product fill:#d1ecf1,stroke:#0c5460,color:#000
    style Operator fill:#fff3cd,stroke:#856404,color:#000
    style Services fill:#e2e3e5,stroke:#383d41,color:#000
```

---

## 🧱 Layers

> [!IMPORTANT]
> Dependencies must follow the layer boundaries. Domain code defines the licensing rules and storage contracts without importing Drizzle, Redis, Elysia, or Commander. Application services use those contracts; the composition layer supplies real implementations.

| Layer | Does | Cannot import |
| :-- | :-- | :-- |
| **Domain** | Entities and repository contracts. | Web or database frameworks |
| **Application** | Type rules, status, registration, metering, admin operations. | Concrete infrastructure |
| **Infrastructure** | Drizzle for PostgreSQL, Redis for sessions and limits. | — |
| **Controllers** | Elysia plugins that validate the public and admin contracts. | — |

---

## 💾 Storage

PostgreSQL stores customers, hashed license keys, policies, allowlists, registrations, meter balances and their ledger, activity, and Stripe link/webhook state. Redis stores sessions and rate-limit counters. Losing Redis does not erase licenses or meter balances, but it invalidates sessions.

Activity uses detailed records, lifetime counters, and minute buckets. Heartbeats update totals and buckets without adding one detailed record per heartbeat. Detailed records and buckets are pruned at startup and daily according to the retention setting.

> [!CAUTION]
> Public admin activity responses remove IP and device fields, but the underlying PostgreSQL activity records can retain those identifiers for the protected per-license access view. Treat database access and backups as sensitive. Secret redaction is a safeguard, not permission to put credentials into metadata or operator reasons.

| Operation | How | Guarantee |
| :-- | :-- | :-- |
| Spending a meter | Transaction plus a unique `(licenseId, eventId)` | Retries cannot double-charge |
| Taking a slot | Per-license advisory lock | Two activations cannot overrun a limit |
| Opening a session | Redis script | Count and binding stay consistent |

---

## 🧩 Stripe

<details>
<summary><b>Only mounted when both Stripe secrets are set</b></summary>

<br/>

Verified webhooks are queued, deduplicated by event ID, and processed in the background. Processing re-reads the subscription from Stripe before changing access, so duplicate and out-of-order delivery are both safe.

</details>

---

## 📦 The image

A multi-stage build installs locked dependencies, then copies `keyzori`, the migrations, and `LICENSE` into a non-root distroless base pinned by digest. The Bun builder is pinned by version tag. Compose runs the server read-only with all capabilities dropped.

> [!NOTE]
> The runtime image has no separate Bun executable or `node_modules`. The compiled executable includes the runtime it needs.

---

## ➡️ Related

[Deployment](Deployment) · [Runtime flow](Runtime-Flow) · [Operations](Operations)
