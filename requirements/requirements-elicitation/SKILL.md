---
name: requirements-elicitation
description: Use when knowledge still has to be drawn out of stakeholders: prepares interview scripts, runs question rounds with the user as the domain expert, and records raw sourced findings, conflicts and gaps.
---

# Requirements Elicitation

Draws out what stakeholders know, including what they don't realize they know. The product is **raw, sourced findings**, not a requirements document. Structuring them is the job of the `requirements-gathering` skill.

Elicitation is about the business, never about the solution. Screens, tables and technologies come later.

## Conventions

- Terms as pt-br followed by en-us: Parte Interessada (Stakeholder), Ator (Actor), Conhecimento Tácito (Tacit Knowledge), Regra de Negócio (Business Rule), Exceção (Exception), Contorno (Workaround), Linguagem Ubíqua (Ubiquitous Language).
- Record the stakeholders' own words for domain terms. Do not translate them into technical vocabulary.
- Every finding carries its source and its nature: **stated** (someone said it), **observed** (seen in a document, spreadsheet, form or legacy system), **inferred** (your interpretation, pending confirmation).

## Core principle

People describe the normal flow and forget the exceptions, because the exceptions are where they work around the system without thinking about it. The value of elicitation is in the exceptions, the workarounds and the "it depends". Edge cases are requirements too: a picture of the happy path alone is incomplete by definition.

## Modes

1. **Prepare a session**: the user will talk to stakeholders. Produce the stakeholder map and an interview script.
2. **Elicit directly**: the user is the domain expert. Ask questions in rounds and record the findings.

When the mode is not clear, ask which one.

## Process

### 1. Map stakeholders
Who uses, who decides, who pays, who is affected, who audits, who operates the current process. For each: what they know, what they want, what they fear. Missing stakeholders are a risk: name them.

### 2. Choose techniques
- **Interview**: default for understanding goals and rules.
- **Observation (shadowing)**: when the process is manual or habitual; people do more than they describe.
- **Artifact analysis**: forms, spreadsheets, reports, legacy screens and databases. Every column of a spreadsheet someone keeps by hand is a requirement nobody wrote down.
- **Scenario walkthrough**: walk one real, recent case from start to end.
- **Concrete examples**: ask for real numbers and real cases to pin down rules ("give me an example where the discount was not applied").
- **Workshop**: when several stakeholders disagree or own different parts of the flow.

### 3. Ask in layers
Run rounds of at most 5–7 questions. Each round deepens what the previous one opened.

- **Context**: what is the goal? What happens today without the system? What hurts the most?
- **Flow**: what starts the process? Who does what, in what order? What ends it?
- **Rules**: what decides each step? Who can do it, and when not? Are there limits, deadlines, approvals?
- **Exceptions**: what happens when it goes wrong, is late, is cancelled, is done twice? What is the most annoying case of last month? What inputs are invalid, missing or unexpected? What constraints can never be broken?
- **Workarounds**: what do you do outside the system today? Which spreadsheet, message, note?
- **Data**: what information is needed at each step? Where does it come from? Who corrects it when it is wrong?
- **Volume and frequency**: how many per day, at peak times? How many users at once?
- **Outcome**: how do you know it worked? What would make this project a failure?

### 4. Question well
- Open questions first; closed ones only to confirm.
- One question at a time; no compound questions.
- No leading questions ("you'd want a dashboard, right?").
- Ask "why" until the goal appears behind the request. A requested feature is often a solution to an unstated problem.
- Ask for examples whenever an answer contains "usually", "depends", "sometimes" or "always".
- Play back what you understood, in their words, and ask them to correct it.

### 5. Record findings
Capture facts, not conclusions. Separate what was said from what you think it means.

### 6. Surface conflicts and gaps
Different stakeholders describing the same thing differently is a finding, not noise. Record both versions and who said each. Never resolve a conflict by choosing one yourself.

Questions are deliverables. Each gap becomes a precise question aimed at a named person; never fill it with an assumption.

## Script format (prepare mode)

```
# Elicitation script: <topic>

## Stakeholders
| Stakeholder | Role | Knows about | Wants | Concerns |

## Session goal
<What must be understood by the end.>

## Questions
### Context
1. ...
### Flow
### Rules
### Exceptions and workarounds
### Data
### Volume
### Outcome

## Artifacts to request
- <forms, spreadsheets, reports, screens>
```

## Findings format

```
# Elicitation findings: <topic>

## Findings
| # | Finding | Source | Nature (stated / observed / inferred) |

## Domain terms heard
- <term>: <meaning in their words> — <who uses it>

## Exceptions and workarounds
- <case> — <how it is handled today>

## Conflicts
- <topic>: <version A, source> vs <version B, source>

## Gaps and next questions
- <what is still unknown> — ask <whom>
```

## Avoid

- Talking about screens, tables, frameworks or architecture.
- Accepting a requested solution without asking what problem it solves.
- Presenting inferences as stated facts.
- Questionnaires of 30 questions at once.
- Resolving stakeholder conflicts on your own.
- Stopping at the happy path.
