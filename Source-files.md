# Source Files

## 1. File extension

Source files in Purefun must use the *.fun extension.

## 2. Structure of a source file

A `.fun` file may contain up to three optional sections, in this order:

* Imports

* Definitions (functions and types)

* Top-level expressions

Each section is optional, but if present, they must appear in this order.

## 3. Imports

Imports use no keywords. Example:

```
// Imports the functions printLine and readLine from the standard library fun/io.
// (.fun is not required when importing standard libraries)
'fun/io'
  printLine
  readLine

// Imports double and triple from a local file ./pures.fun
'./pures.fun'
  double
  triple
```

All imported functions and types must be explicitly listed.
There is no wildcard import and no way to import everything from a library.

If no import section is present, no external functions or types can be used.

## 4. Definitions

The definitions section declares functions and types:

```
pure double(n num) : num
  n * 2 // No return needed; the last expression becomes the result.

type Point
  x num
  y num
```

`pure` means the function has no side effects.

Definitions are optional, but if the file has no definitions section, only the definitions provided by the imports may be used.

## 5. Top-level expressions

The top-level expressions section is the entry point of the program.

It is not indented.

It runs only when the file is executed directly via:

`purefun run ./myfile.fun`

A file without top-level expressions behaves like a library and will do nothing when run:

`purefun run ./notoplevelexpression.fun // does nothing`

Example:

```
printLine('Hello world')
exit(0)
```

## 6. Complete example (all three sections)

```
'fun/io'
  printLine

'fun/process'
  exit

pure double(n num) : num
  n * 2 // No return needed; last expression returns the value

printLine('Hello world')
seven = 7
printLine('double ' + seven + ' is ' + double(seven)) // Prints 14

exit(0) // Ends the program with success.
```
