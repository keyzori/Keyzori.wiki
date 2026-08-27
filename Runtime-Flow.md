# ⏱️ Runtime flow

> [!IMPORTANT]
> The license secret is sent **only** to activate. Every later request in that session uses the server-issued session token — but the secret itself is durable and is sent again on each new activation.

---

## 🔁 The sequence

```mermaid
sequenceDiagram
    participant App as 💻 Licensed application
    participant API as 🔑 Keyzori server
    participant DB as 🐘 PostgreSQL
    participant Redis as ⚡ Redis

    App->>API: POST /v1/activate (licenseKey, deviceId)
    API->>DB: Load license, status, allowlists, registrations
    API->>DB: Serialize registration; compare-and-set trial start
    API->>Redis: Admit bound session within maxSessions
    API-->>App: sessionToken, TTL, licenseType, metadata

    loop Before session TTL expires
        App->>API: POST /v1/heartbeat (sessionToken, deviceId)
        API->>Redis: Resolve and refresh bound session
        API->>DB: Re-check current license policy
        API-->>App: TTL, licenseType, metadata
    end

    opt Application reports metered work
        App->>API: POST /v1/usage (sessionToken, meter, units, eventId)
        API->>DB: Atomic idempotent debit and ledger insert
        API-->>App: remaining balance
    end

    App->>API: POST /v1/deactivate (sessionToken, deviceId)
    API->>Redis: Remove bound session
```

---

## 🔂 Re-activation

Activating is not a one-time event. An application activates again whenever it launches, runs on an additional device, or loses its session to a TTL lapse, an operator termination, a revoke, or a key rotation.

| | What happens on a repeat activation |
| :-- | :-- |
| **Session token** | A **new** token is minted every time. The server never hands back an existing session. |
| **`maxSessions`** | Each live session counts. At the cap, activation fails with `CONCURRENT_SESSION_LIMIT` rather than reusing a token. |
| **`maxIps` / `maxDevices`** | Not re-consumed. An already-registered `(ip, deviceId)` pair takes no additional slot. |
| **Trial start** | Compare-and-set on first activation only — re-activating never restarts the clock. |

> [!TIP]
> The SDK guards this for you: `activate()` returns the cached result while the client is already active, without contacting the server. Repeat sessions are something you opt into by constructing another client, not something a normal integration does by accident.

---

## ✅ Validation order

### On activation

Activation validates, in order:

1. 🔑 the secret
2. 🚦 effective status
3. 📋 allowlists
4. ⏳ trial start
5. 🖥️ registration limits
6. 👥 concurrency

…and only then returns a token.

### On heartbeat and usage

Heartbeat and usage first **resolve the token** and its IP/device binding, then **reload the license** — so type changes, expiry, revocation, and allowlist edits apply immediately.

> [!NOTE]
> **Heartbeat never consumes a meter.** A usage report is accepted only for a `metered` license, and performs its idempotency check, balance check, debit, and ledger write atomically.

---

## 📡 Telemetry around the decision

| Property | Behavior |
| :-- | :-- |
| Recording point | Runtime attempts and outcomes are recorded around the licensing decision. |
| Failure isolation | Telemetry persistence failures are isolated from successful license operations. |
| General activity responses | Omit exact IP and device identifiers. |
| Exact identifiers | Available **only** in the protected per-license access view. |

---

## ➡️ Related

[Licensing model](Licensing-Model) · [API reference](API-Reference) · [SDK reference](SDK-Reference) · [Architecture](Architecture)
