# decimal_formatting

## Purpose

`decimal_formatting` (package `com.cedarsoftware.util.internal`) prints `double` and `float` values the way `Double.toString` / `Float.toString` do from JDK 19 on (the shortest decimal that round-trips), on every JDK, including Java 8. It also derives exact decimal values (`BigDecimal`, `long`, nanoseconds) from that printed form without going through a `String`.

Components:

| Component | Visibility | Role |
|---|---|---|
| `DoubleDecimal` | public | Schubfach digit generation for `double`, plus string, `BigDecimal`, `long` and nanosecond APIs |
| `FloatDecimal` | public | Schubfach digit generation for `float`, with the same style of APIs, plus a conversion to the nearest `double` |
| `PrintedDecimal` | package-private | Shared layout, math and conversion helpers |
| `CharBufScratch` | public | Thread-local `char[]` scratch buffer for copying a `String`'s characters |

## Architecture

```mermaid
flowchart TD
    DD["DoubleDecimal"] --> PD["PrintedDecimal"]
    FD["FloatDecimal"] --> PD
    FD --> FDM["FastDoubleMath"]
    PD --> SU["SystemUtilities"]
    CBS["CharBufScratch"]
```

`DoubleDecimal` and `FloatDecimal` compute a `(digits, exponent)` pair. `PrintedDecimal` turns it into text, `BigDecimal` or `long`. `CharBufScratch` is independent of the others. `FastDoubleMath` and `SystemUtilities` are referenced by these classes but live outside this module, and their sources are not shown here.

## Data flow

```mermaid
sequenceDiagram
    participant C as Caller
    participant D as DoubleDecimal
    participant P as PrintedDecimal
    C->>D: toString(v)
    alt JDK_PRINTS_IT (JDK 19+)
        D-->>C: Double.toString(v)
    else older JDK
        D->>P: buffer()
        D->>D: toChars(v, buf, 0)
        D->>D: digits(bits), exponent(bits)
        D->>P: toChars(negative, digits, exponent, buf, off)
        P-->>D: end index
        D-->>C: new String(buf, 0, end)
    end
```

## Components

### DoubleDecimal
- **Algorithm:** Schubfach. `decimal(q, c)` picks the shortest decimal in the rounding interval, and the closest one when several qualify. It uses 128-bit powers of ten `G` (two longs per exponent, `k` from -324 to 292) and `FLOG2_POW10`, both built in a static initializer with `BigInteger`. The initializer throws `IllegalStateException` if a scaled value is out of range. `rop` performs the round-to-odd multiply.
- **Special cases:** `toChars` writes `NaN`, `Infinity`, `-Infinity`, `0.0` and `-0.0`. Whole numbers below 2^53 yield their own digits with exponent 0. Subnormals with a tiny significand get an extra digit. The narrower interval below a power of two is handled via `flog10threeQuartersPow2`.
- **Public API:**
  - `MAX_CHARS` is 24.
  - `toString(double)` and `toChars(double, char[], int)` produce the printed text.
  - `printedDecimal(double)` returns a `BigDecimal` with the scale of `new BigDecimal(Double.toString(v))`.
  - `printedLong(double)` truncates the printed decimal toward zero. Below 2^53 in magnitude it is a plain cast.
  - `printedLong(double, scale)` truncates the printed decimal times 10^scale, for example 1.001 at scale 3 gives 1001. Scale is documented for 0 to 18.
  - `printedNanos(double)` returns the fractional part in nanoseconds, rounded half away from zero and carrying the sign.
- Package-private `digits(long)` and `exponent(long)` expose the digit generation.

### FloatDecimal
- Same Schubfach approach with 32-bit-oriented constants (`K_MIN` -45, `K_MAX` 31) and a single 63-bit table `G1`. The result is packed as `(significand << 8) | (exponent + 128)`.
- **API:**
  - `toString(float)` and `toChars(float, char[], int)` produce the printed text. `toChars` needs room for `DoubleDecimal.MAX_CHARS`.
  - `printedDecimal(float)` and `printedLong(float)` convert the printed decimal.
  - `valueOf(float)` and `printedValue(float)` return the `double` nearest the printed decimal, for example `0.1f` gives `0.1`. `valueOf` tries `FastDoubleMath.tryDecToDoubleWithFastAlgorithm` first and falls back to `Double.parseDouble`.

### PrintedDecimal
- `toChars` lays out `digits × 10^exponent` in one of three forms:
  - plain with a whole part, when the decimal point position is 1 to 7
  - plain below 1, when the point position is -2 to 0, such as `0.00123`
  - scientific notation otherwise, such as `1.234E-5`

  It always keeps at least one fraction digit.
- `toBigDecimal` strips trailing zeros, then applies the scale rules: at least one fraction digit in plain notation, at least two significant digits in scientific notation.
- `toLong` truncates toward zero, returning 0 when the divisor is beyond the `POW10` table.
- Helpers: `length`, `flog10pow2`, `flog10threeQuartersPow2`, `multiplyHigh` (a Java 8 substitute for `Math.multiplyHigh`) and the `POW10` table.
- `JDK_PRINTS_IT` is true when `SystemUtilities.currentJdkMajorVersion() >= 19`. In that case `toString` delegates to the JDK. A per-thread `char[24]` buffer (`buffer()`) is used on older JDKs, since the source comments that this avoids 25-30 ns of extra cost.

### CharBufScratch
- `getChars(String s, int len)` and `getChars(String s)` return a thread-local `char[]` (initially 256 chars, replaced by a larger array when `len` exceeds its length) filled from the string's first `len` characters. Entries beyond `len` are unspecified.
- The buffer is reused by the next call on the same thread, so callers must finish with it before calling again. `len > s.length()` throws `StringIndexOutOfBoundsException`.

## Usage notes
- Buffers from `PrintedDecimal.buffer()` and `CharBufScratch` are per thread and overwritten on the next call, so they must not be retained.
- `printedLong` variants require the stated magnitude and scale preconditions, which are not checked.
- `toChars` methods need at least `MAX_CHARS` (24) chars of room from `off`.
- Sibling module: `concurrency_and_arrays` shares the same `internal` package. Its sources were not provided, so no relationship is documented here.