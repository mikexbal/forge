---
name: context
description: Load focused context for a GitHub issue (issue, git state, relevant code and docs) and summarize it. Read-only.
argument-hint: "<issue-number>"
disable-model-invocation: true
allowed-tools: Read Grep Glob Bash(gh issue view *) Bash(git status*) Bash(git branch*) Bash(git log*) Bash(ls *)
---

# /forge:context — Issue Context

Issue: #$ARGUMENTS. **Read-only: do not modify any files.**

## Steps
1. `gh issue view $ARGUMENTS --comments`. Note description, acceptance criteria, comments, labels, linked PRD story IDs.
2. `git status` and `git branch --show-current`. Flag uncommitted changes or being on `main`.
3. Read only the PRD story / DESIGN sections the issue references (grep by ID or heading); skip the rest. Read `docs/ARCHITECTURE.md` only if the change crosses components.
4. Locate relevant code with Grep/Glob from the issue's keywords. Read the few files that matter and one or two similar existing implementations to learn the local pattern. Don't read the whole codebase.
5. Report in under ~25 lines:
   - **Goal** (one line) and **acceptance criteria** (verbatim list)
   - **Branch/git state**
   - **Relevant files** (path: why)
   - **Patterns to follow** (naming, layering, test style)
   - **Dependencies & risks**
   - **Ambiguities**: questions I must answer before planning

End with: "Next: `/forge:plan $ARGUMENTS`" (or ask the ambiguity questions first).
