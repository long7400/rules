# AGENTS.md

This file is the entrypoint for coding agents working in `[PROJECT_NAME]`.

It is intentionally short. Treat it as a map to the repository's source of truth, not the source of truth itself.

## Operating model

- Humans steer scope, priorities, and risk.
- Codex executes research, implementation, testing, and documentation updates.
- If a task is ambiguous, clarify through repository docs first, then ask the human only if risk remains.
- If a task is cross-cutting, long-running, or risky, create or update an execution plan before implementing.

## Read order

For every non-trivial task, read these in order:

1. `README.md`
2. `ARCHITECTURE.md`
3. `PRODUCT_SENSE.md`
4. `QUALITY_GATES.md`
5. `TDD_RULES.md`
6. `SECURITY.md`
7. Relevant docs under `docs/`

If there is an active brief or plan for the task, read that before editing code.

## When a plan is required

Create or update an execution plan when work involves any of the following:

- more than one subsystem
- a new feature with unknown implementation details
- schema or API contract changes
- refactors that touch many files
- migrations, reliability work, or security-sensitive changes
- anything expected to take more than one focused coding session

The plan format and rules live in `PLANS.md`.

## Human approval gates

Pause and ask for human approval before making changes to:

- auth, permissions, secrets, or security boundaries
- production infra, deployment, or CI policy
- data migrations that are destructive or hard to reverse
- public interfaces or external contracts
- architecture changes that conflict with `ARCHITECTURE.md`
- product behavior that conflicts with `PRODUCT_SENSE.md`

## Repo knowledge rules

- Durable decisions belong in versioned docs, not only in chat.
- If you discover a missing rule that shaped the implementation, update the relevant doc before finishing.
- Prefer modifying an existing source-of-truth doc over creating a duplicate explanation.
- Keep docs aligned with observed code behavior.

## Code and validation rules

- Respect the boundaries described in `ARCHITECTURE.md`.
- Parse and normalize data at boundaries instead of spreading ad-hoc validation through the codebase.
- Prefer explicit types, names, and small well-scoped files over generic catch-all helpers.
- Run the smallest high-signal checks first, then broader checks when warranted.
- Do not claim completion without listing the checks you actually ran.

## Task completion checklist

Before finishing a task:

1. Update code.
2. Update or create tests.
3. Update relevant docs or plans.
4. Run relevant validation commands.
5. Note remaining risks, follow-ups, or approval needs.

## Project commands

Replace these placeholders with real commands:

- Install deps: `[FILL IN]`
- Start dev environment: `[FILL IN]`
- Run unit tests: `[FILL IN]`
- Run integration tests: `[FILL IN]`
- Run lint/typecheck/format checks: `[FILL IN]`
- Run full pre-merge checks: `[FILL IN]`

## Directory map

- `src/` or equivalent: product code
- `tests/` or equivalent: automated checks
- `docs/tasks/`: task briefs and lightweight task notes
- `docs/exec-plans/`: living execution plans
- `docs/decisions/`: durable design decisions
- `prompts/`: reusable prompt starters for Codex

## If you are unsure

Do the smallest safe thing that increases clarity:

- read the nearest relevant docs
- inspect the real code path
- write or update the plan
- ask for approval only when the risk is genuinely human-owned
