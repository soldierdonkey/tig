# general-m0-skeleton

Milestone 0. Create the Xcode project and the `DriftCore` package so that the rule 7 checks exist. Then draw the main map in the Drift palette with the six buttons around it. There is no tracking yet, and the buttons are placeholders.

- **Feature:** `general` (milestone 0). Creates the features `code-structure` and `main-map`.
- **Added:** 2026-12-21
- **Progress:** 0/11 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** nothing
- **Done when:** all four rule 7 checks run and pass on a clean checkout. The app also opens in the Simulator on a near-black map of OpenFreeMap tiles in the Drift palette, with the six buttons in place and the top row dimmed.

## Steps

- [ ] Write `docs/spec/code-structure.md`: the app target, the `DriftCore` boundary (UI-free, no UIKit or SwiftUI imports), the `Theme` and `Tunables` types, and how views and services get tunables. Move the links in the Code structure, Code layout and Minimum iOS rows of [decisions](../decisions.md#decisions) to it.
- [ ] Create the Xcode project (Q1): `Drift.xcodeproj` with the scheme `Drift`, an iPhone-only app target in `Drift/` with an iOS 18 minimum, and an app test target.
- [ ] Create the local Swift package `DriftCore` at `DriftCore/` with one test target, and link it into the app.
- [ ] Add the `swift-format` configuration at the repo root, and make `swift format lint --strict --recursive .` pass.
- [ ] Make rule 7 real in [AGENTS.md](../../AGENTS.md): pick the simulator from `xcrun simctl list devices available`, fill it into the commands, and drop "(planned)" and the "no Xcode project yet" sentence. Remove **(planned)** from the Where things go rows that now exist. Update the Gotchas in [agent-commands](../features/agent-commands.md).
- [ ] Add `Tunables` in `DriftCore` and `Theme` in `Drift/Theme/`, with their first values: the palette (yamabuki, near black, charcoal blocks, street greys, inactive grey), button sizes and touch areas, and label font sizes ([visual-identity](../notes/visual-identity.md)). Add a unit test that the `Tunables` defaults load.
- [ ] Write `docs/spec/main-map.md`: the map view, the tile source, the style's layer order with a named slot for the fog (above place labels, below street outlines and transit), the camera at launch (Q3), and the six-button layout. Move the links in the Map SDK, Map tiles, Transit data, Palette and Layout rows to it.
- [ ] Add MapLibre Native through Swift Package Manager. Show a full-screen map, with `MLNMapView` wrapped in a `UIViewRepresentable`, drawing OpenFreeMap tiles with a bundled style in the Drift palette: a near-black background, charcoal blocks and grey streets, and rail, subway and tram lines and stops always drawn. Keep place labels on their own layers so the fog can go above them. Show the OpenStreetMap attribution. Take a Simulator screenshot.
- [ ] Place the six buttons around the map as the Layout row describes (icons per Q2). The top row (find interests, record memo, mark transit) rests in dark grey. The bottom row has challenges, start/stop drift (the largest) and previous drifts. They have no actions yet. Take a Simulator screenshot.
- [ ] Checked on a phone: the map is readable outdoors in daylight and at night, and every button can be reached with one thumb.
- [ ] Write the feature docs `docs/features/code-structure.md` and `docs/features/main-map.md`. Update the Code section of the feature map, the `docs/README.md` index, and the status and layout in `README.md`. Add a `main-map` line to CHANGELOG.md.

## Files

- `Drift.xcodeproj/`
- `Drift/`
- `Drift/Theme/`
- `DriftCore/`
- `.swift-format`
- `.gitignore`
- `AGENTS.md`
- `README.md`
- `docs/spec/code-structure.md`
- `docs/spec/main-map.md`
- `docs/features/code-structure.md`
- `docs/features/main-map.md`
- `docs/features/agent-commands.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (detailed): how the Xcode project is made and kept.** Agents work from the command line, and hand-editing `project.pbxproj` is fragile. Blocks step 2.
  - (a) A checked-in `Drift.xcodeproj` that uses Xcode 16's synchronised folders: files added under `Drift/` need no project edits. It is created once, in Xcode or by generating it once.
  - (b) XcodeGen: a checked-in `project.yml`, with the `.xcodeproj` generated and ignored. This adds a tool to install.
  - (c) Tuist: a Swift manifest. It is the most capable option, and the heaviest.
  - **Recommendation:** (a). With synchronised folders the project file rarely changes after it is created, and no extra tool is needed.
- **Q2 (quick): button icons.** SF Symbols for now, with custom icons later if needed (recommended: they are ready and legible), or custom icons from the start. Blocks step 9.
- **Q3 (detailed): what the map shows at launch.** Location is used only during a drift, so there is no position dot before a drift starts. Blocks step 7.
  - (a) Use the last camera position saved by the app, or a zoomed-out default on first launch. Starting a drift centres on the user. No location is read outside a drift.
  - (b) Read the location once at launch. This breaks the Privacy row.
  - **Recommendation:** (a).

## Notes

- 2026-12-21: Inferred: MapLibre's `MLNMapView` is wrapped in a `UIViewRepresentable` rather than added through a third-party SwiftUI wrapper, so the only new dependency is the one the Map SDK row chose.
- 2026-12-21: Inferred: the feature names `code-structure` and `main-map` match the spec file names. `main-map` is a term in [docs/README.md](../README.md#terms).
