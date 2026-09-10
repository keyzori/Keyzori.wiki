# Product flow

Configure a fresh database, Redis, and an admin key. Start the server, then create a customer and license using the HTTP API or CLI. Configure the license type, registration/session limits, optional allowlists, and metered budgets. Deliver the one-time plaintext key to the application owner.

The application activates once with its license key and stable device identifier. It uses the returned bound session token for heartbeat, usage, and deactivation. Operators inspect registrations, session counts, metering receipts, and redacted activity through administration routes.

For billing, enable the ordinary Stripe plugin and link an existing subscription to a subscription license. Signed events are persisted, deduplicated, and reconciled against current provider state. Billing and manual restrictions remain independent.

See [Runtime flow](Runtime-Flow), [Licensing model](Licensing-Model), and [Plugins](Plugins).
