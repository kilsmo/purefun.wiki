Purefun uses a **static, sound, and minimal type system** designed for clarity and predictability. All named functions declare full type signatures, while internal expressions use inference to keep code concise. The system is deeply integrated with Purefun’s purity model: pure functions never perform effects, and side functions explicitly declare when effects are allowed.

This page defines how types work, how inference operates, and how purity interacts with the type system.

## 1. Overview of the Type System

Purefun uses:

* **Static typing**: all types known and checked at compile time

* **Required function signatures** for all named functions

* **Lowercase primitive types**: `int`, `num`, `bool`, `string`

* **PascalCase type declarations**: `User`, `List<T>`, `Maybe<T>`

* **Local type inference**, never requiring annotations inside functions

* **No expression-level type annotations**

* **Parametric polymorphism** for ADTs and functions

* **Purity-aware typing**: the type system and purity rules align cleanly

The guiding principle:

* **Explicit at boundaries. Inferred inside. Always predictable.**

## 2. Function Signatures (Required)

Every named function must declare parameter types and a return type.

```
pure sum(a int, b int): int
  a + b
```

**Side functions**

A side function:

* is declared with `side`

* may perform effects

* **may or may not return a value**

Examples:

```
side logMessage(msg string)
  print(msg)

side readLine(): string
  io.read()
```

Rules:

* pure functions cannot call side functions

* side functions may call pure and side functions

## 3. Local Type Inference

Inside function bodies, all variables and expressions are inferred:

```
double(x int): int =
  y = x * 2     // y inferred as int
  msg = 'hi!'   // msg inferred as string
  y
```

Notes:

* no `: type` allowed for bindings

* inference is straightforward and local

* the compiler never infers backwards from the return type

## 4. Anonymous Function Type Inference

Anonymous functions infer parameter types from context:

```
applyTwice(f, x) =
  f(f(x))

result =
  applyTwice(n -> n + 1, 10)
```

Here, `n` is inferred as int because of how applyTwice is used.

When inference fails:

```
f = x -> x
```

Error: parameter type cannot be inferred.

Solution: declare a named function:

```
identity(x: T): T = x
```

Anonymous functions rely entirely on context for typing.

## 5. Parametric Polymorphism (Generics)

Purefun uses generics for ADTs and functions. Names use PascalCase:

type List<T>
  Empty
  Node(value: T, rest: List<T>)

Example polymorphic function:

```
map(list: List<T>, f: T -> U): List<U> =
  ...
```

Properties:

* generics are always declared explicitly

* callers never specify type parameters

* inference resolves type arguments automatically

* generics appear only in type declarations and signatures, not expressions

## 6. Type Generalization

Purefun generalizes type variables only in:

* function signatures

* ADT declarations

Example:

```
makePair(a A, b B): (A, B) =
  (a, b)
```

Local variables are monomorphic:

```
x = []   // x is List<Unknown>, *not* generic
```

If polymorphism is needed, lift the logic into a function with explicit type parameters.

This keeps inference predictable and eliminates surprising errors often seen in more complex systems.

## 7. Type Checking Rules

### 7.1 Purity Enforcement

* `pure` → cannot call `side`

* `side` → can call anything

* purity affects behavior, not type syntax

### 7.2 Exhaustive Pattern Matching

Purefun’s match uses no keyword. It is indentation-based and must be total:

```
value
  Some(x) -> x
  None    -> 0
```

Missing cases produce a compile error.

### 7.3 No Implicit Conversions

Purefun does not coerce types:

* int is not auto-converted to num

* bool is not comparable to int

* string concatenation works only on strings

Everything stays explicit.

### 7.4 Unused Variables

Warnings are produced for:

* unused locals

* unused parameters

* unused functions (unless marked internal for modules)

## 8. Type Aliases

Aliases provide clarity:

```
type UserId = int
type Score = int
```

Aliases:

* do not create new semantic types

* have no runtime cost

* exist for readability only

## 9. Error Messages & Diagnostics Philosophy

Compiler errors are:

* short

* specific

* non-academic

* designed for beginners and experts

Example:

Error: cannot infer the parameter type of this anonymous function
Hint: use a named function with an explicit signature

Type errors, purity errors, and pattern errors are clearly separated.

## 10. Summary

Purefun’s type system is designed to be:

* **simple but expressive**

* **explicit where it matters**

* **inferred where it helps**

* **fully purity-aware**

* **generic without complexity**

* **free from implicit conversions**

* **clear and deterministic**

This gives developers a system that is:

* predictable

* safe

* ergonomic

* possibly the cleanest static type system in its class
