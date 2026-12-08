# Engine-specific tools

## PostgreSQL

**Plans**

```sql
EXPLAIN SELECT ...;                        -- estimated plan, does not run
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;     -- runs it: real times, rows, cache vs disk
```

- `Seq Scan` = full scan; `Index Scan` / `Index Only Scan` / `Bitmap Heap Scan` = index used. `Index Only Scan` means the index covered the query.
- Compare `rows=` (estimate) with `actual rows=`. Large gaps → run `ANALYZE table_name;`.
- `BUFFERS`: `shared hit` = read from cache, `shared read` = read from disk. Lots of reads → working set doesn't fit in memory, or the query touches too much data.
- Wrap writes in `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;` — `ANALYZE` executes them.

**Indexes**

```sql
CREATE INDEX ON users (lower(email));                          -- expression index
CREATE INDEX ON orders (user_id, created_at) WHERE status = 'active';   -- partial
CREATE INDEX ON users (country, last_login) INCLUDE (email);  -- covering (11+)
CREATE INDEX CONCURRENTLY ...;                                 -- no write lock on prod tables
CREATE EXTENSION pg_trgm;
CREATE INDEX ON products USING gin (name gin_trgm_ops);       -- fast LIKE '%x%'
```

The query must use the exact same expression as the expression index (`lower(email) = ...`).

**Other**

- Materialized views: `CREATE MATERIALIZED VIEW ...`, `REFRESH MATERIALIZED VIEW CONCURRENTLY ...` (needs a unique index; readers are not blocked).
- Parallel query: look for `Parallel Seq Scan` / `Parallel Aggregate`; tuned by `max_parallel_workers_per_gather`. Only helps large scans and aggregates.
- Bulk update from values: `UPDATE t SET col = v.col FROM (VALUES (1,'a'),(2,'b')) v(id,col) WHERE t.id = v.id;`

## MySQL (InnoDB)

**Plans**

```sql
EXPLAIN SELECT ...;
EXPLAIN FORMAT=JSON SELECT ...;
EXPLAIN ANALYZE SELECT ...;   -- 8.0.18+, runs the query
```

- `type`: `ALL` = full scan (bad on big tables); `range`, `ref`, `eq_ref`, `const` = index used.
- `rows` = estimated rows examined; compare with rows actually returned.
- `Extra: Using index` = covering; `Using filesort` / `Using temporary` = extra sort or temp table worth eliminating.
- Stale stats: `ANALYZE TABLE t;`.

**Indexes**

- No partial indexes. Functional indexes exist since 8.0.13: `CREATE INDEX idx ON users ((lower(email)));`. Otherwise, a generated column plus an index on it:

  ```sql
  ALTER TABLE users ADD COLUMN email_lower VARCHAR(255)
    GENERATED ALWAYS AS (LOWER(email)) STORED;
  CREATE INDEX idx_users_email_lower ON users (email_lower);
  ```

- No `INCLUDE`: to cover a query, append the columns to the index key. The InnoDB secondary indexes already carry the primary key.
- Full text: `FULLTEXT INDEX (name, description)` + `MATCH(name, description) AGAINST ('term' IN BOOLEAN MODE)`.
- Comparing a string column to a number casts the column → index skipped. Quote the literal.

**Other**

- Optimizer hints: `SELECT /*+ INDEX(o idx_orders_date) JOIN_ORDER(u, o) */ ...`. Last resort; comment why.
- Buffer pool: `innodb_buffer_pool_size` ~70–80% of RAM on a dedicated server. Disk reads ratio: `Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests` (from `SHOW GLOBAL STATUS`) should stay under ~1%.
- No materialized views: use a summary table refreshed by a job or event.

## SQL Server

**Plans**

- SSMS: "Include Actual Execution Plan" (Ctrl+M). Thick arrows = many rows; check each operator's cost percentage.
- Text: `SET SHOWPLAN_TEXT ON;` (estimated) or `SET STATISTICS IO, TIME ON;` (real reads and time).
- `Table Scan` / `Clustered Index Scan` on a large table with a selective filter → missing index. `Key Lookup` → the index doesn't cover; add `INCLUDE` columns.

**Indexes**

```sql
CREATE INDEX ix ON users (country, last_login) INCLUDE (email);              -- covering
CREATE INDEX ix ON orders (user_id) WHERE status = 'active';                 -- filtered
CREATE NONCLUSTERED COLUMNSTORE INDEX ix_cs ON orders (order_date, region, total_amount);
```

Columnstore suits analytical scans and aggregates over many rows, not point lookups by key. It can coexist with the rowstore indexes on the same table.

**Other**

- Query Store (`ALTER DATABASE db SET QUERY_STORE = ON;`): history of queries and plans; find regressions and force a known-good plan.
- `ALTER DATABASE db SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);` reverts plan regressions automatically. Index recommendations are in `sys.dm_db_tuning_recommendations`; review them before applying.
- Indexed views are the equivalent of materialized views.
