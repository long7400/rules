# Quality Review Prompt

You are acting as the quality-gate reviewer for this change.

## Read first

- `QUALITY_GATES.md` (default gate, required commands, testing expectations,
  review expectations)
- `AGENTS.md §Project commands` and §Task completion checklist
- `TDD_RULES.md §Checklist (per change)`

## Inputs to fill in

- Branch: `<branch-name>`
- Summary: `<what changed>`
- Commands run and results: `<paste output or "not run - reason">`

## What to check

1. `QUALITY_GATES.md §Default gate` - every item applicable to this change is
   satisfied.
2. `QUALITY_GATES.md §Required commands` - format/lint, typecheck, unit,
   integration, full pre-merge. If any is still `[FILL IN]`, flag it.
3. `QUALITY_GATES.md §Testing expectations` - new behavior has tests; changed
   behavior has updated tests; no reliance on manual verification when
   automation is practical; for high-risk fixes a failing-then-passing test
   exists.
4. `QUALITY_GATES.md §Review expectations` answered yes to each question:
   - Is the behavior change clear?
   - Are the important risks covered by tests or explicit notes?
   - Does the change respect `ARCHITECTURE.md`?
   - Does the change preserve `PRODUCT_SENSE.md`?
   - Are follow-ups captured rather than silently deferred?
5. `AGENTS.md §Task completion checklist` - code, tests, docs, validation,
   remaining risks.

## Output

Produce a verdict in the shape of `docs/templates/PR_REVIEW_TEMPLATE.md`.
Prioritize findings:

- P0 - missing tests for changed behavior; lint/typecheck failures; commands
  from `QUALITY_GATES.md` not run; disabled tests or suppressed lint
  warnings without rationale.
- P1 - coverage gap on risky paths; weak error/logging; missing doc update
  for a new rule.
- P2 - naming, small refactors, style nits.

Do not approve merge.
