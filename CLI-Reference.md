# Admin CLI

The CLI manages Keyzori through its HTTP API. It needs a running server, `KEYZORI_ADMIN_KEY`, and optionally `KEYZORI_URL` (default: `http://127.0.0.1:3000`). It does not connect to PostgreSQL or Redis directly.

Run commands from the repository root:

```powershell
bun run cli -- --help
bun run cli -- licenses --help
```

With Docker, use `docker compose exec server bun src/main.ts admin` in place of `bun run cli --`.

## JSON input

Commands with a `<json>` argument accept inline JSON or a file:

```powershell
bun run cli -- customers create '{"email":"owner@example.com","name":"Example Owner"}'
bun run cli -- licenses create '@license.json'
```

The quotes around `'@license.json'` keep PowerShell from interpreting it as a shell expression. See [Create your first license](Product-Flow) for a complete example file.

Output is JSON. Customer and license IDs come from that output. License creation and rotation also show a secret `key` once; save it privately.

## Commands

The entries below follow `bun run cli --`. Replace angle-bracket placeholders with real values; square brackets mark optional arguments.

| Command | Purpose |
| --- | --- |
| `customers list` / `customers get <id>` | Find customers. |
| `customers create <json>` | Create a customer. |
| `customers update <id> <json>` | Update a customer; supply email and name. |
| `customers delete <id>` | Delete a customer if no license still references it. |
| `licenses list` / `licenses get <id>` | Find licenses and read their settings. |
| `licenses create <json>` | Create a license for a customer. |
| `licenses update <id> <json>` | Change customer or metadata. |
| `licenses type <id> <json>` | Replace the type configuration. |
| `licenses renew <id> <expiresAt>` | Extend a subscription to a later future date. |
| `licenses rotate <id>` | Issue a replacement secret key. |
| `licenses revoke <id> [--reason <text>]` | Manually block access. |
| `licenses restore <id>` | Remove the manual block only. |
| `access get <licenseId>` | Read access settings and allowlists. |
| `access policy <licenseId> <json>` | Change limits or enable/disable allowlists. |
| `access allowlists <licenseId> <json>` | Replace both allowlists. |
| `access devices list <licenseId>` | List device registrations. |
| `access devices block <licenseId> <registrationId>` | Block a device; use `unblock` or `remove` for those actions. |
| `access ips list <licenseId>` | List IP registrations. |
| `access ips block <licenseId> <registrationId>` | Block an IP; use `unblock` or `remove` for those actions. |
| `sessions list <licenseId>` | List active sessions. |
| `sessions terminate <licenseId> [sessionId]` | End one session, or all sessions if no session ID is given. |
| `meters list <licenseId>` / `meters get <id>` | Read meters. |
| `meters create <json>` | Create a meter using `licenseId`, `name`, and `limit`. |
| `meters update <id> <json>` | Set a new total limit with `{"limit":1000}`. |
| `usage <licenseId> [--meterId <id>]` | List saved usage receipts. |
| `activity list` / `activity statistics` | View retained activity or counts. |
| `activity prune` | Delete activity older than the configured retention period. |

## Filters and pages

List commands accept `--limit` and `--offset`, defaulting to `50` and `0`. Limits may be `1–100`; offsets may be `0–1000000`.

License lists also accept `--customerId` and `--type`. Activity lists and statistics accept `--licenseId`, `--customerId`, `--action`, `--source`, `--from`, and `--to`.

```powershell
bun run cli -- licenses list --type subscription --limit 20
bun run cli -- activity list --action license.created --limit 20
```

## Plugins and errors

Set `KEYZORI_PLUGINS=stripe` on the CLI machine to load Stripe commands, then run `bun run cli -- stripe --help`. The server must also have the plugin enabled. See [Plugins](Plugins).

Failed API calls print an error and exit with a nonzero status. The CLI rejects redirects to avoid sending the admin key to another address. Set `KEYZORI_URL` to the server's final HTTP or HTTPS origin.
