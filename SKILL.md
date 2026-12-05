---
name: orchestrate-phase
description: Builds a project one roadmap phase at a time with guardrails - clarify, plan, user approval, batched tasks, each batch implemented by a delegated CLI (Codex, Claude Code, ...) or a subagent and verified, an independent review, then a self-check. Use whenever the user names or numbers a phase ("phase 03", "the checkout phase", "next phase", "continue the build"), or asks to plan, re-plan, resume, or check the state of a phase, even if they never mention planning or review. Also has a light small-change mode for quick fixes and tweaks, used only in projects that have a `.claude/implement-phase.md` profile. Not for questions or work with no code change.
---

# Orchestrate a phase

This skill turns a feature roadmap into shipped code one phase at a time. The guardrails are a written
plan the user approves, small batches that each get verified, a review by an agent with no stake in the
code, and a final self-check. The workflow is the same in every project; everything specific to one
project lives in that project's **profile**.

## Pick the mode

| Mode | Use when |
|---|---|
| **Full phase** (steps 1–7 below) | A roadmap phase, a new feature, a schema change, a new screen or endpoint, or anything touching more than ~5 files |
| **Small change** (`references/small-change.md`) | A tweak, quick fix, or one-off bug fix: a few files, no schema change, no new screen, no new dependency. **Only when the project has a profile**; without one, make the change normally, outside this skill. |

If the user's words leave it unclear, ask (see "Asking the user") with your recommendation first.

To resume a phase or report where one stands, read `references/resume.md`.

## Asking the user

Ask every question through the `AskUserQuestion` tool, recommended option first and marked
"(Recommended)". It takes at most 4 questions per call and 4 options per question; split longer sets
over several calls. If the tool is not available (another agent, a non-interactive run), ask the same
questions as a numbered plain-text list with the recommendation first, then stop and wait for the answer.

## Finding other skills

This skill calls on sibling skills (`delegate-setup`, `*-delegate`, `impeccable`, the self-check skill).
Look for `<name>/SKILL.md` in, in order: `<repo>/.claude/skills/`, `~/.claude/skills/`,
`~/.agents/skills/`. Call that folder `<skills>`. Load a found skill with the `Skill` tool, or by reading
its `SKILL.md` if that tool is not available. A skill that is not found is treated as not installed.

## 0. Load the project profile

Read `.claude/implement-phase.md` at the project root before anything else. It names the roadmaps, the
source-of-truth documents, the specification sources, the verify commands, the formatters, the branch
rules, the test policy, and any longer conventions file. Every `<profile: …>` reference below means
"the value from that file".

If the profile is missing, stop and create it with the user: copy
`references/profile-template.md`, fill in what you can learn from the repo (stack, formatters, default
branch, existing docs), and ask only for what the repo cannot tell you. Commit it before planning the
first phase, because every later session and every subagent depends on it.

Read `references/agent-prompts.md` before spawning any subagent.

## The steps

Run them in order, and never jump ahead to implementation.

| # | Step | Who | Produces |
|---|---|---|---|
| 1 | Clarify | this session | answered decisions |
| 2 | Plan | planner subagent | `<profile: phase docs dir>/phase-NN-<slug>/plan.md` |
| 3 | Approve | the user | accept, change, or stop |
| 4 | Tasks | this session | `<phase folder>/tasks.md`, with an implementer per batch |
| 5 | Implement | the implementer assigned to each batch | code, one commit per batch |
| 6 | Review | reviewer subagent | correctness and security findings, no edits |
| 7 | Self-check | this session | code-quality defects fixed, exceptions stated |

### Choosing models

The profile may set default models for the planner, implementer, and reviewer. Use them without asking.
For any role with no default, ask at the step that needs it. A choice the user made in an earlier session
does not carry over unless it is in the profile or in `tasks.md`.

### Without subagents

If the `Agent` tool is not available (another agent, or subagents are disabled), run the planner prompt
yourself in this session. For the review, prefer a delegated CLI through its `*-delegate` skill with the
Reviewer prompt, so a different model reviews; if none is installed, review yourself and tell the user
the review was not independent. Where these steps say "send back to the same agent with `SendMessage`",
continue in this session instead.

### 1. Clarify

**First, settle which roadmap the phase comes from**, because a project can have several roadmaps and
phase numbers can repeat across them. If the user's message names or attaches a roadmap file (e.g.
`@docs/supplier-roadmap.md`), use it without asking. If `<profile: roadmaps>` lists exactly one, use it
without asking. Otherwise ask, offering every roadmap in the profile (or, if it lists none, the roadmap files found in the
repo), with the roadmap that contains the named phase first as the recommended option. If the user did not
name a phase, ask in the same question set which phase to build, offering the next phases whose
dependencies have shipped.

