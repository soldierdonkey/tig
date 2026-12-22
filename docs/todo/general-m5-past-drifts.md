# general-m5-past-drifts

Milestone 5. The bottom-right button opens the list of every completed drift, and each drift opens its own map with memo playback. The user can rename, correct walking and riding, delete, and export or delete all their data.

- **Feature:** `general` (milestone 5). Creates the feature `past-drifts`.
- **Added:** 2026-12-21
- **Progress:** 0/12 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m3-transit](general-m3-transit.md), [general-m4-memos](general-m4-memos.md)
- **Done when:** the list shows every saved drift, newest first, with a route-shape thumbnail. A drift's map plays its memos in order. Switching a stretch between walking and riding updates the fog. Deleting a drift asks about its fog and keeps it by default as retained ground. All data can be exported and deleted.

## Steps

- [ ] Write `docs/spec/past-drifts.md`: the list, one drift's map, play in order, corrections, deleting, export. Move the links in the Previous drifts and Deleting a drift rows of [decisions](../decisions.md#decisions) to it.
- [ ] List: the bottom-right button opens every completed drift, newest first. Each entry shows its title, date, a small image of the route's shape (drawn from the trail, no tiles) and a few figures (Q3).
- [ ] One drift's map: its walking trail solid and riding dashed, with memo dots that play on tap.
- [ ] Play in order: the memos play in sequence while a small marker travels the route.
- [ ] Editing: rename a drift, and delete individual memos.
- [ ] Corrections: select a stretch of trail (Q2) and switch it between walking and riding. The fog is rebuilt afterwards. Add tests.
- [ ] Delete a drift: ask whether the fog it cleared returns, with keeping it as the default. Either way, the trail and memos are deleted. Keeping writes the drift's cleared cells to `retainedGround`, with no times, order or link to the drift. Confirm once, naming the memo count (Q5). Add tests, including a rebuild.
- [ ] Export all data (Q1) through the share sheet ([privacy-and-safety](../notes/privacy-and-safety.md#commitments) commitment 5).
- [ ] Delete all data: drifts, memos, fog and retained ground, after a clear confirmation (where it lives: Q4).
- [ ] Take Simulator screenshots of the list, one drift's map and a correction.
- [ ] Checked on a phone: play in order with real memos, a correction on a real ride, and opening the exported file on a computer.
- [ ] Write the feature doc `docs/features/past-drifts.md`. Update the `fog`, `trail` and `memos` docs, the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `docs/spec/past-drifts.md`
- `docs/spec/fog.md`
- `docs/features/past-drifts.md`
- `docs/features/fog.md`
- `docs/features/trail.md`
- `docs/features/memos.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (detailed): the export format.** Blocks step 8.
  - (a) One zip file with a GPX file per drift (walking and riding as separate track segments), the memo audio files, and a JSON file of titles, memo places and metadata.
  - (b) JSON and audio only.
  - (c) GPX only, without memos.
  - **Recommendation:** (a). GPX opens in other map apps, and the JSON keeps what GPX can't.
- **Q2 (detailed): how a stretch of trail is selected for a correction.** Blocks step 6.
  - (a) Two handles dragged along the trail.
  - (b) Tap a stretch between two pauses or memos.
  - (c) A time-range scrubber under the map.
  - **Recommendation:** (a). It is direct and works on a stretch of any length.
- **Q3 (quick): the figures in a list entry.** Duration and distance walked (recommended: spare, not a fitness tracker), or those plus new ground and memo count. Blocks step 2.
- **Q4 (quick): where delete all data lives.** In a menu on the drift list now, moving to settings in m6 (recommended), or wait for the settings screen in m6. Blocks step 9.
- **Q5 (quick): confirming deletion of a drift with memos.** One confirmation that names the memo count (recommended), or a separate confirmation for the memos. Blocks step 7.

## Notes

- 2026-12-21: Inferred: the export and delete-all steps sit here because the archive is where users manage their data. Search and filters stay in [Ideas for later](../roadmap.md#ideas-for-later).
