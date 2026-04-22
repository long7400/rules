---
name: writing-plans
description: Use when a task is long, cross-cutting, or risky and needs a living exec-plan before code changes start.
---

# Writing Execution Plans

## Source of truth

`PLANS.md` and `docs/templates/EXEC_PLAN_TEMPLATE.md` are the source of truth
for plan structure in this repo. This skill explains HOW to write one; the
WHAT and WHY live in those files.

Read first:

- `PLANS.md` (required sections, writing guidance, progress rules)
- `docs/templates/EXEC_PLAN_TEMPLATE.md` (copy-paste starting point)
- `AGENTS.md` §Human approval gates
- `SECURITY.md` §Mandatory human review
- The task brief under `docs/tasks/` that triggered this plan, if any

## When to use

Use an exec-plan when the work matches `PLANS.md §When to stop and get
approval` or `AGENTS.md §When a plan is required`:

- more than one subsystem
- new feature with unknown implementation details
- schema or API contract change
- refactor touching many files
- migration, reliability, or security-sensitive change
- anything expected to span more than one focused session

For small local fixes, test additions, and low-risk refactors, a task brief
in `docs/tasks/` is usually enough (`README.md §Approval model`).

## Where plans live

- Active plans: `docs/exec-plans/active/YYYY-MM-DD-<short-slug>.md`
- Completed plans: move to `docs/exec-plans/completed/` when finished

Do not save plans elsewhere. Do not invent parallel directories.

## Required sections

Every plan must contain the 12 sections listed in `PLANS.md §Required sections`,
in order:

1. `# Title`
2. `## Purpose / Big Picture`
3. `## Scope`
4. `## Progress`
5. `## Open Questions`
6. `## Decision Log`
7. `## Context and Orientation`
8. `## Plan of Work`
9. `## Validation and Acceptance`
10. `## Risks and Rollback`
11. `## Approvals`
12. `## Outcomes and Retrospective`

If you are not sure what to put in a section, copy the placeholder from
`docs/templates/EXEC_PLAN_TEMPLATE.md` and fill it in.

## Writing guidance

From `PLANS.md §Writing guidance`, plus a few practical notes:

- Write so a capable engineer or agent can restart work with only the repo
  state and this single plan file. Assume zero chat memory.
- Name files by repo-relative path. Name functions, modules, routes, jobs,
  commands, and schemas precisely.
- Keep `Progress` as the only place with checkboxes. Other sections use prose.
- Include the exact commands needed to validate the work, pulled from
  `QUALITY_GATES.md §Required commands` and `AGENTS.md §Project commands`. If
  those are still `[FILL IN]`, stop and ask the human.
- Use placeholders like `[LANGUAGE]` or `[TEST_FRAMEWORK]` when the stack is
  not yet declared in `AGENTS.md`, matching the style of `TDD_RULES.md`.

## Plan of Work shape

Inside the `## Plan of Work` section, describe the work as bite-sized,
verifiable steps. Each step should:

- name the files or modules it touches
- show the commands to run (tests, lint, typecheck)
- state what "done" looks like
- call out any approval gate it crosses

If the change is TDD-appropriate, describe Red → Green → Refactor inside the
step. See `skills/test-driven-development/SKILL.md` and
`TDD_RULES.md`.

## Self-review before handoff

Before handing the plan to a human or executor:

1. Spec coverage - every requirement in the task brief has a step.
2. No placeholders left for things the executor needs concrete (e.g. "handle
   edge cases" without saying which).
3. Type consistency - names and signatures match across steps.
4. Approval gates listed in `## Approvals` match
   `AGENTS.md §Human approval gates` and `SECURITY.md §Mandatory human review`.
5. Validation commands exist in `## Validation and Acceptance`.

## Handoff

Once the plan is saved and self-reviewed:

- Pause for human approval per `PLANS.md §When to stop and get approval` and
  `README.md §Approval model`.
- On approval, execution follows `skills/executing-plans/SKILL.md` (inline) or
  `skills/subagent-driven-development/SKILL.md` (multi-agent, Codex with
  `multi_agent = true`).

## Related

- `PLANS.md`
- `docs/templates/EXEC_PLAN_TEMPLATE.md`
- `skills/executing-plans/SKILL.md`
- `skills/subagent-driven-development/SKILL.md`
- `skills/test-driven-development/SKILL.md`
