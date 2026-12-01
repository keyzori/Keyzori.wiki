# Server commands

Run these from the repository root with the [pinned Bun version](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/CONTRIBUTING.md). Manage licences through the [HTTP API](API-Reference), not the old admin CLI.

| Command | Purpose |
| --- | --- |
| `bun src/main.ts version` | Print the version. |
| `bun run master-key` | Generate a master key. Keep the output private. |
| `bun run db:migrate` | Apply pending SQL and exit. |
| `bun run start` | Serve using the runtime environment. Does not migrate. |
| `bun src/main.ts healthcheck` | Check readiness at the configured listener. |
| `bun run openapi` | Export the API schema without starting the server. |
| `bun doctor` | Verify the Bun and dependency pins. |

For `prepare-restore`, follow the [offline restore steps](Operations#restore).
