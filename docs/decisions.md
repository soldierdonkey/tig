# Decisions

Settled design decisions, one row each, and the open questions still to settle. To settle them, run `/resolve docs/decisions.md`.

## Decisions

Settled on 2026-12-21. Change them here if the plan changes, and update the docs they point to.

A row says only what was chosen, and links the spec section. There is no spec yet, so rows link the note that holds the design; when a spec file is written, the row moves its link there. A change updates the row and the spec (or note) in the same commit.

These rows hold the owner's core features. The details the essay draft added on top (the figures, and the extras each note lists under **Provenance**) are proposals, not decisions, until Q12 settles them.

| Topic | Decision |
| --- | --- |
| Name | **Drift**. The repository is `tig` |
| Purpose | An app for transit and city drifting: no destination, just enough information to start moving and just enough structure to remember what happened ([concept](notes/concept.md)) |
| Platform | A phone app, iPhone first ([platform](notes/platform.md)) |
| Language | Native Swift, chosen over Swift with a Rust core ([platform](notes/platform.md#decided-native-swift)) |
| Palette | Yellow, black and dark grey; yellow only for what matters at the moment ([visual-identity](notes/visual-identity.md#palette-yellow-black-dark-grey)) |
| Layout | Six buttons around the map. Top, left to right: find interests, record memo, mark transit. Bottom: challenges, start/stop drift, previous drifts ([visual-identity](notes/visual-identity.md#layout-six-buttons)) |
| Profile and region | The profile asks for interests; settings hold a region, the distance around the user that interest searches may cover ([profile-and-region](notes/profile-and-region.md)) |
| Fog | A light fog over every area the user hasn't visited, hiding place descriptions but never transit stops and lines; it clears as the user explores ([fog-map](notes/fog-map.md#the-fog)) |
| Main map | A live map showing all fog cleared and every memo from all drifts ([fog-map](notes/fog-map.md#the-lifetime-main-map)) |
| Drift | A drift is started and stopped by hand with the bottom-centre button; tracking runs only during one ([drifts](notes/drifts.md)) |
| Transit marking | The user marks riding by hand: one press on boarding, one on leaving ([transit-marking](notes/transit-marking.md)) |
| Memos | Voice memos, recorded from the top-centre button and tied to the place where they began ([memos](notes/memos.md)) |
| Find interests | Searches the region for places matching the profile and answers with a general area and direction, never an exact place or a route ([find-interests](notes/find-interests.md#why-vague)) |
| Challenges | Weekly and monthly challenges ([challenges](notes/challenges.md)) |
| Previous drifts | A list of every completed drift, each opening its own map ([past-drifts](notes/past-drifts.md)) |
| Privacy | Location only during a drift, the microphone only while recording, everything private by default ([privacy-and-safety](notes/privacy-and-safety.md#commitments)) |

## Open questions

Each has a recommendation. Detailed questions first; Q numbers are stable IDs, not ranks.

| Q | Question | Options | Recommendation |
| --- | --- | --- | --- |
| Q1 | Platform scope: iPhone only, or Android too? | iPhone only now; iPhone and Android from day one (Rust core); Android later | iPhone only now. Revisit when Android is on the roadmap; Q9 keeps the port contained ([platform](notes/platform.md#considered-swift-plus-a-rust-core)) |
| Q2 | Which map SDK? | MapLibre Native; MapKit; Mapbox | MapLibre Native: full style control for the dark palette and a custom fog layer, OSM vector tiles, and it runs on Android too ([platform](notes/platform.md#the-map-sdk-matters-more-than-the-language)) |
| Q3 | Where do the map tiles come from? | A hosted OSM vector tile provider; self-hosted tiles (for example PMTiles on static storage); Apple's tiles (only with MapKit) | A hosted provider to start, self-host if cost or control matters later. Depends on Q2 |
| Q4 | Where does place data for find interests come from, and how do interests map to it? | OpenStreetMap tags via Overpass (live or pre-fetched); MapKit point-of-interest search; a commercial places API | OpenStreetMap: free, and its tags cover niche interests (murals, shrines, record shops) that commercial category lists don't. Needs a mapping from each interest to tags ([find-interests](notes/find-interests.md)) |
| Q5 | Where does transit data (stops and lines) come from? | OSM transit data, shipped in the vector tiles; GTFS feeds per city | OSM in the tiles: works everywhere with no per-city setup. GTFS later if line names or ends of lines need it ([fog-map](notes/fog-map.md#what-the-fog-hides-and-what-it-doesnt)) |
| Q6 | Does the profile mean an account and a backend? | No account, everything on the device; on-device plus iCloud sync (CloudKit); our own account and server | No account: on the device only, with iCloud sync later. Fits private by default and needs no server ([privacy-and-safety](notes/privacy-and-safety.md)) |
| Q7 | How are drifts, trails and memos stored? | GRDB over SQLite; SwiftData; Core Data | GRDB: plain SQL, easy spatial queries for the fog and memo clustering, simple export |
| Q8 | How is cleared fog stored? | A grid of small cells (for example 5 m) in tiles; merged polygons; a list of trail segments re-rendered | A cell grid in tiles: clearing and drawing are cheap, the lifetime map is a union of tiles, and drift deletion (Q13) can recount cells ([fog-map](notes/fog-map.md#how-it-clears)) |
| Q9 | Code structure | One app target; an app target plus a local Swift package of UI-free logic (fog, trails, challenges) | App plus a local package: unit-testable without the Simulator, and the part that would move to Rust if Android comes ([platform](notes/platform.md#keeping-the-door-open)) |
| Q12 | Confirm the essay draft's additions and figures | Accept them all as starting values; go through them note by note; drop them and design from the owner's features only | Accept all as starting values in the tunables type (AGENTS.md rule 9), and revisit after testing on real walks. Each note lists its additions under **Provenance** and its figures under **Proposed values** |
| Q13 | When a drift is deleted, does its fog return? | Ask each time; always keep the fog; always remove it | Ask each time, with keep as the default ([past-drifts](notes/past-drifts.md#editing-and-forgetting)) |
| Q14 | Sharing in the first version? | None; per-item sharing with route trimming | None in the first version; design trimming before any sharing ships ([privacy-and-safety](notes/privacy-and-safety.md#commitments)) |
| Q15 | Where do challenges come from? | Bundled in the app and rotated by date; fetched from a server | Bundled and rotated by date: no server, works offline. Depends on Q6 ([challenges](notes/challenges.md)) |
| Q10 | Minimum iOS version | iOS 17; iOS 18; the current release only | iOS 17: `CLBackgroundActivitySession` and `CLLocationUpdate.liveUpdates` need it |
| Q11 | Formatting and lint tools | `swift-format` (ships with the toolchain); SwiftFormat plus SwiftLint | `swift-format`: no extra install. Fills in AGENTS.md rule 7 |

## Notes

- 2026-12-21: Language settled as native Swift over Swift with a Rust core: Drift is mostly platform integration (location, audio, haptics, maps), and a Rust core pays off only with Android from day one ([platform](notes/platform.md)).
