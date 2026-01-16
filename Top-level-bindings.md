Top-level bindings introduce **immutable names at the module** level.

They live in the **declaration phase of the file**, alongside type and function declarations.

Top-level bindings are used to define **constants and reusable** values that may be referenced by functions and types declared later in the file.

## 1. Syntax

`name = expression`

Where:

* `name` — the identifier being bound

* `expression` — any **pure expression** (no side effects)

Bindings are **immutable**.

Reassignment is not allowed.

## 2. Semantics

## 2.1 Evaluation

* Top-level bindings are **evaluated once**, during the declaration phase

* Their values are fixed for the lifetime of the program

### 2.2 Visibility and Order

Top-level bindings are available to:

* Functions declared **after** the binding

* Types declared **after** the binding

* All expressions in the execution phase

**Order matters**:

Declarations can only capture bindings that appear **earlier** in the file

A binding only affects declarations that follow it

## 3. File Phases

Purefun files are processed in **two ordered phases**:

**Declaration Phase**

Used to introduce reusable members.

Includes:

* type definitions

* function declarations

* top-level bindings

Rules:

* Declarations are processed **in source order**

This is the **only phase** where reusable top-level bindings may be declared

** Execution Phase**

Used for evaluation and effects.

Includes:

* top-level expressions

* I/O

* side-effecting expressions

Rules:

* No new bindings may be declared

* All bindings from the declaration phase are visible

## 4. Examples

### 4.1 Simple Constants

```
pi = 3.14159
maxItems = 100
```

### 4.2 Using Bindings in Functions

```
pi = 3.14159

pure circleArea(r num) : num
  pi * r * r
```

`circleArea` captures `pi` from the declaration phase.

### 4.3 Closures with Top-Level Bindings

```
bonus = 5

pure addBonus(n num) : num
  n + bonus
```

Usage (execution phase):

```
# returns 15
addBonus(10)
```

The function forms a closure over the top-level binding `bonus`.

## 5. Using Bindings in the Execution Phase

Bindings declared in the declaration phase may be used freely in the execution phase:

```
pi = 3.14

printLine("Pi is " + pi)
```

This enforces a clean separation:

**Declaration phase** → structure and reuse

**Execution phase** → evaluation and effects

## 6. Restrictions & Guarantees

* Top-level bindings must be **pure**

* They cannot perform I/O or other side effects

* They are evaluated **exactly once**

* They are immutable and never re-evaluated

* They participate in lexical scoping and closures

## 7. Best Practices ✅

* Keep constants and reusable values in the declaration phase

* Declare bindings **before** the functions that depend on them

* Use the execution phase only for evaluation and side effects

* Never attempt reassignment — bindings are immutable by design

## 8. Summary

* Top-level bindings bind immutable names at module scope

* They exist only in the **declaration** phase

* They are evaluated once, in source order

* Order determines visibility

* They integrate cleanly with lexical scoping and closures

* Declaration and execution are strictly separated
