# How a HashMap Works

> "Smart data structures and dumb code works a lot better than the other way around."
> — Eric S. Raymond, *The Cathedral and the Bazaar*
>
> *A HashMap is the canonical example: the cleverness is in the structure, so the calling code stays trivial.*

The core trick: instead of searching through every entry to find a key (O(n)), a HashMap computes a number directly from the key that tells it exactly which slot to look in — turning lookup into, on average, a single array access, O(1).

![HashMap bucket array: apple and plum hash to the same bucket and get chained together; pear hashes to a different bucket](images/hashmap-buckets-and-collisions.png)

*(The bucket numbers in the picture are illustrative; real indices depend on each key's hash, as worked out below.)*

## The mechanism

1. **A backing array of "buckets"**: internally, a HashMap holds an array whose length is always a power of two (16 by default). The array is allocated lazily, on the first `put`. Each slot ("bucket") can hold one or more key-value pairs.
2. **The hash function picks a bucket**: when a key is inserted, its `hashCode()` — a deterministic integer derived from its contents (for a `String`, `s[0]*31^(n-1) + … + s[n-1]` over its UTF-16 code units) — gets **spread**, then masked down to an index:
   - `hash = h ^ (h >>> 16)`: XOR the high 16 bits into the low 16. The mask below only looks at the low bits, and many real hash codes differ mostly in their high bits, so this cheap step lets them influence the index.
   - `index = (n - 1) & hash`, where `n` is the array length. A `null` key hashes to 0, so it lives in bucket 0.
3. **Collisions — different keys, same bucket**: two different keys can land in the same bucket. When that happens, the bucket holds more than one entry, as a linked list (new entries are appended at the tail since Java 8; Java 7 inserted at the head). Once a bucket already holds **8 entries** and a 9th arrives, Java 8+ converts it to a **red-black tree**, bounding that bucket's worst case at O(log n) instead of O(n), but only if the table has at least **64 buckets**. In a smaller table it **resizes instead**, since a bigger array usually spreads the entries out by itself. If a resize later leaves a tree bucket with 6 or fewer entries, it turns back into a list. This defends against keys crafted to share a bucket; tree bins order entries by hash and then by `compareTo` when the keys are `Comparable`, so non-comparable keys with one identical `hashCode` still degrade to a scan of that bin.
4. **Lookup walks the (usually tiny) bucket**: to fetch a value, hash the key, jump to that bucket, then compare each entry's stored hash and then its key with `.equals()` until a match is found. Hash equality alone isn't sufficient proof of a match — since collisions are possible — `.equals()` is the actual tie-breaker.
5. **Resizing keeps buckets short**: the map tracks `size` against `threshold = capacity × loadFactor` (load factor 0.75 by default, so 12 entries at capacity 16). When an insertion pushes `size` **above** the threshold (the 13th entry at capacity 16), the backing array doubles in size, and every existing entry moves into the new array — bucket assignment depends on capacity, so old bucket indices aren't valid in the bigger array. This is the one relatively expensive operation, but it happens rarely enough that average-case performance stays close to O(1). Note that a map never shrinks, even after you remove entries.
6. **The hashCode/equals contract**: two keys that are `.equals()` must produce the same `hashCode()` — otherwise the map would send them to different buckets and never realize they're "the same" key. The reverse isn't required: two unequal keys can share a hash (that's just a collision), which is exactly why `.equals()` still has to run inside the matching bucket.

```kotlin
// What HashMap does to a key, in Kotlin (the real code is Java)
fun spread(h: Int): Int = h xor (h ushr 16)
fun indexFor(key: String?, tableLength: Int): Int {
    val h = key?.hashCode() ?: 0
    return (tableLength - 1) and spread(h)
}
```

A classic collision: `"Aa"` and `"BB"` have the same `hashCode()` (2112), so *every* concatenation of those blocks (`"AaAa"`, `"AaBB"`, `"BBAa"`, `"BBBB"`, …) shares one hash too. No resize can ever separate them, which is exactly the case the tree bin exists for.

## Why 16, and why doubling?

**Why start at 16 (not 1, not 10)?** The bucket index is computed as `(capacity - 1) & hash` — a bitmask, not `hash % capacity` — because a bitwise AND is far cheaper than a modulo. That trick only distributes hashes evenly across every bucket when `capacity` is a power of two (so `capacity - 1` is all 1-bits in binary, e.g. 16 → `1111`). This is why capacity is always a power of two, never an arbitrary number (`new HashMap<>(100)` silently rounds up to 128). 16 itself is just the JDK's chosen default trade-off: too small (e.g. 1 or 4) and almost every map pays for several resizes even at modest size; too large (e.g. 256) wastes memory on the huge number of maps that only ever hold a handful of entries. It's an empirically "good enough" default, not derived from a formula, and it's fully overridable via `HashMap(initialCapacity)` if you know your map will hold many (or very few) entries upfront. To hold `n` entries without any resize, ask for `n / 0.75` buckets, rounded up — or, since Java 19, call `HashMap.newHashMap(n)`, which does that arithmetic for you.

**Why double (not +50%, or some other growth factor)?** Any growth factor greater than 1 gives the same amortized O(1) insertion guarantee — the standard dynamic-array argument: resizes get exponentially rarer as the map grows, so their total cost across n insertions stays O(n), not O(n²) as it would with a fixed increment (e.g. +1 or +16 each time). Doubling specifically also preserves the power-of-two invariant above — a 1.5× factor wouldn't reliably land on a power of two, but capacity × 2 always does. The deeper, HashMap-specific reason: because capacity always doubles, resizing gets a shortcut. Each entry's new bucket index depends on exactly one additional bit of its hash beyond what the old (smaller) capacity was already masking — so every old bucket's entries split into exactly two groups: those that stay at the same index (the **lo** list), and those that move to `oldIndex + oldCapacity` (the **hi** list), decided with a single `hash & oldCapacity` check per entry, no full index recomputation needed, and each list keeps the entries' relative order. Java's actual `resize()` (Java 8+) exploits exactly this. A non-doubling growth factor would break this shortcut and force a full rehash of every entry from scratch.

```
capacity 16 (mask 0b01111) → resize to 32 (mask 0b11111)
for each entry: check hash & 16 (the newly-relevant bit)
  0 → stays at the same index
  1 → moves to index + 16
```

## Gotchas

- **Mutable keys**: if a key's `hashCode()` changes after it is inserted (say a mutable field is part of it), the entry sits in a bucket that no longer matches its hash, and `get` can't find it. Use immutable keys.
- **Not thread-safe**: concurrent `put`s can lose updates, and in Java 7 a concurrent resize could even create a cycle in a chain and spin forever. Use `ConcurrentHashMap` (see [java-concurrency](java-concurrency.md)) when threads share a map.
- **Iteration order is unspecified** and can change after a resize; use `LinkedHashMap` for insertion order or `TreeMap` for sorted order.
- **Overriding `equals` without `hashCode`** breaks the contract above: equal keys land in different buckets and `get` misses.

## Choosing between map implementations

| Question | Real-life example (HashMap) | Real-life example (LinkedHashMap) | Real-life example (TreeMap) | Real-life example (ConcurrentHashMap) |
|---|---|---|---|---|
| Do you need a particular iteration order? | Counting word frequencies, where the order of the result doesn't matter | An LRU cache or a JSON response that must keep insertion order | A leaderboard or price ladder that must be read in sorted key order | A shared counter table where nobody iterates in order |
| Do you need range queries (the next key above X)? | Not supported; a HashMap only answers exact lookups | Not supported | Finding every booking between two dates with `subMap` | Not supported |
| Is the map shared by several threads that write? | Request-local scratch data, owned by one thread | A single-threaded LRU inside one worker | A single-threaded sorted index | A cache or registry hit by many request threads at once |
| How important is the fastest plain lookup? | A hot lookup table of 1M ids, O(1) average | Same speed, a little more memory for the order links | O(log n) per operation, an acceptable price for sorted order | O(1) average with some concurrency overhead |

## Real-life analogy

Think of a hotel's wall of numbered mail pigeonholes (**the bucket array**). Instead of a receptionist (**the `get` method**) checking every pigeonhole for your name (**a linear scan, O(n)**), they do quick math on your name (**`hashCode()` plus the spread-and-mask step**) and know instantly which numbered hole to check (**the bucket index**). Usually that's exact — one guest, one hole (**one entry in the bucket**). Occasionally two different guests' names produce the same number (**a collision**), so that hole has a small stack of letters (**the chain, or the tree once it grows past 8**), and the receptionist flips through that short stack checking names properly (**`.equals()`**) to find yours. If the hotel gets too full (**size passes capacity × 0.75**), management gets a bigger wall of pigeonholes (**a resize**) and re-sorts all the mail into it using the same math against the new, bigger count. They specifically double the wall's size each time (**16 holes → 32 → 64**) rather than adding a few holes at a time, because doubling lets them re-sort by asking just one new yes/no question per stack of letters (**the `hash & oldCapacity` bit check: "does your number have this one extra digit lit up?"**) instead of redoing the math on every single letter from scratch.

## See also

- [consistent-hashing](../system-design/consistent-hashing.md) — the same bucket-and-hash-function problem across machines instead of within one array, where a resize means moving data over the network rather than rehashing in place.
