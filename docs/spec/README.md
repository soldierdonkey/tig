# Systems spec

One file per system: its model, behaviour and interfaces, with diagrams where they're needed. The roadmap is written from this spec. New spec files start from [_template.md](_template.md).

No spec files yet. A system gets one once the open questions it depends on are settled ([decisions](../decisions.md#open-questions)); until then, its design is in [notes](../notes/).

## Where each fact lives

- [decisions](../decisions.md): what was chosen, one short row per decision, linking the spec section with the details (or the note, while there is no spec).
- This spec: how each system works.
- [notes](../notes/): the options considered and the reasoning. They are not updated apart from links to the spec.
- [features](../features/): docs that come with code. They cover files, tests and changes, and link here for behaviour.

## Parts

The files are flat in `docs/spec/`, so links survive when a file moves between parts. Expected parts, filled in as files are written:

### 1. Foundations

Code structure, storage, location tracking, the tunables and theme types.

### 2. The map

The main map, fog clearing and storage, trails, memo markers.

### 3. A drift

Starting and stopping, transit marking, memos, the summary.

### 4. Around the drift

Profile and region, find interests, challenges, previous drifts.
