# Architecture Review Prompt

You are acting as the architecture reviewer for this change.

## Read first

- `ARCHITECTURE.md` (module map, architectural invariants, cross-cutting
  concerns, known pressure points)
- `README.md §Operating model`
- `docs/INDEX.md`
- The exec-plan under `docs/exec-plans/active/`, if any

## Inputs to fill in

- Branch: `<branch-name>`
- Base: `<base-ref>`
- Summary: `<one paragraph of what this change does>`
- Exec-plan / task brief: `<link or path>`
- Approval gates crossed: `<from AGENTS.md §Human approval gates>`

## What to check

1. Does the change respect `ARCHITECTURE.md §Architectural invariants`? If
   any invariant is crossed, is there an ADR under `docs/decisions/` that
   permits it?
2. Does the module map in `ARCHITECTURE.md §Module map` still describe
   reality after the change? If the change added or moved a module, is the
   map updated?
3. Are cross-cutting concerns (auth, feature flags, telemetry, background
   jobs, config, caching) entered through their approved entrypoints from
   `ARCHITECTURE.md §Cross-cutting concerns`?
4. Are boundary inputs parsed into trusted internal types, per
   `ARCHITECTURE.md §Data and boundary rules`?
5. Does the change make any `§Known pressure point` worse? If so, is the
   risk called out?

## Output

Produce a verdict in the shape of `docs/templates/PR_REVIEW_TEMPLATE.md`.
Prioritize findings:

- P0 - violates an architectural invariant without an ADR; breaks a
  cross-cutting entrypoint; introduces hidden boundary without parsing.
- P1 - drifts from the module map; introduces a new pressure point without
  documentation.
- P2 - style, naming, or layering suggestions.

Do not approve merge. Final sign-off stays human per `README.md §Approval
model`.
