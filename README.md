# Forge

A small Claude Code plugin for building apps solo with a disciplined, token-efficient workflow. Ideas borrowed from [Ralph's PRD skill](https://github.com/snarktank/ralph) and [GitHub Spec Kit](https://github.com/github/spec-kit), without their frameworks.

## Install

```text
/plugin marketplace add mikexbal/forge
/plugin install forge@forge
```

Skills are namespaced (`/forge:<name>`). All are manual-only, so nothing loads until you call it.

## Skills

| Command | Purpose | Output |
|---|---|---|
| `/forge:init` | Scaffold `CLAUDE.md` and `docs/`, `specs/` in a repo | `CLAUDE.md` |
| `/forge:prd <idea>` | Discovery questions, MVP, stories, acceptance criteria | `docs/PRD.md` |
| `/forge:design-doc` | Stack, architecture, data, API, security, testing | `docs/DESIGN.md`, ADRs |
| `/forge:context N` | Read issue #N and the relevant code (read-only) | summary |
| `/forge:plan N` | Implementation plan, waits for approval | `specs/issue-N/plan.md` |
| `/forge:implement N` | One approved task at a time, with tests | code + ticked plan |
| `/forge:pr N` | Review diff vs. issue, run checks, open PR after approval | PR (never merged) |

## Lifecycle

```text
/forge:init
/forge:prd A budgeting app for freelancers     # approve
/forge:design-doc                              # approve
gh issue create ...                            # one per MVP story
/forge:context 1
/forge:plan 1                                  # approve
/forge:implement 1                             # task by task
/forge:pr 1                                    # approve, then merge on GitHub yourself
```

Requires the [GitHub CLI](https://cli.github.com/) (`gh auth login`).

## Develop locally

```text
claude --plugin-dir /path/to/forge
```

Edit skills, then `/reload-plugins`.
