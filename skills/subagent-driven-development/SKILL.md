---
name: subagent-driven-development
description: Use when a plan exists and your Codex config has multi_agent=true, to execute tasks with one fresh subagent per task plus a reviewer stage.
---

# Subagent-Driven Development

## Source of truth

- `PLANS.md` and the active exec-plan - defines what to execute.
- `AGENTS.md §Human approval gates` and `SECURITY.md §Mandatory human review`
  - defines when to stop instead of dispatching.
- `skills/using-superpowers/references/codex-tools.md §Named agent dispatch`
  and §Message framing - how to use `spawn_agent`.

## When to use

Use this skill when:

- an approved plan exists under `docs/exec-plans/active/`
- the plan is decomposed into independent tasks
- your Codex has `multi_agent = true`

If `multi_agent = true` is not set, use `skills/executing-plans/SKILL.md`
inline.

## Prerequisites

- Plan follows the 12 sections of `PLANS.md`.
- Each task in `## Plan of Work` is self-contained: names the files, shows
  the test/verification commands, and states "done".
- Approval gates (`## Approvals`) are explicit.

## Process

### Step 1 - Enforce approval gates before dispatch

Before spawning any agent, check the task against:

- `AGENTS.md §Human approval gates`
- `SECURITY.md §Mandatory human review`
- `PLANS.md §When to stop and get approval`

If the task crosses any of these, pause and ask the human. Do not auto-dispatch.

### Step 2 - Dispatch an implementer per task

For each approved task:

1. Read `skills/subagent-driven-development/implementer-prompt.md`.
2. Fill in the task-specific fields (files, steps, tests, verification).
3. `spawn_agent(agent_type="worker", message=<framed prompt>)` per
   `references/codex-tools.md §Message framing`.
4. `wait` for the result.

Each implementer runs against the repo, respects `TDD_RULES.md`, and reports
evidence.

### Step 3 - Two-stage review

After implementation, dispatch two reviewers in parallel:

1. Spec reviewer: `skills/subagent-driven-development/spec-reviewer-prompt.md`,
   checks whether the implementation matches the plan's intent.
2. Code-quality reviewer:
   `skills/subagent-driven-development/code-quality-reviewer-prompt.md`,
   checks `QUALITY_GATES.md §Review expectations` and rule-file invariants.

For changes touching security, architecture, or product boundaries, also
dispatch the matching `prompts/review-<persona>.md` per
`skills/requesting-code-review/SKILL.md`.

### Step 4 - Merge verdicts and update the plan

- P0 findings → stop, fix in a new task, re-dispatch.
- P1 findings → fix or defer with rationale in `Decision Log`.
- P2 findings → log for follow-up.

Update the plan's `Progress` and `Decision Log` before moving on.

### Step 5 - Finish

After all tasks are executed and reviewed, follow
`skills/finishing-a-development-branch/SKILL.md`. Do not self-merge.

## Related

- `skills/executing-plans/SKILL.md` (inline alternative)
- `skills/writing-plans/SKILL.md`
- `skills/requesting-code-review/SKILL.md`
- `skills/subagent-driven-development/implementer-prompt.md`
- `skills/subagent-driven-development/spec-reviewer-prompt.md`
- `skills/subagent-driven-development/code-quality-reviewer-prompt.md`
- `skills/using-superpowers/references/codex-tools.md`
