# fog-map

*Rationale only: the live map, the fog of the unvisited, and the lifetime map. The decisions are the Fog and Main map rows in [decisions](../decisions.md#decisions).*

From the essay draft (sections "The living map and the fog" and the lifetime main map), reformatted 2026-12-21.

**Provenance.** The live map, a light fog over unvisited areas that hides place descriptions but not transit, and the main map holding every drift's cleared fog and memos are the owner's. Clearing in a circle that stays cleared, only walking clearing fog, tap-to-play on the map, memo clustering, and all figures were added by the draft (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## The living map

The main screen is a real-time map and the heart of the experience:

- The user's position is a yellow point that moves as they move.
- Streets, rail lines and stops are shades of grey on black ([visual-identity](visual-identity.md)).
- A light fog lies over every area the user has never visited.

## The fog

Anyone who has played an exploration game where the map reveals itself as you travel will know the idea. Here the world is real. The blank spaces are streets other people walk every day that remain, for this user, unknown. The fog makes that personal ignorance visible, and turns it into an invitation.

### What the fog hides, and what it doesn't

| Hidden | Always visible |
| --- | --- |
| Names, details and hints of what lies inside a block | Transit stops and lines |
| | The faint outline of streets |

This distinction is vital. A drifter needs to know that a tram runs east from the next corner, a subway station is near, or a bus loops back toward home. Hiding that would turn playful uncertainty into a real problem. **The city's skeleton stays in view; its flesh waits to be discovered.**

The fog is light, not solid: street outlines show through so the user can orient themselves and doesn't feel trapped.

### Why it changes decisions

A conventional map invites judging a neighbourhood before going: ratings, photos, opening hours. Drift removes that shortcut. Looking at a fogged district, the user sees only that a line passes through it and that a stop has a name. The only way to learn more is to go.

Because the map is live, it rewards small detours. At a corner, the block to the left is still hazy while the one ahead is clear. Turning left costs a few minutes and changes the map permanently. Many good drifts are made of such choices, each too minor to plan and each able to lead somewhere unexpected.

### How it clears

- It clears in a soft circle around the user as they walk, and **the clearing stays**.
- **Only walking clears fog.** A train crossing a district at speed shows very little of it, and the app shouldn't pretend otherwise. Stepping off and exploring on foot earns the reveal. Transit is still how the user reaches the fog's edge ([transit-marking](transit-marking.md)).
- Retracing a route clears nothing new. Standing still reveals only the circle around the user.
- If location accuracy is worse than the clearing radius, clearing pauses until the signal improves, so a stray reading can't open streets nobody visited.

### A portrait of a life in the city

Over weeks and months the map becomes a portrait: a bright, dense area around home and work, a few thin fingers along familiar routes, and then, as drifting takes hold, new islands in places the user once only passed beneath. An island around a distant station may connect to the rest of the map only by a rail line: evidence of a ride taken on a whim.

## Proposed values

| Value | Proposed | Effect |
| --- | --- | --- |
| Clearing radius | 30 m | A path about 60 m wide: the buildings on both sides of most streets, not the next block |
| Soft edge | 10 m beyond the radius | The cleared edge fades out |
| Fog opacity | 40% | Light enough for street outlines to show through |
| Accuracy cut-off | worse than 30 m pauses clearing | |
| Clearing while riding | none | |

Worked scale: a one-kilometre walk through new streets clears about 0.06 km². A 3 km-radius region covers about 28 km², so that walk reveals about 0.2% of it. There is plenty left to find.

## The lifetime main map

The main map holds the user's whole history, not just the current drift:

- Every patch of fog cleared on any drift stays clear, combined into one continuous picture of everywhere the user has walked while drifting.
- Every voice memo ever recorded appears as a small yellow dot where it began ([memos](memos.md)).
- Tapping a dot plays the memo and shows its date and the drift it came from. No trip to the archive is needed.
- Zoomed out, nearby dots gather into one marker with a count, and separate again on zooming in.

Walking past an old memo, a user can stop and hear what they thought the last time they stood there.

## Settled

The map SDK, tiles and transit data, how cleared fog is stored, and whether deleting a drift returns its fog are the Map SDK, Map tiles, Transit data, Fog storage and Deleting a drift rows in [decisions](../decisions.md#decisions).
