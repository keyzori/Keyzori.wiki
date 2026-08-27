# 🏗️ Architecture

> *One image. One compiled executable. Three entrypoints.*

| Entrypoint | What it does |
| :-- | :-- |
| `keyzori serve` | Starts the API, migration startup, activity retention, and optional Stripe synchronization. |
| `keyzori admin ...` | Runs operator commands **directly against PostgreSQL** — not through the HTTP API. |
| `keyzori healthcheck` | Checks the running server's readiness endpoint. |

---

## 🗺️ System map

```mermaid
flowchart LR
    Product["💻 Licensed product"] -->|activate, heartbeat,<br/>usage, deactivate| HTTP["🌐 Keyzori HTTP process"]
    Operator["👤 Operator"] --> AdminAPI["🔐 Admin API"]
    Operator --> CLI["💾 keyzori admin"]
    AdminAPI --> Services["⚙️ Services"]
    CLI --> Services
    HTTP --> Services
    Services --> Postgres[("🐘 PostgreSQL")]
    Services --> Redis[("⚡ Redis")]
    Stripe["💳 Stripe webhooks<br/>and reconciliation"] --> Services
    Services --> Activity["📊 Durable activity"]
    Activity --> Postgres

    style Product fill:#d1ecf1,stroke:#0c5460,color:#000
    style Operator fill:#fff3cd,stroke:#856404,color:#000
    style Services fill:#e2e3e5,stroke:#383d41,color:#000
```

---

## 🧱 Layer boundaries

> [!IMPORTANT]
> These layers do not cross. A domain file importing Drizzle, Redis, Elysia, or Commander is a bug.

| Layer | Responsibility | May **not** import |
| :-- | :-- | :-- |
| **Domain** | Entities and repository contracts for customers, licenses, meters, registrations, activity, and Stripe synchronization. | Web or database frameworks |
| **Application** | Enforces type behavior, status, registration, metering, and operator management. | Concrete infrastructure |
| **Infrastructure** | Drizzle repositories for durable PostgreSQL storage and transactional operations; Redis for bound sessions, concurrency, and rate limits. | — |
| **Controllers** | Elysia plugins validating the public runtime and authenticated admin contracts. | — |

---

## 💾 Data and realtime statistics

PostgreSQL stores detailed activity for the configured retention period, lifetime counters, and minute buckets for high-volume heartbeat traffic.

> [!CAUTION]
> General activity API payloads never contain the full license secret, raw IP, or raw device ID. Exact access identifiers are exposed **only** in the authenticated per-license access view.

### Concurrency primitives

| Operation | Mechanism | Guarantees |
| :-- | :-- | :-- |
| Meter consumption | DB transaction + unique `(licenseId, eventId)` | Retries cannot double-charge |
| Registration | Per-license advisory transaction lock | Concurrent activations cannot overrun limits |
| Session admission / refresh | Redis scripts | Concurrency and token binding stay atomic |

---

## 🧩 Optional components

<details>
<summary><b>Stripe integration</b> — enabled only when both Stripe secrets are configured</summary>

<br/>

Verified webhook events are durably queued, deduplicated by Stripe event ID, and processed asynchronously. Processing **retrieves current subscription state** before updating access, which is what makes duplicate and out-of-order delivery safe.

</details>

---

## 📦 Container boundary

The multi-stage Docker build installs locked dependencies with a BuildKit cache and copies `keyzori`, migrations, and legal notices into a pinned **non-root distroless** runtime. Compose runs it read-only and drops Linux capabilities.

> [!NOTE]
> The runtime image includes **neither Bun nor `node_modules`** — just the compiled executable and its migrations.

---

## ➡️ Related

[Deployment](Deployment) · [Runtime flow](Runtime-Flow) · [Operations](Operations)
