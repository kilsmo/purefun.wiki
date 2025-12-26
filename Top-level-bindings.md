Top-level bindings introduce immutable names at the module level.
They live in the Declarations section (Section 2) alongside functions and type definitions.

Top-level bindings provide constants or reusable values for functions and types in the same module.

## 1. Syntax

```
name = expression

name — identifier being bound

expression — any **pure expression** (no side effects)
````

Bindings are **immutable**; reassignment is not allowed

## 2. Semantics

* **Evaluated once at program load**

* Available to:

* * Functions declared after the binding in Section 2

* * Types declared in Section 2

Order matters:

* Functions **declared before** a binding cannot capture it

Section 3 (top-level executable expressions) **cannot declare bindings for Section 2 functions**

Section 2 is the only place for reusable top-level bindings

## 3. Examples

**Simple Constants**

```
pi = 3.14159
````

```
maxItems = 100
```

Using Bindings in Functions

```
pi = 3.14159

pure circleArea(r num) : num
  pi * r * r
```

```circleArea captures pi from Section 2

Closures with Top-Level Bindings
bonus = 5
```

```
pure circleArea(r num) : num
  pi * r * r
pure addBonus(n num) : num
  n + bonus

addBonus(10)   # returns 15
```

## 4. Using Bindings in Top-Level Expressions (Section 3)

Bindings from Section 2 can be used in Section 3 for execution or side effects:

pi = 3.14

printLine('Pi is ' + pi)


Keeps declarations and execution clearly separated:

Section 2 → declarations (types, functions, bindings)

Section 3 → top-level expressions and side effects

## 5. Best Practices ✅

Keep constants and reusable values in Section 2

Declare functions after the bindings they rely on

Use Section 3 only for execution, I/O, or side-effecting actions

Bindings are immutable; never attempt reassignment

