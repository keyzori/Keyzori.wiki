# 💾 CLI reference

The CLI is part of the `keyzori` binary.

> [!IMPORTANT]
> It talks to PostgreSQL and Redis directly, not through the HTTP API. It does not need `KEYZORI_ADMIN_API_KEY`.

```bash
keyzori admin --help
docker compose --file dev.docker-compose.yml exec server keyzori admin --help
```

`KEYZORI_DATABASE_URL` and `KEYZORI_REDIS_URL` are needed to run a command. `--help` opens no connections.

**Jump to:** [Customers](#-customers) · [Licenses](#-licenses) · [Access](#-access-and-sessions) · [Meters](#-meters)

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
> Deleting a customer deletes their licenses and drops their sessions.

---

## 🎫 Licenses

### Create

<details open>
<summary><b>♾️ Lifetime</b></summary>

```bash
keyzori admin licenses create --customer-id <customer-id> --type lifetime
```

</details>

<details>
<summary><b>📅 Subscription</b> — needs a future <code>--expires-at</code></summary>

```bash
keyzori admin licenses create \
  --customer-id <customer-id> \
  --type subscription \
  --expires-at 2027-01-01T00:00:00Z
```

</details>

<details>
<summary><b>📊 Metered</b> — needs at least one meter</summary>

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
<summary><b>⏳ Trial</b> — needs a duration</summary>

```bash
keyzori admin licenses create \
  --customer-id <customer-id> \
  --type trial \
  --trial-duration-minutes 10080
```

</details>

### Options

| Flag | Sets |
| :-- | :-- |
| `--max-ips` | IP slots. `0` is unlimited. |
| `--max-devices` | Device slots. `0` is unlimited. |
| `--max-sessions` | Concurrent sessions. `0` is unlimited. |
| `--metadata` | JSON your app can read. |

> [!WARNING]
> Only `create` and `rotate` print the full key. Save it right away — `list` and `get` show only `keyPrefix`, and the secret cannot be recovered.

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
> Moving a Stripe-linked license off `subscription` needs `--unlink-stripe`. Only the local link goes; Stripe is untouched.

---

## 🔐 Access and sessions

Allowlists and registered slots are [different things](Licensing-Model#registrations-and-allowlists-are-different-things).

```bash
keyzori admin licenses access show <license-id>

# Allowlists — what is acceptable at all
keyzori admin licenses access allow-ip <license-id> 203.0.113.10
keyzori admin licenses access remove-allowed-ip <license-id> 203.0.113.10
keyzori admin licenses access allow-device <license-id> <device-id>
keyzori admin licenses access remove-allowed-device <license-id> <device-id>

# Registrations — which slots are in use
keyzori admin licenses access remove-registered-ip <license-id> 203.0.113.10
keyzori admin licenses access remove-registered-device <license-id> <device-id>
keyzori admin licenses access reset-registered-devices <license-id>

# Sessions
keyzori admin licenses access terminate-sessions <license-id>
```

> [!CAUTION]
> The first allowlist entry locks out everything else. Resetting registrations also drops every session.

---

## 📊 Meters

> [!IMPORTANT]
> Meter names cannot change. Creating, archiving, topping up, and adjusting all need a reason and write a ledger entry.

```bash
keyzori admin licenses meters list <license-id> --include-archived
keyzori admin licenses meters create <license-id> --name exports --balance 500 --reason "Initial allocation"
keyzori admin licenses meters top-up <license-id> --name exports --units 100 --reason "Monthly grant"
keyzori admin licenses meters adjust <license-id> --name exports --delta -10 --reason "Correction"
keyzori admin licenses meters archive <license-id> --name exports --reason "Retired feature"
keyzori admin licenses meters ledger <license-id> --meter exports
```

| Command | Does |
| :-- | :-- |
| `create` | Sets the opening balance |
| `top-up` | Adds units |
| `adjust` | Applies a signed change |
| `archive` | Retires it; further spending is rejected |
| `ledger` | Read-only history |

---

> [!TIP]
> `keyzori admin <command> --help` lists every option.

---

## ➡️ Related

[API reference](API-Reference) · [Licensing model](Licensing-Model) · [Operations](Operations)
