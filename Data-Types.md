Purefun types are **lightweight, immutable data records**.  
They allow you to group values under named fields and create structured data.

## 1. Type Declaration

Types are declared using the `type` keyword:

```
type Point
  x int
  y int
```

* `Point` has two fields: `x` and `y`, both integers.

* Types are immutable by default; once created, their fields cannot be modified.

## 2. Nested Structures

Types can contain nested substructures:

```
type Person
  name string
  age int
  address
    street string
    city string
```

`address` is a nested structure inside `Person`.

Nested structures are defined inline for clarity.

## 3. Construction

Types can be instantiated **positionally** or using **named arguments**.

### Positional (allowed)

`john = Person('John', 42, ('Main St', 'Bigtown'))`

* Fields are assigned in the order they are declared.

* Less readable for complex types; prone to errors if the order changes.

### Named (recommended)

```
john = Person(
  name: 'John',
  age: 42,
  address: (street: 'Main St', city: 'Bigtown')
)
```

* Fields are explicitly named, improving readability and safety.

* Works naturally with nested structures.

### Notes

* All fields are **immutable** after construction.

* Types are **lightweight** and intended for simple structured data.

* Future extensions may include additional type categories (tuples, enums, generics, etc.).
