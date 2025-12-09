Purefun provides a minimal, predictable, and mathematically clean numeric model.
The goal is to ensure that **numeric expressions behave exactly as programmers expect — with no silent surprises, no implicit conversions, and no hidden overflows**.

Purefun uses two built-in numeric types:

* `int` — arbitrary-precision integers

* `num` — real numbers with deterministic precision rules

These types never convert implicitly.
Type inference operates on numeric expressions, but ambiguity never forces a silent cast.

## 1. Numeric Types Overview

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

## 2. Numeric Literals

Integer literals → `int`

```
1
200
-15
```

Real literals → `num`

```
1.0
0.25
-3.5
```

**No exponential syntax (yet)**

`1e6` may be added later; currently not included.

## 3. Arithmetic Operators

All arithmetic operators are pure:

* + (addition)

* - (subtraction)

* * (multiplication)

* / (division) (num only)

* % (remainder) (int only)

**Operator rules**

### 3.1 Addition, subtraction, multiplication

* If both operands are `int` → result is `int`

* If both operands are `num` → result is `num`

* If mixed → **error**

This guarantees stability and prevents silent precision loss.

### 3.2 Division `/`

Purefun uses pure mathematical division:

* `/` always returns a `num`

* dividing two ints produces a `num`, but only if both operands are explicitly `int` and the programmer intended division

Example:

```
1 / 2   // num = 0.5
```

If the programmer wants integer division, an explicit function is required:

```
intDiv(a int, b int) : int
```

3.3 Remainder `%`

Valid only for integers:

```
5 % 2  // 1
```

## 4. Comparison Operators

All comparison operators are pure and work for both numeric types, but never mixed:

* <

* <=

* >

* >=

* ==

* !=

Valid:

```
1 < 2        // true
1.5 == 1.5   // true
```

Invalid:

```
1 == 1.0     // Error (mixed int/num)
```

## 5. Overflow & Precision Rules

Purefun refuses to hide numeric traps.

### 5.1 Integers Never Overflow

All integer operations use arbitrary precision:

```
big = 999999999999999999 * 999999999999999999
```

This always works and is always exact.

### 5.2 Reals (num) Use Deterministic Precision

* Purefun defines a fixed precision model (implementation-defined but guaranteed stable across platforms).

* A `num` computation always yields exactly the same result:

  * on all operating systems

  * in all runtimes

  * across compiler versions

This removes the usual floating-point “platform differences” entirely.

### 5.3 No Silent Narrowing

These are errors:

```
pure f(x num) : int
  x * 2        // Error: num → int implicit conversion not allowed
```

## 6. Division by Zero

Purefun chooses **mathematical predictability** over silent failure.

`int` **remainder or division by zero**

```
5 % 0   // runtime error
intDiv(5, 0)  // runtime error

num division by zero
1.0 / 0.0
```

→ Errors at runtime
(no NaN, no ±Infinity)

Purefun does not allow undefined numeric states.

Purity ensures errors can only occur in side functions unless explicitly handled via `Result`.

## 7. Numeric Functions in the Standard Library

Pure, total functions:

```
abs(x int) : int
abs(x num) : num

min(a, b) : T
max(a, b) : T
```

Type parameter `T` is either `int` or `num`, but not mixed.

More may be added, but all MUST:

* be pure

* be stable

* have no undefined results

## 8. Numeric Semantics & Purity

All numeric operations are pure:

* They cannot fail except for mathematically invalid operations

* They cannot produce nondeterministic results

* They cannot depend on machine architecture

Numbers form a **sound sub-language** inside Purefun:

* Stable across versions

* Immune to optimization differences

* Safe to use inside any pure function

Purefun’s numeric model should never change in a way that breaks existing numeric behavior.

## 9. Summary — The Guarantees

Purefun numeric behavior is designed to be impossible to regret later.

✔ **No overflows**

✔ **No silent casts**

✔ **Deterministic real-number calculations**

✔ **Pure, stable arithmetic**

✔ **Errors only for mathematically invalid operations**

✔ **Type inference works without requiring annotations**

✔ **Mixed arithmetic is only possible with explicit intent**

Purefun delivers numeric semantics that are predictable, explicit, and entirely free from the deep historical mistakes of many languages.
