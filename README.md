# DevFlow-Managed Project

This folder is the actual software project.

## What DevFlow does

DevFlow manages the project lifecycle with an AI + Human workflow:

Client Input → Discovery → Analysis → Requirements → Design → Architecture
→ Testing Strategy → Development Planning → Documentation → Development
→ Testing → Review → Delivery → Maintenance.

The AI drives the workflow. The Human provides business answers, resolves
ambiguity, approves important decisions, and approves required gates.

## First steps

1. Read `.devflow/START-HERE.md`.
2. Put the original client requirement in `.devflow/artifacts/client-requirements/`.
3. Put existing BRD/SRS/technical/design documents in `.devflow/artifacts/existing-documents/`.
4. Put Figma, Stitch, HTML, screenshots, and other design references in their corresponding artifact folders.
5. Open this project in the chosen AI coding tool.
6. Start the DevFlow workflow.
7. Do not manually duplicate requirements between `.devflow/` and `docs/`.

## Source-of-truth model

- `.devflow/artifacts/` = original source material
- `.devflow/knowledge/` = approved working project knowledge
- `.devflow/decisions/` = decisions and rationale
- `.devflow/questions/` = unresolved/resolved Human questions
- `.devflow/state.md` = current workflow state
- `.devflow/` prompts/workflows/standards/templates = DevFlow operating instructions
- `docs/` = formal project documentation
- `src/` = application code
- `tests/` = automated tests

## Development rule

No feature, bug fix, or change should be implemented only because an AI coding
agent thinks it is useful. The work must have a traceable source, an approved
scope, appropriate acceptance criteria, and appropriate tests.

## Continue an existing project

Tell the coding agent:

> Continue this DevFlow-managed project from its current state. Read
> `.devflow/START-HERE.md`, `.devflow/state.md`, `CLAUDE.md`, and only the
> relevant `.devflow/` files. Identify the current stage, blockers, pending
> Human actions, and next permitted action. Do not skip approval gates or
> silently modify approved requirements.
