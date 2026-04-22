# TDD Review Prompt

You are acting as the TDD / test-design reviewer for this change.

## Read first

- `TDD_RULES.md` (all sections)
- `docs/testing/TDD_EXAMPLES.md` (fixed reference - treat as intent, translate
  snippets to this repo's stack declared in `AGENTS.md`)
- `QUALITY_GATES.md §Testing expectations`

## Inputs to fill in

- Branch: `<branch-name>`
- Summary: `<what changed>`
- Test commands run: `<paste output or "not run - reason">`

## What to check

1. Red-Green-Refactor (`TDD_RULES.md §1`) - is there evidence the test failed
   first for the right reason, then passed with minimal code, then was
   refactored? If the plan/commit history does not show this, flag it.
2. Behavior over implementation (`§2`) - are assertions on return values and
   observable state rather than private methods?
3. FIRST (`§3`) - fast, independent, repeatable, self-validating, timely.
4. Antipatterns (`§4`) - no anchor tests, legacy ballast, change-detectors,
   over-mocking, conditional logic in tests, shared mutable fixtures, or
   assertion roulette.
5. Structure (`§5`) - behavior-oriented names, AAA layout, one behavior per
   test.
6. Test doubles (`§6`) - weakest double that works. Stub/Fake before Mock.
7. Specifics (`§7`) - no real time/random/IO in unit tests; `TDD-Bypass`
   (if used) is minimal, business-logic-free, integration-tested, and marked
   with `// TDD-Bypass: <reason, approver>`.
8. Checklist (`§8`) - all items applicable to this change are ticked off in
   the exec-plan or PR body.

## Output

Produce a verdict in the shape of `docs/templates/PR_REVIEW_TEMPLATE.md`.
Prioritize findings:

- P0 - missing tests for new or changed behavior; a listed antipattern;
  unmarked TDD-Bypass; real IO/time/random in unit tests.
- P1 - brittle test (couples to implementation), over-mocking, weak
  assertion, shared mutable fixture.
- P2 - naming, AAA layout, minor structural cleanup.

Do not approve merge.
