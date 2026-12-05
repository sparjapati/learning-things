# Does Spring Boot Protect Against SQL Injection?

> "Did you really name your son Robert'); DROP TABLE Students;-- ?"
> — xkcd #327, "Exploits of a Mom"
>
> *Still the most-cited bug report in the history of input validation.*

## The short answer

Not directly — there's no Spring Boot filter, annotation, or "SQL sanitizer" scanning your queries for attacks. What actually protects you is **parameterized queries** (prepared statements), and Spring Data JPA/`JdbcTemplate` generate those automatically *when used as intended*. The protection comes from how the query-building abstractions work, not from a bolted-on security feature — and it's entirely possible to write SQL-injection-vulnerable code inside a Spring Boot app if you bypass those abstractions with string concatenation.

See [jpa-hibernate-spring-data-stack](jpa-hibernate-spring-data-stack.md) for how Spring Data JPA, JPA, Hibernate, and JDBC layer on top of each other — that layering is *why* Spring Data JPA queries end up parameterized by default.

Spring Security (authentication/authorization) is a separate concern entirely — it has nothing to do with SQL injection, which is purely about how a query string and its data get sent to the database.

## Real-life analogy: the pre-printed withdrawal slip

A bank pre-prints a withdrawal slip once (**the prepared statement: SQL text with placeholders**) with a box for "account number" and a box for "amount" (**the `?` / `:name` placeholders**), then reuses that same printed form for every customer all day instead of drafting a new form from scratch for each person (**parse once, execute many: the performance benefit**).

