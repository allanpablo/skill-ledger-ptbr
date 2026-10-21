---
name: go-package-layout
description: Use when organizing or reorganizing a Go codebase: assesses the current package tree and import graph, and proposes a layout aligned with bounded contexts, without import cycles or generic packages, with an incremental move plan.
---

# Go Package Layout

In Go, the package is the unit of encapsulation and of naming. A layout organized by business context keeps a change in one place. A layout organized by technical layer (`models/`, `services/`, `handlers/`) spreads every feature across the whole tree and makes cycles likely.

The default output is an **assessment and a target layout with a move plan**. Move files only when the user asks for it.

## Conventions

- Inputs: contexts from `bounded-context-mapping` or `domain-modeling`; the current tree.
- Existing conventions win when they work. Propose a change only for a concrete problem (cycles, coupling, unclear ownership).
- No framework-imposed layout. `golang-standards/project-layout` is not an official standard.
- Small programs stay flat: a single `main` package is fine until it hurts.

## Assess first

Read-only:

1. `go list ./...`: the packages.
2. `go list -f '{{.ImportPath}}: {{join .Imports " "}}' ./...`: who imports whom. Look for domain packages importing infrastructure (`database/sql`, HTTP, SDKs).
3. Package names: generic ones (`util`, `common`, `helpers`, `shared`, `models`, `types`, `base`) are a smell.
4. Size: packages with dozens of files and mixed responsibilities, or many tiny packages with one type each.
5. `go vet ./...` and the build: cycles show up as compile errors, but workarounds (interfaces in odd places, duplicated types) hide them.

## Target layout

```
cmd/
  <app>/main.go            # wiring only: config, dependencies, start
internal/
  <context>/               # one per bounded context, e.g. booking/, billing/
    <domain types>.go      # aggregates, VOs, policies, repository interfaces
    service.go             # use cases (application layer)
    postgres/              # adapter: implements the repository interfaces
    http/                  # adapter: handlers for this context
  platform/                # cross-cutting infrastructure with real behavior: db, logging, config
migrations/
```

Rules:

- **Package by context, not by layer.** Inside a context, split into sub-packages only when the adapters grow or pull heavy dependencies.
- **Dependencies point inward.** Domain code imports only the standard library and its own context. Adapters import the domain, never the reverse.
- **Interfaces belong to the consumer.** The domain package declares `type Repository interface`; `postgres` implements it.
- **Contexts talk through explicit seams:** the other context's application service or published events, not its internal types. Respect the relationships in the context map (an ACL is a package that translates).
- **`internal/`** for everything not meant to be imported by other modules.
- **No generic packages.** A helper moves to the package that uses it, or into a package named after what it does (`money`, `clock`).
- **Package names**: short, lowercase, singular, no stutter (`booking.Service`, not `booking.BookingService`).
- **`main` wires; it doesn't decide.** No business logic in `cmd/`.
- **One module** unless parts are versioned or released separately.

## Move plan

Each step compiles and passes tests on its own, so it can be its own commit:

1. Break cycles first (move the shared type to the package that owns the concept, or invert with a consumer-side interface).
2. Create the context package and move the domain types.
3. Move adapters behind the domain's interfaces.
4. Update `cmd/` wiring.
5. Delete the emptied generic packages.

Use `gopls` refactorings (rename, move) where possible, and run `goimports` after moves. Avoid manual find-and-replace.

## Format

```
## Current state
| Problem | Where | Effect |

## Target tree
<tree>

## Dependency rules
<allowed imports between packages>

## Move plan
| # | Step | Packages touched | Commit |
```

## Next

- `go-code-review` checks that new code respects the dependency rules.
- `commit-message`: one `refactor` commit per step.

## Avoid

- `models/`, `services/`, `controllers/` at the top level.
- `pkg/` as a default dumping ground.
- One package per type.
- Big-bang reorganizations in a single commit.
- Interfaces declared next to their only implementation "for testing".
