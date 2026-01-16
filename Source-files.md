Purefun source files use the `*.fun` extension. A source file is structured, indentation-based, and organized around **namespaces**, **sections**, and **members**.

A file consists of up to three **parts**, which must appear in the following order:

1. **Namespaces & Sections**
2. **Declarations** (types, choices, functions, and top-level bindings)
3. **Top-Level Expressions** (executed when the file runs)

All parts are optional, but **when present they must appear in this order**.

No part is introduced by a keyword. The compiler determines the structure from **position, indentation, and content**.

---

## 1. Namespaces and Sections

The first part of a file declares which **capabilities** are available by importing them from **namespaces**. These imports are written as **sections**.

A section:

* Introduces a namespace
* Binds selected members into the local file scope
* Does **not** evaluate to values
* Contains **members**, not expressions

Sections always appear at the very top of the file.

### 1.1 Namespaces

Purefun defines the following namespaces:

* `fun:` – Standard library (pure and side-effecting functions)
* `atom:` – Primitive operations used to implement expressions, operators, and effects
* `package:` – Public Purefun packages
* `:` – Local file namespace (relative path)

Each namespace is followed by one or more **sections**.

---

### 1.2 Sections

A section imports capabilities from a single namespace.

Each indented line inside the section binds **one member** from that namespace into the local scope.

Binding rules:

* If only a member name is listed, it is bound using the same name
* If written as `local.member`, the member is bound using the local name instead

**Binding forms**

```
name
```

→ bind `name` as `name`

```
local.member
```

→ bind `member` as `local`

---

### 1.3 Section Examples

```
fun:io
  printLine
  readLine

atom:int
  intAdd.add

atom:num
  add
```

This results in the following local bindings:

* `printLine`, `readLine`
* `intAdd` (bound from `intAdd.add`)
* `add`

```
# intAdd(2, 3)  -> 5
# add(3.2, 2.3) -> 5.5
```

---

### 1.4 Local File Sections

The `:` namespace imports members from another Purefun source file using a relative path.

```
:./eagle.fun
  fly
```

This binds `fly` from `eagle.fun` into the local scope.

---

### 1.5 Built-in Availability

If **no sections are present**, only:

* Built-in primitive types
* Built-in operators

are available.

No standard library or atom capabilities are implicitly imported.

---

## 2. Declarations

The **Declarations** part defines all reusable program elements.

General properties:

* All declarations are **immutable**
* Declarations may reference earlier declarations
* Declarations are visible to top-level expressions

The Declarations part may contain:

* Top-level bindings
* Type definitions
* Choice definitions
* Function definitions

---

### 2.1 Top-Level Bindings

Top-level bindings define immutable values.

```
pi = 3.14159
maxItems = 100
```

Rules:

* Must be pure (no side effects)
* Immutable
* Available to later declarations
* Available to top-level expressions
* Order matters for capture

---

### 2.2 Type Definitions

Types define immutable structured data.

```
type Point
  x num
  y num
```

Nested structures are allowed:

```
type Person
  name string
  age int
  address
    street string
    city string
```

Notes:

* All fields always exist
* Types are closed and immutable
* Types may be referenced by later types, functions, and expressions

---

### 2.3 Choice Definitions

Choices define **closed sets of mutually exclusive alternatives**.

```
choice Maybe[T]
  yes(value T)
  no()
```

Properties:

* Exactly one alternative exists at a time
* Each alternative may carry different data
* Invalid states are impossible by construction

---

### 2.4 Function Definitions

Functions are declared as either `pure` or `side`.

```
pure double(n num) : num
  n * 2
```

Pattern-based definitions are supported:

```
pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Rules:

* Functions may capture:

  * Top-level bindings
  * Types
  * Capabilities bound from sections
* Recursive pure functions use `self(...)` instead of the function name

---

## 3. Top-Level Expressions

The **Top-Level Expressions** part contains code executed when the file is run:

```
purefun run ./myfile.fun
```

Example:

```
printLine('Hello world')
seven = 7
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```

Rules:

* May use functions, types, and bindings from Declarations
* Bindings declared here are local to execution
* Bindings declared here cannot be captured by functions
* This part exists only for execution and does not return a value

---

## 4. Complete Example

```
fun:io
  printLine

fun:process
  exit

# Declarations
pi = 3.14159
seven = 7

type Point
  x num
  y num

pure double(n num) : num
  n * 2

pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)

# Top-Level Expressions

printLine('Hello world')
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```
