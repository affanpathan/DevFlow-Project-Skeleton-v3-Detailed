# .devflow — Project Intelligence and Workflow

## Purpose

`.devflow/` is the internal operating layer for the project.

It separates:
1. Original inputs
2. AI/Human working knowledge
3. Workflow instructions
4. Decisions and questions
5. Development planning
6. Formal project documents

## Information lifecycle

Original source
→ artifact intake
→ analysis
→ Human clarification
→ approved knowledge
→ validation
→ formal document
→ development task
→ implementation
→ tests
→ review.

## Markdown-first rule

Project knowledge is Markdown-first.

Do not create duplicate JSON copies of requirements, decisions, or project
knowledge merely because a tool can serialize them.

The application may use internal structured data when needed, but Markdown
remains the human-readable project memory.

## Human authority

AI may analyze and recommend.
Human confirms business meaning and approves required gates.
AI must not silently resolve a business contradiction.

## Dashboard

The dashboard is a view over state/knowledge. It is not a second source of truth.
