---
name: go-concurrency-patterns
description: Use when Go code needs concurrency or has concurrency bugs: decides whether concurrency is needed, then guides goroutine ownership, context cancellation, errgroup, worker pools, backpressure, fan-out/fan-in and graceful shutdown, with a leak checklist.
---

# Go Concurrency Patterns

Goroutines are cheap to start and expensive to get wrong: leaks, races and unbounded fan-out show up only under load. Every goroutine needs an owner who knows when it stops.

The default output is a **pattern choice with its rationale and a checklist**. Write code only when the user asks for it.

## Conventions

- Inputs: throughput and latency targets from `requirements-gathering` / `observability`, rate limits of downstream services, the existing code.
- Existing patterns in the codebase win. Standard library and `golang.org/x/sync` first.
- Tests always run with `-race` (see `go-testing`).

## Decide first

Concurrency is justified when work is **independent** and either I/O-bound (calls, queries) or CPU-bound on large inputs. It is not justified to "make it faster" without a measurement. Sequential code is the default.

## Rules

- **Ownership**: the function that starts a goroutine is responsible for stopping it and waiting for it. No fire-and-forget in request paths.
- **Context**: every blocking operation takes `ctx` and stops on `ctx.Done()`. Pass it as the first parameter; never store it in a struct.
- **Deadlines**: every outgoing call has a timeout (`context.WithTimeout`), derived from the caller's budget.
- **Bounded concurrency**: never one goroutine per item for unbounded input. Use a limit.
- **Channel ownership**: the sender closes; receivers never close. A nil or unbuffered channel blocks; know which one you have.
- **Share by communicating** for pipelines; **mutex** for protecting state. Don't build a mutex out of channels.
- **Errors** travel back to the owner (`errgroup`, result structs). A goroutine never panics or logs and forgets.

## Patterns

| Need | Pattern |
|---|---|
| Run N independent tasks, fail fast on first error | `errgroup.WithContext` + `g.SetLimit(n)` |
| Process a stream of jobs with fixed parallelism | Worker pool: bounded jobs channel, N workers, results channel, `WaitGroup` to close results |
| Stages that transform data | Pipeline: each stage owns its output channel and closes it; all stages select on `ctx.Done()` |
| Call many backends, merge results | Fan-out/fan-in with `errgroup`; collect into a slice indexed by position to avoid locks |
| Protect shared state | `sync.Mutex` / `RWMutex`; `atomic` for counters; `sync.Once` for lazy init |
| Rate-limit calls to a dependency | `golang.org/x/time/rate` |
| Avoid duplicate concurrent work | `golang.org/x/sync/singleflight` |

## Backpressure

When producers outpace consumers, choose deliberately:

- **Block**: bounded channel; the producer waits. Default for internal pipelines.
- **Reject**: return `429`/`503` immediately when the queue is full. For request-driven services.
- **Drop or sample**: for telemetry-like data where loss is acceptable. Count drops as a metric.

Never an unbounded buffer or queue: it turns overload into memory exhaustion.

## Graceful shutdown

`signal.NotifyContext` for SIGINT/SIGTERM → stop accepting work (`http.Server.Shutdown`) → cancel the root context → wait for workers with a deadline → flush and close resources.

## Checklist

- [ ] Every goroutine has an owner that waits for it.
- [ ] Every goroutine exits on `ctx.Done()` or channel close.
- [ ] Concurrency is bounded.
- [ ] No send on a channel nobody will receive from (classic leak on early return).
- [ ] Shared state is protected; `go test -race` passes.
- [ ] Timeouts on every outgoing call.
- [ ] Shutdown drains in-flight work within a deadline.
- [ ] Tests use `testing/synctest` (Go 1.25+) or injected clocks instead of `time.Sleep`.

## Format

```
## Problem
<workload, input size, targets>

## Decision
<sequential | pattern>, because <reason>. Limit: <n>, from <measurement or downstream limit>.
Backpressure: <block | reject | drop>. Shutdown: <sequence>.

## Checklist
<items with ✅/❌ for existing code>
```

## Next

- `go-testing` for race-enabled and synctest-based tests.
- `go-code-review` checks the checklist on the implementation.
- `observability`: queue depth, worker utilization and drops as metrics.

## Avoid

- `go func()` without a way to stop or wait for it.
- `time.Sleep` for synchronization.
- Unbounded goroutines per request item.
- Closing a channel from the receiver side.
- `context.Background()` deep inside request handling.
- Adding concurrency without a measurement that it helps.
