# How a Mobile App Confirms an Async Transaction Succeeded or Failed

> "A watched pot never boils."
> — proverb
>
> *Polling is watching the pot; most of this note is about getting the kitchen to call you instead, without trusting the call so much that a missed one leaves you waiting forever.*

See also: [message-queue-vs-pubsub](message-queue-vs-pubsub.md) for the broker mechanics between services — this file covers the layer above that: how the *client* eventually learns the outcome.

## The core issue

In an event-driven backend, placing an order usually isn't processed end-to-end synchronously. The initial request only triggers the start of a pipeline (see [monolith-vs-microservices](monolith-vs-microservices.md) for what "service" means in the steps below):

1. The app calls `POST /orders`.
2. The order service does the minimum synchronous work — validates the request, inserts the order with status `PENDING` and an `OrderPlaced` event into its outbox in one transaction (see [outbox-and-inbox-patterns](outbox-and-inbox-patterns.md); publishing directly would be a dual write) — and returns immediately with **`202 Accepted`** and the `orderId`, not a final result.
3. A payment service, subscribed to that event, picks it up later and independently, calls the payment gateway, and eventually publishes `PaymentSucceeded` or `PaymentFailed`.
4. The order service consumes that event and updates the order's status in the database.

![Async order/payment confirmation flow: app to order service to broker to payment service, result flowing back via a notification channel](images/async-transaction-confirmation.png)

The original HTTP request only ever got an acknowledgment ("received, here's your order ID"), not the outcome — the outcome is decided downstream, on its own timeline. That's the trade-off of event-driven systems: scalability and resilience, in exchange for the caller no longer knowing the result synchronously.

(What if `PaymentFailed` happens after the order was already created? See [saga-pattern-compensating-transactions](saga-pattern-compensating-transactions.md) for how the backend stays consistent when a later step fails after an earlier one already committed.)

### The HTTP shape of "accepted, not done"

HTTP has a standard form for this. `202 Accepted` means "received, processing not finished", and the response points at a **status resource** the client can check:

```http
POST /orders HTTP/1.1
Idempotency-Key: 7f3c9a2e-5b1d-4e8a-9c6f-2d4b8e1a0c37
Content-Type: application/json

{ "items": [ { "sku": "BOOK-1", "qty": 1 } ] }
```

```http
HTTP/1.1 202 Accepted
Location: /orders/42
Retry-After: 2
Content-Type: application/json

{ "orderId": 42, "status": "PENDING" }
```

`GET /orders/42` then returns the current status: `PENDING`, `SUCCEEDED` or `FAILED`. **This status resource is the source of truth**; every faster channel below is an optimisation that tells the app *when* to look, or saves it the trip.

The `Idempotency-Key` matters because the submit itself can time out: if the app retries `POST /orders` without one, the user may be charged twice (see [idempotency](idempotency.md)).

## How the loading screen actually resolves

The app has to actively find out the result. Real apps combine more than one of these:

