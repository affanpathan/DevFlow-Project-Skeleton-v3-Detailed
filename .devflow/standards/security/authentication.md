# Authentication Standard

Define:
- login methods
- session/token model
- expiry
- refresh/revocation
- logout
- password reset
- account recovery
- multi-factor authentication if required
- brute-force/abuse controls

## Security requirements

- Use secure transport.
- Do not expose credentials/tokens in URLs or logs.
- Protect sessions against theft where applicable.
- Validate authentication server-side.
- Return safe authentication errors.