Then read these before asking anything else, because questions asked without them waste the user's time:

- The phase's entry in the chosen roadmap, with its dependencies. Refuse to start a phase whose
  dependencies have not shipped, and say which ones are missing.
- The parts of `<profile: source-of-truth docs>` the phase touches, and any open decision blocking them.
- `<profile: specification sources>` for this feature (mock data, designs, API contracts, tickets).
- The previous phase's plan, for conventions already set.

Then ask the open questions, each with a recommended option. Ask only where two readings would produce
different work. If something is blocked, propose carving it out and name the phase that will unblock it.

### 2. Plan

Create the branch `<profile: branch pattern>` from `<profile: base branch>` if it does not exist. Spawn
the planner, passing the clarify answers so the plan becomes the durable record. When it returns,
summarize the plan in a few lines and give the user the file path. If the plan lists open questions, ask
them now and send the answers back to the same planner with `SendMessage`.

### 3. Approve

Stop and wait, even if the plan looks obviously right. Send requested changes back to the same planner
with `SendMessage` so it keeps its context. Once the user accepts, commit `plan.md` together with any
corrections the planner made to the source-of-truth documents. If the user stops the phase, revert those
corrections.

### 4. Tasks

Write `tasks.md` yourself, since it only breaks down an approved plan. Split the work into batches. Each
batch is one coherent slice that can be verified on its own, so a mistake costs one batch and not the
whole phase. Aim for batches an implementer can finish in one sitting: roughly 3–8 files. A typical order
is data layer, then domain logic and fixtures, then one screen or endpoint at a time, then cleanup of
whatever the phase replaces.

Give each batch a lane: screens, components, styling → `ui`; test files → `tests`; anything else →
`feature`. The implementer reads this file as its brief, so use this format:

```markdown
## Batch 2 — Models and the demo seeder

- **Lane:** feature · **Implementer:** codex · **Depends on:** batch 1
- [ ] `app/Models/Organization.php` — status cast, `restaurantProfile()` relation
- [ ] `database/seeders/DemoOrganizationSeeder.php` — reproduces the feature's mock data
- **Verify:** `php artisan migrate:fresh --seed` runs clean; `tinker` shows the seeded organization.
- **Out of scope:** the document models (batch 4).
```

Every batch has a **Verify** line with a command or check you can run yourself, and a **Depends on**
line naming the earlier batches whose code it uses (`none` if it uses none). Two batches are
**independent** when neither depends on the other, directly or through another batch, and they touch no
file in common, including shared registries such as route files, translation files, lockfiles, or
migration ordering. When in doubt, make it a dependency.

**Then assign implementers for all batches at once.** Never start implementing without the user's answer.

1. Load the fleet lanes: `node <skills>/delegate-setup/scripts/config.mjs load --cwd <repo>`. If
   `delegate-setup` is not installed or has no config, recommend without lanes.
2. For each batch, recommend its lane's `implementer`. Override it toward the strongest option (an
   in-session subagent or `claude`) when the batch's correctness rides on migrations, authorization,
   security, money, or unstated domain knowledge, and say why.
3. Ask one question per batch (batch number and title, a one-line summary of its files, the reason for
   the recommendation), in as few calls as the 4-question limit allows. Offer up to four options from:
   `codex`, `claude` (Claude Code CLI), other installed `*-delegate` implementers that are authenticated
   (e.g. `opencode`), and **In-session subagent**.
4. If two or more batches whose dependencies are all met at the same point are independent of each
   other, add one question to the same round: run them in parallel (faster; each runs in its own git
   worktree and is merged back) or one after another. Name the batches. Recommend parallel only when
   they are clearly independent and none is a schema or migration batch; otherwise recommend sequential.

Write each answer into the batch's **Implementer** field, and an approved parallel group as a line at the
top of `tasks.md` (`**Parallel:** batches 3, 4, 5`). Then commit `tasks.md`. A profile implementer model
applies only to batches assigned to an in-session subagent.

### 5. Implement

Run the batches in order, one at a time, because later batches build on earlier ones. The exception is a
parallel group the user approved in step 4 (see "Parallel batches" below). Dispatch each batch to the
implementer recorded in `tasks.md`:

