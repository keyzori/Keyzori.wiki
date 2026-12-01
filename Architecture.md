# Architecture

Bun runs the TypeScript source. Elysia mounts HTTP and WebSocket modules. PostgreSQL holds durable records; Redis coordinates admission and stream leases. The API is intended for integration in a separate application, not as a dashboard.

| Path | Responsibility |
| --- | --- |
| [`src/main.ts`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/main.ts) | Serve and run operator commands. |
| [`src/app.ts`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/app.ts) | Mount routes and request boundaries. |
| [`src/core/`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/core/) | Lifecycle, authority, configuration and persistence. |
| [`src/plugins/`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/plugins/) | Built-in route modules, schemas and services. |
| [`src/core/database/`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/core/database/) | Database schema, SQL migrations and restoration. |
| [`src/examples/`](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/examples/) | Integration examples. |

The migration job owns schema writes. The runtime verifies history and serves with restricted privileges. Mutation, audit and event writes commit together where required. Publication order and webhook delivery order are separate. See [Operations](Operations) for shutdown and restore behaviour.
