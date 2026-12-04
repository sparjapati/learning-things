# Message Queue vs Pub/Sub vs Event Bus

> "Smart endpoints and dumb pipes."
> — James Lewis & Martin Fowler, *Microservices*
>
> *The pipe's only job is delivery, so the one decision that matters about it is the delivery rule: does each message go to one consumer, or to every one?*

See also: [redis-single-threaded](redis-single-threaded.md), which lists both "message/task queues" (`LPUSH`/`BRPOP`) and "pub/sub messaging" (`PUBLISH`/`SUBSCRIBE`) as separate Redis use cases — this file explains the general distinction between the two patterns.

## The core confusion

Both let one part of a system notify another without a direct function call. The difference is what happens to the message after it's sent, and whether the receiver has to be listening at that exact moment.

## Real-life analogy: the kitchen rail, the PA system, and the minutes book

- **A message queue is a restaurant's ticket rail.** Each order ticket clipped to the rail (**a message in the queue**) is taken by whichever cook is free (**competing consumers: each message goes to exactly one**). The ticket stays on the spike until the dish goes out (**the message is removed only when the consumer acknowledges it**). If a cook collapses mid-dish, the ticket goes back on the rail after a while (**visibility timeout, then redelivery**), and if they'd already plated half of it, the dish may be made twice (**at-least-once delivery**). During a rush, tickets pile up and simply wait (**the queue buffers bursts**); you add cooks to clear them faster (**scale out consumers**).
- **Basic pub/sub is the PA system.** An announcement (**a published message**) is heard by everyone in the building at that moment (**every current subscriber gets a copy**). Someone in the lift misses it (**an offline subscriber loses it**), and nothing is written down (**no persistence**). A newcomer can start listening at any time without the announcer changing anything (**publishers don't know their subscribers**).
- **A log (Kafka, Redis Streams) is the office's minutes book.** Every entry is written down and kept for a while (**retention**). Each team reads it with its own bookmark (**one offset per consumer group**), so every team sees every entry (**pub/sub across groups**), while members of one team split the pages between them (**a queue within a group**). Someone back from leave reads on from their bookmark (**replay after downtime**).

## Message Queue: each message is handled once, by one consumer

A message queue holds messages until someone processes them. Each message goes to **one** consumer, and it's removed once that consumer **acknowledges** it.

```
Producer → [Queue: msg1, msg2, msg3] → Consumer takes msg1 → processes it → acks → msg1 deleted
```

- **Delivery**: the message waits in the queue even if no consumer is running right now.
- **Consumption**: one consumer per message. If 3 workers read the same queue (**competing consumers**), each message goes to only one of them — this is how work is spread across workers.
- **Use case**: task distribution — "process this image," "send this email." The job should be done once, by whichever worker is free.
- **Example**: an e-commerce site pushes "new order #123" onto a queue; any one of 5 worker processes picks it up and processes it.

### What "consumed once" really means: acks, redelivery, at-least-once

Taking a message and acknowledging it are two separate steps, and the gap between them is where the subtleties live:

1. A consumer receives a message. The broker hides it from other consumers but **doesn't delete it** (SQS: the *visibility timeout*, 30 s by default; RabbitMQ: the message is *unacked* on that consumer's channel).
2. The consumer does the work, then **acks**. Only now is the message deleted.
3. If the consumer crashes, or takes longer than the timeout, before acking, the broker **redelivers** the message to another consumer (SQS when the visibility timeout expires; RabbitMQ when the channel or connection closes).

So a queue promises **at-least-once** delivery, not exactly-once: a consumer that charged a card and then crashed before acking will see the message again, and a second consumer will charge it again unless the handler is **idempotent** (see [idempotency](idempotency.md) and [outbox-and-inbox-patterns](outbox-and-inbox-patterns.md)). The alternative, acking *before* doing the work, gives **at-most-once**: a crash after the ack loses the message.

Two more consequences:

