---
name: go-code-review
description: Use when reviewing Go code or a Go diff: checks idioms, error handling, concurrency and goroutine leaks, package coupling, resource handling and tests, runs the standard analyzers, and reports findings ranked by severity.
---

# Go Code Review

Looks for what makes Go code wrong, fragile or hard to change, in that order. Style that `gofmt` and linters already enforce is not a review topic.

The default output is a **findings table**. Edit code only when the user asks for it.

## Conventions

- Scope: the diff against the base branch (`git diff <base>...HEAD -- '*.go'`) or the packages the user names. Read enough surrounding code to judge, but review only the scope.
- References: `go-package-layout` (dependency rules), `go-concurrency-patterns` (checklist), `go-testing` (test idioms), `domain-modeling` (invariants).
- Codebase conventions win over general advice, unless they cause a bug.
- Every finding cites `file:line` and explains **why** it matters. No finding without a concrete reason.

## Run first

When the toolchain is available:

1. `go build ./...` and `go vet ./...`.
2. `staticcheck ./...` or `golangci-lint run` if the project uses them.
3. `go test -race -count=1` on the touched packages.

Report their failures as findings. Don't repeat what they already say in your own words.

## Checklist

**Correctness and errors**
- Errors are checked, never discarded with `_` without a comment explaining why.
- Wrapped with context: `fmt.Errorf("load order %s: %w", id, err)`. Compared with `errors.Is` / `errors.As`, never by string.
- Sentinel or typed errors for cases callers branch on.
- No `panic` in library code for expected failures. `log.Fatal` only in `main`.
- Errors are handled once: logged **or** returned, not both.
- Nil maps written to, nil pointer dereferences, slices aliased by `append`, loop variable capture (pre-Go 1.22 modules).

**Concurrency** (see `go-concurrency-patterns`)
- Goroutines with no owner or no exit path (leaks).
- Missing or ignored `ctx`; `context.Background()` inside request paths.
- Unbounded fan-out; unbuffered sends that can block forever on early return.
- Shared state without synchronization; `sync.WaitGroup.Add` inside the goroutine.

**Design and coupling** (see `go-package-layout`)
- Domain packages importing infrastructure.
- Interfaces declared by the producer instead of the consumer; interfaces with one method used once "for mocking".
- Exported identifiers that don't need to be exported.
- Invariants that can be bypassed (exported fields on an aggregate, constructors that skip validation).
- Generic packages (`util`, `common`) gaining code.

**Idioms**
- Accept interfaces, return concrete types.
- Useful zero values; constructors only when needed.
- Short receiver names, consistent per type; no stutter (`order.OrderService`).
- `any` / reflection where a concrete type works.

**Resources and performance**
- `defer Close()` after a successful open; `rows.Err()` checked after iteration; `resp.Body` closed.
- `http.Client` with timeouts, reused, not `http.DefaultClient` in production paths.
- Allocations in hot loops, string concatenation in loops, N+1 queries (see `query-performance`).

**Tests** (see `go-testing`)
- The change has tests; a bug fix has a reproducing test.
- No `time.Sleep`, no order dependence, no assertions on error strings.

## Severity

| Level | Meaning |
|---|---|
| Blocker | Bug, data loss, race, leak, security issue. Must fix before merge. |
| Major | Breaks a design rule or makes the next change risky. Should fix now. |
| Minor | Clarity or idiom; fix if cheap. |
| Nit | Preference. Optional; keep few. |

## Format

```
## Summary
<one paragraph: overall assessment, blockers count>

## Tool results
<build / vet / staticcheck / race: pass or failures>

## Findings
| # | File:line | Severity | Issue | Why it matters | Suggested fix |
|---|---|---|---|---|---|

## What's good
<one or two things worth keeping>
```

## Avoid

- Formatting comments that `gofmt` handles.
- Findings without `file:line` or without a reason.
- Burying blockers among nits.
- Suggesting a rewrite when a local fix works.
- Reviewing code outside the requested scope.
- Claiming tools passed without running them.
