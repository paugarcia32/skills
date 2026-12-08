# Modeling patterns

## Hierarchies (trees)

| Model | Reads | Moves / inserts | Use for |
|-------|-------|-----------------|---------|
| **Adjacency list** `parent_id FK` | Subtree or ancestors via `WITH RECURSIVE` | One-row update | Default, and anything that changes often (comments, org charts) |
| **Materialized path** `path = '1/4/9/'` | `LIKE '1/4/%'` with an index (PostgreSQL `ltree`) | Moving a subtree rewrites every descendant path | Stable, read-heavy trees (categories) |
| **Closure table** `(ancestor_id, descendant_id, depth)` | Joins only, any depth | Insert or delete O(depth) rows | Frequent "all descendants" queries with full FK integrity |
| **Nested set** `(lft, rgt)` | Fast subtree reads | Insert renumbers half the tree | Rarely-changing taxonomies only |

Start with the adjacency list plus an index on `parent_id`; recursive CTEs are fast enough for most trees. Prevent cycles with a `CHECK (parent_id <> id)` and application logic, or with the closure table.

## Polymorphic associations (comments on posts *or* photos)

In order of preference:

1. **Exclusive FK columns.** One nullable FK per target, plus a check that exactly one is set. Real FKs and cascades.

   ```sql
   CREATE TABLE comments (
     id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     post_id  BIGINT REFERENCES posts(id),
     photo_id BIGINT REFERENCES photos(id),
     body TEXT NOT NULL,
     CONSTRAINT chk_comments_one_target CHECK (num_nonnulls(post_id, photo_id) = 1)
   );
   ```

   In MySQL or SQL Server, write the check as `(post_id IS NOT NULL) + (photo_id IS NOT NULL) = 1`, or with a `CASE` expression.

2. **Common supertype.** A `commentables(id)` table referenced by `posts.commentable_id` and `photos.commentable_id`. Comments reference `commentables`. Scales to many target types and keeps FKs.

3. **`(commentable_type, commentable_id)` without an FK** (the ORM default). Easiest, but the DB can't guarantee the target exists. Accept it only with many or growing types, and clean up orphans on target delete.

## Multi-tenancy

| Approach | Isolation | Cost |
|----------|-----------|------|
| Shared tables + `tenant_id` | Lowest; noisy neighbours | Simplest; one migration run |
| Schema per tenant | Medium; per-tenant backup and restore | Migrations × N; catalog bloat at thousands of tenants |
| Database per tenant | Highest; movable per server | Most ops work; cross-tenant reporting is hard |

With shared tables:

- Put `tenant_id NOT NULL` on every tenant-owned table and **first** in composite indexes and unique constraints (`UNIQUE (tenant_id, email)`).
- Use composite FKs `(tenant_id, x_id)` so a row can't point at another tenant's row.
- Enforce isolation with **row-level security** (PostgreSQL):

  ```sql
  ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
  ALTER TABLE projects FORCE ROW LEVEL SECURITY;  -- otherwise the table owner bypasses it
  CREATE POLICY tenant_isolation ON projects
    USING (tenant_id = current_setting('app.tenant_id')::bigint);
  -- per request / transaction:
  SET LOCAL app.tenant_id = '42';
  ```

  The app must connect as a role that is neither superuser nor `BYPASSRLS`. With connection pools, set the tenant with `SET LOCAL` inside the transaction so it can't leak to the next request. SQL Server has security policies; MySQL has no RLS, so use views or the app layer, plus tests.

## Soft delete and audit

- **Soft delete:** a `deleted_at TIMESTAMPTZ NULL` column.
  - Every read must filter it. Use the ORM's default scope or a view over the live rows.
  - Uniqueness must ignore deleted rows: `CREATE UNIQUE INDEX ... ON products (sku) WHERE deleted_at IS NULL` (PostgreSQL / SQL Server filtered index). On MySQL, use a generated column that is `NULL` for deleted rows and put it in the unique key.
  - FKs still point at soft-deleted parents. Decide whether children are hidden, soft-deleted too, or block the delete.
  - Personal data that must be erased (GDPR) needs a real delete or anonymization anyway.
- **Who changed it:** `created_by` / `updated_by` FKs to users.
- **Full history:** an append-only audit table `(table_name, row_id, action, old_data jsonb, new_data jsonb, changed_by, changed_at)` filled by triggers, or SQL Server temporal tables / MariaDB system-versioned tables. Prefer this over soft delete when the need is "what did it look like before".

## Time ranges

PostgreSQL range types make no-overlap rules declarative and race-free:

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE bookings (
  room_id BIGINT NOT NULL REFERENCES rooms(id),
  during  TSTZRANGE NOT NULL,
  EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
```

Other engines: `starts_at`, `ends_at`, `CHECK (ends_at > starts_at)`, and an overlap check under a lock (see the `db-transactions-acid` skill). Use half-open intervals `[start, end)`.

## Migrations without downtime

Schema lives in version control as ordered, reviewed migrations (Flyway, Liquibase, Alembic, Prisma, Knex, EF, Rails...). Never edit an applied migration; add a new one.

**Expand / contract** for anything the running app touches (renames, type changes, splitting columns):

1. **Expand:** add the new column or table, nullable or with a default. The old app keeps working.
2. Deploy code that writes both and reads the new one. Backfill in batches.
3. Add the constraint (`NOT NULL`, FK) once the data is clean.
4. **Contract:** drop the old column in a later release.

**Locking traps:**

- PostgreSQL:
  - Use `CREATE INDEX CONCURRENTLY` (not inside a transaction).
  - Add FKs and checks as `NOT VALID`, then `VALIDATE CONSTRAINT` separately.
  - `ADD COLUMN ... DEFAULT <constant>` is instant on 11+; a volatile default rewrites the table.
  - Set `lock_timeout` so a migration waiting on a lock doesn't stall all traffic behind it.
- MySQL: DDL commits implicitly (a failed migration can be half-applied). Check `ALGORITHM=INSTANT` / `INPLACE` support, or use gh-ost / pt-online-schema-change for big tables.
- SQL Server: use `ONLINE = ON` index operations (Enterprise / Azure).

Test migrations against a production-sized copy. A `down` migration that drops data is not a rollback plan; prefer roll-forward fixes.
