# 🏗️ Architecture

One image. One compiled binary. Three ways to run it.

| Command | Does |
| :-- | :-- |
| `keyzori serve` | Runs the API, applies migrations, prunes activity, syncs Stripe if configured. |
| `keyzori admin ...` | Operator commands, straight against PostgreSQL — not through the HTTP API. |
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
> Layers do not cross. A domain file importing Drizzle, Redis, Elysia, or Commander is a bug.

| Layer | Does | Cannot import |
| :-- | :-- | :-- |
| **Domain** | Entities and repository contracts. | Web or database frameworks |
| **Application** | Type rules, status, registration, metering, admin operations. | Concrete infrastructure |
| **Infrastructure** | Drizzle for PostgreSQL, Redis for sessions and limits. | — |
| **Controllers** | Elysia plugins that validate the public and admin contracts. | — |

---

## 💾 Storage

PostgreSQL holds detailed activity for the retention window, lifetime counters, and minute buckets for heartbeat traffic.

> [!CAUTION]
> Activity payloads never carry the full key, a raw IP, or a raw device ID. Exact values appear only in the per-license access view.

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

A multi-stage build installs locked dependencies, then copies `keyzori`, the migrations, and the legal notices into a pinned non-root distroless image. Compose runs it read-only with all capabilities dropped.

> [!NOTE]
> The runtime image contains no Bun and no `node_modules`.

---

## ➡️ Related

[Deployment](Deployment) · [Runtime flow](Runtime-Flow) · [Operations](Operations)
