# Plugins

Plugins add optional features to Keyzori. None are enabled by default. The included Stripe plugin connects existing Stripe subscriptions to subscription licenses.

## Enable a plugin

Install its files under `plugins/<name>`, then add its name to `KEYZORI_PLUGINS`:

```text
KEYZORI_PLUGINS=stripe
```

For several plugins, separate names with commas. Names must start with a lowercase letter and use lowercase letters, digits, or hyphens, up to 64 characters. Keyzori loads them alphabetically and rejects missing or duplicate names.

Set the plugin's required environment variables, then run `bun run setup` and start the server to apply migrations automatically. With Compose, follow the build and restart steps in [Deployment](Deployment).

Setup and image builds install plugin dependencies. Server startup does not install packages. Restart after enabling or disabling plugins.

Disabling a plugin removes its routes and workers but **keeps its tables and access restrictions**. Follow the plugin's removal steps if you also want to remove a restriction.

## Stripe setup

Set these values in the server environment or Compose `.env`:

```text
KEYZORI_PLUGINS=stripe
KEYZORI_STRIPE_SECRET_KEY=YOUR_STRIPE_API_KEY
KEYZORI_STRIPE_WEBHOOK_SECRET=YOUR_WEBHOOK_SIGNING_SECRET
```

Replace both placeholders with real credentials. After installing dependencies and applying migrations, start the server and configure Stripe to send subscription and invoice events to:

```text
https://licenses.example.com/plugins/stripe/webhook
```

Use your actual HTTPS address. The webhook checks Stripe's signature against the unchanged request body.

Create a subscription license with a future expiry, then link an existing Stripe subscription:

```powershell
$licenseId = "00000000-0000-4000-8000-000000000002"
bun run cli -- stripe link $licenseId sub_EXAMPLE
bun run cli -- stripe links
```

Replace both IDs. The CLI also needs `KEYZORI_PLUGINS=stripe` and the usual admin settings.

Keyzori reads the current subscription state from Stripe and updates the license expiry. Billing access is allowed when the license is still a subscription, Stripe reports `active` or `trialing` with a future period end, and the linked Stripe customer still matches. Other states block billing access.

Webhook deliveries are saved before acknowledgment. Repeated deliveries do not create duplicate events. A background worker checks Stripe's current state, so events arriving out of order do not apply an older snapshot. Temporary processing failures are retried.

Stripe does not create checkout pages, customer portals, customers, or subscriptions for you.

## Stripe commands and routes

These routes are relative to `/plugins/stripe/admin` and require `X-Admin-Key`.

| CLI command after `bun run cli -- stripe` | HTTP route | Purpose |
| --- | --- | --- |
| `links` | `GET /links` | List linked subscriptions. |
| `link <licenseId> <subscriptionId>` | `POST /links` | Link using a body with `licenseId` and `subscriptionId`. |
| `unlink <licenseId>` | `DELETE /links/:licenseId` | Remove the link and its Stripe block. |
| `sync <licenseId>` | `POST /links/:licenseId/sync` | Refresh from Stripe; send `{}`. |
| `events` | `GET /events` | Inspect event processing. |
| `retry <eventId>` | `POST /events/:eventId/retry` | Requeue an eligible event; send `{}`. |

Event retry uses Keyzori's event UUID from the listing, not Stripe's `evt_...` ID. Link and event lists support `limit` and `offset`; events also support `state` (`pending`, `processing`, or `completed`). Failed processing returns an event to `pending` with a later retry time.

Manual and Stripe blocks are separate. Payment recovery or unlinking does not clear a manual block. If you want to remove a Stripe block before disabling the plugin, unlink the license while the plugin is still enabled.

See [Operations](Operations) for retries and monitoring.

## Build a plugin

Create `plugins/example/index.ts`:

```typescript
import { Elysia } from "elysia";
import type { PluginContext } from "../../src/plugins/contract.ts";

export default class ExamplePlugin {
	readonly name = "example";

	create(context: PluginContext) {
		const admin = new Elysia({
			prefix: "/admin",
			detail: context.adminGuard.config.detail,
		})
			.use(context.adminGuard)
			.get("/status", () => ({ enabled: true }));

		return new Elysia({
			name: "keyzori-plugin-example",
			prefix: "/plugins/example",
		}).use(admin);
	}
}
```

Enable `example` to expose `GET /plugins/example/admin/status`. It requires the same admin key as the core API.

The file must default-export a class whose `name` matches its directory. Its `create(context)` method must return an Elysia instance immediately, not a promise. Register routes during that call; deferred modules are rejected.

Set the parent prefix to `/plugins/<name>` in the Elysia constructor. Keep child routes relative. Admin routes use a child `/admin` prefix and `context.adminGuard`. Copying the guard's `detail` documents authentication in `/docs`.

The loader rejects duplicate routes, invalid prefixes, and plugin admin routes without the shared guard.

## Plugin data and background work

The context provides database and Redis access, core services, environment values, logging, and the admin guard. Keep plugin-specific settings, dependencies, tables, and workers inside the plugin directory.

For database tables, add a plugin-local `drizzle.config.ts` that exports only that plugin's tables. `bun run db:generate` generates core and discovered plugin migrations. `bun run db:migrate` applies core and **enabled** plugin migrations with separate history tables. Server startup also applies these migrations automatically, including newly enabled plugins.

Start background work in `onStart`. Stop it in `onStop`, returning a promise when cleanup is asynchronous. The application waits for these hooks; startup work finishes before the server listens.

An optional `cli.ts` can default-export a command class that receives the shared `AdminClient` and output function, then registers commands through `register(program)`. The core CLI loads it from the enabled plugin directory.

Plugins do not have hot reload or automatic dependency ordering. See [Architecture](Architecture) for the surrounding code.
