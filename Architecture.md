# Architecture

| Part | Job |
| --- | --- |
| Bun + Elysia | HTTP and WebSocket server. |
| PostgreSQL | Licences, usage, audit history and events. |
| Redis | Shared rate limits and stream admission. |
| Migrator | Applies SQL before serving starts. |

The server checks schema history but does not change it. The running API does not need schema-owner privileges.

## Where to look

- [`src/main.ts`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/main.ts): server and operator commands
- [`src/app.ts`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/app.ts): routes and request handling
- [`src/core/`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/core/): permissions, lifecycle and database
- [`src/plugins/`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/plugins/): built-in route modules
