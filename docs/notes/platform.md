# platform

*Rationale only: the language, and the platform questions it opened. The decisions are the Language, Platform, Map SDK, Map tiles, Code structure and Storage rows in [decisions](../decisions.md#decisions).*

Written 2026-12-21, from the conversation that chose the language.

**Provenance.** The draft treated Drift mainly as a phone app, since background tracking suits a phone better than a website. The owner leaned toward native Swift or Swift plus Rust, and chose native Swift on 2026-12-21.

## Decided: native Swift

Most of Drift is platform integration, not custom computation:

| Feature | What does the work |
| --- | --- |
| Tracking with the phone locked | CoreLocation background updates (`CLBackgroundActivitySession` on iOS 17+) |
| Voice memos | AVFoundation (`AVAudioRecorder`, audio session handling) |
| Vibrations | Core Haptics, `UIFeedbackGenerator` |
| Idle and speed prompts | CoreLocation plus local notifications |
| Dark map, fog, trails, memo dots | The map SDK, plus Metal if needed |
| Saved drifts and memos | GRDB over SQLite (the Storage row) |

Each of these is a Swift-first API. The hardest bugs (background location stopping, audio session interruptions, permission states) come from iOS behaviour that another language can't help with.

The fog maths is light: clearing 30 m circles along a path and storing the result in a grid. Even years of drifting is a few hundred thousand cells, well within Swift on a phone.

## Considered: Swift plus a Rust core

A Rust core bridged with UniFFI pays off when iOS and Android must share the same logic from day one (fog clearing, trail classification, challenge progress, storage format, sync): identical fog behaviour and one set of tests.

Its costs:

- XCFrameworks, cross-compiling and two toolchains.
- Slower debugging across the boundary.
- Location, audio and haptics still native on each platform.
- Slower iteration while the design is still moving, and the figures in these notes are starting values to test.

Rejected for now: iPhone only (the Platform row), so the costs buy little.

## Keeping the door open

The chosen code structure (the Code structure row) keeps fog, trail and challenge logic in a **local Swift package with no UI code**: plain functions that take location points and return cleared cells. That is the part that would move to Rust if Android arrives, and a clean boundary makes that a contained job, not a rewrite.

## The map SDK matters more than the language

The design needs a near-black map, charcoal blocks, grey streets, transit lines always visible, and a custom fog layer ([visual-identity](visual-identity.md), [fog-map](fog-map.md)).

| Option | Fit |
| --- | --- |
| MapKit | Built in and free, but limited styling: the map can't be recoloured this closely |
| MapLibre Native | Full style control, your own vector tiles (OpenStreetMap-based), custom layers for the fog; works from Swift and also runs on Android |

MapLibre was chosen (the Map SDK row); its tiles are the Map tiles row.

## Independent of the language

- "Find interests" needs place data: settled as the POI layer of the vector tiles (the Place data row).
- Transit stops and lines: settled as OpenStreetMap transit data in the tiles (the Transit data row).
