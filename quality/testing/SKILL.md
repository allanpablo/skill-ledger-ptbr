---
name: testing
description: Use when planning or writing tests in any language: turns acceptance criteria, domain invariants, derived methods, state transitions and policies into test cases, follows the codebase's own test idioms, and enforces a regression-safe change workflow.
---

# Testing

Tests are insurance against regression: whatever worked yesterday must keep working after today's change. Compiling is not evidence of correctness, static types included.

The default output is a **test plan** (cases in Given/When/Then). Write test code only when the user asks for it.

This skill is language-agnostic: it decides **what** to test and **where**. **How** to write it follows the codebase's idioms. A language skill (e.g. `ts-testing`) adds the idioms for its language; use both together.

## Conventions

- Modeling terms as pt-br followed by en-us, same as the `domain-modeling` skill.
- Case names in the user's ubiquitous language.
- Inputs: acceptance criteria from `requirements-gathering`, the model from `domain-modeling`.

## Follow the codebase

Before planning or writing tests, read the existing ones. Match:

- The test framework, runner and assertion style already in use. Don't introduce a new one.
- File placement and naming (`foo.test.ts`, `foo.spec.ts`, `foo_test.go`, `test_foo.py`, `FooTest.java`, `tests/` folder…).
- How fakes, fixtures and test data are built.
- How integration tests are separated from the fast suite (tags, markers, folders, separate commands).
- The commands CI runs.

When the codebase has no tests yet, use the language's standard tooling and its most common conventions, with the fewest dependencies.

## Change workflow

Apply to every change, before discussing technique:

1. **Bug fix**: write a test that reproduces the bug and fails. Fix. The test passes and stays as protection.
2. **New feature**: tests ship in the same change. No tests, not done.
3. **Legacy code without tests**: don't plan a coverage campaign. Cover what you are touching now, one test at a time.
4. **Coverage percentage is not a goal.** Cover rules, boundaries and past bugs; skip trivia.
5. **Dependency or runtime upgrade**: run the full suite before merging.
6. **Uncertain about an approach**: write the test first. It is the cheapest proof of concept.

CI runs the full suite. Locally, run only the modules you are touching.

## What to test, by layer

| Layer | Test type | Dependencies |
|---|---|---|
| Domain (VOs, entities, aggregates, policies) | Pure unit tests. This is where most tests live. | None. No mocks. |
| Application (use cases, domain services) | Unit tests of orchestration and cross-aggregate rules. | Hand-written in-memory fakes implementing the repository interfaces. |
| Infrastructure (repositories, queues, external clients) | Integration tests against real dependencies (e.g. the real database in a container). | Real services, isolated per test. |
| HTTP/transport | Handler tests: status codes, payload contract, error mapping. | Use cases replaced by fakes. |

Prefer fakes to mocks: a fake asserts the outcome; a mock asserts the call sequence and breaks on every refactor.

## From the domain model to test cases

When a model from `domain-modeling` exists, derive cases mechanically:

- **Value Object constructor**: one accepting case per valid shape. One rejecting case per invariant. Boundaries on both sides (e.g., end == start accepted, end one millisecond before start rejected).
- **Invariant**: at least one case that tries to break it through every public path that could break it, and one case at the exact limit.
- **Derived method**: typical value, zero/empty value and boundary (e.g., `Duration()` of an instant period is zero; `Contains` at start and at end).
- **Behavior / state transition**: a transition table. Every valid transition succeeds and changes state. Every invalid transition from every state returns an error and leaves the aggregate unchanged.
- **Policy**: parameter boundaries. Just below the limit, exactly at it, just above it. If the policy is configurable, test with at least two configurations.
- **Cross-aggregate rule**: application-layer test using fakes.
- **Domain event**: assert that it is emitted exactly when the fact happens, and not on rejected operations.
- **Acceptance criterion**: each Given/When/Then from `requirements-gathering` becomes at least one case at the layer where the behavior lives.
- **Assumptions and open questions**: no tests. List them as pending until the business confirms them.

## Practices

- One test per behavior, named after the behavior. Group cases of the same behavior (tables, parameterized tests).
- Test the public API. Reach internals only when there is no public path.
- **Determinism**: time, IDs and randomness are injected, never read from globals inside the domain.
- Assert on error kinds or types, never on error message strings.
- Fixtures in files for large inputs; golden files for large outputs, with a way to regenerate them.
- Property-based or fuzz testing for parsers and VO constructors that accept external input (tax IDs, emails, documents).
- Integration tests separated from the fast suite, so it stays fast. Each test owns its data: a transaction rolled back at the end, or a dedicated schema.
- Benchmarks only when performance is a stated requirement.

## Plan format

```
## <Element> (<Value Object | Aggregate | Policy | Use case>)

| Case | Given | When | Then |
|---|---|---|---|
| <name in ubiquitous language> | <state/input> | <action> | <expected result or error> |

Layer: <domain | application | infrastructure | transport>
Dependencies: <none | fakes: X, Y | real: <database, queue…>>
```

Close with **Pending**: rules that depend on unconfirmed assumptions and therefore have no tests yet.

## Avoid

- Testing getters, trivial constructors, generated code or the framework itself.
- Calling private functions directly to reach coverage.
- Mocks asserting call order instead of outcomes.
- Tests that depend on execution order, wall-clock time or shared data.
- A single giant test covering several behaviors.
- Introducing a test framework or style the codebase doesn't use.
- Skipping tests to make a deadline. Cut scope instead.
- Generating test code without being asked.
