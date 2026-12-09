---
name: plan
description: Write an implementation plan for a GitHub issue (specs/issue-N/plan.md) and wait for explicit approval.
argument-hint: "<issue-number>"
disable-model-invocation: true
allowed-tools: Read Grep Glob Write Edit Bash(gh issue view *) Bash(git status*) Bash(git branch*)
---

# /forge:plan — Implementation Plan

Issue: #$ARGUMENTS. **Do not change application code.** Only write `specs/issue-$ARGUMENTS/plan.md`.

## Steps
1. Use the `/forge:context` summary if it's already in this conversation; otherwise run the minimal equivalent (`gh issue view $ARGUMENTS --comments`, read the files it points to). Don't redo work.
2. Resolve ambiguities by asking me first. Don't guess at requirements.
3. Write the plan using [template.md](template.md). Keep it as short as the change allows.
4. Constitution check: confirm the plan follows `CLAUDE.md` and `docs/DESIGN.md` (stack, conventions, security). Any deviation goes under "Deviations" with justification; if the design itself is wrong, say so and propose an update to it rather than silently diverging.
5. Show me a short summary (approach, task list, risks) and ask: "Approve this plan?". Set `Status: Approved` in the file only after I say yes. Then recommend `/forge:implement $ARGUMENTS`.

## Rules
- Tasks must be small, ordered, individually verifiable, and each names the files it touches and its test.
- Every acceptance criterion from the issue must map to at least one task and one test.
- Include "Why:" for each non-obvious decision (choice, alternative, tradeoff).
- Prefer the smallest change that satisfies the issue. List out-of-scope items you noticed instead of planning them.
