Closures and scoping are essential concepts in functional programming.
Purefun keeps them simple, explicit, and predictable.

## 1. Lexical Scoping

Purefun uses **lexical (static) scoping**, which means:

* A function can access bindings defined in its surrounding scope.

* This access is fixed at **definition time**, not call time.

Example:

```
x = 10

pure addX(n num) : num
  x + n
```

`addX(5)` always returns `15`, because it captures `x` from the surrounding scope.

## 2. What Is a Closure?

A **closure** is a function together with the bindings it captures from its defining environment.

In Purefun:

* Named functions can form closures

* Anonymous functions can form closures

* Functions returned from functions carry their captured bindings with them

* Anonymous functions may use self() for recursion, even when capturing values

Example — a simple closure:

```
pure makeAdder(x num) : (num) : num
  (y num) : num
    x + y
```

Usage:

```
add10 = makeAdder(10)
add10(5)   # -> 15
```

The returned anonymous function **captures** `x`.

## 3. Closures with Anonymous Functions

Anonymous functions fully support closures and are always pure.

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

The anonymous function captures `x` from the surrounding lexical scope.

## 4. Recursive Anonymous Closures (`self()`)

Anonymous functions can call themselves using `self()`, allowing closures to be both:

* recursive

* environment-capturing

Example — recursive anonymous function:

```
counter =
  (n num) : num
    n <= 0 -> 0
    _ -> 1 + self(n - 1)
```

With a captured variable:

```
bonus = 3

counterWithBonus =
  (n num) : num
    n <= 0 -> bonus
    _ -> 1 + self(n - 1)
```

The closure captures `bonus` while remaining fully recursive.

5. Closures Returning Environment-Carrying Functions

Purefun has immutable values, but closures allow functions to carry private, immutable data.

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

checkAge(25)   # -> true
checkAge(500)  # -> false
```

`checkAge` permanently captures `min` and `max`.

## 6. Scoping Guarantees

* Purefun uses **lexical scoping only**

* There is **no dynamic scoping**

* Captured bindings are immutable

* Closures are predictable and referentially transparent