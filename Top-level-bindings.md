Top-level bindings introduce **immutable names at the module level**.

They live in the **Declarations section (Section 2)** alongside functions and type definitions.

Top-level bindings are used to define **constants and reusable values** that may be referenced by functions and types within the same module.

## 1. Syntax

```
name = expression
```

Where:

* `name` — the identifier being bound

* `expression` — any **pure expression** (no side effects)

Bindings are **immutable**.

Reassignment is not allowed.

## 2. Semantics

### 2.1 Evaluation

* Top-level bindings are **evaluated once**, at module load time

* Their values are then fixed for the lifetime of the program

### 2.2 Visibility

Top-level bindings are available to:

Functions declared **after** the binding in Section 2

Types declared in Section 2

**Order matters**:

* Functions declared **before** a binding cannot capture it

* A binding only affects declarations that appear later in the file

### 2.3 Section Rules

Purefun files are structured into sections:

* **Section 2 — Declarations**

  * types

  * functions

  * top-level bindings

Section 3 — Top-Level Expressions

* execution

* I/O

* side-effecting expressions

Rules:

Section 3 cannot declare bindings

Bindings declared in Section 2 are visible in Section 3

Section 2 is the only place for reusable top-level bindings

## 3. Examples

### 3.1 Simple Constants
```
pi = 3.14159

maxItems = 100

3.2 Using Bindings in Functions
pi = 3.14159

pure circleArea(r num) : num
  pi * r * r


circleArea captures pi from Section 2.

3.3 Closures with Top-Level Bindings

```
bonus = 5

pure addBonus(n num) : num
  n + bonus
```

Usage:

addBonus(10)   # returns 15


The function forms a closure over the top-level binding bonus.

## 4. Using Bindings in Top-Level Expressions (Section 3)

Bindings declared in Section 2 may be used in Section 3:

```
pi = 3.14

printLine("Pi is " + pi)


This enforces a clean separation:

Section 2 → declarations (types, functions, bindings)

Section 3 → execution and side effects

## 5. Restrictions & Guarantees
```

* Top-level bindings must be pure

* They cannot perform I/O or other side effects

* They are evaluated exactly once

* They are immutable and never re-evaluated

* They participate in lexical scoping and closures

6. Best Practices ✅

* Keep constants and reusable values in Section 2

* Declare bindings before the functions that depend on them

* Use Section 3 only for execution and side effects

* Never attempt reassignment — bindings are immutable by design

## 7. Summary

Top-level bindings bind immutable names at module scope

* They live only in Section 2

* They are evaluated once at module load

* Order matters for visibility

* They integrate cleanly with closures and lexical scoping

* Declarations and execution remain strictly separated

Rules:

Section 3 cannot declare bindings

Bindings declared in Section 2 are visible in Section 3

Section 2 is the only place for reusable top-level bindings