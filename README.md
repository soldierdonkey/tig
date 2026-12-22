# Drift

An iPhone app for getting lost on purpose: for transit riders, walkers, and anyone willing to take the long way. A live map with a light fog over everywhere you haven't walked, voice memos pinned to where you said them, a vague nudge toward things you like, and weekly and monthly challenges. What it is and why: [docs/vision.md](docs/vision.md).

`tig` is the repository's name; the app is Drift.

**Status:** design only. The core features are settled in [docs/decisions.md](docs/decisions.md), and the app will be native Swift. So are the technical choices: MapLibre with OpenStreetMap tiles, GRDB storage, no account, and the essay draft's figures as starting values. The reasoning is in [docs/notes/](docs/notes/).

## Repository layout

| Path | What it is |
| --- | --- |
| `docs/` | Contributor docs. See [docs/README.md](docs/README.md). |
| `docs/notes/` | Design notes, one per topic |
| `.claude/commands/`, `.claude/skills/` | Claude Code slash commands and skills (`/resolve`, `/bulk-todo`, `/detailed-complete`). See [agent-commands](docs/features/agent-commands.md). |
| `CHANGELOG.md` | Changes a user would notice, newest first |

For a map of every file and the feature it belongs to, see **[docs/feature-map.md](docs/feature-map.md)**.

## Workflow

- Commit directly to `main`. The remote is the GitHub repo `soldierdonkey/tig`, and nothing is pushed unless the owner asks.
- Contributors, both people and agents: read [AGENTS.md](AGENTS.md) for the documentation, testing and commit rules.
- To settle new open questions in [docs/decisions.md](docs/decisions.md), run `/resolve docs/decisions.md`.
