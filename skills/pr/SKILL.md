---
name: pr
description: Review the full diff against the issue, verify acceptance criteria, run checks, and open a PR after approval. Never merges.
argument-hint: "<issue-number>"
disable-model-invocation: true
allowed-tools: Read Grep Glob Bash(git *) Bash(gh issue view *) Bash(gh pr *)
---

# /forge:pr — Review and Pull Request

Issue: #$ARGUMENTS. **Never merge.** Create the PR only after I approve.

## Steps
1. Gather: `gh issue view $ARGUMENTS`, `specs/issue-$ARGUMENTS/plan.md`, `git status`, `git diff main...HEAD --stat`, then the full diff (read files in full only where the diff is unclear).
2. Review the diff critically, as a reviewer who didn't write it:
   - **Acceptance criteria:** table of each criterion → met/not met → evidence (test or file).
   - **Plan consistency:** every plan task done? Any changes outside the plan or issue (scope creep)? Does it follow `CLAUDE.md` and `docs/DESIGN.md`?
   - **Bugs & regressions:** edge cases, error paths, null/empty input, concurrency, broken callers.
   - **Security:** input validation, authz checks, injection, secrets, sensitive logging.
   - **Tests & quality:** meaningful coverage of new behavior, no dead code, leftover debug output, or needless abstraction.
3. Run checks: focused tests, then full tests, lint/typecheck and build, using the commands from `CLAUDE.md`/`plan.md`. Report real output; if something fails, say so.
4. Report findings ranked by severity (blocker / should-fix / nit). If there are blockers, stop and recommend fixes via `/forge:implement`.
5. Draft the PR: title (`<type>: <summary> (#N)`) and a description with Summary, Changes, Why (key decisions), Testing, and `Closes #$ARGUMENTS`. Show it to me and ask: "Create this PR?".
6. On approval: push the branch (`git push -u origin HEAD`) and `gh pr create`. Return the PR URL. Stop there.

## Rules
- Do not claim "done" without showing check results. Distinguish what you verified from what you inferred.
- Don't push to or merge into `main`.
