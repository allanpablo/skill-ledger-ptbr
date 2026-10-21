---
name: backlog-slicing
description: Use when turning a requirements specification into deliverable work: splits requirements into small vertical user stories with acceptance criteria, sizes and dependencies, and flags what needs a spike first.
---

# Backlog Slicing

Turns a requirements specification into stories that each deliver something a user can see, through every layer, in a few days. Small vertical slices give feedback early, keep pull requests reviewable and make progress real instead of percentage-based.

The default output is an **ordered story list**. Create issues in a tracker only when the user asks for it.

## Conventions

- Input: the specification from `requirements-gathering` (`RF-NN`, `RN-NN`, `RNF-NN`, priorities, acceptance criteria).
- Stories keep the requirement IDs they cover. Every `RF-NN` ends up in at least one story; a story with no requirement is out of scope or a missing requirement.
- Story IDs: `ST-NN`. Never reused.
- Stories in the user's ubiquitous language. No technical tasks disguised as stories.
- Unknowns go to **Open questions**. Do not invent requirements to fill a slice.

## Vertical, not horizontal

A vertical slice goes through UI/API, application, domain and storage for a narrow piece of behavior. "Create the database tables" or "build the API layer" are horizontal and deliver nothing alone.

Ways to split, in order of preference:

1. **Workflow steps**: one story per step of the user's journey (place order → pay → track).
2. **Happy path first**: the simplest successful path, then each alternative and error path as its own story.
3. **Business rules**: the core flow with one rule, then one story per added `RN-NN`.
4. **Data variations**: one payment method first, others later; one country, then more.
5. **Operations (CRUD)**: create and view first; edit and delete when needed.
6. **Interface**: a plain version first, rich UI later.
7. **Defer performance**: make it work, then a story for the `RNF-NN` target, when the requirement allows it.

## Checks

- **INVEST**: Independent, Negotiable, Valuable, Estimable, Small, Testable. A story failing "Estimable" needs a spike (`technical-spike`) first. A story failing "Small" is split again.
- **Size**: S (≤ 1 day), M (2–3 days), L (a week). L is a warning; anything larger must be split.
- **Acceptance criteria**: Given/When/Then, taken from the requirements, narrowed to what this slice does. They feed `testing` directly.
- **Non-functional requirements** are attached to the stories they constrain, as acceptance criteria. A separate story only when the work is real and separable (e.g. a load test).
- **Enablers** (CI, infrastructure, a migration) are allowed only when a story needs them, and are linked to that story.

## Ordering

1. Walking skeleton: the thinnest end-to-end path, deployable.
2. Then by priority (`Must` before `Should`) and risk: the riskiest assumption is tested earliest.
3. Respect dependencies, and avoid chains: if B can't start until A ships, check whether the split is right.

## Format

```
## ST-01 — <title in ubiquitous language> [<size>] [<Must/Should/Could>]
As a <actor>, I want <capability>, so that <benefit>.
Covers: RF-NN, RN-NN, RNF-NN
Acceptance criteria:
- Given <state>, when <action>, then <result>.
Depends on: <ST-NN | none>
Notes: <spike needed, open question, out-of-slice>
```

Close with:
- **Coverage**: table of `RF-NN` → stories. Uncovered requirements listed explicitly.
- **Spikes**: uncertainties to resolve with `technical-spike` before sizing.
- **Open questions**.

## Next

- `domain-modeling` and `api-design` per story or group of stories.
- `testing` turns acceptance criteria into cases.
- `pull-request`: one story per PR is a good default.

## Avoid

- Horizontal stories by layer ("backend for X", "frontend for X").
- Stories that are tasks ("refactor service", "write tests").
- Stories without acceptance criteria.
- Epics labeled as stories.
- Estimating in hours or promising dates from sizes.
- Silently dropping a requirement that didn't fit a slice.
