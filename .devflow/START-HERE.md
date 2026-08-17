# DevFlow — Start Here

## 1. What this folder is

`.devflow/` is the AI-managed project workspace.

It contains:
- project state
- prompts
- workflows
- engineering standards
- templates
- original artifacts
- working knowledge
- decisions
- questions
- assumptions
- constraints
- changes
- GitHub planning
- dashboard definitions

The Human should not manually maintain all of these files. DevFlow/AI maintains
them as information becomes confirmed.

## 2. Start a new project

1. Copy the DevFlow project skeleton.
2. Rename it to the client/project name.
3. Open the renamed folder in Claude Code, Cursor, or another supported AI tool.
4. Put the original client requirement in:
   `.devflow/artifacts/client-requirements/`
5. Put existing project documents in:
   `.devflow/artifacts/existing-documents/`
6. Put designs in the appropriate Figma/Stitch/HTML/image folders.
7. Start the DevFlow workflow.
8. Let the AI analyze the source material.
9. Answer questions and resolve contradictions.
10. Review and approve stage gates.
11. Allow DevFlow to generate/update formal documents under `/docs`.
12. Review final documentation.
13. Explicitly approve development planning.
14. Let DevFlow create GitHub milestones/issues/tasks.
15. Use the coding agent only against approved tasks.
16. Test, review, approve, and merge.

## 3. Important rule

Do not copy information manually from one project document to another.

Human provides information once.
DevFlow determines where it belongs and maintains the relevant knowledge and
formal documents.

## 4. When a new feature/change arrives

Use:
`.devflow/prompts/changes/feature-intake.md`

Process:
Request → impact analysis → questions → Human decision → update knowledge
→ update docs → GitHub task → implementation → tests → review → merge.

## 5. When a bug arrives from GitHub

Use:
`.devflow/prompts/bugs/bug-analysis.md`

Process:
Ticket → reproduce → expected vs actual → requirement trace → root cause
→ fix plan → implementation → regression test → AI review → Human review → PR.

## 6. When Figma/Stitch arrives later

Add the source to:
- `.devflow/artifacts/figma/`
- `.devflow/artifacts/stitch/`

Then run the relevant design-analysis workflow. Do not implement the design
blindly; compare it with approved requirements and UI/UX.

## 7. Final documentation gate

Before development:
- required documents must be generated
- documents must be validated against approved knowledge
- blocking questions must be resolved
- Human must review and approve

Only then should DevFlow offer:
`Start Development Planning`

## 8. Resume an existing project

Read:
- `.devflow/state.md`
- `.devflow/questions/open.md`
- `.devflow/decisions/decisions.md`
- relevant `.devflow/knowledge/`
- relevant `.devflow/changes/`
- relevant GitHub task

Then determine the next permitted action. Never guess the project state.
