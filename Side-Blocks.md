Purefun supports **Side Blocks**, a controlled and explicit mechanism for executing side-effectful code during development **without compromising purity** in release builds.

Side Blocks make all side-effectful behavior **visible, local, and opt-in**, preserving Purefun’s core guarantees while still supporting practical development workflows.

## 1. Motivation

Pure functions make programs:

* predictable

* testable

* easy to reason about

However, during development it is often useful to:

* inspect intermediate values

* trace execution paths

* log diagnostic information

Side Blocks provide a way to do this **without weakening purity, without hidden effects**, and **without changing program semantics in release builds**.

## 2. Side Blocks

A Side Block is introduced using the `=>` marker.

```
=>
  printLine('debug message')
```

Rules:

* A Side Block is defined by indentation

* Code inside a Side Block **may perform side effects**

* Side Blocks are **inactive in release builds**

The presence of `=>` makes side effects explicit and easy to spot during code review.

## 3. Side Blocks Inside Functions

Side Blocks may appear inside `pure` functions.

```
pure multiply(a num, b num) : num
  =>
    printLine('a is ' + a + ', b is ' + b)
    product = a * b
    printLine('product is ' + product)

  a * b
```

Guarantees:

* Code outside the Side Block must obey normal purity rules

* Side Blocks do **not** affect the return value

* In release builds, the function is fully pure

* Removing Side Blocks does not change program behavior

Side Blocks are **observational only**.

## 4. Side Blocks at Top Level

Side Blocks are also allowed at the top level of a file.

```
printLine('Program start')

=>
  printLine('Running in debug mode')

runMain()
```

This allows inspection of:

* program startup

* configuration

* execution flow

without introducing permanent side effects into the program.

## 5. Tagged Side Blocks

Side Blocks may optionally be tagged to allow selective activation.

```
=> math
  printLine('a = ' + a + ', b = ' + b)

=> io
  printLine('reading input')
```

Tags are identifiers and have no semantic meaning beyond selection.

They allow developers to:

* focus on specific subsystems

* avoid noisy output

* incrementally debug complex programs

## 6. Enabling Side Blocks

Side Blocks are enabled via the command line.

Enable all Side Blocks:

```
purefun debug ./app.fun
```

Enable specific tags only:

```
purefun debug math io ./app.fun
```

Only Side Blocks with matching tags will execute.

## 7. Side Blocks and Tests

Tests run with Side Blocks enabled by default.

```
purefun test ./app.fun
```

Specific tags may be enabled:

```
purefun test math io ./app.fun
```

This allows:

* debugging failing tests

* inspecting intermediate values

* adding temporary diagnostics without modifying logic

## 8. Release Builds

In release builds:

* Side Blocks are not executed

* Side Blocks may be removed entirely by the compiler

* Side effects inside pure functions are **compile-time errors**

This guarantees that release programs remain:

* strictly pure

* deterministic

* free of hidden effects

## 9. Design Guarantees

Side Blocks guarantee that:

* All side effects are explicit

* Side effects are locally scoped

* No side effect can leak into production

* Program semantics do not change when Side Blocks are disabled

Side Blocks are a **development-time** tool, not a language loophole.

## 10. Future Extensions

Side Blocks intentionally form a small, stable foundation.

Future features may build on this mechanism, such as:

* debug assertions

* execution tracing

* performance instrumentation

All future extensions will preserve the same core properties:
**explicitness, locality, and zero impact on release semantics.**
