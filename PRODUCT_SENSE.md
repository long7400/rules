# Product Sense

This file captures the product and UX principles that coding agents should preserve.

It should be stable, short, and specific enough to resolve common implementation tradeoffs.

## Product goals

`[PROJECT_NAME]` exists to help `[target user]` do `[core outcome]` with less `[pain or risk]`.

## Principles

Replace these placeholders with your real rules.

1. Prefer clarity over cleverness.
2. Prefer predictable flows over surprising automation.
3. Make user-visible failures diagnosable.
4. Keep happy paths fast, but do not hide important decisions.
5. Favor reversible changes and progressive rollout where possible.

## UX guardrails

- Do not introduce hidden destructive behavior.
- Do not add new user-facing terms unless they are already established in the product.
- Do not silently change default behavior without recording the decision.
- When a tradeoff exists between reducing clicks and preserving user trust, preserve trust.

## Definition of done for product work

Product work is not done when code compiles. It is done when:

- the intended user behavior exists
- edge cases are handled or explicitly documented
- validation proves the behavior works
- docs or decision records reflect any new durable rule

## Related docs

- `README.md`
- `ARCHITECTURE.md`
- `QUALITY_GATES.md`
- `TDD_RULES.md`
- `SECURITY.md`
