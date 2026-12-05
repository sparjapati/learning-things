# HTTP/HTTPS Connections and Tomcat's Threading Model

> "Threads are for people who can't program state machines."
> — Alan Cox
>
> *Deliberately overstated — but it is exactly why a couple of poller threads can watch thousands of sockets.*

When a browser talks to a Spring Boot app over HTTPS, several independent layers are involved, each with its own responsibility:

```
Browser
  │
TCP            ← reliable byte stream between two machines
  │
TLS            ← encryption on top of that stream
  │
HTTP/1.1 or HTTP/2   ← request/response semantics
  │
Tomcat       ← watches sockets, reads bytes, parses HTTP, runs the servlet (Netty, used by WebFlux, is a different model)
  │
Spring Boot    ← your controllers, services, repositories
```

The single most useful idea in this whole note: **connections and threads are separate resources.** A server can hold tens of thousands of open connections while only a hundred threads run application code.

This note covers everything *below* the first step of [spring-request-lifecycle](spring-request-lifecycle.md) ("Client → Tomcat") — how the bytes get to Tomcat and which thread ends up running your controller.

![Connections, epoll, poller threads and the worker pool](images/http-connections-and-tomcat-threading-eraser.png)

## 1. Does every HTTPS request do a TCP + TLS handshake?

No. Browsers reuse connections — this is **keep-alive** (persistent connections).

**First request on a new connection:**

```
TCP handshake (SYN / SYN-ACK / ACK)
  → TLS handshake (certificate, key exchange)
    → GET /summary
```

**Every subsequent request on that same connection:**

```
GET /list
GET /profile
GET /notifications
```

No handshake at all. The handshakes are paid **once per connection**, not once per request — which matters, because a TLS handshake costs an extra network round trip (or two) plus asymmetric crypto.

The connection stays open until either side closes it (idle timeout, `Connection: close`, or the server sending `FIN`). If the server closed an idle connection, the *next* request pays for a fresh TCP + TLS handshake.

## 2. HTTP/1.1 vs HTTP/2

This section is the short version, aimed at what it means for Tomcat. For the full protocol evolution — HTTP/1.0's per-request handshake, what 1.1 added beyond keep-alive, HPACK, and HTTP/3 — see [http-protocol-versions](../system-design/http-protocol-versions.md).

### HTTP/1.1: one request at a time per connection

A single HTTP/1.1 connection processes one request/response at a time. The next request can't start until the previous response has been written (**head-of-line blocking**):

```
GET /summary → (wait for full response) → GET /list → (wait) → GET /profile
```

Browsers work around this by opening **6 or so parallel TCP connections** per host — each with its own handshake, its own congestion window, its own memory on the server.

### HTTP/2: many streams on one connection

HTTP/2 needs only **one** TCP connection. Inside it, each request/response pair is a logically independent **stream**:

```
TCP connection
 ├── Stream 1  → GET /summary
 ├── Stream 3  → GET /list
 ├── Stream 5  → GET /profile
 └── Stream 7  → GET /notifications
```

### What multiplexing actually is

HTTP/2 chops every request and response into small **frames**, each tagged with its stream ID. Frames from different streams are interleaved on the wire:

```
Frame(stream 1) Frame(stream 3) Frame(stream 1) Frame(stream 5) Frame(stream 3) …
```

The receiver demultiplexes them back into per-stream buffers and reassembles each one:

```
Stream 1 buffer → GET /summary   (complete)
Stream 3 buffer → GET /list      (complete)
Stream 5 buffer → GET /filter    (still arriving)
```

So multiple requests are genuinely in flight over one connection at the same time, and a slow response no longer blocks the ones behind it.

### Real-life analogy

HTTP/1.1 is a single-lane road where a slow truck holds up everyone behind it, so you build six parallel roads. HTTP/2 is one road with lane markings and numbered packages: many deliveries share the road, each package labelled with which order it belongs to, and the sorting happens at the destination.

### Decision checklist: HTTP/1.1 or HTTP/2 (and where to terminate it)?

