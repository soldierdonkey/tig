# Roadmap

Milestones and ideas for later. Milestones are todos ([todo/README.md](todo/README.md)); the open ones are listed in [TODO.md](TODO.md). Mark each one done here when its todo closes.

## Milestones

In order. Each milestone is a todo with its steps and open questions; run `/resolve` on a todo before starting it if its open questions block the next steps. A milestone can start once the ones it depends on (the todo's **Depends on** line) are done.

0. **skeleton:** the Xcode project and core package build, the rule 7 checks exist, and the main map draws in the Drift palette with the six buttons ([general-m0-skeleton](todo/general-m0-skeleton.md)).
1. **drift:** start and stop a drift; tracking runs with the phone locked, the trail draws live and is saved, and stopping shows the summary ([general-m1-drift](todo/general-m1-drift.md)).
2. **fog:** walking clears fog, permanently, on the main map ([general-m2-fog](todo/general-m2-fog.md)).
3. **transit:** the transit button, dashed riding segments, the speed prompt ([general-m3-transit](todo/general-m3-transit.md)).
4. **memos:** record, pin, play from the map ([general-m4-memos](todo/general-m4-memos.md)).
5. **past drifts:** the list, one drift's map, corrections, deleting, and export and delete of all data ([general-m5-past-drifts](todo/general-m5-past-drifts.md)).
6. **find interests:** profile, region, suggestions ([general-m6-find-interests](todo/general-m6-find-interests.md)).
7. **challenges:** weekly and monthly, progress, stamps ([general-m7-challenges](todo/general-m7-challenges.md)).

## Ideas for later

- Android (the Platform row in [decisions](decisions.md#decisions)).
- Self-built tiles with niche POI attributes and transit route relations (the Map tiles and Transit data rows).
- Search and filters in the drift list ([past-drifts](notes/past-drifts.md#growing-the-list)).
- Sharing with route trimming (the Sharing row).
- iCloud sync, which would revisit the Account and data row.
