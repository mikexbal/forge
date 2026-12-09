---
name: prd
description: Generate the Product Requirements Document (docs/PRD.md) for a new app. Discovery questions, MVP scope, user stories, acceptance criteria.
argument-hint: "[app idea]"
disable-model-invocation: true
allowed-tools: Read Write Edit Bash(gh *)
---

# /forge:prd — Product Requirements Document

Idea: $ARGUMENTS

**Do not write application code.** Output only `docs/PRD.md`.

## Steps
1. If `docs/PRD.md` exists, read it and treat this as a revision. Otherwise start from the idea above (ask for it if empty).
2. Ask 3-5 targeted discovery questions in one message, each with lettered options plus "Other", so I can answer like "1A, 2C". Cover only what's genuinely ambiguous: problem and users, core workflow, MVP boundary, non-goals, success criteria, constraints (platform, timeline, data sensitivity).
3. After my answers, draft `docs/PRD.md` using [template.md](template.md). Stop and ask for approval; revise until approved.
4. After approval, fill the Overview line in `CLAUDE.md` and recommend the next step: `/forge:design-doc`. Offer (don't do) to create one GitHub issue per user story with `gh issue create`.

## Rules
- Stories must be small enough for one focused session (one issue, one PR). Split anything bigger.
- Acceptance criteria must be verifiable. "Works correctly" is invalid; "Submitting an empty form shows a field error" is valid.
- Every story ends with "Tests pass". UI stories add "Verified in browser".
- Number everything (US-001, FR-1) so later issues, plans and PRs can cite it.
- Mark MVP stories `[MVP]` and the rest `[Later]`. Be strict about MVP; non-goals matter as much as goals.
- List assumptions and risks honestly; unknowns go in Open Questions, not guesses.
