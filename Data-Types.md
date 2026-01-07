Purefun types are lightweight, immutable data records.
They allow you to group values under named fields and create structured data. All types are immutable by default.

## 1. Type Declaration

Types are declared using the type keyword:

```
type Point
  x int
  y int
```

* Point has two fields: `x` and `y`, both of type `int`.

* Fields are **immutable** once a value is assigned.

* Types can only contain other **pure expressions** as fields.

## 2. Nested Structures

Types can contain nested structures:

```
type Person
  name string
  age int
  address
    street string
    city string
```

* `address` is a nested structure inside `Person`.

* Nested types are defined **inline** for readability.

* Each level of nesting is **immutable** and fully typed.

## 3. Construction

Types can be instantiated using **named arguments** (recommended) or **positional arguments** (allowed but less safe).

Named Arguments (Recommended)
```
john = Person(
  name: 'John',
  age: 42,
  address: (street: 'Main St', city: 'Bigtown')
)
```

* Field names match the type declaration.

* Improves readability and safety.

* Works naturally with nested structures.

Positional Arguments (Allowed)
```
john = Person('John', 42, ('Main St', 'Bigtown'))
```

Fields are assigned in the order they are declared.

Less readable and more error-prone if the type changes.

## 4. Accessing Fields

Fields are accessed using dot notation:

```
john.name`           # 'John'
john.address.city   # 'Bigtown'
```

* Nested fields are accessed by chaining dots.

* Accessing a field does not create a copy; all values remain immutable.

## 5. Immutable Updates

Since types are immutable, updating a field produces a new instance:

```
john2 = john(address: (street: 'New St'))
```

`john` remains unchanged.

`john2` is a new instance with the updated street.

You can update nested structures using named arguments at the appropriate level:

```
john3 = john(address: (street: 'New St', city: 'Smalltown'))
```

## 6. Notes

**Immutability**: All fields cannot be modified after creation.

**Lightweight**: Types are intended for simple structured data.

**Lexical scope and closures**: Types can be captured in closures or higher-order functions.

**Future extensions**: Purefun may eventually support tuples, enums, generics, and other type categories.

**Best practice**: Prefer named argument construction and immutable updates for clarity and safety.
