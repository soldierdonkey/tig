# drifts

*Rationale only: starting, running and stopping a drift. The decision is the Drift row in [decisions](../decisions.md#decisions).*

From the essay draft (section "Start drift, stop drift"), reformatted 2026-12-21.

**Provenance.** The start/stop button at the bottom centre is the owner's. The idle prompt, the short-drift prompt, the end summary and titles were added by the draft (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## Starting

The largest control in the app sits at the bottom centre. Pressing it starts a drift:

1. Location tracking begins.
2. A timer starts.
3. The three top buttons come alive ([visual-identity](visual-identity.md#layout-six-buttons)).
4. A yellow trail begins to form behind the user's position.

Pressing it again ends the drift and saves the record.

The bottom-centre spot is easy to reach with either thumb. More importantly, it makes beginning a drift **a deliberate act**. The app doesn't quietly follow the user around and announce later what it noticed: a drift exists because someone chose to start one. That has a ceremonial quality, like opening a notebook or lacing up walking shoes. It marks when ordinary movement becomes exploration.

## During a drift

The interface stays calm:

- No turn instructions, no estimated arrival, no "wrong way" warnings, because there is no wrong way.
- The screen can be locked and the phone pocketed while tracking continues.
- Taking it out again, the trail shows the shape of the wandering so far: loops, doubled-back streets, long straight stretches on a bus.

## Forgotten drifts

To keep a forgotten drift from running all night, the app gently asks whether the drift is still going when the user has stayed in one place a long time. It leaves the decision to the user: a long sit in a park may well be part of the experience.

## Stopping: the summary

Stopping brings up a short summary:

- time spent
- distance walked
- distance ridden
- new ground cleared from the fog
- number of memos recorded

The user can title the drift (*Rainy Tuesday*, *The Search for the Blue Door*) or leave the default: the date and starting neighbourhood.

The summary is spare. Drift is **not a fitness tracker**, and it never scolds anyone for a short outing or a slow pace. A twenty-minute loop around an unfamiliar block is a complete drift.

## Proposed values

| Value | Proposed | Effect |
| --- | --- | --- |
| Idle prompt | after 45 min within the same 100 m area | Asks whether the drift is still going |
| Short drift | under 2 min | On stop, asks to save or discard (catches accidental presses) |
