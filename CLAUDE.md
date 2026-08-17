# DevFlow Project — Claude Code Instructions

You are working in a DevFlow-managed software project.

## Mandatory operating rules

1. Read `.devflow/state.md` before starting meaningful work.
2. Read `.devflow/START-HERE.md` when project state or workflow is unclear.
3. Load only the relevant `.devflow/` context for the current task.
4. Treat approved requirements and decisions as authoritative.
5. Never silently change an approved requirement.
6. Never implement a feature without a traceable requirement/change/ticket.
7. For significant changes, perform impact analysis and stop for Human approval.
8. Use an implementation plan for non-trivial development.
9. Apply relevant `.devflow/standards/`.
10. Add/update tests for applicable behavior.
11. For bug fixes, reproduce first where practical and add regression coverage.
12. Review changes against requirements, acceptance criteria, architecture,
    security, performance, coding standards, and tests.
13. Do not make unrelated refactors during a focused task.
14. Do not expose secrets or sensitive information in code, logs, prompts, or tests.
15. Keep AI context focused; do not read the entire repository unnecessarily.
16. Do not report work as complete until validation has actually been performed.

## Security baseline

At minimum consider:
- password hashing
- authentication
- authorization
- server-side input validation
- output encoding where applicable
- safe database access
- secure file uploads
- secrets management
- session/token protection
- rate limiting/abuse protection where applicable
- secure error handling
- logging without secrets

## Definition of Done

A task is not done until:
- implementation matches approved scope
- acceptance criteria are addressed
- relevant tests pass
- relevant regression tests pass
- lint/type/static checks pass where applicable
- security implications are reviewed
- diff is reviewed
- documentation/traceability is updated where required
- no unrelated changes remain
