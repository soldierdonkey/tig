# transit-marking

*Rationale only: why riding is marked by hand, and how. The decision is the Transit marking row in [decisions](../decisions.md#decisions).*

From the essay draft (section "Knowing when you are riding"), reformatted 2026-12-21.

**Provenance.** The top-right button pressed on boarding and again on leaving is the owner's. Solid and dashed lines, corrections after the fact, the speed prompt, and handling for lost signal underground were added by the draft (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## The button

The user presses the top-right button when boarding a train, bus, tram or ferry, and again when getting off. Between the two taps, Drift records the journey as **riding**. Everything else in the drift is **walking**.

## Why the distinction matters

- **Honest distances.** Eight kilometres on a subway is very different from eight on foot.
- **A legible map.** Walking is a solid yellow trail; riding is a dashed line.
- **The fog rule.** Only walking clears fog ([fog-map](fog-map.md#how-it-clears)).
- **Challenges** can refer to transit directly: try a new line, ride one to the end ([challenges](challenges.md)).

## Why manual, not detected

A manual button might seem old-fashioned when phones can often guess how their owners move. But guessing is imperfect:

- A bus crawling through traffic can look like a brisk walk.
- A train stopped in a tunnel can look like nothing at all.
- Location signals underground are often weak or absent.

Two taps from the person who actually knows settle it. The act also reinforces the rhythm of a drift: getting on and getting off are often the moments when an outing changes character.

## Making the state obvious

- On foot, the button shows a simple vehicle icon.
- Pressed, it fills with yellow and stays lit until pressed again.
- A short vibration confirms each change, so the user needn't look closely.
- When the signal disappears underground, the app joins the boarding point to the leaving point with a dashed line and waits for the location to return.

## When people forget

People will forget, especially when running for a closing door:

- **Corrections after the fact.** In a saved drift, the user can select a stretch of trail and switch it between walking and riding ([past-drifts](past-drifts.md#editing-and-forgetting)).
- **A speed prompt.** If the app sees a sudden burst of speed with the button unpressed, it may quietly ask whether the user has boarded something. It **asks rather than assumes**, leaving the record in the hands of the person who made it.

## Proposed values

| Value | Proposed | Effect |
| --- | --- | --- |
| Speed prompt | above 20 km/h for more than 1 min | Well beyond walking pace; asks whether the user boarded something |
