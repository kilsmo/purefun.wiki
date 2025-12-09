Purefun provides a **minimal, predictable, and safe module system**, fully integrated with the **Purefun Package Manager (ppm)**. This system emphasizes **purity, simplicity, and deterministic builds**, making module usage both safe and easy.

## 1. Module Basics

* A **Purefun module** is any `.fun` file intended for sharing via ppm.

* **All `pure` and `tail` functions are automatically exported**.

* **Side-effectful helpers and top-level expressions remain internal** — they are present in the file but not accessible to consumers.

This ensures a **clear separation**:

`pure/tail` functions → reusable, safe

Side-effectful helpers or top-level expressions → local/internal only

## 2. Import Syntax

Modules (ppm or local) are imported using **single-quoted paths**:

```
'fun/io'
  print
  readFile

'./localModule.fun'
  localFunction
```

Rules:

* Same syntax applies to local files and ppm modules.

* No differentiation for “side-effect” modules—purity is enforced at call sites.

* The compiler rejects calls from pure/tail functions to impure functions.

## 3. Implicit Export Rule

* All pure and tail functions are exported automatically.

* No explicit exports list is needed.

* Version bump rules are tied to exported functions:
  
  * Add a new pure/tail function (minor)

  * Remove a pure/tail function (major)

  * Change signature of a pure/tail function (major)

  * Changes to side-effect functions or top-level expressions (Patch)
