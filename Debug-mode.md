Purefun supports a debug mode that allows controlled use of side effects during development, without compromising purity in release builds.

Debug mode is based on explicit debug blocks, making all debug behavior visible in the source code.

## 1. Motivation

Pure functions make programs predictable, testable, and easy to reason about.
During development, however, it is often useful to inspect values or execution flow using techniques such as printing or tracing.

Debug mode allows this **without changing function purity** and without affecting release builds.

## 2. Debug Blocks

A debug block is introduced using `=>`.

```
=> 
  printLine('debug message')
```

* A debug block is defined by indentation

* Code inside a debug block may use side effects

* Debug blocks are ignored in release builds

## 3. Debug Blocks in Functions

Debug blocks may appear inside `pure` functions.

```
pure multiply(a num, b num) : num
  =>
    printLine('a is ' + a + ', b is ' + b)
    product = a * b
    printLine('product is ' + product)

  a * b
```

* Code outside the debug block must follow normal purity rules

* Debug blocks do not affect the return value

* A function remains pure in release builds

## 4. Debug Blocks in Top-Level Expressions

Debug blocks are also allowed in top-level expressions.

```
printLine('Program start')

=>
  printLine('Running in debug mode')

runMain()
```

This allows debugging of program startup and execution flow.

### 5. Debug Tags

Debug blocks may optionally be tagged to control when they are active.

```
=> math
  printLine('a = ' + a + ', b = ' + b)

=> io
  printLine('reading input')
```

Tags allow focusing on specific areas of a program during debugging.

## 6. Running in Debug Mode

Debug mode is enabled from the command line.

Run with all debug blocks

```
purefun debug ./app.fun
```

Run with selected debug tags

```
purefun debug math io ./app.fun
```

Only debug blocks with matching tags will be executed.

## 7. Debug Mode and Tests

Tests run in debug mode by default.

```
purefun test ./app.fun
```

Specific debug tags may be enabled when running tests:

```
purefun test math io ./app.fun
```

This makes it easy to debug failing tests without modifying code.

## 8. Release Builds

In release builds:

* Debug blocks are not executed

* Debug blocks may be removed entirely by the compiler

* Side effects inside pure functions are compile-time errors

This guarantees that release programs remain strictly pure.

## 9. Notes

* Debug blocks are intended for development only

* Side effects inside debug blocks must never be relied upon for program behavior

* Debug blocks are explicit and locally scoped

* Removing or disabling debug mode does not change program semantics

## 10. Future Extensions

Debug mode may later include features such as:

* Debug assertions

* Execution tracing

* Performance instrumentation

These features will build on the existing debug block mechanism.
