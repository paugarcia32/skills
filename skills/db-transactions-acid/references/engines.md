# Engine differences

## Isolation per engine

| | PostgreSQL | MySQL (InnoDB) | SQL Server |
|---|---|---|---|
| Default | Read Committed | **Repeatable Read** | Read Committed (locking; Azure SQL uses snapshot via RCSI) |
| Read Uncommitted | Behaves as Read Committed | Real dirty reads | Real dirty reads (`NOLOCK`) |
| Repeatable Read | Snapshot: no phantoms. A concurrent write to a row you update → error `40001` | Plain `SELECT` reads a snapshot, but `UPDATE` / `SELECT ... FOR UPDATE` read the **latest committed** row and use gap locks | Locks the rows read until commit; phantoms possible |
| Serializable | SSI: no blocking, conflicts abort with `40001` | Turns plain `SELECT` into locking reads | Range locks: more blocking and deadlocks |
| Snapshot | = Repeatable Read | — | `SNAPSHOT` level (needs `ALLOW_SNAPSHOT_ISOLATION ON`) |

Consequences:

- **MySQL Repeatable Read does not stop lost updates in check-then-act code.** Two transactions read `qty = 1` from the snapshot, then both `UPDATE ... SET qty = qty - 1` succeed on the latest value → `qty = -1`. Use the conditional `UPDATE`, or `FOR UPDATE` on the read.
- **PostgreSQL Repeatable Read / Serializable** raise errors where other engines would block. Code that uses them needs a retry loop.
- **SQL Server Read Committed** blocks readers on writers by default. `READ_COMMITTED_SNAPSHOT ON` makes it versioned like PostgreSQL.

Set the level per transaction:

```sql
-- PostgreSQL
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- MySQL / SQL Server (before the transaction starts)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;   -- SQL Server: BEGIN TRANSACTION;
```

## Row locks

| | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Lock rows for update | `SELECT ... FOR UPDATE` | `SELECT ... FOR UPDATE` | `SELECT ... WITH (UPDLOCK, ROWLOCK)` |
| Shared lock | `FOR SHARE` | `FOR SHARE` (8.0) | `WITH (HOLDLOCK)` |
| Fail if locked | `NOWAIT` | `NOWAIT` (8.0) | `SET LOCK_TIMEOUT 0` |
| Skip locked rows (queues) | `SKIP LOCKED` | `SKIP LOCKED` (8.0) | `WITH (READPAST)` |
| Lock timeout | `SET lock_timeout = '5s'` | `innodb_lock_wait_timeout` | `SET LOCK_TIMEOUT 5000` |

MySQL `FOR UPDATE` on a range of a non-unique index also takes **gap locks**, which block inserts into that range. This is a common deadlock source.

Advisory locks (application-defined mutex): PostgreSQL `pg_advisory_xact_lock(key)`, MySQL `GET_LOCK('name', timeout)`, SQL Server `sp_getapplock`.

## Retryable errors

| | Serialization | Deadlock | Lock timeout |
|---|---|---|---|
| PostgreSQL | SQLSTATE `40001` | `40P01` | `55P03` |
| MySQL | — | 1213 (`40001`) | 1205 (rolls back the statement only, unless `innodb_rollback_on_timeout`) |
| SQL Server | 3960 (snapshot update conflict) | 1205 | 1222 |

## Savepoints

```sql
SAVEPOINT sp1;          -- SQL Server: SAVE TRANSACTION sp1;
ROLLBACK TO SAVEPOINT sp1;   -- SQL Server: ROLLBACK TRANSACTION sp1;
RELEASE SAVEPOINT sp1;  -- not in SQL Server
```

PostgreSQL aborts the whole transaction on any error. To continue after an expected error (for example a unique violation), wrap that statement in a savepoint and roll back to it.

## DDL in transactions

PostgreSQL and SQL Server run most DDL transactionally (migrations roll back cleanly). MySQL commits implicitly on DDL: a failed migration can leave half the changes applied.

## Durability settings

- PostgreSQL: `fsync = on`, `synchronous_commit = on` (setting `off` per transaction is a valid trade for non-critical writes: a crash can lose the last few commits, but the data never ends up corrupted). Use `full_page_writes = on`.
- MySQL: `innodb_flush_log_at_trx_commit = 1`, `sync_binlog = 1`.
- SQL Server: durable by default. `DELAYED_DURABILITY` trades the same way as PostgreSQL `synchronous_commit = off`.
