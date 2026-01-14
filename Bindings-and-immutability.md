# Bindings and Immutability

Purefun is a **purely functional, immutable language**.
Values never change, and once a name is bound, it cannot be rebound.

This document explains how bindings work, what immutability means in practice, how scoping and shadowing behave, and how Purefun preserves performance without exposing mutation to the programmer.

---

## 1. Bindings

Purefun uses the **binding operator** `=` to associate a name with a value.

```
x = 10
message = 'Hello'
numbers = List<int>(1, 2, 3)
```

A binding is a **one-time association**:

* The name refers to a value
* The value never changes
* The name can never be rebound

Rebinding is **not allowed**:

```
x = 10
x = 20   # Error
```

Purefun has **no assignments** and **no variables** in the imperative sense — only immutable bindings.

Bindings are used uniformly for:

* Top-level values
* Function parameters
* Local names inside functions
* Pattern destructuring

---

## 2. Immutability Everywhere

All data in Purefun is **immutable by definition**:

* Lists cannot be modified
* Tuples cannot be altered
* Records and ADTs cannot be updated in place
* Strings cannot be changed

To "change" data, you create **new values**:

```
xs = List<int>(1, 2, 3)
ys = concat(xs, List<int>(4))
```

`xs` remains unchanged.
`ys` is a new list value.

Immutability applies uniformly to **all data types**, without exceptions.

---

## 3. Bindings Inside Functions

Function parameters are bindings and are therefore immutable:

```
pure square(x num) : num
  x * x
```

Local bindings inside functions are also immutable:

```
pure distance(x num, y num) : num
  dx = x
  dy = y
  sqrt(dx * dx + dy * dy)
```

There is no notion of updating `dx` or `dy`.
Each name is bound exactly once.

Purefun does not distinguish between:

* parameters
* local bindings
* top-level bindings

All follow the same rules.

---

## 4. Pattern Bindings

Bindings are commonly introduced through **pattern destructuring**:

```
(x, y) = (3, 7)
```

Both `x` and `y` are bound exactly once.

Patterns can appear anywhere a binding is allowed:

```
pure addPair((a, b)) : num
  a + b
```

Pattern bindings follow the same immutability rules as all other bindings.

---

## 5. Shadowing

Purefun allows **lexical shadowing**, where an inner binding uses the same name as an outer one:

```
x = 10

pure f() : num
  x = 20   # shadows outer x
  x + 1
```

This does **not** mutate the outer `x`.

Rules:

* Shadowing creates a new binding
* The outer binding remains unchanged
* Scope determines which binding is visible

Shadowing is legal but should be used sparingly for clarity.

---

## 6. No Mutation, Anywhere

Purefun intentionally excludes:

* mutable variables
* assignment statements
* in-place updates
* reference mutation

There is **no syntax** and **no escape hatch** for mutation.

All observable behavior is:

* pure
* deterministic
* referentially transparent

---

## 7. Compiler Optimizations (Invisible to the Programmer)

Although Purefun is semantically immutable, the compiler may internally use:

* in-place updates
* destructive list construction
* reference reuse
* single-writer optimizations

These optimizations are:

* provably safe
* not observable
* never exposed in the language

This allows Purefun to combine:

* the reasoning simplicity of immutability
* the performance of low-level mutation
* strict functional semantics

From the programmer’s perspective, **everything remains immutable**.

---

## 8. Why Pure Immutability?

Immutability in Purefun enables:

* simpler mental models
* elimination of aliasing bugs
* safe parallelism
* predictable execution
* easier debugging and testing
* strong compiler optimizations

Immutability is not a restriction — it is the foundation of clarity and safety.

---

## 9. Summary

* `=` introduces immutable bindings
* Names are bound exactly once
* There is no reassignment or mutation
* All data is immutable
* Shadowing is lexical and non-mutating
* Pattern bindings follow the same rules
* Compiler optimizations never affect semantics

In Purefun, **values do not change — only names and structure do**.
