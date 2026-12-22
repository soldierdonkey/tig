# general-m4-memos

Milestone 4. The top-centre button records a voice memo tied to the place where it began. Memos show as yellow dots on the trail and on the main map, and tapping a dot plays the memo.

- **Feature:** `general` (milestone 4). Creates the feature `memos`.
- **Added:** 2026-12-21
- **Progress:** 0/11 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m1-drift](general-m1-drift.md); the main map layers from [general-m2-fog](general-m2-fog.md)
- **Done when:** during a drift, two presses record a memo pinned to the first press's location. It shows as a yellow dot and plays on tap, with its date and drift. Nearby dots cluster when zoomed out. The microphone is on only between the two presses.

## Steps

- [ ] Write `docs/spec/memos.md`: recording, limits, storage, the dots and clustering, renaming and deleting. Move the link in the Memos row of [decisions](../decisions.md#decisions) to it.
- [ ] Storage: add a `memo` table (drift, start coordinate, start time, duration, title, file name) with audio files in the app container (format per Q1). Add tests.
- [ ] Recording: the top-centre button works during a drift. Ask for microphone permission at the first press, and record with `AVAudioRecorder` only between the two presses. The memo's place is the latest fix at the first press. An interruption such as a phone call ends the memo and saves it. Stopping the drift ends a running memo (Q2). Recording continues or stops when the phone locks, as Q3 decides.
- [ ] While recording, show an unmistakable indicator and a running count of seconds, and vibrate on start and stop. Give a quiet warning 30 s before the 5 min limit, and discard recordings under 2 s. Use tunables for the figures.
- [ ] The first time a memo is recorded, remind the user to be considerate when recording near other people (Q4, [privacy-and-safety](../notes/privacy-and-safety.md#commitments)).
- [ ] Map: draw memo dots on the current drift's trail and on the main map. Tapping a dot plays the memo and shows its date and the drift's title. Zoomed out, nearby dots gather into one marker with a count.
- [ ] Rename and delete a memo from its dot. Deleting removes the audio file.
- [ ] Summary: add the number of memos recorded.
- [ ] Checked on a phone: record while walking, with the phone pocketed and locked. The indicator is unmistakable, a call interrupts cleanly, and playback is clear with street noise.
- [ ] Checked on a phone: the microphone indicator in the status bar shows only while recording.
- [ ] Write the feature doc `docs/features/memos.md` with its Config / tunables table. Update the `drift` and `main-map` docs, the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `docs/spec/memos.md`
- `docs/spec/main-map.md`
- `docs/features/memos.md`
- `docs/features/drift.md`
- `docs/features/main-map.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (quick): audio format.** AAC in `.m4a`, mono, about 64 kbit/s (recommended: about 2.4 MB for a 5 min memo, and plays everywhere), or a higher quality for street sounds. Blocks step 2.
- **Q2 (quick): a memo still recording when the drift stops.** Stop it and save it (recommended), or ask the user. Blocks step 3.
- **Q3 (detailed): whether recording continues when the phone locks.** This touches the microphone, so it is a privacy question. Blocks step 3.
  - (a) Continue, using the audio background mode. Users pocket the phone while they talk. The microphone is still on only between the two presses, and the system's indicator shows it.
  - (b) Stop and save when the phone locks.
  - **Recommendation:** (a).
- **Q4 (quick): how often the consideration reminder shows.** Once, at the first memo (recommended: it is a reminder, not a nag), or every time. Blocks step 5.

## Notes

- 2026-12-21: Inferred: memos can only be recorded during a drift, since the top row is for a drift in progress ([visual-identity](../notes/visual-identity.md#layout-six-buttons)).
