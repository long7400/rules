---
name: using-git-worktrees
description: Use when running parallel subagents, long-running plans, or working in a Codex sandbox that benefits from an isolated workspace. Worktrees are recommended, not required.
---

# Using Git Worktrees

## Policy in this repo

Worktrees are a tool, not a policy. `README.md §Daily workflow` and
`AGENTS.md` do not require worktrees. `README.md §Approval model` explicitly
permits small local fixes to proceed directly.

Use a worktree when one of these applies:

- You will dispatch parallel subagents on the same repo and want their writes
  isolated.
- A plan spans multiple sessions and you want a dedicated branch directory.
- The Codex sandbox otherwise leaves you in a detached HEAD or blocks branch
  operations.

Skip worktrees for small local fixes, doc edits, and test additions.

## Detect before you create

Follow `skills/using-superpowers/references/codex-tools.md §Environment Detection`:

```
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → you are already in a linked worktree. Do not
  create another one.
- `BRANCH` empty → detached HEAD. A worktree cannot rescue a sandbox that
  forbids branch operations; hand off to the user's local checkout instead.

## Typical flow

```
git worktree add ../<repo>-<slug> -b <branch-name>
cd ../<repo>-<slug>
# ...work, commit...
git push -u origin <branch-name>
# when done:
cd -
git worktree remove ../<repo>-<slug>
```

Adjust paths to whatever your sandbox permits.

## Caveats

- Worktrees share the main repo's object store. Destructive operations in
  one worktree affect the whole repo.
- Some tooling (IDE indexers, secret scanners) does not follow worktree
  links. Re-run setup in the worktree if needed.
- When the sandbox is read-only outside the main checkout, skip worktrees.

## Related

- `skills/executing-plans/SKILL.md`
- `skills/subagent-driven-development/SKILL.md`
- `skills/finishing-a-development-branch/SKILL.md`
- `skills/using-superpowers/references/codex-tools.md`
