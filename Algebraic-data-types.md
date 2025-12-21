Purefun supports Algebraic Data Types, enabling expressive and safe modeling of data. ADTs come in two forms:

* **Product types** (records) — already introduced under Data Types.

* **Sum types** (variants) — introduced here.

Sum types let you describe data that can be one of several forms, each with its own associated values.

## 1. Basic Sum Type Declaration

Sum types are declared using the type keyword, with multiple constructors.

```
type Result
  Ok(value)
  Error(message)
```

This defines a type Result that is either:

* `Ok(value)`

* `Error(message)`

## 2. Using Sum Types

Constructing values
r1 = Ok(42)
r2 = Error('Something went wrong')

Pattern matching with conditional expressions

You can use the same arrow-syntax used in conditionals:

```
describe(result)
  Ok(v) -> 'Value: ' + v
  Error(msg) -> 'Error: ' + msg
```

## 3. Constructors with multiple fields

Constructors may take multiple named or positional fields:

```
type Shape
  Circle(radius num)
  Rectangle(width num, height num)
```

Using named arguments:

```
s = Rectangle(width: 10, height: 20)
```

## 4. Constructors Without Fields

A constructor can also be a simple tag:

```
type TrafficLight
  Red
  Yellow
  Green
```

Pattern match:

```
next(light)
  Red -> Green
  Green -> Yellow
  Yellow -> Red
```

## 5. Nested or Recursive ADTs

ADTs can refer to themselves:

```
type List<T>
  Empty
  Node(head T, tail List<T>)
```

Example usage:

```
letters = Node('a', Node('b', Node('c', Empty)))
```

Pattern matching handles recursion naturally:

```
length(list)
  Empty -> 0
  Node(_, tail) -> 1 + self(tail)
```

## 6. ADTs + Higher-Order Functions

Variants can contain functions:

```
type Op
  Add(func(a num, b num) : num)
  Mul(func(a num, b num) : num)
```

## 7. Immutability

All ADT values are immutable, just like records.

## 8. Use Cases

ADTs are ideal for:

* Error handling (`Result`)

* Optional values (`Maybe`)

* Trees and linked structures

* State machines

* Commands and messages

* Abstract syntax trees (ASTs)
