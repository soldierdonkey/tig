# Contributor docs

Docs for contributors and agents: how Drift works and why. Not a user guide. Rules: [AGENTS.md](../AGENTS.md). New feature docs start from [_template.md](_template.md).

- **[vision.md](vision.md):** what Drift is and what it should feel like. Read this first.
- **[decisions.md](decisions.md):** settled design decisions, and the open questions with a recommendation for each.
- **[spec/README.md](spec/README.md):** the systems spec, one file per system with its model, behaviour and interfaces. Empty until the open questions it depends on are settled; until then the design is in the notes.
- **[roadmap.md](roadmap.md):** milestones and ideas for later.
- **[feature-map.md](feature-map.md):** every file and folder in the repo, grouped by feature. Start here to find where something lives.
- **`notes/`:** design notes, one per topic, reformatted from the essay draft *Drift: An Essay on Getting Lost on Purpose*. They keep the reasoning, the proposed figures, and which details were the owner's and which the draft added.
  - [concept](notes/concept.md): the case for wandering, the dérive, the central tension, and the full cycle of a drift
  - [visual-identity](notes/visual-identity.md): yellow, black and dark grey; type and touch; the six-button layout
  - [profile-and-region](notes/profile-and-region.md): interests in the profile, and the region interest searches cover
  - [fog-map](notes/fog-map.md): the live map, the fog of the unvisited, how it clears, and the lifetime main map
  - [drifts](notes/drifts.md): starting, running and stopping a drift, and the summary
  - [transit-marking](notes/transit-marking.md): marking rides by hand, and correcting them
  - [memos](notes/memos.md): voice memos pinned to where they began
  - [find-interests](notes/find-interests.md): a compass, not a route
  - [challenges](notes/challenges.md): weekly and monthly challenges, stamps, no rankings
  - [past-drifts](notes/past-drifts.md): the catalogue of drifts, playback, editing and forgetting
  - [privacy-and-safety](notes/privacy-and-safety.md): trust commitments and safety on the street
  - [platform](notes/platform.md): native Swift over a Rust core, and the map SDK question
- **`features/<feature-name>.md`:** one in-depth doc per feature, created with its code.
- **[TODO.md](TODO.md):** open multi-step work, with the date added and progress. Each todo's plan lives in `todo/`; the workflow is in [todo/README.md](todo/README.md).

## Terms

Use these words consistently in code, docs and commits.

| Term | Meaning |
| --- | --- |
| drift | One outing, from pressing start to pressing stop: its trail, memos, cleared fog and summary ([drifts](notes/drifts.md)) |
| trail | The path of a drift: solid yellow where walking, dashed where riding |
| walking, riding | The two kinds of trail segment. Riding is between the two presses of the transit button; everything else is walking ([transit-marking](notes/transit-marking.md)) |
| fog | The light overlay on places the user has never walked while drifting. Hides place descriptions, never transit or street outlines ([fog-map](notes/fog-map.md#the-fog)) |
| clearing | Removing fog around the user as they walk; permanent. Riding never clears |
| main map | The home screen: the live map with all cleared fog and every memo from all drifts ([fog-map](notes/fog-map.md#the-lifetime-main-map)) |
| memo | A voice recording tied to the place where it began, shown as a yellow dot ([memos](notes/memos.md)) |
| interests | What the user told the profile draws their attention ([profile-and-region](notes/profile-and-region.md)) |
| region | How far around the current position an interest search may look |
| suggestion | The answer to find interests: a soft patch, an edge arrow, a compass direction and a rough walking time ([find-interests](notes/find-interests.md)) |
| challenge | A weekly or monthly prompt with progress and a time limit ([challenges](notes/challenges.md)) |
| stamp | The souvenir for a completed challenge |
| summary | What stopping a drift shows: time, distances, new ground and memo count |
| yamabuki | The app's yellow ([visual-identity](notes/visual-identity.md)) |

## Feature index

One row per feature. Name = doc filename = CHANGELOG and commit prefix. Paths and details are in [feature-map.md](feature-map.md).

| Feature | Doc | Main path |
| --- | --- | --- |
| agent-commands | [features/agent-commands.md](features/agent-commands.md) | `AGENTS.md`, `CLAUDE.md`, `.claude/commands/`, `.claude/skills/` |
