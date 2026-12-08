---
name: db-query-optimization
description: Diagnose and fix slow SQL queries. Use when writing or reviewing SQL or ORM data-access code, when a query or endpoint is slow, when reading EXPLAIN / execution plans, choosing or designing indexes, paginating large result sets, doing bulk updates, or spotting N+1 queries. Covers PostgreSQL, MySQL and SQL Server.
---

# SQL query optimization

Measure first, change second, measure again. Never optimize a query without its execution plan and realistic data volumes: what is fast on 1k rows can collapse on 1M.

## Workflow

1. **Get the plan.** `EXPLAIN` shows the estimated plan; `EXPLAIN ANALYZE` (PostgreSQL) actually runs the query — careful with slow or writing queries in production. Commands per engine: [references/engines.md](references/engines.md).
2. **Read it for these signals:**
   - Full scan on a large table (`Seq Scan`, MySQL `type: ALL`) with a selective `WHERE` → missing or unusable index.
   - Estimated rows far from actual rows → stale statistics (`ANALYZE` / `ANALYZE TABLE` / `UPDATE STATISTICS`) before anything else.
   - Nested loop joining two large inputs without an index on the inner side.
   - One node holding most of the cost → that is the only target worth touching.
   - Explicit sort on a large set that an index could deliver pre-ordered.
3. **Fix the cause** with the anti-patterns and patterns below.
4. **Re-run the plan and time it** to confirm the change helped.

## Anti-patterns to flag

| Smell | Why it hurts | Fix |
|-------|--------------|-----|
| `SELECT *` | More I/O and network; rules out index-only (covering) scans | List only the columns used |
| N+1: one query per parent row, usually from an ORM loop | N round trips | One `JOIN`, or a second batched query `WHERE fk IN (...)`. Prefer the batch when each parent has many children (a join repeats parent data per child row) |
| Function on an indexed column in `WHERE` (`YEAR(created_at) = 2024`, `LOWER(email) = ...`) | Index on the raw column can't be used | Rewrite as a range on the raw column (`created_at >= '2024-01-01' AND created_at < '2025-01-01'`), or index the expression / a generated column |
| Comparing a column to a literal of another type (`varchar_col = 123`) | The engine may cast the column per row → index skipped | Match the literal type to the column type |
| `OR` across different columns | Often a single full scan | `UNION` of two indexed queries (`UNION ALL` if duplicates are impossible or acceptable). Check the plan first — some engines already do index merge / bitmap OR |
| `LIKE '%term%'` | Leading wildcard can't use a B-tree | Full-text index, or trigram index (PostgreSQL `pg_trgm`) |
| Large `OFFSET` | Engine reads and discards every skipped row | Keyset pagination (below) |
| Row-by-row `INSERT`/`UPDATE` in a loop | One round trip and one statement per row | Set-based statement (below) |

## Patterns

**Composite / covering index.** Column order: equality filters first, then range or `ORDER BY` columns, then the remaining selected columns (or put those in `INCLUDE (...)` on PostgreSQL 11+ / SQL Server). If every column the query touches is in the index, the table is never read.

```sql
-- WHERE country = ? AND account_status = ? ORDER BY last_login DESC LIMIT 100
CREATE INDEX idx_users_active_login
  ON users (country, account_status, last_login DESC) INCLUDE (email);
```

Every index costs disk and slows writes. Reserve covering indexes for hot paths (high-traffic endpoints, dashboards), not every query.

**Partial / filtered index.** Index only the rows that are queried (`WHERE status = 'active'`). Smaller, stays in cache, and writes to other rows don't touch it. The query's `WHERE` must imply the index predicate. PostgreSQL: partial index; SQL Server: filtered index; MySQL: not supported.

**Keyset pagination.** Page by the last seen key instead of `OFFSET`; add a unique tiebreaker so equal values are not skipped or repeated, and back it with an index in the same order.

```sql
SELECT id, created_at, ... FROM items
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Trade-off: no "jump to page N"; suits infinite scroll and next/previous.

**Set-based bulk changes.** One `UPDATE ... WHERE id IN (...)` for a shared value. For different values per row, load them into a temp table (or a `VALUES` list) and do a single `UPDATE ... FROM` join. Typically orders of magnitude faster than looping.

**Precompute expensive aggregates.** For reports or dashboards that tolerate staleness, use a materialized view (PostgreSQL; refresh on a schedule, `REFRESH ... CONCURRENTLY` needs a unique index) or a summary table maintained by a job. Index the result like a table.

**Denormalize deliberately.** Copying a value to avoid a hot join (e.g. `primary_category_id` on `products`) is valid only on a measured hot path, and you now own keeping it consistent.

**Optimizer hints are a last resort.** Use them only after proving the planner is wrong (and after refreshing statistics), and comment why next to the hint.

## When to stop

Stop when the query is no longer the bottleneck users feel. 10 s → 1 s matters; 100 ms → 50 ms rarely justifies extra indexes or complexity. Sometimes the right fix is outside SQL: caching, read replicas, async jobs, or a feature that needs less data.
