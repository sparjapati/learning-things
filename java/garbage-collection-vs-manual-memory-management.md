# Why Java Needs Garbage Collection but C++ Doesn't

> "C makes it easy to shoot yourself in the foot; C++ makes it harder, but when you do, it blows your whole leg off."
> — Bjarne Stroustrup
>
> *Manual memory management is the loaded end of that gun — and the reason Java chose a collector instead.*

See also: [java-memory-management](java-memory-management.md) for *where* things actually live in the JVM — stack vs. heap for local variables, the method area/metaspace, and the string pool — as opposed to this file's focus on *why* reclamation works the way it does.

## The core question

Both languages need memory to be reclaimed once it's no longer needed — otherwise every running program would eventually exhaust RAM. The difference is *who* does the reclaiming and *when*: C++ ties reclamation to a scope ending, decided at compile time; Java ties it to reachability, decided at runtime by a background collector. C++ *could* add a tracing garbage collector (nothing in the language forbids it, and libraries like the Boehm GC exist) — it's a deliberate design choice, not a technical impossibility either way.

## How C++ manages memory

- **Stack allocation, automatic destruction**: a local variable's destructor runs the instant it goes out of scope — deterministic, compiler-inserted, no runtime bookkeeping needed.
- **Heap allocation, two styles**:
  - Raw `new`/`delete` — fully manual. Forget the `delete` and the memory leaks forever; `delete` it twice, or use it after deleting, and behavior is undefined (a classic source of crashes and security vulnerabilities).
  - Smart pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`, standard since C++11) — RAII (Resource Acquisition Is Initialization) applied to heap memory: the smart pointer's own destructor calls `delete` for you the moment it goes out of scope (`unique_ptr`) or the last owner disappears (`shared_ptr`'s reference count hits zero). This is automatic and deterministic, but still not a garbage collector — it's scope/ownership-based, not reachability-based.

```cpp
void process() {
    auto conn = std::make_unique<Connection>(); // heap-allocated
    conn->send(data);
} // conn's destructor runs here, deterministically, closing the connection — no GC involved
```

## How Java manages memory

- Every non-primitive value is conceptually heap-allocated (the JIT's escape analysis can sometimes prove an object never escapes a method and eliminate the allocation by scalar replacement, keeping its fields in registers or on the stack, but that's an optimization, not something the language exposes).
- There is no `delete` keyword — the language deliberately gives you no way to manually free an object.
- Instead, the JVM's garbage collector periodically walks from a set of **GC roots** (local variables on every thread's stack, static fields, JNI references) and marks every object reachable from them. Anything left unmarked is garbage — nothing in the program can possibly reach it anymore — and its memory is reclaimed.
- Modern collectors do much of this work concurrently with the application. **G1** (the default since Java 9) aims for a configurable pause goal, 200 ms by default, and typically lands in the tens of milliseconds; **ZGC** (generational mode, production-ready since Java 21 and the only mode since Java 24) and **Shenandoah** (in OpenJDK builds, not Oracle's) keep pauses under about a millisecond regardless of heap size. The old "GC means unpredictable multi-second freezes" reputation is largely outdated, though a badly sized heap or the wrong collector can still bring it back.

```kotlin
fun process() {
    val conn = Connection() // heap-allocated
    conn.send(data)
} // conn becomes unreachable here, but its memory is reclaimed whenever the GC next runs — not necessarily immediately
```

## Objects move: why an address is never stable in Java

A consequence of tracing GC that's easy to miss: **the JVM relocates live objects, so an object's address changes during its lifetime — even while your program is running.** In C++ an object stays exactly where `new` put it until you `delete` it, which is why raw pointers, references, and iterators into it stay valid. In Java there is no such guarantee, and that difference explains several otherwise-odd properties of the language.

### Why a collector moves objects at all

Reclaiming memory in place (**mark-sweep**) leaves the heap full of holes: total free space may be large while no single hole fits a new array, so you get an `OutOfMemoryError` with plenty of "free" memory. Moving objects fixes that, and buys four more things:

- **Compaction** — survivors are packed together, eliminating fragmentation.
- **Bump-pointer allocation** — with one contiguous free region, allocating is "advance a pointer" (a few instructions in a thread-local TLAB) instead of searching a free list the way `malloc` must.
- **Generational copying** — most objects die young, so young-gen collection *evacuates* the few survivors (Eden → Survivor → Old) and declares the whole region free. Cost scales with what **survives**, not with what was allocated.
- **Locality** — objects allocated together and surviving together end up adjacent, which is friendlier to CPU caches.

### Which collectors move things (all the ones you'd use)

| Collector | Movement |
|---|---|
| **Serial / Parallel** | Copying young generation; mark-sweep-**compact** old generation |
| **G1** | Region-based; every collection is an **evacuation** (copy survivors into fresh regions) |
| **ZGC / Shenandoah** | Relocate objects **concurrently**, while application threads keep running (ZGC is generational by default since Java 23) |
| **CMS** (removed in Java 14) | Non-compacting old gen — its fragmentation problem is precisely why it was replaced |
| **Epsilon** | Never collects, so never moves — a no-op collector for testing |

### How references survive the move

For a **stop-the-world** copy the JVM copies the object, leaves a **forwarding pointer** at the old location, and then fixes up every reference to it — using remembered sets and card tables to find references from regions it didn't collect. When the pause ends, no reference to the old address remains.

**Concurrent** relocation is harder, because your threads may dereference an object while it's being moved, so both designs add a **read barrier** on reference loads:

- **ZGC** uses **coloured pointers** — metadata bits inside the reference itself. Loading a reference whose colour is stale triggers the barrier, which relocates or remaps it and then **self-heals** the field so subsequent loads are free.
- **Shenandoah** uses a **load-reference barrier** (since Java 13; earlier versions used a Brooks forwarding word, an extra header word per object): when a loaded reference points at an object that has been evacuated, the barrier follows the forwarding pointer to the current copy.

Those barriers are the runtime cost you pay for pauses that don't grow with heap size.

### What this means for you

- **You cannot store or persist a reference** — this is the deep reason serialization exists at all (see [java-serialization](java-serialization.md)): an address is meaningless in another process *and* potentially stale in this one.
- **Java has no pointer arithmetic and no `&` operator.** It isn't a syntax choice; a moving collector makes raw addresses unusable as a programming concept.
- **`System.identityHashCode()` is not an address.** HotSpot computes it once and caches it in the object's mark word, precisely so it stays stable when the object moves.
- **Compressed oops** make "address" even more of an abstraction — on heaps under ~32 GB a reference is a 32-bit offset from the heap base, not a machine address.
- **Native code must pin or copy.** JNI hands out opaque *handles*, not raw pointers, and `GetPrimitiveArrayCritical` exists to pin an array (blocking GC) for a short window. Off-heap memory (`ByteBuffer.allocateDirect`, `Unsafe.allocateMemory`, the Foreign Function & Memory API, final in Java 22) is never moved — that's part of why it's used for interop and for large caches.
- **Pause time tracks the live set.** Copying cost is proportional to how much *survives*, which is why a huge heap of short-lived garbage can collect faster than a small heap of long-lived objects.

### The C++ contrast, which is the whole trade-off

C++ objects don't move, so pointers stay valid, interop is trivial, and there are no read barriers — but nothing compacts the heap, so long-running processes fight fragmentation, and custom allocators or arena/pool patterns exist largely to manage it. Java accepts relocation (and barrier overhead, and opaque references) and gets nearly free allocation, no fragmentation, and no dangling pointers in return. **Neither can have both: address stability and automatic compaction are mutually exclusive.**

### Real-life analogy: the library that re-shelves

A library periodically re-shelves its entire collection to close the gaps left by removed books (**compaction after a GC cycle**). A book's contents and title never change (**the object's identity and field values persist**), but its shelf position does (**its address changes**), and the catalogue is rewritten to point at the new slots (**the GC updates every reference**). Your handwritten note saying "shelf 4, slot 12" is now simply wrong (**a cached raw address is stale**) — which is why you always look a book up by title in the catalogue (**by reference through the JVM, never by raw address**).

With a concurrent collector, the re-shelving happens **while readers browse**, so anyone reaching for a book that has already been moved gets handed a redirect slip at the old slot (**ZGC's load barrier / Shenandoah's forwarding pointer**), and the reader's own note is quietly corrected for next time (**self-healing of the reference**).

## The generational heap and choosing a collector

Most objects die young (the **weak generational hypothesis**: a request's temporary strings and DTOs are garbage within milliseconds, while a cache or a connection pool lives for hours). So HotSpot splits the heap by age and collects the young part far more often:

- **Eden**: where `new` allocates (bump-pointer, inside a thread-local TLAB). When Eden fills, a **minor GC** runs.
- **Survivor spaces** (S0/S1): a minor GC copies the live objects out of Eden and the *from* survivor into the empty *to* survivor, incrementing each object's **age**. The two survivors swap roles each time. (G1 uses survivor *regions* rather than two fixed spaces, but the same age-based idea.)
- **Old generation**: an object whose age reaches the **tenuring threshold** (at most 15, and adapted at runtime by default) is **promoted** here. Promotion also happens early if the survivor space overflows (**premature promotion**), which pushes short-lived medium-age objects into old space where they die late.
- A **full GC** (or a G1 mixed/concurrent cycle) collects the old generation. Dead old objects, including ones that still reference young objects, are **floating garbage** until then; HotSpot tracks old-to-young references with a card table so a minor GC need not scan the whole old generation.

Because a minor GC copies only the survivors, its cost scales with the **live young objects**, not with the garbage, so frequent minor GCs stay cheap. The classic tuning trap is a young generation so small that medium-lived objects get promoted, fill the old generation and trigger long full GCs.

### Choosing a collector

| Collector | Idea | Pauses | Throughput | Default / availability |
|---|---|---|---|---|
| **Serial** | One thread, stop-the-world, generational | Grow with live set (single thread) | High on tiny heaps | Chosen on single-CPU or very small machines |
| **Parallel** | Serial's algorithm, many GC threads | Shorter than Serial, still grow with the live set | Highest | Default before Java 9 |
| **G1** | Heap of regions; concurrent marking; evacuates the most-garbage regions within a pause goal | Bounded by a goal (200 ms default) | Slightly below Parallel | Default since Java 9 on server-class machines |
| **ZGC** | Concurrent marking *and* relocation with load barriers | Around 1 ms or less, independent of heap size | Lower, and needs spare heap headroom | Production since Java 15; generational since Java 21 |
| **Shenandoah** | Concurrent evacuation with load-reference barriers | Around 1 ms or less | Lower | OpenJDK builds (not Oracle JDK), production since Java 15 |

### How to decide which collector

| Question | Real-life example (Serial / Parallel) | Real-life example (G1) | Real-life example (ZGC / Shenandoah) |
|---|---|---|---|
| Is raw throughput the goal, with pauses tolerated? | A nightly batch job that crunches a file and exits: total run time is all that counts, so Parallel wins | A web service where throughput matters but a 100 ms hiccup is acceptable | A trading or ad-bidding service where a throughput cut is a fair price for tail latency |
| What pause is acceptable at the 99.9th percentile? | A CLI tool or build step that nobody times to the millisecond | Typical REST APIs with a 200 ms-plus latency budget | A live-video or game server that must not stutter, at about a millisecond |
| How big is the heap? | A 256 MB container or a single-core VM: Serial's low overhead wins | 4 to 32 GB service heaps, the sweet spot | Multi-gigabyte to terabyte heaps, where pauses must not grow with size |
| Can you spend extra CPU and heap headroom? | A tightly packed, memory-limited deployment | A moderately provisioned fleet | A latency-critical tier that is allowed spare cores and memory |
| Do you want to tune at all? | Little to tune: pick it and forget it | The default; start here and measure | Only after measuring that G1 pauses actually hurt |

**Default advice:** keep G1 until measurement shows pause time or throughput is the problem, then change one collector flag at a time.

## Why the difference — design philosophy, not capability

- **Zero-overhead principle**: C++'s guiding rule is "don't pay for what you don't use." A tracing GC requires runtime bookkeeping on *every* object (metadata, write barriers to track reference changes) even for programs that never need it — unacceptable for C++'s target domains (OS kernels, embedded firmware, game engines, real-time audio) where that overhead and pause unpredictability are the whole problem being avoided.
- **Safety and simplicity over control**: Java's designers accepted the overhead of a managed runtime specifically to eliminate an entire class of bugs — dangling pointers, use-after-free, double-free — that plagued C/C++ codebases, in exchange for giving up precise control over *when* memory is freed.
- **Reference cycles**: a tracing GC handles cycles for free — if object A references B and B references A, but nothing external reaches either, both get collected, since reachability (not reference count) is what matters. C++'s `shared_ptr` uses reference counting, which does **not** handle cycles automatically — A and B keep each other's count above zero forever unless one side deliberately uses `weak_ptr` to break the cycle.
- **Non-memory resources**: neither approach lets a language ignore file handles, sockets, or locks — Java's GC timing is intentionally unreliable for this (finalizers are deprecated for removal since Java 18, with `Cleaner` as the last-resort safety net), so Java bolts on `try-with-resources`/`AutoCloseable` (Kotlin: `use { }`) as an opt-in, scope-based mechanism — effectively borrowing C++'s RAII idea for the one category of resource where GC's "eventually, whenever" timing genuinely isn't good enough.

## Deciding between GC and manual/RAII memory management

| Question | Real-life example (GC) | Real-life example (Manual/RAII) |
|---|---|---|
| Do you need deterministic, sub-millisecond-predictable resource release? | A typical e-commerce backend in Java, where an occasional few-millisecond GC pause is invisible against a 200ms average request — not worth the added complexity of manual lifetime tracking | Pacemaker or flight-control firmware in C++, where a GC pause mid-loop could miss a hard real-time deadline — RAII frees resources the instant a scope ends, with zero surprise pauses |
| Is avoiding whole bug classes (use-after-free, double-free) worth more than fine-grained control? | A large enterprise Java codebase with hundreds of contributors, where use-after-free bugs across that many hands would be a security nightmare — GC removes the bug class by construction | A small, tightly-reviewed C++ game engine core, where a handful of senior engineers want exact control over allocation patterns for performance profiling |
| Can the target environment afford a managed runtime's memory/CPU overhead? | A cloud service on commodity servers with gigabytes of RAM, where the JVM's overhead is a rounding error | Firmware on a microcontroller with kilobytes of RAM (an IoT sensor), with no room for a JVM or GC metadata at all |
| Do your data structures form reference cycles that need reclaiming automatically? | A Java UI framework where widgets hold parent/child back-references forming cycles — the tracing collector reclaims them once nothing external points in, no extra code needed | A C++ graph using `shared_ptr` for a similar parent/child structure — must deliberately use `weak_ptr` for the back-reference, or the cycle leaks forever, silently |
| Do you need precise, compiler-enforced cleanup for non-memory resources (files, sockets, locks)? | Java can't rely on GC timing for this — needs `try-with-resources`/`AutoCloseable`, an opt-in mini-RAII bolted on for exactly this reason | A C++ `std::lock_guard`/`std::ifstream` — the destructor releases the lock/closes the file the instant the variable's scope ends, no exceptions |

## Common memory leak patterns in Java

A tracing GC only reclaims what's *unreachable*. Every one of these "leaks" is really the same root cause — something still holds a reference to an object long after the program is logically done with it — the GC is doing its job correctly; the bug is in what the program kept referencing.

- **Static collections that only grow**: a `static` `List`/`Map` used as an ad-hoc cache, with entries added but never removed. The static field is a permanent GC root, so every entry put in stays reachable — and unreclaimed — forever.
  ```kotlin
  object ReportCache {
      val cache = HashMap<String, Report>() // a field of a singleton is a permanent GC root; nothing ever calls remove() — grows without bound
  }
  ```
  Fix: a bounded/evicting cache (an LRU `LinkedHashMap`, Caffeine, etc.) or a `WeakHashMap` if entries should disappear once nothing else references the key.
- **Listeners/callbacks registered but never unregistered**: a long-lived publisher (an event bus, a Swing/Android component, a manually-managed `ApplicationListener` list) holds a list of subscribers. A short-lived object registers itself and is never removed — the long-lived, reachable publisher now keeps that short-lived object (and everything it references) alive indefinitely, well past its intended lifetime.
- **`ThreadLocal` values never `.remove()`d, especially inside a thread pool**: pooled threads (in an `ExecutorService`, a servlet container) are reused indefinitely rather than discarded per task. A `ThreadLocal` value set during one task but never explicitly removed stays attached to that thread object for the thread's entire lifetime — effectively forever, since the pool never lets the thread die. This is exactly the "ambient context doesn't propagate automatically, and doesn't clean up automatically either" problem noted in [spring-execution-contexts-and-hooks](../spring-boot/spring-execution-contexts-and-hooks.md) — the fix there is the same fix here: explicit `.remove()` in a `finally` block once the task completes.
- **Non-static inner classes holding an implicit outer-instance reference**: a non-`static` inner class instance always implicitly holds a reference to its enclosing instance. Hand that inner instance off somewhere long-lived (a callback, a separate thread) and the outer instance — and everything *it* references — leaks too, even though nothing external actually needed it anymore.
  ```java
  // Java-only syntax: in Java a nested class is an inner class by default; Kotlin's default is the safe one
  class ReportGenerator {
      byte[] hugeBuffer = new byte[100_000_000];
      class Callback { void onDone() { /* ... */ } } // implicitly holds `ReportGenerator.this`
  }
  // handing a Callback instance to a long-lived registry keeps the 100MB buffer alive too
  ```
  Fix: make the inner class `static` (it then holds no implicit outer reference) unless it genuinely needs the enclosing instance. In Kotlin a nested class is already static; the leak only appears if you write `inner class`.
- **ClassLoader leaks** (application servers, hot redeploy): if anything outside a webapp's own classloader ends up referencing an object that classloader created — a JDBC driver left registered in the shared `DriverManager`, a `ThreadLocal` on a shared pool thread, a static field in a JDK class — the *entire classloader*, and every class and object it ever loaded, becomes unreclaimable even after the app is undeployed. Repeated redeploys accumulate these until `OutOfMemoryError: Metaspace`. See [java-program-execution](java-program-execution.md)'s "How a ClassLoader actually works" for why a classloader can hold this much reachable state in the first place.
- **(Historical) `String.substring()` before Java 7u6**: before that update, a substring shared the original, full backing character array rather than copying — so holding a tiny substring of a huge string kept the *entire* huge array alive for as long as that substring reference existed. Fixed from Java 7u6 on, where `substring()` copies; worth knowing if you ever encounter code written for older JVMs.

## Real-life analogy

C++ with RAII is like a hotel where your checkout time is written into the booking itself — the moment your stay (scope) ends, housekeeping (the destructor) is called immediately and deterministically, every time, with no ambiguity about when the room gets cleaned. Raw `new`/`delete` is like doing your own laundry and having to remember to switch the machine off yourself — forget, and it runs forever wasting resources (a leak); switch off someone else's mid-cycle and you've broken their load (a dangling pointer/double free).

Java is like living in a large apartment building (**the heap**) with a cleaning service (**the garbage collector**) that periodically walks every room (**an object**), checking "does anyone still hold a key to this room (**is it reachable from a GC root**)?" If no one does, it's cleaned out and reclaimed for a new tenant (**the memory is freed for new allocations**) — you never have to remember to clean up yourself, and even two roommates who only have keys to each other's rooms (a reference cycle) still get evicted once no one *outside* that pair holds a key either. The trade-off: you don't get to choose exactly when the cleaning crew shows up (**GC timing is non-deterministic**).

## Common gotchas

- **"No `delete`" doesn't mean Java can't leak memory** — see "Common memory leak patterns in Java" above. Java's actual equivalent of a leak: not forgetting to free, but forgetting to stop referencing.
- **Modern C++ rarely uses raw `new`/`delete` directly** — idiomatic C++11+ code reaches for smart pointers almost everywhere, making manual memory bugs far less common in practice than the language's reputation suggests.
- **`shared_ptr` cycles leak silently** — unlike Java's tracing GC, reference counting has no way to notice "this cluster of objects is only reachable from itself"; breaking cycles with `weak_ptr` is the programmer's responsibility.
- **GC pause times are not what they used to be** — ZGC and Shenandoah keep pauses around a millisecond or less even on multi-gigabyte heaps, and G1 targets a bounded pause goal (200 ms by default, usually far less); "Java has unpredictable multi-second pauses" is outdated for most current workloads.