| Question | HTTP/1.1 | Real-life example (HTTP/1.1) | HTTP/2 | Real-life example (HTTP/2) |
|---|---|---|---|---|
| Does one page issue **many small requests** to the same host? | Poor fit — head-of-line blocking, 6-connection ceiling | A legacy internal admin page loading 80 icons over HTTP/1.1 is visibly slow to finish | Strong fit — multiplexed over one connection | A modern SPA dashboard firing 30 parallel API calls on load |
| Is this a **server-to-server** call with low concurrency per peer? | Fine — a plain keep-alive pool is simpler to reason about and debug | A backend service calling a payment gateway a few times per second over a JDBC-style connection pool | Little benefit, extra complexity | N/A |
| Do you need to **read the traffic with basic tooling** (curl/tcpdump/proxies)? | Yes — plaintext, line-based, trivially readable | Debugging a webhook by `tcpdump`-ing the raw HTTP/1.1 request | Harder — binary framing, needs HTTP/2-aware tooling | Inspecting gRPC traffic requires Wireshark's HTTP/2 dissector |
| Is the client a **browser over the public internet**? | Extra handshakes and connections per user | An older site on HTTP/1.1 pays 6 TLS handshakes per visitor | Yes — one connection, one handshake, header compression | Google, Cloudflare-fronted sites serve browsers over HTTP/2/HTTP/3 |
| Is there a **reverse proxy / load balancer** in front? | N/A | N/A | Terminate HTTP/2 at the proxy, speak HTTP/1.1 to the app | NGINX serves HTTP/2 to browsers and proxies HTTP/1.1 to Spring Boot — the default production setup |
| Are you using **gRPC**? | Not supported | N/A | Required — gRPC is defined on top of HTTP/2 | Any gRPC service, by specification |

The practical default: **let a reverse proxy or load balancer handle HTTP/2 with browsers, and let Spring Boot speak HTTP/1.1 keep-alive behind it.** Enabling HTTP/2 directly in Spring Boot (`server.http2.enabled=true`) is mainly worth it when clients hit the app directly. See [reverse-proxy-protocol-termination](../system-design/reverse-proxy-protocol-termination.md) for why that split is the right default, when to run HTTP/2 end to end instead, and the `X-Forwarded-*`/keep-alive gotchas it introduces.

## 3. Does one socket own one thread?

**No.** This is the most common misconception. Sockets do not own threads.

Tomcat's NIO connector has three distinct roles:

| Role | Count | Job |
|---|---|---|
| **Acceptor** | 1 per connector | Calls `accept()` — turns an incoming connection into a socket and registers it with a poller |
| **Poller threads** | A handful (1 or 2 by default, depending on the Tomcat version and CPU count) | Watch *thousands* of registered sockets via `epoll`; do **no** reading or parsing, only notice which sockets are ready and hand them to the worker pool |
| **Worker threads** | `server.tomcat.threads.max` (default 200) | Read the ready socket's bytes, parse HTTP, then run the servlet — `DispatcherServlet` → controller → service → repository |

```
Poller thread ──watches──> Socket A, Socket B, Socket C, … Socket N
```

One poller thread monitoring 10,000 sockets is completely normal.

### How `epoll` makes that possible

The poller doesn't loop over every socket asking "any data yet?". It does **not** do this:

```kotlin
for (s in allSockets) { if (s.hasData()) read(s) }   // NOT what happens
```

Instead it registers interest with the kernel — conceptually *"notify me when socket #57 has data"* — and then blocks:

```
epoll_wait()   ← consumes zero CPU while nothing is happening
```

When packets arrive, the kernel wakes the thread and returns **only the sockets that are ready**. Cost scales with *active* sockets, not *registered* ones. That's the whole trick behind "a few threads, thousands of connections."

`epoll` is the Linux name; macOS and BSD use `kqueue`, Windows uses IOCP-style APIs. Java hides all of them behind `java.nio.channels.Selector`, which is what Tomcat's NIO connector uses.

### Real-life analogy: the call centre

- **Phone lines** = TCP connections. You can have 10,000 lines installed.
- **The switchboard light panel** = `epoll`. Nobody stares at each line; a light comes on when someone actually speaks.
- **The receptionist watching the panel** = poller thread. One person can watch a huge panel, because they only react to lit lights, and all they do is transfer the call to a free agent.
- **The agents who handle the call** = worker threads. An agent picks up, listens to what the caller says (**reading and parsing the request**), does the real work, and hangs up. You have far fewer agents than lines.

