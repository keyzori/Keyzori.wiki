# HTTP API

Generate the OpenAPI document for the exact version being deployed. The service does not host `/docs` or `/openapi.json`.

| Task | Route |
| --- | --- |
| Check eligibility | `POST /validate` |
| Issue and enable licences | `POST /licenses`, `POST /licenses/enable` |
| Record usage | `POST /licenses/consume` |
| Manage groups and users | `/groups`, `/users` |
| Manage API credentials | `/api-keys` (master only) |
| Synchronise integrations | `/events`, `/events/stream` |
| Configure signed deliveries | `/webhooks` |

See [release assets](https://github.com/keyzori/Keyzori/releases) for packaged specifications and the [first-licence example](Product-Flow) for a runnable request sequence.

## Responses and API access

Administrative requests use `Authorization: Bearer <API or master credential>`. JSON mutations use `Content-Type: application/json`. API resources use the spelling `/licenses` in routes and JSON fields.

Every JSON response has the typed contract in [Response.ts](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/core/http/Response.ts):

```json
{
  "ok": true,
  "data": { "id": "..." },
  "error": null,
  "meta": { "requestId": "..." }
}
```

Errors set `ok:false`, `data:null`, and `error:{code,message,retryable}`. Invalid input may add safe `details:[{path,message}]`; a repeated secret issuance may add `resourceIds`. HTTP status remains meaningful: 400 input, 401 authentication, 403 permission, 404 absent resource, 409 conflict, 410 expired event cursor, 413 body size, 415 content type, 429 rate limit, and 503 dependency/admission failure. A 401 includes `WWW-Authenticate: Bearer`; rate limits include `Retry-After` when available. Do not retry permanent errors merely because an integration normally retries.

Lists always return an array in `data` with `meta.page:{limit,nextCursor,hasMore}`. Default resource pages contain 50 entries, configurable up to 100. Use the returned cursor with unchanged filters, sorting and direction; pages are not snapshots. Resource cursors are bounded to 1024 characters. Read a single resource at `/licenses/:id`, `/groups/:id`, `/users/:id`, `/api-keys/:id`, `/webhooks/:id` or `/webhooks/deliveries/:id`; those collection routes reject `?id=`. Licence lists are summaries; single-licence reads return the full authorised view. Audit ID filters still return arrays. Exact top-level scalar metadata filters use `metadata.<name>` or `metadataNumber.<name>` on metadata-enabled resources.

`/metrics` is a master-only Prometheus response. WebSocket frames use the protocol below, rather than the HTTP envelope. `/live` reports process liveness without probing dependencies. `/health` returns 200 when ready or 503 with a successful diagnostic envelope when dependencies are unhealthy; admission failure can instead return the normal error envelope. It includes `checkedAt` and `ageMs` for its shared probe, cached for up to roughly one second.

`GET /health/diagnostics` is master-only and supplies redacted dependency causes. Use `/metrics` for publication lag, webhook backlog and stream pressure; check the observation timestamp before interpreting a zero backlog. Both operator endpoints require normal admission. A failed scrape during dependency loss does not mean the queue is empty.

Run `bun run openapi` to generate `dist/server/openapi.json` from the mounted routes. It describes JSON request bodies, response envelopes, required and conditional scopes, and the signed outbound webhook. It is an offline artifact.

## Permissions

Only the environment master can manage `/api-keys`, `/settings`, `/metrics` and `/health/diagnostics`. The master never appears in API listings or responses. API keys have fixed name/description fields and no custom metadata. Creation returns `data.credential` once and starts disabled, with `scopes:[]`, `allGroups:false`, and no group grants. The master updates permissions later with `PATCH /api-keys`, then explicitly enables the key.

```json
{
  "ids": ["<api-key-id>"],
  "changes": {
    "scopes": ["licenses:read", "usage:consume"],
    "allGroups": false,
    "groupIds": ["<group-id>"]
  }
}
```

Permissions are explicit actions such as `licenses:read`, `licenses:create`, `usage:consume`, `usage:adjust`, `devices:register`, `ips:register`, `events:read`, `events:subscribe`, `audits:read` and `webhooks:create`. The complete list is in [scopes.ts](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/core/auth/scopes.ts). Resource wildcards such as `licenses:*` expand into currently known actions when saved; future actions are not inherited automatically.

Selected-group grants exclude ungrouped keys. `allGroups:true` includes all groups and ungrouped keys but does not grant actions. There is no individual-licence scoping. Group creation and user mutations require all-group authority because they create or affect shared resources. Deleting a group additionally requires `licenses:disable`; deleting a user additionally requires `licenses:delete`. Group-scoped user reads are limited to users linked to visible keys.

Group/user writes disclose full administrative records only with the corresponding read grant; write-only responses identify the affected records. Licence issuance always discloses the new credential once, but a create grant alone does not disclose the administrative detail of the licence or its parents. Existing grants to a deleted group may be retained or removed when editing a key's grants; new grants require a live group.

Event access also needs the corresponding resource-read permission: for example, `usage:read` for usage events, and `licenses:read` for licence/validation events. Global events and audit records are excluded from selected-group principals. API-key, settings and webhook lifecycle events are master-only; reading one's own webhook does not grant another owner's activity. Combined transfer history requires access to both historical groups, or all-group authority when ungrouped data is involved. Webhook ownership and current action/group authority are checked at administration, enqueue, claim and immediately before send. Transactions recheck current grants; an already-authorised transaction or network send cannot be recalled after revocation.

`licenses:read` explicitly authorises the composite administrative licence detail, including counter state and registered hardware/IP identifiers; it does not require separate `usage:read`, `devices:read` or `ips:read` grants. Historical usage lookup and usage events use `usage:read`. Registration permissions authorise their specific writes. Editing counter definitions through `PATCH /licenses` additionally requires `usage:adjust` as well as `licenses:update` and the applicable group authority.
