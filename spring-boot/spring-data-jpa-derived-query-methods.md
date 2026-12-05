# How Spring Data JPA Turns a Method Name Into a Query

> "Convention over configuration."
> — the Rails doctrine, and Spring Boot's too
>
> *`findByEmailAndStatusOrderByCreatedAtDesc` is that principle taken all the way into the method name.*

See [jpa-hibernate-spring-data-stack](jpa-hibernate-spring-data-stack.md) for how Spring Data JPA, JPA, Hibernate, and MySQL layer on top of each other — this file zooms into one specific mechanism inside that Spring Data JPA layer: how a bare repository method like `findByEmail(...)` becomes a real SQL query with no method body written.

## Correcting the common misconception

**It's not Hibernate that parses the method name — it's Spring Data JPA.** Hibernate never sees a method name at all. By the time Hibernate gets involved, Spring Data JPA has already turned that name into a JPA query (in the Spring Data JPA 3.x line that Spring Boot 3 uses it is built with the JPA Criteria API, and is equivalent to the JPQL shown below) and handed it over — Hibernate's job is only to compile *that* query into SQL, exactly as it would for a hand-written `@Query`. The parsing itself lives in Spring Data Commons (`PartTree`), which is why the same grammar works for MongoDB and other Spring Data modules.

## The naming grammar

```
[find|read|get|query|search|stream|count|exists|delete|remove][Subject words][Distinct][First<N>/Top<N>]By[Property][Operator][IgnoreCase][And/Or][Property][Operator]...[AllIgnoreCase][OrderBy[Property][Asc/Desc]...]
```

- **Prefix** — declares what kind of result comes back:
  - `find` / `read` / `get` / `query` / `search` / `stream` — select matching entities
  - `exists` — returns `boolean`
  - `count` — returns `long`
  - `delete` / `remove` — deletes matches, returns `void` or the deleted count
- **Subject words** — anything between the prefix and `By` that starts with a capital is ignored, so `findUserByEmail` and `findByEmail` are the same query. Only `Distinct` and `First`/`Top` in that slot mean something.
- **Modifiers** — `Distinct`, `First3` / `Top10` (limit the result set; a bare `First`/`Top` means 1)
- **Properties** — must be real field names on the entity (camelCase), chained with `And` / `Or`. `And` binds tighter than `Or`, as in SQL: `findByAAndBOrC` means `(a and b) or c`.
- **Operators** — a suffix on a property that changes the comparison: `LessThan`, `GreaterThanEqual`, `Between`, `Like`, `Containing`, `StartingWith`, `In`, `IsNull`, `True`/`False`, `Not`, etc. `IgnoreCase` after the operator makes the comparison case-insensitive; `AllIgnoreCase` after the last property applies it to every `String` property.
- **`OrderBy...Asc/Desc`** — inline sort, appended at the end. Several keys follow one another with no `And`: `OrderByStatusAscCreatedAtDesc`.

## How the parsing actually works, step by step

Example: `findByEmailAndStatusOrderByCreatedAtDesc` on a `User` entity.

1. **Strip the prefix** — `findBy` recognized (a regex over the start of the name); remainder is `EmailAndStatusOrderByCreatedAtDesc`. Subject words, `Distinct` and `First`/`Top` are read from what sat between the verb and `By`.
2. **Split off the `OrderBy...` clause** — sort spec `CreatedAt Desc` separated from the predicate.
3. **Split the predicate on `Or`, then each piece on `And`** (an `Or`/`And` only counts when followed by a capital letter, so `Order` and `Brand` survive) — yields `Email`, `Status`. For each piece the operator keyword is stripped from the end (`IgnoreCase` first, then the longest matching keyword such as `GreaterThanEqual`).
4. **Match each part against the entity's real properties.** This is an actual reflection-based lookup against `User`'s fields, not string guessing. `Email` → `User.email`. Nested paths work too: `findByAddress_City` (explicit underscore) or `findByAddressCity` (implicit — Spring Data tries progressively shorter greedy matches until one resolves) both walk `User.address.city`.
5. **Fail fast if a property doesn't exist.** If `User` had no `email` field, the application **fails to start** with a `PropertyReferenceException` ("No property 'emial' found for type 'User'", usually with a "Did you mean 'email'?" hint) wrapped in a `BeanCreationException` — this validation happens when the repository bean is created at startup, not on the first call (unless you opt into lazy repository bootstrapping). That's one of the real payoffs of the convention over a raw string query.
6. **Build the query**, equivalent to this JPQL: `select u from User u where u.email = ?1 and u.status = ?2 order by u.createdAt desc`
7. **Hand it to Hibernate**, which compiles it to SQL such as `select u1_0.id, u1_0.email, u1_0.status, u1_0.created_at from users u1_0 where u1_0.email=? and u1_0.status=? order by u1_0.created_at desc` (aliases and column order vary by Hibernate version), then executes it via JDBC.

![Derived query method parsing steps](images/spring-data-jpa-derived-query-methods-eraser.png)

## Real-life analogy: ordering at a fast-food counter with a fixed script

Picture a counter where orders must follow a fixed template: *"Large Cheeseburger, No Pickles, Extra Cheese."*

