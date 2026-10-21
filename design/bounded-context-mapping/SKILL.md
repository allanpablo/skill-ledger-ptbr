---
name: bounded-context-mapping
description: Use when a system spans more than one model or team: identifies bounded contexts, classifies subdomains, and maps the relationships between contexts (Partnership, Shared Kernel, Customer–Supplier, Conformist, Anticorruption Layer, Open Host Service) with their integration style.
---

# Bounded Context Mapping

A context map shows where each model is valid and how models talk to each other. Most integration pain comes from relationships nobody named: a team silently conforming to another's model, or a shared table that couples two contexts.

The output is a **context map and a relationship table**. It describes the current state, the target state, or both. Say which one.

## Conventions

- Strategic terms as pt-br followed by en-us: Contexto Delimitado (Bounded Context), Subdomínio (Subdomain), Núcleo (Core), Suporte (Supporting), Genérico (Generic), Mapa de Contextos (Context Map), Montante (Upstream), Jusante (Downstream), Kernel Compartilhado (Shared Kernel), Camada Anticorrupção (Anticorruption Layer), Serviço de Host Aberto (Open Host Service), Linguagem Publicada (Published Language).
- Inputs: candidate contexts and pivotal events from `event-storming`; contexts from `domain-modeling` step 2; teams and existing systems from the user.
- A context is a model boundary, not a deployment unit. It can be a folder or module in a monolith (see `ts-module-layout`).
- Unknown ownership or team structure goes to **Open questions**.

## Process

### 1. Find the contexts
Signals of a boundary: the same word means different things ("Customer" in Sales vs Billing); different rules for the same concept; a pivotal event where ownership changes; a different team or external system. Name each context after its business capability, not a technology.

### 2. Classify subdomains
- **Core**: where the business competes. Build it, with the best people and the richest model.
- **Supporting**: needed and specific, not differentiating. Build it simply.
- **Generic**: solved problems (auth, payments, email). Buy or use a library.

### 3. Map each relationship
For every pair of contexts that exchange data or calls, state the direction (**upstream** influences, **downstream** depends) and the pattern:

| Pattern | Meaning | Use when |
|---|---|---|
| Partnership | Two teams succeed or fail together; they coordinate changes | Tightly linked goals, close teams |
| Shared Kernel | A small shared model/code both own | Very stable shared concepts; keep it tiny |
| Customer–Supplier | Upstream plans for downstream's needs | Downstream has a voice in the upstream's priorities |
| Conformist | Downstream adopts the upstream model as is | Upstream won't change and its model is acceptable |
| Anticorruption Layer (ACL) | Downstream translates the upstream model into its own | Upstream model is poor, legacy or external; protects the core |
| Open Host Service + Published Language | Upstream offers a stable protocol and documented schema for many consumers | Many downstreams; public or platform APIs |
| Separate Ways | No integration; duplicate instead | Integration costs more than it returns |

Core domains consuming external or legacy systems should almost always use an ACL.

### 4. Choose the integration style
Synchronous call (API), asynchronous domain events, or shared database. A shared database between contexts is a hidden Shared Kernel. Name it, and plan its exit.

### 5. Flag the problems
Relationships to fix in the target state: big ball of mud, a shared kernel that keeps growing, a conformist core, cyclic dependencies between contexts.

## Format

~~~
## Contexts
| Context | Subdomain (core/supporting/generic) | Responsibility | Key terms | Owner (team) |

## Context map
```mermaid
flowchart LR
  Sales -- "Customer–Supplier (U→D), events" --> Billing
  Billing -- "ACL" --> LegacyERP
```

## Relationships
| Upstream | Downstream | Pattern | Integration (API/events/DB) | Translation | Notes |

## Problems and target state
## Open questions
~~~

## Next

- `domain-modeling` per context.
- `ts-module-layout`: one top-level folder (or NestJS module) per context.
- `api-design`: Open Host Services and published events become contracts.
- `architecture-decision-record` for relationship choices that are expensive to reverse.

## Avoid

- One context per entity or per table.
- Contexts named after technical layers ("Database", "Frontend").
- Treating contexts as microservices by default.
- A Shared Kernel that keeps growing.
- Arrows without a pattern and a direction.
- Inventing team structures. Ask.
