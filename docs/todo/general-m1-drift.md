# general-m1-drift

Milestone 1. Start and stop a drift. While it runs, location is tracked even with the phone locked, the trail draws live, and everything is saved. Stopping shows the summary.

- **Feature:** `general` (milestone 1). Creates the features `storage`, `location-tracking`, `drift` and `trail`.
- **Added:** 2026-12-21
- **Progress:** 0/12 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m0-skeleton](general-m0-skeleton.md)
- **Done when:** in the Simulator, a drift started on a simulated GPX walk draws a yellow trail live. After stopping, it shows the summary and is saved, and it is still there after relaunching the app. On a phone, a walk with the phone locked in a pocket records the whole trail, and location stops when the drift stops.

## Steps

- [ ] Write the spec files `docs/spec/storage.md` (GRDB schema, migrations, file location, backups per Q4), `docs/spec/location-tracking.md` (authorization, live updates, background session, point filtering), `docs/spec/drift.md` (states, start and stop, prompts, summary, title) and `docs/spec/trail.md` (points, segments, drawing). Move the links in the Storage, Drift and Privacy rows of [decisions](../decisions.md#decisions) to them.
- [ ] Storage: add GRDB to `DriftCore`, with an `AppDatabase` type, migrations, and the `drift` and `trailPoint` tables. Add tests against an in-memory database.
- [ ] Location tracking: a service that uses `CLLocationUpdate.liveUpdates` with a `CLBackgroundActivitySession`, runs only while a drift is running, and keeps points according to the filtering tunables (Q3). Ask for When In Use authorization at the first drift start, and add the background location mode and the usage string. If location is denied, the drift doesn't start, and a calm message points to Settings.
- [ ] Start and stop: the bottom-centre button starts a drift, starts the timer, puts the yellow ring on the button, lights up the top row and gives a short vibration. Pressing it again stops the drift. A running drift is saved as running, so if the app is killed the drift resumes on relaunch.
- [ ] Trail: write points to storage as they arrive. Draw the current drift's trail live as a yellow line with a yellow position dot, and centre the camera on the user when a drift starts.
- [ ] Add `SimulatedRoutes/` with a GPX walk of about 2 km, and a way to run it from the scheme. Add core tests for trail distance and point filtering.
- [ ] Summary on stop: time spent and distance walked, in the units of Q5 (later milestones add distance ridden, new ground and memo count). Include a title field whose default is the date and the starting neighbourhood (Q2).
- [ ] Short-drift prompt: a drift stopped before the short-drift tunable (2 min) asks whether to save or discard it.
- [ ] Idle prompt: after 45 min within the same 100 m area, ask whether the drift is still going, delivered as Q1 decides. Use tunables for both figures.
- [ ] Checked on a phone: a walk of 30 min or more with the phone locked in a pocket. The trail is complete, the location indicator shows only while the drift runs, the vibrations can be felt, and battery use over the walk is noted.
- [ ] Checked on a phone: the idle prompt arrives after a long sit, and a drift whose app was killed resumes.
- [ ] Write the feature docs for `storage`, `location-tracking`, `drift` and `trail`, with their Config / tunables tables. Update the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `SimulatedRoutes/`
- `docs/spec/storage.md`
- `docs/spec/location-tracking.md`
- `docs/spec/drift.md`
- `docs/spec/trail.md`
- `docs/features/storage.md`
- `docs/features/location-tracking.md`
- `docs/features/drift.md`
- `docs/features/trail.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (detailed): how the idle prompt reaches a pocketed phone.** The speed prompt in m3 will reuse the answer. Blocks step 9.
  - (a) A local notification. Notification permission is asked at the first drift start, with a one-line reason, and if it is declined the prompt falls back to (b).
  - (b) Only in the app, the next time it is opened. A forgotten drift can still run all night.
  - (c) No prompt: after the idle time, the drift ends on its own. This takes the decision away from the user, which the [drifts](../notes/drifts.md#forgotten-drifts) note rules out.
  - **Recommendation:** (a).
- **Q2 (detailed): where the starting neighbourhood in the default title comes from.** Blocks step 7.
  - (a) The `place` layer of the vector tiles (neighbourhood and suburb names). Nothing is sent beyond the tile requests, as with the Place data row.
  - (b) `CLGeocoder` reverse geocoding. It is more accurate, but it sends the start point to Apple.
  - (c) The date only.
  - **Recommendation:** (a).
- **Q3 (quick): which location points are kept.** The recommendation is to keep points with horizontal accuracy of 30 m or better (the fog cut-off) that are at least 5 m apart, both as tunables. Blocks step 3.
- **Q4 (detailed): whether the database and memos go into the user's device backups.** Blocks step 2.
  - (a) Include them in the user's iCloud or computer backup. Years of cleared fog survive a new phone, and the backup belongs to the user, not to a Drift server.
  - (b) Exclude them. Nothing leaves the phone in any form, but a lost phone loses everything.
  - **Recommendation:** (a). Export (m5) remains the explicit copy.
- **Q5 (quick): distance units.** Follow the device locale (recommended), or always use kilometres. Blocks step 7.

## Notes

- 2026-12-21: Inferred: When In Use authorization with `CLBackgroundActivitySession` is enough for tracking with the phone locked, so the app never asks for Always (the Minimum iOS row).
- 2026-12-21: Inferred: the system's location indicator and the yellow ring on the start/stop button are the "visible indicator" of [privacy-and-safety](../notes/privacy-and-safety.md#commitments) commitment 1.
- 2026-12-21: Inferred: until m3, every point is walking. The `trail` spec defines segments now so that m3 adds riding without a data migration.
