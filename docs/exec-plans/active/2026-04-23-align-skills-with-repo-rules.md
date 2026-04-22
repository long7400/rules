# Align skills/ with repo rules and adopt Harness Engineering selectively

This is a living document. Update `Progress`, `Open Questions`, `Decision Log`, and `Outcomes and Retrospective` as work proceeds.

## Purpose / Big Picture

After this change, agents working in this repository can follow any skill in
`skills/` without being redirected to non-existent directories, Claude-Code
specific tools, or plan formats that conflict with `PLANS.md`. Reviewers can
reach for a persona-specific reviewer prompt tied to a rule file, which makes
sign-off faster and easier to justify.

The effect on a human operator: the skill folder becomes usable as part of
the Human-in-the-Loop workflow instead of a parallel track that drifts away
from the rule files.

## Scope

In scope:

- Rewrite the skill files under `skills/` to reference real repo paths,
  repo rule files, and Codex tool equivalents.
- Remove the virtual namespace `superpowers:<name>` from skill cross-links.
- Add a glue file `skills/README.md` that maps each skill to the rule file it
  depends on.
- Add five per-persona reviewer prompts under `prompts/review-<persona>.md`.
- Remove draft artifacts in `skills/systematic-debugging/` that are clearly
  author-side experiments.
- Record the decision in `docs/decisions/2026-04-23-align-skills-with-repo-rules.md`.

Out of scope:

- Filling the `[FILL IN]` placeholders in `AGENTS.md`, `QUALITY_GATES.md`, and
  `ARCHITECTURE.md`. Those are project-specific and require the human owner.
- Adding custom lint rules, structural tests, or a CI reviewer-agent pipeline.
  These are Harness Engineering pillars #3 and #4; they are follow-ups.
- Running or wiring any agent orchestration (spawn_agent, CI hooks).

## Progress

- [x] 2026-04-23 - Reviewed skills/ against rule files and captured mismatches.
- [x] 2026-04-23 - Captured Harness Engineering report and adoption posture.
- [x] 2026-04-23 - Created ADR `2026-04-23-align-skills-with-repo-rules.md`.
- [x] 2026-04-23 - Created this exec-plan.
- [ ] Rewrite skill files (using-superpowers, writing-plans, executing-plans,
      brainstorming, test-driven-development, subagent-driven-development,
      finishing-a-development-branch, requesting-code-review,
      receiving-code-review, verification-before-completion,
      using-git-worktrees).
- [ ] Add `skills/README.md` glue file.
- [ ] Add `prompts/review-architecture.md`, `review-product.md`,
      `review-quality.md`, `review-security.md`, `review-tdd.md`.
- [ ] Remove draft artifacts under `skills/systematic-debugging/`.
- [ ] Update `docs/INDEX.md`.
- [ ] Push branch `chore/align-skills-with-repo-rules` to origin.

## Open Questions

- Should `skills/writing-skills/` and `skills/dispatching-parallel-agents/`
  stay in the repo? For now: keep, but they are out of the rewrite scope of
  this plan.
- Should we add a per-project structural lint file (`docs/quality/LINT_RULES.md`)
  in a follow-up plan? Noted for a later Harness rollout, not this one.

## Decision Log

- Decision: skills describe HOW; rule files describe WHAT/WHY. On conflict the
  rule files win.
  Rationale: aligns with `README.md` §Operating model and `AGENTS.md`.
  Date/Author: 2026-04-23 / repo maintainer.

- Decision: remove `superpowers:<name>` namespace references.
  Rationale: the repo has no such namespace, links do not resolve.
  Date/Author: 2026-04-23 / repo maintainer.

- Decision: `using-git-worktrees` moves from required to recommended.
  Rationale: neither `README.md` nor `AGENTS.md` require worktrees, and
  `README.md §Approval model` explicitly allows small local fixes to proceed.
  Date/Author: 2026-04-23 / repo maintainer.

- Decision: five reviewer prompts under `prompts/review-<persona>.md`, one per
  rule file, do not replace human sign-off.
  Rationale: Harness Engineering pillar #4, but `README.md §Approval model`
  keeps humans as the final gate.
  Date/Author: 2026-04-23 / repo maintainer.

## Context and Orientation

