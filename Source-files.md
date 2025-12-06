Purefun source files use the `*.fun` extension and are organized into three optional sections, in this order:

* Imports

* Declarations (functions, types, and top-level bindings)

* Top-level expressions (executed when the file runs)

All sections are optional, but when present, they must appear in the order above. Sections are not indented.

## 1. Imports

Imports make external functions and types available. All imports must be explicitly listed.

```
// Import functions from standard library
'fun/io'
  printLine
  readLine

// Import from a local file
'./pures.fun'
  double
  triple
```

If there is no Imports section, only built-in functions can be used.

## 2. Declarations

The Declarations section contains:

* Type definitions

* Function definitions

* Top-level bindings (immutable values available to functions and types)

### 2.1 Top-Level Bindings

```
pi = 3.14159
maxItems = 100
```

* Must be pure (no side effects)

* Immutable

* Available to functions declared after them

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

### 2.3 Function Definitions

```
pure double(n num) : num
  n * 2
```

```
tail factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Functions can use top-level bindings from Section 2.

## 3. Top-Level Expressions

The Top-Level Expressions section contains code that runs when the file is executed using:

`purefun run ./myfile.fun`

* Can use functions, types, and bindings from Section 2

* Cannot declare bindings for functions in Section 2 (only Section 2 bindings are usable)

Example:

```
printLine('Hello world')
seven = 7
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```

The Top-Level Expressions section does not return a value; it is only for program execution.

## 4. Complete Example File

```
'fun/io'
  printLine

'fun/process'
  exit

// Declarations
pi = 3.14159
seven = 7

type Point
  x num
  y num

pure double(n num) : num
  n * 2

tail factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)

// Top-Level Expressions
printLine('Hello world')
printLine('double ' + seven + ' is ' + double(seven))
exit(0)
```
