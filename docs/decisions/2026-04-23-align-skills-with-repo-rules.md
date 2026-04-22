# Align skills/ with repo rules and adopt Harness Engineering selectively

- Date: 2026-04-23
- Status: Accepted
- Owners: repo maintainer
- Related: `AGENTS.md`, `PLANS.md`, `QUALITY_GATES.md`, `TDD_RULES.md`, `SECURITY.md`, `PRODUCT_SENSE.md`, `ARCHITECTURE.md`, `README.md`, `docs/INDEX.md`

## Context

The `skills/` folder was imported from the `superpowers` project. A review
(see session notes on 2026-04-23) found that its workflows drifted from the
repository's rule files and its templates pointed at directories that do not
exist here (`docs/superpowers/plans/...`, `docs/superpowers/specs/...`).

Separately, the talk "Agent Harness Engineering" by Ryan Lopopolo describes
five pillars for running agents well: Skills, Documentation, Linters,
Reviewer Agents, and Tests. The repo already implements the first two. The
remaining three are partially covered and worth extending.

## Decision

Keep the useful behaviors from `superpowers` but re-align every skill to the
rule files of this repository. Adopt Harness Engineering ideas that fit the
"humans steer, agents execute" model of this template.

Specifically:

1. Rule files at the repo root plus docs under `docs/` remain the single source
   of truth. Skills describe HOW; rules describe WHAT and WHY. On conflict,
   rule files win.
2. Remove the virtual namespace `superpowers:<name>` from cross-references.
   Use repo-relative paths `skills/<name>/SKILL.md` instead.
3. Replace Claude-Code-specific tools (`TodoWrite`, `Skill`, `Task`,
   `EnterPlanMode`) with their Codex equivalents documented in
   `skills/using-superpowers/references/codex-tools.md`.
4. Plans are saved under `docs/exec-plans/active/YYYY-MM-DD-<slug>.md` and
   follow the 12 required sections of `PLANS.md`. Task briefs live in
   `docs/tasks/` using `docs/templates/TASK_BRIEF_TEMPLATE.md`. Decisions live
   in `docs/decisions/` using `docs/templates/ADR_TEMPLATE.md`.
5. Approval gates are the union of `AGENTS.md`, `SECURITY.md`, and `PLANS.md`.
   The brainstorming skill does not hard-gate every change; small local fixes
   may proceed as allowed by `README.md` §Approval model.
6. TDD skill references `TDD_RULES.md` as the source of truth and
   `docs/testing/TDD_EXAMPLES.md` as fixed reference. It keeps language and
   framework as placeholders instead of hard-coding Python/pytest.
7. Branch-finishing, verification, and code-review skills read commands and
   criteria from `QUALITY_GATES.md` and `AGENTS.md §Project commands`, and use
   `docs/templates/PR_REVIEW_TEMPLATE.md` plus `prompts/review*.md`.
8. `using-git-worktrees` is recommended, not required. Worktree use is
   declared a tool, not a policy.
9. The code-review surface is split into five per-persona reviewer prompts
   under `prompts/review-*.md`, aligned with the five rule files. Each one is
   an input template a reviewer agent (or a human) uses to produce a verdict
   in the `PR_REVIEW_TEMPLATE.md` format. Final sign-off stays human.
10. Draft artifacts in `skills/systematic-debugging/` (`test-academic.md`,
    `test-pressure-*.md`, `CREATION-LOG.md`) are removed. They were
    author-side experiments, not durable project knowledge.

## What we deliberately do not copy from Harness Engineering

- No auto-merge after reviewer agents pass. `README.md §Approval model` keeps
  humans as the final gate.
- No ban on engineers editing directly. This is a Human-in-the-Loop template,
  not a fully agentic environment.
- No token-budget target. Observability of token spend can be added later if
  needed; it is not part of this decision.

## Consequences

- Skills point at real repo locations and their workflows can be executed as
  written.
- Reviewers (human or agent) have a per-persona prompt tied to a specific
  rule file, which makes verdicts easier to justify.
- The draft files under `skills/systematic-debugging/` are removed. Anyone
  who needs them can recover them from git history.
- Further work (structural lint rules, Garbage-Collection-Day retro, filling
  the `[FILL IN]` placeholders in `AGENTS.md` and `QUALITY_GATES.md`) is
  tracked in the exec-plan at
  `docs/exec-plans/active/2026-04-23-align-skills-with-repo-rules.md`.
