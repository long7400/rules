---
name: finishing-a-development-branch
description: Use when work on a branch is complete and you need to run the pre-merge checks, open a PR, and hand off for human review.
---

# Finishing a Development Branch

## Source of truth

- `QUALITY_GATES.md §Required commands` - which commands must pass.
- `AGENTS.md §Project commands` - canonical command names for this repo.
- `docs/templates/PR_REVIEW_TEMPLATE.md` - required format for PR description and review.
- `prompts/review.md` - entrypoint for reviewer prompts.
- `README.md §Approval model` - humans stay the final gate.

Read first:

- `QUALITY_GATES.md` (Default gate, Required commands, Review expectations)
- `AGENTS.md §Project commands` and §Task completion checklist
- `docs/workflows/REVIEW_LOOP.md`
- `docs/templates/PR_REVIEW_TEMPLATE.md`

## Process

### Step 0 - Detect the environment

Follow `skills/using-superpowers/references/codex-tools.md §Environment Detection`:

```
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `BRANCH` empty → detached HEAD. You cannot push from this sandbox. Commit,
  then hand off using the Codex App "Create branch" or "Hand off to local"
  flow.
- Otherwise continue.

### Step 1 - Run the pre-merge checks

Pull the commands from `QUALITY_GATES.md §Required commands` and
`AGENTS.md §Project commands`. Do not hard-code `npm test` / `pytest` /
`cargo test`. If those commands are still `[FILL IN]`:

- Stop and ask the human what to run.
- Record the resolved commands in the exec-plan's `Decision Log` or open an
  ADR if this is a durable answer.

Expected categories (from `QUALITY_GATES.md §Required commands`):

- Format or lint
- Typecheck
- Unit tests
- Integration tests
- Full pre-merge suite

Every command's output (pass/fail and any notable log) goes into the PR
description.

### Step 2 - Cross-check against rule files

Before asking a human to look at the branch, verify:

- `ARCHITECTURE.md §Architectural invariants` - the change respects them.
- `PRODUCT_SENSE.md §Principles` and §UX guardrails - preserved.
- `QUALITY_GATES.md §Default gate` - every item satisfied.
- `TDD_RULES.md §Checklist (per change)` - ticked off.
- `SECURITY.md §Mandatory human review` - if any item applies, explicitly flag
  it in the PR body.

### Step 3 - Prepare the PR

Use `docs/templates/PR_REVIEW_TEMPLATE.md` as the body. Fill in:

- what changed (scope and files)
- validation evidence (commands run, results)
- approval gates crossed (from §Step 2)
- open questions for the reviewer
- links to the exec-plan and any ADR

Do not auto-merge. `README.md §Approval model` keeps the human as the final
reviewer.

### Step 4 - Hand off for review

Point the reviewer at the five per-persona reviewer prompts if appropriate:

- `prompts/review.md` (default entry)
- `prompts/review-architecture.md`
- `prompts/review-product.md`
- `prompts/review-quality.md`
- `prompts/review-security.md`
- `prompts/review-tdd.md`

If reviewer-agent feedback marks a P0 issue, stop. Return to
`skills/writing-plans/SKILL.md` or `skills/executing-plans/SKILL.md` rather
than patching on top of the review.

## Related

- `QUALITY_GATES.md`
- `AGENTS.md §Project commands`
- `docs/templates/PR_REVIEW_TEMPLATE.md`
- `skills/requesting-code-review/SKILL.md`
- `skills/verification-before-completion/SKILL.md`
