# Decisions

Settled design decisions, one row each, and the open questions still to settle. To settle them, run `/resolve docs/decisions.md`.

## Decisions

Settled on 2026-12-21. Change them here if the plan changes, and update the docs they point to.

A row says only what was chosen, and links the spec section. There is no spec yet, so rows link the note that holds the design; when a spec file is written, the row moves its link there. A change updates the row and the spec (or note) in the same commit.

These rows hold the owner's core features. The details the essay draft added on top are accepted too (the Draft additions row); each note lists them under **Provenance**.

| Topic | Decision |
| --- | --- |
| Name | **Drift**. The repository is `tig` |
| Purpose | An app for transit and city drifting: no destination, just enough information to start moving and just enough structure to remember what happened ([concept](notes/concept.md)) |
| Platform | A phone app, iPhone only for now; Android is an idea for later, not a commitment ([platform](notes/platform.md#considered-swift-plus-a-rust-core)) |
| Language | Native Swift, chosen over Swift with a Rust core ([platform](notes/platform.md#decided-native-swift)) |
| Map SDK | MapLibre Native, with the fog as a style layer above place labels and below street outlines and transit ([platform](notes/platform.md#the-map-sdk-matters-more-than-the-language)) |
| Code structure | An app target plus one local Swift package of UI-free logic (fog, trails, challenges), `DriftCore` at `DriftCore/` ([platform](notes/platform.md#keeping-the-door-open)) |
| Code layout | The app in `Drift/`; the `Tunables` type in `DriftCore`, the `Theme` type in `Drift/Theme/`; simulated GPX routes in `SimulatedRoutes/` ([AGENTS.md](../AGENTS.md#where-things-go)) |
| Minimum iOS | iOS 18. It has `CLBackgroundActivitySession` and `CLLocationUpdate.liveUpdates` (iOS 17+) and runs on the same iPhones as iOS 17 ([platform](notes/platform.md#decided-native-swift)) |
| Formatting and lints | `swift-format`, from the Swift toolchain ([AGENTS.md rule 7](../AGENTS.md#rules)) |
| Storage | GRDB over SQLite for drifts, trails, memos and the rest of the app's data ([platform](notes/platform.md#decided-native-swift)) |
| Map tiles | OpenMapTiles-schema vector tiles from OpenFreeMap to start; later, self-built tiles with the same schema plus extra POI attributes (Planetiler, PMTiles on static storage) when niche interests need them ([platform](notes/platform.md#the-map-sdk-matters-more-than-the-language)) |
| Palette | Yellow, black and dark grey; yellow only for what matters at the moment ([visual-identity](notes/visual-identity.md#palette-yellow-black-dark-grey)) |
| Layout | Six buttons around the map. Top, left to right: find interests, record memo, mark transit. Bottom: challenges, start/stop drift, previous drifts ([visual-identity](notes/visual-identity.md#layout-six-buttons)) |
| Profile and region | The profile asks for interests; settings hold a region, the distance around the user that interest searches may cover ([profile-and-region](notes/profile-and-region.md)) |
| Fog | A light fog over every area the user hasn't visited, hiding place descriptions but never transit stops and lines; it clears as the user explores ([fog-map](notes/fog-map.md#the-fog)) |
| Fog storage | A grid of small cells in tiles, stored as bitmaps in GRDB, as a cache rebuilt from the walking trails (the source of truth) plus the retained ground of deleted drifts ([fog-map](notes/fog-map.md#how-it-clears)) |
| Transit data | OpenStreetMap transit in the standard tiles (rail, subway and tram tracks; all stops) to start; bus lines, line names, colours and ends from OSM route relations once tiles are self-built ([fog-map](notes/fog-map.md#what-the-fog-hides-and-what-it-doesnt)) |
| Main map | A live map showing all fog cleared and every memo from all drifts ([fog-map](notes/fog-map.md#the-lifetime-main-map)) |
| Drift | A drift is started and stopped by hand with the bottom-centre button; tracking runs only during one ([drifts](notes/drifts.md)) |
| Transit marking | The user marks riding by hand: one press on boarding, one on leaving ([transit-marking](notes/transit-marking.md)) |
| Memos | Voice memos, recorded from the top-centre button and tied to the place where they began ([memos](notes/memos.md)) |
| Find interests | Searches the region for places matching the profile and answers with a general area and direction, never an exact place or a route ([find-interests](notes/find-interests.md#why-vague)) |
| Place data | Find interests searches the POI layer of the map's vector tiles (OpenStreetMap), through a bundled table mapping each interest to POI classes ([find-interests](notes/find-interests.md)) |
| Challenges | Weekly and monthly challenges, bundled in the app and rotated by date. Those the app can't check itself are completed by the user tapping done ([challenges](notes/challenges.md)) |
| Previous drifts | A list of every completed drift, each opening its own map ([past-drifts](notes/past-drifts.md)) |
| Account and data | No account and no Drift server: everything stays on the device ([privacy-and-safety](notes/privacy-and-safety.md#commitments)) |
| Sharing | None in the first version; route trimming is designed before any sharing ships ([privacy-and-safety](notes/privacy-and-safety.md#commitments)) |
| Draft additions | The essay draft's additions (each note's **Provenance**) are part of the design; its figures (each note's **Proposed values**) are starting values in the tunables type (AGENTS.md rule 9), to revisit after real walks ([notes](notes/)) |
| Deleting a drift | The app asks each time whether the drift's cleared fog returns; keeping the fog is the default. Either way the trail is deleted; keeping stores the drift's cleared cells as retained ground, with no times, order or link to the drift ([past-drifts](notes/past-drifts.md#editing-and-forgetting)) |
| Privacy | Location only during a drift, the microphone only while recording, everything private by default ([privacy-and-safety](notes/privacy-and-safety.md#commitments)) |

## Open questions

None open. A new question gets a stable Q number (the next is Q16), its options and a recommendation, in a table here.

## Notes

- 2026-12-21: Language settled as native Swift over Swift with a Rust core: Drift is mostly platform integration (location, audio, haptics, maps), and a Rust core pays off only with Android from day one ([platform](notes/platform.md)).
- 2026-12-21: Platform scope (Q1) settled as iPhone only for now, over Android from day one or Android as a committed second platform: it follows from choosing native Swift, and a UI-free package (Q9) keeps a later port contained without committing to one.
- 2026-12-21: Account and data (Q6) settled as no account and everything on the device, over iCloud sync from the start or Drift's own account and server: it keeps private by default free and needs no server.
- 2026-12-21: Map SDK (Q2) settled as MapLibre Native, over MapKit and Mapbox: only MapLibre and Mapbox let the fog sit between map layers, and MapLibre needs no token and collects no telemetry.
- 2026-12-21: Code structure (Q9) settled as an app plus one local core package, over a single app target or several feature packages: fast `swift test` without the Simulator, a boundary that holds by construction, and the piece a later port would move.
- 2026-12-21: Storage (Q7) settled as GRDB over SQLite, over SwiftData and Core Data: trail points and fog cells are high-volume range queries, it is testable in the core package, and with no sync (Q6) SwiftData's CloudKit path buys nothing.
- 2026-12-21: Draft additions (Q12) settled as accepted, with the figures as starting values in the tunables type, over reviewing them note by note, limiting the first version to the owner's core features, or dropping them: the figures were always meant to be tuned on real walks, and any addition can still be dropped by editing its row.
- 2026-12-21: Fog storage (Q8) settled as a cell grid in tiles, kept as a cache rebuilt from the walking trails, over a plain grid, merged polygons, or buffering trails on every draw: clearing and drawing stay cheap, and deleting a drift (Q13) or retuning the radius (Q12) become the same rebuild.
- 2026-12-21: Place data (Q4) settled as the POI layer of the vector tiles, over Overpass live, MapKit point-of-interest search, or a commercial places API: it sends nothing beyond the tile requests, works offline, and matches the map on screen. How niche interests can be depends on the tiles (Q3).
- 2026-12-21: Map tiles (Q3) settled as hosted OpenMapTiles-schema tiles to start, moving to self-built tiles with the same schema later, over hosted only or self-built from the start: a map from day one with no pipeline, and the fixed schema makes the later switch a source URL change, not a rewrite of the style or the interest table.
- 2026-12-21: Transit data (Q5) settled as the standard tiles now and OSM route relations in the self-built tiles later, over the standard tiles only or GTFS feeds per city: one tile pipeline carries both, works worldwide, and GTFS stays possible for a city where OSM is weak.
- 2026-12-21: Sharing (Q14) settled as none in the first version, over per-item sharing with trimming or export only: export is already required, and sharing is where a design mistake exposes a home address, so trimming gets designed as its own feature first.
- 2026-12-21: Deleting a drift (Q13) settled as asking each time, with keeping the fog as the default, over always keeping or always removing it: it serves both tidying the list and truly forgetting, and the default never takes away ground by accident.
- 2026-12-21: Keeping a deleted drift's fog settled as retained ground (cells only, no times, order or drift link), over keeping the trail hidden or leaving cells until the next full rebuild: the journey is forgotten while the ground stays, at the cost of retained ground not following later radius tuning.
