---
name: brainstorming
description: Use when the task is ambiguous and a task brief or ADR needs to exist before code or plans are written.
---

# Brainstorming a Task Brief or ADR

## Source of truth

Brief artifacts in this repo live in two places:

- `docs/tasks/<slug>.md` for a lightweight task brief, using
  `docs/templates/TASK_BRIEF_TEMPLATE.md`.
- `docs/decisions/<slug>.md` for a durable architecture or product decision,
  using `docs/templates/ADR_TEMPLATE.md`.

There is no `docs/superpowers/specs/` directory. Do not create one.

Read first:

- `README.md` §Approval model and §Daily workflow
- `AGENTS.md` §Operating model and §When a plan is required
- `PRODUCT_SENSE.md` (principles and UX guardrails)
- `ARCHITECTURE.md` (invariants and known pressure points)
- `SECURITY.md` (risk surface)
- `docs/templates/TASK_BRIEF_TEMPLATE.md` or `ADR_TEMPLATE.md`

## When to use

Use brainstorming when:

- the goal is clear but the approach is not
- the work touches more than one subsystem and nobody has scoped it yet
- there is a known tradeoff that should be recorded before code lands

Brainstorming is **not** required for:

- small local fixes
- test additions
- low-risk refactors

These can proceed with a short task brief or directly (`README.md §Approval model`).

## Output shape

Pick one output and commit to it:

### Option A - Task brief (most cases)

Create `docs/tasks/<YYYY-MM-DD-or-slug>.md` from
`docs/templates/TASK_BRIEF_TEMPLATE.md`. Fill in:

- problem statement (user-visible)
- success signal
- scope and non-goals
- constraints from `ARCHITECTURE.md`, `PRODUCT_SENSE.md`, `SECURITY.md`
- whether this needs an exec-plan per `PLANS.md`

### Option B - ADR (when you are locking in a decision)

Create `docs/decisions/<YYYY-MM-DD>-<slug>.md` from
`docs/templates/ADR_TEMPLATE.md`. Fill in:

- context
- decision
- consequences
- alternatives considered

An ADR is appropriate when the outcome will be referenced later and must not
be re-argued from scratch.

## Process

1. Re-read the rule files listed under "Read first". Write down which
   principles or invariants constrain the design.
2. Draft the brief or ADR from the correct template.
3. List alternatives explicitly. Name the one chosen and why.
4. Call out any gate from `AGENTS.md §Human approval gates` or
   `SECURITY.md §Mandatory human review` that the chosen path will cross.
5. Check the draft against `PRODUCT_SENSE.md` ("Prefer clarity over
   cleverness", "preserve user trust"). Remove clever-but-hidden behaviors.
6. Save to the path above. Do not store brainstorm output in
   `skills/` or a scratch directory.

## Approval posture

Brainstorming does not decide policy; it records options. The decision step
is a human act per `README.md §Approval model`. When the brief recommends a
path that crosses `SECURITY.md §Mandatory human review`, mark it with
"Requires human approval before implementation: yes".

## Handoff

Depending on complexity:

- Task brief → implement directly, or hand off to
  `skills/writing-plans/SKILL.md` if the work is multi-step or risky.
- ADR → reference it from the exec-plan's `Decision Log`.

## Related

- `docs/templates/TASK_BRIEF_TEMPLATE.md`
- `docs/templates/ADR_TEMPLATE.md`
- `skills/writing-plans/SKILL.md`
- `PRODUCT_SENSE.md`
- `ARCHITECTURE.md`
