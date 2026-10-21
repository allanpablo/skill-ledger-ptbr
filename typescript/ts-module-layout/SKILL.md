---
name: ts-module-layout
description: Use when organizing or reorganizing a TypeScript or JavaScript codebase (Node services, NestJS, libraries, front-ends): assesses the current folder tree and import graph, and proposes a layout aligned with bounded contexts, without import cycles, barrel files or generic folders, with enforceable dependency rules and an incremental move plan.
---

# TypeScript Module Layout

In TypeScript the file is the module, and the folder is only a convention. Nothing stops a domain file from importing the database client except rules you write down and enforce. A layout organized by business context keeps a change in one place. A layout organized by technical layer (`models/`, `services/`, `controllers/`) spreads every feature across the tree, and barrel files (`index.ts` re-exporting everything) turn it into a web of cycles.

The default output is an **assessment and a target layout with a move plan**. Move files only when the user asks for it.

## Conventions

- Inputs: contexts from `bounded-context-mapping` or `domain-modeling`; the current tree; `package.json`, `tsconfig.json` and the framework in use.
- Existing conventions win when they work. Propose a change only for a concrete problem (cycles, coupling, unclear ownership, slow builds).
- The framework's structure is respected where it is load-bearing (NestJS modules, Next.js `app/` routing), and contexts are organized inside it.
- Small programs stay flat: a handful of files in `src/` is fine until it hurts.
- JavaScript projects follow the same rules; types come from JSDoc with `checkJs` when the project uses it.

## Assess first

Read-only:

1. `tsc --noEmit` (or `tsc -b` with project references): the build is the baseline.
2. Cycles: `npx madge --circular --extensions ts,tsx src` (or `npx dpdm`). Cycles in TS compile fine and fail at runtime as `undefined` imports or temporal-dead-zone errors.
3. Who imports whom: `npx depcruise src --output-type text` or `madge --image`. Look for domain files importing infrastructure (ORM, HTTP clients, SDKs, `process.env`).
4. Barrel files: `index.ts` files that only re-export. They hide the real dependency graph and create cycles.
5. Folder names: generic ones (`utils`, `common`, `helpers`, `shared`, `lib`, `types`, `models`, `services`) are a smell.
6. Dead code and unused dependencies: `npx knip`.
7. Module format: `"type"` in `package.json`, `module`/`moduleResolution` in `tsconfig.json`. Mixed ESM/CommonJS is a finding on its own.

## Target layout

```
src/
  main.ts                     # composition root: config, wiring, start. No business logic.
  <context>/                  # one per bounded context, e.g. booking/, billing/
    domain/                   # entities, value objects, policies, repository interfaces. Pure TS.
    application/              # use cases; depends on domain only
    adapters/
      http/                   # controllers/routes for this context
      persistence/            # implements the domain's repository interfaces
  platform/                   # cross-cutting infrastructure with real behavior: db, logging, config
test/                         # integration and e2e tests (unit tests sit next to the code)
```

With NestJS, each context is one Nest module (`booking.module.ts`) that wires its own providers; `domain/` stays free of Nest decorators. With a front-end, the same idea applies as feature folders (`features/<context>/`), with UI primitives in a design-system package, not in `components/` holding everything.

Rules:

- **Organize by context, not by layer.** Split a context into `domain/application/adapters` only when it grows; a small context can be three files.
- **Dependencies point inward.** `domain/` imports only the standard library and its own context. `adapters/` import the domain, never the reverse. `process.env` is read in `platform/config` and passed in.
- **Interfaces belong to the consumer.** The domain declares `interface BookingRepository`; the persistence adapter implements it. Structural typing makes this free; don't add an interface next to its only implementation "for testing".
- **Contexts talk through explicit seams:** the other context's application service or published events, never its internal files. Respect the relationships in the context map (an ACL is a module that translates).
- **No barrel files** inside the app. Import the file that defines the thing. A package's public API is its `package.json` `exports` field, not an `index.ts` that re-exports the world.
- **No generic folders.** A helper moves to the module that uses it, or into a module named after what it does (`money.ts`, `clock.ts`).
- **Path aliases are for ergonomics, not boundaries.** `@booking/*` in `tsconfig` `paths` doesn't stop a forbidden import; a dependency rule does.
- **Enforce the rules in CI:** `dependency-cruiser` rules, `eslint-plugin-boundaries`, or `no-restricted-imports` per folder. A rule that isn't checked is a suggestion.
- **One package** unless parts are versioned or released separately. Then use workspaces (npm/pnpm) and TypeScript project references, with each package exposing its API through `exports`.
- **One module format.** New code is ESM (`"type": "module"`, `module: "nodenext"`, relative imports with `.js` extensions) unless the project is deliberately CommonJS.

## Move plan

Each step builds and passes tests on its own, so it can be its own commit:

1. Break cycles first (move the shared type to the module that owns the concept, or invert with a consumer-side interface).
2. Remove barrel files on the paths you are about to move, updating imports to the defining file.
3. Create the context folder and move the domain files.
4. Move adapters behind the domain's interfaces.
5. Update the composition root (`main.ts` or the Nest root module).
6. Add the dependency rules to CI so the layout can't regress.
7. Delete the emptied generic folders.

Use the editor's "move file" refactoring (it rewrites imports), or `ts-morph` for large moves. Run `tsc --noEmit` and the tests after every step. Avoid manual find-and-replace on import paths.

## Format

```
## Current state
| Problem | Where | Effect |

## Target tree
<tree>

## Dependency rules
<allowed imports between folders, and the tool/config that enforces them>

## Move plan
| # | Step | Files touched | Commit |
```

## Next

- `ts-code-review` checks that new code respects the dependency rules.
- `commit-message`: one `refactor` commit per step.

## Avoid

- `models/`, `services/`, `controllers/`, `utils/` at the top level.
- Barrel `index.ts` files re-exporting a whole folder.
- `tsconfig` path aliases used as if they were boundaries.
- Domain files importing the ORM, the HTTP framework or `process.env`.
- Splitting into many workspace packages before anything is released separately.
- Big-bang reorganizations in a single commit.
