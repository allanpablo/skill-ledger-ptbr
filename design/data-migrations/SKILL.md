---
name: data-migrations
description: Use when designing a relational schema or changing one in production: maps aggregates to tables, enforces invariants with constraints, derives indexes from query patterns, and plans zero-downtime migrations with a rollback per step.
---

# Data Migrations

The schema is the longest-lived part of a system: code is replaced, data stays. This skill designs the schema from the domain model and plans changes so that the running application never sees a database it can't handle.

The default output is a **schema and an ordered migration plan**. Write migration files only when the user asks for it, using the codebase's migration tool.

## Conventions

- Inputs: aggregates, value objects and invariants from `domain-modeling`; query patterns from `api-design`; retention and classification from `lgpd-compliance`.
- Follow the codebase: its database, migration tool (Prisma Migrate, Drizzle Kit, TypeORM, Knex, `node-pg-migrate`, Flyway…), naming style and file layout. Never mix tools.
- Default dialect is PostgreSQL. Say so when a feature is dialect-specific.
- Unknown data volumes or traffic go to **Open questions**: they decide whether a step needs batching.

## From the domain model to tables

- **Aggregate** → one root table plus tables for inner entities, with a foreign key to the root and `ON DELETE CASCADE` only inside the aggregate. One aggregate is saved in one transaction.
- **Between aggregates**: reference by ID. A foreign key is fine inside the same database; never cascade across aggregates.
- **Value object** → columns on the owner's table (`period_start`, `period_end`), or a JSON column only when it is never queried by its parts.
- **Invariants** the database can enforce become constraints: `NOT NULL`, `CHECK (period_end >= period_start)`, `UNIQUE`, foreign keys, exclusion constraints. The domain checks them too; the constraint is the last line of defense.
- **Optimistic concurrency** (`ETag` in `api-design`) → a `version` column incremented on every update.
- **Money**: `numeric(19,4)` plus a currency column. **Time**: `timestamptz` in UTC.
- **Personal data**: mark the columns classified by `lgpd-compliance`; plan how retention deletes or anonymizes them.

## Indexes

- Derive from real query patterns (each list, filter and sort in `api-design`), not from guesses.
- Primary keys and unique constraints are already indexed. Foreign keys are not in PostgreSQL: index them when you join or delete through them.
- Composite index column order: equality columns first, then range/sort columns.
- Every index slows writes. Each one names the query it serves.

## Zero-downtime changes: expand → migrate → contract

Old and new application versions run together during a deploy. Every step must work with both.

1. **Expand**: add what the new code needs, backward compatible (new nullable column, new table, new index created concurrently).
2. **Migrate**: deploy code that writes to old and new; backfill existing rows in batches; then switch reads to the new structure.
3. **Contract**: after the old code is gone, remove the old column or table in a later release.

Recipes:

| Change | Safe sequence |
|---|---|
| Add a required column | Add nullable (or with a constant default) → backfill → `CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE` → `SET NOT NULL` (PostgreSQL 12+ skips the full scan) |
| Rename a column | Add new → dual-write → backfill → read new → drop old. Never `RENAME` with live traffic. |
| Change a type | Same as rename, with a converted column |
| Add an index | `CREATE INDEX CONCURRENTLY` (outside a transaction) |
| Add a foreign key | `NOT VALID`, then `VALIDATE CONSTRAINT` |
| Drop a column | Stop reading it → stop writing it → drop in a later release |

- Backfills run in batches of a bounded size, are idempotent and resumable, and never run inside the schema migration's transaction.
- Set `lock_timeout` on migrations so a blocked `ALTER` fails fast instead of queueing all traffic behind it.

## Rollback

Each step states its rollback. Expand steps roll back by dropping what they added. Contract steps destroy data: they have **no rollback** except a restore, so they run only after the new version is stable, and the plan says so.

## Format

```
## Schema
<DDL or table list: columns, types, constraints, indexes (each with the query it serves)>

## Migration plan
| # | Release | Step | Type (expand/migrate/contract) | Locks / duration risk | Rollback |
|---|---|---|---|---|---|

## Open questions
```

## Next

- `testing`: integration tests run the migrations against a real database, and test the constraints that mirror invariants.
- `architecture-decision-record` for database or migration-tool choices.

## Avoid

- One migration that changes schema and code in the same deploy in an incompatible way.
- Editing a migration that already ran anywhere. Write a new one.
- Backfilling millions of rows in one transaction.
- Floats for money; timestamps without time zone.
- Indexes without a query that needs them.
- Cascading deletes across aggregates.
- Dropping columns in the same release that stops using them.
