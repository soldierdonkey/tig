# privacy-and-safety

*Rationale only: why trust shapes the design from the start. The decision is the Privacy row in [decisions](../decisions.md#decisions); AGENTS.md treats it as a design rule.*

From the essay draft (section "Trust on the move"), reformatted 2026-12-21.

**Provenance.** Added by the draft; the owner's notes did not cover it (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## What's at stake

An app that records where a person goes and what they say must earn a high level of trust:

- A collection of drifts can reveal where someone lives, when they are away, and which places they visit regularly.
- Voice memos may include other people's voices.

These shape the design from the beginning, not as a later feature.

## Commitments

1. **Location only during a drift.** Tracking runs only while a drift is running, and a visible indicator shows that it is.
2. **Microphone only while recording.** Audio is captured only while the memo button is active ([memos](memos.md#trust)).
3. **Private by default.** Drifts and recordings are private.
4. **Sharing is deliberate.** If sharing is ever offered, it is a separate choice for each item, with the option to trim the start and end of a route so a home address isn't exposed. The first version has no sharing (the Sharing row in [decisions](../decisions.md#decisions)).
5. **Export and delete.** Users can export or delete their data without difficulty.
6. **Consideration.** Users are reminded to be considerate when recording near other people.

## Safety on the street

- The fog should never tempt anyone to treat an unknown area carelessly.
- Short vibrations and large buttons help users keep their eyes on their surroundings ([visual-identity](visual-identity.md#type-and-touch)).
- Newcomers are reminded that **turning back is always allowed**, and that a drift followed with common sense is a better drift.
- Challenges never require being anywhere unsafe ([challenges](challenges.md#what-makes-a-good-challenge)).