- **A delegated CLI** — load that `<implementer>-delegate` skill and follow its loop. The brief is the
  Implementer prompt from `references/agent-prompts.md`, filled in the same way. Dispatch with
  `--lane <lane>` when the chosen implementer matches the lane's `implementer`; otherwise dispatch
  without `--lane`. Run it in the background and wait for completion. The delegate skill's review and
  land steps are replaced by the steps below; the orchestrator still commits.
- **In-session subagent** — spawn it with the Implementer prompt.

For a `ui` batch, include the Implementer prompt's UI line when `impeccable` is installed, so the
implementer works to its design rules.

After each batch:

1. Read the diff and check it against the batch's tasks. Send back anything beyond the brief: a table,
   field, endpoint, abstraction, config flag, or error branch the phase does not need. The plan is a
   ceiling, not a floor.
2. Run the batch's verify step yourself. Do not rely on the implementer's report.
3. Tick the batch's tasks in `tasks.md`, commit with a message naming the phase and batch (and which
   implementer wrote it), and tell the user in a line or two what landed.
4. If verification fails, get it fixed by the same implementer before the next batch starts: a subagent
   via `SendMessage`, a delegated CLI via its delegate skill's resume (e.g. `--session <threadId>` from
   `result.json`) with a delta brief. If it still fails after that fix, ask the user whether to reassign
   the batch. If the fix would change the approved plan, stop and ask the user.

#### Parallel batches

Only for a group the user approved, and only once every batch it depends on has landed. Run at most 3
batches at a time.

Worktrees are only where the code gets written. A fresh worktree lacks untracked files (`.env`,
`vendor/`, `node_modules/`), and parallel verify runs would share one database or port, so all
verification happens on the phase branch, one batch at a time.

1. For each batch, create a worktree from the phase branch's current commit:
   `git worktree add ../<repo>-batch-<N> -b <phase branch>-batch-<N>`. Dispatch the implementer there
   with the Implementer prompt's parallel line: a subagent is told the worktree path, a delegated CLI
   gets it through its working-directory flag (e.g. `--cd` for `codex-delegate`).
2. Dispatch all of them. As each finishes, read its diff against its tasks (as in "After each batch",
   item 1) and commit it on its worktree branch.
3. When all are committed, take them one at a time in batch order: cherry-pick the commit onto the phase
   branch, run that batch's verify step, then tick it in `tasks.md` and commit the tick. If a cherry-pick conflicts, abort
   it, tell the user, and redo that batch sequentially on the phase branch. If verify fails, get it fixed
   by the same implementer on the phase branch before taking the next batch.
4. Run every verify step of the group once more together, since each was checked with only the earlier
   ones in place. Then remove the worktrees and their branches (`git worktree remove`, `git branch -D`)
   and report what landed.

### 6. Review

Spawn the reviewer on the phase's diff (`git diff <profile: base branch>...HEAD`). Prefer a different model
from the implementers, because it has no stake in the choices already made. It checks correctness,
security, and drift from the plan, and edits nothing; code quality is left to step 7. Relay every finding
to the user with your own view of which are real. Fix only what the user decides to fix.

### 7. Self-check

Run `<profile: self-check skill>` on the phase's changes, including any fixes from the review. If the
profile names none, or that skill is not installed, use the built-in `/simplify` and say which one you
ran. Its job is code quality (duplication, naming, oversized functions, dead code, needless complexity);
do not repeat the reviewer's correctness pass. Fix what it flags as a real defect, and say plainly what
you are leaving alone and why. A phase that has not been through this step is not done.

Then write `<phase folder>/summary.md` and report the same to the user: what shipped, what to check by
hand, what was left out and which phase picks it up, and that the branch is waiting for them to test and
merge. Do not merge or push to the base branch yourself.

## Rules for every phase

These hold in both modes, regardless of the profile. The profile adds to them and never loosens them.

- **Keep code minimal.** Write only what the phase needs, with nothing speculative.
- **Always follow coding best practice.** Use the framework's own conventions and idioms, clear names,
  small single-purpose functions, and no duplicated logic. Default to secure code: validate input,
  authorize every action, use parameterized queries, escape output, and keep secrets out of code. Avoid
  known performance traps such as N+1 queries and unbounded loads. Best practice never means extra code:
  when it conflicts with minimal code, take the simpler correct option.
- **The source-of-truth documents lead.** If one is wrong for what the phase needs, correct the document
  first and say so. Code and documents never drift apart.
- **No new dependencies** without the user's approval. Ask first, with the reason.
- **Never merge or push to the base branch.** One branch per phase; the user merges after testing.
- **Tests follow the profile's test policy.** If it says no tests, write none and verify by running the
  app or commands instead.
