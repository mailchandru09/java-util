# internal

## Purpose

The `internal` module (`com.cedarsoftware.util.internal`) holds low-level helpers that support the rest of the library. It has no components of its own. Its behavior is documented in two child modules:

- Printing and converting `double`/`float` values consistently across JDK versions.
- Concurrency and array utilities that work on both JDK 8 and newer JDKs.

## Architecture

```mermaid
flowchart TD
    I["internal"]
    I --> DF["decimal_formatting"]
    I --> CA["concurrency_and_arrays"]
    DF --> DD["DoubleDecimal / FloatDecimal"]
    DF --> PD["PrintedDecimal"]
    DF --> CB["CharBufScratch"]
    CA --> KL["KeyedLoads"]
    CA --> VA["VectorizedArrays"]
```

The two children are independent. The supplied evidence shows no cross-dependency between them.

## Child modules

### [decimal_formatting](decimal_formatting.md)
Prints `double` and `float` values the way `Double.toString` and `Float.toString` do from JDK 19 on (shortest round-tripping decimal), on every JDK including Java 8. It uses the Schubfach algorithm. It also derives `BigDecimal`, `long` and nanosecond values from the printed form without building a `String`.
- `DoubleDecimal` and `FloatDecimal` generate the digits.
- `PrintedDecimal` handles layout and conversion.
- `CharBufScratch` provides a thread-local `char[]` scratch buffer.

### [concurrency_and_arrays](concurrency_and_arrays.md)
Two unrelated helpers:
- `KeyedLoads` de-duplicates concurrent loads per key. It detects recursive and cyclic loads and throws `IllegalStateException`.
- `VectorizedArrays` provides range-based `equalsRange`, `mismatchRange` and `compareRange` for `char[]` and `byte[]`. It uses the JDK 9+ `Arrays` methods when available and falls back to plain loops otherwise.

## Notes

- Thread-local buffers in `decimal_formatting` are overwritten on the next call from the same thread, so callers must not retain them.
- The structure shows the sibling modules `cache_strategies` and `geometry`. The supplied evidence does not show which modules use these helpers.