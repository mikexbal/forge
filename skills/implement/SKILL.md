---
name: implement
description: Implement an approved plan one task at a time, with tests, verification and progress tracking.
argument-hint: "<issue-number> [task-id]"
disable-model-invocation: true
---

# /forge:implement — Execute Approved Plan

Args: $ARGUMENTS (issue number, optionally a task id like `T2`).

## Preconditions
- Read `specs/issue-<N>/plan.md`. If it doesn't exist or isn't `Status: Approved`, stop and tell me to run `/forge:plan` first.
- Ensure you're on branch `issue-<N>-<slug>`; if on `main`, create it. Warn about unrelated uncommitted changes and don't mix them in.

## Loop (one task at a time)
1. Take the next unchecked task (or the one I named). State it in one line.
2. Read the files it touches and match the local conventions. Reuse existing helpers; add no dependency or abstraction the plan doesn't call for.
3. Write or update the test, then the code. For bug fixes, see the test fail first.
4. Run the focused test, then lint/typecheck/build for what you touched. Fix failures before moving on. Don't weaken or delete tests to pass.
5. Tick the task in `plan.md` (`- [x]`) and add a one-line note if something was learned.
6. Report briefly: what changed, test result, and a "Why:" for any non-obvious choice. Then **stop and wait** for me to say continue, unless I asked you to run all tasks.

## Scope control
- If you find the plan is wrong, incomplete, or a task needs files/behavior beyond it: stop, explain, and propose a plan amendment. Never silently expand scope.
- Unrelated problems you notice go in a "Noticed" list for me; don't fix them.
- Don't commit unless I ask. When I do, one commit per task with a clear message.

## Finish
When all tasks are done, run the full test suite and build, summarize results and any deviations, then recommend `/forge:pr <N>`.
