Purefun provides a **minimal, deterministic, and purity-driven module system**, tightly integrated with the **Purefun package registry** (package:).

The design favors:

* **Explicit purity**

* **Implicit safety**

* **Deterministic builds**

* **Zero configuration overhead**

Modules are simple, predictable, and safe by construction.

## 1. Module Basics

A Purefun module is any `.fun` file that is imported by another file.

Modules may be:

* **Local files** (relative paths)

* **Package modules** (resolved via `package:`)

**Export Rules**

* **All `pure` members are automatically exported**

* **Impure (`side`) members are never exported**

* **Top-level expressions are never exported**

This creates a strict separation:
