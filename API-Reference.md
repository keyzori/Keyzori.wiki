# HTTP API

Use the OpenAPI file for the exact server version. Download it from [Releases](https://github.com/keyzori/Keyzori/releases) if available, or generate it from the checkout:

```sh
bun run openapi
```

Output: `dist/server/openapi.json`. The server does not host `/docs` or `/openapi.json`.

## Which route?

| Task | Route |
| --- | --- |
| Check a key | `POST /validate` |
| Issue or enable a key | `POST /licenses`, `POST /licenses/enable` |
| Record usage | `POST /licenses/consume` |
| Manage groups and users | `/groups`, `/users` |
| Manage API keys | `/api-keys` (master only) |
| Read events or configure deliveries | `/events`, `/webhooks` |

## Make a request

- Send `Authorization: Bearer <credential>` for protected routes. Validation uses the **licence key in the body**, not an API credential.
- Use `Content-Type: application/json` for JSON bodies.
- Read `ok`, `data`, `error` and `meta` in the response. An ineligible licence can still return HTTP 200 with `data.valid: false`.
- For lists, pass `meta.page.nextCursor` as `cursor` with the same filters and sort order.

[First request](Product-Flow) ? [Response format](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#responses-and-api-access) ? [Permissions](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#permissions)
