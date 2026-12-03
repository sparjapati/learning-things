# Redis Persistence: RDB vs AOF

> "There are only two kinds of people: those who have lost data, and those who will."
> — sysadmin adage
>
> *RDB and AOF are two different answers to how much you're willing to lose when it happens.*

See also: [redis-single-threaded.md](redis-single-threaded.md) for how Redis works overall (this file expands on the "persistence" point mentioned there), and [caching-fundamentals.md](caching-fundamentals.md) for where Redis fits among the other caching layers.

## Why persistence exists at all

Redis keeps data in RAM for speed, but RAM is volatile — a crash or restart wipes everything unless Redis has saved a copy to disk. RDB and AOF are the two mechanisms for that, and they solve it very differently.

## Real-life analogy

A shop's whiteboard of live stock levels (**the dataset in RAM**) gets wiped if the cleaner comes in (**a crash**). One way to protect it: photograph the whiteboard every twenty minutes (**an RDB snapshot**). Restoring is quick, just copy the latest photo back (**loading `dump.rdb`**), but every change since that photo is gone (**the loss window since the last snapshot**). The other way: a clerk writes every change into a notebook as it happens (**the AOF**), writing it in pen every second (**`appendfsync everysec`**) or the instant it's made (**`always`**). Rebuilding means redoing every line from page one (**replay**), so now and then the clerk copies out just the current totals onto a fresh page (**an AOF rewrite**). The hybrid is a notebook that starts with a photo stuck on the first page, followed by the changes since (**an RDB preamble plus an AOF tail**).

## RDB (Redis Database file) — periodic snapshots

RDB takes a full snapshot of the entire dataset at intervals (e.g., "if at least 100 keys changed in the last 60 seconds, save"), writing it to a single compact binary file (`dump.rdb`).

- **How**: Redis forks a child process; the child writes the dataset *as it was at the moment of the fork* to a temporary file while the parent keeps serving requests, then renames it over `dump.rdb`. A crash mid-snapshot therefore leaves the previous `dump.rdb` intact. The fork uses copy-on-write memory: parent and child share every page until the parent modifies one, so starting a snapshot costs little memory.
- **Pro**: Very fast to restart from (just load one file), and the file is compact — good for backups.
- **Con**: You can lose data since the last snapshot. Example: snapshot every 60s, Redis crashes 45 seconds after the last snapshot → those 45 seconds of writes are lost.
- **Con — copy-on-write is cheap only if few pages change during the snapshot.** Every page the parent writes to while the child is still saving gets copied. A write-heavy instance that touches most of its pages during a long snapshot can briefly need close to **double** its memory — the classic way a Redis box with no headroom gets OOM-killed during `BGSAVE`. The `fork()` itself also pauses the parent while the page tables are copied: milliseconds on a small instance, longer on a very large one. (`BGREWRITEAOF` forks the same way, so AOF rewrites carry the same costs.)

## AOF (Append Only File) — write log

AOF logs every write command (e.g., `SET foo bar`, `INCR counter`) to a file, in order, as it happens.

- **How**: on restart, Redis replays every command in the log from the start to rebuild the dataset exactly.
- **Pro**: Much less data loss — `fsync` can be configured to happen every second (`appendfsync everysec`, lose at most ~1s of writes) or on every single write (`appendfsync always`, effectively zero loss but slower).
- **Con**: The log file grows continuously (every write ever made), and replaying a huge log on restart is slower than loading an RDB snapshot. Redis mitigates file growth with **AOF rewriting** — periodically compacting the log to the minimal set of commands needed to reproduce the current dataset (e.g., collapsing 1000 `INCR counter` calls into one `SET counter 1000`).

AOF is Redis's version of a **write-ahead log**, the mechanism most databases use for crash recovery — see [write-ahead-log](write-ahead-log.md) for how it works in general, and why AOF is technically write-*behind* (the command runs in memory before it is logged), which is exactly why `everysec` can lose writes Redis already acknowledged.

## Example comparing durability

```
t=0s   SET a 1     (both RDB & AOF eventually capture this)
t=10s  SET b 2
t=20s  RDB snapshot taken here
t=25s  SET c 3
t=30s  CRASH
```

- **RDB only**: restart restores state as of t=20s — `c` is lost.
- **AOF (everysec)**: restart replays the log up to ~t=29s — `c` survives, at most the last second is at risk.

## Which to use

| | RDB | AOF |
|---|---|---|
| Data loss window | Minutes (interval-based) | ~1 second (or none, with `always`) |
| Restart speed | Fast (single snapshot) | Slower (replay log), mitigated by rewriting |
| File size | Compact | Larger (mitigated by rewrite) |
| Best for | Backups, disaster recovery, non-critical caches | Systems where data loss must be minimal |

## How to decide: which persistence for your Redis?

| Question to ask | → No persistence | Real-life example (none) | → RDB only | Real-life example (RDB) | → AOF (with RDB, or hybrid) | Real-life example (AOF) |
| --- | --- | --- | --- | --- | --- | --- |
| Can the data be rebuilt from somewhere else? | Yes, entirely — Redis is only a cache | A read-through cache of user profiles in front of Postgres | Mostly, but a cold start is painful | A product catalogue cache that takes 20 minutes to warm from the DB | No — Redis *is* the source of truth | A job queue (Sidekiq, BullMQ) holding work nothing else records |
| How much loss after a crash is acceptable? | Everything | Rendered page fragments | Minutes of writes | A leaderboard recomputed nightly anyway | A second, or none | A shopping cart, or rate-limit counters you'd rather not reset |
| How fast must a restart be? | Instant: there's nothing to load | A cache tier where every node can restart empty | Fast: load one compact file | A 50 GB cache that must be warm within a minute of a restart | Slower to replay — hybrid mode brings it close to RDB | A session store that can tolerate a slower restart |
| Is there memory headroom for a fork? | Not needed: no fork | A box sized to exactly its dataset | Needed during each `BGSAVE` | An instance kept at ≤ 50–60% memory so snapshots can't OOM it | Needed during each `BGREWRITEAOF` | The same headroom, for rewrites rather than snapshots |
| Do you need backups you can copy off the box? | No | Nothing worth backing up | Yes: a `dump.rdb` is a ready-made backup | Hourly `dump.rdb` copies shipped to object storage | Yes, by keeping RDB on as well | AOF for durability plus nightly RDB files for disaster recovery |

## In practice

Redis lets you enable both simultaneously — RDB for fast backups/restarts, AOF for durability. Since Redis 4, there's also a hybrid mode where AOF rewrite uses RDB's compact binary format as its base plus a small tail of recent commands, combining AOF's durability with RDB-like file size and restart speed.
