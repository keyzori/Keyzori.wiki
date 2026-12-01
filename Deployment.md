# Deployment

> [!IMPORTANT]
> New to v3? Start with a fresh PostgreSQL database. Serving never upgrades an older database. Back up an existing v3 database before updating.

## Docker Compose

1. Copy [`.env.example`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/.env.example) to `.env`.
2. Set `KZ_MASTER_KEY` and the **three separate database passwords**. Use independent 64-character random hex values for the passwords.
3. Build from the checkout if no v3 image is published for your version:

   ```sh
   docker compose -f compose.yml -f compose.build.yml build migrate
   docker compose -f compose.yml -f compose.build.yml up --no-build -d
   ```

For a published v3 image, set `KZ_VERSION` or pin `KZ_IMAGE` by digest, then run `docker compose up --pull always -d` without the build override.

## Bun source run

Use the [pinned Bun runtime](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/CONTRIBUTING.md), PostgreSQL 17+ and Redis.

1. Run `bun install --frozen-lockfile`.
2. Set up [separate database roles](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#run) and configure [the environment](Configuration).
3. Run the migration job, then start the server:

   ```sh
   bun run db:migrate
   bun run start
   ```

For production, give the migrator and server **separate environments**. See the [source deployment guide](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#run).

## Check it

Open `http://127.0.0.1:6284/health` with the default local config. When ready, [issue a licence](Product-Flow).
