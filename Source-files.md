Purefun source files use the `*.fun extension. Each file is organized into up to three parts, which must appear in the following order:

* **Sections**

* **Declarations** (types, choices, functions, and top-level bindings)

* **Top-Level Expressions** (executed when the file runs)

All parts are optional, but **when present they must appear in this order**.

No part is introduced by a keyword. Instead, the compiler determines each part from **structure and content**.

## 1. Sections

The **Sections** part makes *capabilities* available to the source file by creating **local bindings**.

Key properties:

* Capabilities must be listed explicitly

* Only capabilities that are bound are accessible in the file

* Section entries are **declarations**, not expressions

* Section entries do **not** evaluate to values

Sections always appear at the top of the file.

### 1.1 Capability Bindings

Each indented line inside a section binds a capability provided by that section.

Binding rules:

If only the capability name is listed, it is bound using the same name

If written as `local.capability`, the capability is bound using the local name instead

**Binding forms**

`name`
→ bind capability `name` as `name`

`local.capability`
→ bind capability `capability` as `local`

Example

```
fun:io
  printLine
  readLine

atom:int
  intAdd.add

atom:num
  add
```

```
# intAdd(2, 3)` returns 5
# add(3.2, 2.3) returns 5.5
```

### 1.2 Section Kinds

A section is identified by a `prefix`, which specifies where its capabilities come from:

`fun:` – Standard library

`atom:` – Low-level primitive capabilities used to implement expressions, operators, or side effects

`ppm:` – Official public Purefun package repository

`:` – Local file section (relative file path)

**Local section example**

```
:./eagle.fun
  fly
```

### 1.3 Built-in Availability

If **no sections are present**, only **built-in primitive types and operators** are available.

## 2. Declarations

The **Declarations** part defines all reusable program elements.

Common properties:

* All declarations are **immutable**

* Declarations are available to later declarations

* Declarations are available to Top-Level Expressions

The Declarations part may contain:

* Top-level bindings

* Type definitions

* Choice definitions

* Function definitions

### 2.1 Top-Level Bindings

Top-level bindings define immutable values.

```
pi = 3.14159
maxItems = 100
```

Rules:

* Must be pure (no side effects)

* Immutable

* Available to later declarations and top-level expressions

* Order matters for capture

### 2.2 Type Definitions

Types define immutable structured data.

```
type Point
  x num
  y num
```

```
type Person
  name string
  age int
  address
    street string
    city string
```

Notes

* Types may contain nested structures.

* Types declared here can be used by later types, functions, and expressions.

### 2.3 Choice Definitions

Choices define **closed sets of variants** (sumtypes).

```
choice Maybe[T]
  yes(T)
  no()
````

### 2.4 Function Definitions

Functions are declared as either `pure` or `side`.

```
pure double(n num) : num
  n * 2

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

## 3. Top-Level Expressions

The **Top-Level Expressions** part contains code that is executed when the file is run:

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

* Can use functions, types, and bindings from the Declarations part

* Bindings declared here are **local to the top-level execution**

* Bindings declared here **cannot be captured** by functions

* This part does not return a value; it exists only for program execution


## 4. Complete Example File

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

`# Top-Level Expressions

```
printLine('Hello world')
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```
