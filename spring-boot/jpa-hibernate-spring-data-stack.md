# Spring Data JPA, JPA, Hibernate, and MySQL — How They Fit Together

> "The purpose of abstraction is not to be vague, but to create a new semantic level in which one can be absolutely precise."
> — Edsger W. Dijkstra
>
> *Each layer below is one such semantic level — and each is precise about a different thing.*

## The confusion

These four names get thrown around interchangeably, but they aren't four competing ways to talk to a database — they're **four layers stacked on top of each other**, each one wrapping the layer below it.

```
Your code:        userRepository.findByEmail("user@example.com")
                            │
Spring Data JPA:  auto-generates a repository implementation for you
                            │
JPA:              a SPECIFICATION (just annotations + interfaces — @Entity, @Id, EntityManager)
                            │
Hibernate:        the actual ENGINE that implements the JPA spec, generates real SQL
                            │
HikariCP:         the connection pool — lends out already-open database connections
                            │
JDBC:             the low-level Java-to-database API; the driver speaks the wire protocol
                            │
MySQL:            the actual database — executes SQL, stores the bytes
```

The key thing that trips people up: **JPA is a spec, not a library that does work.** `@Entity`, `@Id`, `@Column`, `EntityManager` are all defined by the JPA specification itself. Hibernate is *an implementation* of that spec (EclipseLink and OpenJPA are others, rarely used in practice). Spring Data JPA doesn't replace Hibernate — it sits *on top of* JPA/Hibernate and removes repository boilerplate.

![Spring Data JPA / JPA / Hibernate / JDBC / MySQL layered stack](images/jpa-hibernate-spring-data-stack-eraser.png)

## Real-life analogy: a restaurant

Each element of the restaurant is labelled, inline, with the layer it stands for:

| Restaurant | Stands for | Role |
|---|---|---|
| The kitchen and pantry | **MySQL** | Where the actual food (data) is stored and prepared. Doesn't care who's asking — just executes. |
| The standard order-ticket format | **JDBC** | A standard way *any* waiter can write an order that *any* kitchen understands — low-level, no intelligence. |
| The pool of runners with a pass to the kitchen door | **HikariCP, the connection pool** | A fixed number of already-authorised runners (open connections); a ticket waits until one is free, and the runner goes back to the pool afterwards instead of being hired and fired per order. |
| The menu specification / rulebook | **JPA** | Defines *what* a "dish," "order," "table" should look like (`@Entity`, `@Id`, `EntityManager`). It's a contract — it doesn't cook anything itself. |
| The actual chef | **Hibernate** | Reads the rulebook (JPA spec) and does the real work: turns "Order: 1 Burger" into actual kitchen steps (SQL), and hands it to a runner. |
| The chef's order board for the current table | **The persistence context (first-level cache)** | Everything this table has already ordered is pinned up. Ask for the same dish again and the chef points at the board instead of going to the kitchen; at the end of the meal (**the transaction commit**) the chef compares the board with what was originally served and sends only the differences to the kitchen (**dirty checking and flush**). |
| The waiter who takes shorthand orders | **Spring Data JPA** | You just say `findByEmail(...)`, and the waiter — following standard restaurant naming patterns — already knows how to write the full ticket. You never write the ticket by hand. |

## What actually happens when you call `save()`

```kotlin
@Entity
@Table(name = "users")   // "user" is a reserved word in several databases
class User(
    @Column(nullable = false) var email: String
) {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    var id: Long? = null
        protected set
}

interface UserRepository : JpaRepository<User, Long> {
    fun findByEmail(email: String): User?   // Spring Data JPA derives the query from the method name
}

userRepository.save(user)
```

See [spring-data-jpa-derived-query-methods](spring-data-jpa-derived-query-methods.md) for exactly how `findByEmail(...)` turns into a real query — Spring Data JPA parses the method name itself, then hands the resulting JPQL to Hibernate; Hibernate never sees the method name.

Call chain for that one line:

