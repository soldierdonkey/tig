# Feature map

Every file and folder in this repo, grouped by feature. Each feature name below (kebab-case) is used for its doc (`docs/features/<feature-name>.md`), its CHANGELOG entries and its commit prefix. See [AGENTS.md](../AGENTS.md).

Paths are repo-relative. **(planned)** marks paths that don't exist yet. Remove the mark in the commit that creates the path.

---

## Repo and docs

| Feature | Path | What it does |
| --- | --- | --- |
| agent-commands | `AGENTS.md`, `CLAUDE.md` | Contributor rules; `CLAUDE.md` imports them for Claude Code |
| agent-commands | `.claude/commands/resolve.md` | `/resolve <plan file>`: settle a plan's open questions |
| agent-commands | `.claude/skills/bulk-todo/SKILL.md` | `/bulk-todo <todos>`: clear several todos with sub-agents, one implementer at a time |
| agent-commands | `.claude/skills/detailed-complete/SKILL.md` | `/detailed-complete <todo>`: complete one todo step by step with sub-agents |
| readme | `README.md` | What the project is, its status and the workflow |
| changelog | `CHANGELOG.md` | Changes a user would notice, newest first |
| — | `.gitignore` | OS files, Xcode and Swift Package Manager output, local secrets |
| — | `docs/README.md` | Docs index, terms and feature index |
| — | `docs/vision.md`, `docs/decisions.md`, `docs/roadmap.md` | What Drift is; decisions and open questions; milestones |
| — | `docs/feature-map.md` | This file |
| — | `docs/_template.md` | Template for a feature doc |
| — | `docs/TODO.md`, `docs/todo/README.md`, `docs/todo/_template.md` | Todo index, workflow and template |
| — | `docs/todo/<feature-name>-<slug>.md` | One file per open todo, listed in `docs/TODO.md`; the milestones are `docs/todo/general-m0-skeleton.md` to `docs/todo/general-m7-challenges.md` |
| — | `docs/spec/README.md`, `docs/spec/_template.md` | Systems spec index and template (no spec files yet) |
| notes | `docs/notes/concept.md`, `docs/notes/visual-identity.md`, `docs/notes/profile-and-region.md`, `docs/notes/fog-map.md`, `docs/notes/drifts.md`, `docs/notes/transit-marking.md`, `docs/notes/memos.md`, `docs/notes/find-interests.md`, `docs/notes/challenges.md`, `docs/notes/past-drifts.md`, `docs/notes/privacy-and-safety.md`, `docs/notes/platform.md` | Design notes from the essay draft and the language choice: reasoning, proposed figures, provenance |

## Code

None yet. The first milestone adds the Xcode project and the core package ([roadmap](roadmap.md)).
