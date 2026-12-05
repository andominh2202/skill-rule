---
name: superpowers
description: "Task-level engineering discipline (brainstorm, plan, TDD, debugging, review, verification). Load only the active phase reference."
license: MIT
---

# Superpowers — Task-Level Engineering Workflow

Adapted from `obra/superpowers` (v7.0.2) with progressive disclosure so only the active phase loads into context.

## Scope & Conflict Boundary

- **Superpowers owns task-level engineering discipline** (designing a feature, planning an implementation, red-green TDD, root-cause debugging, code review, and final verification).
- **Do not duplicate project-level roadmaps:** If the active workspace uses GSD (`.planning/`), let GSD own multi-phase milestones and use Superpowers only for TDD, debugging, and verification within the active task.
- **Keep solutions minimal:** Pair with `ponytail` principles so planning does not introduce speculative abstractions.

## Phase Routing (Read Only What You Need)

| Situation | Reference to Read On Demand | Core Gate |
|---|---|---|
| Ambiguous feature / architecture choices | [brainstorming.md](references/brainstorming.md) | Clarify scope, trade-offs, and acceptance criteria before coding |
| Multi-step non-trivial change | [writing-plans.md](references/writing-plans.md) | Small verifiable steps with exact files and checks |
| New behavior or bugfix needing regression safety | [test-driven-development.md](references/test-driven-development.md) | Red (failing test) -> Green (minimal fix) -> Refactor |
| Failing test, runtime bug, or build error | [systematic-debugging.md](references/systematic-debugging.md) | Reproduce -> isolate root cause with evidence -> fix once |
| Reviewing diff or preparing PR | [requesting-code-review.md](references/requesting-code-review.md) | Verify requirements, edge cases, regressions, and silent failures |
| Before declaring work complete | [verification-before-completion.md](references/verification-before-completion.md) | Run real verification commands; never claim PASS without evidence |

## Rules

1. Never read all 6 references at once; open only the phase needed for the current step.
2. Skip formal brainstorming/planning for trivial 1-2 file fixes.
3. On Windows PowerShell, translate any Unix shell snippets in references to PowerShell-compatible commands before running.
