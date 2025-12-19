Closures and scoping are essential concepts in functional programming. Purefun keeps them simple and predictable.

## 1. Lexical Scoping

Purefun uses **lexical (static) scoping**, which means:

* A function can access variables defined in its surrounding scope.

* This access is fixed at definition time, not call time.

Example:

```
x = 10

pure addX(n num) : num
  x + n
```

Here, `addX(5)` always returns `15`, because it captures `x` from the surrounding scope.

## 2. What Is a Closure?

A **closure** is what you get when a function “remembers” variables from its environment.

In Purefun:

* **Named functions** can form closures.

* **Anonymous** functions can form closures.

* Functions returned from functions carry their captured state with them.

* Anonymous functions may use `self()` to be recursive even when closed over variables.

Example — a simple closure:

```
pure makeAdder(x num) : func
  pure(y num) : num
    x + y
```

Usage:

```
add10 = makeAdder(10)
add10(5) // -> 15
```

The returned anonymous function **captures** `x`.

## 3. Closures With Anonymous Functions

Anonymous functions fully support closures:

```
x = 2

doublePlusX =
  pure(n num) : num
    n * 2 + x
```

Calling:

```
doublePlusX(5) // -> 12
```

The closure captures `x` from the outer scope.

## 4. Recursive Anonymous Closures (Using `self()`)

Because anonymous functions can call `self()`, closures can be:

* recursive

* environment-capturing

Example — recursive closure:

```
counter =
  pure(n num) : num
    n <= 0 -> 0
    _ -> 1 + self(n - 1)
```

Now with a captured variable:

```
bonus = 3

counterWithBonus =
  pure(n num) : num
    n <= 0 -> bonus
    _ -> 1 + self(n - 1)
```

The recursive anonymous function now **captures** `bonus`.

## 5. Closures Returning Stateful Functions

Purefun has immutable values, but closures let you create functions that carry private data.

Example — function factory:

```
pure rangeChecker(min num, max num) : func
  pure(n num) : bool
    n < min -> false
    n > max -> false
    _ -> true
```

Usage:

```
checkAge = rangeChecker(0, 120)

checkAge(25)  // -> true
checkAge(500) // -> false
```

`checkAge` holds on to `min` and `max`.

Closures always follow lexical scoping only — no dynamic scoping.
