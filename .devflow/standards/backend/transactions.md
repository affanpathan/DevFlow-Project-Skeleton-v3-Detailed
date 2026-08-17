# Transaction Standard

Use transactions when multiple related writes must succeed or fail together.

Consider:
- isolation
- locking
- deadlocks
- retry behavior
- idempotency
- partial failure
- external side effects

Do not assume a database transaction automatically protects external API calls.
