# Geometry Module

## Purpose

The `geometry` module (`src/main/java/com/cedarsoftware/util/geom`) provides small, immutable value types for common 2D and color primitives: `Point`, `Dimension`, `Insets`, `Rectangle`, and `Color`. Each class has the same name as its counterpart in the Java AWT (`java.awt`) package, but this module does not import or depend on AWT. Based on the evidence supplied, each class is self-contained, with no references to other classes in the module or to other repository modules.

## Architecture Overview

All five classes are `final`, hold `private final` fields, and expose only getters. They override `equals`, `hashCode`, and `toString`. There are no setters, so instances cannot change after construction.

```mermaid
classDiagram
    class Point {
        -int x
        -int y
        +getX() int
        +getY() int
    }
    class Dimension {
        -int width
        -int height
        +getWidth() int
        +getHeight() int
    }
    class Insets {
        -int top
        -int left
        -int bottom
        -int right
    }
    class Rectangle {
        -int x
        -int y
        -int width
        -int height
    }
    class Color {
        -int red
        -int green
        -int blue
        -int alpha
        +getRGB() int
    }
```

The classes share a design pattern but have no dependencies on each other:

```mermaid
flowchart LR
    Pattern["Immutable value-object pattern"] --> Point
    Pattern --> Dimension
    Pattern --> Insets
    Pattern --> Rectangle
    Pattern --> Color
```

## Components

### Point
- Holds an integer `(x, y)` location.
- Constructor: `Point(int x, int y)`. Getters: `getX()`, `getY()`.
- `hashCode` is `31 * x + y`.
- `toString` format: `Point[x=..,y=..]`.

### Dimension
- Holds an integer `width` and `height`.
- Constructor: `Dimension(int width, int height)`. Getters: `getWidth()`, `getHeight()`.
- No range validation.
- `hashCode` is `31 * width + height`.

### Insets
- Holds `top`, `left`, `bottom`, and `right` offsets.
- Constructor order: `Insets(top, left, bottom, right)`.
- No range validation.
- `hashCode` is a 31-multiplier chain over the four fields.

### Rectangle
- Holds the upper-left corner `(x, y)` plus `width` and `height`.
- Constructor: `Rectangle(int x, int y, int width, int height)`.
- No range validation.
- It stores the four integers directly and does not compose `Point` or `Dimension`.

### Color
- Stores `red`, `green`, `blue`, and `alpha`, each in the range 0–255.
- Constructors:
  - `Color(r, g, b)` creates an opaque color (alpha 255).
  - `Color(r, g, b, a)` creates an RGBA color.
  - `Color(int rgb)` takes a packed `0xRRGGBB` value with alpha 255.
  - `Color(int rgb, boolean hasAlpha)` treats the value as `0xAARRGGBB` when `hasAlpha` is true, and as `0xRRGGBB` otherwise.
- Any component outside 0–255 throws `IllegalArgumentException` with a message such as `Red must be 0-255, got: N`.
- `getRGB()` returns the packed value `(alpha << 24) | (red << 16) | (green << 8) | blue`. `hashCode` returns the same value.
- Predefined constants: `BLACK`, `BLUE`, `CYAN`, `DARK_GRAY`, `GRAY`, `GREEN`, `LIGHT_GRAY`, `MAGENTA`, `ORANGE` (255,200,0), `PINK`, `RED`, `WHITE`, `YELLOW`.

## Usage Example

```java
Point p = new Point(10, 20);
Rectangle r = new Rectangle(p.getX(), p.getY(), 100, 50);
Color c = new Color(0x80FF0000, true); // semi-transparent red
```

## Behavior Notes

- Equality is value-based and compares every field. Each class's `equals` uses `instanceof` against its own type.
- Because the classes are immutable, they can be shared freely, which also makes them safe to use as map keys.
- Only `Color` validates its inputs. The other classes accept any `int` values, including negative ones.

## Relationship to Other Modules

The supplied evidence shows no dependencies between this module and the others in the module tree (`cache_strategies`, `internal`). No sub-module split is documented, because the five classes are small and independent.