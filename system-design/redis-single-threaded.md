# How Redis Works, Why It's Called Single-Threaded, and Common Use Cases

> "Concurrency is not parallelism."
> — Rob Pike
>
> *Redis serves thousands of clients concurrently on exactly one core — the clearest demonstration of the difference.*

## How Redis works

Redis is an in-memory key-value data store. It keeps the entire dataset in RAM, which is why reads/writes are extremely fast (microsecond-level) compared to disk-backed databases like MySQL/MongoDB.

- **Data structures, not just strings**: values can be strings, hashes, lists, sets, sorted sets, etc. — used for caching, session storage, leaderboards, rate limiting, pub/sub messaging. As a cache, Redis is typically the "distributed cache" layer in [caching-fundamentals.md](caching-fundamentals.md); a hot key expiring under heavy concurrent traffic can trigger a [thundering herd / cache stampede](thundering-herd-problem.md) against the database it was protecting.
- **Persistence is optional but available**: Redis can snapshot to disk (RDB) or append every write to a log (AOF) so data survives a restart, even though the hot path for serving requests is all RAM. See [redis-persistence-rdb-vs-aof.md](redis-persistence-rdb-vs-aof.md) for details.
- **Client-server model**: clients open a TCP connection and send commands (`GET`, `SET`, `LPUSH`, etc.); Redis processes them and replies.

## Why it's called "single-threaded"

Redis's core command execution — the part that actually reads/writes data — runs on a single thread, in an event loop: it waits for any client socket to have a request ready, runs that command to completion, queues the reply, and moves on to the next. This is a deliberate design choice:

1. **No locks needed** — only one thread touches the data at a time, so two commands never run at the same moment and no command ever sees another one half-done. No locks/mutexes are needed inside Redis.
2. **Commands are atomic by default** — e.g. `INCR counter` is guaranteed atomic since commands execute one at a time with no concurrent access.
3. **CPU usually isn't the bottleneck** — operations are simple (hash lookups, list pushes) and RAM access is already fast; the real bottleneck is typically network I/O (waiting on clients), not CPU computation. A single thread can still deliver very high throughput.
4. **Avoids context-switching/cache-invalidation overhead** — multiple threads fighting over shared memory would add synchronization costs that a single thread sidesteps entirely.

### Nuance: not *entirely* single-threaded anymore

Since Redis 6+, reading data off the network socket and writing responses back (I/O threading) can be parallelized across threads. It's opt-in (the `io-threads` setting; the default is one thread, i.e. off). But the actual command execution against the data structures remains single-threaded. So "single-threaded" specifically describes **the part that touches the data**, not the whole process. Redis has also long used a few background threads for slow housekeeping that never touches live data: fsyncing the AOF, closing files, and freeing large values deleted with `UNLINK` or `FLUSHALL ASYNC`.

This splits into two separate jobs per request:

1. **Network I/O** — accepting the connection, reading raw bytes off the socket, parsing them into a command, and later writing the response bytes back. This part *can* run on multiple threads since Redis 6.
2. **Command execution against the data structures** — actually looking up the key in Redis's internal hash table/list/set/etc., reading or mutating it, and producing the result. This part always runs on exactly one thread, one command at a time.

Example: if 4 clients send `GET a`, `GET b`, `SET c 1`, `INCR d` at nearly the same instant, 4 I/O threads can read/parse all 4 requests off their sockets in parallel — but none of those commands can actually run against the dataset at the same instant. The single execution thread still picks them up one at a time (e.g. `GET a`, then `GET b`, then `SET c 1`, then `INCR d`) before moving to the next. Requests arrive and get parsed in parallel, but the "touch the data" step stays serialized — which is exactly what preserves the no-locks-needed, atomic-by-default guarantees above. If execution itself were multi-threaded, two threads could try to mutate the same key at once and Redis would need locks again.

### Example: why `INCR` specifically is atomic

`INCR` bundles "read current value → add 1 → write back" into a single command that runs start-to-finish on the single thread with no interruption. Two clients calling `INCR counter` never interleave:

```
Client A: INCR counter   → Redis internally does read(5)+1=6, write(6), returns 6 — one command
Client B: INCR counter   → Redis internally does read(6)+1=7, write(7), returns 7 — one command
```

Compare this to replicating the same logic manually with separate `GET`/`SET` commands from application code — that's NOT atomic, because the two round-trips can interleave:

```
Client A: GET counter        → returns 5
Client B: GET counter        → returns 5   (before A's write happens)
Client A: SET counter 6      → writes 6
Client B: SET counter 6      → writes 6   (overwrites A's increment — one increment lost)
```