- **Poison messages**: a message that crashes every consumer would be redelivered forever. Brokers count deliveries and move it to a **dead-letter queue** after N attempts (SQS `maxReceiveCount` in a redrive policy; RabbitMQ dead-letter exchanges).
- **Ordering**: one queue is FIFO, but with several competing consumers and redeliveries, messages are *processed* out of order. Where order matters per entity, use ordered groups (SQS FIFO message groups, Kafka partition keys) so one entity's messages go to one consumer at a time.

### The queue as a shock absorber

Because messages wait, a queue decouples the producer's rate from the consumers' rate (**load leveling**). A burst of 1,000 orders a second against workers that handle 300 a second doesn't fail; the queue grows and drains after the burst. The cost is **latency**: the last order of the burst waits for everything ahead of it. Queue depth (and the age of the oldest message) is the metric to autoscale and alert on.

## Pub/Sub: messages are broadcast, not stored

A publisher sends a message to a channel; every subscriber currently listening to that channel gets a copy.

```
Publisher → channel "news" → Subscriber A gets it
                            → Subscriber B gets it
                            → Subscriber C gets it
```

- **Delivery**: only to subscribers listening right now. If nobody is subscribed when the message is published, it's lost (in basic pub/sub — durable subscriptions and logs change this, below).
- **Consumption**: every subscriber gets every message — broadcast, not divided up.
- **Decoupling**: the publisher doesn't know who's listening. Adding a fourth subscriber changes nothing on the publishing side.
- **Use case**: notifying several independent parts of a system about an event — "user logged in" should trigger an analytics logger AND a live notification AND a cache invalidation, each getting the same event.
- **Example**: a stock price update is published to channel `AAPL`; every dashboard currently showing AAPL's price receives it live. A dashboard opening 5 seconds later missed that tick (unless a mechanism replays history).

### Slow subscribers lose messages too

Basic pub/sub has no queue to absorb a slow subscriber, so the broker must buffer for it or give up. Redis buffers each subscriber's undelivered messages and **disconnects** a subscriber whose buffer passes `client-output-buffer-limit pubsub` (default `32mb 8mb 60`: over 32 MB at once, or over 8 MB for 60 seconds). The subscriber then reconnects having silently missed everything in between. So "lost if not listening" also means "lost if listening too slowly."

## Side-by-side

| | Message Queue | Pub/Sub (basic) |
|---|---|---|
| Who gets each message | Exactly one consumer | Every current subscriber |
| If no one's listening | Message waits until someone consumes it | Message is lost |
| If a consumer is slow | Messages wait in the queue; add consumers | Broker buffers, then drops the subscriber |
| Delivery guarantee | At-least-once (redelivered until acked) | At-most-once |
| Producer knows the consumer? | Usually: it's a command for a job type | No: it announces a fact |
| Purpose | Distribute work / tasks | Broadcast events / notifications |
| Analogy | The kitchen ticket rail | The PA announcement |

## Getting both: durable subscriptions, fan-out queues, and logs

"Queue vs pub/sub" is really two separate properties — **persistence** (does a message wait for a consumer?) and **one-vs-all delivery** — and most production systems want persistence *and* broadcast. Three common ways to get it:

- **Durable subscriptions**: the broker keeps a backlog per subscriber. JMS durable topic subscribers, and Google Cloud Pub/Sub, where every *subscription* stores its own copy of each message until acked (7 days by default).
- **Fan-out to queues**: publish to a topic whose subscribers are queues, one per consuming service — the classic AWS **SNS → SQS** pattern, or a RabbitMQ fanout exchange bound to several queues. Every service gets every message (pub/sub), and inside each service, workers compete on its queue (queue).
- **A log with consumer groups** (Kafka, Redis Streams): messages are appended to a retained log (Kafka keeps them 7 days by default, `log.retention.hours=168`) rather than deleted on consumption. Each **consumer group** tracks its own offset, so every group gets every message; inside a group, each partition is read by one consumer at a time, so messages are divided up. A new group can start from the beginning and **replay history**, and a group that was down resumes from its offset. Parallelism inside a group is capped by the partition count: 6 partitions means at most 6 busy consumers.

