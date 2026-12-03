# Choosing SQL (MySQL) vs NoSQL (MongoDB) for a Problem

> "Show me your flowcharts and conceal your tables, and I shall be continually mystified. Show me your tables, and I won't usually need your flowcharts; they'll be obvious."
> — Fred Brooks, *The Mythical Man-Month*
>
> *Which is why this decision starts from the data's shape and access patterns, not from the framework.*

See also: [mysql-table-vs-mongo-document.md](mysql-table-vs-mongo-document.md) for the structural differences, and [cap-theorem.md](cap-theorem.md) for the theoretical tradeoff behind why distributed NoSQL stores favor availability over strict consistency.

This isn't a single rule — it's a checklist you weigh together against your actual access pattern.

## Analogy

A relational database is an office of ledgers (**tables**), each with fixed printed columns (**an enforced schema**). Each fact is written once, in one ledger (**normalization**), and ledgers point to each other by number — "customer #42" (**foreign keys**). Telling one customer's whole story means pulling several ledgers and matching the numbers (**a JOIN**); but because each fact lives in one place, changing it is one edit, and a clerk can update three ledgers as a single all-or-nothing entry (**a multi-table ACID transaction**). A document database is a filing cabinet with one folder per customer (**a document**), holding everything about them, each folder free to contain different forms (**a flexible schema**). Grabbing one folder gives you the whole story at once (**one read, no join**). The costs: a fact copied into many folders must be corrected in each (**duplication**), a report across every customer means opening every folder (**a scan or aggregation pipeline**), and a folder that keeps growing eventually won't close (**the 16 MB document limit**).

## Decision checklist

| Question | Lean MySQL | Real-life example (MySQL) | Lean MongoDB | Real-life example (MongoDB) |
|---|---|---|---|---|
| Does every record have basically the same fields? | Yes | Every order has `order_id`, `user_id`, `amount`, `status`, `created_at`. | No — fields vary a lot per record | A laptop has `ram`, `cpu`, `screenSize`; a T-shirt has `size`, `colour`, `fabric`. |
| Do you need all-or-nothing changes across several entities? | Yes, routinely | A bank transfer: debit one account, credit another, write a ledger row — all or none. | Rarely: most changes touch one entity | Updating one user's profile and preferences, which live in one document, so a single-document write is already atomic. |
| Will you frequently query across entities (joins, aggregates, ad-hoc reports)? | Yes | "Revenue per city per month" for the finance team, plus whatever they ask next quarter. | No — mostly fetch one entity at a time by its key | A product page loads one product by its ID; nobody runs reports across the catalogue's specs. |
| Is the data many-to-many, with entities shared between records? | Yes | Students and courses; a product referenced by thousands of orders, carts and wishlists. | No — mostly parent→children, owned by the parent | A blog post with its own tags and a handful of edit-history entries. |
| Do you expect the schema to change often as the product evolves? | No — stable, and worth enforcing | Payment records whose shape is fixed by regulation and accounting. | Yes — new attributes appear per record | A catalogue that adds a new category with new attributes every month. |
| Do you need to scale writes horizontally across many servers? | Harder: sharding is bolted on (Vitess, application-level sharding, or a distributed SQL database) | A ledger that fits on one large primary with read replicas. | Easier: sharding is built in | An IoT platform writing millions of sensor readings a minute, sharded by device ID. |

Two nuances that keep this from being a caricature:

- **MongoDB does have transactions.** Multi-document ACID transactions exist since MongoDB 4.0 (2018), across shards since 4.2. They cost more (more coordination, a time limit, more contention), and MongoDB's idiom is to model data so one document holds what changes together — a single-document write is always atomic. So the real question isn't "does it support transactions" but "will my core operations constantly need them". If yes, a relational database fits more naturally.
- **MySQL can hold flexible data too.** A `JSON` column (MySQL 5.7+, PostgreSQL `JSONB`) stores a nested, variable-shaped value inside a row, and can be indexed through generated columns. A mostly-relational system with one variable-shaped corner (product attributes) can often stay on one database.

## Worked example: e-commerce app

**Orders & Payments → MySQL**
- Every order has the same shape: `order_id`, `user_id`, `amount`, `status`.
- Needs an all-or-nothing transaction: reduce inventory, create the order, charge payment — together or not at all. ACID transactions across tables handle this.
- Reports like "total revenue per user per month" need `JOIN` + `GROUP BY` across `orders`, `users`, `payments` — SQL's strength.

**Product Catalog → MongoDB**
- A "Laptop" product has `ram`, `cpu`, `screenSize`. A "T-Shirt" product has `size`, `color`, `fabric`. Forcing this into one MySQL table means many nullable columns or extra join tables per category.
- Product pages fetch one product at a time as a whole (specs, images, a few top reviews) — a single document read instead of reassembling from several joined tables. The full review list, which grows without bound, lives in its own collection referencing the product (see "Embed or reference?" in [mysql-table-vs-mongo-document](mysql-table-vs-mongo-document.md)).
- New product categories can be added over time with new attribute sets, without a schema migration.

## The core question

"When I read this data, do I read it as one self-contained blob, or do I need to slice/join across many related records?"

- Self-contained, variable-shaped → document (MongoDB).
- Needs strict cross-record consistency and relational querying → table (MySQL).

Many real systems use both — e.g., MySQL for orders/payments/users, MongoDB for product catalog/content — rather than forcing one database to handle everything. That's two databases to run, back up and keep consistent, so it pays off only when the second shape is a big part of the system; for a small variable-shaped corner, a `JSON` column is the cheaper answer.

## See also

- [database-sharding-partitioning-replication](database-sharding-partitioning-replication.md) — much of what reads as "NoSQL scales better" is really built-in sharding and leaderless replication, which is worth separating from the data-model question above.
