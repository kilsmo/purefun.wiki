Purefun supports **Algebraic Data Types (ADTs)**, enabling expressive, explicit, and safe modeling of data.

ADTs come in two forms:

* **Product types** (records) — already introduced under *Data Types*

* **Sum types** (variants) — introduced here

Sum types allow a value to be one of **several alternatives**, each with its own structure.

## 1. Sum Types

A **sum type** is declared using the `type` keyword with one or more constructors.

```
type Result<T>
  Ok(value T)
  Error(message string)
```

This defines a type `Result<T>` whose values are either:

* `Ok(value)`

* `Error(message)`

Each constructor creates a distinct variant of the type.

## 2. Constructing Values

Values are created by calling constructors:

```
r1 = Ok(42)
r2 = Error('Something went wrong')
```

Constructors are ordinary functions that return values of the declared type.

## 3. Pattern Expressions

Values of sum types are inspected using **pattern expressions**.

There is no `match` keyword — pattern matching is performed directly on values.

```
pure describe(result Result<num>) : string
  Ok(v) -> 'Value: ' + v
  Error(msg) -> 'Error: ' + msg
```

Each branch matches a constructor pattern and binds its fields.

All cases must be handled.

## 4. Constructors with Multiple Fields

Constructors may define multiple fields, with types.

```
type Shape
  Circle(radius num)
  Rectangle(width num, height num)
```

### 4.1 Construction

```
s1 = Circle(10)
s2 = Rectangle(10, 20)
```

### 4.2 Named Arguments

Constructors also support named arguments:

```
s = Rectangle(width: 10, height: 20)
```

## 5. Constructors Without Fields

A constructor may also be a simple tag with no associated data.

```
type TrafficLight
  Red
  Yellow
  Green
```

Pattern expression:

```
pure next(light TrafficLight) : TrafficLight
  Red -> Green
  Green -> Yellow
  Yellow -> Red
```

These constructors represent distinct values.

## 6. Recursive ADTs

ADTs may refer to themselves, allowing recursive data structures.

```
type List<T>
  Empty
  Node(head T, tail List<T>)
```

### 6.1 Construction

```
letters = Node('a', Node('b', Node('c', Empty)))
```

### 6.2 Recursive pattern expressions

```
pure length(list List<T>) : num
  Empty -> 0
  Node(_, tail) -> 1 + self(tail)
```

Recursive traversal is expressed naturally through pattern matching.

## 7. ADTs Containing Functions

Constructors may carry functions as values.

```
type Op
  Add(fn (num, num) : num)
  Mul(fn (num, num) : num)
```

These values can later be applied or passed around like any other data.

## 8. Immutability

All ADT values are **immutable**.

* Constructor fields cannot be modified

* Pattern matching creates new bindings, never mutation

* Immutability is guaranteed by the language

## 9. Common Use Cases

Algebraic Data Types are ideal for modeling:

* Errors and success states (`Result`)

* Optional values (`Maybe`)

* Trees and linked structures

* State machines

* Commands and messages

* Abstract Syntax Trees (ASTs)

* Domain models with explicit states

## 🔍 Design Principles Recap

* Data shapes are explicit

* All alternatives are named and typed

* Pattern expressions make control flow visible

* No implicit nulls or exceptions

* ADTs compose naturally with pure functions

In Purefun, **control flow is expressed through data**,
and ADTs are the foundation that makes this practical and safe.