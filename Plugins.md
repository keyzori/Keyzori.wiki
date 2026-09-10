# Plugins

Place an installed plugin under `plugins/<name>/index.ts` and enable its name in comma-separated `KEYZORI_PLUGINS`. Names default to none and load alphabetically. Setup and Docker image assembly install dependencies; startup never installs packages. Bun runs plugin TypeScript directly. No hot reload or dependency graph is supported.

```typescript
import { Elysia } from "elysia";
import type { PluginContext } from "../../src/plugins/contract.ts";

export default class ExamplePlugin {
	readonly name = "example";
	create(context: PluginContext) {
		const admin = new Elysia({ prefix: "/admin", detail: context.adminGuard.config.detail })
			.use(context.adminGuard)
			.get("/status", () => ({ enabled: true }));
		return new Elysia({ name: "keyzori-plugin-example", prefix: "/plugins/example" })
			.get("/public", () => ({ enabled: true }))
			.use(admin);
	}
}
```

The default export must be a class with a matching name and synchronous create method returning an Elysia instance. Register all routes synchronously in create; deferred Elysia modules are rejected. The constructor prefix must be `/plugins/<name>`; child routes stay relative. The loader mounts the returned instance directly using `.use`. Duplicate registrations, missing enabled plugins, invalid configuration/contracts/prefixes, and unguarded plugin admin routes fail startup. Copy the guard's detail into the administrative Elysia constructor to document authentication in OpenAPI.

Context exposes database, Redis, core services, environment, logger, and the shared admin guard. Plugins own their configuration, package.json/bun.lock, tables, migration directories, workers, and optional CLI command classes. Use lifecycle hooks for workers and return a cleanup promise from onStop. Hooks are awaited by the application; onStart runs after migrations and before the socket listens.

Add a plugin-local drizzle.config.ts exporting only plugin tables. `bun run db:generate` generates core and discovered plugin migrations. The one-shot `bun run db:migrate` command applies core then enabled-plugin migrations under one PostgreSQL lock, using separate journals. Run it when enabling a plugin; server startup refuses pending plugin migrations. Disabling a plugin retains its tables and restrictions.

Optional `cli.ts` default-exports a command class accepting the shared AdminClient and output function, with register(program). No plugin-specific imports or registration belong in the core CLI.

Stripe uses this exact contract. Its signed webhook is `/plugins/stripe/webhook`; administrative routes are `/plugins/stripe/admin/...`. See the repository's plugins/stripe/README.md for setup, linking, reconciliation, retries, and source-specific billing blocks.
