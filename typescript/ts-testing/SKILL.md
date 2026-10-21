---
name: ts-testing
description: Use when writing or reviewing TypeScript or JavaScript test code: parameterized cases, the project's runner (Vitest, node:test, Jest), hand-written fakes, fake timers and injected clocks, error assertions, HTTP and network isolation, property-based testing, type tests and integration-test isolation. Pairs with the `testing` skill, which decides what to test.
---

# TypeScript Testing

TypeScript idioms for test code. The `testing` skill decides **what** to test and at which layer; this one decides **how** it is written in TypeScript or JavaScript. Use both together: plan with `testing`, write with `ts-testing`.

Existing conventions in the codebase win over this skill.

## Conventions

- Use the runner the project already has. When there is none: Vitest for TypeScript projects, `node:test` for small Node packages that want zero dependencies. Don't add Jest to a project that has Vitest, or the reverse.
- No assertion, mocking or matcher libraries beyond what the runner provides unless the project already uses them.
- Unit tests next to the code (`order.test.ts`); integration and e2e tests in `test/` with their own config or name pattern.
- Tests are type-checked like the rest of the code (`tsc --noEmit` covers them). A test that only passes because the runner strips types is not passing.

## Commands

- CI gate: the full suite plus the type check, e.g. `tsc --noEmit && vitest run` or `node --test`.
- Locally, run only what you are touching: `vitest run src/booking`, `vitest -t "<case name>"`, `node --test --test-name-pattern "<name>"`.
- Fast suite and integration suite are separate commands (`test` and `test:e2e`/`test:integration`).

## Structure

- **Parameterized cases**: `it.each` / `test.each` with an array of named objects, or a `for … of` loop over cases calling `test(name, …)`. One table per behavior, not per function. Case names in the ubiquitous language.
- `describe` groups one behavior; no deep nesting.
- Black-box by default: import the module's public API. Don't export internals only so tests can reach them.
- Each test builds its own data; `beforeEach` only for setup that every case truly shares. No state leaking between tests.

```ts
describe('Period.contains', () => {
  const period = mustPeriod(start, end); // test helper: builds a valid Period or fails the test

  it.each([
    { name: 'at start', at: start, want: true },
    { name: 'at end', at: end, want: true },
    { name: 'one millisecond after end', at: new Date(end.getTime() + 1), want: false },
  ])('$name', ({ at, want }) => {
    expect(period.contains(at)).toBe(want);
  });
});
```

## Dependencies

- **Fakes**: hand-written in-memory classes implementing the repository interface (`class InMemoryBookingRepository implements BookingRepository`). Structural typing means a plain object also works; keep it typed.
- **Mocks**: `vi.fn()` / `mock.fn()` only to observe a call that is the behavior itself (an event published, an email sent). Not to replace the system under test's collaborators by default.
- **Module mocking** (`vi.mock`, `jest.mock`) is a last resort: it couples the test to file paths and hides missing seams. Prefer passing the dependency in.
- **Time**: domain code receives time as a parameter or an injected clock (`() => Date`); never `new Date()` or `Date.now()` inside the domain. For code with timers, use fake timers (`vi.useFakeTimers()`, `mock.timers.enable()` in `node:test`) and advance them explicitly. Same for IDs and randomness.
- **HTTP handlers**: the framework's in-process injection (`app.inject()` in Fastify, `supertest` against the Nest/Express app), not a real port.
- **Outgoing HTTP**: intercept at the network layer (`msw`, or `undici`'s `MockAgent` for built-in `fetch`). Fail the test on any unmatched request.
- **Environment**: config is passed in; tests never depend on the developer's `.env`.

## Errors and comparison

- Assert on error type or code: `await expect(promise).rejects.toBeInstanceOf(InvalidPeriodError)`, or on a `code` field. Never on the message string.
- When the code returns results instead of throwing (`Result`/`Either`), assert on the error variant, not on a thrown exception.
- `toEqual` for value comparison, `toStrictEqual` when `undefined` properties and class identity matter. Use `expect.objectContaining` sparingly; partial assertions hide regressions.
- Always `await` or `return` assertions on promises. A missing `await` on `rejects` makes the test pass vacuously.

## Data

- Fixtures in `test/fixtures/`; builders (`aBooking({ … })`) for domain objects with sensible defaults.
- Snapshots only for large, stable, reviewed outputs (generated documents, serialized contracts). Never for objects you could assert field by field.
- **Property-based testing** (`fast-check`) for parsers and value-object constructors that accept external input (tax IDs, emails, documents). Seed with the table cases.
- **Type tests** for public library types: `expectTypeOf` (Vitest) or `tsd`, run in CI.

## Integration tests

- Separate command and config, so the fast suite stays fast.
- Real dependencies (PostgreSQL in a container via Testcontainers or a compose service). Each test owns its data: a transaction rolled back at the end, or a dedicated schema/database.
- No test depends on another test's run order.

## Benchmarks

`vitest bench` (or `node:test` with `performance.now()` in a dedicated script) only when performance is a stated requirement. Benchmarks don't run in the fast suite.

## Avoid

- A second test framework or assertion library.
- `new Date()`, `Math.random()`, `crypto.randomUUID()` or global state inside code under test.
- Asserting on error message strings.
- Real `setTimeout` waits or polling without a deadline.
- `vi.mock` of your own modules as the default way to isolate.
- Unawaited `expect(...).rejects` / `resolves`.
- `any` in tests to silence the type checker.
- Exporting identifiers only so tests can reach them.
