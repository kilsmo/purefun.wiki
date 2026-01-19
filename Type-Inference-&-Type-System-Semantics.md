Purefun uses a **static, sound, and deliberately minimal type system** designed for clarity, predictability, and long-term maintainability.

All *named* functions declare complete type signatures.
All *internal* expressions rely on local type inference.

The type system is tightly integrated with Purefun’s purity model:
**effects are explicit, types are stable, and inference never hides behavior.**

## 1. Overview of the Type System

Purefun’s type system has the following properties:

* **Static typing**
  All types are known and checked at compile time.

* **Required signatures for named functions**
  Every named function declares parameter and return types.

* **Lowercase primitive types**
`int`, `num`, `bool`, `string`

* **PascalCase named types**
`User`, `List<T>`, `Maybe<T>`

* **Local type inference only**
No global or backward inference.

* **No expression-level type annotations**
Types are declared only at boundaries.

* **Parametric polymorphism**
For functions and algebraic data types.

* **Purity-aware typing**
The type system and purity rules are aligned but orthogonal.

**Design principle**

**Explicit at boundaries. Inferred inside. Always predictable.**

## 2. Function Signatures (Required)

Every named function must declare a full type signature.

```
pure sum(a int, b int): int
  a + b
```

Function signatures serve as:

* API contracts

* Documentation

* Compilation boundaries

* Versioning anchors

**Side Functions**

Side functions are explicitly marked:

```
side logMessage(msg string)
  print(msg)

side readLine(): string
  io.read()
```

Rules:

* `pure` functions **cannot** call `side` functions

* `side` functions **may** call both `pure` and `side` functions

* Side functions may return a value or return nothing

Purity is enforced semantically, not syntactically.

## 3. Local Type Inference

Inside function bodies, all variables and expressions are inferred.

```
pure double(x int): int
  # y inferred as int
  y = x * 2

  # msg inferred as string
  msg = 'hi!'

  y
```

Properties:

* No `: type` allowed on local bindings

* Inference is **single-pass and local**

* The compiler never infers types backward from the return type

This avoids fragile inference chains and improves error locality.

## 4. Anonymous Function Type Inference

Anonymous functions rely entirely on context for typing.

```
pure applyTwice(f, x)
  f(f(x))

result =
  applyTwice(n -> n + 1, 10)
```

Here:

`n` is inferred as `int`

`f` is inferred as `int -> int`

If no context exists:

```
f = x -> x
```

This is a compile error.

**Reason:**

There is no contextual type to infer `x`.

**Resolution**

Lift the logic into a named function with an explicit signature:

```
pure identity(x T): T
  x
```

Anonymous functions are intentionally limited to avoid implicit polymorphism.

## 5. Parametric Polymorphism (Generics)

Purefun supports parametric polymorphism for:

* Algebraic data types

* Function signatures

**ADT Example**

```
type List<T>
  Empty
  Node(value T, rest List<T>)
```

** Polymorphic Function**

```
pure map(list List<T>, f T -> U): List<U>
  ...
```

Rules:

* Type parameters are **always declared explicitly**

* Callers never specify type arguments

* Type arguments are inferred at call sites

* Generics appear only in declarations and signatures

No generics appear in expressions.

## 6. Type Generalization

Type variables are generalized **only at explicit boundaries**:

* Function signatures

* ADT declarations

Example:

```
pure makePair(a A, b B): (A, B)
  (a, b)
```

Local bindings are **monomorphic**:

```
x = []
```

Here, `x` is a single concrete list type, not a generic one.

If polymorphism is required, the logic must be lifted into a function.

This avoids the surprising behaviors and complexity found in more aggressive inference systems.

## 7. Type Checking Rules

### 7.1 Purity Enforcement

* `pure` → may call only pure functions

* `side` → may call pure or side functions

* Purity affects **what may be called**, not how types are written

### 7.2 Exhaustive Pattern Matching

Pattern matching is indentation-based and must be total:

```
value
  Some(x) -> x
  None    -> 0
```

Missing cases are compile-time errors.

There is no default or catch-all case.

### 7.3 No Implicit Conversions

Purefun performs **no implicit type coercions**:

* `int` is not converted to `num`

* `bool` is not comparable to int

* String concatenation applies only to strings

All conversions must be explicit.

### 7.4 Unused Bindings

The compiler emits warnings for:

* Unused local variables

* Unused parameters

* Unused functions (unless internal to a module)

Warnings are non-fatal but intentional.

## 8. Type Aliases

Type aliases improve readability:

```
type UserId = int
type Score  = int
```

Aliases:

* Do not create new semantic types

* Have no runtime cost

* Exist purely for clarity

They are fully transparent to the type checker.

## 9. Error Messages & Diagnostics Philosophy

Compiler diagnostics are designed to be:

* Short

* Precise

* Non-academic

* Actionable

Example:

**Error:** cannot infer parameter type of anonymous function

**Hint:** define a named function with an explicit signature

Type errors, purity errors, and pattern errors are reported separately.

No cascading noise. No cryptic theory terms.

## 10. Summary

Purefun’s type system is:

* **Static and sound**

* **Minimal by design**

* **Explicit at boundaries**

* **Locally inferred**

* **Purity-aware**

* **Generic without complexity**

* **Free of implicit behavior**

The result is a system that is:

* predictable

* safe

* readable

* scalable

* and boring in exactly the right ways

If the compiler accepts your program,
it means what it says—and nothing more.