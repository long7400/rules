# Documentation Index

This directory holds the repository's durable knowledge.

Agents should treat these docs as the source of truth after `AGENTS.md` points them here.

## Start here

- `../README.md`
- `../ARCHITECTURE.md`
- `../PRODUCT_SENSE.md`
- `../QUALITY_GATES.md`
- `../TDD_RULES.md`
- `../SECURITY.md`

## Testing

- `testing/TDD_EXAMPLES.md`: concrete examples for TDD rules

## Workflows

- `workflows/HUMAN_IN_THE_LOOP.md`: the normal user + Codex delivery loop
- `workflows/REVIEW_LOOP.md`: how to review agent-produced changes
- `workflows/SESSION_START.md`: how to begin a new task cleanly

## Templates

- `templates/TASK_BRIEF_TEMPLATE.md`: short task brief for most work
- `templates/EXEC_PLAN_TEMPLATE.md`: living execution plan for larger work
- `templates/ADR_TEMPLATE.md`: architecture or design decision record
- `templates/PR_REVIEW_TEMPLATE.md`: review checklist and findings format
- `templates/RETRO_TEMPLATE.md`: short retrospective after larger work

## Working areas

- `tasks/`: active task briefs and small task notes
- `exec-plans/active/`: plans in progress
- `exec-plans/completed/`: finished plans
- `decisions/`: durable decisions worth preserving

## Skills and reviewer prompts

- `../skills/README.md`: map of each skill to its rule file
- `../skills/using-superpowers/SKILL.md`: entrypoint, priority order, tool mapping
- `../prompts/kickoff.md`, `../prompts/followup.md`, `../prompts/review.md`: copy-paste prompts
- `../prompts/review-architecture.md`: reviewer prompt bound to `ARCHITECTURE.md`
- `../prompts/review-product.md`: reviewer prompt bound to `PRODUCT_SENSE.md`
- `../prompts/review-quality.md`: reviewer prompt bound to `QUALITY_GATES.md`
- `../prompts/review-security.md`: reviewer prompt bound to `SECURITY.md`
- `../prompts/review-tdd.md`: reviewer prompt bound to `TDD_RULES.md`

## Rules for docs

- Prefer updating an existing source-of-truth doc over creating a duplicate.
- Keep docs versioned and repository-local.
- If a design discussion in chat changes future work, capture it in a doc.
- If a doc stops matching real code behavior, fix the doc or fix the code.
