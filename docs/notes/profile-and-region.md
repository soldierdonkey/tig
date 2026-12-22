# profile-and-region

*Rationale only: what setup asks for and why it stays short. The decision is the Profile and region row in [decisions](../decisions.md#decisions).*

From the essay draft (section "Setting out: interests and boundaries"), reformatted 2026-12-21.

**Provenance.** Interests in the profile and a user-set region are the owner's. The figures are the draft's proposed starting values (accepted: the Draft additions row in [decisions](../decisions.md#decisions)).

## Interests

The first encounter with Drift is creating a profile. Beside the basics, it asks what draws the user's attention. Example choices:

- secondhand bookshops
- old neon signs
- public gardens
- record stores
- street food
- murals
- shrines and temples
- brutalist concrete
- waterfronts
- small family bakeries

The user picks several and can change them later. Interests are **not a shopping list**: they tell the app which directions might be worth a nudge ([find-interests](find-interests.md)).

Setup is deliberately brief. A long questionnaire would suggest the app means to predict every preference and arrange the day around it. Drift only needs to know enough to say that somewhere to the northeast is a cluster of things this person tends to enjoy. What they find there is their own business.

A profile doesn't mean an account: everything stays on the device (the Account and data row in [decisions](../decisions.md#decisions)).

## Region

Settings hold the other essential choice: how far the app may look when searching for places of interest. The region is a soft boundary: it allows spontaneity without pointing someone at something two hours away when they have one hour to spare.

- Lunch break: a few hundred meters, small enough to explore and still be back on time.
- A free Saturday with a day pass: a large part of the metropolitan area.

The region is centred on the user's current position.

## Proposed values

| Value | Proposed | Notes |
| --- | --- | --- |
| Region radius | 500 m to 15 km, slider | Around the current position |
| Default region radius | 2 km | |
| Interests | at least 3, at most 8 | Enough for variety without blurring every suggestion into everything |

## Example: Mika

Mika has lived in the same city for six years and feels she has seen very little of it. She selects stationery shops, rooftop views and old coffee houses, and sets her region to three kilometres. She hasn't planned a route, booked a ticket or read a list of the ten best anything. She has described herself in a few taps and drawn a circle. That is all the preparation Drift asks.
