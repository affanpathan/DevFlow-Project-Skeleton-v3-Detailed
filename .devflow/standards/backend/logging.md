# Logging Standard

Logs should help diagnose problems without exposing secrets.

Include where appropriate:
- timestamp
- request/correlation ID
- service/module
- event
- severity
- relevant non-sensitive identifiers
- outcome
- duration for important operations

Never log:
- passwords
- access tokens
- reset tokens
- full payment credentials
- sensitive personal data unless explicitly justified