## Where does an "Event Bus" fit? Is it related to these?

Yes — but it's not a third delivery semantic alongside queue and pub/sub. "Event bus" is a name for a *component* that routes events from publishers to subscribers, and it's almost always built on **pub/sub semantics**, not queue semantics. What varies between event bus implementations is **scope** and **routing**:

- **In-process event bus**: lives inside a single application, decoupling classes from each other with no network hop at all. Spring's `ApplicationEventPublisher` + `@EventListener` (see [spring-execution-contexts-and-hooks](../spring-boot/spring-execution-contexts-and-hooks.md)) and Guava's `EventBus` are both this — a publisher calls one method, any number of listener methods elsewhere in the same JVM react, and there's zero durability if nothing's listening.
- **Distributed event bus**: a managed service playing the same broadcaster role across services — AWS EventBridge, Azure Event Grid, Google Eventarc. These add **rule-based routing**: instead of every subscriber getting everything on a channel, you write rules matching on event content (e.g. "route events where `detail-type = OrderPlaced`") to specific targets. That's the one real feature distinguishing "event bus" from plain pub/sub — a flat pub/sub channel (Redis `PUBLISH`/`SUBSCRIBE`) has no content-based routing; every subscriber to a channel gets everything published there.

```
Event Bus (distributed):
Publisher → bus → rule: detail-type=OrderPlaced   → Lambda A
                → rule: detail-type=PaymentFailed  → SQS queue
                → rule: catch-all                  → Logging service
```

So: **message queue** and **pub/sub** are delivery *semantics*. **Event bus** is a *component category* that almost always implements pub/sub semantics (sometimes layering persistence, retries and content-based routing on top), at either in-process or cross-service scope.

| | Event Bus |
|---|---|
| Who gets each message | Every subscriber whose rule matches (a filtered subset of "every subscriber") |
| If no one's listening | Depends on implementation — retried and held if backed by a managed service (EventBridge retries delivery for up to 24 hours by default), silently lost if in-process |
| Purpose | Decouple publishers from reactors, typically with content-based routing to different targets |
| Analogy | A company mailroom that reads the address on each letter and routes it to the right department, rather than reading every letter aloud over the PA system |

## Spring Boot in practice: `ApplicationEventPublisher` vs JMS

- **`ApplicationEventPublisher` + `@EventListener`** — Spring's in-process event bus. Pure pub/sub semantics: `publisher.publishEvent(event)` hands the event to every `@EventListener` method whose parameter type matches, synchronously, on the same thread, in the same transaction, by default. There's no queue anywhere — with zero listeners, or mid-restart, the event is just gone. No broker, no serialization, no network hop. The `@Async`/`@TransactionalEventListener` variants are covered in [spring-execution-contexts-and-hooks](../spring-boot/spring-execution-contexts-and-hooks.md).
- **JMS** (Java Message Service, via `spring-boot-starter-artemis`/`spring-boot-starter-activemq`) — Spring's abstraction over an actual **message broker process** (ActiveMQ, Artemis), separate from your application's JVM. `JmsTemplate.convertAndSend(destination, message)` sends; `@JmsListener(destination = "...")` receives. JMS supports both semantics natively, as two destination types:
  - `Queue` destination — message-queue semantics: one message, delivered to one consumer, even with several `@JmsListener`s competing on that queue.
  - `Topic` destination — pub/sub semantics: every consumer currently subscribed gets its own copy; a *durable* subscription also keeps messages for a subscriber that's offline.

