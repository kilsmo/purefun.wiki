Higher-order functions are functions that take other functions as parameters, return functions, or both.

In Purefun, functions are first-class values, which makes higher-order programming natural, explicit, and type-safe — without sacrificing purity or predictability.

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

Usage

```
pure inc(n num) : num
  n + 1

# returns 7
applyTwice(inc, 5)
```

The parameter `f` is a function that:

* takes a `num`

* returns a `num`

* is guaranteed to be pure

Because only pure functions can be passed as values, higher-order functions cannot introduce side effects indirectly.

## 2. Anonymous Functions

Anonymous functions are inline function expressions.

Rules

Anonymous functions in Purefun:

* are always pure

* require explicit parameter types

* require an explicit return type

* cannot perform side effects

* cannot call side functions

* may capture values from their lexical scope

There are no exceptions to these rules.

```
Syntax
(paramName type, ...) : returnType
  expression

Examples
(x num) : num
  x + 1

(a num, b num) : num
  a * b
```

Usage with a Higher-Order Function

```
# returns 12
applyTwice(
  (x num) : num
    x + 1,
  10
)
```

Anonymous functions are expressions, not declarations, and may appear anywhere a value is expected.

## 3. Anonymous Functions and Recursion

Anonymous functions may be recursive.

They call themselves using `self()`.

Example: Factorial

```
pure factorial =
  (i int) : int
    i <= 1 -> 1
    _ -> i * self(i - 1)
```

Usage

```
# returns 120
factorial(5)
```

Notes:

* `self()` always refers to the current anonymous function

* Recursion does not affect purity

* All recursive calls are explicit and statically analyzable

## 4. Returning Functions

Functions may return other functions, including anonymous ones.

```
pure makeMultiplier(k num) : (num) : num
  (n num) : num
    n * k
```

```
double = makeMultiplier(2)

# returns 20
double(10)
```

The returned function forms a closure, capturing `k`.

Captured values:

* are immutable

* are fixed at definition time

* cannot be modified or reassigned

## 5. Higher-Order Functions with Recursion

Higher-order functions and recursion compose cleanly.

```
pure applyNTimes(f (num) : num, x num, n num) : num
  n <= 0 -> x
  _ -> self(f, f(x), n - 1)
```

Usage with an Anonymous Function

```
# returns 6
applyNTimes(
  (x num) : num
    x + 2,
  0,
  3
)
```

All functions involved remain:

* pure

* referentially transparent

* free of hidden effects

## 6. Guarantees and Restrictions

Purefun enforces the following guarantees:

* All higher-order functions are fully type-checked

* Anonymous functions are always pure

* Side effects cannot be introduced inline

* Effects must be contained in named side functions

* Captured bindings are immutable

* Recursive and higher-order patterns are predictable and analyzable

## 7. Summary

* Functions are first-class values

* Higher-order functions may take and return functions

Anonymous functions:

* are always pure

* require explicit parameter and return types

* may form closures

Recursion uses `self()` uniformly

Tail recursion applies to both named and anonymous functions

Higher-order and recursive patterns compose naturally, safely, and explicitly