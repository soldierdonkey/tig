# visual-identity

*Rationale only: the palette, type and button layout, and why. The decisions are the Palette and Layout rows in [decisions](../decisions.md#decisions).*

From the essay draft, reformatted 2026-12-21.

**Provenance.** The three colours and the six button positions are the owner's. Naming the yellow *yamabuki*, the colour roles, the typography, icon and vibration details, and the dimmed top row were added by the draft (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## Palette: yellow, black, dark grey

| Colour | Role |
| --- | --- |
| Yellow (*yamabuki*) | Only what matters at this moment: the user's position, the current drift's trail, the active button, memo markers |
| Black | The foundation: the map background is near black |
| Dark grey | Separates panels, roads and inactive controls without the harshness of a white divider. Building blocks are a deep charcoal; streets are lighter greys |

*Yamabuki* is a traditional Japanese colour named for the golden blossoms of the kerria shrub. It is richer and slightly more orange than lemon yellow: warm enough to feel inviting, strong enough to read in sunlight.

### Why these colours

Yellow and black are the colours of platform edges, crossing barriers, taxi signs and wayfinding boards: a city telling people to pay attention. Drift softens that language and gives it room to breathe.

### Restraint

The yellow works because it is rare. If everything were bright, nothing would stand out, and the user would have to study the screen. Because yellow is sparing, a glance is enough:

- A yellow ring around the middle button means a drift is running.
- A yellow line across the dark map shows where the walk has been.

The screen should be readable in the time it takes to wait for a crossing signal.

### Why dark

- Comfortable at night, when many of the best drifts happen.
- On many phones (OLED) a mostly black screen draws less power. That matters for an app that may track location and record audio for hours.

## Type and touch

- Short labels in a clean sans serif, large enough to read standing on a moving bus.
- Simple icon shapes with generous touch areas, pressable with one thumb while the other hand holds a rail.
- Short vibrations confirm state changes so the user need not look ([transit-marking](transit-marking.md#making-the-state-obvious)).

## Layout: six buttons

Six buttons frame the map, three along the top and three along the bottom. The arrangement is symmetrical and easy to learn.

| Position | Left | Centre | Right |
| --- | --- | --- | --- |
| Top: tools for a drift in progress | [Find interests](find-interests.md) | [Record memo](memos.md) | [Mark transit](transit-marking.md) |
| Bottom: available any time | [Challenges](challenges.md) | [Start / stop drift](drifts.md) (largest) | [Previous drifts](past-drifts.md) |

Until a drift begins, the top row rests in dark grey. When it starts they light up, as if the app were waking with the walk.
