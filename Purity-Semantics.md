## 1. Overview

Every function in Purefun is explicitly annotated as one of:

* `pure` — no side effects, fully deterministic

* `side` — may perform side effects (I/O, state, external interaction)

These annotations define the function’s **semantic guarantees** and are enforced by the compiler.

There is no default purity.

## 2. Pure Functions

**Definition**

A `pure` function:

* has **no side effects**

* always produces the same output for the same input

* cannot observe time, randomness, I/O, or external state


**Implications**

* Safe to execute in parallel

* Safe to memoize, inline, and reorder

* Cannot call `side` functions

* May call other `pure` functions freely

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

`self()` is used for recursive calls, including in anonymous functions.

## 3. Recursion and Purity

* Recursive calls do not affect purity

* Tail recursion is an optimization concern, not a semantic feature

* All recursion is expressed explicitly via `self()`

## 4. Side Functions

**Definition**

A `side` function may perform observable effects, including:

* I/O

* mutation

* FFI calls

* interaction with the external world

**Restrictions**

* Cannot be called from `pure` functions

* May call both `pure` and other `side` functions

* Must still have a well-defined return type

**Side Function Return Values**

* A side function **may or may not return a value**.

* If a side function **does not return a value**, it **must not** declare a return type.

* If a side function **returns a value**, its return type **must be explicitly declared**.

* There is **no implicit return type** visible to the programmer.

**Example**

```
side printHello()
  printLine("Hello world")
```

## 5. Notes

* Side functions explicitly mark effect **boundaries**

* Effects are never implicit

* Pure code remains referentially transparent

* This separation enables safe parallelism, reasoning, and optimization

