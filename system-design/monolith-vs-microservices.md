# What "Service" Means: Monolith vs Microservices

> "If you can't build a well-structured monolith, what makes you think microservices are the answer?"
> — Simon Brown
>
> *Splitting a program into services doesn't remove its complexity; it moves the complexity onto the network, where every call can be slow, fail, or half-succeed.*

When notes here talk about "Order Service" or "Payment Service," that means a separate running process — its own codebase, its own database, its own deploy lifecycle — that other services only talk to over the network (HTTP, gRPC, or a message broker), never by calling its functions directly in memory. It's not necessarily two different physical servers, but it is two independent deployable units.

## Monolith vs microservices

In a monolith, "OrderService" and "PaymentService" might just be two classes/modules living inside the *same* running program, sharing the same process memory and the same database. Calling from one to the other is a normal in-process function call — nanoseconds, no network involved, and if the process crashes, everything goes down together.

In microservices, they're split into genuinely separate deployable units:

- Each has its own process (often a container/pod), started, stopped, scaled, or redeployed independently of the others.
- Each typically owns its own database — no other service reaches directly into it; everyone else goes through its API.
- They might run on the same physical machine, different machines, or different data centers — that detail doesn't matter to the definition. What matters is the independent deployable unit and the network boundary, not physical machine separation.
- "Order Service" is usually not even one single instance — it's often several identical copies running behind a load balancer for redundancy/scaling, all collectively called "the Order Service." (How that balancer picks an instance: [load-balancing-l4-vs-l7](load-balancing-l4-vs-l7.md).)

![Monolith: modules in one process sharing one database vs Microservices: separate processes, separate databases, communicating over the network](images/monolith-vs-microservices.png)

## Real-life analogy: one open-plan office vs separate departments

