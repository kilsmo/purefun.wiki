Purefun provides a minimal, predictable, and mathematically clean numeric model.
The goal is to ensure that **numeric expressions behave exactly as programmers expect — with no silent surprises, no implicit conversions, and no hidden overflows**.

Purefun uses two built-in numeric types:

* `int` — arbitrary-precision integers

* `num` — real numbers with deterministic precision rules

These types never convert implicitly.
Type inference operates on numeric expressions, but ambiguity never forces a silent cast.

1. Numeric Types Overview

**int — Arbitrary-Precision Integer**

* Represents whole numbers of unbounded size.

* No integer overflow ever.

* All operations are exact.

Literal examples:

```
0
-42
9999999999999999999
```

**num — Deterministic Real Number**

* Represents real numbers (floating-point) with:

  * fixed, deterministic precision

  * no implementation-dependent rounding differences

* Used for:

  * division

  * decimals

  * non-integer math

Examples:

```
1.0
3.14
-0.5
```

**No Implicit Conversion**

Purefun never silently converts between int and num.

Valid:

```
pure f(x int, y int) : int
  x + y
```

Invalid:

```
pure f(x int) : num
  x + 1.0   // Error: int + num requires explicit intent
```

If programmers want mixed arithmetic, they must convert explicitly:

```
toNum(x)
toInt(x)
```

This keeps numeric behavior predictable and stable.