Affected areas of the repository:

- `skills/*/SKILL.md` — workflow descriptions imported from superpowers.
- `skills/systematic-debugging/` — has draft files that are not referenced
  elsewhere.
- `prompts/review.md` — existing single reviewer prompt. It remains as a
  generic entry point and is complemented by five persona-specific prompts.
- `docs/INDEX.md` — documentation map; needs entries for the new prompts and
  `skills/README.md`.
- `docs/decisions/` and `docs/exec-plans/active/` — this change is recorded
  there.

Boundaries respected:

- `ARCHITECTURE.md` is not touched. It stays a short, stable codemap file.
- `SECURITY.md` is not touched. Skills point back to it for approval gates.
- `TDD_RULES.md` and `docs/testing/TDD_EXAMPLES.md` are not modified. The TDD
  skill references them as the source of truth.

## Plan of Work

1. Commit the baseline import of `skills/` as its own commit (already done)
   so the alignment diff stays readable.
2. Write the ADR (`docs/decisions/2026-04-23-align-skills-with-repo-rules.md`)
   and this exec-plan.
3. Rewrite each skill file listed in `Scope`. Each rewrite:
   - Opens with "read this first" block that lists the rule files relevant to
     the skill.
   - Replaces superpowers paths and namespace with repo paths.
   - Replaces Claude-Code tool names with Codex equivalents referenced to
     `skills/using-superpowers/references/codex-tools.md`.
   - Aligns approval gates with `AGENTS.md` + `SECURITY.md` + `PLANS.md`.
4. Add `skills/README.md` as a table mapping skill → rule file → reviewer
   prompt, with a short priority note.
5. Add `prompts/review-architecture.md`, `review-product.md`,
   `review-quality.md`, `review-security.md`, and `review-tdd.md` as
   per-persona reviewer prompts. Each uses `PR_REVIEW_TEMPLATE.md` as output
   format.
6. Remove draft files in `skills/systematic-debugging/`:
   `CREATION-LOG.md`, `test-academic.md`, `test-pressure-1.md`,
   `test-pressure-2.md`, `test-pressure-3.md`.
7. Update `docs/INDEX.md` with links to `skills/README.md` and the new
   `prompts/review-*.md` files.
8. Commit the alignment changes separately from the baseline import.
9. Push branch `chore/align-skills-with-repo-rules` to `origin`.

## Validation and Acceptance

- `git grep` for `docs/superpowers/` returns no hits in `skills/`.
- `git grep` for `superpowers:` in `skills/` is either absent or only appears
  inside explanations that say the namespace is not used in this repo.
- Each rewritten `SKILL.md` names at least one rule file from `{AGENTS.md,
  ARCHITECTURE.md, PRODUCT_SENSE.md, QUALITY_GATES.md, TDD_RULES.md,
  SECURITY.md, PLANS.md}`.
- `prompts/review-*.md` exist and each one references its rule file.
- `skills/README.md` exists and lists every skill in the folder.
- `docs/INDEX.md` lists the new prompts and `skills/README.md`.
- `git log` shows two commits on the branch: the baseline import and the
  alignment change.
- `git push -u origin chore/align-skills-with-repo-rules` succeeds.

## Risks and Rollback

- Risk: skill rewrites drop a behavior the maintainer actually wanted. Mitigation:
  baseline import commit preserves the pre-alignment version; anyone can
  `git show <baseline-sha> -- skills/<name>/SKILL.md` to recover it.
- Risk: removal of draft files in `skills/systematic-debugging/` loses an idea.
  Mitigation: files stay in git history on the baseline commit.
- Rollback: revert the alignment commit; the baseline import commit remains.

## Approvals

- Requires human approval before implementation: no (scope is docs-only).
- Requires human approval before merge: yes (branch is pushed; merge decision
  stays with the human maintainer per `README.md §Approval model`).
- Human-owned decisions: whether to fill the `[FILL IN]` placeholders in
  `AGENTS.md`, `QUALITY_GATES.md`, and `ARCHITECTURE.md`; whether to adopt
  Harness Engineering pillars #3 (custom lint) and #4 (reviewer-agent CI) in a
  follow-up plan.

## Outcomes and Retrospective

To be completed when the branch is merged.
