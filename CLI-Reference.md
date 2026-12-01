# Server commands

These Bun commands operate the v3 server. The old admin CLI and `X-Admin-Key` flow do not apply. Manage licences through the [HTTP API](API-Reference).

| Command | Purpose |
| --- | --- |
| `bun src/main.ts version` | Print the server version. |
| `bun run master-key` | Generate a new credential locally; set it as `KZ_MASTER_KEY` privately. |
| `bun --no-env-file src/main.ts migrate` | Apply pending SQL using the migration job's environment and exit. |
| `bun --no-env-file src/main.ts serve` | Verify schema history and start using the restricted service environment. |
| `bun src/main.ts healthcheck` | Check the configured listener's readiness; non-zero exit on failure. |
| `bun --no-env-file src/main.ts prepare-restore --confirm-restored-database` | Prepare an offline restored database. Read [Operations](Operations) before using it. |
| `bun run openapi` | Generate `dist/server/openapi.json` without a live database. |
| `bun doctor` | Verify the pinned Bun revision and installed direct and override pins. |
