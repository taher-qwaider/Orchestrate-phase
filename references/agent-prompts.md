# Subagent prompts

Subagents start with no knowledge of this conversation, so each prompt must carry everything the agent
needs. Use `subagent_type: "general-purpose"` and pass the chosen model as `model`, unless the user named a
different agent type. Fill in every `<placeholder>` from the profile and the conversation; never send a
prompt with a placeholder left in it. A line marked `[only if …]` is kept (without the marker) when its
condition holds and deleted otherwise.

## Planner

```
Write the plan for <project name> phase <NN — name>. Write the plan only; change no code and commit nothing.

Read first:
- .claude/implement-phase.md (the project profile) and every conventions file it names
- This phase's entry in <the roadmap the user chose>
- The parts of <source-of-truth docs> this phase touches
- These specification sources and the code that consumes them: <paths>
- The previous phase's plan, for format and conventions: <path, or "none — this is the first phase">

Decisions the user has already made (do not reopen them):
<clarify questions and answers>

Write the plan to <phase folder>/plan.md, containing:
- Goal: one paragraph on what the user can do when this phase ships
- The decisions above, and anything deliberately excluded with the reason and the phase that picks it up
- Corrections needed in the source-of-truth docs (apply them to those documents, and list them in the plan)
- Interfaces first: the data shapes each screen, endpoint, or consumer expects, because the implementation
  conforms to its consumers
- Every data/schema change, matching the source-of-truth docs
- Each new unit of code (model, module, handler, component) with its caller; a unit with no caller is
  speculative, so leave it out
- Authorization and validation this phase enforces
- Fixtures or seed data, and what they reproduce
- What existing code, mocks, or files this phase replaces and deletes
- How the user will check it by hand
<extra plan sections from the profile, if any>

Plan the smallest implementation that makes this phase work. Do not add anything it does not use.
If you find a decision the user must make, list it under "Open questions" in the plan; do not guess.

Report back: the plan's path, its size (files, tables, screens/endpoints), and any open questions.
```

## Implementer

One per batch. The same text is the subagent prompt or, when the batch is delegated to a CLI (Codex,
Claude Code, …), the brief passed to that delegate skill's relay. A delegated CLI sees nothing else, so the
brief must stand alone.

```
Implement batch <N> of <project name> phase <NN — name>, and only that batch. You are on branch <branch>.
Do not commit or push; the orchestrator verifies and commits.

Read first:
- <phase folder>/tasks.md (batch <N> is your brief)
- <phase folder>/plan.md
- .claude/implement-phase.md (the project profile) and every conventions file it names

Earlier batches already landed: <one-line summary, or "none">.

Rules:
- Keep code minimal. Write the fewest lines that complete the batch's tasks, with no speculative field,
  relation, abstraction, config flag, or error handling for impossible cases.
- Touch only what the batch names, and match the existing style. If you notice other problems, report them
  and leave them alone.
- Search for an existing helper or component before writing a new one.
- Follow coding best practice: the framework's conventions, clear names, small single-purpose functions,
  no duplicated logic, validated input, authorization on every action, parameterized queries, escaped
  output, no secrets in code, no N+1 queries. When this conflicts with minimal code, take the simpler
  correct option.
- Test policy: <from profile>. Install no packages.
- Run these formatters/linters on the files you change: <from profile>.
- Run the batch's verify step.
[only if this batch runs in parallel] - You are working in the git worktree at <worktree path>, on branch
  <batch branch>. Edit files only inside it. Other batches are being written at the same time, so touch
  nothing outside your batch's files. Skip the verify step if it cannot run here (missing `.env`,
  dependencies, or database); the orchestrator verifies after merging.
[only if this is a ui batch and impeccable is installed] - This batch builds UI. If the `impeccable` skill is
  available to you, load it and follow its setup and craft floor before editing UI files. Otherwise read
  the project's DESIGN.md and PRODUCT.md, if they exist, and match the existing screens.

If the plan turns out to be wrong or incomplete, stop and report it. Do not redesign it yourself.

Report back: files changed, the verify result with its real output, and anything you skipped or noticed.
```

## Reviewer

```
Review <project name> phase <NN — name> on branch <branch>. Report findings only. Do not edit any file, and
do not commit.

Read first:
- <phase folder>/plan.md and tasks.md
- .claude/implement-phase.md (the project profile) and every conventions file it names
- The diff: git diff <base branch>...HEAD

Check for:
- Correctness bugs, including authorization and data-isolation gaps (can one user or tenant reach another's data?)
- Drift from the plan or from the source-of-truth docs
- Interfaces that do not match what their consumers read
- Missing fixtures, leftover files the phase was meant to replace, or skipped project conventions
- Code the phase does not need
- Security and performance gaps: missing validation, injection or unescaped output, secrets in code,
  N+1 queries or unbounded loads
<extra review checks from the profile, if any>
[only if the phase changed UI files and impeccable is installed] - If the `impeccable` skill is available to
  you, run its `audit` on the screens this phase changed and include its findings. Do not apply its fixes.

Code quality (naming, function size, duplication, dead code) is checked separately after you; skip it.

For each finding give: severity, file:line, what goes wrong, and a concrete scenario that triggers it. Rank
the most severe first. Leave out style preferences and anything you could not confirm by reading the code. If
you find nothing real, say so.
```
