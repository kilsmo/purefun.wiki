Purefun source files use the `*.fun` extension and are organized into **three optional parts**, in the following order:

1. Sections

2. Declarations (types, functions, and top-level bindings)

3. Top-level expressions (executed when the file runs)

All parts are optional, but **when present they must appear in this order**.
Parts are not indented and are separated by content, not keywords.

## 1. Sections

* The sections part makes capabilities available to the file.

* All capabilities must be listed explicitly.

* If only name of the capability is entered, the capability name will be used as the binding name.

* If an alternative name is entered before the ., the alternative name will be used instead of the cabability name. (intAdd.add binds the add capability to intAdd)

```
# Bind capabilities from a section in the standard library

fun:io
  printLine
  readLine
```

```
# Bind capabilities to an alternative name.

atom:int
  intAdd.add

atom:num
  add

# intAdd(2, 3) can be called (returns 5)
# add(3.2, 2.3) can be called (returns 5.5)

```

* A section starts with fun: (standard library), atom: (low-level pure functions needed for operators), package: (official public package repository for Purefun where the Purefun community can contribute), or : (for local sections)

* The following indented lines create bindings to capabilities in the section.

* Only capabilities that have a binding is accessible from the source file.

* If no sections are present, only built-in capabilities types are available.

## 2. Declarations

The Declarations part defines all reusable program elements:

* Type definitions (type, choice)

* Function definitions (pure, side)

* Top-level bindings

All declarations are immutable and available to later declarations and to the Top-Level Expressions part.

### 2.1 Top-Level Bindings

Top-level bindings define immutable values.

```
pi = 3.14159
maxItems = 100
```

* Must be pure (no side effects)

* Immutable

* Available to functions and types declared **after** them

* Order matters for capture

### 2.2 Type Definitions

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

```
choice Maybe[T]
  yes(T)
  no()
```

### 2.4 Function Definitions

```
pure double(n num) : num
  n * 2

pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Functions may be `pure` or `side`.

Functions can capture top-level bindings, types, and capabilities that was bound from sections.

Recursive pure functions use `self()` instead of the function name.

## 3. Top-Level Expressions

The Top-Level Expressions part contains code that is executed when the file is run:

```
purefun run ./myfile.fun
```

```
printLine('Hello world')
seven = 7
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```

* Can use functions, types, and bindings from part 2

* Bindings declared here are **local to the top-level execution**

* Bindings declared here **cannot be captured** by functions

* This part does not return a value; it is for program execution only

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
