Top-level bindings introduce immutable names at the module level. In Purefun, they live in the Declarations section (Section 2) alongside function and type definitions.

## 1. Syntax

`name = expression`

* `name` is the identifier being bound.

* `expression` must be pure (no side effects).

* The binding is immutable.

## 2. Semantics

* Evaluated once at program load.

Available to:

* functions declared in the same section (Section 2)

* types declared in the same section

* Order matters: functions declared before a binding cannot capture it.

* Top-level expressions in Section 3 cannot create bindings for Section 2 functions — Section 2 is the only place for reusable top-level bindings.

## 3. Examples

```
// Simple constant
pi = 3.14159
maxItems = 100

// Used in functions

pi = 3.14159

pure circleArea(r num) : num
  pi * r * r
```

Here, circleArea captures `pi` from the Declarations section.

* Closures with bindings

```
bonus = 5

pure addBonus(n num) : num
  n + bonus

addBonus(10) → 15
```

## 4. Notes

Bindings in Section 2 are immutable; reassignment is not allowed.

Using bindings from Section 2 in Section 3 (top-level expressions) is allowed:

```
pi = 3.14

printLine('Pi is ' + pi)
```

This keeps Sections 2 and 3 clearly separated:

* Section 2 → declarations (types, functions, bindings)

* Section 3 → executable top-level expressions

✅ Best Practices

* Keep all top-level constants and reusable values in Section 2.

* Declare functions after the bindings they rely on.

* Use Section 3 only for execution, I/O, or side-effecting actions.
