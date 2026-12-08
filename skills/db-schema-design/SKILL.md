---
name: db-schema-design
description: Design and review relational database schemas. Use when creating or changing tables, columns, keys, constraints or migrations; modeling entities and relationships (one-to-many, many-to-many, hierarchies, polymorphic associations, multi-tenancy); choosing primary key types (serial, UUID v4/v7, ULID) and column types (money, timestamps, JSON); normalizing (1NF to BCNF) or deciding to denormalize; soft deletes and audit trails; or reviewing an ORM model or migration file. Covers PostgreSQL, MySQL and SQL Server.
---

# Relational schema design

The schema is the one place where rules hold for every writer: every app, script, migration and console session. Model the domain faithfully, normalize by default, push invariants into constraints, and denormalize only against a measured problem.

## Workflow

1. **Model the domain first.** List the entities and their relationships with cardinality ("can a student take the same course twice?"). The answer should be readable from the schema.
2. **Normalize to 3NF** (see [references/normalization.md](references/normalization.md)): every non-key column depends on the key, the whole key, and nothing but the key.
3. **Encode the rules** as types and constraints.
4. **Add the indexes** the known access paths need.
5. **Check against real queries and realistic volumes.** Then, and only then, denormalize what is measurably slow.
6. **Ship it as a reviewed migration.**

## Keys

- **Surrogate primary key by default** (`BIGINT` identity, or UUID). Natural candidates (email, SKU, tax ID) change or collide. Keep them as `UNIQUE` columns, not as the PK.
- **ID type:**
  - `BIGINT GENERATED ALWAYS AS IDENTITY` (MySQL `BIGINT AUTO_INCREMENT`): compact and fast. IDs are guessable, so never rely on that for authorization.
  - UUID when IDs are created outside the DB, merged across systems, or exposed publicly. Use a **time-ordered** variant: **UUID v7** or ULID. Random v4 keys scatter inserts across the B-tree, which hurts write-heavy tables with millions of rows. Store them as a native `uuid` type / `BINARY(16)`, not as a 36-char string.
  - Don't use plain `INT` for IDs that can grow.
- **Junction tables** for many-to-many: `(a_id, b_id)` as a composite PK or `UNIQUE`, plus an index on `(b_id)` for the reverse direction.

## Foreign keys

- **Declare them.** Application-level integrity breaks at the first bulk import, manual fix or second service.
- **Index every FK column.** PostgreSQL and SQL Server don't do it for you, and joins and `ON DELETE` checks on unindexed FKs scan the child table.
- **Choose `ON DELETE` per relationship:**
  - `RESTRICT` / `NO ACTION` (default) for business records (orders → customers, order_items → products).
  - `CASCADE` only for true composition: the child has no meaning without the parent (order_items → orders).
  - `SET NULL` for optional links.
  - Avoid `ON UPDATE CASCADE`: surrogate keys don't change.

## Constraints are the business rules

- **`NOT NULL` by default.** Allow NULL only when "unknown/absent" is a real state.
- **`CHECK` constraints:** ranges (`price >= 0`), allowed values, cross-column rules (`ends_at > starts_at`), "exactly one of these is set" (PostgreSQL `num_nonnulls(a, b) = 1`).
- **`UNIQUE`,** including multi-column (`UNIQUE (course_id, student_id)`).
- **Partial unique index** for conditional rules: one primary address per user, uniqueness among non-deleted rows.
- **Exclusion constraint** (PostgreSQL, range types + GiST) for no-overlap rules such as bookings. It is race-free, unlike an application check.
- **Closed sets of values:**
  - Lookup table + FK when values carry data or change often.
  - `CHECK (status IN (...))` for small, stable sets.
  - Native `ENUM` is the hardest to evolve.
- **Triggers sparingly.** They hide logic. Acceptable for audit logging and `updated_at` maintenance.

## Types

- **Money:** `NUMERIC(p, s)` / `DECIMAL`, or an integer amount of minor units, plus a currency column when multi-currency. Never `FLOAT` / `REAL`.
- **Timestamps:**
  - **Past instants** (events, audit): store in UTC. PostgreSQL `timestamptz`; MySQL `DATETIME` written in UTC (`TIMESTAMP` overflows in 2038); SQL Server `datetimeoffset` or `datetime2` in UTC.
  - **Future local events** (appointments, opening hours): store the local date-time **plus the IANA zone name**. Offsets change with DST and law.
  - Use `DATE` for calendar dates (birth dates).
- **Every table** gets `created_at` / `updated_at`, `NOT NULL DEFAULT now()`. Keep `updated_at` current from the ORM or a trigger.
- **Text:** a length limit is a business rule. Use `VARCHAR(n)` when the domain has one; PostgreSQL `text` is otherwise fine. MySQL: `utf8mb4`, never `utf8` (3-byte).
- **JSON (`jsonb` in PostgreSQL):** only for truly variable attributes that you don't filter, join or validate on. A key you query or validate belongs in a column. Never put foreign keys inside JSON.
- **Arrays / comma-separated values:** violate 1NF. If you search by an element or it references another row, use a child table.

## Normalize, then denormalize deliberately

Default to 3NF. Each fact is stored once, so updates can't leave copies disagreeing. Denormalize only for a measured hot read path. Pick the variant whose staleness and upkeep you accept:

- **Derived value kept in the DB:** generated column, trigger-maintained counter, or materialized view / summary table.
- **Copied attribute** to skip a join: you now own its synchronization. Write down who updates it.

**Snapshotting is not denormalization.** Copy values that must be frozen at the time of the event: `order_items.unit_price`, the shipping address on an order, the tax rate applied. Referencing the live `products.price` would rewrite history.

## Naming

Pick one convention and apply it everywhere. Default:

- `snake_case`, unquoted.
- Plural table names (`users`). Singular is fine if the codebase already uses it; consistency wins.
- FK columns named `<referenced_singular>_id` (`user_id`).
- Booleans `is_*` / `has_*`; instants `*_at`; dates `*_on` / `*_date`.
- Explicit constraint names (`pk_`, `fk_`, `uk_`, `chk_`, `idx_`) so error messages are readable.
- No reserved words (`user`, `order`, `group`) as identifiers.

## More patterns

Read [references/patterns.md](references/patterns.md) when the design involves any of these:

- Hierarchies (adjacency list, materialized path, closure table)
- Polymorphic associations
- Multi-tenancy and row-level security
- Soft delete and audit history
- Zero-downtime migrations

## Review checklist

- [ ] Every table has a stable surrogate PK; natural keys are `UNIQUE`.
- [ ] Every relationship has a declared FK, an index on the FK column and a deliberate `ON DELETE`.
- [ ] Columns are `NOT NULL` unless absence is meaningful.
- [ ] Business rules are `CHECK` / `UNIQUE` / partial-unique / exclusion constraints, not only app code.
- [ ] Money is exact decimal; instants are UTC / `timestamptz`; future local times keep their zone.
- [ ] No lists in a column, no repeated column groups (`phone1`, `phone2`), no FKs in JSON.
- [ ] Facts stored once (3NF); every denormalized copy has an owner and a sync mechanism.
- [ ] Historical values are snapshotted.
- [ ] The migration is backward-compatible with the running app version.
