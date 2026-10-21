---
name: requirements-gathering
description: Use when turning ideas, elicitation findings or documents into a structured requirements specification: scope, actors, functional requirements with acceptance criteria, business rules, measurable non-functional requirements, glossary and priorities.
---

# Requirements Gathering

Consolidates what is known about a system into a short, verifiable requirements specification. Input: an idea, elicitation findings (`requirements-elicitation` skill), existing documents or a legacy system. Output: the specification that `domain-modeling` consumes.

The specification is a working list, not literature. Detail only what is uncertain and close to being built; the long term stays as direction.

The specification is done when a developer can implement it without guessing and a tester can verify it without interpreting.

## Conventions

- Terms as pt-br followed by en-us: Requisito Funcional (Functional Requirement), Regra de Negócio (Business Rule), Requisito Não Funcional (Non-Functional Requirement), Critério de Aceite (Acceptance Criterion), Ator (Actor), Parte Interessada (Stakeholder), Escopo (Scope), Linguagem Ubíqua (Ubiquitous Language).
- IDs: `RF-NN` (functional), `RN-NN` (business rule), `RNF-NN` (non-functional). Never reuse an ID; mark removed items as removed.
- Write in the stakeholders' vocabulary.

## Core principle

A requirement describes **what** and **why**, never **how**. "The nurse must see the patient's diet before ordering" is a requirement; "show a diet badge on the order screen" is a solution. If the input brings a solution, record the problem behind it and keep the solution as a note.

Specify exactly what is needed: not above it (solutions, design decisions) and not below it (gaps the implementer must fill by guessing).

## Quality of each item

Every requirement and rule must be:
- **Atomic**: one need per item.
- **Verifiable**: checkable by a test, a metric or an observable behavior; it has acceptance criteria or an example. If it can't be checked, it is a wish, not a requirement: rewrite it or discard it.
- **Sourced**: who said it or where it came from.
- **Unambiguous**: ambiguity is a defect. If it can be read two ways, rewrite it until only one reading remains. No "fast", "easy", "flexible", "user-friendly", "etc.", "and/or" without definition.
- **Complete**: covers the edge cases, not just the happy path.

Items that fail these checks go to **Open questions**, not into the list.

## Process

### 1. Goal and context
One paragraph: what problem is solved, for whom, and how success is recognized. Without it, nothing can be prioritized.

### 2. Actors and stakeholders
Who interacts with the system (actors) and who is affected by it (stakeholders). Include external systems as actors.

### 3. Scope
Scope is a contract. Explicit **in** and **out** lists. "Out" prevents silent scope growth and is as important as "in".

### 4. Functional requirements
Short statements: `<Actor> must be able to <action> so that <goal>`. For each one, 1–4 acceptance criteria as Given/When/Then or concrete examples. The criteria cover failure modes, invalid or unexpected inputs and limits, not only the happy path; a requirement with happy-path criteria only is incomplete.

### 5. Business rules
Separate from functional requirements: the rules that govern the domain regardless of screens (limits, eligibility, calculations, deadlines, states, who may do what). State each rule with an example. Rules that vary or may change are flagged as **variable**: they will become Policies in `domain-modeling`.

### 6. Non-functional requirements
Only measurable ones, and only those that matter here: performance (latency at a stated volume), availability, security, auditability, data retention, compliance (personal data → flag for `lgpd-compliance`), integrations, accessibility. A non-functional requirement without a number or a verifiable condition goes to open questions.

### 7. Glossary
Domain terms with their meaning and the context where they apply. It seeds the ubiquitous language. When one term has two meanings, record both: it signals two bounded contexts.

### 8. Priority
MoSCoW per functional requirement: **Must** (without it the system has no purpose), **Should**, **Could**, **Won't (now)**. Few Musts. If everything is a Must, ask what would be cut if the deadline halved.

### 9. Assumptions and open questions
What was assumed without confirmation, and what must still be asked, of whom. Unknowns are listed, never filled in with guesses. When key information is missing, a precise, targeted list of questions is the deliverable; prefer it over a specification built on assumptions.

### 10. Handoff
Note what goes where: business rules and glossary → `domain-modeling`; acceptance criteria → `testing` (plus the language skill, e.g. `ts-testing`); personal data → `lgpd-compliance`; technical uncertainties → `technical-spike`.

## Output format

```
# Requirements: <system or feature>

## Goal
<problem, for whom, success criterion>

## Actors
| Actor | Description |

## Scope
- In: ...
- Out: ...

## Functional requirements
### RF-01 — <short title> [Must]
<Actor> must be able to <action> so that <goal>.
Source: <...>
Acceptance criteria:
- Given ... When ... Then ...

## Business rules
| ID | Rule | Example | Variable? | Source |

## Non-functional requirements
| ID | Requirement | Measure / condition | Source |

## Glossary
| Term | Meaning | Context |

## Assumptions and open questions
- <item> — ask <whom>

## Handoff
- domain-modeling: RN-..., glossary
- testing: acceptance criteria of RF-...
- lgpd-compliance: <personal data involved>
- technical-spike: <uncertainties>
```

## Avoid

- Solutions written as requirements (screens, tables, technologies).
- Use-case documents of dozens of pages.
- Detailing the far future.
- Vague non-functional requirements ("the system must be fast").
- Keeping wishes (untestable statements) as requirements.
- Happy-path-only acceptance criteria.
- Business rules hidden inside functional requirements.
- Filling gaps with invented rules.
