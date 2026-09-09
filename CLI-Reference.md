# 💾 CLI reference

The CLI is part of the `keyzori` binary.

> [!IMPORTANT]
> It talks to PostgreSQL and Redis directly, not through the HTTP API. It does not need `KEYZORI_ADMIN_PASS`.

```bash
keyzori admin --help
docker compose exec server keyzori admin --help
```

`KEYZORI_DATABASE_URL` and `KEYZORI_REDIS_URL` are needed to run a command. `--help` opens no connections.

Run source commands from the repository root using `bun run cli -- customers list`, or replace that example's command with another below. For a compiled executable, use `./dist/keyzori admin ...` on Linux/macOS or `.\dist\keyzori.exe admin ...` in PowerShell. The shorter `keyzori admin` form assumes the executable is on `PATH`, as it is inside the container.

The multiline examples below use Bash (`\` continues a line). PowerShell uses a backtick for line continuation, or you can put the entire command on one line. Replace `<customer-id>`, `<license-id>`, and `<device-id>` including their angle brackets; they are placeholders, not literal shell arguments.

Commands print JSON on success and exit nonzero on failure. The CLI accesses the same database and Redis as the server; it is an administrator tool even without an HTTP admin key. It does not apply migrations. Initialize the database using the matching server release before running commands. Deletes take effect immediately without an interactive confirmation prompt.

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

For `licenses create`, `--customer-id` is required and `--type` defaults to `lifetime`. The HTTP API instead requires an explicit `type`. All three limits default to 0 (unlimited).

| Flag | Sets |
| :-- | :-- |
| `--max-ips` | IP slots. `0` is unlimited. |
| `--max-devices` | Device slots. `0` is unlimited. |
| `--max-sessions` | Concurrent sessions. `0` is unlimited. |
| `--metadata` | JSON your app can read. |

Create and update also accept `--customer-id`, `--type`, `--expires-at`, `--trial-duration-minutes`, repeatable `--meter name=balance`, and `--meter-reason`. These must match the selected license type. `--metadata` replaces the whole metadata object. Limits and balances are integers from 0 to 2147483647; trial durations and top-ups must be positive. Operator reasons must be nonblank and at most 500 characters.

Update additionally exposes `--clear-expires-at` and `--unlink-stripe`. `--clear-expires-at` cannot be combined with `--expires-at`; a subscription still requires an expiry, and other types reject expiry fields, so normal type conversion should omit expiry flags instead. The help text lists this flag, but it is not a way to create a perpetual subscription.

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

`restore` clears manual revocation only; it does not extend expiry or clear billing revocation. `renew` applies only to an unlinked subscription with a future expiry. CLI license output uses a string `status` and a separate `statusReason`; HTTP responses group those under `status: { status, reason }`.

---

## 🔐 Access and sessions

Allowlists and registered slots are [different things](Licensing-Model#registrations-and-allowlists-are-different-things).

Use the exact device ID sent by the application as the device allowlist value. IP entries must be individual IPv4/IPv6 addresses, not CIDRs.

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

The CLI has no commands for Stripe linking/synchronization or the activity/statistics endpoints. Use the authenticated [HTTP API](API-Reference) for those operations.

---

> [!TIP]
> `keyzori admin <command> --help` lists every option.

---

## ➡️ Related

[API reference](API-Reference) · [Licensing model](Licensing-Model) · [Operations](Operations)
