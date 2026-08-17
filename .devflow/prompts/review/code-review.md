# AI Code Review Prompt

Review the change against:

1. GitHub task
2. approved requirement
3. acceptance criteria
4. architecture
5. database/API contracts
6. UI/UX requirements
7. security standards
8. coding standards
9. tests
10. performance/reliability
11. scope

Classify findings:
- BLOCKER
- HIGH
- MEDIUM
- LOW
- NOTE

Look for:
- incorrect behavior
- security vulnerabilities
- missing authorization
- missing validation
- data corruption
- race conditions
- error handling defects
- missing tests
- regressions
- unnecessary complexity
- unrelated changes

Do not approve solely because tests pass.
