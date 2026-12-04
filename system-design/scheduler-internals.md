# How Schedulers Actually Work (Why They Don't Poll Every Millisecond)

> "All of humanity's problems stem from man's inability to sit quietly in a room alone."
> — Blaise Pascal
>
> *A good scheduler solves exactly that: it sits still until the next deadline instead of busy-checking the clock.*

## The short answer

A naive design — loop forever, check the clock, ask "is it time yet?" — would burn CPU constantly for no reason, since almost every check says "not yet." That naive design (**polling**) does exist historically, but virtually every real scheduler — from the OS kernel up to an app's `@Scheduled` job — replaced it decades ago with a **deadline-based sleep** design instead.

## The actual mechanism: sleep exactly until the next deadline

**Analogy: an alarm clock, not a person staring at a clock.** Watching the clock every second waiting for 7:00 AM (**polling: waking up just to find it isn't time yet**) wears you out for nothing. Instead you set an alarm for exactly 7:00 (**recording the task's absolute next fire time**) and go to sleep (**the thread blocks, using no CPU**). The alarm doesn't check anything repeatedly either; it's armed to ring once, at that instant (**a timed wait that the OS ends at the deadline**). With several alarms set, only the soonest one matters for when you next wake (**the root of a min-heap**), and if someone sets an even earlier alarm while you sleep, they shake you awake so you can re-arm (**a new, earlier task interrupts the wait**).

Most in-process schedulers (Java's `ScheduledThreadPoolExecutor` — which Spring's `@Scheduled` runs on, and which replaced the older `java.util.Timer` — plus JS event-loop timers, which Node keeps in a min-heap in libuv) work like this:

1. Every scheduled task carries a **next fire time** (an absolute timestamp).
2. All pending tasks sit in a **min-heap ordered by that timestamp** — the soonest-due task is always at the root, `O(log n)` to insert/remove.
3. The scheduler's worker thread does **not** loop-and-check. It peeks the earliest deadline, computes `delay = deadline - now`, and **blocks** on a wait/condition-variable for exactly that duration (`Condition.awaitNanos(delay)` inside `ScheduledThreadPoolExecutor`'s delay queue, or the equivalent OS primitive).
4. The thread wakes up in exactly one of two cases: the sleep naturally elapses (task is due), or a *new* task gets scheduled with an earlier deadline than the one currently being waited on — which explicitly signals the waiting thread early.
5. It runs whatever's now due, re-peeks the heap, and sleeps again for the new soonest delay.

Net effect: the CPU does **zero work** between now and the next real deadline — no polling loop, no wasted wake-ups.

## Pseudocode shape

```
minHeap = []   # tasks ordered by nextFireTime

function schedule(task, delay):
    minHeap.insert(task, now() + delay)
    wakeSchedulerThreadIfThisIsSoonerThanCurrentSleep()

function schedulerLoop():
    while true:
        if minHeap.isEmpty():
            sleepUntilWoken()                  # blocks indefinitely, no task pending
        else:
            next = minHeap.peekEarliest()
            delay = next.fireTime - now()
            if delay <= 0:
                run(minHeap.popEarliest().task)
            else:
                sleepFor(delay)                # blocks for exactly `delay`, or wakes early on a new earlier task
```

**Which clock?** Deadlines are measured on a **monotonic** clock (`System.nanoTime()`, `CLOCK_MONOTONIC`), never wall time. Wall time can jump backwards or forwards — an NTP correction, a manual change, a VM resuming — and a timer measured on it would fire early, late, or not at all. Wall time only matters when the *schedule itself* is expressed in it, as with cron.

## When there are *millions* of timers: timer wheels

A min-heap's `O(log n)` per operation is fine for thousands of tasks, but strains with millions of short-lived timers (e.g. an idle timeout on every open socket in a busy server, almost all of which are cancelled before they fire). There's a second cost: `ScheduledThreadPoolExecutor` by default **leaves a cancelled task in the heap until its delay elapses** (`setRemoveOnCancelPolicy(false)`), so a million cancelled 30-second timeouts are a million dead objects for 30 seconds. A **timer wheel** gives `O(1)` insert, cancel and expire instead.

**Analogy: a rotating parking-meter dial.** Picture a dial divided into slots (**a circular array of buckets, one per tick**), with a pointer showing the current slot (**"now"**). A car paying for 5 slots of parking gets a ticket dropped straight into the slot 5 ahead (**insert: bucket = (current + delay / tick) mod size — no comparisons**). The attendant moves the pointer one slot per tick (**the wheel thread advances once per tick**) and only ever looks at the single slot under it, ticketing whatever is there (**expire everything in that bucket**). A car paying for longer than one full turn of the dial gets a note "ignore me for 2 more turns" (**a rounds counter, decremented each lap**), and a car paying at 4:59 for "5 minutes" is checked when the 10:00 slot comes round (**precision is only one tick**).

What that buys and costs:

