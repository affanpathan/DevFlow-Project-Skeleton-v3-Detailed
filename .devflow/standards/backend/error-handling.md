# Error Handling Standard

## Required

- Consistent error response format.
- Appropriate HTTP status codes where HTTP is used.
- No stack traces in production responses.
- No secret/internal implementation details in client errors.
- Useful server-side logs.
- Correlation/request IDs where appropriate.
- Clear distinction between validation, authentication, authorization,
  not-found, conflict, dependency, and internal errors.

Test expected failure paths.
