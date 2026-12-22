# <feature-name>

*Title is the kebab-case feature name, the same as the filename (rule 4 in [AGENTS.md](../../AGENTS.md)). Copy this file for a new spec file and keep all nine sections, in order. Write "None." for a section that is genuinely empty.*

## Summary

*What the system does, in two sentences.*

## Decisions

*Links to rows in [decisions](../decisions.md#decisions), never copies, for example "the Fog row in [decisions](../decisions.md#decisions)". One bullet per row.*

## Model

*The types and state the system owns. Name the target or package each type lives in. Exact type and property names, in backticks.*

## Behaviour

*Rules, state machines and diagrams. Mermaid, only where there are three or more states or data crosses a thread, actor or process boundary; otherwise prose.*

## Interfaces

*What it reads and writes, the events or callbacks it sends and receives, which actor or queue it runs on, and which permissions it needs (location, microphone, notifications).*

## Tunables

*Properties of the tunables type or the theme type (rule 9). No numeric defaults unless a decision gives one.*

| Property | Type (tunables or theme) | What it controls | Unit |
| --- | --- | --- | --- |

## Edge cases

*Odd inputs, failure paths (no signal, denied permission, app killed in the background, low battery) and anything the rules above don't cover. Mark details nobody has chosen as "unspecified".*

## Deferred

*Open questions this system waits on, each as its Q-number linked to [open questions](../decisions.md#open-questions), for example "Q8". Mark the part that waits.*

## Rationale

*Link the note sections that explain why, for example `../notes/<note>.md#<section>`.*