10,000 installed phone lines don't require 10,000 agents — only the ones with someone actually talking do.

## 4. What each thread type does

**Poller threads — readiness only:**

```
epoll_wait() → socket #57 is readable → wrap it in a SocketProcessor
             → submit it to the worker pool → back to epoll_wait()
```

They never read the request, never parse it and never run business logic. In Tomcat's NIO connector the bytes are read by the worker that picks the socket up.

**Worker threads — reading, parsing and your code:**

```
Worker thread → read bytes → parse HTTP (or HTTP/2 frames) → build HttpServletRequest
              → DispatcherServlet → Controller → Service → Repository → response
```

Then the worker hands the socket back to a poller and returns to the pool, while the connection stays open (keep-alive). For HTTP/2, the worker also demultiplexes the frames, and **HTTP/2 does not create a thread per stream**: each stream becomes a worker-pool task only once it forms a complete request.

**Two details that decide who holds a worker:**

- **Incomplete request headers don't hold one.** If a client has sent half a request line, Tomcat parks the socket back with the poller until more bytes arrive, so a trickle of header bytes (Slowloris style) costs a socket, not a thread.
- **A slow request body does.** Once the servlet is running, `request.inputStream.read()` blocks, so a slow upload holds its worker until the body is in. Likewise a handler waiting on a slow database holds its worker.

## 5. Idle connections consume no worker threads

```
10,000 open connections, all idle   →   worker threads in use: 0
```

An idle connection costs a file descriptor, kernel socket buffers, and a little Tomcat bookkeeping — **not** a thread from `server.tomcat.threads.max`. A worker thread is taken only when the socket has data to process, and released as soon as the response is written, with the socket handed back to a poller.

Idle connections are not free forever: Tomcat closes one after `server.tomcat.keep-alive-timeout` (which falls back to `server.tomcat.connection-timeout`; check your version's default, the embedded value is not the 20 s of the stock `server.xml`), or after `maxKeepAliveRequests` requests on it (Tomcat's default is 100), at which point the next request pays a new handshake.

Conversely:

```
100 idle connections   →  0 worker threads
100 of them send a request at once  →  up to 100 worker threads busy
```

## 6. Overload: why latency explodes

Spring Boot 3's defaults (Tomcat 10.1, NIO connector):

| Property | Default | What it bounds |
|---|---|---|
| `server.tomcat.threads.max` | 200 | Worker threads: concurrent application work. The pool starts at `threads.min-spare` (10) and grows toward the max |
| `server.tomcat.max-connections` | 8192 | Sockets Tomcat keeps open (accepted and watched by pollers). Past it, the acceptor stops calling `accept()` |
| `server.tomcat.accept-count` | 100 | The OS backlog (`listen()` queue) of connections waiting to be accepted once `max-connections` is reached. When it is full too, new connections are refused or time out |

Between the sockets and the workers sits one more queue: the worker pool's **task queue**, which is effectively unbounded. A request that finds all workers busy simply waits there, and nothing is refused. That is why overload shows up as latency, not errors.

```properties
server.tomcat.threads.max=100      # worker threads — NOT poller threads
server.tomcat.max-connections=10000 # sockets Tomcat will keep open
server.tomcat.accept-count=100      # OS-level backlog once max-connections is hit
```

Now suppose 10,000 clients all send a request at the same moment, and each request takes 100 ms:

```
100 requests running   ·   9,900 queued
```

They drain in batches of 100, each batch taking ~100 ms. The last request waits ~99 batches ≈ **9.9 seconds** before it even starts.

```
Total response time = queue wait + processing time
```

Under overload, almost all of the latency is **queue wait**, not processing. This is why p99 latency collapses long before CPU saturates — and why the fix is usually "make requests shorter / add capacity / shed load", not "raise the thread count", since more threads on the same CPU just means more context switching.

When the *workers* are the bottleneck, requests queue in the pool and latency grows. When the *sockets* are, new connections wait in the backlog and then are refused. Two separate failure modes, two separate limits.

### Two independent limits

