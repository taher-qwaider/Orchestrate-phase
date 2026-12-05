# Small-change mode

For work too small to need a plan, a task list, or subagents. It runs only in projects with a profile:
load it (step 0), because its branch rules, test policy, verify commands, formatters, and project rules
all still apply.

1. **Scope.** Restate the change in one or two lines: what changes and which files. Read those files and
   any source-of-truth document they touch. Ask only if two readings would produce different code. Do
   not ask for a roadmap.
2. **Branch.** Never work on `<profile: base branch>`. Stay on the current branch if it is not the base
   branch and the change belongs there. Otherwise create `fix/<slug>` from the base branch.
3. **Edit** in this session, with no subagents. Touch only what the change needs and match the existing
   style. For a UI change, follow `impeccable`'s design rules if it is installed.
4. **Verify.** Run the formatters on the changed files and the verify commands that cover them. Show the
   real result.
5. **Self-check.** Run `<profile: self-check skill>` (or `/simplify`) on the diff. Fix real defects and
   say what you leave alone.
6. **Commit** once, with a message that says what changed and why, and report it to the user in a few
   lines, including how to check it by hand. Do not merge or push to the base branch.

If the change turns out to need a schema change, a new screen or endpoint, a new dependency, or more than
~5 files, stop, tell the user why, and switch to full mode at step 1.

The rules in `SKILL.md` under "Rules for every phase" apply here too.
