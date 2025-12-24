## 1. Overview

Every function in Purefun is explicitly annotated as one of:

* `pure` – no side effects, deterministic

* `side` – may perform side effects (I/O, state, etc.)

These keywords define the function’s semantics and guide the compiler and runtime.

## 2. Pure Functions

* **Definition:** Functions that cannot have side effects and always return the same output for the same input.

* **Implications:**
  
  * Can run in parallel safely

  * Optimizations like memoization or inlining are safe

  * Cannot call side functions internally

* **Example:**

```
pure double(n num) : num
  n * 2
```

```
pure factorial(n num, acc num = 1) : num
  n <= 1 -> acc
  _ -> self(n - 1, acc * n)
```

`self()` is used for recursive calls (including anonymous functions).

## 4. Side Functions

* **Definition:** Functions that **may perform side effects** (printing, reading files, network requests, modifying state, etc.)

* **Restrictions**:

  * Cannot be called inside pure functions

  * Can call other side functions freely

* **Example:**

```
side printHello() : side
  printLine("Hello world")
```

## 5. Notes

* Side functions mark points where **effects occur**, making reasoning about code easier.

* This explicit separation is the foundation for **safe parallelism and predictability** in Purefun.
