# agent-commands

Contributor rules and Claude Code slash commands. `AGENTS.md` holds the rules, `CLAUDE.md` imports it, `.claude/commands/` holds the slash commands, and `.claude/skills/` holds the skills.

## Files

- `AGENTS.md`: documentation, testing and commit rules, plus conventions.
- `CLAUDE.md`: `@AGENTS.md`, so Claude Code loads the same rules.
- `.claude/commands/resolve.md`: `/resolve <plan file>`.
- `.claude/skills/bulk-todo/SKILL.md`: `/bulk-todo <todo paths or slugs, or "all">`.
- `.claude/skills/detailed-complete/SKILL.md`: `/detailed-complete <todo path or slug>`.

## How it works

**`/resolve <plan file>`** works through the open questions in a plan, from most to least consequential:
- detailed questions in chat, with options, pros and cons, and a recommendation;
- quick ones in a dialog.

It writes each answer into the plan's `## Decisions` table, then updates the docs that reference the resolved questions: it replaces "open" mentions with the outcome and a link to the decision, and fixes statements a decision contradicts. When the plan is `docs/decisions.md`, a resolved question becomes a short row (what was chosen) that links its section in `docs/spec/`, with the details written into that spec file in the same commit. While a system has no spec file, the row links the note that holds the question instead. It commits the plan and those docs together. It edits wording only: it never creates files, changes code or carries out the plan. Use it on:
- `docs/decisions.md`, for the project-wide open questions;
- any `docs/todo/<feature-name>-<slug>.md` that isn't ready to start ([AGENTS.md](../../AGENTS.md#todos)).

**`/bulk-todo <todos>`** clears several todos together. The session orchestrates and implements nothing itself: it ranks the batch by dependencies, readiness and roadmap order, runs one implementing Opus 5.5 sub-agent at a time (they share the checkout, the Xcode project and DerivedData), and runs up to about 3 read-only research agents ahead of it to plan the next todos.

**`/detailed-complete <todo path or slug>`** completes one todo, its steps in the order the todo lists them. For each step it runs fresh Opus 5.5 sub-agents one at a time: a read-only planner, an implementer that commits per `AGENTS.md`, and a read-only reviewer, with up to two fix rounds.

Both skills share a brief in the scratchpad, have agents infer what the notes, spec and code already answer (noted as `Inferred:` in the todo), and defer the rest to the todo's Open questions. They ask the user in batches through the `/resolve` flow. Steps that need a real phone (tracking, background behaviour, audio, haptics, battery) or the owner's eyes go on one owner checklist at the end; agents cover what the Simulator, screenshots and simulated routes can.

## Config / tunables

None.

## Tests

None.

## Changes

- 2026-12-21: Created with the repo, adapted from `a-tally-of-those-who-died`. `/resolve` links notes while there is no spec. The skills swap the Rust and game checks (cargo, headless renders, frame-rate runs) for Xcode builds, Simulator screenshots, simulated GPS routes and an owner checklist for on-phone checks; deferrals now include new package dependencies, API keys and anything touching privacy or permissions.

## Gotchas

- Rule 7's commands in `AGENTS.md` are planned, not real, until the first milestone creates the Xcode project. Agents must say the checks don't exist yet rather than skip them silently.
