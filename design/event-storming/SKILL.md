---
name: event-storming
description: Use when a domain is still unclear before modeling it: runs an Event Storming session with the user as domain expert, discovering domain events, commands, actors, policies, read models and hotspots, and proposes candidate aggregates and context boundaries.
---

# Event Storming

Discovers how a business works by telling its story as a sequence of facts that happened. Events are easier for domain experts to state than entities or tables, and the gaps between them reveal the rules nobody wrote down.

The user is the domain expert. Ask, don't assume. The output is a **structured event timeline**, not a model; aggregates come last and are only candidates.

## Conventions

- Modeling terms as pt-br followed by en-us, as in `domain-modeling`: Evento de Domínio (Domain Event), Comando (Command), Ator (Actor), Política (Policy), Modelo de Leitura (Read Model), Sistema Externo (External System), Ponto Crítico (Hotspot), Agregado (Aggregate).
- Names in the user's ubiquitous language. Events in past tense ("Pedido Confirmado", "Order Confirmed"); commands in imperative ("Confirmar Pedido", "Confirm Order").
- Inputs: raw findings from `requirements-elicitation`, documents, or the user's own words.
- Everything the user hasn't confirmed is a **hotspot**, never a fact.

## Levels

| Level | Question | Use when |
|---|---|---|
| Big picture | What happens in the whole business flow? | Starting a product or a large area; finding context boundaries |
| Process level | How does this one process work, rule by rule? | Designing a feature or a use case |
| Design level | Which aggregate accepts each command and enforces which rule? | Right before `domain-modeling` |

State which level you are running. Don't jump to design level before the timeline is stable.

## Process

Run it as rounds of questions with the user. Show the timeline after each round.

### 1. Chaotic exploration
Ask for every event the user can think of in the scope, in any order. Prompt with: "What happens before that?", "What happens after?", "What can go wrong?", "What happens at the end of the day / month?". Collect, don't judge.

### 2. Enforce the timeline
Order events in time. Merge duplicates; split events that hide two facts. Mark pivotal events, where the flow changes phase or ownership (e.g. "Payment Captured"). They often mark context boundaries.

### 3. Commands and actors
For each event: who or what caused it? A command issued by an **actor** (person/role), an **external system**, a **policy**, or time ("End of Month Reached").

### 4. Policies
Reactions that connect events to commands: "Whenever <event>, then <command>". Ask if each is automatic, manual, or conditional. Policies are where hidden business rules live.

### 5. Read models
What information does the actor need to decide to issue the command? Those are read models (screens, reports, queries).

### 6. Hotspots
Mark every conflict, unknown, disagreement, exception or pain point. Each one becomes a question for the user or an `RN-NN` candidate for `requirements-gathering`.

### 7. Candidate aggregates and boundaries (design level only)
Group commands and events around the thing that must be consistent to accept the command. That thing is a candidate aggregate. Group the timeline into areas where language and ownership stay the same. These are candidate bounded contexts.

## Format

```
## Scope and level
<process or area> — <big picture | process | design>

## Timeline
| # | Event | Triggered by (command) | Actor / system / policy / time | Read model needed | Notes |
|---|---|---|---|---|---|

## Policies
- Whenever <event>, then <command> (<automatic | manual | conditional: …>)

## Hotspots
| # | Where | Question / conflict | Owner to answer |

## Candidate aggregates (design level)
| Aggregate | Commands accepted | Events emitted | Rules it protects |

## Candidate contexts
<pivotal events and language changes that suggest boundaries>
```

A Mermaid `flowchart LR` of the timeline is optional, for flows with many branches.

## Next

- `bounded-context-mapping` with the candidate contexts.
- `domain-modeling` with the candidate aggregates, rules and events.
- `requirements-gathering` with the hotspots and policies as rules to confirm.

## Avoid

- Starting from entities or tables.
- Events in present tense or as CRUD ("Order Updated"). Ask what actually happened.
- Filling gaps with plausible rules. Mark a hotspot.
- Designing aggregates before the timeline is agreed.
- Technical events ("Row Inserted", "Message Sent to Kafka") at big-picture or process level.
