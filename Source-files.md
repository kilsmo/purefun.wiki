Purefun source files use the `*.fun` extension and are organized into **three optional sections**, in the following order:

1. Imports

2. Declarations (types, functions, and top-level bindings)

3. Top-level expressions (executed when the file runs)

All sections are optional, but **when present they must appear in this order**.
Sections are not indented and are separated by content, not keywords.

## 1. Imports

The Imports section makes external functions and types available to the file.
All imports must be listed explicitly.


```
# Import functions from the standard library

'fun/io'
  printLine
  readLine
```

```
# Import from a local file
'./pures.fun'
  double
  triple
```

* Each import starts with a path string.

* The following indented lines list the imported names.

* Only the listed names are imported.

* If no Imports section is present, only built-in functions and types are available.

## 2. Declarations

The Declarations section defines all reusable program elements:

* Type definitions

* Function definitions

* Top-level bindings

All declarations are immutable and available to later declarations and to the Top-Level Expressions section.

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

### 2.3 Function Definitions

```
pure double(n num) : num
  n * 2

pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Functions may be `pure` or `side`.

Functions can capture top-level bindings, types, and functions declared earlier in Section 2.

Recursive pure functions use `self()` instead of the function name.

## 3. Top-Level Expressions

The Top-Level Expressions section contains code that is executed when the file is run:

```
purefun run ./myfile.fun
```

```
printLine('Hello world')
seven = 7
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```

* Can use functions, types, and bindings from Section 2

* Bindings declared here are **local to the top-level execution**

* Bindings declared here **cannot be captured** by functions

* This section does not return a value; it is for program execution only

## 4. Complete Example File

```
'fun/io'
  printLine

'fun/process'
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