| Resource | Bounded by |
|---|---|
| Connections (sockets) | OS file descriptor limit (`ulimit -n`), kernel memory, `server.tomcat.max-connections` |
| Concurrent application work | `server.tomcat.threads.max` (platform threads), or the next scarce resource such as the database pool (virtual threads) |

`10,000 open connections` + `100 active worker threads` is a perfectly healthy state, not a misconfiguration.

## 7. Virtual threads: the worker pool stops being the limit

Since Spring Boot 3.2 on JDK 21+, `spring.threads.virtual.enabled=true` makes Tomcat run each request on a **new virtual thread** instead of a pooled platform thread. The acceptor and pollers are unchanged; only the "worker" role changes:

```kotlin
// Platform workers: a fixed pool, a queue when it is busy
val workers = ThreadPoolExecutor(10, 200, ...)        // threads.min-spare .. threads.max

// Virtual threads: one cheap thread per request, no pool to exhaust
val perRequest = Executors.newVirtualThreadPerTaskExecutor()
```

A virtual thread that blocks (on a database call, an HTTP client, `sleep`) is unmounted from its carrier thread, so thousands of blocked requests cost memory, not OS threads. Consequences worth knowing:

- **`threads.max` no longer limits request concurrency.** `max-connections` and `accept-count` still apply, since they are about sockets.
- **The queue moves to whatever is scarce next.** Raising concurrency from 200 to 10,000 in-flight requests just sends 10,000 callers to a HikariCP pool of 10 (its default), a rate-limited API or a single lock. Size and bound those, or you have moved the queue somewhere harder to see.
- **Pinning.** On JDK 21 to 23, a virtual thread that blocks *inside a `synchronized` block* pins its carrier thread, which brings back a small, hidden worker limit. JDK 24 (JEP 491) removes the `synchronized` case.
- **CPU-bound work gains nothing.** Virtual threads help when requests mostly *wait*; if they burn CPU, the cores are the limit either way.

### Decision checklist: platform worker pool or virtual threads?

| Question | Platform thread pool | Real-life example (platform) | Virtual threads | Real-life example (virtual) |
|---|---|---|---|---|
| Do requests mostly **wait** on I/O (DB, other services)? | Works, but needs a big pool to keep waiting requests from queueing | A report endpoint that spends 900 ms of a 1 s request on a slow DB join: 200 workers cap it near 200 req/s | Strong fit: waiting costs almost nothing | An aggregator calling four downstream services per request, thousands in flight |
| Are requests mostly **CPU-bound**? | Fine: a pool near the core count is the right bound | Image resizing or PDF rendering on an 8-core box | No gain: cores are the limit | The same resizing service sees no speed-up from virtual threads |
| Do you need a **hard cap** on concurrent work for protection? | Yes: `threads.max` is a built-in bulkhead | A small service sharing a fragile legacy database that must never see more than ~50 concurrent callers | Add an explicit limit yourself (semaphore, bounded DB pool) | A service where the HikariCP pool size is deliberately the cap |
| Is the code full of **`synchronized` blocks or `ThreadLocal`-heavy libraries** on JDK 21? | Safe and well understood | A legacy app with native drivers that pin | Check for pinning first (JDK 24+ removes the `synchronized` case) | A greenfield service on JDK 24 with modern drivers |
| Are you **blocked by `threads.max`**, with CPU and DB idle? | Raise the pool if the downstream can take it | CPU at 20%, DB at 30%, requests queueing: raise `threads.max` first | The natural fix: concurrency stops being capped | The same service after switching on `spring.threads.virtual.enabled` |

See also: [java-concurrency](../java/java-concurrency.md) for virtual threads themselves.

## 8. Where a reverse proxy fits

```
Browser ──HTTPS/HTTP2──> NGINX ──HTTP/1.1 keep-alive──> Spring Boot
```

NGINX (or an ALB, Envoy, Cloudflare) takes over: TLS termination, HTTP/2 and HTTP/3, keep-alive and idle-connection management, connection pooling to the backend, slow-client buffering. Spring Boot is left to do mostly business logic.

And the connection counts on the two sides are unrelated:

```
10,000 browser connections  →  NGINX  →  ~50 pooled backend connections  →  Spring Boot
```

Because backend connections are reused, Spring Boot never needs one socket per browser. This is also why a slow-client attack (Slowloris) is best absorbed at the proxy.

