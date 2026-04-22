---
name: using-superpowers
description: Entrypoint for skills in this repo. Read this first; it explains the priority order, how skills relate to rule files, and how to map Claude-Code-style tool names to Codex equivalents.
---

# Using Skills in This Repository

This repository is the **Codex Human-in-the-Loop Template**. Skills are
borrowed from the `superpowers` project and adapted to fit this template.

Skills describe HOW to do recurring work. The rule files at the repo root
(and the docs under `docs/`) describe WHAT is allowed and WHY. On conflict,
the rule files win.

## Priority order

Use this order whenever two sources disagree:

1. Human instructions (direct message, active task brief, active exec-plan).
2. Repo rule files: `AGENTS.md`, `README.md`, `ARCHITECTURE.md`,
   `PRODUCT_SENSE.md`, `QUALITY_GATES.md`, `TDD_RULES.md`, `SECURITY.md`,
   `PLANS.md`.
3. Skills under `skills/<name>/SKILL.md`.
4. Default model behavior.

If a skill says "always do X" and a rule file says "do not do X", follow the
rule file.

## Read first, every session

At the start of any non-trivial task:

1. `AGENTS.md` (map, approval gates, project commands)
2. `ARCHITECTURE.md` (module map, invariants)
3. `PRODUCT_SENSE.md` (principles, UX guardrails)
4. `QUALITY_GATES.md` (what must pass before review or merge)
5. `TDD_RULES.md` (test discipline)
6. `SECURITY.md` (mandatory human review)
7. `docs/INDEX.md` (where the rest of the knowledge lives)
8. The active task brief in `docs/tasks/` or the active plan in
   `docs/exec-plans/active/`, if one exists.

`prompts/kickoff.md`, `prompts/review.md`, and `prompts/followup.md` already
encode this read order. Skills build on top of it; they do not replace it.

## How to invoke a skill

Read `skills/<name>/SKILL.md` directly and follow it. There is no special
loader in this repo. When a skill references another skill, it uses the repo
path `skills/<other-name>/SKILL.md`.

Skills in this repo do not use the virtual namespace `superpowers:<name>`. If
you encounter that spelling in a third-party snippet, translate it to
`skills/<name>/SKILL.md`.

## Platform tool mapping

Skills were first written for Claude Code. Codex tool equivalents are listed
in `skills/using-superpowers/references/codex-tools.md`. Common swaps:

| Claude-Code tool | Codex equivalent |
|------------------|------------------|
| `TodoWrite`      | `update_plan`    |
| `Task` (subagent dispatch) | `spawn_agent` (requires `multi_agent = true`) |
| `Skill` tool     | Read `skills/<name>/SKILL.md` directly |
| `Read` / `Write` / `Edit` / `Bash` | Your native file and shell tools |

If a skill describes a workflow that depends on multi-agent dispatch and your
Codex config does not enable it, do the work inline and note the degradation
in the plan's `Decision Log`.

## When a plan is required

Follow `PLANS.md`. An exec-plan is required for cross-cutting, multi-session,
or risky work. Small local fixes, test additions, and low-risk refactors can
proceed without a plan, as stated in `README.md §Approval model`.

## Approval gates

Pause and ask a human before touching any of the items listed in:

- `AGENTS.md §Human approval gates`
- `SECURITY.md §Mandatory human review`
- `PLANS.md §When to stop and get approval`

These three lists are the authoritative approval surface. Skills do not
invent new gates and do not weaken existing ones.

## How skills relate to Harness Engineering

This repo adopts parts of the Harness Engineering model:

- Pillar 1 (Skills): this folder.
- Pillar 2 (Documentation per persona): the rule files at the repo root.
- Pillar 3 (Linters): out of scope today; tracked as a follow-up.
- Pillar 4 (Reviewer agents per persona): see `prompts/review-*.md`.
- Pillar 5 (Tests): `TDD_RULES.md`, `QUALITY_GATES.md`,
  `docs/testing/TDD_EXAMPLES.md`.

The part of Harness Engineering this repo does **not** adopt: auto-merge
after reviewer agents pass. Humans stay the final gate per
`README.md §Approval model`.

## Related

- `skills/README.md` - map of each skill to its rule file and reviewer prompt.
- `skills/using-superpowers/references/codex-tools.md`
- `skills/using-superpowers/references/copilot-tools.md`
- `skills/using-superpowers/references/gemini-tools.md`
