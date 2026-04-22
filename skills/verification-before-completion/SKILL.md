---
name: verification-before-completion
description: Use before claiming a task is done. Evidence, not vibes.
---

# Verification Before Completion

## Source of truth

- `QUALITY_GATES.md §Default gate` and §Required commands - the bar.
- `AGENTS.md §Task completion checklist` - what "done" means in this repo.
- `TDD_RULES.md §Checklist (per change)` - test discipline.

## Rule

Do not declare a task complete without listing the evidence that backs the
claim. `AGENTS.md §Code and validation rules` is explicit: "Do not claim
completion without listing the checks you actually ran."

## Process

### Step 1 - Run the required commands

Pull them from `QUALITY_GATES.md §Required commands` and `AGENTS.md §Project
commands`. If any is still `[FILL IN]`, stop and ask the human.

Minimum set:

- Format or lint
- Typecheck
- Unit tests
- Integration tests (if the change category needs them)
- Full pre-merge suite (before merge)

### Step 2 - Cross-check against the rule files

For each rule file, verify no invariant is broken:

- `ARCHITECTURE.md §Architectural invariants`
- `PRODUCT_SENSE.md §Principles` and §UX guardrails
- `SECURITY.md §Default secure posture` and §Mandatory human review
- `TDD_RULES.md §Checklist (per change)`

### Step 3 - Record the evidence

In the exec-plan's `Progress` / `Validation and Acceptance` or in the PR body
using `docs/templates/PR_REVIEW_TEMPLATE.md`, record:

- the commands you ran
- their pass/fail status and any notable output
- the rule-file checks you confirmed
- anything you had to defer, with a pointer to where it is tracked

### Step 4 - Decide whether to finish

If all checks pass and no approval gate is pending, hand off to
`skills/finishing-a-development-branch/SKILL.md`.

If a check fails, do not paper over it:

- do not delete, skip, or weaken tests
- do not disable lint rules to make a message go away
- do not add a mock that hides the real failure

Fix the failure or escalate to the human.

## Anti-patterns

From `AGENTS.md` and `QUALITY_GATES.md`:

- "I ran the happy path in my head." - not evidence.
- "The tests that were touching my code passed." - run the full suite.
- "It compiles." - compilation is not completion.
- "I'll fix the lint warning later." - fix it now or open a follow-up task
  under `docs/tasks/`.

## Related

- `QUALITY_GATES.md`
- `AGENTS.md §Task completion checklist`
- `TDD_RULES.md`
- `skills/finishing-a-development-branch/SKILL.md`
- `skills/requesting-code-review/SKILL.md`
