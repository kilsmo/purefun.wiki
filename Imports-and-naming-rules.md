# Purefun Imports and Naming Rules

This document describes **how imports work in Purefun**, including the updated **colon-based module source syntax** and the rules for naming imported symbols.

Purefun imports are intentionally minimal, explicit, and indentation-based. There are **no keywords**, **no braces**, and **no wildcard imports**.

---

## 1. Overview

An import in Purefun consists of:

* A **module source**, written as a single line
* Followed by an **indented block** listing imported symbols

```
<module-source>
  <import-line>
  <import-line>
```

Each line inside the block imports **exactly one symbol** (function or type), optionally under a local namespace.

Key properties:

* Indentation defines the import block
* No commas or separators
* Imports are immutable bindings
* Functions and types are imported the same way

---

## 2. Module Source Syntax (Updated)

All module sources use a **leading colon-based form** to clearly signal origin and resolution rules.

### 2.1 Atom Sections

```
atom:<capability>
```

Atom sections expose **pure primitives**, typically backing operators and fundamental operations.

Examples:

```
atom:num
atom:int
```

Characteristics:

* Provided by the runtime
* Pure and capability-scoped
* Not user-definable

---

### 2.2 Official Function Sections

```
fun:<capability>
```

These are **official standard library sections**, grouped by capability.

Examples:

```
fun:io
fun:math
fun:string
```

Characteristics:

* Built-in and versioned with the language
* Cannot be shadowed by user code
* No file extensions

---

### 2.3 Package / Registry Modules

```
ppm:<packageModule>
```

Used for **external packages** (registry-based or vendored).

Examples:

```
ppm:json.codec
ppm:http.client
ppm:mycompany.tools
```

Characteristics:

* Resolution mechanism is implementation-defined
* Must not collide with `atom:` or `fun:` namespaces
* No relative paths

---

### 2.4 Local File Modules

```
:<relative-path>
```

A leading colon followed by a relative path refers to a **local file module**.

Rules:

* `:` must be the **first character**
* Paths are relative to the importing file
* Must include `.fun` extension

Examples:

```
:./mathTools.fun
:../utils/list.fun
```

---

## 3. Import Lines

Each indented line imports **one remote symbol** and binds it locally.

### 3.1 Simple Import

```
<name>
```

Local name = `<name>`
Remote name = `<name>`

Example:

```
fun:io
  print
  readFile
```

Usage:

```
print("Hello")
readFile("file.txt")
```

---

### 3.2 Namespaced / Prefixed Import

```
<prefix>.<remoteName>
```

* Local name = full dotted name
* Remote name = last identifier only

Example:

```
fun:io
  writer.Writer
  reader.Reader
```

Usage:

```
w = writer.Writer()
r = reader.Reader()
```

---

### 3.3 Parsing Rules

* If no dot is present:

  * localName = line
  * remoteName = line

* If a dot is present:

  * split on the **last dot**
  * localName = full line
  * remoteName = last segment

Restrictions:

* Remote names must be single identifiers
* Dots are **not allowed** in remote symbol names

---

## 4. Naming Rules

Purefun enforces consistent naming conventions:

* **File names**: camelCase
  `mathTools.fun`

* **Function names**: camelCase
  `addNumbers`

* **Type names**: PascalCase
  `Writer`, `UserProfile`

* **Import prefixes / namespaces**: camelCase
  `writer.Writer`, `json.decode`

---

## 5. Examples

### 5.1 Atom Section Import

```
atom:num
  add
  sub
```

---

### 5.2 Standard Library Import

```
fun:io
  print
  readFile
  writer.Writer
```

---

### 5.3 Local File Import

```
:./mathTools.fun
  add
  algebra.sub
  matrix.Matrix
```

---

### 5.4 Package Module Import

```
ppm:json.codec
  decode
  encoder.Encoder
  pretty.format
```

---

## 6. Error Conditions

The compiler must report errors if:

* Module source cannot be resolved
* Module source uses an invalid prefix
* Local file import does not start with `:`
* Local file import is missing `.fun`
* Remote symbol does not exist
* Remote symbol contains a dot
* Two imports bind the same local name
* Circular imports are detected
* Identifiers are invalid

---

## 7. Summary

* Imports use **colon-prefixed module sources**
* Indentation defines the import block
* One symbol per line
* Functions and types imported uniformly
* Dots are used only for local namespacing
* Minimal syntax, explicit semantics, easy to parse

This structure keeps Purefun imports predictable, readable, and aligned with its capability-based design philosophy.
