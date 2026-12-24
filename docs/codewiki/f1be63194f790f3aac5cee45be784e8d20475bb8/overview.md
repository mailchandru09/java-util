# Repository Overview

This repository appears to be a Java utility library under the `com.cedarsoftware.util` namespace. It provides reusable building blocks: concurrent LRU cache strategies, lightweight geometry and color value types, and internal helpers for decimal formatting, keyed concurrent loading, and vectorized array operations. The overview below is based only on the module structure and component names; details beyond those names are not asserted.

## Architecture

```mermaid
flowchart TD
    Lib["Java Utility Library"]
    Cache["cache_strategies"]
    Geo["geometry"]
    Int["internal"]
    Dec["decimal_formatting"]
    Conc["concurrency_and_arrays"]

    Lib --> Cache
    Lib --> Geo
    Lib --> Int
    Int --> Dec
    Int --> Conc
```

### Component view

```mermaid
flowchart LR
    subgraph Cache["cache_strategies"]
        L["LockingLRUCacheStrategy"]
        T["ThreadedLRUCacheStrategy"]
    end
    subgraph Geo["geometry"]
        Color
        Dimension
        Insets
        Point
        Rectangle
    end
    subgraph Dec["decimal_formatting"]
        DD["DoubleDecimal"]
        FD["FloatDecimal"]
        PD["PrintedDecimal"]
        CB["CharBufScratch"]
    end
    subgraph Conc["concurrency_and_arrays"]
        KL["KeyedLoads"]
        VA["VectorizedArrays"]
    end
```

## Core Modules

| Module | Purpose | Documentation |
|---|---|---|
| cache_strategies | LRU cache implementations: a lock-based strategy (`LockingLRUCacheStrategy`) and a threaded strategy (`ThreadedLRUCacheStrategy`), each with an internal `Node` type | [cache_strategies](cache_strategies.md) |
| geometry | Value types for `Color`, `Dimension`, `Insets`, `Point`, and `Rectangle` | [geometry](geometry.md) |
| internal | Implementation-level helpers grouped into two submodules | [internal](internal.md) |
| decimal_formatting (child of internal) | Double/float decimal rendering (`DoubleDecimal`, `FloatDecimal`, `PrintedDecimal`) with a `CharBufScratch` buffer | [decimal_formatting](decimal_formatting.md) |
| concurrency_and_arrays (child of internal) | `KeyedLoads` (with `Flight` and `Load`) for keyed loading, and `VectorizedArrays` for array operations | [concurrency_and_arrays](concurrency_and_arrays.md) |