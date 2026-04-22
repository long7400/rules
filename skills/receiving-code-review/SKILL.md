---
name: receiving-code-review
description: Use when you receive code-review feedback and need to decide what to accept, defer, or reject in a disciplined way.
---

# Receiving Code Review

## Source of truth

- `QUALITY_GATES.md §Review expectations` - the bar the review is testing
  against.
- `ARCHITECTURE.md §Architectural invariants` and `PRODUCT_SENSE.md §Principles`
  - must be preserved unless a plan or ADR changes them.
- `SECURITY.md §Mandatory human review` - any feedback touching this cannot
  be silently rejected.
- `README.md §Approval model` - humans are the final gate; agents do not
  self-approve.

## When to use

Use this skill whenever a review lands - from a human, an agent, or a linter
report - and you have to decide what to do with each finding.

## Process

### Step 1 - Classify each finding

For each finding, assign a priority if the reviewer did not:

- P0 - violates a rule file invariant, a security gate, or a default-gate
  item in `QUALITY_GATES.md`.
- P1 - valid concern, but not a merge blocker. Fix or defer with rationale.
- P2 - optional. Log for follow-up.

### Step 2 - Decide: accept, defer, or reject

For each finding, pick one:

- **Accept** - fix it. Re-run the validation commands from
  `QUALITY_GATES.md §Required commands` after the fix.
- **Defer** - capture it in the plan's `Progress` or `Open Questions` as a
  follow-up. Explain why it does not block this change.
- **Reject** - explicitly disagree. Record the reason in the plan's
  `Decision Log` or as an ADR in `docs/decisions/`. Do not silently ignore.

You may not reject any finding that invokes:

- `ARCHITECTURE.md §Architectural invariants` without an ADR changing them.
- `PRODUCT_SENSE.md §Principles` or §UX guardrails without an ADR.
- `SECURITY.md §Mandatory human review` - these require a human.

### Step 3 - Respond to the reviewer

Use `docs/templates/PR_REVIEW_TEMPLATE.md` as the shape of the response:

- findings with disposition (accept / defer / reject)
- rationale for deferrals and rejections
- links to the ADRs or plan entries that back up a rejection
- what commands were re-run and their results

### Step 4 - Do not self-approve

If the change touches anything in `SECURITY.md §Mandatory human review` or
`AGENTS.md §Human approval gates`, wait for explicit human sign-off even if
every reviewer agent returned no findings.

## Harness note

Patterns you see in review feedback that show up more than once are
candidates for:

- a new entry in `docs/decisions/`
- a new rule in a reviewer prompt under `prompts/review-*.md`
- an update to `QUALITY_GATES.md §Default gate` or `ARCHITECTURE.md §Known
  pressure points`

This is the GC-Day loop from Harness Engineering, adapted to this repo.

## Related

- `skills/requesting-code-review/SKILL.md`
- `skills/verification-before-completion/SKILL.md`
- `docs/templates/PR_REVIEW_TEMPLATE.md`
- `QUALITY_GATES.md`
