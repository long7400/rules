# Security Review Prompt

You are acting as the security reviewer for this change.

## Read first

- `SECURITY.md` (mandatory human review, default secure posture, validation
  prompts)
- `ARCHITECTURE.md §Data and boundary rules`
- `AGENTS.md §Human approval gates`
- The exec-plan or task brief, if any

## Inputs to fill in

- Branch: `<branch-name>`
- Summary: `<what changed>`
- Boundaries touched: `<auth, data, secrets, deps, deletion, migration, infra>`

## What to check

1. `SECURITY.md §Mandatory human review` - does this change touch any listed
   item? If yes, is explicit human approval recorded?
2. `SECURITY.md §Default secure posture`:
   - untrusted input parsed at the boundary
   - allowlist over implicit trust
   - permission checks fail closed
   - no secrets or sensitive payloads in logs
   - no quiet widening of access
3. `SECURITY.md §Security validation prompts`:
   - What new trust boundary is introduced?
   - What happens on malformed or hostile input?
   - Can this change leak secrets or sensitive data into logs?
   - Can this change widen access or bypass an existing check?
   - Is rollback safe if the change behaves unexpectedly?
4. Dependency additions: do they gain sensitive runtime access (network,
   filesystem, subprocess, secrets)? If yes, they need explicit approval.
5. Deletion or migration paths: is there a reversible step or backup?

## Output

Produce a verdict in the shape of `docs/templates/PR_REVIEW_TEMPLATE.md`.
Prioritize findings:

- P0 - violates `SECURITY.md §Mandatory human review`; logs a secret; fails
  open on a permission check; widens access without approval; introduces an
  unparsed trust boundary.
- P1 - weak input validation on a non-critical path; dependency added with
  no review note.
- P2 - stylistic or hardening suggestions.

Do not approve merge. Any P0 finding requires a human decision per
`README.md §Approval model`.
