Purity is a **fundamental semantic property** in Purefun.
Every function explicitly declares whether it is pure or effectful, and the compiler enforces the guarantees that follow.

There is **no implicit purity**.

## 1. Overview

Every function member in Purefun is declared as exactly one of:

* `pure` — fully deterministic, no observable effects

* `side` — may perform observable effects

This declaration defines:

* what the function is allowed to do

* which other functions it may call

* how the compiler may reason about it

Purity is **part of the function’s meaning**, not an optimization hint.

## 2. Pure Functions

**Definition**

A `pure` function:

* performs **no observable side effects**

* always returns the same value for the same arguments

* cannot observe or depend on:

  * I/O

  * time

  * randomness

  * global or external state

**Semantic Guarantees**

Because a pure function has no effects:

* it is referentially transparent

* it may be evaluated zero, one, or many times

* evaluation order does not matter

* it is safe to inline, memoize, reorder, or parallelize

**Call Rules**

A `pure` function:

may call other `pure` functions

**may not** call `side` functions

This restriction is absolute and statically enforced.

**Examples**

```
pure double(n num) : num
  n * 2
```

```
pure factorial(n num, acc num = 1) : num
  n <= 1 -> acc
  _ -> self(n - 1, acc * n)
```

`self()` is the only way to refer to the current function, including for recursive calls.

## 3. Recursion and Purity

Recursion has no impact on purity.

* Recursive calls are semantically equivalent to ordinary function calls

* Tail recursion is a compilation concern, not a language feature

* All recursion is explicit and visible via `self()`

A recursive function is pure if and only if it obeys the purity rules.

## 4. Side Functions

**Definition**

A `side` function may perform **observable effects**, such as:

* input or output

* interaction with external systems

* mutable state

* foreign function calls

Side functions define **effect boundaries** in a program.

**Call Rules**

A `side` function:

* may call both `pure` and other `side` functions

* **may not** be called from a `pure` function

This ensures that effects never leak into pure code.

## 5. Return Values in Side Functions

Side functions are explicit about return values.

* A side function **may return a value**

* A side function **may return nothing**

Rules:

* If a side function returns a value, it **must declare a return type**

* If it returns nothing, **no return type is declared**

* There is no implicit or inferred return type

**Example (no return value)**

```
side printHello()
  printLine('Hello world')
```

**Example (with return value)**

```
side readConfig() : string
  readFile('config.txt')
```

## 6. Design Notes

* Purity is explicit and enforced

* Effects are never implicit

* Pure code remains fully referentially transparent

* Side code clearly marks interaction with the outside world

This strict separation allows Purefun to combine:

* strong semantic guarantees

* aggressive optimization

* predictable behavior

* safe parallel execution

In Purefun, effects are not hidden —
they are **declared, contained, and controlled**.