- **A monolith is one open-plan office.** Everyone shares one filing cabinet (**one database**) and just shouts across the room to ask a colleague something (**an in-process function call: instant, can't get lost**). Rearranging desks means moving the whole office at once (**one deploy for everything**), and if the fire alarm goes off, everybody leaves (**one crash takes down every feature**).
- **Microservices are separate departments** — Sales, Warehouse, Finance — each in its own office with its own locked filing cabinet (**each service owns its database**). If Sales needs shipping status, it can't open the Warehouse's cabinet; it sends a memo and waits for a reply (**an API call over the network**). Memos take time (**latency**), can get lost or sit unanswered while the Warehouse is at lunch (**timeouts and partial failure**), and both sides must agree on the memo format (**the API contract**). In return, each department can hire staff or move offices without the others caring (**independent scaling and deploys**), and a flood in the Warehouse doesn't close Sales (**fault isolation**).

## What the network boundary costs

Every arrow between two services in a diagram is a network call, and network calls behave nothing like function calls:

| | In-process call (monolith) | Network call (microservices) |
|---|---|---|
| **Latency** | Nanoseconds | About 0.5 ms round trip inside one data center, plus serialization: roughly 1 ms per call before the other side does any work |
| **Failure** | It returns or throws, and you know which | It can time out, leaving you **not knowing whether the work happened** (see [idempotency](idempotency.md)) |
| **Partial failure** | The process is up or down as a whole | One service can be down, slow, or mid-deploy while the rest run |
| **Transactions** | One database, one ACID transaction | No shared transaction: sagas, outbox, eventual consistency ([saga-pattern-compensating-transactions](saga-pattern-compensating-transactions.md), [outbox-and-inbox-patterns](outbox-and-inbox-patterns.md)) |
| **Queries across entities** | A `JOIN` | Call several APIs and join in code, or keep a copy of the other service's data |
| **Refactoring a boundary** | Move a class, the compiler checks every caller | Version the API, keep old and new working until every caller has moved |
| **Debugging** | One stack trace, one log | Distributed tracing across services, correlated logs |

**Availability compounds.** If a request synchronously needs five services in a chain, and each is up 99.9% of the time (about 43 minutes of downtime a month), the request succeeds only 0.999⁵ ≈ **99.5%** of the time: about 3.6 hours a month. Latency tails compound the same way: the more services a request fans out to, the more likely one of them is having a slow moment (see [latency-percentiles](latency-percentiles.md)). The defences are timeouts on every call, retries with backoff and jitter (on idempotent calls only), circuit breakers that fail fast instead of piling up waiting threads, and making calls asynchronous where the user doesn't need to wait ([message-queue-vs-pubsub](message-queue-vs-pubsub.md)).

**What a monolith's shared process costs instead.** One module's memory leak or runaway loop takes down every feature, because they share one heap and one CPU. One slow dependency can exhaust the shared thread pool, so unrelated pages slow down too. A one-line fix to payments means rebuilding, retesting and redeploying everything, on a schedule shared with every other team. Note what does *not* take a monolith down: an ordinary exception in one module fails only that request.

## The distributed monolith: the worst of both

Splitting the code without splitting the coupling produces a **distributed monolith**: services that must be deployed together because a change in one breaks the others, services that read each other's database tables directly, or chains of synchronous calls where every service must be up for anything to work. You pay every network cost in the table above and get none of the independence. The test of a real service boundary: **can this service be changed, deployed and scaled without coordinating with any other team?**

## How to decide which one to build

| Question | Lean monolith | Real-life example (monolith) | Lean microservices | Real-life example (microservices) |
|---|---|---|---|---|
| How many teams ship this system? | One team, roughly under 10–15 engineers: coordination is easy, splitting adds overhead without benefit | A startup's 6 engineers building their first product | Many teams that must ship on independent schedules without blocking each other | Dozens of teams at a large retailer, each owning search, cart, payments or recommendations |
| Do parts have very different scaling needs? | No: everything scales together roughly evenly | An internal HR tool where every page gets similar, modest traffic | Yes: one part needs far more capacity than the rest | Video transcoding needing 50× the compute of the login service |
| Do most operations need transactions across entities? | Yes: one database and ACID transactions are far simpler than sagas | A banking core where a transfer updates accounts, ledger and limits atomically | No: entities are naturally separate, and eventual consistency is acceptable | A social feed where a like count lagging a second behind is fine |
| Must one part's failure leave the rest running? | Less critical: everything down together is acceptable | A back-office tool used by 20 people in office hours | Yes: fault isolation matters | An e-commerce site where a recommendations outage must not stop checkout |
| Is the domain still being figured out? | Yes: boundaries drawn too early around a poorly understood domain are expensive to redraw | A product still searching for what customers will pay for | No: boundaries between subdomains are well understood and stable | A mature marketplace whose payments, catalogue and shipping have been stable for years |
| Is the operational tooling in place (CI/CD per service, tracing, central logging, service discovery)? | Not yet: that overhead alone can dominate the coding | A team deploying one app by hand to two VMs | Yes: the tooling to run many services already exists | A company with a platform team, Kubernetes, and tracing on every request |

**The rule of thumb: "you earn microservices, you don't start with them."** Most teams are better off starting with a **modular monolith**: one process and one database, but code organised into well-bounded modules (an `OrderModule`, a `PaymentModule`) that talk through each module's public interface rather than reaching into each other's classes or tables. Tools such as ArchUnit tests or Spring Modulith can fail the build when one module touches another's internals, so the boundaries stay real.

You extract a module into a separate service later, once you feel a specific pain: it needs to scale far beyond the rest, its team's deploys keep colliding with everyone else's, or its failures keep taking down unrelated parts of the app. A clean module boundary makes that extraction cheap; drawing service boundaries before the domain is understood (they harden into separate databases) tends to cost more than it saves. Well-known reversals: **Segment** ("Goodbye Microservices", 2018) merged over a hundred per-destination services back into one, and **Amazon Prime Video** (2023) moved a video-quality monitoring system from distributed serverless components into a single process and cut its infrastructure cost by over 90%. Shopify runs one of the largest Rails codebases as a deliberately modular monolith, and Basecamp has always been a monolith by choice ("The Majestic Monolith").

**Extracting a service safely: the strangler fig.** Don't rewrite. Put a routing layer in front, build the new service for one slice of functionality, route that slice to it, and repeat until the old code for that area can be deleted. The data is the hard part: the new service needs its own copy of the data it owns, kept in sync during the move (often via the outbox or change data capture).

**Conway's law** — organisations design systems that mirror their own communication structure — is the reason team structure sits at the top of the checklist. Service boundaries that don't match team boundaries force constant cross-team coordination, which is the very thing microservices were meant to remove.

**Analogy for the decision**: one shared kitchen vs a food court. A small restaurant with three chefs (**one small team**) does fine sharing one kitchen and one fridge (**one process, one database**): coordination happens face to face, and building walls between stations (**service boundaries**) would only separate people who talk constantly. A large catering operation running dozens of stations with wildly different volume (**parts with different scaling needs, many teams**) benefits from giving each its own stall, fridge and staff (**its own service, database and team**), at the cost of now needing an ordering system to make it feel like one meal (**APIs, messaging and sagas to coordinate**).

## Why this matters for sagas and async confirmation

This is why [saga-pattern-compensating-transactions](saga-pattern-compensating-transactions.md) can't just wrap "create order + reserve inventory + charge payment" in one database transaction — those steps live in separate databases owned by separate services, so there's no single transaction to roll back. It's also why [async-transaction-confirmation](async-transaction-confirmation.md) needs an explicit notification mechanism (polling, WebSocket, push) at all — the services genuinely aren't in the same process, so the result of a downstream service's work doesn't just "come back" the way a function's return value would.

## Key takeaways

- A **service** is an independently deployable process that owns its data and is reached only over the network; a module in a monolith is reached by a function call.
- The network boundary costs latency, partial failure, ambiguous timeouts, and the loss of cross-entity transactions and joins.
- **Availability compounds** across synchronous calls: five services at 99.9% give a request 99.5%.
- A monolith's shared process means one leak or runaway module takes down everything, and every change ships with everyone else's.
- A **distributed monolith** (shared tables, lock-step deploys, long synchronous chains) pays the network's costs without the independence.
- **Start with a modular monolith; extract services when a specific pain demands it**, using the strangler fig, and draw boundaries along team lines.

## See also

- [saga-pattern-compensating-transactions](saga-pattern-compensating-transactions.md) — multi-step workflows across services, without a shared transaction.
- [outbox-and-inbox-patterns](outbox-and-inbox-patterns.md) — publishing a service's events reliably alongside its own database change.
- [message-queue-vs-pubsub](message-queue-vs-pubsub.md) — taking calls off the synchronous path.
- [async-transaction-confirmation](async-transaction-confirmation.md) — telling the user the outcome once work happens elsewhere.
- [load-balancing-l4-vs-l7](load-balancing-l4-vs-l7.md) — how traffic reaches one of a service's many instances.
