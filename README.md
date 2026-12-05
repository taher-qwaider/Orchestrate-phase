# orchestrate-phase

A [Claude Code](https://claude.com/claude-code) skill that builds a project **one roadmap phase at a time,
with guardrails**: a written plan you approve, small batches that are each verified, a review by an agent
with no stake in the code, and a final self-check. It also has a light **small-change mode** for quick
fixes that need no plan.

Everything project-specific (roadmaps, docs, verify commands, branch rules, test policy) lives in a short
per-project **profile** at `.claude/implement-phase.md`, so the same skill works in any repo and any stack.

## How it works

### Full phase mode

| # | Step | Who | Produces |
|---|---|---|---|
| 0 | Load profile | this session | reads `.claude/implement-phase.md` (creates it with you if missing) |
| 1 | Clarify | this session | asks which roadmap and phase, then the open questions |
| 2 | Plan | planner subagent | `<phase docs dir>/phase-NN-<slug>/plan.md` |
| 3 | Approve | **you** | accept, change, or stop |
| 4 | Tasks | this session | `tasks.md`: batches of ~3–8 files, each with a lane, an implementer, and a **Verify** line |
| 5 | Implement | the implementer assigned to each batch | code, one commit per batch |
| 6 | Review | reviewer subagent | correctness, security, and plan-drift findings, no edits |
| 7 | Self-check | this session | code-quality defects fixed, `summary.md` written |

Once `tasks.md` is written, you assign an implementer to **every batch in one round of questions**:
a delegated CLI (Codex, Claude Code, OpenCode, …) or an in-session subagent. Each batch gets a
recommendation based on its lane (`feature`, `tests`, `ui`). The choices are saved in `tasks.md`, so a
resumed session does not ask again. The orchestrator always reads the diff, runs the verify step itself,
and commits. It never merges or pushes to your base branch; one branch per phase, you merge after testing.

**Parallel batches.** Each batch in `tasks.md` lists the batches it depends on. When two or more batches
are independent (no dependency between them, no shared files), the same round of questions asks whether
to run them in parallel. If you allow it, each one is written in its own git worktree (up to 3 at a
time), then cherry-picked onto the phase branch and verified there one by one, and the whole group is
verified once more together. A conflict sends that batch back to sequential.

A phase can be **resumed** at any time: the skill works out where it stopped from the phase folder
(`plan.md`, `tasks.md`, ticked batches, `summary.md`) and the branch.

### Small-change mode

For a tweak or one-off bug fix (a few files, no schema change, no new screen, no new dependency):
scope → branch (`fix/<slug>`) → edit → verify → self-check → one commit. No plan, no subagents. If the
change grows past those limits, it stops and switches to full mode. This mode runs only in projects that
have a profile, so ordinary quick fixes elsewhere are not routed through the skill.

## Requirements

- **Claude Code** is the intended host: it provides `AskUserQuestion`, subagents (`Agent` /
  `SendMessage`) and the `Skill` tool.
- **Other agents** that read `SKILL.md` files also work, with fallbacks: questions are asked as plain
  text, the planner runs inline, and the review goes to a delegated CLI (or runs inline, and you are told
  it was not independent).
- **git** — every phase runs on its own branch.
- **Node.js** — used to read the delegation lane config (`delegate-setup/scripts/config.mjs`).

## Dependencies (other skills)

This skill orchestrates; the actual implementing, UI work, and self-checking is done by other skills.
It looks for them in `<repo>/.claude/skills/`, then `~/.claude/skills/`, then `~/.agents/skills/`.
A skill that is not found is treated as not installed.

| Skill | Required? | Used for |
|---|---|---|
| **`delegate-setup`** ([amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills)) | Recommended | Defines the fleet *lanes* (`feature`, `tests`, `ui`) and which implementer each lane uses. Step 4 runs its `scripts/config.mjs load` to recommend an implementer per batch. Without it, the skill still asks you, just without a lane-based recommendation. |
| **`*-delegate` skills** (`codex-delegate`, `claude-delegate`, `opencode-delegate`, `cursor-delegate`, …) ([amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills)) | Required for each CLI you want to delegate to | Run a batch through that CLI in the background and resume it for fixes. Install at least one, plus the CLI itself, authenticated. If you install none, only the **in-session subagent** option is available. |
| **`impeccable`** ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)) | Recommended for UI projects | `ui`-lane batches tell the implementer to load it and follow its design rules; the reviewer runs its `audit` on changed screens; small UI changes follow its rules. Without it, implementers match the project's DESIGN.md / existing screens. |
| **`clean-code-guard`** ([amElnagdy/guard-skills](https://github.com/amElnagdy/guard-skills)) | Optional | A good choice for the profile's **Self-check skill** (step 7). If none is set or it is not installed, the built-in `/simplify` is used. |

These are separate projects. Install them with the [Skills CLI](https://github.com/vercel-labs/skills)
(`npx skills`) or the project's own installer, as their READMEs describe:

```bash
# Delegation: the lane setup plus one implementer skill per CLI you use
npx skills add amElnagdy/delegate-skills --skill delegate-setup
npx skills add amElnagdy/delegate-skills --skill codex-delegate
npx skills add amElnagdy/delegate-skills --skill claude-delegate
# or every delegate skill at once:
npx skills add amElnagdy/delegate-skills

# Self-check
npx skills add amElnagdy/guard-skills --skill clean-code-guard

# UI design
npx impeccable install
```

Add `--agent claude-code` to an `npx skills add` command to install for Claude Code only, or `--global`
to install for every project. Then run `delegate-setup` once to map lanes to implementers (see below).

## Installation

### With npx (recommended)

Using the [Skills CLI](https://github.com/vercel-labs/skills), the same way as the dependencies:

```bash
# this project only
npx skills add taher-qwaider/Orchestrate-phase --agent claude-code

# every project
npx skills add taher-qwaider/Orchestrate-phase --agent claude-code --global
```

Leave out `--agent claude-code` to choose agents interactively. A project install also writes
`skills-lock.json`; commit it so teammates can restore the same version with `npx skills install`. To
update later, run `npx skills update`.

### With git clone

Skills live in `~/.claude/skills/<skill-name>/` (all projects) or `<project>/.claude/skills/<skill-name>/`
(one project only). The folder must be named `orchestrate-phase`.

**macOS / Linux / Git Bash**

```bash
git clone https://github.com/taher-qwaider/Orchestrate-phase.git ~/.claude/skills/orchestrate-phase
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/taher-qwaider/Orchestrate-phase.git "$env:USERPROFILE\.claude\skills\orchestrate-phase"
```

**Project-only install**

```bash
git clone https://github.com/taher-qwaider/Orchestrate-phase.git .claude/skills/orchestrate-phase
```

Then install the dependency skills (see "Dependencies" above), and restart Claude Code (or start a new session).
Check it is loaded: the skill list should show `orchestrate-phase`.

The folder must contain:

```
orchestrate-phase/
├── SKILL.md
├── references/
│   ├── agent-prompts.md       # planner / implementer / reviewer subagent prompts
│   ├── profile-template.md    # template for .claude/implement-phase.md
│   ├── resume.md              # read only when resuming or checking a phase
│   └── small-change.md        # read only in small-change mode
└── evals/
    └── trigger-evals.json     # should / should-not trigger prompts (not needed at runtime)
```

### Optional: configure delegation lanes

If you use `delegate-setup`, run it once to map lanes to implementers, e.g.:

```
> set up delegation lanes
```

Typical result: `feature` → `codex`, `tests` → `codex`, `ui` → `claude`.

## Usage

### 1. Create the project profile (first time only)

Just start a phase; if `.claude/implement-phase.md` is missing, the skill creates it with you from
`references/profile-template.md`, filling in what it can learn from the repo and asking only for the rest.
You can also copy the template yourself and fill it in. It covers:

- **Documents** — roadmaps, phase docs dir, source-of-truth docs, specification sources, conventions file
- **Git** — base branch, branch pattern (e.g. `phase/NN-slug`)
- **Verification** — test policy, verify commands, formatters/linters, fixtures
- **Agents** — default planner / implementer / reviewer models, self-check skill
- **Project rules**, extra plan sections, extra review checks

Commit the profile; every later session and subagent reads it.

### 2. Build a phase

The skill triggers on phrases like:

```
> build phase 03
> start the checkout phase
> next phase
> continue the build
> re-plan phase 04
> where does phase 02 stand?
```

You will be asked, in order:

1. Which roadmap (skipped if you name or attach one, e.g. `/orchestrate-phase S08 @docs/supplier-roadmap.md`, or if the profile lists only one), and which phase if you did not name one.
2. Any open questions where two readings would produce different work.
3. To approve the plan (`plan.md`) — nothing is implemented before this.
4. Who implements each batch, all in one round (recommended option first, with the reason), and
   whether independent batches may run in parallel. You are asked again only if a batch still fails
   verification after a fix.
5. Which review findings to fix.

At the end you get `summary.md`: what shipped, what to check by hand, what was left out and which phase
picks it up. The branch is left for you to test and merge.

### 3. Small changes

In a project with a profile:

```
> quick fix: the date on the invoice list shows UTC instead of local time
> small change: rename the "Submit" button to "Save"
```

### Phase folder layout

```
<phase docs dir>/phase-03-checkout/
├── plan.md      # approved plan (the durable record of decisions)
├── tasks.md     # batches with checkboxes and Verify lines
└── summary.md   # written at the end
```

## Rules the skill always enforces

- Minimal code — the plan is a ceiling, not a floor.
- Coding best practice and secure defaults, without extra code.
- Source-of-truth docs lead; code and docs never drift apart.
- No new dependencies without your approval.
- Never merges or pushes to the base branch.
- Tests follow the profile's test policy.

## Testing the trigger description

`evals/trigger-evals.json` holds 20 prompts: 11 that should trigger the skill and 9 near-misses that
should not. Run them with [skill-creator](https://github.com/anthropics/claude-plugins-official)'s
description optimizer (needs Python and the `claude` CLI), from the skill-creator skill folder:

```bash
python -m scripts.run_loop \
  --eval-set <path-to>/orchestrate-phase/evals/trigger-evals.json \
  --skill-path <path-to>/orchestrate-phase \
  --model <the model you run Claude Code with> \
  --max-iterations 5 --verbose
```

It reports the trigger accuracy and proposes a `best_description`; copy it into `SKILL.md` only if it
scores better on the held-out set.

## License

[MIT](LICENSE)
