Higher-order functions are functions that **take other functions** as parameters or **return functions**.
Because Purefun treats functions as values, these patterns are natural and expressive.

Purefun supports both **named functions** and **anonymous functions**, and both can be recursive.

## 1. Passing Functions as Arguments

Functions can be passed just like any other value.

```
pure applyTwice(f (num) : num, x num) : num
  f(f(x))
```

Usage:

```
pure inc(n num) : num
  n + 1

applyTwice(inc, 5) // returns 7
```

## 2. Anonymous Functions

Anonymous functions require explicit parameter types and an explicit return type.
Purity (`pure` / `side`) is inferred for anonymous functions.

Anonymous functions must declare explicit parameter types and an explicit return type.
The function’s purity (`pure` or `side`) is inferred from its implementation.
Anonymous functions allow inline function expressions without naming them.

**Syntax**

(paramName type, ...) : returnType
  expression

Examples:

```
(x num) : num
  x + 1
```

```
(a num, b num) : num
  a * b
```

```
(n num) : num
  n * 2
```

Usage with applyTwice:

** Usage with higher-order functions **

```
applyTwice(
  (x num) : num
    x + 1,
  10
)
```

This returns 12.

```
applyTwice((x) x + 1, 10) // returns 12
```

## 3. Anonymous Functions and Recursion

Anonymous functions can call themselves using the `self()` keyword, just like named functions.

Example: anonymous factorial

```
pure factorial =
  (i int) : int
    i <= 1 -> 1
    _ -> i * self(i - 1)
```

Usage:

```
factorial(5) // 120
```

## 4. Returning Functions

Functions can return other functions, including anonymous ones.

```
pure makeMultiplier(k num) : (num) : num
  (n num) : num
    n * k
```

Usage:

```
double = makeMultiplier(2)
double(10) // 20
```

Anonymous functions automatically close over values in scope.

## 5. Higher-Order Functions with Recursion

Recursive higher-order functions work as expected.

```
pure applyNTimes(f (num) : num, x num, n num) : num
  n <= 0 -> x
  _ -> self(f, f(x), n - 1)
```

Anonymous function usage:

```
applyNTimes(
  (x num) : num
    x + 2,
  0,
  3
) // returns 6
```

## 6. Summary

* Purefun supports first-class functions.

* Higher-order functions can take and return functions.

* Anonymous functions provide inline logic with explicit parameter and return types.

* Anonymous functions support recursion via self().

* Tail recursion works with both named and anonymous functions.

* Recursive and higher-order patterns compose cleanly.

