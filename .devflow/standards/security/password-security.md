# Password Security Standard

If passwords are used:

## Required

- Never store plaintext passwords.
- Use a well-maintained password hashing algorithm/library appropriate to the stack.
- Never implement custom cryptography.
- Use secure password reset tokens.
- Expire reset tokens.
- Never log passwords or reset secrets.
- Apply reasonable password policy without creating unsafe UX.
- Consider login abuse/rate limiting.
- Protect credential stuffing/brute-force paths.
- Use secure transport for credentials.

## Testing

Test:
- valid login
- invalid login
- hashed password storage
- reset flow
- expired reset token
- reused reset token
- unauthorized password change
- rate limiting/abuse controls where applicable

## Review

Confirm no plaintext credentials exist in database, logs, fixtures, source, or
configuration.
