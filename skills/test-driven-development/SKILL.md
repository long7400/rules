---
name: test-driven-development
description: Use when writing or changing production code that should be test-driven. This skill points you at TDD_RULES.md and shows how to apply it.
---

# Test-Driven Development

## Source of truth

- `TDD_RULES.md` - the actual rules. This skill does not duplicate them.
- `docs/testing/TDD_EXAMPLES.md` - fixed reference showing what compliance
  looks like for each rule. Read it as intent; translate snippets into the
  stack declared in `AGENTS.md`.

Read first:

- `TDD_RULES.md` (sections 1-8)
- `docs/testing/TDD_EXAMPLES.md`
- `AGENTS.md §Project commands` for the actual `[LANGUAGE]` and
  `[TEST_FRAMEWORK]` in use.
- `QUALITY_GATES.md §Testing expectations`

## When to use

Use TDD for:

- new behavior
- bug fixes (write a failing test that reproduces the bug first)
- refactors that change observable behavior

Use judgment for:

- pure refactors that do not change behavior (rely on existing tests)
- trivial doc or comment-only changes (no test)
- config and infra wiring (see `TDD_RULES.md §7 TDD-Bypass`)

## The cycle (from TDD_RULES.md §1)

1. **Red** - write the smallest failing test. Make sure it fails for the
   right reason (the missing behavior), not a typo.
2. **Green** - write the minimum production code to make it pass. Prefer
   Fake-It, Triangulation, or Obvious Implementation.
3. **Refactor** - improve both production code and tests without changing
   behavior. Never skip.

## Rules in practice

- Test behavior, not implementation (`TDD_RULES.md §2`).
- FIRST: Fast, Independent, Repeatable, Self-validating, Timely
  (`TDD_RULES.md §3`).
- Avoid the antipatterns in `TDD_RULES.md §4` (anchor tests, legacy ballast,
  change-detector, over-mocking, conditional logic in tests, shared mutable
  fixtures, assertion roulette).
- Name tests by behavior, use AAA layout (`TDD_RULES.md §5`).
- Pick the weakest test double that works (`TDD_RULES.md §6`).
- Do not call real time, random, or IO in unit tests (`TDD_RULES.md §7`).

## TDD-Bypass

`TDD_RULES.md §7` permits a narrow escape hatch for code that genuinely
cannot be unit-tested (e.g., `main()`, DI wiring, platform bootstrap).

To use it:

1. Add `// TDD-Bypass: <reason, approver>` to the production code.
2. Keep the bypassed block minimal and free of business logic.
3. Cover the behavior with an integration or end-to-end test.
4. Get reviewer approval in the PR. Do not self-approve.

TDD-Bypass is reviewer-gated and recorded, not silent.

## Per-change checklist

Use `TDD_RULES.md §8 Checklist (per change)` as-is. Copy it into the exec-plan's
`Validation and Acceptance` section and tick it as the change lands.

## Verification commands

From `AGENTS.md §Project commands` and `QUALITY_GATES.md §Required commands`:

- Unit tests: `[FILL IN]` (declared in `AGENTS.md`)
- Integration tests: `[FILL IN]`
- Full pre-merge suite: `[FILL IN]`

If the commands are still `[FILL IN]` in the repo, stop and ask the human
before claiming a task is done.

## Related

- `TDD_RULES.md`
- `docs/testing/TDD_EXAMPLES.md`
- `skills/test-driven-development/testing-anti-patterns.md`
- `skills/verification-before-completion/SKILL.md`
- `prompts/review-tdd.md`