1. **Spring Data JPA** generated a proxy class implementing `UserRepository` at application startup — you never wrote `save()`'s body yourself.
2. That proxy runs `SimpleJpaRepository.save`, which is itself `@Transactional` (so it starts a transaction if your service didn't). Because `user.id` is `null` the entity counts as new, so it calls the JPA `EntityManager.persist(user)` (Hibernate is the JPA implementation Spring Boot auto-configures by default). An entity that already has an id goes through `merge` instead, which first loads the row with a `SELECT`.
3. **Hibernate** reads the `@Entity`/`@Column` annotations (JPA *spec* annotations, not Hibernate-specific) and generates the actual SQL: `insert into users (email) values (?)`. With `GenerationType.IDENTITY` it must run the `INSERT` immediately to learn the id; with a `SEQUENCE` it fetches the id first and queues the `INSERT` until the flush at commit.
4. Hibernate takes a connection from the **HikariCP** pool (borrowed when the transaction begins, returned after commit), then hands the SQL + bound params to the **JDBC** driver (`mysql-connector-j`), which speaks MySQL's wire protocol.
5. **MySQL** executes it and returns the generated ID, which flows back up and gets set on `user.id`.

Hibernate also keeps its own first-level cache (the persistence context, always on and scoped to one session) and can add an optional second-level cache (shared across sessions, **off by default**: you need a cache provider such as Ehcache or Caffeine via JCache, plus `@Cacheable`/`@Cache` on the entity) — a specific instance of the "application-level cache" layer described in [caching-fundamentals](../system-design/caching-fundamentals.md).

Kotlin note: JPA needs a no-arg constructor and non-final classes, so a Kotlin entity needs the `kotlin-jpa` and `kotlin-spring`/`allopen` compiler plugins (or explicit `open`/default arguments); the snippet above omits that setup.

## Why each layer is independently swappable

- **MySQL → PostgreSQL**: change the JDBC driver and the datasource URL. Hibernate 6 detects the dialect from the connection, so you rarely set one by hand any more. `@Entity` classes and repositories stay identical (apart from vendor-specific column types and native queries).
- **Hibernate → EclipseLink**: change one dependency. `@Entity`/`@Id` annotations (JPA spec) stay identical — this is the entire point of JPA being a spec rather than a concrete library.
- **Spring Data JPA → plain JPA**: you'd write `entityManager.find(User::class.java, id)` yourself instead of `userRepository.findById(id)`. Same underlying Hibernate/JPA machinery, just more boilerplate at the call site.
- You **cannot** swap out JPA itself while keeping Hibernate or Spring Data JPA — Hibernate is an implementation of it and Spring Data JPA is built on top of it, so neither is an alternative to it.

## What the persistence context does (the part most people miss)

The `EntityManager` is not a thin pass-through to SQL. Each one owns a **persistence context**: a map of every entity it has loaded or persisted, keyed by type and id.

- **First-level cache.** `findById(1)` twice in one session runs one `SELECT`; the second call returns the same managed instance. Only lookups by id (`em.find`) are served from it: a JPQL or Criteria query (which is what `findAll()` and every derived query method run) always hits the database, then maps each row onto the instance already in the context.
- **Dirty checking.** When Hibernate loads an entity it keeps a snapshot of its fields. At flush time it compares each managed entity with its snapshot and issues an `UPDATE` for any that differ. That is why changing a managed entity inside a transaction persists **without calling `save()`**, and why changing one outside a transaction silently persists nothing.
- **Flush.** Hibernate queues `INSERT`/`UPDATE`/`DELETE` statements and sends them at **flush**: before a query that touches affected tables (`FlushModeType.AUTO`), and always at transaction commit. A `readOnly = true` transaction skips the dirty check.
- **Lifetime.** With `@Transactional`, the session spans the transaction. Without it, each repository CRUD method (`findById`, `save`, `findAll`...) is wrapped in its own short `@Transactional` by `SimpleJpaRepository`, and the session closes when it returns, leaving the entity **detached**. Derived query methods you declare yourself (`findByEmail`) get no transaction unless you add one. With Spring Boot's **open-in-view** (`spring.jpa.open-in-view`, **`true` by default** and logged as a warning at startup), the session instead stays open for the whole web request, so lazy loading in a controller or view works, at the price of statements running in auto-commit and a connection being borrowed per lazy load.

## The connection pool

JDBC connections are expensive to open, so Spring Boot puts **HikariCP** (the default pool) in front of the driver, with `maximumPoolSize = 10` by default. A transaction **borrows a connection when it begins and returns it after commit or rollback**, whether or not it runs any SQL in between, so a long `@Transactional` method (one that also calls a slow HTTP API, say) holds a connection the whole time. When all 10 are lent out, the next caller waits up to `connectionTimeout` (30 s by default) and then fails.

## Where this model is needed most

The mental model above is the foundation for three things that trip people up once code actually runs against real data:

- **Lazy loading / `LazyInitializationException`** — happens when you touch a lazy association (`@OneToMany` is lazy by default; `@ManyToOne` and `@OneToOne` are **eager** by default in JPA) after the session that could load it has closed, e.g. the entity came back from a repository call made outside any `@Transactional` and with open-in-view off.
- **N+1 queries** — happens when Hibernate issues one query for the parent rows plus one per row to load a lazy association, usually from iterating a lazy collection. Fix it with `join fetch`, an `@EntityGraph`, or batch fetching (`@BatchSize` / `hibernate.default_batch_fetch_size`), which loads several collections per `IN (...)` query.
- **`@Transactional`** — a Spring-level boundary that controls how long Hibernate's session/`EntityManager` stays open and how long a connection is held, which is *why* the two problems above happen where they do.

## How to decide: Spring Data repository, plain `EntityManager`, or `JdbcTemplate`/jOOQ?

| Question to ask | Spring Data JPA repository | Plain `EntityManager` (JPA) | `JdbcTemplate` / jOOQ |
|---|---|---|---|
| Is the access pattern mostly CRUD plus a few simple lookups by field? | Yes: the generated repository covers it with no body. Real-life example: a "list and edit customers" admin screen. | Overkill: you would hand-write the `find`/`persist` calls the repository already generates. Real-life example: ordering à la carte by walking to the kitchen yourself when the waiter already knows the menu. | Overkill: you map rows to objects by hand. Real-life example: counting stock with a clipboard when the till already tracks it. |
| Do you need custom, dynamic or Criteria-API queries, `EntityManager.unwrap`, or fine control over flush and detach? | Possible through `@Query`, `Specification`s and custom fragments, but you add escape hatches. Real-life example: asking the waiter for a standard dish with one substitution. | Best fit: you hold the `EntityManager` directly. Real-life example: cooking at the chef's own station. | Not applicable: no entity lifecycle at all. Real-life example: you skip the chef and write the kitchen ticket yourself. |
| Do you want the persistence context (dirty checking, identity map, lazy loading) working for you? | Yes, it is the same Hibernate session underneath. Real-life example: the order board for your table does the bookkeeping. | Yes, you manage it explicitly. Real-life example: you pin and unpin the order board yourself. | No: every call is an explicit SQL statement. Real-life example: no board, every order is a fresh ticket. |
| Is it a heavy reporting query, bulk update or a hot path where you need exact SQL? | Poor fit beyond `@Query(nativeQuery = true)` and `@Modifying`. Real-life example: asking the waiter for a banquet's worth of one dish. | Native queries work, but you still go through the entity layer. Real-life example: the chef hand-batching a banquet. | Best fit: you write the SQL and keep full control. Real-life example: the kitchen prepping a banquet from its own recipe card. |

Most projects mix them: Spring Data JPA for the 90% that is CRUD, and `JdbcTemplate` or jOOQ for the reports and bulk jobs.

See [sql-injection-protection](sql-injection-protection.md) for how this same JPA/Hibernate/JDBC layering is what makes Spring Data JPA queries parameterized (and therefore SQL-injection-safe) by default.
