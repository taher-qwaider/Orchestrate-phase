# Resuming a phase

Load the profile (step 0) first. Then work out where the phase stands from its folder and the branch:

| State | Resume at |
|---|---|
| No phase folder or no `plan.md` | step 1 |
| `plan.md` exists but is not committed | step 3 |
| `plan.md` committed, no `tasks.md` | step 4 |
| `tasks.md` exists but some batches have no **Implementer** | step 4, assigning implementers for those batches |
| `git worktree list` shows `<phase branch>-batch-<N>` worktrees | step 5, "Parallel batches": commit what is finished there, then cherry-pick and verify in batch order |
| Unticked batches in `tasks.md` | step 5, at the first unticked batch (check the working tree for half-done work first) |
| All batches ticked, no `summary.md` | ask whether the review ran; then step 6 or 7 |
| `summary.md` exists | done; tell the user the branch is waiting to be merged |

Implementer assignments in `tasks.md` carry over to the resumed session; do not ask for them again unless
the user wants to change one or the assigned CLI is no longer installed.