- No matter what a customer writes inside the "amount" box — even the words "and also transfer $10,000 to account X" (**a malicious input value**) — the teller reads it only as the *value* for that one box (**a bound parameter: always data, never syntax**). It can never become a new instruction on the form (**the security benefit**).
- Building a query by string concatenation is like a teller who takes the customer's free-form sentence and **retypes it into the bank's own official instruction sheet** (**the concatenated SQL string**) before it is stamped. If the sentence happens to contain something shaped like an instruction, the back office can no longer tell the form's own text from what the customer tacked on (**the database's parser sees one undifferentiated string, so data has become code**).
- The slip has boxes for *values* only; there is no box for "which ledger to read" or "sort by which column" (**identifiers such as column and table names can't be placeholders**) — if the form lets customers choose the ledger, the bank must check the choice against a short list it wrote itself (**an allow-list**).

## What a prepared statement actually is

A prepared statement is a SQL statement with placeholders (`?` or named parameters) instead of literal values, sent to the database and parsed/compiled *once* — the database returns a handle to that compiled statement rather than executing it immediately. You then **execute** that same handle one or more times, supplying different parameter values (bound separately, in their own message) each time, without the SQL text itself being re-sent or re-parsed.

```kotlin
// Plain JDBC — the raw API everything else (JdbcTemplate, Hibernate) sits on top of
dataSource.connection.use { conn ->
    conn.prepareStatement("SELECT * FROM users WHERE username = ? AND status = ?").use { stmt -> // 1. prepare: SQL text with placeholders
        stmt.setString(1, username) // 2. bind values separately — never concatenated into the SQL string
        stmt.setString(2, "ACTIVE")

        stmt.executeQuery().use { rs -> // 3. execute — the driver sends the bound values, not new SQL text
            while (rs.next()) println(rs.getString("email"))
        }
    }
}
```

### What actually crosses the wire

`stmt.setString(1, username)` doesn't talk to the database at all — it's purely local bookkeeping, storing the value inside the `PreparedStatement` object until you call `execute`. With a driver that uses **server-side prepared statements** (PostgreSQL's extended query protocol, for example) the database sees two distinct messages at two different times. The sketch below is conceptual pseudo-protocol, not the literal bytes:

```
-- 1. At prepare time (conn.prepareStatement(...)) — sent once
Client → DB:  PARSE "SELECT * FROM users WHERE username = ? AND status = ?"
DB → Client:  OK, statement handle #42, expects 2 parameters (VARCHAR, VARCHAR)

-- 2. At execute time (stmt.executeQuery()) — sent on every call, can repeat with different values
Client → DB:  EXECUTE handle #42 WITH ["alice", "ACTIVE"]
DB → Client:  <result rows>

-- a second execute, different values, reusing the same handle — no SQL text sent again at all
Client → DB:  EXECUTE handle #42 WITH ["bob", "ACTIVE"]
DB → Client:  <result rows>
```

The `EXECUTE` message contains **no SQL syntax whatsoever** — no `SELECT`, no `WHERE`, no quotes — just a statement handle and two raw values in a parameter slot the driver's wire protocol tags as data, not text-to-be-parsed. There is nothing for a malicious value to "escape into" at that point, because the database's SQL parser already finished its one and only pass — back at `PARSE` time, against the placeholder template, before any user input existed anywhere in the exchange.

**A caveat on drivers:** not every driver works this way by default. MySQL Connector/J, for instance, defaults to `useServerPrepStmts=false`: it **emulates** prepared statements on the client, escaping each value and splicing it into the SQL text before sending a single text query. That is still safe in practice (the escaping is done by the driver, not by you), but the clean "parser never sees the value" picture only holds for server-side preparation. Whichever driver you use, the rule for your code is identical: pass values as parameters and never build the SQL text from input.

Compare that to a plain `Statement`, where the value has to be baked into the SQL string by hand before it's sent:

```kotlin
// Plain Statement — no placeholders exist; the value is part of the SQL text itself
val rs = conn.createStatement().executeQuery("SELECT * FROM users WHERE username = '$username'") // vulnerable
```

On the wire, that's a *single* message, with no separate parse step at all:

```
Client → DB:  QUERY "SELECT * FROM users WHERE username = 'bob' OR '1'='1'"
DB → Client:  <result rows — including every user, not just bob>
```

The *entire* thing sent to the database is raw SQL text that its parser reads character by character — and by the time it's parsing, `'bob' OR '1'='1'` and the query's own `WHERE` clause are indistinguishable from each other; both are just SQL syntax in the same string. That's the concrete meaning of "data and code get merged": with a prepared statement, user input travels in a channel the parser never looks at as syntax; with concatenation, it travels in the *same* channel as the SQL keywords themselves.

### Worked example: the classic `' AND 0=0 --` login bypass

A concrete walkthrough of a real payload against a typical login query, `WHERE name = '<name>' AND password = '<password>'`, with `name` set to `John' AND 0=0 --`:

**Concatenated (vulnerable)** — the actual text sent to the database becomes:
```sql
SELECT * FROM users WHERE name = 'John' AND 0=0 --' AND password = 'whatever'
```
The parser reads this structurally: `'John'` closes the string literal, `AND 0=0` is genuine SQL (always true), and `--` starts a SQL line comment — **everything after it is discarded**, including `' AND password = 'whatever'`. What actually runs is just:
```sql
SELECT * FROM users WHERE name = 'John' AND 0=0   -- equivalent to: WHERE name = 'John'
```
The password check is gone entirely — if a user named John exists, the attacker is now logged in as John with no password at all. The `0=0` isn't doing the real work here (the name match alone would have found John anyway); the `--` is what matters, since it erases whatever check was meant to come after the injection point.

Two details that decide whether a payload works:

- **Operator precedence.** The simpler `x' OR '1'='1` does *not* bypass this login: `AND` binds tighter than `OR`, so the query becomes `name = 'x' OR ('1'='1' AND password = 'whatever')` and the password is still required. Attackers add a comment (or a closing quote) to remove the rest of the query, as above.
- **Comment syntax is dialect-specific.** MySQL requires whitespace after `--` (so `--'` is *not* a comment there; the attacker uses `-- ` or `#`), while PostgreSQL, SQL Server and Oracle accept `--` directly. Likewise, "stacked" payloads such as `'; DROP TABLE students; --` fail on most drivers because they reject multiple statements per call by default (MySQL needs `allowMultiQueries=true`). Do not treat that as protection: `UNION SELECT` data theft and boolean-based extraction need only a single statement.

**Prepared statement (safe)** — `WHERE name = ? AND password = ?` was already parsed and locked in at prepare time, as exactly two value-blanks. At execute time the database is only ever asked: *does any row's `name` column equal the exact string `John' AND 0=0 --`?* Since no real user has that literal 16-character string as their name, it matches zero rows. The quote, `AND`, and `--` inside it are just characters in one value — never re-read as syntax — so there's nothing to comment out and no bypass.

**Two separate benefits fall out of this, and it's worth keeping them distinct:**

1. **Security**: because parameter values are bound directly into the placeholder rather than parsed, a malicious value like `' OR '1'='1` can never "break out" into being interpreted as SQL — no matter what it contains, the database only ever treats it as one literal value for that one placeholder. String concatenation (the plain-`Statement` example above) skips this separation entirely: "data" and "code" are merged into a single string before the database ever sees it, so anything shaped like SQL syntax inside user input becomes part of the actual query.
2. **Performance**: parsing and query-planning a SQL statement isn't free. A prepared statement lets the database do that work once and then reuse the same compiled statement/plan across many executions with different parameter values — valuable for a query shape that runs frequently (e.g. inside a loop, or thousands of times a day for the same endpoint). Batch inserts are the clearest example: prepare one `INSERT ... VALUES (?)` statement, then call `addBatch()`/bind new values in a loop and `executeBatch()` once, instead of re-parsing an `INSERT` for every single row.

```kotlin
// Reusing one prepared statement across many executions — prepare once, bind+execute repeatedly
conn.prepareStatement("INSERT INTO logs (message) VALUES (?)").use { stmt ->
    for (message in messages) {
        stmt.setString(1, message)
        stmt.addBatch() // queue this set of bound values
    }
    stmt.executeBatch() // send them in one round trip against the one prepared statement
}
```

**In a Spring Boot app**, you rarely call `connection.prepareStatement()` directly — `JdbcTemplate.query(sql, rowMapper, args)` and Spring Data JPA/Hibernate's generated JPQL/SQL both use `PreparedStatement` under the hood automatically. The code examples in the "Safe patterns" table below are all, at the JDBC level, doing exactly what the raw example does here.

**A nuance on "compiled once"**: not every database or driver fully plans a query the instant you prepare it. PostgreSQL's JDBC driver, for example, only switches to a named server-side statement after a few executions (`prepareThreshold`, default 5), and the server may defer full plan generation and choose between a generic plan (reused as-is) and per-value "custom" plans. The security guarantee (placeholders are never re-parsed as SQL) holds regardless; it's specifically the performance benefit that varies by database and driver.

## Safe patterns (parameterized automatically)

| Pattern | Why it's safe |
|---|---|
| Derived query methods — `findByUsername(username: String)` | Spring Data generates a parameterized JPQL query under the hood; the value is always bound, never concatenated |
| `@Query("SELECT u FROM User u WHERE u.username = :username")` + `@Param` | Named/positional JPQL parameters — parameterized |
| `@Query(value = "...", nativeQuery = true)` **with `:name`/`?1` placeholders** | Native SQL is just as safe as JPQL *when parameterized* — `nativeQuery = true` doesn't mean less safe by itself |
| `JdbcTemplate`/`NamedParameterJdbcTemplate` with `?`/named placeholders, values passed as separate arguments | The driver sends SQL and parameters separately — a true prepared statement |
| Criteria API / `Specification` / QueryDSL | Values are bound as parameters by construction. (Attribute and function names are still strings or metamodel references, so never feed user input into those — see the unsafe table below) |
| Derived-query `Containing` / `StartsWith` / `EndsWith` | Value is bound **and** Spring Data JPA escapes `%`, `_` and the escape character in it, so wildcards in input are matched literally |

```kotlin
interface UserRepository : JpaRepository<User, Long> {
    // Safe — value is bound as a parameter, never merged into the SQL text
    @Query("SELECT u FROM User u WHERE u.username = :username")
    fun findByUsername(@Param("username") username: String): User?
}

// Safe — placeholder in the SQL text, value passed separately
val user = jdbcTemplate.queryForObject("SELECT * FROM users WHERE username = ?", userRowMapper, username)
```

## Unsafe patterns (Spring Boot won't stop these)

An annotation attribute such as `@Query("...")` must be a compile-time constant, so you can't concatenate a request value into it; the dangerous code is always in a place where a `String` is built at runtime.

| Pattern | Why it's still vulnerable | Fix |
|---|---|---|
| `entityManager.createQuery("... WHERE u.name = '$name'")` (string-built JPQL) | The value is concatenated into the query text before the persistence provider parses it. JPQL is injectable too | `createQuery("... WHERE u.name = :name").setParameter("name", name)` |
| `entityManager.createNativeQuery("... WHERE name = '$name'")` | Same problem, one level lower | `createNativeQuery("... WHERE name = :name").setParameter("name", name)` |
| `jdbcTemplate.queryForList("SELECT * FROM users WHERE name = '$name'")` | No separate parameter was ever passed — the whole string *is* the query | Pass `?` and the value as an argument |
| Sorting/filtering by a user-supplied **column or table name** | Placeholders bind *values*, not identifiers: `ORDER BY ?` is accepted by JDBC but sorts by one constant value, it does not name a column. A user-controlled name that is concatenated in is injectable | Map the request value to a fixed set of known-safe names (an allow-list) and splice in only the mapped constant; or use Spring Data `Sort` on validated properties |
| Dynamic `LIKE` built from raw input | Binding makes this *not SQL injection*, but a user who sends `%` or `_` still matches far more rows than intended (wildcard injection, a data-exposure and denial-of-service risk) | Escape `%`, `_` and the escape character, and declare it with `ESCAPE`; or use a derived `Containing` method, which escapes for you |
| `Sort` / `JpaSort.unsafe(...)` built from user-supplied expressions | Spring Data rejects sort strings that aren't plain property references, but `JpaSort.unsafe` deliberately turns that check off | Never pass request input to `unsafe`; accept a sort key and look it up in an allow-list |

```kotlin
// Vulnerable — string-built JPQL: the quote in `name` ends the literal and the rest becomes query text
val users = em.createQuery("SELECT u FROM User u WHERE u.name = '$name'", User::class.java).resultList

// Fixed — the same query with a named parameter
val safe = em.createQuery("SELECT u FROM User u WHERE u.name = :name", User::class.java)
    .setParameter("name", name)
    .resultList

// Identifier from the request: an allow-list maps request keys to constants we wrote ourselves
private val sortable = mapOf("name" to "u.name", "created" to "u.createdAt")

fun listUsers(sortKey: String, desc: Boolean): List<User> {
    val column = sortable[sortKey] ?: throw IllegalArgumentException("unsupported sort key")
    val direction = if (desc) "DESC" else "ASC"
    return em.createQuery("SELECT u FROM User u ORDER BY $column $direction", User::class.java).resultList
}

// LIKE: escape the wildcard characters, bind the value, and say which character is the escape
private fun escapeLike(s: String) = s.replace("!", "!!").replace("%", "!%").replace("_", "!_")

@Query("SELECT u FROM User u WHERE u.name LIKE :pattern ESCAPE '!'")
fun searchByName(@Param("pattern") pattern: String): List<User>
// call: searchByName("%" + escapeLike(input) + "%")
```

## Common gotchas

- **`nativeQuery = true` is not inherently less safe, and JPQL is not inherently safer** — what matters is whether the query uses placeholders/binding, not which query language it's written in.
- **Bean Validation (`@Pattern`, `@Size`) is not a substitute for parameterized queries** — it can shrink the attack surface (e.g. rejecting obviously malformed input) but should never be relied on as *the* SQL injection defense; the fix is always parameterization at the query layer.
- **Identifiers (column/table names, `ORDER BY` direction) can't be parameterized the normal way** — JDBC placeholders are for values only. These need explicit allow-list validation against a fixed set of known-safe names.
- **Escaping by hand is the wrong tool for values.** Hand-rolled `replace("'", "''")` depends on the dialect, the connection's character set and `NO_BACKSLASH_ESCAPES`-style modes; bind the value instead. (Escaping `LIKE` wildcards is different: that is *pattern* syntax, which binding does not cover.)
- **Second-order injection:** a value that was bound safely when stored can be injection-dangerous later if some other code reads it back and concatenates it into a new query. Treat data from your own database as untrusted when building SQL text.
- **A least-privilege database user is defense in depth, not prevention** — it limits blast radius if an injection does slip through, but doesn't stop the injection itself.

## Decision checklist: how do I put this part of the request into the query?

Which technique applies depends on *which part of the query* the request controls, not on which framework you use.

| Question | Bind it as a parameter | Real-life example (bind) | Allow-list or escape it | Real-life example (allow-list / escape) |
|---|---|---|---|---|
| Is the input a **value** compared in `WHERE`, `VALUES` or `SET`? | Yes — always `?` / `:name` / a derived method | A login form's username and password | Not needed for plain values | Nobody allow-lists a username: any string is fine once it is bound |
| Is it a **column, table or sort direction**? | Can't: placeholders only carry values | `ORDER BY ?` sorts by one constant, not by a column | Map the request key to a constant you wrote | A "Sort by: Name / Date" dropdown mapped to `u.name` / `u.createdAt` |
| Is it the text of a **`LIKE` search box**? | Yes, and bind the pattern | A product search sending `%shoe%` as one bound value | Also escape `%`, `_` and the escape character in what the user typed, or use `Containing` | A user searching for the literal text `100%` in discount codes |
| Is the **whole filter dynamic** (any combination of optional fields)? | Build it with `Specification` / Criteria so each value is still bound | An admin screen with six optional filters | Never concatenate optional `AND` clauses from request text | Hand-building `"AND status = '$s'"` because the status filter is optional |
| Do you need **raw SQL** (a hint, a vendor function)? | Native query with named parameters for every value | A report query using a window function with a bound date range | Keep any non-value fragment a constant in your code | A fixed `FOR UPDATE SKIP LOCKED` clause chosen by an `enum`, not typed by the user |

## Key takeaways

- Spring Boot has no SQL-injection filter: protection is **parameterized queries**, which Spring Data JPA, JPQL parameters and `JdbcTemplate` placeholders give you automatically.
- A bound value is never parsed as SQL; a concatenated value is part of the SQL text, so a stray quote or `--` changes the query's structure.
- Binding covers **values only**: identifiers need an allow-list, and `LIKE` wildcards need escaping on top of binding.
- String-built JPQL and `createNativeQuery` are exactly as injectable as string-built SQL.
- Bean Validation and least-privilege database accounts are defense in depth, never the fix.
