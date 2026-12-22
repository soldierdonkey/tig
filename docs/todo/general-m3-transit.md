# general-m3-transit

Milestone 3. The top-right button marks riding: one press on boarding, one on leaving. Riding is drawn dashed, clears no fog and counts as distance ridden. A burst of speed with the button unpressed asks whether the user has boarded something.

- **Feature:** `general` (milestone 3). Creates the feature `transit-marking`.
- **Added:** 2026-12-21
- **Progress:** 0/10 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m2-fog](general-m2-fog.md)
- **Done when:** on a simulated walk–ride–walk route, the ride draws dashed and clears no fog. The summary splits distance walked and distance ridden. Riding fast without pressing the button brings up the speed prompt.

## Steps

- [ ] Write `docs/spec/transit-marking.md`, and add riding segments to `docs/spec/trail.md`. Move the link in the Transit marking row of [decisions](../decisions.md#decisions) to it.
- [ ] Storage: add riding segments (start and end time within a drift), with walking as everything else. Add tests for classifying points by segment.
- [ ] Button: the top-right button works during a drift. It shows a vehicle icon, fills with yellow while riding and stays lit, and gives a short vibration on each change. Stopping the drift closes an open riding segment.
- [ ] Drawing: walking is a solid yellow line and riding is dashed. When the signal is lost while riding (underground), join the boarding point to the next fix with a straight dashed line.
- [ ] Fog: riding clears nothing, and the rebuild uses walking segments only. Add tests.
- [ ] Summary: add distance ridden, and make distance walked exclude riding.
- [ ] Speed prompt: above 20 km/h for more than 1 min with the button unpressed, ask whether the user has boarded something. It asks and never assumes, uses the delivery from m1's Q1, and follows Q1 and Q2 below. Use tunables for the figures.
- [ ] Add a walk–ride–walk GPX route to `SimulatedRoutes/`, and take Simulator screenshots of the dashed ride and of the uncleared fog along it.
- [ ] Checked on a phone: on a real ride, the button and vibrations are clear without looking, an underground stretch draws as a dashed join, and the speed prompt comes on a bus or train ridden without pressing the button.
- [ ] Write the feature doc `docs/features/transit-marking.md` with its Config / tunables table. Update the `trail` and `fog` docs, the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `SimulatedRoutes/`
- `docs/spec/transit-marking.md`
- `docs/spec/trail.md`
- `docs/features/transit-marking.md`
- `docs/features/trail.md`
- `docs/features/fog.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (quick): when riding starts after a yes to the speed prompt.** From the moment the burst of speed began (recommended, so the record matches what happened and no fog is cleared along the ride), or from the tap. Blocks step 7.
- **Q2 (quick): how often the speed prompt may come.** The recommendation is once per fast stretch, not again until the user has been at walking pace for a cooldown tunable (5 min). The alternative is every time the threshold is crossed. Blocks step 7.

## Notes

- 2026-12-21: Inferred: the transit button works only during a drift, like the rest of the top row ([visual-identity](../notes/visual-identity.md#layout-six-buttons)).
