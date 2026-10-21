---
name: ts-code-review
description: Use when reviewing TypeScript or JavaScript code or a TS/JS diff: runs the type checker, linter and tests, then checks type safety, error handling, async correctness and leaks, module coupling, input validation at the boundaries, resource handling and tests, and reports findings ranked by severity.
---

# TypeScript Code Review

Looks for what makes TypeScript code wrong, fragile or hard to change, in that order. Style that the formatter and linter already enforce is not a review topic. Types are evidence of shape, not of correctness: a green `tsc` with `any` and `as` everywhere proves little.

The default output is a **findings table**. Edit code only when the user asks for it.

## Conventions

- Scope: the diff against the base branch (`git diff <base>...HEAD -- '*.ts' '*.tsx' '*.js' '*.mjs'`) or the modules the user names. Read enough surrounding code to judge, but review only the scope.
- References: `ts-module-layout` (dependency rules), `ts-async-patterns` (checklist), `ts-testing` (test idioms), `domain-modeling` (invariants).
- Codebase conventions win over general advice, unless they cause a bug.
- Every finding cites `file:line` and explains **why** it matters. No finding without a concrete reason.

## Run first

When the toolchain is available, with the project's own scripts:

1. Type check: `tsc --noEmit` (or `tsc -b`). Note the `strict` flags in `tsconfig.json`; `strict: false` is itself a finding on new code.
2. Lint: the project's linter (`eslint` with `typescript-eslint` type-aware rules, `oxlint --type-aware`, or `biome check`).
3. Tests on the touched modules, and the build if the change touches config or exports.
4. When relevant: `npx madge --circular` (new cycles), `npx knip` (new unused exports or dependencies), `npm audit`/`osv-scanner` for new dependencies.

Report their failures as findings. Don't repeat what they already say in your own words.

## Checklist

**Type safety**
- `any` (explicit or implicit) where a real type or `unknown` + narrowing works.
- `as` casts that assert instead of check, especially on external data; double casts (`as unknown as T`).
- Non-null assertions (`!`) without a reason the value can't be null.
- `@ts-ignore` instead of `@ts-expect-error` with an explanation; suppressions hiding a real error.
- Exhaustiveness: `switch` over a union without a `never` check in `default`.
- Index access on arrays and records treated as always defined (with `noUncheckedIndexedAccess` off).

**Boundaries and validation**
- External input (HTTP bodies, query params, env vars, queue messages, `JSON.parse`, third-party responses) validated at the boundary with a schema (`zod`, `valibot`, class-validator in Nest), not trusted via a type annotation.
- Invariants that can be bypassed: public mutable fields on an aggregate, constructors or factories that skip validation, objects returned by reference and mutated by callers.
- Money as floating point; dates handled without an explicit timezone; IDs compared across types.

**Errors**
- Thrown values that aren't `Error` instances; errors without `cause` when wrapping (`new Error('load order', { cause: err })`).
- `catch (e)` that assumes `e` is an `Error` without narrowing.
- Errors swallowed (`catch {}` with no comment), or logged **and** rethrown (handled twice).
- Expected domain failures modeled as generic `Error`, so callers can't branch on them.
- `return promise` inside `try` without `await`, so the `catch`/`finally` never sees the rejection.

**Async** (see `ts-async-patterns`)
- Floating promises; `async` callbacks in `forEach`/`map` whose results nobody awaits.
- Unbounded `Promise.all` over input collections.
- Missing `AbortSignal` or timeout on outgoing calls; `fetch` without a deadline.
- Read-modify-write of shared state across an `await`.
- Timers, intervals and event listeners never cleared; sync or CPU-heavy work on the event loop.

**Design and coupling** (see `ts-module-layout`)
- Domain code importing the ORM, the HTTP framework, SDKs or `process.env`.
- New barrel files, generic folders (`utils/`, `common/`) gaining code, new import cycles.
- Interfaces declared next to their only implementation "for mocking".
- Exports that don't need to be exported; default exports where the codebase uses named ones.
- Framework decorators (Nest, TypeORM) leaking into domain types.

**Idioms**
- Union types or `as const` objects vs `enum`: follow the codebase; flag mixing styles in the same module.
- `interface` vs `type`: follow the codebase.
- `==` instead of `===`; truthiness checks that misfire on `0` or `''`.
- Mutating function parameters; shared mutable module-level state.
- Mixed ESM/CommonJS in the same package; relative ESM imports without `.js` under `nodenext`.

**Resources and performance**
- Connections, file handles and streams not released in `finally` or `await using`.
- N+1 queries in loops (see `query-performance`), unbounded result sets without pagination.
- Large synchronous `JSON.parse`/`readFileSync` in request paths; accidental quadratic work (`array.includes` inside a loop over the same array).
- Front-end: unnecessary re-renders from unstable props, effects without cleanup, missing dependency arrays.

**Tests** (see `ts-testing`)
- The change has tests; a bug fix has a reproducing test.
- No real waits, no order dependence, no assertions on error strings, no unawaited `rejects`.

## Severity

| Level | Meaning |
|---|---|
| Blocker | Bug, data loss, unvalidated external input, unhandled rejection, leak, security issue. Must fix before merge. |
| Major | Breaks a design rule, weakens type safety on a boundary, or makes the next change risky. Should fix now. |
| Minor | Clarity or idiom; fix if cheap. |
| Nit | Preference. Optional; keep few. |

## Format

```
## Summary
<one paragraph: overall assessment, blockers count>

## Tool results
<tsc / lint / tests / cycles: pass or failures>

## Findings
| # | File:line | Severity | Issue | Why it matters | Suggested fix |
|---|---|---|---|---|---|

## What's good
<one or two things worth keeping>
```

## Avoid

- Formatting comments that the formatter handles.
- Findings without `file:line` or without a reason.
- Burying blockers among nits.
- Asking for more types where the inferred type is already exact.
- Suggesting a rewrite when a local fix works.
- Reviewing code outside the requested scope.
- Claiming tools passed without running them.