- The cashier (**Spring Data JPA's `PartTree` parser**) doesn't understand free-form English — they recognise a small, fixed vocabulary of slots (`Large`, `No <item>`, `Extra <item>`) (**the prefix, `By`, `And`/`Or` and operator keywords**) and mechanically translate the sentence into a structured kitchen ticket (**the JPA query**).
- Each item you name has to be on the menu (**each property has to exist on the entity**). If you say "No Anchovies" and anchovies aren't even on the menu, the cashier stops you right there rather than sending a broken ticket through (**the `PropertyReferenceException` at startup**).
- The kitchen (**Hibernate**) never sees your sentence at all, only the finished ticket (**the query, later SQL**).

## Common keyword reference

| Keyword | Example method | Roughly generates |
|---|---|---|
| `And` / `Or` | `findByLastnameAndFirstname` | `WHERE lastname = ?1 AND firstname = ?2` |
| (none) / `Is` / `Equals` | `findByFirstname` | `WHERE firstname = ?1` |
| `Between` | `findByCreatedAtBetween` | `WHERE createdAt BETWEEN ?1 AND ?2` |
| `LessThan(Equal)` / `GreaterThan(Equal)` | `findByAgeLessThan` | `WHERE age < ?1` |
| `After` / `Before` | `findByCreatedAtAfter` | `WHERE createdAt > ?1` (`Before` is `<`) |
| `IsNull` / `IsNotNull` | `findByDeletedAtIsNull` | `WHERE deletedAt IS NULL` |
| `Like` / `NotLike` | `findByNameLike` | `WHERE name LIKE ?1` (you supply the `%` wildcards yourself) |
| `StartingWith` / `EndingWith` / `Containing` (and `Not…`) | `findByNameContaining` | `WHERE name LIKE '%' || ?1 || '%'` (Spring adds the wildcards and escapes any in your value) |
| `In` / `NotIn` | `findByStatusIn(Collection)` | `WHERE status IN ?1` |
| `True` / `False` | `findByActiveTrue` | `WHERE active = true` |
| `IgnoreCase` | `findByEmailIgnoreCase` | `WHERE UPPER(email) = UPPER(?1)` |
| `Top<N>` / `First<N>` | `findTop3ByOrderByAgeDesc` | no `WHERE`; the limit is applied as `LIMIT 3` / `setMaxResults(3)` |
| `Distinct` | `findDistinctByStatus` | `SELECT DISTINCT ... WHERE status = ?1` |
| `OrderBy...Asc/Desc` | `findByStatusOrderByCreatedAtDesc` | adds `ORDER BY createdAt DESC` |
| `Not` | `findByStatusNot` | `WHERE status <> ?1` |

## Return type conventions

- `List<T>`, `T` (single result — returns `null` if none, throws `IncorrectResultSizeDataAccessException` if more than one match), `Optional<T>`, `Streamable<T>`. The name does not decide this: you declare the return type, and Spring Data adapts the same query to it.
- `Page<T>` / `Slice<T>` when the method takes a `Pageable` parameter
- `existsBy...` → `boolean`; `countBy...` → `long`; `deleteBy...`/`removeBy...` → `void` or the deleted row count
- **A derived `deleteBy` is not a single `DELETE ... WHERE`.** It first `SELECT`s the matching entities, then removes them one by one (`em.remove`, so lifecycle callbacks and cascades run), issuing one `DELETE ... WHERE id = ?` per row, and it needs a transaction (`TransactionRequiredException` otherwise). For a bulk delete use `@Modifying @Query("delete from User u where ...")`, which is one statement but bypasses the persistence context.

## When to stop using the naming convention

Once a predicate needs 3+ chained conditions, a join across unrelated entities, or an aggregation, the method name becomes unreadable — e.g. `findByStatusAndCreatedAtBetweenAndUser_DepartmentNameIgnoreCaseOrderByCreatedAtDesc`. At that point, switch to `@Query` with JPQL or native SQL, or the Criteria API. The naming convention is a shorthand for simple predicates, not a full query language.

### How to decide: derived method, `@Query`, `Specification`, or native SQL?

| Question to ask | Derived method name | `@Query` (JPQL) | `Specification` / Criteria | Native SQL (`nativeQuery = true`) |
|---|---|---|---|---|
| How many conditions, and is the filter fixed at compile time? | One to three fixed conditions. Real-life example: "all active users in a city" on an admin list. | Any fixed query, however many joins. Real-life example: a monthly invoices report with a fixed shape. | The set of filters changes per request. Real-life example: a search page where the user ticks any combination of filters. | Fixed, but needs vendor features. Real-life example: a full-text search query using MySQL's `MATCH ... AGAINST`. |
| Does it need a join to an unrelated entity, a `GROUP BY`, or a subquery? | No: only the entity's own fields and embedded paths. Real-life example: look up a user by email. | Yes: JPQL joins, aggregates and constructor expressions. Real-life example: total order value per customer. | Yes, but built in code. Real-life example: optional join added only when a "has orders" filter is set. | Yes, plus window functions and hints. Real-life example: ranking customers with `ROW_NUMBER()`. |
| Do you want a startup check that the query is valid? | Yes, the name is parsed at startup. Real-life example: a typo like `findByEmial` fails the boot, not a customer. | Yes, JPQL is validated at startup. Real-life example: a mistyped entity name fails the boot. | No: errors surface when the code runs. Real-life example: a wrong attribute name found only when that filter is used. | No: the SQL goes to the database as written. Real-life example: a misspelt column found on the first call. |
| Will a teammate read the method name and understand it at a glance? | Yes while short. Real-life example: `findByEmail`, `existsByNameIgnoreCase`. | Yes: the query reads like the SQL, the method name stays short. Real-life example: `findOverdueInvoices`. | Moderate: logic lives in builder code. Real-life example: a `UserSpecs.hasStatus(...)` helper. | Moderate: SQL is readable but ties you to one database. Real-life example: a reporting view of a specific MySQL schema. | 

