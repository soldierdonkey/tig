# general-m7-challenges

Milestone 7. The bottom-left button shows the weekly and monthly challenges running now, with a short description, the time remaining and progress. Completing a challenge earns a yellow stamp. There are no rankings, and ignoring challenges costs nothing.

- **Feature:** `general` (milestone 7). Creates the feature `challenges`.
- **Added:** 2026-12-21
- **Progress:** 0/10 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m3-transit](general-m3-transit.md), [general-m4-memos](general-m4-memos.md)
- **Done when:** for any given date, the same 3 weekly and 2 monthly challenges show (weekly from Monday, monthly from the 1st). Those the app can check fill in from drifts, transit markings, memos and fog. The rest complete with a tap on done. Each completed challenge adds a stamp to the collection.

## Steps

- [ ] Write `docs/spec/challenges.md`: the bundled pool, rotation by date, the kinds of check, progress and stamps. Move the link in the Challenges row of [decisions](../decisions.md#decisions) to it.
- [ ] `DriftCore`: add a challenge model with a period, a description and a kind of check (measured by the app, or done by tap). Rotate the bundled pool deterministically by date: 3 weekly from Monday and 2 monthly from the 1st. Use tunables for the counts. Add tests with fixed dates.
- [ ] Write the bundled pool (Q1, Q2). It must meet [what makes a good challenge](../notes/challenges.md#what-makes-a-good-challenge): no purchase, no private property, nothing unsafe, and achievable with different abilities and different access to transit.
- [ ] Progress: measure what the app can check from drifts, riding segments, memos and new fog within the period (Q4), for example the 0.5 km² monthly fog goal. Add tests.
- [ ] Challenges screen from the bottom-left button: the running challenges, each with a short description, the time remaining and progress, and a done button for those the app can't check.
- [ ] Stamps: a completed challenge earns a yellow stamp (Q3), and the stamp collection can be opened from the challenges screen.
- [ ] Take Simulator screenshots of the challenges screen, a challenge in progress and the stamp collection.
- [ ] Checked on a phone: the screen reads at a glance, and a weekly challenge completed on a real drift fills in.
- [ ] Checked by the owner: the bundled pool's wording and choices.
- [ ] Write the feature doc `docs/features/challenges.md` with its Config / tunables table. Update the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `docs/spec/challenges.md`
- `docs/features/challenges.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (detailed): the size of the first bundled pool.** With 3 weekly and 2 monthly challenges at a time, the draft's eight examples ([challenges](../notes/challenges.md)) repeat within weeks. Blocks step 3.
  - (a) About 20 weekly and 8 monthly challenges, including the examples, so that the pool lasts several months before repeating.
  - (b) The eight examples only.
  - (c) A larger pool, written later with the owner.
  - **Recommendation:** (a), with the owner reviewing the wording (step 9).
- **Q2 (detailed): "Drift once in each of the four directions from home" needs a home location, which the app never stores.** Blocks step 3.
  - (a) Keep it as a challenge completed by tapping done.
  - (b) Reword it as "from where your first drift of the month began".
  - (c) Drop it.
  - **Recommendation:** (a). Storing home goes against [privacy-and-safety](../notes/privacy-and-safety.md#whats-at-stake).
- **Q3 (quick): the stamp design.** One drawn stamp shape with a symbol and the challenge's name in yamabuki (recommended: one design to get right), or unique art per challenge. Blocks step 6.
- **Q4 (quick): what counts toward progress.** Only drifts within the challenge's period (recommended), or anything since the challenge was first shown. Blocks step 4.

## Notes

- 2026-12-21: Inferred: challenges send no notifications. They wait behind their button, like find interests ([concept](../notes/concept.md#the-central-tension)).
- 2026-12-21: Inferred: "visit the final stop on three lines", "ride a line you have never taken" and the other challenges that need line data or judgement are completed by tapping done. The standard tiles have no line ends (the Transit data row).
