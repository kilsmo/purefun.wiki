Closures and scoping are core to Purefun’s functional model.
Purefun keeps them **lexical, explicit, immutable, and capability-aware**.

## 1. Lexical Scoping

Purefun uses **lexical (static) scoping**.

This means:

* A function can access bindings that are **in scope at the point where the function is defined**

* What a function captures is fixed at **definition time**, not at call time

* Later rebindings or shadowing do not affect already-defined functions

Example:

```
x = 10

pure addX(n num) : num
  x + n
```

Calling:

```
addX(5)   # -> 15
```

`addX `permanently captures `x = 10` from its defining environment.

## 2. What Is a Closure?

A **closure** is a function together with the immutable bindings it captures from its lexical environment.

In Purefun:

* Named functions can form closures

* Anonymous functions can form closures

* Functions returned from other functions carry their captured bindings with them

* Captured bindings are immutable and fixed for the lifetime of the closure

Closures do **not** capture:

* Future bindings

* Runtime call-site variables

* Values introduced later in the file

## 3. Closures and Capabilities

Functions may capture:

* Earlier bindings

* Other functions

* Types

* **Capabilities explicitly bound via members in a section** (`fun:`, `atom:`, `ppm:`, `:`)

They may not *capture*:

* Bindings introduced later

* Top-level execution bindings

* Capabilities that are not explicitly bound

This ensures that closures are:

* Explicit in what they depend on

* Predictable

* Safe to reason about

## 4. Closures with Anonymous Functions

Anonymous functions are expressions and fully support closures.
They are always **pure*.

Example:

```
x = 2

doublePlusX =
  (n num) : num
    n * 2 + x
```

Calling:

```
doublePlusX(5)   # -> 12
```

The anonymous function captures `x` from its lexical scope.

## 5. Recursive Closures and `self()`

Anonymous functions may be recursive using `self()`.

This allows closures to be both:

* recursive

* environment-capturing

Example — recursive anonymous function:

```
counter =
  (n num) : num
    n <= 0 -> 0
    _ -> 1 + self(n - 1)
```

With captured values:

```
bonus = 3

counterWithBonus =
  (n num) : num
    n <= 0 -> bonus
    _ -> 1 + self(n - 1)
```

The closure captures `bonus` while remaining recursive.

Notes:

* `self()` always refers to the **current anonymous function**

* Captured bindings remain immutable and fixed

## 6. Closures Returning Functions

Closures allow functions to carry private, immutable data.

This is the primary mechanism for abstraction and configuration in Purefun.

Example — function factory:

```
pure rangeChecker(min num, max num) : (num) : bool
  (n num) : bool
    n < min -> false
    n > max -> false
    _ -> true
```

Usage:

```
checkAge = rangeChecker(0, 120)

checkAge(25)    # -> true
checkAge(500)   # -> false
```

`checkAge` permanently captures `min` and `max`.

## 7. Scoping Guarantees

* Purefun guarantees:

* **Lexical scoping only**

* No dynamic scoping

* No rebinding of captured values

* No mutation of captured state

* Closures are referentially transparent

As a result:

* Closures are predictable

* Reasoning is local

* Behavior does not depend on call context

* Functional composition remains safe and explicit