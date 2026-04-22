# Architecture Map

This file should stay short and stable.

Its job is to answer two questions quickly:

- Where does the code that does X live?
- What architectural boundaries must not be crossed?

Do not turn this into a full implementation manual. Keep deeper design details in focused docs under `docs/`.

## System overview

`[PROJECT_NAME]` is a `[one-sentence description of the product or system]`.

The main user-facing capabilities are:

- `[capability 1]`
- `[capability 2]`
- `[capability 3]`

## Module map

Replace this section with the real codemap.

- `src/app/` or equivalent: application entrypoints and runtime wiring
- `src/domain/`: business rules and domain models
- `src/data/`: persistence, external APIs, and data adapters
- `src/ui/`: UI, handlers, routes, or presentation layer
- `src/lib/`: shared utilities that are safe to reuse broadly
- `tests/`: automated checks

For each real module, explain:

- what it owns
- what it may depend on
- what must not depend on it

## Architectural invariants

Replace this with repo-specific rules. Examples:

- Domain logic must not import UI code.
- Data access must be isolated behind explicit repositories or adapters.
- Side effects must enter through runtime or service boundaries.
- Boundary inputs must be parsed into trusted internal types before use.
- Logging must use the shared structured logger, not ad-hoc console output.

## Cross-cutting concerns

Document the approved entrypoints for concerns that touch many parts of the system.

Typical examples:

- auth and permissions
- feature flags
- telemetry and observability
- background jobs
- configuration loading
- caching

For each one, name the owning module or file.

## Data and boundary rules

Capture the high-level rule here, then link to deeper docs if needed.

Suggested default:

- External input is untrusted until parsed.
- Internal code should work with trusted types, not loose dictionaries or guessed shapes.
- Database and API contracts should be represented explicitly in code.

## Known pressure points

List the areas where changes are easy to get wrong.

- `[example: billing workflow crosses API, data, and background jobs]`
- `[example: onboarding UI depends on experiment flags and analytics events]`

## Related docs

- `README.md`
- `PRODUCT_SENSE.md`
- `QUALITY_GATES.md`
- `TDD_RULES.md`
- `SECURITY.md`
- `docs/INDEX.md`
