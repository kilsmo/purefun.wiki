Purefun source files use the `*.fun` extension and are organized into three optional parts, in the following order:

1. **Sections**

2. **Declarations** (types, functions, and top-level bindings)

3. **Top-Level Expressions** (executed when the file runs)

All parts are optional, but **when present they must appear in this order**.

Parts are not introduced by keywords.
Instead, the compiler determines the parts by structure and content.

## 1. Sections

The Sections part makes **capabilities** available to the source file by creating **local bindings**.

* Capabilities must be listed explicitly.

* Only capabilities that have a binding are accessible from the source file.

* Section entries are **declarations**, not expressions, and do not evaluate to values.

### 1.1 Capability Bindings

Each indented line inside a section creates a binding to a capability provided by that section.

* If only the capability name is listed, the capability is bound using the same name.

* If written as `local.capability`, the capability is bound using the local name instead.

#### 1.1.1 Binding forms:

* `name`
  → bind capability `name` as `name`

* `local.capability`
  → bind capability `capability` as `local`

**Example**

```
fun:io
  printLine
  readLine

atom:int
  intAdd.add

atom:num
  add

# intAdd(2, 3) returns 5
# add(3.2, 2.3) returns 5.5
```

### 1.2 Section Kinds

A section is identified by a **prefix**, which specifies where its capabilities come from:

* `fun:`: – Standard library

* `atom:`: – Low-level primitive capabilities used to implement expressions and operators

* `ppm:`: – Official public Purefun package repository

* `:` – Local file section (relative file path)

Example of a local section:

```
:./eagle.fun
  fly
```

### 1.3 Built-in Availability

If no sections are present, only **built-in primitive types and operators** are available.

## 2. Declarations

The Declarations part defines all reusable program elements.

All declarations are **immutable** and are available to later declarations and to the Top-Level Expressions part.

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

type Person
  name string
  age int
  address
    street string
    city string
```

* Types may contain nested structures.

* Types declared here can be used by later types, functions, and expressions.

### 2.3 Choice Definitions

Choices define closed sets of variants.

```
choice Maybe[T]
  yes(T)
  no()
```

### 2.4 Function Definitions

Functions may be declared as `pure` or `side`.

```
pure double(n num) : num
  n * 2

pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Rules:

* Functions can capture:

  * Top-level bindings

  * Types

  * Capabilities that were bound from sections

* Recursive pure functions use `self()` instead of the function name.

## 3. Top-Level Expressions

The Top-Level Expressions part contains code that is executed when the file is run.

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

# Top-Level Expressions
printLine('Hello world')
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```

Optional Conceptual Summary (useful for docs)

Purefun separates three concerns:

Capabilities – what a section provides

Bindings – which names are available in a file

Values – what code evaluates to

If you want next steps, good follow-ups would be:

a short section-resolution algorithm

a formal grammar sketch

or a compiler phase overview

But as it stands:
This is clear, consistent, and strong language design.

ChatGPT kan begå misstag. Kontrollera viktig information. Se cookieinstä