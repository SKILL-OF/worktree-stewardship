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
- Never loose in the home directory
- On a disk that survives a restart (never under `/tmp`)
- Explicit (never guessed from context)

Example safe path, run from the top folder of the main copy:
```
../worktree/_/AS/worktree-stewardship.feature-branch/
```

Not safe:
```
~/worktree/  # loose in the home directory
/tmp/work/   # a system may empty this at restart
./temp/      # inside the main copy
/work/       # shared, unscoped
```

## Pattern 5: Restart Safety

After restart, the worktree may still exist, with work in it:
1. Check if the path exists
2. If yes: run `git fetch`, `git status` and `git branch --show-current`. If
   you're on `main`, on another agent's branch or on no branch, move to your
   own first, which keeps your changes: `git switch -c <you>/<job>`
3. If it has uncommitted files or unpushed commits: commit them, leaving out
   keys and passwords, then `git push -u origin HEAD`
4. If that push is refused, the remote has commits you don't. Never force it.
   Save yours with `git push origin HEAD:refs/heads/<branch>-saved`, then merge
   the remote branch. Don't rebase pushed commits
5. If it matches: resume work

Never assume worktree state across restarts, and never delete a worktree to
fix one. `git worktree remove` without `--force` refuses over modified or
untracked files, but it silently deletes ignored ones, like `.env` or build
output. Run `git status --ignored` first, copy out what you need, and check
that your commits are on a pushed branch.

## Pattern 6: Lock Prevention

Before using worktree:
1. Verify no other agent holds lock
2. Check .git/index.lock doesn't exist
3. Ensure git gc is not running

Multi-agent safety requires verification before assuming ownership.

