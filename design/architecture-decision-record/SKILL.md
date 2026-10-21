---
name: architecture-decision-record
description: Use when a technical decision needs to be recorded or revisited: writes a short Architecture Decision Record with context, decision, alternatives, consequences and reversibility.
---

# Architecture Decision Record (ADR)

Records a significant technical decision and, above all, **why** it was made, so that anyone (including the author months later) can understand it without reconstructing the discussion.

An ADR is short. If it needs more than one page, it is probably more than one decision.

## When to write one

Write an ADR when the decision is:
- expensive to reverse (database, language, framework, deployment model, data model boundaries);
- affecting more than one module, context or team;
- non-obvious, so that someone will later ask "why did we do it this way?";
- the outcome of a proof of concept (spike).

Do not write ADRs for routine choices that any team member would make the same way.

## Rules

- **One decision per ADR.**
- **Immutable once accepted.** Do not edit the decision; write a new ADR that supersedes it and update the old one's status only.
- **Written in the repository**, next to the code: `docs/adr/NNNN-short-slug.md`, numbered sequentially, never renumbered.
- **Context states forces, not opinions**: requirements, constraints, deadlines, team skills, evidence from spikes or production.
- **Alternatives are real.** Each one gets the reason it lost. A decision with no alternatives considered is an announcement, not a decision.
- **Consequences include the bad ones.** Every decision has costs; naming them is what makes the record trustworthy.
- **State reversibility and a review trigger**: what would make this decision worth revisiting.
- If a fact is unknown, write it as an assumption. Do not invent evidence.

## Statuses

`Proposed` → `Accepted` → (`Deprecated` | `Superseded by NNNN`)

`Rejected` is valid too: recording a decision not to do something prevents the same discussion from restarting.

## Template

```
# NNNN. <Decision as a short imperative phrase>

- Status: <Proposed | Accepted | Rejected | Deprecated | Superseded by NNNN>
- Date: <YYYY-MM-DD>
- Deciders: <names or roles>
- Related: <ADRs, spikes, issues>

## Context
<The problem and the forces at play. Constraints, requirements, evidence. No solution yet.>

## Decision
<What was decided, stated directly. "We will ...">

## Alternatives considered
- <Alternative> — <why it was not chosen>

## Consequences
- Positive: <...>
- Negative: <...>
- Neutral / follow-ups: <work this creates, risks to watch>

## Reversibility
<Cheap | Costly | One-way>. <What reverting would involve.>

## Review trigger
<Condition that should prompt revisiting this decision, e.g., volume above X, team growth, a dependency reaching end of life.>
```

## Process

1. Confirm the decision is ADR-worthy (see "When to write one").
2. Gather context from the conversation, the code and any spike results. List missing facts as assumptions.
3. Write the decision in one or two sentences before anything else; if it cannot be stated that briefly, split it.
4. Fill in alternatives and consequences, then reversibility and review trigger.
5. If it replaces an earlier ADR, mark the old one as `Superseded by NNNN`.

## Avoid

- Writing the ADR as a design document or tutorial.
- Context that argues for the decision instead of describing the situation.
- Hiding negative consequences.
- Editing an accepted ADR to change its decision.
- Recording decisions nobody will ever question.
