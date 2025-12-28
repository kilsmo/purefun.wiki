Higher-Order Functions

Higher-order functions are functions that **take other functions as parameters, return functions**, or both.

In Purefun, functions are **first-class values**, which makes higher-order programming natural, explicit, and type-safe—without sacrificing purity or predictability.

Purefun supports:

* Named functions

* Anonymous functions

* Recursive functions (named and anonymous)

## 1. Passing Functions as Arguments

Functions can be passed like any other value.

```
pure applyTwice(f (num) : num, x num) : num
  f(f(x))
```

**Usage**

```
pure inc(n num) : num
  n + 1

applyTwice(inc, 5)   # returns 7
```

The parameter `f` is a function that:

* takes a num

* returns a num

* is guaranteed to be pure

## 2. Anonymous Functions

Anonymous functions are inline function expressions.

**Rules**

Anonymous functions in Purefun:

* are **always pure**

* require **explicit parameter types**

* require an **explicit return type**

* cannot perform side effects

* cannot call `side` functions

There are **no exceptions** to these rules.

**Syntax**

```
(paramName type, ...) : returnType
  expression
```

**Examples**

```
(x num) : num
  x + 1

(a num, b num) : num
  a * b

(n num) : num
  n * 2
```

**Usage with a Higher-Order Function**

```
applyTwice(
  (x num) : num
    x + 1,
  10
)   # returns 12
```

Anonymous functions are expressions, not declarations, and may appear anywhere a value is expected.

## 3. Anonymous Functions and Recursion

Anonymous functions can be recursive.

They call themselves using `self()`, just like named functions.

Example: Factorial

```
pure factorial =
  (i int) : int
    i <= 1 -> 1
    _ -> i * self(i - 1)
```

**Usage**

```
factorial(5)   # returns 120
```

## 4. Returning Functions

Functions may return other functions, including anonymous ones.

```
pure makeMultiplier(k num) : (num) : num
  (n num) : num
    n * k
```

**Usage**

```
double = makeMultiplier(2)
double(10)   # returns 20
```

Anonymous functions automatically close over values in scope, forming closures.

## 5. Higher-Order Functions with Recursion

Higher-order functions and recursion compose cleanly.

```
pure applyNTimes(f (num) : num, x num, n num) : num
  n <= 0 -> x
  _ -> self(f, f(x), n - 1)
```

Usage with an Anonymous Function
```
applyNTimes(
  (x num) : num
    x + 2,
  0,
  3
)   # returns 6
```

## 6. Summary

* Functions are first-class values in Purefun

* Higher-order functions can take and return functions

* Anonymous functions allow inline logic with explicit types

* Anonymous functions support recursion via `self()`

* Tail recursion works for both named and anonymous functions

* Recursive and higher-order patterns compose naturally and safely
