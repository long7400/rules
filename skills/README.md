# Skills Map

Skills describe HOW to do recurring agent work. The rule files at the repo
root plus docs under `docs/` describe WHAT is allowed and WHY.

On conflict, rule files win. See `skills/using-superpowers/SKILL.md` for the
priority order.

## How to use this folder

1. Read `skills/using-superpowers/SKILL.md` first.
2. Look up the skill you need in the table below.
3. Read its `SKILL.md`. Follow the rule files it points at.

## Skill-to-rule mapping

| Skill | Primary rule files | Reviewer prompt (if applicable) |
|---|---|---|
| `brainstorming` | `README.md §Approval model`, `PRODUCT_SENSE.md`, `ARCHITECTURE.md`, `SECURITY.md` | - |
| `writing-plans` | `PLANS.md`, `docs/templates/EXEC_PLAN_TEMPLATE.md` | - |
| `executing-plans` | `PLANS.md`, `AGENTS.md §Human approval gates`, `QUALITY_GATES.md`, `SECURITY.md` | - |
| `subagent-driven-development` | `PLANS.md`, `AGENTS.md`, `SECURITY.md`, `references/codex-tools.md` | `prompts/review-*.md` |
| `test-driven-development` | `TDD_RULES.md`, `docs/testing/TDD_EXAMPLES.md`, `QUALITY_GATES.md` | `prompts/review-tdd.md` |
| `finishing-a-development-branch` | `QUALITY_GATES.md`, `AGENTS.md §Project commands`, `docs/templates/PR_REVIEW_TEMPLATE.md` | `prompts/review.md` |
| `requesting-code-review` | `QUALITY_GATES.md §Review expectations`, `docs/templates/PR_REVIEW_TEMPLATE.md` | all `prompts/review-*.md` |
| `receiving-code-review` | `QUALITY_GATES.md §Review expectations`, `ARCHITECTURE.md`, `PRODUCT_SENSE.md`, `SECURITY.md` | - |
| `verification-before-completion` | `QUALITY_GATES.md §Default gate`, `AGENTS.md §Task completion checklist`, `TDD_RULES.md` | - |
| `systematic-debugging` | `ARCHITECTURE.md §Known pressure points`, `QUALITY_GATES.md` | - |
| `using-git-worktrees` | `README.md §Daily workflow` (recommended, not required) | - |
| `using-superpowers` | `AGENTS.md`, `README.md`, this file | - |
| `writing-skills` | internal; see the skill's own SKILL.md | - |
| `dispatching-parallel-agents` | `references/codex-tools.md` | - |

## Priority order (restated)

1. Human instructions (direct message, active task brief, active exec-plan)
2. Repo rule files: `AGENTS.md`, `README.md`, `ARCHITECTURE.md`,
   `PRODUCT_SENSE.md`, `QUALITY_GATES.md`, `TDD_RULES.md`, `SECURITY.md`,
   `PLANS.md`
3. Skills under `skills/<name>/SKILL.md`
4. Default model behavior

## Notes on provenance

Skills in this folder were originally borrowed from the `superpowers` project
and rewritten to align with the rule files of this Codex Human-in-the-Loop
Template. The alignment is recorded in
`docs/decisions/2026-04-23-align-skills-with-repo-rules.md` and tracked by
`docs/exec-plans/active/2026-04-23-align-skills-with-repo-rules.md`.

The virtual namespace `superpowers:<name>` is not used in this repo. Use
`skills/<name>/SKILL.md` instead.
