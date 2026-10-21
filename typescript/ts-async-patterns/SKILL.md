---
name: ts-async-patterns
description: Use when TypeScript or JavaScript code needs concurrency or has async bugs (Node services, workers, scripts): decides whether concurrency is needed, then guides promise ownership, AbortSignal cancellation and timeouts, bounded concurrency, stream backpressure, worker threads for CPU work and graceful shutdown, with a leak checklist.
---

# TypeScript Async Patterns

Node runs your code on one thread and does I/O concurrently. That makes concurrency easy to start and easy to get wrong: a `Promise.all` over ten thousand items opens ten thousand connections, a forgotten promise rejects with nobody listening, and a `setInterval` keeps the process alive after shutdown. Every async operation needs an owner who awaits it and a way to stop it.

The default output is a **pattern choice with its rationale and a checklist**. Write code only when the user asks for it.

## Conventions

- Inputs: throughput and latency targets from `requirements-gathering` / `observability`, rate limits of downstream services, the existing code.
- Existing patterns in the codebase win. Platform APIs first (`AbortController`, `node:stream/promises`, `node:timers/promises`, `node:worker_threads`), then small focused libraries (`p-limit`, `p-map`, `piscina`) when the project allows dependencies.
- Floating promises are caught by the linter (`@typescript-eslint/no-floating-promises` or oxlint `typescript/no-floating-promises`); see `ts-code-review`.

## Decide first

Concurrency is justified when work is **independent** and I/O-bound (calls, queries, files). CPU-bound work does not get faster with more promises: it blocks the event loop and needs worker threads or another process. "Make it faster" without a measurement is not a reason. Sequential `for … of` with `await` is the default.

## Rules

- **Ownership**: the function that starts async work awaits it or hands it to someone who does. No fire-and-forget in request paths. A deliberate background task goes through a queue or a supervisor that logs and retries.
- **Cancellation**: every long or outgoing operation accepts an `AbortSignal` and passes it down (`fetch(url, { signal })`, database drivers, `setTimeout` from `node:timers/promises`). Combine signals with `AbortSignal.any([parent, AbortSignal.timeout(ms)])`.
- **Deadlines**: every outgoing call has a timeout derived from the caller's budget. `fetch` has no default timeout.
- **Bounded concurrency**: never `Promise.all(items.map(fn))` over unbounded input. Use a limit (`p-limit`, `p-map` with `concurrency`, or a small worker pool).
- **Errors**: every promise has a handler. Choose deliberately between `Promise.all` (fail fast; the others keep running unless you abort them) and `Promise.allSettled` (collect every outcome). An unhandled rejection crashes a Node process by default; that is correct, so don't silence it globally.
- **Shared state**: the event loop makes single statements atomic, not sequences across `await`. A read-modify-write that spans an `await` needs a lock, a queue or a transaction.
- **Resources**: release in `finally` or with `await using` (explicit resource management) for connections, file handles and locks. Remove listeners and clear timers you created.
- **Never block the loop**: no synchronous crypto, compression, big `JSON.parse` or `*Sync` file APIs in request paths.

## Patterns

| Need | Pattern |
|---|---|
| Run N independent tasks, fail fast on first error | `Promise.all` with a limit, plus an `AbortController` aborted on the first failure |
| Run N tasks, report every outcome | `Promise.allSettled` with a limit; map results by index |
| Process a stream of jobs with fixed parallelism | Bounded worker pool (`p-limit` / `p-map`) or a queue with N consumers |
| Transform data in stages | `node:stream` + `pipeline()` from `node:stream/promises`, or async generators consumed with `for await` |
| Call many backends, merge results | Fan-out with a limit and per-call `AbortSignal.timeout`; collect into an array indexed by position |
| CPU-bound work | `worker_threads` (a pool such as `piscina`), never on the main thread |
| Rate-limit calls to a dependency | Token bucket or the provider's limiter; honor `Retry-After` |
| Avoid duplicate concurrent work | Memoize the in-flight promise by key (single-flight) and clear it on settle |
| Retry a transient failure | Exponential backoff with jitter and a max attempt count, only for idempotent operations |

## Backpressure

When producers outpace consumers, choose deliberately:

- **Block**: respect `write()` returning `false` and wait for `'drain'`, or use `pipeline()` which does it for you. Default for internal pipelines.
- **Reject**: return `429`/`503` when the queue is full. For request-driven services.
- **Drop or sample**: for telemetry-like data where loss is acceptable. Count drops as a metric.

Never an unbounded array used as a queue: it turns overload into heap exhaustion.

## Graceful shutdown

On `SIGTERM`/`SIGINT`: stop accepting work (`server.close()`, then `server.closeIdleConnections()`), abort the root `AbortController`, wait for in-flight work with a deadline, flush and close resources (database pool, queue consumers, telemetry), then exit. Register the handlers once, in the composition root. Frameworks provide hooks for this (`app.enableShutdownHooks()` in NestJS, `onClose` in Fastify).

## Checklist

- [ ] Every promise is awaited, returned, or explicitly owned by a supervisor.
- [ ] Every long or outgoing operation receives an `AbortSignal` and has a timeout.
- [ ] Concurrency over collections is bounded.
- [ ] Fail-fast groups abort the remaining work on the first error.
- [ ] No read-modify-write of shared state across an `await` without a lock or transaction.
- [ ] No CPU-heavy or `*Sync` work on the event loop in request paths.
- [ ] Listeners, intervals and timers created are removed on shutdown.
- [ ] Shutdown drains in-flight work within a deadline.
- [ ] Tests use fake timers (`vi.useFakeTimers()`, `mock.timers` in `node:test`) or injected clocks instead of real waits.

## Format

```
## Problem
<workload, input size, targets, I/O- or CPU-bound>

## Decision
<sequential | pattern>, because <reason>. Limit: <n>, from <measurement or downstream limit>.
Cancellation/timeouts: <signals and budgets>. Backpressure: <block | reject | drop>. Shutdown: <sequence>.

## Checklist
<items with ✅/❌ for existing code>
```

## Next

- `ts-testing` for fake-timer and abort-path tests.
- `ts-code-review` checks the checklist on the implementation.
- `observability`: event-loop lag, queue depth, in-flight count and drops as metrics.

## Avoid

- `Promise.all` over unbounded input.
- `async` callbacks passed to `forEach` (nothing awaits them).
- Promises started and never awaited in request paths.
- `setTimeout`-based sleeps for synchronization.
- Swallowing errors with `.catch(() => {})`, or a global `unhandledRejection` handler that only logs.
- CPU-bound work on the main thread.
- Adding concurrency without a measurement that it helps.
