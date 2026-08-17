# API Validation Standard

Every externally callable endpoint should define:
- authentication
- authorization
- request validation
- response contract
- error contract
- status codes
- pagination/filtering where applicable
- idempotency where applicable
- rate limiting where applicable
- audit requirements

Validation must occur on the server.