Both clients meant to increment once each (5 → 7), but the final value ends up 6, not 7. Each command was atomic on its own; the race is in the gap *between* them, where the client is computing 5 + 1 in application code while the other client's commands run. Single-threading makes every command atomic, not every sequence of commands.

### Making several commands atomic: MULTI/EXEC, WATCH, or Lua

When no single built-in command does what you need, there are two ways to make a group of commands atomic:

- **`MULTI` … `EXEC` (a transaction)** — after `MULTI`, Redis queues each command instead of running it; `EXEC` then runs the whole queue back-to-back, with no other client's command in between. The catch: a queued command returns `QUEUED`, not its value, so a later command can't use an earlier one's result. That makes plain `MULTI`/`EXEC` right for commands that don't depend on each other (`INCR` a counter *and* `EXPIRE` it, together), but useless for the `GET`-then-`SET` pattern above: doing the `GET` before `MULTI` still leaves the gap.
- **`WATCH` + `MULTI`/`EXEC` (optimistic locking)** — `WATCH counter` before the `GET`; if any other client changes `counter` before your `EXEC`, the `EXEC` aborts (returns nil) and you retry from the `GET`. Correct, but every conflict costs a retry, so it degrades under heavy contention on the same key.
- **A Lua script (`EVAL`, or a Redis 7 function)** — the script runs on the execution thread as one unit: it can read a value, decide, and write, and nothing else runs until it finishes. No retries; the cost is that a slow script blocks every other client (see the next section).

```
# WATCH: read, then a transaction that aborts if the key changed underneath
WATCH counter
GET counter                 → 5
MULTI
SET counter 6               → QUEUED
EXEC                        → nil if another client changed counter since WATCH (retry), else OK

# Lua: read-decide-write in one atomic step
EVAL "local v = tonumber(redis.call('GET', KEYS[1]) or '0')
      if v > 0 then return redis.call('DECR', KEYS[1]) end
      return -1" 1 stock:sku42
```

Neither one rolls back: if a command inside `EXEC` fails at runtime (e.g. `INCR` on a non-number), the others still run; a Lua script that errors keeps the writes it already made. "Atomic" here means *no other command interleaves*, not all-or-nothing.

### How to decide: one command, MULTI/EXEC, or Lua?

| Question | One built-in command | Real-life example (command) | `MULTI`/`EXEC` (+ `WATCH` if it reads) | Real-life example (`MULTI`) | Lua script | Real-life example (Lua) |
|---|---|---|---|---|---|---|
| Does a built-in command already do the whole thing? | Yes: use it, atomic for free | A page-view counter with `INCR`; a lock with `SET lock:job token NX EX 10` | No: it takes several commands | Bump a counter *and* set its expiry | No: it takes several commands, with logic between them | Release a lock only if it still holds your token |
| Does a later step need an earlier step's result? | Nothing to read back | `HINCRBY cart:42 sku7 1` to bump a quantity | No for plain `MULTI`; yes with `WATCH`, reading before `MULTI` and retrying on conflict | `MULTI; INCR rate:user42; EXPIRE rate:user42 60; EXEC`, so a crash between them can't leave a counter that never expires | Yes: read, decide and write inside the script | "Decrement stock only if it's above zero" for a flash sale |
| How contended are the keys? | Doesn't matter | A global counter hit by every request | Low: each conflict under `WATCH` is a retry | One user's profile JSON, which rarely has two writers at once | High is fine: no retries | Thousands of buyers decrementing the same item's stock in one second |
| How much work runs while everyone else waits? | One command's worth | `ZADD leaderboard 980 player7` | The queued commands, back-to-back | Moving a job between two lists plus a status update | The whole script, so keep it short (no loops over big collections) | A token-bucket rate limiter: a handful of reads and writes |

## The catch: one slow command blocks everyone

The same single thread that makes every command atomic also means **only one command runs at a time, for everyone**. A command that takes 300 ms to run stalls every other client for those 300 ms: their requests sit read and parsed, waiting for the thread. This is head-of-line blocking, and it's the most common way a healthy Redis suddenly shows latency spikes.

The usual culprits are commands whose cost grows with the data, `O(N)`:

- **`KEYS *`** — walks every key in the database. Fine on a laptop with 100 keys; on a production instance with millions it blocks for tens to hundreds of milliseconds (the Redis docs put it at about 40 ms per million keys on an entry-level laptop), and longer on bigger keyspaces. Use **`SCAN`** instead: it walks the keyspace a small batch per call (a cursor plus `COUNT`), so other clients' commands run between batches.
- **Reading a whole big collection** — `HGETALL`, `SMEMBERS`, `LRANGE list 0 -1` on a collection with millions of elements. Use `HSCAN`/`SSCAN`/`ZSCAN`, or read a bounded range.
- **Deleting a huge key** — `DEL` on a hash with millions of fields frees all that memory on the main thread. `UNLINK` removes the key immediately and frees the memory on a background thread.
- **Long Lua scripts** — the script holds the thread for its whole run. Past `busy-reply-threshold` (5 s by default) Redis starts answering other clients with `BUSY` errors until the script is killed (`SCRIPT KILL`) or finishes.

To find them, `SLOWLOG GET` lists recent commands that ran longer than `slowlog-log-slower-than` (10 ms by default). The time counted is execution only, so a client that waited 300 ms behind someone else's `KEYS *` doesn't appear in the slowlog itself; only the `KEYS *` does.

## Analogy

A shop with a single cashier (**the execution thread**) at one till (**the dataset**). Customers queue up (**clients' requests**), and the cashier serves exactly one at a time, start to finish (**one command at a time**), so two cashiers never grab the same till at once (**no locks needed**) and no sale is ever half-rung when the next begins (**each command is atomic**). The sales are quick (**in-memory operations**), so one cashier keeps a long queue moving (**high throughput on one core**). Helpers can bag items and count out change in parallel (**Redis 6 I/O threads reading requests and writing replies**), but only the cashier rings anything up (**execution stays single-threaded**). A customer who asks the cashier to count every item in the stockroom (**`KEYS *`**) holds up everyone behind them (**head-of-line blocking**); the fix is counting one shelf per visit and rejoining the queue (**`SCAN`**). And a customer who checks the price, walks off to fetch cash, and comes back (**`GET`, compute in the app, then `SET`**) can be beaten to the last item by someone served in between (**the lost update**).

## Use cases beyond caching

Redis is usually introduced as "just a cache," but its data structures and speed make it useful for much more:

1. **Session storage** — store login/cart state externally so any server in a load-balanced cluster can read the same session (avoids "sticky sessions").
2. **Rate limiting / throttling** — `INCR` + `EXPIRE` on a key like `rate_limit:user123` counts requests per time window atomically, no separate counter service needed. Wrap the pair in `MULTI`/`EXEC` (or a Lua script), so a crash between the two can't leave a counter with no expiry.
3. **Leaderboards / ranking** — the sorted set (`ZSET`) keeps members ordered by score automatically; `ZADD`/`ZREVRANGE` gives top-N without manual sorting.
4. **Pub/Sub messaging** — `PUBLISH`/`SUBSCRIBE` channels deliver messages to subscribers instantly; used for lightweight real-time features (chat notifications, live updates). Delivery is fire-and-forget: a subscriber that's disconnected when a message is published never gets it (Redis Streams keep messages for later).
5. **Distributed locks** — `SET key value NX EX 10` is atomic set-if-not-exists-with-expiry, letting multiple app instances coordinate on a single Redis (e.g. ensure only one server runs a scheduled job at a time). Release it only if the value is still yours (a small Lua script), so you don't delete a lock that expired and was taken by someone else. "Redlock" is the separate multi-node algorithm built on this, taking the lock on a majority of independent Redis instances.
6. **Message/task queues** — `LPUSH`/`BRPOP` (list push / blocking pop) act as a simple job queue; simpler than RabbitMQ/Kafka for lightweight background job processing.
7. **Real-time analytics / counters** — view counts, like counts, or unique-visitor counts (via `HyperLogLog`, a probabilistic set for approximate unique counts) are cheap in Redis vs. repeated `COUNT DISTINCT` queries on SQL.
8. **Geospatial queries** — built-in geo commands (`GEOADD`, `GEOSEARCH`) store coordinates and answer "find all points within X km" (e.g. nearby drivers/restaurants).

**Why caching dominates in practice**: most apps already have a source-of-truth database (MySQL/Mongo), and the cheapest win is putting Redis in front of slow, repeated reads. The other use cases require making Redis the primary store for that data, which is a bigger architectural commitment — so teams reach for it there less often, even though Redis is fully capable.

## See also

- [consistent-hashing](consistent-hashing.md) — Redis Cluster uses 16384 fixed hash slots rather than a hash ring; that note covers the difference and when each approach wins. A `MULTI`/`EXEC` or Lua script in Redis Cluster can only touch keys in one slot, which is what hash tags (`{user42}:cart`, `{user42}:views`) are for.
