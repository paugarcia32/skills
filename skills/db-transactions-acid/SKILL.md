---
name: db-transactions-acid
description: Write correct database transactions. Use when code changes several rows or tables that must succeed or fail together (transfers, orders, inventory, balances), when handling concurrent updates or race conditions (overselling, lost updates, double spending), choosing an isolation level, using SELECT ... FOR UPDATE or optimistic locking, retrying deadlocks or serialization failures, or reviewing transaction boundaries in service / ORM code. Covers PostgreSQL, MySQL and SQL Server.
---

# Database transactions (ACID)

ACID is what the database guarantees **inside one transaction**. Most bugs come from code that sits outside that boundary, or from assuming isolation gives more protection than it does.

- **Atomicity**: all statements commit or none do.
- **Consistency**: constraints hold after every commit. Only the rules declared in the schema are enforced.
- **Isolation**: how much concurrent transactions see each other. It is configurable, and the defaults allow anomalies.
- **Durability**: once committed, the change survives a crash (write-ahead log + fsync).

## Boundaries

- Wrap every multi-statement change that must be all-or-nothing in one transaction, on **one connection**. Separate `db.query()` calls on a pool may run on different connections and are not atomic.
- Always end the transaction: commit on success, roll back on **any** error, and release the connection in `finally`. Prefer the driver/ORM helper that does this (`db.transaction(async tx => ...)`, `with conn.begin():`, `@Transactional`) over manual `BEGIN`/`COMMIT`.
- Keep transactions short. No user input, sleeps, network calls or heavy computation while a transaction is open: it holds locks and connections. Prepare data before `BEGIN`.
- **No external side effects inside the transaction** (charging a card, sending email, publishing a message, calling an API). A rollback can't undo them, and a commit can still fail after they happened. Do them after commit, or record the intent in the same transaction (outbox table) and process it afterwards. Make them idempotent.
- No nested `BEGIN`. For partial rollback, use `SAVEPOINT name` / `ROLLBACK TO SAVEPOINT name`. Check how your ORM handles a "nested" transaction call (savepoint, join the outer, or error).

## Consistency: put rules in the schema

Enforce invariants with `NOT NULL`, `CHECK`, `UNIQUE`, foreign keys and exclusion constraints, not only with application checks. A constraint holds under any concurrency. A check like `if (count < 5) insert()` is a race unless it is protected (see below). Let the constraint violation be the error you handle (for example, catch the unique violation instead of checking first).

## Concurrency: the anomalies that actually bite

| Anomaly | Example | Default isolation prevents it? |
|---------|---------|--------------------------------|
| Dirty read | Read another transaction's uncommitted write | Yes, everywhere |
| Non-repeatable read | Same row read twice, different value | No under Read Committed |
| Phantom | Same query twice, different set of rows | No under Read Committed |
| **Lost update** | Two transactions read `stock = 1`, both write `stock = 0` | **No.** Needs an atomic update or a lock |
| **Write skew** | Two transactions check "at least one doctor on call", each removes a different one | **No, short of Serializable** |

**Check-then-act (read a value, decide in code, write) is a race at Read Committed and Repeatable Read.** Raising the isolation level alone doesn't fix it reliably. Use one of these, in order of preference:

1. **Atomic conditional statement.** The check and the write happen in one statement:
   ```sql
   UPDATE inventory SET qty = qty - :n WHERE item_id = :id AND qty >= :n;
   -- affected rows = 0 → insufficient stock; abort
   ```
   Also `INSERT ... ON CONFLICT` / `ON DUPLICATE KEY UPDATE`, `UPDATE ... SET balance = balance - x`, plus a `CHECK (qty >= 0)` as a backstop.
2. **Pessimistic lock.** `SELECT ... FOR UPDATE` (SQL Server: `WITH (UPDLOCK, ROWLOCK)`) on the rows you will change, then decide and write. Lock rows in a consistent order (for example by id) to avoid deadlocks. `NOWAIT` / `SKIP LOCKED` suit job queues.
3. **Optimistic lock.** A `version` column: `UPDATE ... SET ..., version = version + 1 WHERE id = :id AND version = :read_version`. 0 rows → someone else won; reload and retry or report a conflict. Good for low contention and for edits that span a user "think time".
4. **Serializable isolation** for invariants spanning many rows (write skew), with a retry loop.

## Isolation levels

Use the engine's default (Read Committed, or Repeatable Read on MySQL) plus the techniques above. Raise the level only for a specific reason:

- **Repeatable Read / snapshot**: a consistent view for multi-query reads (reports, totals across tables).
- **Serializable**: complex invariants. Expect serialization failures under contention and always retry.
- **Read Uncommitted**: practically never. PostgreSQL treats it as Read Committed.

The same level name behaves differently per engine. See [references/engines.md](references/engines.md).

## Retries

Deadlocks and serialization failures are normal under concurrency. The database rolled the transaction back; **re-run the whole transaction** (not only the failed statement):

- Retry only these errors, identified by code, not by message text:
  - PostgreSQL: SQLSTATE `40001` (serialization failure), `40P01` (deadlock).
  - MySQL: errors 1213 (deadlock) and 1205 (lock wait timeout; by default only the statement is rolled back, so roll back the whole transaction yourself).
  - SQL Server: error 1205 (deadlock victim).
- Use a few attempts (3–5) with exponential backoff and jitter.
- The transaction body must be safe to re-run: no side effects already done, values re-read inside the retry.
- A connection error **during COMMIT** is ambiguous: it may have committed. Use idempotency keys or check state before retrying.

## Durability

The defaults are durable. Don't turn them off without an explicit decision about the data loss you accept: PostgreSQL `fsync`, `synchronous_commit`; MySQL `innodb_flush_log_at_trx_commit=1`, `sync_binlog=1`. Durability on one node doesn't replace backups, point-in-time recovery or replication.

## Review checklist

- [ ] Every related write happens in one transaction on one connection.
- [ ] Rollback on every error path; connection released in `finally`.
- [ ] No external calls or user waits inside the transaction.
- [ ] No check-then-act without an atomic statement, a lock, a version check or Serializable.
- [ ] Invariants are backed by constraints.
- [ ] Deadlock / serialization errors are retried by error code, and the body is idempotent.
- [ ] Rows are locked in a consistent order.
