# AGENTS.md

Rules for contributors (people and agents) working in this repo. For the project layout, see [README.md](README.md).

**Start with [docs/feature-map.md](docs/feature-map.md).** It maps every file to a feature name, so use it to find what a change touches. Keep it current: when you add, move or remove files, or add a feature, update the map and the index in [docs/README.md](docs/README.md) in the same commit.

**Before working on a system, read its file in [docs/spec/](docs/spec/README.md)** once it has one. Behaviour lives in the spec; feature docs link to it. Until a system has a spec file, its design is in [docs/notes/](docs/notes/).

Settled design decisions are in [docs/decisions.md](docs/decisions.md). If a change would contradict one, ask first, then update its row. A row says only what was chosen and links the spec section (or the note, while there is no spec yet); the details go there, and a change updates both in the same commit. Open questions are listed there too. Don't build anything that depends on an open question until it's resolved (`/resolve docs/decisions.md`).

## Rules

1. **Document every feature.** Each feature gets `docs/features/<feature-name>.md`, created from [docs/_template.md](docs/_template.md). Feature docs cover behaviour, data flow and changes, for contributors. They are not a user guide.
2. **Update docs after every change.** If you touch a feature's files, update its doc in the same commit.
3. **Map files to changes.** Each feature doc has a **Files** section that lists every relevant path: repo-relative, one per line, in backticks. Add new paths as you touch them.
4. **Keep it greppable and consistent.**
   - Use one kebab-case feature name everywhere: the doc filename, the doc title, the `docs/README.md` index row, the CHANGELOG entry and the commit prefix.
   - Use exact names in docs (type, property and file names), not paraphrases.
   - Use the terms in [docs/README.md](docs/README.md#terms). Grep for old usages before renaming anything.
   - Put each fact in one place and link to it.
5. **Keep commits small.**
   - One logical change per commit.
   - Stage only the intended files (`git add <paths>`, never `git add -A`).
   - Prefix the message with the feature name, for example `fog: clear fog only while walking`.
     - Repo-wide files with no feature: use the file name (`readme:`, `agents:`).
     - Design notes: `notes:`.
     - Work spanning several features: `general:`.
   - Docs go in the same commit as the change they describe.
6. **Update the changelog.** For every change a user of the app would notice, add a line to the topmost (unreleased) section of [CHANGELOG.md](CHANGELOG.md), starting with the feature name.
7. **Test before committing.**
   - Run these before every commit that touches code. **There is no Xcode project yet**: fill in the exact simulator name when the first milestone creates the project, and until then say that the checks don't exist.

     | Check | Command (planned) |
     | --- | --- |
     | Build the app | `xcodebuild -scheme Drift -destination 'platform=iOS Simulator,name=<simulator>' build` |
     | App tests | `xcodebuild -scheme Drift -destination 'platform=iOS Simulator,name=<simulator>' test` |
     | Core package tests (UI-free logic) | `swift test --package-path DriftCore` |
     | Formatting and lints, no warnings | `swift format lint --strict --recursive .` (`swift-format`, the Formatting and lints row in [decisions](docs/decisions.md#decisions)) |

   - If you made a change a user would see (anything drawn, any control, any prompt or vibration), look at it in the Simulator. To capture the screen for an agent, run `xcrun simctl io booted screenshot <path>` and read the PNG. Look and feel can't be tested automatically, so say what you checked by hand.
   - Location, background tracking, audio recording, haptics and battery use can't be judged in the Simulator. Simulated routes (a GPX file, or `xcrun simctl location`) cover the logic; anything that depends on the real device goes on a checklist for the owner, and the feature doc's Changes entry says what was checked on a phone.
   - If a check doesn't exist yet, say so; don't skip it silently.
8. **Commit once a change works.** When the checks in rule 7 pass, or the owner confirms the change works, commit it without waiting to be asked. Follow rule 5. The first line of the message says what changed; the body says why, and how it was tested.
9. **Tunables live in one place.** The figures in the notes (fog radius, idle prompt time, memo limits and so on) are starting values to test, so none is written inline in code.
   - Every colour, font size and spacing value is a property of one theme type.
   - Every behaviour knob (distances, durations, thresholds, counts) is a property of one tunables type, with its default in one place.
   - No magic colours or constants in views or logic.
   - When you add a property, list it in the owning feature doc's **Config / tunables** table.
   - The tunables type is `Tunables` in `DriftCore`; the theme type is `Theme` in `Drift/Theme/` ([Where things go](#where-things-go)).

## Checklist before committing

- [ ] Feature doc created or updated; its Files section is current
- [ ] `docs/README.md` index row exists
- [ ] CHANGELOG.md updated (if a user would notice)
- [ ] Only the intended files staged; the commit is one logical change
- [ ] Rule 7 checks run, or it is stated which didn't apply
- [ ] New tunables follow rule 9

## Conventions

- Commit directly to `main` unless asked otherwise. **The only remote is `origin`, the GitHub repo `soldierdonkey/tig`. Push only when the owner asks, and don't add other remotes.**
- The app is **Drift**; `tig` is the repository's name. Use "Drift" in user-facing text and docs about the app.
- **Native Swift** (the Language row in [decisions](docs/decisions.md#decisions)): SwiftUI for the interface, Apple frameworks for location, audio and haptics. iPhone only for now (the Platform row).
- Don't edit generated or user-specific files: `*.xcuserstate`, `xcuserdata/`, `DerivedData/`, build output.
- Privacy is a design rule, not a feature to add later: location only while a drift runs, the microphone only while the memo button is active, everything private by default ([privacy-and-safety](docs/notes/privacy-and-safety.md)).

### Where things go

From the Code structure and Code layout rows in [decisions](docs/decisions.md#decisions). Remove **(planned)** when the first milestone creates a path.

| What | Where |
| --- | --- |
| The iOS app (SwiftUI views, platform services) | `Drift/` (planned) |
| UI-free logic (fog, trails, challenges), unit tested | `DriftCore/`, the `DriftCore` Swift package (planned) |
| Theme and tunables (rule 9) | `Theme` in `Drift/Theme/`; `Tunables` in `DriftCore/` (planned) |
| Simulated routes for testing (GPX) | `SimulatedRoutes/` (planned) |
| Dev scripts | `scripts/` (planned) |

## Todos

The workflow is in [docs/todo/README.md](docs/todo/README.md). Milestones are todos, and their order is in [docs/roadmap.md](docs/roadmap.md).

- **When given just a todo's path:** first check whether the todo is fleshed out enough to complete: clear steps, decisions made, nothing left to ask. If it is, complete it. If not, run `/resolve` on it.
