---
name: domain-modeling
description: Use when modeling a domain from proposed data and features: suggests aggregates, entities and value objects with typed properties, derived methods and invariants.
---

# Domain Modeling

Turns proposed data and features into a tactical domain model: aggregates, entities, value objects, typed properties, behaviors and consistency rules.

The output is a **model specification**, not an implementation. Do not generate code beyond type signatures unless the user asks for it.

## Conventions

- Always write modeling terms as pt-br followed by en-us: Agregado (Aggregate), Raiz do Agregado (Aggregate Root), Entidade (Entity), Objeto de Valor (Value Object), Invariante (Invariant), Política (Policy), Evento de Domínio (Domain Event), Contexto Delimitado (Bounded Context), Linguagem Ubíqua (Ubiquitous Language).
- Name types, properties and methods in the user's ubiquitous language (whatever language the user's domain speaks).
- Use the current codebase language types by default, unless the user specifies another language.

## Core principle

You cannot model what you don't understand. A wrong business rule is not saved by any pattern. Before classifying anything, understand the domain; whatever hasn't been stated must be marked as an **assumption** or a **question**, never invented as fact.

## Process

### 1. Extract the ubiquitous language
From the given data and features, list the nouns (concept candidates), the verbs (behavior candidates) and the explicit or implicit rules. Identify ambiguous terms (e.g., a "user" that is at once a credential, a customer and an employee) and split them.

### 2. Delimit contexts
Group concepts into Bounded Contexts when the same term carries different meanings or rules. A context is a **model** boundary, not a deployment boundary: it can live in a monolith as a package/module. Do not propose microservices because of it.
When the domain is still unclear, run `event-storming` first. To map how contexts relate to each other (Shared Kernel, ACL, Customer–Supplier…), use `bounded-context-mapping`.

### 3. Classify each concept

| Concept | Criterion |
|---|---|
| Entity | Has an identity that persists through changes; has a lifecycle. |
| Value Object | Defined solely by its attributes; immutable; equality by value; carries its own validation and behavior. |
| Aggregate | Transactional consistency boundary. The root is the only entry point for changes. |

Heuristics:
- Keep aggregates small. If two things don't need to be consistent within the same transaction, they are separate aggregates.
- Aggregates reference other aggregates **by ID**, never by object.
- Promote a primitive to a Value Object when a rule, format or behavior is attached to it (e.g., tax ID, Email, Money, Period). With no rule, keep the primitive; don't create VOs out of ritual.
- Pairs of fields that only make sense together (start/end, amount/currency, latitude/longitude) are strong Value Object candidates.

### 4. Type the properties
For each property, define name, type, whether it's required, and its origin (provided, derived, system-generated).

Default <language> mappings:
- Identifier: named type over `uuid.UUID` (e.g., `type ProjectID uuid.UUID`).
- Date/time: `time.Time`; date-only, when relevant, as its own VO.
- Duration: `time.Duration`.
- Money: `Money` VO with `int64` in minor units (cents) + currency. Never `float64`.
- Enumerations/states: named type over `string` with constants.
- Optional: pointer only when absence carries domain meaning.

### 5. Define behaviors
- **Derived methods**: computed from properties, never stored (e.g., `Period.Duration() time.Duration` = end − start; `Period.Contains(t time.Time) bool`).
- **Domain behaviors**: verbs from the ubiquitous language that change state (e.g., `Project.Close(at time.Time) error`), instead of generic setters. Avoid anemic models.
- State transitions: describe the state machine whenever there is a status.

### 6. Define invariants
For each consistency rule, state:
- the rule in business language;
- where it is enforced (Value Object constructor, Aggregate Root method);
- when it is checked (creation, a specific transition, always).

Example: "End cannot be before start" → enforced in the `Period` constructor; an invalid `Period` cannot exist.

Prefer making invalid states unrepresentable through Value Objects over scattering validations.

### 7. Extract policies
Business rules that vary, are configurable or are likely to change (percentages, limits, eligibility criteria) become an explicit, named Policy instead of conditionals buried inside methods. Anyone looking for "where is this limit defined" should find it by name.

### 8. Domain events (optional)
Suggest Domain Events only when another part of the system needs to react to a fact. Name them in the past tense (`ProjectClosed`). Do not propose Event Sourcing or CQRS without a concrete need.

## Output format

```
## Context: <Name>

### Aggregate: <Name> (root: <Entity>)
Responsibility: <one sentence>

**Properties**
| Property | Type | Required | Origin | Notes |

**Derived methods**
- `Name() Type` — <calculation>

**Behaviors**
- `Verb(params) error` — <effect and transition>

**Invariants**
- <rule> — enforced in <where>, checked <when>

#### Inner entities / Value Objects
<same structure, trimmed>

### Policies
- <Name>: <rule, parameters>

### Assumptions and open questions
- <what was assumed and needs validation with the business>
```

Always close with **Assumptions and open questions**. They are part of the model, not an appendix: they show where domain knowledge is still missing.

## Avoid

- Inventing business rules and presenting them as fact.
- A giant aggregate that holds everything.
- A Value Object for every primitive, with no rule to justify it.
- Generic setters instead of named behaviors.
- Patterns applied out of obligation. Knowing where to use them matters more than knowing how.
- Generating a full implementation without being asked.
