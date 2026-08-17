# Authorization Standard

Authorization must be enforced server-side.

Define:
- roles
- permissions
- resource ownership
- administrative privileges
- tenant boundaries if multi-tenant
- privileged operations
- audit requirements

## Testing

Test both:
- permitted access
- denied access

Also test horizontal and vertical privilege escalation cases where applicable.
