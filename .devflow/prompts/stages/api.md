# API Design Prompt

## Objective

Define stable, secure, testable APIs.

## For each endpoint define

- method
- path
- purpose
- actor/permission
- request parameters
- request body
- validation rules
- response
- status codes
- error format
- pagination/filtering
- idempotency where applicable
- authorization
- rate limiting where applicable
- audit requirements
- related requirements
- test cases

## Security

Validate on the server.
Do not trust frontend validation.
Prevent unauthorized resource access.
Do not expose internal errors or secrets.
