---
name: design-doc
description: Generate the technical design (docs/DESIGN.md, optional ARCHITECTURE.md and ADRs) from the approved PRD.
disable-model-invocation: true
allowed-tools: Read Write Edit Bash(ls *) Bash(git *)
---

# /forge:design-doc — Technical Design

**Do not write application code.** Requires an approved `docs/PRD.md`; if missing or still Draft, stop and say so.

## Steps
1. Read `docs/PRD.md`. Check for existing code/config (`ls`, package files) so the design fits what's there.
2. Ask up to 4 questions with lettered options on the decisions I should make: stack preferences or skills, hosting/budget, auth needs, anything the PRD leaves open. Recommend a default for each so I can answer "go with defaults".
3. Draft `docs/DESIGN.md` using [template.md](template.md). Every stack or architecture choice needs one line of rationale and the main alternative rejected, so I learn the tradeoff.
4. Run a consistency check: each MVP user story and NFR from the PRD must map to a component, endpoint or entity. List gaps at the end of the draft ("Traceability").
5. Ask for approval; revise until approved. Do not finalize before approval.
6. After approval:
   - Fill the Stack section of `CLAUDE.md` (concise, one line per layer).
   - Write `docs/decisions/NNN-<slug>.md` (ADR: Context, Decision, Alternatives, Consequences, under 20 lines) only for significant, hard-to-reverse decisions (framework, database, auth approach).
   - Create `docs/ARCHITECTURE.md` (a component diagram in Mermaid plus request flow) only if the system has 3+ moving parts.
7. Recommend the next step: create issues from the PRD stories, then `/forge:context N`.

## Rules
- Prefer boring, well-documented technology and the fewest moving parts that satisfy the PRD. Justify any added complexity.
- Design for the MVP; note extension points but don't build for them.
- Be concrete: real entity fields, real endpoints (method, path, request, response, errors), not "a REST API".
