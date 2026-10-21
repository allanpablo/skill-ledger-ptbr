---
name: technical-spike
description: Use when a technical uncertainty is too costly to commit to blindly: plans a time-boxed proof of concept with a question, success criteria and a decision, and records the outcome.
---

# Technical Spike (Proof of Concept)

A spike is a short, time-boxed experiment that buys certainty before committing to something expensive. Its product is a **decision backed by evidence**, not production code.

Paying a few days to discard a bad idea is insurance against spending months on it.

## When to run one

- A technical choice with high cost of reversal and nobody on the team has done it before (new database, framework, integration, architecture style).
- A performance, scale or feasibility doubt that discussion cannot settle.
- Several competing options and the team keeps debating instead of deciding.

Do not spike what the team already knows how to do. Do it.

## Rules

- **One question per spike**, answerable with yes/no or a choice between options.
- **Fixed time box**: from 1–2 days up to one week at most. When it ends, the spike ends, finished or not.
- **Success and failure criteria defined before starting.** Otherwise the result gets reinterpreted to fit whatever was built.
- **Throwaway by default**: a separate branch, never merged as is. Whatever is kept is rewritten properly in the main line, with tests.
- **Minimal scope**: only what is needed to answer the question. No UI polish, no error handling beyond what the question requires, no generalization.
- **Evidence over impressions**: measurements, a working path, a reproduced limitation, code that shows the integration actually works.
- **An inconclusive result is a result.** Record what was learned and decide: discard, or run one more spike with a new, narrower question. Never silently extend the time box.

## Process

1. **Frame the question.** What exactly must be known to decide? What decision depends on it?
2. **Define criteria.** What result means "adopt", what means "discard". Include measurable thresholds when relevant (latency, throughput, memory, lines of glue code, setup time).
3. **Set the time box and scope.** What is in, what is explicitly out.
4. **Run it.** Build only the critical path. Note surprises as they happen.
5. **Report findings** against the criteria, with evidence.
6. **Decide**: adopt, discard, or a new narrower spike. If adopted or rejected and the decision is significant, record it as an ADR (`architecture-decision-record` skill).

## Plan format

```
# Spike: <short title>

- Question: <the single question>
- Decision it unblocks: <what will be decided with the answer>
- Time box: <N days, start–end>
- Branch: spike/<slug>

## Hypothesis
<What we expect to find.>

## Success criteria
- <measurable or observable condition>

## Failure criteria
- <condition that means discard>

## Scope
- In: <...>
- Out: <...>

## Risks / assumptions
- <...>
```

## Report format

```
# Spike result: <short title>

- Outcome: <Adopt | Discard | Inconclusive → new spike>
- Time spent: <actual vs time box>

## Findings
- <finding> — evidence: <measurement, link, reproduction>

## Against the criteria
| Criterion | Result | Met? |

## Surprises
- <what was not expected>

## Recommendation
<What to do next. If adopting: what must be rebuilt properly and what the spike code must not be reused for.>

## ADR
<NNNN, or "not needed" and why>
```

## Avoid

- Spikes without a question ("let's play with X").
- Criteria defined after seeing the results.
- Merging spike code into the main branch.
- Extending the time box instead of reframing the question.
- Generalizing or polishing inside the spike.
- Running several questions in one spike and answering none clearly.