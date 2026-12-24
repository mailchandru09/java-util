# concurrency_and_arrays

Package: `src/main/java/com/cedarsoftware/util/internal`

Internal helpers with two independent responsibilities:

- **`KeyedLoads`**: per-key de-duplication of concurrent loads, with deadlock detection.
- **`VectorizedArrays`**: range-based `char[]`/`byte[]` comparison that uses the JDK 9+ vectorized `Arrays` methods when available.

Both classes are `public final`. The evidence shows no cross-dependency between them. Sibling modules in the tree include [cache_strategies](cache_strategies.md), [geometry](geometry.md), and [decimal_formatting](decimal_formatting.md). The evidence does not show which of them use these helpers.

## Architecture

```mermaid
flowchart TD
    M["concurrency_and_arrays"]
    M --> KL["KeyedLoads"]
    M --> VA["VectorizedArrays"]
    KL --> F["Flight (private)"]
    KL --> L["Load (functional interface)"]
    KL --> W["WAITING (static map: Thread to Flight)"]
    VA --> MH["MethodHandles to Arrays.equals/mismatch/compare"]
    VA --> LP["Plain-loop fallbacks"]
    VA --> SU["SystemUtilities.isJavaVersionAtLeast"]
```

## KeyedLoads

Ensures that only one thread at a time loads a given key. Other threads asking for the same key wait for the first thread's result.

### Components

| Component | Role |
|---|---|
| `KeyedLoads` | Holds an instance-level `ConcurrentHashMap<Object, Flight> flights`. `null` keys are mapped to a sentinel `NULL_KEY`. |
| `Load<K,V>` | Functional interface `V apply(K key, Function<? super K,? extends V> function)`. The caller supplies the cache's own "load, write, return" step. It runs only for the thread that wins the key. |
| `Flight` | One in-progress load. It records the `loader` thread and the `value` or `failure`. Two volatile flags, `done` and `waited`, coordinate completion. |
| `WAITING` | Static map of each waiting thread to the `Flight` it waits on. It is shared across all `KeyedLoads` instances because a wait loop may span several caches. |

### `load(key, function, load)` flow

```mermaid
sequenceDiagram
    participant T as Calling thread
    participant F as flights map
    participant R as Running flight
    T->>F: putIfAbsent(key, new Flight)
    alt no existing flight
        T->>T: load.apply(key, function)
        T->>R: finish(value or failure)
        T->>F: remove(key, mine)
    else existing flight, same thread
        T-->>T: IllegalStateException (Recursive load)
    else existing flight, other thread
        T->>T: WAITING.put(me, running)
        T->>T: waitsFor(running.loader, me)?
        alt cycle found
            T-->>T: IllegalStateException (Cyclic load)
        else no cycle
            T->>R: await()
            R-->>T: value or rethrown failure
        end
        T->>T: WAITING.remove(me, running)
    end
```

### Behaviors

- **Completion:** `Flight.finish` writes `value` and `failure`, then sets volatile `done`, which publishes both. It takes the monitor and calls `notifyAll()` only if some thread has set `waited`. The uncontended path therefore uses volatile writes alone.
- **Waiting:** `await()` waits uninterruptibly, as a `ConcurrentHashMap` compute does. Interrupts are recorded and the interrupt flag is restored afterwards. A stored `RuntimeException` or `Error` is rethrown to the waiter. Otherwise the value is returned.
- **Recursion:** a thread that finds its own flight for the key throws `IllegalStateException("Recursive load...")`.
- **Deadlock detection:** the waiter registers in `WAITING` before checking. `waitsFor` follows the chain of loaders, capped at 1024 hops. Of two threads closing a loop, the second to register sees the first and throws `IllegalStateException("Cyclic load...")`.
- **Failure and cleanup:** the loader finishes the flight with the `RuntimeException` or `Error` and rethrows it. The flight is always removed from `flights` in `finally`. Checked exceptions are not caught by this path.

## VectorizedArrays

Static utility, not instantiable. It offers three operations, each for `char[]` and `byte[]`, over `[from, to)` ranges:

| Method | Semantics |
|---|---|
| `equalsRange` | `true` iff the ranges have equal length and equal elements. |
| `mismatchRange` | Relative index of the first difference. Returns `-1` if the ranges are fully equal. If one range is a prefix of the other, returns the shorter length. |
| `compareRange` | Lexicographic comparison. Compares elements by `Character.compare` or `Byte.compare`, and the shorter range compares less when it is a prefix. |

### Dispatch strategy

```mermaid
flowchart TD
    A["Call equalsRange / mismatchRange / compareRange"] --> B{"MethodHandle non-null?"}
    B -- yes --> C["invokeExact on Arrays range method"]
    C -- "Throwable" --> D["Loop fallback"]
    C -- ok --> R["Return result"]
    B -- no --> D
    D --> R
```

- A static initializer checks `SystemUtilities.isJavaVersionAtLeast(9, 0)`. If true, it resolves six `MethodHandle`s with `MethodHandles.publicLookup()`. They target `Arrays.equals`, `Arrays.mismatch`, and `Arrays.compare` with the range signature, for `char[]` and `byte[]`.
- If the JDK is older than 9, or a lookup fails, the handle is `null`. The call then uses the private loop implementation, so results are the same on JDK 8.
- If invoking a handle throws, the code falls back to the loop. The JDK's own validation exceptions (for example, index errors) are therefore swallowed, and the loop's behavior applies instead.

## Usage notes

- `KeyedLoads` is intended for caches that need single-flight loading. The caller passes a `Load` callback that performs the cache write.
- Because `WAITING` is static, cycle detection works across different `KeyedLoads` instances.
- `VectorizedArrays` is a drop-in for the JDK 9+ range methods in code that must also run on JDK 8.