- **Polling** — after getting `orderId`, the app calls `GET /orders/{id}` every couple of seconds (honouring `Retry-After`) until `status` leaves `PENDING`. Simple and self-healing — every request reads the current state, so nothing can be "missed" — but it wastes requests and its latency is bounded by the poll interval.
- **Long polling** — the server holds the `GET` open until the status changes or a timeout hits. Fewer round trips, near-instant answers, and still self-healing, because a fresh request after a disconnect returns the current state.
- **WebSocket / Server-Sent Events (SSE)** — the app opens a persistent connection right after submitting. A notification service subscribes to `PaymentSucceeded`/`PaymentFailed` on the broker and pushes the result down that connection the instant it happens. Fastest, but it only delivers events that happen **while the connection is open**: a result that lands while the app was backgrounded or reconnecting is simply gone, unless the app fetches the current status after every (re)connect. (SSE's `Last-Event-ID` lets the server replay missed events, if it keeps them.)
- **Push notification (FCM/APNs)** — the backend asks Apple or Google to show an OS-level notification. It reaches a user who has left the app, which nothing else can. But it is **best-effort**: it may arrive late, be collapsed with other notifications, be dropped when the device is offline too long, or never be shown because the user disabled notifications. So it tells the user to look; it is never the only record of the outcome.
- **Webhooks** — the same idea for a *server* client: the backend calls a URL the client registered (this is how payment gateways tell *you* about a payment). Webhook senders retry on failure, so the receiving endpoint must be idempotent, and the receiver should still reconcile against the sender's status API for anything it never heard about.

## The race that leaves a spinner forever

A pushed channel delivers only what happens after you subscribe, and fetching only shows what happened before. Done in the wrong order, there's a gap:

| Order on (re)connect | If the result lands in between | Outcome |
|---|---|---|
| Fetch status, then subscribe | Fetch saw `PENDING`; the event fired before the subscription existed | **Missed**: the spinner waits for an event that already happened |
| Subscribe, then fetch status | The subscription catches it, *or* the fetch sees it | **Never missed** — possibly seen twice, so apply results idempotently by `orderId` |

**Subscribe first, then fetch** — on first connect, after every reconnect, and whenever the app returns to the foreground. That one rule turns a fast-but-lossy channel into a fast-and-reliable one.

## The pending state is a first-class UI state

Since there's no guaranteed upper bound on how long the pipeline takes, a well-built app doesn't spin forever. After a client-side timeout (say 15 seconds) it switches to "still processing — we'll notify you", lets the user leave, and resolves the order whenever any channel reports back. The `orderId` is the correlation key, so whichever channel delivers the result — a poll response, a WebSocket message, a push notification, or a fetch on resume — the app knows exactly which in-flight order it belongs to, and a result seen twice changes nothing.

On the server, **an order must not stay `PENDING` forever** either: a reconciliation job finds orders pending longer than expected and asks the payment provider what actually happened (the request may have timed out after the charge went through), then completes or fails them.

## Real-life analogy: the counter-service restaurant

You pay and get a receipt with an order number immediately (**`202 Accepted` with an `orderId`**). The kitchen cooks on its own schedule (**the downstream payment and fulfilment services**). The order screen above the counter always shows the truth (**the status resource, `GET /orders/{id}`**). You can find out the order is ready by:

- glancing up at the screen every minute (**polling**: reliable, a little late, and tiring);
- asking at the counter and being told "wait right here, I'll tell you the moment it's up" (**long polling**);
- holding a buzzer that vibrates the moment it's ready (**WebSocket/SSE push**) — but if you stepped outside and it buzzed while you were out of range (**a disconnected or backgrounded app**), it won't buzz again, so on coming back you check the screen first (**subscribe, then fetch**);
- having a staff member call your name over the speaker so you hear it even across the room (**a push notification**) — usually works, but if you're in the bathroom you'll miss it (**best-effort delivery**), so the screen still matters.

And the manager periodically checks for receipts nobody has served (**the server-side reconciliation of stuck `PENDING` orders**).

## How to decide which channel

| Question | Lean polling / long polling | Real-life example (polling) | Lean WebSocket / SSE | Real-life example (WebSocket/SSE) | Lean push notification | Real-life example (push) |
|---|---|---|---|---|---|---|
| How fast must the user see the result? | Within a few seconds is fine | A bank transfer screen that says "processing" | Instantly, while they watch | A ride-hailing app showing "driver found" | Whenever they next look | A food delivery app telling you the order was accepted |
| Will the user stay on the screen? | Yes, briefly | A checkout confirmation page | Yes, for a while | A live auction or a multiplayer lobby | No: they'll leave the app | An overnight refund that settles hours later |
| How long does processing usually take? | Seconds | A card payment that clears in 2–5 seconds | Seconds to minutes, with progress | A document upload being scanned, with a progress bar | Minutes to days | A KYC check reviewed by a human |
| What infrastructure do you already run? | Plain HTTP only | A small team's REST API behind a CDN | A realtime tier with a pub/sub backplane | A chat product that already runs WebSockets | Device tokens and an APNs/FCM integration | Any mobile app that already sends notifications |
| What if a message is missed? | Can't miss: every poll reads the current state | Polling a payment status until it changes | Must fetch status after every (re)connect | Reconnecting after a tunnel and fetching the ride's state | Must still reconcile on the next app open | Opening the app shows the order status from `GET /orders/42` |

In practice the robust combination for a mobile checkout is: **WebSocket or SSE while the screen is open, push notification once the user leaves, and a status fetch on every (re)connect and app resume** — with polling as the fallback when the realtime channel isn't available. The status resource underneath all of them is what makes the combination correct.

## Key takeaways

- The submit returns **`202 Accepted`** with an `orderId` and a status resource; the outcome arrives later, on the pipeline's timeline.
- **`GET /orders/{id}` is the source of truth.** Every other channel just says "look now" faster.
- Polling and long polling can't miss a result; WebSockets and SSE can, if the result lands while disconnected.
- **Subscribe first, then fetch**, on every connect, reconnect and resume — and apply results idempotently by `orderId`.
- Push notifications reach a user who left the app, but they're best-effort, so reconcile on the next app open.
- Make the submit idempotent, show a first-class pending state with a timeout, and run a server-side job that resolves orders stuck in `PENDING`.

## See also

- [outbox-and-inbox-patterns](outbox-and-inbox-patterns.md) — the mechanism that makes "commit now, finish the rest shortly after" safe rather than lossy.
- [websockets](websockets.md) — the connection, heartbeat and reconnect mechanics behind the realtime channel.
- [idempotency](idempotency.md) — making the submit and the result handling safe to repeat.
- [saga-pattern-compensating-transactions](saga-pattern-compensating-transactions.md) — what the backend does when a later step fails.
- [write-ahead-log](write-ahead-log.md) — the same acknowledge-now-persist-shortly-after trade-off, one layer down, inside the database itself.
