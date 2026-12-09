---
name: init
description: Scaffold the Forge workflow into the current repo (CLAUDE.md constitution plus docs/, specs/ folders). Run once per project.
disable-model-invocation: true
allowed-tools: Read Write Bash(ls *) Bash(mkdir *) Bash(touch *) Bash(git status*)
---

# /forge:init — Scaffold a project

Run once in a project root. Never overwrite existing content.

## Steps
1. Check what exists (`ls -a`, and read `CLAUDE.md` if present).
2. If there is no `CLAUDE.md`: copy [CLAUDE.template.md](CLAUDE.template.md) to `CLAUDE.md`. If one exists: don't replace it. Show me the "Principles", "Workflow", "Learning mode" and "Token discipline" sections from the template and offer to append the ones it lacks.
3. Create `docs/decisions/` and `specs/` (add `.gitkeep` if empty). Don't create `src/` or `tests/`; the project's own layout decides that.
4. If the repo has existing code, fill in Stack and Conventions in `CLAUDE.md` by inspecting package/config files (brief; one line per layer). Otherwise leave the placeholders for `/forge:design-doc`.
5. Tell me the next step: `/forge:prd <idea>` for a new app, or, for an existing app, write the issue and run `/forge:context N`.
