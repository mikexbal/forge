# Project Constitution

## Overview
<!-- One or two sentences: what this app is and who it's for. Filled in by /forge:prd. -->

## Stack
<!-- Language, framework, DB, test tools, hosting. Filled in by /forge:design-doc. -->

## Principles
- Simplest thing that meets the acceptance criteria. No speculative abstractions or dependencies.
- Inspect existing code and follow its conventions before proposing anything new.
- One focused task at a time. Never expand approved scope silently; flag it instead.
- Docs are the source of truth: `docs/PRD.md` (what), `docs/DESIGN.md` (how), `specs/issue-N/plan.md` (this change).

## Conventions
- Small functions, clear names, comments only for the "why".
- Validate input at boundaries; handle errors explicitly; no swallowed exceptions.
- Match the formatter/linter config in the repo. Do not reformat unrelated code.

## Testing
- Every behavior change gets a test. Run the focused test first, then the full suite before a PR.
- Bug fix = failing test first, then the fix.

## Security
- No secrets in code or git; use env vars and keep `.env` ignored.
- Parameterized queries only. Authorize on the server, never trust the client.
- Don't log sensitive data.

## Workflow
Setup (once): `/forge:prd` → `/forge:design-doc`.
Per GitHub issue: `/forge:context N` → `/forge:plan N` → (approve) → `/forge:implement N` → `/forge:pr N`.
Approval gates: PRD, design, each plan, each PR creation. Never merge. Never push to `main`; work on `issue-N-<slug>` branches.

## Learning mode
For non-obvious decisions, add a short "Why:" (1-2 lines: choice, alternative, tradeoff). Define unfamiliar concepts once, briefly. Skip it for trivial changes.

## Token discipline
Read only files relevant to the task. Prefer grep/targeted reads over broad exploration. Don't restate documents already in context. Keep summaries short.
