Higher-order functions are functions that take other functions as parameters or return functions.
In Purefun, functions are first-class values, making higher-order patterns natural and expressive.

Purefun supports:

** Named functions

** Anonymous functions

** Recursive functions (both named and anonymous)

** 1. Passing Functions as Arguments

Functions can be passed just like any other value:

```
pure applyTwice(f (num) : num, x num) : num
  f(f(x))
```

Usage:

```
pure inc(n num) : num
  n + 1

applyTwice(inc, 5)   # returns 7
```

## 2. Anonymous Functions

* Anonymous functions are inline function expressions.

Requirements:

* Explicit parameter types

* Explicit return type

* Purity (pure or side) is inferred automatically

Syntax
```
(paramName type, ...) : returnType expression

Examples

```
(x num) : num
  x + 1
```

(a num, b num) : num
  a * b

(n num) : num
  n * 2


Usage with applyTwice:

applyTwice(
  (x num) : num
    x + 1,
  10
)   # returns 12


Note: You can also write shorter inline forms if all parameter types can be inferred:

applyTwice((x) x + 1, 10)   # returns 12

### 3. Anonymous Functions and Recursion

Anonymous functions can call themselves using self(), just like named functions.

Example: factorial

```
pure factorial =
  (i int) : int
    i <= 1 -> 1
    _ -> i * self(i - 1)
```

Usage:

```
factorial(5)   # 120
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
double(10)   # 20
```

Anonymous functions automatically close over values in scope, creating closures.

## 5. Higher-Order Functions with Recursion

Recursive higher-order functions work seamlessly:

```
pure applyNTimes(f (num) : num, x num, n num) : num
  n <= 0 -> x
  _ -> self(f, f(x), n - 1)
```

Usage with an anonymous function:

applyNTimes(
  (x num) : num
    x + 2,
  0,
  3
)   # returns 6

## 6. Summary

* Functions are **first-class values in Purefun

* Higher-order functions can **take and return functions**

* Anonymous functions allow **inline logic** with explicit types
                     
* Anonymous functions support **recursion via** `self()`

* **  Tail recursion ** works for both named and anonymous functions

* Recursive and higher-order patterns compose cleanly

This version is now consistent with Purefun’s immutability, pattern matching, and self()-based recursion principles.