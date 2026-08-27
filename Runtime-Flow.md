# ⏱️ Runtime flow

> [!IMPORTANT]
> The license secret is used **once**, to activate. Every later request uses the server-issued session token.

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
