# Vision

What Drift is and what it should feel like. Design decisions are in [decisions.md](decisions.md); the reasoning is in [notes/](notes/).

## What it is

A phone app for getting lost on purpose: for transit riders, walkers, and anyone willing to take the long way. It doesn't tell the user where to go. It gives just enough information to start moving and just enough structure to remember what happened. Closer to a field journal that knows where you are than to a navigation app or a travel guide ([concept](notes/concept.md)).

## What it should feel like

- **Quiet.** Useful in small moments, silent the rest of the time. Every feature is judged by whether it helps the user look up at the city or only makes the screen more interesting ([concept](notes/concept.md#the-central-tension)).
- **Uncertain, in measure.** The fog hides what a place is like but shows how to reach it; the interest finder points at a neighbourhood, never a door ([fog-map](notes/fog-map.md), [find-interests](notes/find-interests.md)).
- **Readable at a glance.** Near black, with yellow only for what matters now. Readable while waiting for a crossing signal, usable with one thumb on a moving bus ([visual-identity](notes/visual-identity.md)).
- **Personal.** No rankings, no scolding, no wrong way. A twenty-minute loop is a complete drift ([drifts](notes/drifts.md), [challenges](notes/challenges.md)).
- **Remembered.** Voice memos pinned to places, and a map that slowly becomes a portrait of a life in the city ([memos](notes/memos.md), [past-drifts](notes/past-drifts.md)).

## Priorities

- **Trust.** Location only during a drift, the microphone only while recording, private by default ([privacy-and-safety](notes/privacy-and-safety.md)).
- **Battery.** Drifts last hours with tracking and recording; the dark screen and lean tracking matter.
- **Native.** Swift and Apple's frameworks, iPhone only for now ([platform](notes/platform.md)).
