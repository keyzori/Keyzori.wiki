# Operations

Use /health for process liveness and /ready for dependency readiness. API errors and logs redact credentials; activity stores fixed event names and resource IDs rather than request payloads. Metadata is bounded and redacted.

Activity list/statistics filters cover resource IDs, action, source, and date range. Retention defaults to 30 days. The server prunes at startup and daily; POST /admin/activity/prune or the CLI performs an immediate retention prune. Statistics describe retained records.

Back up PostgreSQL, including keyzori_migrations and enabled/disabled plugin tables. Redis contains ephemeral sessions and rate limits; losing it requires reactivation but does not erase license or usage data. Migration SQL must remain immutable after application; startup verifies names and hashes.

Rotate a license key using the API/CLI; only the response reveals the replacement plaintext. Policy revision changes reject old sessions even if Redis cleanup was unavailable. A failed admission rolls back durable registrations and trial activation; failed Redis compensation is bounded by the session TTL.

Stripe events persist before acknowledgement. Monitor /plugins/stripe/admin/events for retrying events. Claims expire after 30 seconds; retries back off up to one hour. Requeue an eligible event by resource UUID or request subscription synchronization. Disabling the plugin preserves billing restrictions. Unlinking clears only the plugin's block.

Validate live Stripe account credentials, webhook routing, firewall/proxy trust, and production backups separately from local tests.
