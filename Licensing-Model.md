# Licensing model

Customers have unique normalized email, name, and bounded redacted metadata. Each license belongs to a customer. Keys contain 256 bits of randomness; only SHA-256 hashes are stored. Plaintext keys appear only in creation and rotation responses.

| Type | Behavior |
| --- | --- |
| lifetime | No type expiry |
| subscription | Requires a future expiresAt; manual renewal must extend it |
| metered | Named integer meters with nonnegative balances and a durable usage ledger |
| trial | Positive durationSeconds; starts atomically on first successful activation |

Type changes replace the relevant configuration, with no saved drafts. Previous meter receipts remain historical; re-entering metered mode clears the previous budgets and usage counters. Meter budgets must be explicitly configured again.

All licenses support device, IP, concurrent-session limits, optional device/IP allowlists, metadata, key rotation, and independent restriction sources. Defaults allow one registered device, one registered IP, and one active session. Limits range from 1 to 10000.

Enabled empty allowlists deny admission. Device allowlists contain identifiers on input and hashes in storage/output; IP allowlists contain canonical CIDR networks. Registrations are created on successful admission. Blocking or removing registrations changes the policy revision and invalidates existing sessions.

Manual revocation uses source manual. Plugins maintain their own source-specific blocks. Restoring a manual revocation never clears another source. Stripe billing recovery never clears manual blocks, and disabling a plugin never deletes restrictions.

See [Runtime Flow](Runtime-Flow) and [HTTP API](API-Reference).
