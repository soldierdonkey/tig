# general-m2-fog

Milestone 2. A light fog covers every place the user hasn't walked while drifting. Walking clears it in a soft circle, and the clearing is permanent and shown on the main map. Place names stay hidden under the fog, while street outlines and transit show through.

- **Feature:** `general` (milestone 2). Creates the feature `fog`.
- **Added:** 2026-12-21
- **Progress:** 0/11 (keep in sync with the row in [../TODO.md](../TODO.md))
- **Depends on:** [general-m1-drift](general-m1-drift.md)
- **Done when:** a simulated walk clears a band about 60 m wide that stays cleared after stopping and relaunching. Points with poor accuracy clear nothing. Rebuilding the fog from the trails gives the same cells as clearing as the user walks. The summary shows the new ground.

## Steps

- [ ] Write `docs/spec/fog.md`: the cell grid (Q3), clearing along the walking trail, the accuracy cut-off, bitmap storage, the rebuild from walking trails plus retained ground, and drawing and layer order (Q1, Q2). Move the links in the Fog, Fog storage and Main map rows of [decisions](../decisions.md#decisions) to it.
- [ ] `DriftCore`: add the cell grid and tile bitmaps, clearing a circle around a point and along the segment between two points, so that gaps between samples clear too. Add tests.
- [ ] `DriftCore`: skip clearing for points whose accuracy is worse than the cut-off tunable (30 m). Add tests.
- [ ] Storage: add the `fogTile` table and the `retainedGround` table (empty until m5). Clear cells as points arrive. Add a full rebuild from every walking trail plus retained ground, with a test that the rebuild matches clearing as the user walks.
- [ ] Draw the fog on the main map (Q1) at 40% opacity in the slot from the `main-map` spec, with a 10 m soft edge. The fog covers all cleared ground from every drift and updates live while walking. Take Simulator screenshots on the GPX walk.
- [ ] Hide place names under the fog (Q2), and keep street outlines, transit lines and stops visible through it. Take Simulator screenshots of a fogged area and a cleared one.
- [ ] Summary: add the new ground cleared on this drift (Q4).
- [ ] Performance: run a simulated walk of about 10 km and check that clearing keeps up and the map pans smoothly. Measure the time a full rebuild takes in a test, and record the figures in the feature doc.
- [ ] Checked on a phone: on a walk, the cleared band looks about one street wide, the soft edge reads as soft, and streets and transit can be read through the fog.
- [ ] Checked on a phone: names show in cleared areas and stay hidden in fogged ones, at street level and zoomed out.
- [ ] Write the feature doc `docs/features/fog.md` with its Config / tunables table. Update the feature map, the `docs/README.md` index and CHANGELOG.md.

## Files

- `Drift/`
- `DriftCore/`
- `SimulatedRoutes/`
- `docs/spec/fog.md`
- `docs/spec/main-map.md`
- `docs/features/fog.md`
- `docs/decisions.md`
- `docs/feature-map.md`
- `docs/README.md`
- `CHANGELOG.md`

## Open questions

- **Q1 (detailed): how the fog is drawn in MapLibre.** Blocks step 5.
  - (a) A fill layer from a computed shape source: one polygon over the view, with holes where `DriftCore` merges cleared cells into outlines. The soft edge is drawn as two or three inset rings of falling opacity. The geometry is unit-testable.
  - (b) A raster image per tile, rendered from the bitmaps with a blurred edge. The edge is truly soft, but it needs a local tile source.
  - (c) A custom Metal style layer that draws the bitmaps with a shader. It gives the best look and performance, and takes the most work.
  - **Recommendation:** (a) for now, moving to (c) only if (a) looks or performs poorly.
- **Q2 (detailed): how the fog hides names.** At 40% opacity, labels under the fog are still readable. Blocks step 6.
  - (a) Filter the place and POI label layers with a `within` expression to the cleared area, so names appear only where the user has walked. The fog itself only tints.
  - (b) Make the fog opaque over label layers, which hides the street outlines the fog must show.
  - (c) Hide POI labels everywhere.
  - **Recommendation:** (a). The follow-up quick choice is whether street names stay visible through the fog. The recommendation is yes, because they are part of the skeleton the user orients by.
- **Q3 (quick): the cell grid.** The recommendation is 5 m cells (well under the 10 m soft edge) in tiles of 256 × 256 cells, on a Web Mercator grid at a fixed zoom, with the cell size as a tunable. Changing it means a rebuild. Blocks step 2.
- **Q4 (quick): how new ground is shown in the summary.** The recommendation is the area in the locale's units (m² below 0.1 km², km² above), or else as street length walked through new ground. Blocks step 7.

## Notes

- 2026-12-21: Inferred: until m3 every trail segment is walking, so the rebuild uses the whole trail. m3 restricts it to walking segments.
