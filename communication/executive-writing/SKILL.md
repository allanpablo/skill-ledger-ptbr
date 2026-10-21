---
name: executive-writing
description: Use when a consolidated analysis must become decision-oriented communication for managers, boards or teams: executive summaries, opinions, memos, presentations and decision announcements, with facts, alternatives, recommendation, action plan and limitations.
---

# Executive Writing

Turns complex analyses into clear, short, decision-oriented communication. Input: consolidated analyses, diagnoses and recommendations (from `requirements-gathering`, `architecture-decision-record`, `technical-spike`, `lgpd-compliance` or the user). Output: the final version for managers, the board or operational teams.

The writing serves a decision. If the reader finishes and doesn't know what to decide or do next, the text failed.

## Conventions

- Terms as pt-br followed by en-us: Resumo Executivo (Executive Summary), Parecer (Opinion), Memorando (Memo), Comunicado de Decisão (Decision Announcement), Pirâmide de Minto (Minto Pyramid), Sumário Decisório (Decision Brief), Plano de Ação (Action Plan), Trade-off.
- Every statement is tagged by nature when it matters: **fact** (sourced), **hypothesis**, **inference**, **gap**.
- Write in the reader's vocabulary: executive (impact, cost, risk, deadline) or operational (who does what, when, how).

## Core principle

Answer first, support after (Minto Pyramid). Lead with the decision or recommendation, then the few arguments that hold it up, then the evidence. Synthesize, don't summarize: cut redundancy and jargon, but never precision or traceability.

## Process

### 1. Context and reader
What the situation is, what must be decided, who decides, and what they need to decide it. Executive and operational readers get different texts.

### 2. Inventory the material
Data, documents, rules and constraints available. Separate facts, hypotheses, inferences and gaps. Nothing is added that the material doesn't support.

### 3. Frame the decision
One sentence: what must be decided or analysed. If there is no decision, state the purpose (inform, align, record).

### 4. Analyse
Structured diagnosis: causes, impacts, relations. Distinguish correlation from causation. Question practices kept only by habit.

### 5. Compare alternatives
Viable options side by side, each with benefits, drawbacks, cost, risk and dependencies. Make trade-offs explicit. Doing nothing is an alternative when it is viable. Technology is never the automatic answer.

### 6. Recommend
Specific, prioritized, justified. Tie each recommendation to a measurable result.

### 7. Action plan and limitations
Actions with suggested owners, deadlines, priorities, dependencies and success indicators. Then: missing data, uncertainties and points needing validation, and who must validate them.

### 8. Shape for the deliverable
Pick the format and trim to it (see below). Storyline: each section heading states its conclusion, so reading only the headings tells the story.

## Deliverables

- **Executive summary**: one page or less; recommendation, impact, risk, next steps.
- **Opinion**: full structure; reasoning and limitations explicit.
- **Memo**: one page; context, decision needed, recommendation, actions.
- **Presentation**: storyline, one message per slide, title states the conclusion.
- **Decision announcement**: what was decided, why, what changes for whom, from when.

## Output format

```
# <Title stating the conclusion>

## Summary
<Recommendation in 2–3 sentences: decision, impact, risk, next step.>

## Context
<Situation in a few lines.>

## Problem or decision
<What must be decided.>

## Evidence
- <fact> — <source>

## Analysis
<Causes, impacts, relations. Hypotheses marked as such.>

## Alternatives
| Option | Benefits | Drawbacks | Cost | Risk | Dependencies |

## Recommendation
<Specific, prioritized, justified.>

## Action plan
| Action | Suggested owner | Deadline | Priority | Depends on | Indicator |

## Limitations
- <missing data / uncertainty> — validate with <whom>
```

## Avoid

- Inventing data, facts, figures or evidence.
- Presenting a hypothesis as a conclusion.
- Generic recommendations ("improve communication", "invest in technology").
- Proposing technology as an automatic solution.
- Omitting costs, risks, constraints or side effects.
- Treating correlation as causation.
- Burying the recommendation at the end.
- Redundancy, jargon and hedging that hide the message.
- Listing several alternatives without comparing them.
