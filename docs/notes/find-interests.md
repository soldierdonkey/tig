# find-interests

*Rationale only: a compass, not a route. The decision is the Find interests row in [decisions](../decisions.md#decisions).*

From the essay draft (section "Find interests: a compass, not a route"), reformatted 2026-12-21.

**Provenance.** A search of the region for places matching the profile's interests, answered with a vague area and direction instead of an exact spot, is the owner's. The soft patch with an edge arrow, the rough walking time, the suggested stop, and the figures were added by the draft (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## The button

The top-left button answers the question every wanderer eventually asks: *where next?* It searches the user's region ([profile-and-region](profile-and-region.md)) for places matching their interests. What it returns is deliberately vague. Instead of a pin and directions, Drift offers a **general vicinity and a direction**:

> There is something for lovers of old coffee houses to the southwest, roughly ten minutes away on foot.

At the same time an arrow glows at the edge of the screen and a soft yellow patch marks the broad area.

## Why vague

An exact location turns the drift back into an errand: the user follows the shortest path, arrives, and ignores everything on the way. A general area keeps the act of searching. The user chooses which street to take, looks in windows, follows hunches. They may find the coffee house the app had in mind, a different one, or a workshop that makes paper lanterns, and never reach the yellow patch at all. **Any of these counts as success.**

## The patch

- Several blocks across: room for discovery, small enough to aim at.
- Where possible, drawn around a **cluster** of matching places, not a single one. That improves the odds something rewarding turns up, and softens it if one shop is closed.
- If the nearest match is across a river or a highway, the app can mention a transit stop leading that way, using stops already visible on the map ([fog-map](fog-map.md#what-the-fog-hides-and-what-it-doesnt)).

## Restraint

- It waits to be pressed.
- It sends **no stream of alerts** about every matching business the user passes. A drifter interrupted every two minutes is no longer drifting.
- The suggestion fades when the user presses the button again or ends the drift.

## Proposed values

| Value | Proposed |
| --- | --- |
| Patch size | about 300 m across |
| Direction | one of 8 compass points |
| Walking time | rounded to the nearest 5 min |

## Example: Mika

Her old map would have listed highly rated rooftop cafés sorted by distance, each with a hundred photographs. Drift tells her only that there may be a good view to the north. She spends twenty minutes finding stairways, passes a tiny shop selling fountain-pen ink, records a memo about it, and emerges on the top level of a public parking structure just as the light turns orange. No list would have sent her there.

## Settled

Where the place data comes from, and how interests map to it, is the Place data row in [decisions](../decisions.md#decisions).
