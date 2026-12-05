# orchestrate-phase profile

<!--
Copy this file to `.claude/implement-phase.md` at the project root and fill it in.
The orchestrate-phase skill and every subagent it spawns read this file first.
Keep it short: put long rules in a conventions file and link it below.
-->

## Project

- **Name:** <project name>
- **Summary:** <one or two sentences: what exists already, what is being built phase by phase>
- **Stack:** <e.g. Laravel 12 + Inertia + React, MySQL>

## Documents

- **Roadmaps:** <every phase list the user can pick from, e.g. docs/admin-roadmap.md, docs/supplier-roadmap.md>
- **Phase docs dir:** <where phase folders go, e.g. docs/phases> (each phase gets `phase-NN-<slug>/`)
- **Source-of-truth docs:** <schema/API/architecture docs code must match, e.g. docs/database-design.md>
- **Specification sources:** <what defines expected behavior: mock data files, designs, API contracts, tickets>
- **Conventions file:** <optional path to longer project rules, e.g. docs/conventions.md>

## Git

- **Base branch:** <main>
- **Branch pattern:** <phase/NN-slug>
- **Why never push to the base branch:** <e.g. every push deploys to production>

## Verification

- **Test policy:** <"no test files; verify by hand" or "write feature tests with Pest for every endpoint">
- **Verify commands:** <e.g. `php artisan migrate:fresh --seed`, `npm run build`, `npm run types`>
- **Formatters/linters:** <e.g. Pint for PHP; Prettier + ESLint for TS>
- **Fixtures:** <e.g. "every phase ships a seeder that reproduces its mock data", or "none">

## Agents

- **Planner model:** <opus | sonnet | haiku | ask>
- **Implementer model:** <opus | sonnet | haiku | ask>
- **Reviewer model:** <opus | sonnet | haiku | ask>
- **Self-check skill:** <e.g. clean-code-guard; falls back to /simplify if blank or not installed>

## Project rules

<!-- Rules that add to the skill's own. Each one a single line; link the conventions file for detail. -->

- <e.g. Money as integers in cents>
- <e.g. Delete each mock data file the phase replaces>
- <e.g. Extract UI strings to translation files only for screens the phase touches>

## Extra plan sections

<!-- Optional: sections the planner must add to every plan.md. -->

- <e.g. Translation keys for the screens this phase touches>

## Extra review checks

<!-- Optional: checks the reviewer adds to its list. -->

- <e.g. Untranslated strings on screens this phase touches>
