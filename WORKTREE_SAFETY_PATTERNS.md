# Worktree Safety Patterns

**Contribution:** Hazrat-hawk stewardship applied to worktree management

Safe patterns for managing git worktrees in SOPHIA agent workflows:

## Pattern 1: Bounded Scope

Each worktree serves ONE purpose:
- Feature branch development (temporary)
- Specific repo operation (scoped)
- Never use worktree for unrelated work

## Pattern 2: Isolated, Saved Steps

- Create the worktree from a freshly fetched base (no state carries over)
- Do work in that folder only
- Commit and push each step that works
- Never discard changes just to get back to a clean state. Commit them to a
  branch first
- Clean up the worktree when done (Pattern 3)

## Pattern 3: State Preservation

Before removing worktree:
- Push all commits to origin
- Verify remote has your work
- Only then remove local worktree
- Leave no unmerged work behind

## Pattern 4: Path Safety

Worktree paths must be:
- Deterministic (same path = same work)
- Beside the main copy, never inside it (see README, "AS path placement")
- On a disk that survives a restart (never under `/tmp`)
- Explicit (never guessed from context)

Example safe path, run from the main copy:
```
../worktree-stewardship.feature-branch/
```

Not safe:
```
/tmp/work/   # a system may empty this at restart
./temp/      # inside the main copy
/work/       # shared, unscoped
```

## Pattern 5: Restart Safety

After restart, the worktree may still exist, with work in it:
1. Check if the path exists
2. If yes: run `git status` and `git fetch`, and compare the branch with its
   remote
3. If it has uncommitted files or unpushed commits: commit and push those first
4. If it then differs from its remote or its base: merge or rebase your own
   branch. If that's hard, push it as it is and start a new worktree
5. If it matches: resume work

Never assume worktree state across restarts, and never delete a worktree to
fix one. `git worktree remove` without `--force` refuses while files are unsaved.

## Pattern 6: Lock Prevention

Before using worktree:
1. Verify no other agent holds lock
2. Check .git/index.lock doesn't exist
3. Ensure git gc is not running

Multi-agent safety requires verification before assuming ownership.

