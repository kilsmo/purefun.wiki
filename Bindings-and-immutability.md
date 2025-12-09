Purefun is a purely immutable, functional language.
Values never change, and once a name is bound, it cannot be rebound.

This page explains how names are bound to values, how immutability shapes the language, and how the compiler may internally optimize using mutation—without exposing it to the programmer.

## 1. Bindings

Purefun uses the **binding operator** `=` to associate a name with a value.

```
x = 10
message = "Hello"
numbers = [1, 2, 3]
```

A binding is a one-time association:

* The name `x` refers to the value `10`

* Rebinding (`x = 20`) is not allowed

* Assignments do not exist in Purefun

This applies equally to:

* top-level bindings

* function parameters

* pattern bindings

## 2. Immutability Everywhere

All data in Purefun is immutable:

* Lists cannot grow or shrink

* Tuples cannot be modified

* Records/ADTs cannot be altered after creation

* Strings cannot be changed

To “modify” data, you construct new values:

```
xs = [1, 2, 3]
ys = xs ++ [4]
```

# 3. Bindings Inside Functions

Function parameters are also immutable:

```
pure square(x num) : num
  x * x
```

Bindings created inside the function are also immutable:

```
pure distance(x num, y num) : num
  dx = x - 0
  dy = y - 0
  sqrt(dx * dx + dy * dy)
```

There is no concept of a “variable” in the traditional sense — only **names bound to values**.

## 4. Shadowing

Purefun allows shadowing of names, which is common in functional languages.

```
x = 10

pure f() : num
  x = 20     // shadows outer x
  x + 1
```

This does **not** mutate the original binding—within the function, `x` simply refers to a different value.

Shadowing is a useful but optional feature; excessive shadowing is discouraged for clarity.

## 5. Internal Compiler Optimization (Optional Section)

Purefun guarantees **semantic immutability**, but its implementation is free to use:

* destructive updates under the hood

* in-place list operations

* reference counting tricks

* single-writer optimizations

…whenever these changes are provably safe and do not affect observable behavior.

This means Purefun can offer:

* the simplicity of immutability

* the performance of mutation

…without the programmer ever needing to think about state changes.

This is entirely invisible to Purefun code.
Program semantics remain pure and referentially transparent.

## 6. Why Pure Immutability?

Purefun’s immutability provides:

* easier reasoning

* elimination of aliasing bugs

* safe parallel execution

* simpler debugging

* predictable behavior

Combined with smart compiler optimizations, immutability becomes both **safe** and **fast**.

## 7. Summary

* `=` is the **binding operator**

* Bindings are immutable

* There is **no mutability** in the language

* Changes to data produce **new values**

* Compiler may optimize using mutation, but only internally

* Immutability ensures simplicity and safety