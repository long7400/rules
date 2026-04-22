---
name: requesting-code-review
description: Use when you want a structured code review from a reviewer agent or a human before merge.
---

# Requesting Code Review

## Source of truth

- `prompts/review.md` - generic reviewer prompt, reads the rule files first.
- `prompts/review-architecture.md`, `review-product.md`, `review-quality.md`,
  `review-security.md`, `review-tdd.md` - per-persona reviewer prompts.
- `docs/templates/PR_REVIEW_TEMPLATE.md` - required output format for the
  verdict.
- `QUALITY_GATES.md §Review expectations` - what a passing review looks like.
- `README.md §Approval model` - humans stay the final gate.

## When to use

Use this skill when you are about to hand a branch off for review, either to
a human or to a reviewer agent. It produces a structured request rather than
ad-hoc prose.

## Process

### Step 1 - Check the finishing skill first

`skills/finishing-a-development-branch/SKILL.md` already runs the pre-merge
checks and prepares the PR body. Run that first. This skill picks up from
there.

### Step 2 - Choose reviewer personas

Pick the prompts that fit the change. You do not need all five:

| Change type | Reviewer prompt |
|---|---|
| cross-module boundary, new module, data-flow shift | `prompts/review-architecture.md` |
| user-facing behavior, defaults, UX flows | `prompts/review-product.md` |
| correctness, lint, test coverage, observability | `prompts/review-quality.md` |
| auth, permissions, PII, secrets, irreversible ops | `prompts/review-security.md` |
| test design, TDD discipline, test antipatterns | `prompts/review-tdd.md` |

If the change is small and local, `prompts/review.md` alone is usually enough.

### Step 3 - Fill in the reviewer prompt

Each reviewer prompt is plain markdown. Fill in:

- branch name and base
- short summary of the change
- link to the exec-plan or task brief
- explicit list of approval gates the change crosses (from
  `AGENTS.md §Human approval gates` and `SECURITY.md §Mandatory human review`)

### Step 4 - Dispatch (optional agent path)

If your Codex config has `multi_agent = true`, dispatch each persona prompt
as a parallel `spawn_agent` call per
`skills/using-superpowers/references/codex-tools.md §Named agent dispatch`.

Framing inside `message`:

```
Your task is to perform the following review. Follow the instructions below exactly.

<agent-instructions>
[filled prompt content from prompts/review-<persona>.md]
</agent-instructions>

Output ONLY a PR_REVIEW_TEMPLATE.md response.
```

If multi-agent is off, run the prompts inline against the diff.

### Step 5 - Merge verdicts

Merge the per-persona verdicts into one `PR_REVIEW_TEMPLATE.md` document:

- P0 findings from any persona → block until fixed.
- P1 findings → fix or defer with rationale in the plan's `Decision Log`.
- P2 findings → optional, log for follow-up.

Reviewer agents never merge. The final "approve and merge" is human.

## What "pass" means

From `QUALITY_GATES.md §Review expectations`, the reviewer must be able to
answer yes to each:

- Is the behavior change clear?
- Are the important risks covered by tests or explicit notes?
- Does the change respect `ARCHITECTURE.md`?
- Does the change preserve `PRODUCT_SENSE.md`?
- Are follow-ups captured rather than silently deferred?

Plus, from `SECURITY.md §Mandatory human review`: any risky item flagged is
acknowledged, not silently accepted.

## Related

- `skills/receiving-code-review/SKILL.md`
- `skills/finishing-a-development-branch/SKILL.md`
- `skills/requesting-code-review/code-reviewer.md` (subagent wrapper)
- `prompts/review.md` and `prompts/review-*.md`
