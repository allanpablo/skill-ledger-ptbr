---
name: query-performance
description: Use when a SQL query is slow or a database is under load: reads EXPLAIN ANALYZE plans, finds the cause (missing indexes, bad estimates, non-sargable predicates, N+1, offset pagination), and proposes ranked indexes and rewrites with verification.
---

# Query Performance

A slow query is a plan problem until proven otherwise. The plan shows what the database actually did. Guessing indexes without reading it adds write cost and often doesn't help.

The default output is a **diagnosis and ranked fixes**. Create indexes or change code only when the user asks for it, and create indexes through `data-migrations`.

## Conventions

- Default dialect is PostgreSQL. Name the dialect when advice is specific to it.
- Inputs: the query (with real parameter values), the plan, the schema and indexes (from `data-migrations`), table sizes, and how often the query runs (from `observability` or `pg_stat_statements`).
- Never run `EXPLAIN ANALYZE` on writes (`INSERT`/`UPDATE`/`DELETE`) in production. It executes them. Use a transaction with `ROLLBACK`, or a copy.

## Gather

1. The query with realistic parameters, not placeholders.
2. `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` on data of production size. A plan from a 100-row dev database tells nothing.
3. `\d+ <table>` for columns and indexes; row counts.
4. Frequency × duration from `pg_stat_statements`: a 5 ms query run 10,000 times a minute matters more than a 2 s monthly report.

## Read the plan

Read bottom-up; find the node where most time goes (`actual time` × `loops`).

| Signal | Likely cause |
|---|---|
| `rows=` estimate off from `actual rows` by 10× or more | Stale or insufficient statistics; correlated columns |
| `Seq Scan` with a selective filter on a large table | Missing index, or a predicate the index can't use |
| `Rows Removed by Filter` large | Index on the wrong columns, or no index |
| `Nested Loop` with many `loops` over a large inner side | Bad estimate; missing index on the join key |
| `Sort` / `Hash` with `external merge` or `Disk:` | `work_mem` too small, or sorting more rows than needed |
| `Buffers: read` high vs `hit` | Cold cache or too much data touched |
| `Index Scan` then many heap fetches | Covering index (`INCLUDE`) could allow an `Index Only Scan` |
| Long time in `Limit` over `Offset` | Offset pagination scanning skipped rows |

## Common causes and fixes

- **Missing index**: composite index with equality columns first, then range/sort columns. Partial index (`WHERE status = 'open'`) when queries target a small subset.
- **Non-sargable predicate**: functions or casts on the column (`WHERE lower(email) = …`, `WHERE created_at::date = …`), leading wildcard `LIKE '%x'`, implicit type mismatch. Rewrite, or use an expression index.
- **Stale statistics**: `ANALYZE <table>`; raise the statistics target on skewed columns; extended statistics for correlated columns.
- **N+1**: one query per row from application code. Batch with `IN`/`ANY($1)` or a join. Detected in traces, not in single plans.
- **Offset pagination**: switch to keyset (`WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT n`), in line with cursor pagination in `api-design`.
- **Too much data**: `SELECT *` on wide rows, missing `LIMIT`, aggregates over the whole history. Select the columns needed; pre-aggregate if it's a report.
- **`OR` across columns** blocking index use: rewrite as `UNION ALL`.
- **Correlated subqueries**: rewrite as joins or `LATERAL`.

## Verify

Re-run the same `EXPLAIN (ANALYZE, BUFFERS)` after the change, on the same data, and compare time and buffers. Check the write cost of any new index on hot tables. Remove indexes the change made unused (`pg_stat_user_indexes.idx_scan = 0` over a representative period).

## Format

```
## Query
<SQL, parameters, frequency, current duration>

## Diagnosis
| Plan node | Observation (estimate vs actual, time, buffers) | Cause |

## Fixes (ranked by expected effect / cost)
| # | Fix | Expected effect | Cost (write overhead, migration, code change) |

## Verification
<plan before → after; numbers>
```

## Next

- `data-migrations` to create indexes (`CONCURRENTLY`) or change the schema.
- `observability`: latency SLI for the affected endpoint, to confirm the effect in production.

## Avoid

- Adding indexes without reading the plan.
- Plans from small or unrepresentative data.
- `EXPLAIN ANALYZE` on writes in production.
- An index per column instead of one composite index for the query.
- Query hints or planner settings as a first fix.
- Claiming an improvement without before/after numbers.
