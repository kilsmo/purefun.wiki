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
