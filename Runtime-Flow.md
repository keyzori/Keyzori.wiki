# Runtime flow

1. POST /sessions with { key, deviceId }. The server resolves the connection IP and locks the license.
2. It verifies active status, allowlists, registration limits, and blocks. Redis atomically reserves a session slot. A first-activation trial starts in the same database transaction.
3. The server returns { token, licenseId, type, metadata, expiresIn }. Database failure compensates the Redis reservation; connection loss during compensation leaves only a TTL-bounded reservation and never returns its token.
4. POST /sessions/heartbeat with an empty JSON object, Authorization: Bearer <token>, and X-Device-Id renews the 60-second default TTL.
5. POST /usage with { meter, units, eventId } consumes a metered license's units using the same authentication. Repeating the identical event returns its original receipt. Reusing an event ID with another meter or amount returns EVENT_CONFLICT.
6. POST /sessions/deactivate with an empty object releases the session.

Every runtime operation re-checks the device/IP binding, persisted policy revision, active license state, and Redis session after taking the license lock. Policy edits, rotation, revocation/restoration, renewal, or bulk termination require reactivation. Lost or expired Redis sessions require reactivation.

Admission and metering fail closed on dependency outages. PostgreSQL serializes policy/admission/usage changes; atomic Redis scripts enforce the session limit. Usage and its ledger are one transaction and can never become negative.
