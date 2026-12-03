# MySQL Table vs MongoDB Document

> "Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident."
> — Rob Pike, *Notes on Programming in C*

Both ultimately store data as field → value pairs, so the difference isn't in that basic idea. It's in structure, schema enforcement, and how relationships are modeled.

## 1. Structure: flat vs nested

- **MySQL row**: flat in classic relational modeling. Every column holds a single scalar value (or blob) — no lists or sub-objects inside a cell. (MySQL 5.7+ does have a `JSON` column type that holds a nested value inside one cell; it's the exception you reach for deliberately, not the default shape.)
- **MongoDB document**: values can be nested objects or arrays of objects, arbitrarily deep.

MySQL example:
```
users table
| id | name  | city   |
|----|-------|--------|
| 1  | Sanjay| Mumbai |
```

MongoDB example:
```json
{
  "_id": 1,
  "name": "Sanjay",
  "address": { "city": "Mumbai", "pincode": "400001" },
  "orders": [
    { "item": "Book", "price": 300 },
    { "item": "Pen", "price": 20 }
  ]
}
```

Representing the same nested data in MySQL normally means separate `addresses` and `orders` tables joined via foreign keys, since a plain column can't hold a list or nested object.

## 2. Schema: enforced vs flexible

- MySQL: columns and types are fixed for the whole table. Every row must conform. Adding a new field means altering the table.
- MongoDB: each document in a collection can have a different set of fields. No migration needed to add a field to just one document.

"Schemaless" doesn't mean there's no schema — it moves from the database to the application code that reads the documents (schema-on-read). Code must cope with documents written before a field existed, and old shapes linger until something rewrites them. MongoDB can also enforce a schema when you want one: a collection can have a `$jsonSchema` validator that rejects documents missing required fields.

## 3. Relationships: joins vs embedding

- MySQL: related data lives in its own table linked by a foreign key (e.g., `orders.user_id`); reassembled via `JOIN` at query time.
- MongoDB: related data is typically embedded directly inside the parent document (e.g., the `orders` array above), so one read returns everything with no join. References to other collections (like a foreign key) are also possible, joined at query time with the `$lookup` aggregation stage, but embedding is the idiomatic pattern for tightly-coupled data.

Embedding duplicates data that's shared: if each embedded order copies the product's name, renaming the product means updating every order that copied it, where MySQL changes one row in `products`. (A copy is sometimes exactly right: an order should keep the price it was *sold* at, not today's price.)

## Embed or reference?

The `orders` array above is fine for a user with two orders. It's a problem for a user with fifty thousand:

- **A document is capped at 16 MB.** At roughly 200 bytes per embedded order, that's about 80,000 orders before writes start failing.
- **Every read loads the whole document.** A profile page showing the five latest orders still pulls every order the user ever placed off disk and into memory, even if a projection trims what's sent back.
- **The document keeps growing.** Every new order makes it bigger, so the cost of reading it grows with the user's history.

The usual rule: **embed what's bounded and read together with the parent; reference what grows without bound or is shared.** For orders, that means an `orders` collection with a `userId` field and an index on `{ userId: 1, createdAt: -1 }`, so "latest five orders" is an indexed read of five small documents. A common middle ground (the "subset pattern") embeds the latest few orders for the profile page and keeps the full history in its own collection.

### How to decide: embed or reference?

| Question | Lean embed | Real-life example (embed) | Lean reference | Real-life example (reference) |
|---|---|---|---|---|
| How many children can one parent have? | A few, with a known upper bound | A user's 1–3 shipping addresses | Unbounded: it grows with time or activity | A user's order history; a product's reviews |
| Are the children read together with the parent? | Almost always | A blog post's tags, shown with the post every time | Often on their own, or paged | Reviews loaded ten at a time below the product |
| Is the child shared by several parents? | No: the parent owns it | A line item inside one order | Yes: many parents point at it | A product appearing in thousands of orders, carts and wishlists |
| Does the child change independently and often? | No, or it changes with the parent | An order's delivery address, frozen once shipped | Yes, on its own schedule | A product's stock level, updated on every sale |

## 4. When to use which

- MySQL: naturally tabular/relational data, need strong consistency across related tables (e.g., financial ledgers).
- MongoDB: naturally hierarchical or variable-shaped data per record, want to fetch a whole object in one read (e.g., product catalogs with differing attributes per product).

The full decision checklist, with real-life examples for each answer, is in [choosing-sql-vs-nosql](choosing-sql-vs-nosql.md).

## Summary

The core difference isn't "field → value" (same in both) — it's whether a value can be nested/multi-valued (Mongo: yes, MySQL: no) and whether every record must share the same shape (MySQL: yes, Mongo: no). Within MongoDB, the follow-up decision is embed vs reference: embed what's bounded and owned, reference what's unbounded or shared.