## 9. Complete flow, end to end

```
Client
 → TCP → TLS → HTTP/2 frames
 → network card → Linux kernel → socket receive buffer
 → epoll marks socket ready
 → poller thread sees the socket is ready and submits it to the worker pool
 → worker thread reads the frames, reassembles the stream, builds HttpServletRequest
 → DispatcherServlet → Controller → Service → Repository
 → response written back through the socket
 → socket handed back to a poller, worker thread returned to pool
 → connection stays open (keep-alive)
```

## Vocabulary that's easy to conflate

| Term | What it actually is |
|---|---|
| **TCP connection** | A reliable byte-stream channel between client and server |
| **Socket** | The endpoint representing one end of that connection — one TCP connection = one socket per side |
| **Stream** (HTTP/2) | One logical request/response inside a connection; many per connection |
| **Frame** (HTTP/2) | The smallest unit on the wire; many frames make one request or response |
| **Poller thread** | Watches sockets with `epoll` and hands ready ones to the worker pool. No reading, no parsing, no business logic |
| **Worker thread** | Reads and parses the request, then runs Spring MVC and your application code |

## Common misconceptions

| ❌ Misconception | ✔ Reality |
|---|---|
| One socket owns one thread | One poller thread manages thousands of sockets via `epoll` |
| An idle connection occupies a Spring thread | Idle connections consume socket resources only |
| HTTP/2 creates one thread per stream | A worker demultiplexes the frames and each complete request runs as one pool task; idle streams hold no thread |
| The poller reads and parses requests | The poller only reports readiness; the worker reads and parses |
| More connections require more threads | Connections and worker threads are independent resources |
| Every HTTPS request does a TLS handshake | Handshakes happen per *connection*, and connections are reused |
| Raising `threads.max` fixes overload | It mostly shifts the bottleneck to CPU/DB and adds context switching |

## Key takeaways

- TCP and TLS handshakes are paid **once per connection**, not per request — keep-alive reuses the connection.
- HTTP/2 multiplexes many independent streams over one TCP connection using interleaved frames, removing HTTP/1.1's head-of-line blocking and the 6-connections-per-host workaround.
- Sockets don't own threads. A few poller threads watch thousands of sockets via `epoll`, which returns only the *ready* ones.
- A worker is taken only when a socket has data, and returned (with the socket handed back to a poller) as soon as the response is written.
- Idle connections cost file descriptors and buffers, never worker threads.
- Under overload, most latency is queue wait, not processing time. The worker queue is unbounded, so overload shows up as latency; refusals come only from the connection limits (`max-connections` 8192, then `accept-count` 100).
- Virtual threads (Boot 3.2+, JDK 21+) remove the worker pool as the limit; the bottleneck moves to the database pool or another downstream.
- A reverse proxy absorbs connection management (TLS, HTTP/2, idle clients) and fans thousands of client connections into a small reused backend pool.

## See also

- [spring-request-lifecycle](spring-request-lifecycle.md) — what happens *after* a worker thread picks up the request: filters, `DispatcherServlet`, interceptors, controller, message converters.
- [java-concurrency](../java/java-concurrency.md) — what those worker threads have to be careful about once they touch shared state, and how virtual threads change the picture.
- [http-protocol-versions](../system-design/http-protocol-versions.md) — HTTP/1.0 vs 1.1 vs 2 vs 3 in depth: what each version changed on the wire and why.
- [reverse-proxy-protocol-termination](../system-design/reverse-proxy-protocol-termination.md) — why HTTP/2 stops at the edge and HTTP/1.1 carries on to the app, and what the app has to configure because of it.
- [spring-execution-contexts-and-hooks](spring-execution-contexts-and-hooks.md) — how `@Async`/`@Scheduled` work on threads outside the Tomcat worker pool.
- [redis-single-threaded](../system-design/redis-single-threaded.md) — the same event-loop-over-many-sockets idea, taken to its extreme with a single thread.
- [latency-percentiles](../system-design/latency-percentiles.md) — why the p99 collapse described above is invisible in mean latency, and how to measure and target it properly.
- [websockets](../system-design/websockets.md) — what happens when connections stop being short-lived entirely, and why the event loop matters even more there.
