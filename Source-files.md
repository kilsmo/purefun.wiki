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

A section is identified by a prefix, which specifies where its capabilities come from:

`fun:` – Standard library

`atom:` – Low-level primitive capabilities used to implement expressions, operators, or side effects

ppm: – Official public Purefun package repository

: – Local file section (relative file path)

Local section example

```
:./eagle.fun
  fly
```

1.3 Built-in Availability

If no sections are present, only built-in primitive types and operators are available.