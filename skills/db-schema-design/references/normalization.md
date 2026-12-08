# Normalization, 1NF to BCNF

Goal: store each fact once, so an update can't leave copies disagreeing. Unnormalized tables produce three anomalies:

- **Update:** one fact lives in many rows; changing it in some rows leaves the others stale.
- **Insert:** you can't record a fact without an unrelated one (a book with no order yet).
- **Delete:** removing a row erases an unrelated fact (deleting the last order erases the book).

Working vocabulary:

- **Functional dependency** `A → B`: knowing A fixes B.
- **Candidate key:** a minimal set of columns that identifies a row.
- **Superkey:** any set of columns that contains a candidate key.

Each form includes the previous ones.

## 1NF: atomic values, no repeating groups

One value per cell, no column groups like `phone1`, `phone2`, `phone3`, and a key that identifies each row.

- Smell: `tags = 'sql,postgres'`, `items = 'Book A x2; Book B x1'`.
- Fix: one row per value in a child table (`order_items(order_id, book_id, quantity)`).
- Test: "find all orders containing X" needs `LIKE` or string splitting → not 1NF.

## 2NF: no partial dependency on a composite key

Only applies when the key has more than one column. Every non-key column must depend on the **whole** key.

- Smell: in `order_items(order_id, book_id, quantity, customer_name, book_author)`, `customer_name` depends only on `order_id`, and `book_author` only on `book_id`.
- Fix: move each column to the table keyed by what it depends on: `orders(order_id, customer_id, ...)`, `books(book_id, author, ...)`, and keep `order_items(order_id, book_id, quantity, unit_price)`.

## 3NF: no transitive dependency

A non-key column must not depend on another non-key column.

- Smell: `orders(order_id, customer_id, customer_email, customer_city)`. The chain is `order_id → customer_id → customer_email`.
- Fix: `customers(customer_id, email, city)`; `orders` keeps only `customer_id`.
- Exception: a value deliberately **snapshotted** at event time (the shipping address on the order) is a different fact from the customer's current address. It is not a 3NF violation.

## BCNF: every determinant is a superkey

Stricter than 3NF. It only differs when a table has overlapping candidate keys.

- Smell: `editions(book_title, edition_year, isbn, publisher)` with key `(book_title, edition_year)`, but `isbn → publisher` and `isbn` is not a key of this table. You can't record an ISBN's publisher without inventing a title.
- Fix: `isbns(isbn PK, publisher, format)` and `editions(book_title, edition_year, isbn FK)`.
- Most 3NF schemas are already BCNF. Check this only when a non-key column determines part of the key or another column.

## Quick test per column

1. Is it a single value? (1NF)
2. Does it depend on the whole key? (2NF)
3. Does it depend on the key directly, not through another column? (3NF)
4. Is everything that determines it a key? (BCNF)

## Over-normalization

Splitting does not help when there is no independent fact or cardinality behind it: a 1:1 table per attribute, or `customer_emails` when a customer has exactly one email. Split only when the attribute can repeat, is shared, has its own lifecycle, or is optional for most rows and large.
