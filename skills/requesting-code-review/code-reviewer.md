# Code Reviewer Subagent Wrapper

This file is a thin wrapper used when `skills/requesting-code-review/SKILL.md`
dispatches a reviewer subagent. It does not define a new reviewer voice; it
points the subagent at the repo's reviewer prompts.

## What this wrapper does

1. Tells the subagent to read the repo rule files first.
2. Loads one (or more) of the per-persona reviewer prompts under
   `prompts/review-*.md`.
3. Requires output in the format of `docs/templates/PR_REVIEW_TEMPLATE.md`.

## Use with spawn_agent

Follow `skills/using-superpowers/references/codex-tools.md §Named agent
dispatch` and §Message framing. Pass the filled persona prompt as `message`:

```
Your task is to perform the following code review. Follow the instructions below exactly.

<agent-instructions>
[inlined content from prompts/review-<persona>.md, with the diff, branch,
base, and approval-gate list filled in]
</agent-instructions>

Output ONLY a PR_REVIEW_TEMPLATE.md response. Do not merge. Final merge
authority is the human reviewer per README.md §Approval model.
```

## Priority classes

- P0 - blocks merge. Examples: violates `ARCHITECTURE.md §Architectural
  invariants`, `SECURITY.md §Mandatory human review`, or a default-gate item
  in `QUALITY_GATES.md`.
- P1 - should be addressed or explicitly deferred in the plan's `Decision Log`.
- P2 - nice to have; log for follow-up.

## Related

- `prompts/review.md`
- `prompts/review-architecture.md`
- `prompts/review-product.md`
- `prompts/review-quality.md`
- `prompts/review-security.md`
- `prompts/review-tdd.md`
- `docs/templates/PR_REVIEW_TEMPLATE.md`
