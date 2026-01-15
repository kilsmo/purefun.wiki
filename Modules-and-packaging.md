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

* `pure` functions, types and choices are visible

* `side` functions and top-level expressions are internal

* There are **no explicit export lists**.

* If it is exported, it is **pure, safe, and deterministic**.

## 3. Implicit Export contract

Purefun’s export model is implicit and type-driven:

* All `pure` members are exported

* No annotations or keywords are required

* Side-effectful helpers remain private by default

**API Stability Rules**

Exported members define the public API.

Versioning rules are derived mechanically:

* Add new member (minor)

* Remove pure member (major)

* Change signature (major)

* Intenal refactor / side code (patch)

This makes API evolution **auditable and enforceable**.

## 4. Versioning & Compatibility

All package modules use semantic versioning:
`major.minor.patch`

Consumers may specify version ranges:
'1'     → any 1.x.x
'1.3'   → any 1.3.x
'1.3.7' → exact version

**Guarantees**

* Patch and minor upgrades are **forward-compatible**

* Breaking changes require a **major bump**

* Purity guarantees eliminate hidden runtime regressions

## 5. Local vs Package Modules

**Local Modules**

Local `.fun` files may contain:

* `pure` members

* `side` members

* top-level expressions

They are unrestricted **internally**, but:

* `pure` members may not call impure code

* This is enforced by the compiler

** Package Modules**

Package modules are stricter:

* **Only pure members may be published**

* Impure code is stripped at the boundary

* No top-level expressions are allowed to escape

Result:

**Every package module is safe by definition.**

## 6. Purity Enforcement

The compiler enforces the following invariants:

* `pure` members cannot call `side` members

* Package exports must be `pure`

* No foreign effects may leak into pure code

Because of this:

Any imported package module can be trusted without reading its source.

This is a **language-level guarantee**, not a convention.

## 7. Package Module File Structure

A `.fun` file intended for publishing may contain:

* **Pure members** → exported

* **Side helpers** → internal

* **Top-level expressions** → internal

No special layout is required.
The boundary is semantic, not syntactic.

## 8. Publishing Packages

Publishing is performed via:

`purefun publish ./module.fun --bump <patch|minor|major>`

**Publishing Steps**

1. Compiler verifies:
  * All exported members are `pure`
  * No illegal dependencies exist

2. Version bump rules are validated

3. Internal code is sealed

4. Package is uploaded with metadata

Invalid version bumps are rejected automatically.

## 9. Dependency Resolution

Dependencies are declared in `source.package`:

* Version ranges only

* Human-readable

* No hashes or lock noise

When building or running:

1. Resolver selects highest compatible versions

2. Transitive dependencies are unified

3. Final versions are written to frozen.package

All builds then use **only frozen versions**.

This guarantees:

* Deterministic builds

* Reproducible execution

* Zero “it works on my machine” failures

## 10. Packaging Philosophy

The Purefun package system is **not an add-on**.

It is a **direct consequence of the language design.**

**Core Principles**

1. Purity as a Gatekeeper
Only pure members cross package boundaries.

2. Implicit Exports, Explicit Safety
No export lists. No annotations. Safety is guaranteed structurally.

3. Enforced Version Semantics
Version numbers are verified, not trusted.

4. Deterministic by Default
`source.package` + `frozen.package` fully define a build.

5. Minimal Surface Area
Few concepts. Few rules. No configuration sprawl.

6. Safe Forward Compatibility
Pure code cannot gain hidden behavior.

## 11. Summary

* Modules are simple `.fun` files

* All pure members are exported automatically

* Side-effectful code is always internal

* Package modules are **guaranteed pure**

* Versioning is enforced, not advisory

* Builds are deterministic by construction

**In Purefun, modules are boring—and that is the point.**

They exist to let you compose programs safely, predictably, and without ceremony.
