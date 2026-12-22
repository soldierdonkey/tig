# general-m6-find-interests

Milestone 6. A brief profile on first launch asks for interests, and settings hold the region. During a drift, the top-left button searches the region for places that match and answers with a soft patch, an edge arrow, a compass direction and a rough walking time.

- **Feature:** `general` (milestone 6). Creates the features `profile-and-region` and `find-interests`.
- **Added:** 2026-12-21
- **Progress:** 0/11 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m1-drift](general-m1-drift.md); the map layers from [general-m2-fog](general-m2-fog.md)
- **Done when:** a new user picks 3–8 interests at first launch. During a drift, pressing find interests shows a patch about 300 m across around a cluster of matching places within the region, with a sentence such as "something for lovers of old coffee houses to the southwest, roughly ten minutes away on foot". The suggestion fades on a second press or when the drift stops.

## Steps

- [ ] Write the spec files `docs/spec/profile-and-region.md` and `docs/spec/find-interests.md`. Move the links in the Profile and region, Find interests and Place data rows of [decisions](../decisions.md#decisions) to them.
- [ ] `DriftCore`: add the bundled table that maps each interest to OpenMapTiles POI classes and subclasses, limited to the interests chosen in Q1. Add tests.
- [ ] Profile at first launch: a brief setup to pick 3–8 interests (Q5). It reminds newcomers that turning back is always allowed ([privacy-and-safety](../notes/privacy-and-safety.md#safety-on-the-street)). Stored on the device.
- [ ] Settings: a region radius slider from 500 m to 15 km (default 2 km), interest editing, and delete all data moved here if m5 put it elsewhere. Use tunables for the figures.
- [ ] Search: read POIs within the region from the vector tiles (Q2) and group matches into clusters. Choose one cluster (Q3). Add tests with fixture tiles.
- [ ] Suggestion: a soft yellow patch about 300 m across around the cluster, an arrow at the screen edge when the patch is off screen, and a sentence giving one of 8 compass directions and a walking time rounded to 5 min. It fades on the next press or when the drift stops. The button works only during a drift. Use tunables for the figures.
- [ ] No match in the region: a quiet message that suggests widening the region, with no alerts.
- [ ] Take Simulator screenshots of the first-launch profile, the settings screen and a suggestion with the edge arrow.
- [ ] Checked on a phone: the sentence and the patch read at a glance, and the direction and walking time feel right on the street.
- [ ] Checked on a phone: a search at the full 15 km region answers quickly, and its data use is noted.
- [ ] Write the feature docs `docs/features/profile-and-region.md` and `docs/features/find-interests.md` with their Config / tunables tables. Update the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `docs/spec/profile-and-region.md`
- `docs/spec/find-interests.md`
- `docs/features/profile-and-region.md`
- `docs/features/find-interests.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (detailed): which interests ship first.** Several of the example interests ([profile-and-region](../notes/profile-and-region.md#interests)), such as old neon signs and brutalist concrete, have no POI class in the standard OpenMapTiles schema. Waterfronts are water features, not POIs. Blocks steps 2 and 3.
  - (a) Offer only the interests the standard tiles can answer, and add the rest with self-built tiles (the Map tiles row).
  - (b) Offer all the examples, and approximate the ones with no class.
  - **Recommendation:** (a). An interest that can never match would make find interests look broken.
- **Q2 (detailed): how the region's POIs are read.** MapLibre queries only the tiles loaded for the view, POIs are in zoom 14 tiles, and a 15 km region covers hundreds of them. Blocks step 5.
  - (a) Fetch the region's zoom 14 tiles directly, nearest first, decode them in `DriftCore`, cache them, and stop at the first good cluster. The sub-choice is a small hand-written vector tile decoder or a package dependency.
  - (b) Search only the tiles loaded on screen. This ignores the region setting.
  - **Recommendation:** (a), with a hand-written decoder, so that no new dependency is added.
- **Q3 (quick): which cluster is offered.** The nearest cluster with enough matches (recommended: it fits the rough walking time), a random one within the region, or the densest. Whether pressing again after the patch fades offers a different cluster is part of this choice. Blocks step 5.
- **Q4 (quick): the transit-stop hint for a cluster across a river or highway** ([find-interests](../notes/find-interests.md#the-patch)). Leave it for after this milestone (recommended: detecting barriers is a project of its own), or build it now.
- **Q5 (quick): what the profile asks beyond interests.** Interests only (recommended: there is no account, so a name has no use), or a display name too. Blocks step 3.

## Notes

- 2026-12-21: Inferred: the profile is the first-launch flow, so newcomers see the safety reminder there.
