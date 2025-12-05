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

Anonymous functions allow inline function expressions without naming them.

**Syntax**
`(params) expr`

or with explicit return type:

`(params) : type expr`

Examples:

```
(x) x + 1
(a, b) a * b
(n) : num n * 2
```

Usage with applyTwice:

```
applyTwice((x) x + 1, 10) // returns 12
```

## 3. Anonymous Functions and Recursion

Anonymous functions can call themselves using the `self()` keyword, just like named functions.

Example: anonymous factorial

```
pure factorial =
  (n)
    n <= 1 -> 1
    _ -> n * self(n - 1)
```

Usage:

```
factorial(5) // 120
```

**Tail-recursive anonymous function**

```
tail sumTo =
  (n, acc = 0)
    n <= 0 -> acc
    _ -> self(n - 1, acc + n)
```

Usage:

```
sumTo(100) // 5050
```

## 4. Returning Functions

Functions can return other functions, including anonymous ones.

```
pure makeMultiplier(k num) : (num) : num
  (n) n * k
```

Usage:

```
double = makeMultiplier(2)
double(10) // 20
```

Anonymous functions automatically close over values in scope.

## 5. Higher-Order Functions with Recursion

Recursive higher-order functions work as expected:

```
pure applyNTimes(f (num) : num, x num, n num) : num
  n <= 0 -> x
  _ -> self(f, f(x), n - 1)
```

Anonymous function usage:

```
applyNTimes((x) x + 2, 0, 3) // returns 6
```

## 6. Summary

* Purefun supports first-class functions.

* Higher-order functions take or return functions.

* Anonymous functions provide inline logic.

* Anonymous functions **fully support recursion** via `self()`.

* Tail recursion works with both named and anonymous functions.

* Recursive and higher-order patterns compose cleanly.
