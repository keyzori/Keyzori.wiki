# Admin CLI

Run bun run cli -- --help. Configure KEYZORI_URL and KEYZORI_ADMIN_KEY. The CLI calls the HTTP API and never accesses PostgreSQL/Redis directly. JSON arguments accept inline objects or @file.json. Creation/rotation output includes a one-time plaintext license key; store it securely.

| Command family | Subcommands |
| --- | --- |
| customers | list, get, create, update, delete |
| licenses | list, get, create, update, type, renew, rotate, revoke, restore |
| access | get, policy, allowlists; devices/ips list, block, unblock, remove |
| sessions | list, terminate (one session or all for a license) |
| meters | list, get, create, update |
| usage | List a license's ledger, optionally filtered by meterId |
| activity | list, statistics, prune |
| stripe (enabled plugin) | links, link, unlink, sync, events, retry |

List commands accept --limit and --offset. Activity supports --licenseId, --customerId, --action, --source, --from, and --to. License listing supports --customerId and --type.

Plugin command classes are discovered from plugins/<name>/cli.ts for names in KEYZORI_PLUGINS. Failed API calls exit nonzero with the API error code. The client rejects redirects to avoid forwarding admin credentials to another origin.
