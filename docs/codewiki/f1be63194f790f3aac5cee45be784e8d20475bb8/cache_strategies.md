# cache_strategies

Two bounded, thread-safe LRU cache implementations in `src/main/java/com/cedarsoftware/util/cache`. Both implement `java.util.Map<K, V>` and take a fixed capacity (minimum 1; otherwise `IllegalArgumentException`).

| Class | Eviction | Capacity | Concurrency model |
|---|---|---|---|
| `LockingLRUCacheStrategy` | CLOCK (second chance) on a doubly linked list | Strict | One `ReentrantLock` guards writes and the list; reads are lock-free |
| `ThreadedLRUCacheStrategy` | Approximate LRU (sample-10 plus bulk eviction) by a shared background thread | Approximate | Lock-free `ConcurrentHashMap` operations; a small `evictLock` is used only by evictors |

Both back their data with `ConcurrentHashMapNullSafe`. They are presized to `min(capacity, MAX_PRESIZE)`, where `MAX_PRESIZE = 1 << 20` (about 8 MB of table). Larger capacities grow on demand. `ThreadedLRUCacheStrategy` reuses `LockingLRUCacheStrategy.MAX_PRESIZE`.

## Architecture

```mermaid
flowchart TD
    subgraph Locking["LockingLRUCacheStrategy"]
        L1["ConcurrentHashMapNullSafe key to Node"]
        L2["Doubly linked list: head, tail sentinels"]
        L3["ReentrantLock"]
        L4["KeyedLoads: single-flight loader"]
    end
    subgraph Threaded["ThreadedLRUCacheStrategy"]
        T1["ConcurrentMap key to Node"]
        T2["LOGICAL_CLOCK AtomicLong"]
        T3["evictLock + sampleCursor"]
        T4["Static ALL_CACHES weak registry"]
        T5["Shared daemon scheduler: LRUCache-Cleanup-Thread"]
    end
    T4 --> T5
    T5 -->|"every 500ms, 400ms budget"| T3
    Locking -. "MAX_PRESIZE" .-> Threaded
```

## LockingLRUCacheStrategy

**Data structures.** A map from key to `Node` plus a doubly linked list with `head`/`tail` sentinels, ordered most- to least-recently used. `Node` holds `key`, `value`, `prev`, `next` and a `volatile boolean used` flag.

**Reads.** `get` and the fast path of `computeIfAbsent` take no lock. They only set `used` (written only when it changes).

**Eviction (CLOCK).** On overflow, `removeTail()` walks from the tail. A node with `used == true` has the flag cleared and moves to the head. The first unused node is removed. This is bounded to one pass. Evicted or removed nodes have their links and value nulled to help GC. `moveToHead` skips nodes whose links are already null (evicted).

**Writes.** `put`, `putIfAbsent`, `putAll`, `remove`, `replace*`, `compute`, `computeIfPresent`, `merge`, `replaceAll` and `clear` run under the lock, so each is atomic. Callbacks run under the lock. `writeLocked` and `removeLocked` are shared helpers. They tolerate a function that modified its own key, which breaks the Map contract, so the key still keeps exactly one node. `replaceAll` does not change recency order.

**computeIfAbsent.** Loads are single-flight per key through `KeyedLoads`, outside the cache-wide lock:
- The function runs once per key, and other callers wait for its value or exception (exceptions are not cached).
- Loads of different keys run in parallel.
- The lock is taken only to write the result. A value written while the loader ran wins.
- Self-recursion on a key, or a cross-thread cycle, throws `IllegalStateException` rather than hanging.

**Views.** `entrySet`, `keySet` and `values` are unmodifiable `LinkedHashMap` snapshots in LRU order, built under the lock. `containsValue`, `hashCode` and snapshots traverse the list under the lock. `toString` formats the snapshot via `MapUtilities.mapToString`, outside the lock.

## ThreadedLRUCacheStrategy

Writes are delegated to `ConcurrentHashMap` with no eviction work on the hot path. The cache may temporarily exceed capacity until it is trimmed.

**Nodes.** `Node` has final `key` and `value` plus a non-volatile `long timestamp` (stale reads are acceptable for approximate LRU). The timestamp comes from the static `LOGICAL_CLOCK`, which ticks once per node created. `updateTimestamp()` stamps the current tick on access, writing only if it differs, so reads never write the shared counter. A new value is a new node, except `replaceAll`, which preserves the old timestamp.

**Background cleanup.**
- A static daemon scheduler, `LRUCache-Cleanup-Thread`, runs `cleanupAllCaches` every 500 ms. It is recreated on demand after `shutdownScheduler()`.
- All caches share a 400 ms budget per cycle (`CYCLE_BUDGET_NS`). They are drained one at a time.
- Caches are tracked as weak references in `ALL_CACHES`. Collected or closed caches are dropped, and per-cache failures are swallowed so the periodic task never dies.
- `backgroundCleanup(deadline, waitForLock)` works in steps, each under `evictLock`. The cleanup thread uses `tryLock` and yields to a trimming writer; `forceCleanup()` waits for the lock.
  - **Bulk eviction** (surplus > capacity): `evictNext` removes up to `BULK_STEP` (1024) entries at the sample cursor via `iterator.remove()`, ignoring recency.
  - **Sample-10 eviction** (surplus ≤ capacity): `evictOldestUsingSample` takes the next 10 entries from the cursor, wrapping around, and removes the one with the oldest timestamp.

**Writer assistance.** `trimIfFarOverCapacity` runs only for newly inserted nodes whose timestamp is a multiple of 32, which avoids the cost of `size()`.
- Beyond 2× capacity, the writer trims with `tryLock`.
- Beyond 4× capacity, it blocks on `evictLock`, which bounds growth.

**Compound operations.** `putIfAbsent`, `replace`, `remove(key, value)` and `update` (backing `compute`, `computeIfPresent` and `merge`) are compare-and-set on node identity. `update` tries twice, then falls back to `ConcurrentHashMap.compute` so it cannot spin forever. `computeIfAbsent` uses `cache.compute`.

**Views.** Snapshots are unmodifiable. `entrySet` is keyed by key to avoid hashing values and recursion through self-referencing values. `keySet` uses `ConcurrentSet`.

**Lifecycle.** The class is `Closeable`. `close()` and `shutdown()` deregister the cache from the cleanup task. `shutdownScheduler()` stops the shared scheduler (5 s wait, then `shutdownNow` with a 1 s wait) and returns whether it terminated cleanly.

## Choosing

- Use **Locking** when the capacity must be strict, or when you need atomic compound operations and single-flight loading.
- Use **Threaded** for the highest throughput under many threads, when a temporarily exceeded capacity and approximate LRU are acceptable.

## Related modules

- `ConcurrentHashMapNullSafe`, `ConcurrentSet` and `KeyedLoads` support both caches (see [internal](internal.md) for related concurrency helpers; their locations are not shown in the supplied evidence).
- `MapUtilities.mapToString` is used for `toString`.