# 💾 CLI reference

The operator CLI is part of the unified `keyzori` executable.

> [!IMPORTANT]
> The CLI connects **directly to PostgreSQL and Redis**. It does not call the HTTP admin API, and it does not need `KEYZORI_ADMIN_API_KEY`.

```bash
keyzori admin --help
docker compose --file dev.docker-compose.yml exec server keyzori admin --help
```

`KEYZORI_DATABASE_URL` and `KEYZORI_REDIS_URL` are required when a command runs. Help output does not open either connection.

**Jump to:** [Customers](#-customers) · [Licenses](#-licenses) · [Access & sessions](#-access-and-sessions) · [Meters](#-named-meters)

---

## 👤 Customers

```bash
keyzori admin customers create \
  --email owner@example.com \
  --name "Example Owner" \
  --metadata '{"plan":"pro"}'

keyzori admin customers list
keyzori admin customers get <customer-id>
keyzori admin customers update <customer-id> --name "New name"
keyzori admin customers delete <customer-id>
```

> [!CAUTION]
> Deleting a customer **also deletes their licenses** and terminates their sessions.

---

## 🎫 Licenses

### Create one of the four canonical types

<details open>
<summary><b>♾️ Lifetime</b></summary>

```bash
keyzori admin licenses create --customer-id <customer-id> --type lifetime
```

</details>

<details>
<summary><b>📅 Subscription</b> — requires a future <code>--expires-at</code></summary>

```bash
keyzori admin licenses create \
  --customer-id <customer-id> \
  --type subscription \
  --expires-at 2027-01-01T00:00:00Z
```

</details>

<details>
<summary><b>📊 Metered</b> — requires at least one meter</summary>

```bash
keyzori admin licenses create \
  --customer-id <customer-id> \
  --type metered \
  --meter builds=1000 \
  --meter seats=25 \
  --meter-reason "Initial allocation"
```

</details>

<details>
<summary><b>⏳ Trial</b> — requires a positive duration</summary>

```bash
keyzori admin licenses create \
  --customer-id <customer-id> \
  --type trial \
  --trial-duration-minutes 10080
```

</details>

### Common options

| Flag | Meaning |
| :-- | :-- |
| `--max-ips` | Registered IP slots. `0` = unlimited. |
| `--max-devices` | Registered device slots. `0` = unlimited. |
| `--max-sessions` | Concurrent sessions. `0` = unlimited. |
| `--metadata` | A JSON object returned to the licensed application. |

> [!WARNING]
> The full `licenseKey` is printed **only** by `licenses create` and `licenses rotate`. Store it immediately — `list` and `get` output contains only `keyPrefix`, and the plaintext is never recoverable.

### Manage

```bash
keyzori admin licenses list
keyzori admin licenses get <license-id>
keyzori admin licenses update <license-id> --type lifetime
keyzori admin licenses renew <license-id> --expires-at 2028-01-01T00:00:00Z
keyzori admin licenses revoke <license-id> --reason "Chargeback"
keyzori admin licenses restore <license-id>
keyzori admin licenses rotate <license-id>
keyzori admin licenses delete <license-id>
```

> [!NOTE]
> Changing a Stripe-linked subscription away from `subscription` requires `--unlink-stripe`. The local link is removed; the Stripe subscription is **never** modified.

---

## 🔐 Access and sessions

Explicit allowlists and registered IP/device slots are **separate** — see [Licensing model](Licensing-Model#registrations-vs-allowlists).

```bash
keyzori admin licenses access show <license-id>

# Allowlists — which IPs/devices are acceptable at all
keyzori admin licenses access allow-ip <license-id> 203.0.113.10
keyzori admin licenses access remove-allowed-ip <license-id> 203.0.113.10
keyzori admin licenses access allow-device <license-id> <device-id>
keyzori admin licenses access remove-allowed-device <license-id> <device-id>

# Registrations — which slots are currently consumed
keyzori admin licenses access remove-registered-ip <license-id> 203.0.113.10
keyzori admin licenses access remove-registered-device <license-id> <device-id>
keyzori admin licenses access reset-registered-devices <license-id>

# Sessions
keyzori admin licenses access terminate-sessions <license-id>
```

> [!CAUTION]
> Adding the **first** allowlist entry makes that dimension restrictive — everything not listed is then rejected. Resetting registrations also terminates every active session for the license.

---

## 📊 Named meters

> [!IMPORTANT]
> Meter names are **immutable**. Creating, archiving, topping up, or adjusting a meter requires an operator reason and always creates a ledger entry.

```bash
keyzori admin licenses meters list <license-id> --include-archived
keyzori admin licenses meters create <license-id> --name exports --balance 500 --reason "Initial allocation"
keyzori admin licenses meters top-up <license-id> --name exports --units 100 --reason "Monthly grant"
keyzori admin licenses meters adjust <license-id> --name exports --delta -10 --reason "Correction"
keyzori admin licenses meters archive <license-id> --name exports --reason "Retired feature"
keyzori admin licenses meters ledger <license-id> --meter exports
```

| Command | Effect on balance |
| :-- | :-- |
| `create` | Sets the opening balance |
| `top-up` | Adds units |
| `adjust` | Applies a signed, non-zero delta |
| `archive` | Retires the meter; rejects future consumption |
| `ledger` | Read-only audit trail |

---

> [!TIP]
> Use `keyzori admin <command> --help` for the complete option list on any command.

---

## ➡️ Related

[API reference](API-Reference) · [Licensing model](Licensing-Model) · [Operations](Operations)
