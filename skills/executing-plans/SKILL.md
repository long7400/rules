---
name: executing-plans
description: Use when you have an approved exec-plan in docs/exec-plans/active/ and need to implement it task-by-task with review checkpoints.
---

# Executing Plans

## Source of truth

- The exec-plan file under `docs/exec-plans/active/` is the step-by-step
  authority for this work.
- Rule files still apply on top: `AGENTS.md`, `QUALITY_GATES.md`,
  `TDD_RULES.md`, `SECURITY.md`.

Read first:

- `AGENTS.md` §Operating model and §Human approval gates
- `PLANS.md` §Progress rules
- `QUALITY_GATES.md` §Default gate and §Required commands
- `SECURITY.md` §Mandatory human review
- The active plan file itself

## Process

### Step 1 - Load and review the plan

1. Open the active plan file.
2. Read it critically against the rule files. Flag any step that conflicts
   with `ARCHITECTURE.md`, `PRODUCT_SENSE.md`, `QUALITY_GATES.md`, or
   `SECURITY.md`.
3. If there are concerns, raise them with the human before any edit.
4. Register the plan's `Progress` items using `update_plan`
   (see `skills/using-superpowers/references/codex-tools.md`).

### Step 2 - Execute tasks

For each task:

1. Mark it in progress in both `update_plan` and the plan's `Progress`
   section.
2. Follow the step as written. If the plan step is ambiguous, stop and ask.
3. Run the verification commands listed in `Validation and Acceptance` and
   in `QUALITY_GATES.md §Required commands`. If those are `[FILL IN]` in the
   repo, stop and ask.
4. Update `Decision Log` when you make a choice the plan did not anticipate.
5. Mark the task completed once verification passes.

### Step 3 - Finish the branch

After all tasks are verified:

- Follow `skills/finishing-a-development-branch/SKILL.md`.
- Do not self-merge. `README.md §Approval model` keeps humans as the final
  gate.

## Approval gates during execution

Stop and ask the human if a step crosses any gate from:

- `AGENTS.md §Human approval gates` - auth, permissions, secrets, production
  infra, destructive data migrations, public interfaces, architecture or
  product drift.
- `SECURITY.md §Mandatory human review` - PII, payments, token/session
  handling, dependency additions with sensitive runtime access, irreversible
  deletions.
- `PLANS.md §When to stop and get approval` - destructive migration,
  security-sensitive change, CI or infra policy change, ambiguous product
  behavior.

Never start implementation on `main` or `master` without explicit human
consent.

## When to stop mid-task

Stop and ask, do not guess, when:

- a dependency is missing
- a verification command fails and the failure is not obviously yours to fix
- an instruction in the plan is unclear
- the same verification fails repeatedly after a real fix attempt

## When to return to planning

Go back to `skills/writing-plans/SKILL.md` (or ask the human to) when:

- the human updates the plan based on execution feedback
- the approach needs to change, not just the step
- a new approval gate surfaces that the plan did not record

## Harness note

Every time the agent has to interrupt the human for something that could have
been captured in the plan, treat it as a signal to improve the plan template,
the skill, or a rule file. See the follow-ups listed in
`docs/decisions/2026-04-23-align-skills-with-repo-rules.md`.

## Related

- `PLANS.md`
- `skills/writing-plans/SKILL.md`
- `skills/subagent-driven-development/SKILL.md` (alternative: one subagent per task)
- `skills/finishing-a-development-branch/SKILL.md`
- `skills/using-git-worktrees/SKILL.md` (recommended, not required)
