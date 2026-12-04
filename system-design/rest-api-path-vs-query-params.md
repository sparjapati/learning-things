# REST API Design: Path Parameter vs. Query Parameter

> "Cool URIs don't change."
> — Tim Berners-Lee, W3C (1998)
>
> *Which is why it's worth getting path-vs-query right the first time — every URL you ship is a promise.*

## The short answer

`/users/{userId}` (a **path parameter**) is the conventional choice when identifying **one specific resource by its unique identifier**. `/users?userId=xxxx` (a **query parameter**) is conventionally reserved for **filtering, searching, sorting or paging a collection**, where the result could reasonably be zero, one, or many items.

Using a query param for a unique-ID lookup isn't broken — it works — but it's a REST convention violation that signals the wrong intent to anyone reading the URL, including caches, API gateways, and other engineers.

## Real-life analogy: postal address vs. delivery instructions

- **Path = the street address.** `123 Main St, Apt 4B` (**`/users/42`**) uniquely identifies one place (**one resource**); there's no such thing as half of Apt 4B (**a path lookup returns that resource or nothing**). Flats sit inside buildings, which sit on streets (**nested resources: `/users/42/orders/7`**).
- **Query params = instructions written on the parcel.** "Leave at doorstep", "ring twice" (**`?sort=…&page=…`**) are optional (**the request works without them**) and can be combined in any order (**independent filters**), and they change *how* the delivery is handled, not *where* it goes (**they shape the result, not the resource's identity**). A courier asked to "deliver to every flat on Main St with a red door" (**`/users?city=Pune&role=admin`**) may find many, one, or none (**a filtered collection, 0..n results**).

Writing "leave at doorstep" in the address line is what `/users?userId=42` does: it puts an *identity* where a *modifier* belongs.

## Why `/users?userId=xxxx` reads wrong

- **It implies a filtered collection**, which could return a list — even though a unique ID always returns 0 or 1 results. A path segment communicates "this is the resource"; a query param communicates "this is a search criterion."
- **"Not found" means different things.** `GET /users/42` for a user that doesn't exist is a **`404 Not Found`**: the resource isn't there. `GET /users?city=Atlantis` matching nobody is a **`200 OK` with an empty list**: the collection exists, the filter just matched nothing. Putting an ID in the query blurs which answer the client should expect.
- **It breaks resource hierarchy.** Nested ownership reads naturally in a path — `/users/{userId}/orders/{orderId}` — and has no clean query-param equivalent.
- **Tooling assumes identity lives in the path.** OpenAPI path templates, framework route matching, API gateway routing rules, and per-route metrics and rate limits are all keyed on the path template (`/users/{id}`), so an ID hidden in the query makes every lookup look like the same "list users" route.

![Path parameter (resource identity) vs query parameter (collection filter)](images/rest-api-path-vs-query-params-eraser.png)

## Caching: the query string is part of the key, usually

HTTP caches key a response on the **full URL, query string included**, so `/users?page=1` and `/users?page=2` are cached separately, as they should be. Two consequences:

- **Parameter order and junk create duplicate entries.** `?role=admin&page=2` and `?page=2&role=admin` are different keys unless the CDN normalises (sorts) the query string, and tracking parameters like `?utm_source=…` fragment the cache unless they're stripped from the key.
- **Some CDNs can be configured to ignore the query string entirely.** If identity lives in the query (`/users?userId=42`) and the CDN is set to ignore query strings, every user gets the same cached response. Identity in the path is safe under either setting.

## What doesn't belong in either

Both the path and the query string end up in access logs, browser history, proxy logs and `Referer` headers. **Secrets and personal data** — tokens, passwords, email addresses, card numbers — go in headers (`Authorization`) or the request body, never the URL.

## Decision checklist: path param or query param?

| Question | Path param | Real-life example (path) | Query param | Real-life example (query) |
|---|---|---|---|---|
| Does this identify exactly **one** specific resource by its unique ID? | Yes — use the path | GitHub: `GET /users/{username}` returns exactly one user | No — a filter isn't guaranteed to resolve to one item | Stripe: `GET /v1/charges?customer=cus_123` may return many charges for that customer |
| Could this same value reasonably return 0, 1, or many results? | No — a path segment means exactly one resource, or `404` | `GET /orders/{orderId}` — `404` if missing, never a list | Yes — and no match is `200` with an empty list | GitHub: `GET /search/issues?q=is:open+author:octocat` — 0 to many issues |
| Is the parameter **optional** (client may omit it)? | No — a path segment can't be optional without becoming a different route | `/users` and `/users/{id}` are two distinct routes, not one route with an optional segment | Yes | GitHub: `GET /repos/{owner}/{repo}/issues?state=open` — `state` defaults to open if omitted |
| Do several independent parameters combine in varying ways (filters, sort, pagination)? | No — unwieldy and order-dependent in a path | `/users/admin/active/page/2` forces one fixed order and breaks when a filter is skipped | Yes | `GET /users?role=admin&status=active&page=2&sort=createdAt,desc` |
| Does the resource live inside a natural parent/child hierarchy? | Yes | Stripe: `GET /v1/customers/{id}/sources/{source_id}` — a source belongs to a customer | No — hierarchy doesn't map to flat query params | Filtering across parents instead: `GET /v1/charges?customer=cus_123` lists charges without nesting them under one customer |

## Code shape

```http
GET /users/42 HTTP/1.1
Host: api.example.com
```

```http
GET /users?role=admin&status=active&page=2 HTTP/1.1
Host: api.example.com
```

```kotlin
@GetMapping("/users/{userId}")                 // path param: one resource, or 404
fun getUser(@PathVariable userId: Long): UserDetail =
    users.findById(userId) ?: throw ResponseStatusException(HttpStatus.NOT_FOUND)

@GetMapping("/users")                          // query params: a filtered collection, possibly empty
fun searchUsers(
    @RequestParam(required = false) role: String?,
    @RequestParam(required = false) status: String?,
    @RequestParam(defaultValue = "0") page: Int,
): Page<User> = users.search(role, status, PageRequest.of(page, 20))
```

## The one-line rule

**Path answers "which resource." Query answers "how to filter, sort or shape the result set."**

## See also

- [caching-fundamentals](caching-fundamentals.md) — how caches key responses, and why the full URL matters.
- [http-headers](http-headers.md) — where credentials and other metadata belong instead of the URL.
