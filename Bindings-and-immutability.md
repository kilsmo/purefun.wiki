# Bindings and Immutability

Purefun is a purely immutable, functional language.  
Values never change, and once a name is bound, it cannot be rebound.

This page explains how names are bound to values, how immutability shapes the language, and how the compiler may internally optimize using mutation—without exposing it to the programmer.

---

## 1. Bindings

Purefun uses the **binding operator** `=` to associate a name with a value.

```
x = 10
message = "Hello"
numbers = [1, 2, 3]
```

* A binding is a one-time association:

* The name `x` refers to the value 10

* Rebinding (`x = 20`) is **not allowed**

Traditional assignments do not exist in Purefun

This applies equally to:

* Top-level bindings

* Function parameters

* Pattern bindings

## 2. Immutability Everywhere

All data in Purefun is **immutable**:

* Lists cannot grow or shrink

* Tuples cannot be modified

* Records / ADTs cannot be altered after creation

* Strings cannot be changed

To “modify” data, you construct new values:

```
xs = [1, 2, 3]
ys = xs ++ [4]
```

## 3. Bindings Inside Functions

Function parameters are immutable:

```
pure square(x num) : num
  x * x
```

Bindings created inside a function are also immutable:

```
pure distance(x num, y num) : num
  dx = x - 0
  dy = y - 0
  sqrt(dx * dx + dy * dy)
```

There is no concept of a “variable” in the traditional sense—only names bound to values.

## 4. Shadowing

Purefun allows shadowing of names, common in functional languages:

```
x = 10

pure f() : num
  x = 20     # shadows outer x
  x + 1
```

This does not mutate the original binding.

Within the function, `x` simply refers to a different value.

Shadowing is optional; excessive use is discouraged for clarity.

## 5. Internal Compiler Optimization (Optional)

Purefun guarantees semantic immutability, but the compiler may internally use:

* Destructive updates

* In-place list operations

* Reference counting tricks

* Single-writer optimizations

These optimizations are provably safe and do not affect observable behavior.
This allows Purefun to combine:

* Simplicity of immutability

* Performance of mutation

* Program semantics remain pure and referentially transparent.

6. Why Pure Immutability?

Purefun’s immutability provides:

* Easier reasoning about code

* Elimination of aliasing bugs

* Safe parallel execution

* Simpler debugging

* Predictable behavior

* Combined with smart compiler optimizations, immutability is both safe and fast.

## 7. Summary

* `=` is the binding operator

* Bindings are immutable

* There is no mutability in the language

* Changes to data produce new values

* Compiler may optimize internally using mutation

* Immutability ensures simplicity, safety, and predictable behavior