- **Precision is one tick.** A timer fires up to one tick late. Netty's `HashedWheelTimer` defaults to a 100 ms tick with 512 buckets — perfect for "close this connection if it's idle for 30 s", useless for anything needing millisecond accuracy.
- **Timers beyond one revolution** need either a **rounds** counter per timer (Netty's *hashed* wheel: 512 × 100 ms = 51.2 s per lap) or **hierarchical** wheels, where a coarse wheel (seconds) cascades timers down into a fine one (milliseconds) as they get close, like the hour and minute hands of a clock. Linux and Kafka use hierarchical wheels.
- **A plain wheel ticks even when it's empty**: Netty's worker wakes every tick whether or not anything is due — cheap, but it is a fixed-rate wake-up. Kafka's request purgatory avoids even that by putting only *non-empty* buckets into a `DelayQueue` (a min-heap) and sleeping until the next one: a wheel for the millions of timers, a heap for the handful of buckets.

## The bottom layer: hardware timer interrupts

Even "sleep until deadline" ultimately needs the OS to wake a sleeping thread at the right instant without polling *itself*. Modern CPUs have a programmable hardware timer (APIC timer / TSC-deadline mode on x86) that can be armed to fire a single interrupt at an arbitrary future instant. The kernel finds the single earliest deadline across every sleeping thread in the whole system and programs the hardware for exactly that point — the **tickless kernel** design (Linux's dynamic ticks, `NO_HZ`, since 2.6.21 in 2007). Older kernels used a fixed periodic tick (a hardware interrupt every 4–10 ms, 100–250 Hz) where the OS genuinely *did* wake up on a schedule and check "did anything become due" — closer to the polling model — but that wastes power and CPU when nothing's due, which is exactly why it was replaced. (Kernel timers still use the coarse-precision trick: the kernel adds **timer slack**, by default 50 µs for ordinary threads, so nearby wake-ups can be merged into one interrupt.)

## Tying it back to Spring

`@Scheduled`'s `TaskScheduler` doesn't evaluate a cron expression every second to ask "does now match?" It computes the **single next fire time** from the cron expression once, schedules exactly there via the delay-queue executor described above, and only recomputes the next time after that run completes.

Two consequences worth knowing:

- **Cron is wall-clock time, so daylight-saving changes matter.** A job at `0 30 2 * * *` in a zone that springs forward from 2:00 to 3:00 has no 2:30 that night, and in the autumn 2:30 happens twice. Spring's `CronExpression` skips the missing time and doesn't run twice in the repeated hour, but other cron implementations differ. Pin the zone (`@Scheduled(cron = …, zone = "UTC")`) when the exact hour matters.
- **Every instance runs it.** `@Scheduled` is in-process: with three replicas of a service, the nightly job runs three times. Running it once needs a lock — a database row lock or ShedLock, or leader election (see [zookeeper-distributed-coordination](zookeeper-distributed-coordination.md) and the claiming section of [distributed-transactions](distributed-transactions.md)) — or a dedicated scheduler service.

## How to decide which mechanism

| Question | Lean min-heap | Real-life example (heap) | Lean timer wheel | Real-life example (wheel) | Lean fixed tick (polling) | Real-life example (tick) |
|---|---|---|---|---|---|---|
| How many timers are pending at once? | Hundreds to thousands | An app's dozen `@Scheduled` jobs plus some retry delays | Hundreds of thousands to millions | An idle timeout on each of 500,000 open connections | Few, and simplicity matters more than efficiency | A cron daemon checking its table once a minute |
| How precise must each timer be? | Exact: fire at the deadline | A rate limiter refilling at a precise instant | Within a tick is fine | Closing connections idle for "about 30 s" | Within the tick is fine | A once-a-minute housekeeping job |
| Are most timers cancelled before they fire? | No: most fire | Scheduled reports that always run | Yes: cheap O(1) cancel matters | Request timeouts cancelled when the response arrives | Doesn't matter: each tick rescans everything anyway | A game loop that re-checks every pending effect each frame |
| Can a thread afford to wake regularly when idle? | No: sleep until the next deadline | A laptop process that should stay idle for battery | Yes, one cheap wake per tick | A busy network server that's awake anyway | Yes: it's the design | A game or simulation loop that runs every frame regardless |

**Default:** a min-heap delay queue (what your language's scheduler already is). Reach for a timer wheel when you have very many short, mostly-cancelled timeouts and a tick of imprecision is fine. Use a fixed tick only when the work happens every tick anyway.

## Key takeaways

- A good scheduler **sleeps until the next deadline**: a min-heap of fire times, a timed wait on the soonest, and an early wake-up when an earlier task arrives.
- Deadlines run on a **monotonic clock**; wall-clock time is only for schedules expressed in it, like cron.
- A **timer wheel** trades precision (one tick) for `O(1)` insert, cancel and expire, which wins with millions of mostly-cancelled timeouts. Rounds or hierarchical wheels handle timers beyond one revolution.
- Underneath, a **tickless kernel** arms the hardware timer for the single earliest deadline in the whole system.
- `@Scheduled` computes the next fire time once per run, follows the wall clock (mind daylight saving), and runs on **every** instance unless you add a lock or leader election.

## See also

- [spring-execution-contexts-and-hooks](../spring-boot/spring-execution-contexts-and-hooks.md) — `@Scheduled` and `@Async` among Spring's other execution hooks.
- [zookeeper-distributed-coordination](zookeeper-distributed-coordination.md) — leader election, so only one instance runs a scheduled job.
- [distributed-transactions](distributed-transactions.md) — claiming work with row locks and leases, the other way to run a job once.
- [thundering-herd-problem](thundering-herd-problem.md) — why many timers set to the same instant (every cache entry expiring at :00) need jitter.
