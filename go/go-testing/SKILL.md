---
name: go-testing
description: Use when writing or reviewing Go test code: table-driven subtests, standard library tooling, fakes, injected clocks, error comparison, fuzzing, golden files and integration-test isolation. Pairs with the `testing` skill, which decides what to test.
---

# Go Testing

Go idioms for test code. The `testing` skill decides **what** to test and at which layer; this one decides **how** it is written in Go. Use both together: plan with `testing`, write with `go-testing`.

Existing conventions in the codebase win over this skill.

## Conventions

- Standard library first: `testing`, `net/http/httptest`, `testing/fstest`, fuzzing. Add `github.com/google/go-cmp` only for comparing structs. No assertion or mock frameworks unless the project already uses them.
- Test files next to the code: `foo_test.go`.

## Commands

- CI gate: `go test ./... -race -count=1`.
- Locally, run only the packages you are touching: `go test ./internal/booking/...`.
- Fast suite only: `go test -short ./...`.

## Structure

- **Table-driven tests** with `t.Run(name, ...)` subtests. One table per behavior, not per function. Case names in the ubiquitous language.
- `t.Parallel()` when the test has no shared state.
- `t.Helper()` in helper functions; `t.Cleanup()` instead of manual teardown.
- Black-box by default (`package x_test`) to test the public API. Internal package tests only when there is no public path.

```go
func TestPeriod_Contains(t *testing.T) {
	t.Parallel()
	p := mustPeriod(t, start, end)

	tests := []struct {
		name string
		at   time.Time
		want bool
	}{
		{"at start", start, true},
		{"at end", end, true},
		{"one nanosecond after end", end.Add(time.Nanosecond), false},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			if got := p.Contains(tt.at); got != tt.want {
				t.Errorf("Contains(%v) = %v, want %v", tt.at, got, tt.want)
			}
		})
	}
}
```

## Dependencies

- **Fakes**: hand-written in-memory structs implementing the repository interfaces, kept in the test package or an `internal/...test` package.
- **Time**: domain code receives time as a parameter or an injected clock (`func() time.Time`); never `time.Now()` inside the domain. Same for ID generation and randomness.
- **HTTP**: `httptest.NewRecorder` for handlers, `httptest.NewServer` for clients of external APIs.
- **Files**: `testing/fstest.MapFS` for code that reads an `fs.FS`.

## Errors and comparison

- Compare errors with `errors.Is`/`errors.As` against sentinel or typed domain errors, never error strings.
- `cmp.Diff(want, got)` for structs; report as `t.Errorf("mismatch (-want +got):\n%s", diff)`.

## Data

- Fixtures in `testdata/` (ignored by the Go tool).
- Golden files for large outputs, regenerated with an `-update` flag.
- **Fuzzing** (`func FuzzX(f *testing.F)`) for parsers and VO constructors that accept external input (tax IDs, emails, documents). Seed with the table cases.

## Integration tests

- Isolated with the `//go:build integration` tag or skipped under `testing.Short()`, so the fast suite stays fast.
- Real dependencies (PostgreSQL in a container). Each test owns its data: a transaction rolled back at the end, or a dedicated schema.

## Benchmarks

`func BenchmarkX(b *testing.B)` only when performance is a stated requirement. Use `b.Loop()` (Go 1.24+) or `b.N`, and `-benchmem` to report allocations.

## Avoid

- Assertion or mock libraries the project doesn't already use.
- `time.Now()`, `rand` or global state inside code under test.
- Comparing `err.Error()` strings.
- `time.Sleep` to wait for goroutines; use channels, `sync.WaitGroup` or polling with a deadline.
- Exporting identifiers only so tests can reach them.
