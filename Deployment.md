# Deployment

Build the checked-out source with Compose or run Bun directly with PostgreSQL and Redis. For a published v3 image, Compose can also pull that exact version. V3 needs its own database. Take a backup before updating an existing v3 installation.

## Run

Use the exact [Bun pin](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/CONTRIBUTING.md), PostgreSQL 17+ and Redis. From the repository root, run `bun install --frozen-lockfile`, copy [`.env.example`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/.env.example) to `.env`, and generate `KZ_MASTER_KEY` with `bun run master-key`.

For Compose, set `KZ_MASTER_KEY`, `KZ_POSTGRES_PASSWORD`, `KZ_SERVER_DATABASE_PASSWORD`, and `KZ_MIGRATION_DATABASE_PASSWORD`. Use independent random 32-byte values encoded as 64 hexadecimal characters for each database password; Compose inserts them into connection URLs.

Once a V3 image is published for the version you want, set `KZ_IMAGE` to its registry digest or `KZ_VERSION` to its published tag:

```sh
docker compose up --pull always -d
```

For a source checkout, including an unreleased beta, build locally:

```sh
docker compose -f compose.yml -f compose.build.yml build migrate
docker compose -f compose.yml -f compose.build.yml up --no-build -d
```

The `migrate` job applies SQL using `keyzori_migrator` before the `server` starts as `keyzori_server`. The runtime role cannot change schema or migration history, or update/delete audit and accepted-usage history. PostgreSQL uses a named persistent volume. Only `127.0.0.1:6284` is published; database and Redis ports stay inside the Compose network. The source container runs as UID 65532 with a read-only root filesystem.

For an externally managed database, provision separate migrator/runtime roles using [the role setup](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/deploy/postgres/01-roles.sh) as the privilege contract. For production source execution, supply the environments separately through your process supervisor or secret store:

```sh
# Migration job: KZ_MIGRATION_DATABASE_URL for this database.
bun --no-env-file src/main.ts migrate

# Server: KZ_DATABASE_URL (restricted role), KZ_REDIS_URL, KZ_MASTER_KEY
# and applicable runtime settings. Do not give it migrator or bootstrap secrets.
bun --no-env-file src/main.ts serve
```

The migration command needs only database configuration. `KZ_MIGRATION_DATABASE_URL` selects its credential; for `migrate` only, `KZ_DATABASE_URL` is a fallback. `prepare-restore` requires the explicit migrator URL and checks authority before writing. Serving verifies history, effective runtime privileges and the publication checkpoint. It refuses incompatible state without migrating, resetting or repairing it. `bun run dev` runs source with automatic restarts.

`keyzori_server` is the canonical runtime privilege role. An external deployment can make it a `NOLOGIN` grantee and let its separately named runtime login inherit those privileges. The login used for serving must not own the schema or be able to assume a role that can rewrite the audit, usage ledger or migration journal. Restore database ownership and grants along with the data.

See [Configuration](Configuration) before exposing the API and [Operations](Operations) for recovery.
