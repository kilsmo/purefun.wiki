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

## 4. Versioning & Compatibility

* Module versions follow **semantic versioning**: `major.minor.patch`

* Consumers may specify:

```
'1'       → any 1.x.x version
'1.3'     → any 1.3.x version
'1.3.7'   → exact version
```

* Deep dependencies are resolved automatically:

  * Minor/patch updates are safe due to purity guarantees

  * Major updates require explicit attention

* **All ppm modules are guaranteed pure**, ensuring safe forward compatibility.

## 5. Local vs ppm Modules

* **Local `.fun` files** can contain side effects, top-level expressions, or impure helpers.

* Local modules can freely use pure functions from ppm modules.

* `pure/tail` functions **cannot call impure code**—this is enforced by the compiler.

* No special syntax is required to distinguish local vs ppm modules.

## 6. Purity Enforcement

* Compiler ensures:

  * `pure/tail` functions do not call impure functions

  * All ppm-published functions are `pure/tail`

* This allows **any ppm module** to be fully trusted without inspecting internal code.

## 7. ppm Module File Structure

A `.fun` file published as a ppm module can include:

* **Pure/tail functions** → exported

* **Impure helpers** → internal only

* **Top-level expressions** → internal only

This structure simplifies publishing, reduces friction, and maintains trust in the module ecosystem.

## 8. Publishing Modules to ppm

1. Use the purefun publish command:

`purefun publish ./module.fun --bump <type>`

where `<type>` is:

* `patch` → refactoring, performance improvements, internal changes

* `minor` → new exported functions, backward-compatible

* `major` → breaking changes to exported functions

2. Steps performed during publishing:

* Compiler verifies purity of all exported functions.

* Access to side-effect helpers and top-level expressions is removed.

* Module is uploaded to the ppm registry with the new version.

* Version bump rules are enforced automatically—patches cannot contain minor/major changes, minors cannot include major changes.

## 9. Dependency Resolution

* Developer writes `source.ppm` with version ranges.

* Running `purefun build` or `purefun run` triggers resolution.

* For each dependency:

  * Find the highest compatible version satisfying the range.

  * Ensure **consistency across all transitive dependencies**.

* Resolved versions are written to `frozen.ppm`.

* Build and execution use **only pinned versions**, guaranteeing **deterministic builds**.

## 10. ppm Philosophy

**The Purefun Package Manager (ppm)** is more than a tool—it is a **core part of Purefun’s design philosophy**:

1. **Purity as a gatekeeper**

Only `pure` and `tail` functions are exported; side-effectful code is internal. This ensures all modules are safe to use without inspecting internals.

2. **Implicit exports, explicit safety**

No export lists are needed. ppm automatically exposes only safe functions, reducing friction and avoiding errors.

3. **Version bump enforcement**

Patch, minor, and major bumps are strictly enforced:

* Patches cannot introduce breaking changes

* Minors cannot include major changes

* Majors reflect breaking changes

Guarantees **deterministic and predictable versioning**.

4. **Deterministic builds**

`source.ppm` + `frozen.ppm` ensure every build uses **exactly the same versions**, including transitive dependencies.

5. **Readable, minimal configuration**

ppm uses Purefun’s style: indentation, string literals, and structure, making configuration files **clear and human-readable**.

6. **Safe forward compatibility**

Since all exported functions are guaranteed pure, minor or patch updates are safe and will not break dependent modules.

**In short:** ppm is not just a package manager—it is a **natural extension of Purefun’s purity-driven design**, providing **safe, deterministic, and minimal module management**.

## 11. Summary

* Purefun modules are .fun files with **pure/tail functions automatically exported**.

* Side-effectful code stays **internal**.

* **ppm enforces purity, deterministic builds, and semantic versioning.**

* Local files can contain side effects; ppm modules cannot.

* Version bump rules guarantee **safe, predictable evolution** of modules.