```kotlin
// ApplicationEventPublisher: in-process, pub/sub only, no broker
@Service
class OrderService(private val publisher: ApplicationEventPublisher) {
    fun placeOrder(order: Order) {
        publisher.publishEvent(OrderPlacedEvent(order.id))   // same JVM, same thread by default
    }
}

// JMS: out-of-process, broker-backed, queue OR topic depending on the destination
@Service
class OrderJmsService(private val jmsTemplate: JmsTemplate) {
    fun placeOrder(order: Order) {
        jmsTemplate.convertAndSend("order.queue", order.id)   // held by the broker, survives a restart
    }
}

@Component
class OrderListener {
    @JmsListener(destination = "order.queue")
    fun onOrder(orderId: Long) { /* one of N competing listeners gets each message */ }
}
```

| | `ApplicationEventPublisher` | JMS |
|---|---|---|
| Semantics | Pub/sub only | Queue *or* topic — chosen per destination |
| Process boundary | In-process (same JVM) | Out-of-process (a separate broker: ActiveMQ/Artemis) |
| Durability if nobody's listening | None — the event is just gone | Held by the broker until a consumer (or a reconnecting durable topic subscriber) picks it up |
| Typical use | Decoupling classes inside one app (e.g. "send confirmation email after order commits") | Cross-service/cross-instance work distribution or notification that must survive a restart |

## How to decide: queue or pub/sub?

| Question | Lean queue | Real-life example (queue) | Lean pub/sub | Real-life example (pub/sub) |
|---|---|---|---|---|
| Should each message be handled **once**, or by **every interested party**? | Once, by whichever worker is free | "Resize this uploaded image": one worker does it | By every party, each for its own reason | "Order placed" → email, analytics and inventory each react |
| Is it a **command** or a **fact**? | A command: the producer knows what job it wants done | "Send the password-reset email to user 42" | A fact: the producer announces what happened, not who should care | "User 42 changed their address"; a new fraud service can subscribe without touching the producer |
| Must a message **survive when no consumer is up**? | Yes: it waits | Payment-retry jobs queued during a worker deploy | No: only live listeners matter | Live cursor positions in a shared document; a stale one is useless |
| Must it **absorb bursts** faster than consumers can go? | Yes: the queue grows, then drains; add workers | Black Friday orders piling up for fulfilment workers | No: each subscriber must keep up or be dropped | Cache-invalidation broadcasts to 20 app servers, each trivially fast |
| Do late or new consumers need **history**? | No: once acked, it's gone | Sending emails: nobody re-sends last week's | Then you need durable pub/sub or a log, not basic pub/sub | A new analytics service backfilling the last 7 days of orders from Kafka |

When the answer is "every service gets it, and nothing may be lost", you want both properties: **fan-out to one queue per service** (SNS → SQS, a RabbitMQ fanout exchange) or **a log with one consumer group per service** (Kafka). That's the default shape for events between microservices.

## Key takeaways

- A **queue** gives each message to one consumer and keeps it until that consumer acks; a **basic pub/sub** channel gives every current subscriber a copy and keeps nothing.
- "Consumed once" really means **at-least-once**: a consumer that crashes before acking gets the message redelivered, so handlers must be idempotent. Poison messages go to a dead-letter queue.
- A queue **absorbs bursts** at the cost of latency; basic pub/sub drops subscribers that are offline *or* too slow.
- Queues carry **commands** to a job type; pub/sub announces **facts** to whoever cares, so new consumers don't change the producer.
- Persistence and one-vs-all delivery are separate properties: **durable subscriptions, SNS → SQS fan-out, and Kafka consumer groups** give you both, which is what most inter-service events need.
- An **event bus** is a component, not a third semantic: pub/sub with content-based routing, in-process (Spring events, no durability) or managed (EventBridge).

See also [async-transaction-confirmation](async-transaction-confirmation.md) for how a client finds out the result once patterns like these are used to process something asynchronously.

## See also

- [outbox-and-inbox-patterns](outbox-and-inbox-patterns.md) — how a producer gets a message into the broker atomically with its own database change, and why at-least-once delivery forces consumer-side deduplication.
- [idempotency](idempotency.md) — making a redelivered message harmless.
- [websockets](websockets.md) — why a WebSocket cluster needs a pub/sub backplane to deliver across instances.
