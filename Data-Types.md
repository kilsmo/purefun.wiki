# Datatypes

Purefun types are **lightweight, immutable data records**. They are used to group values under named fields and to model structured data.

All types and all of their fields are **immutable by default**.

---

## 1. Type Declarations

Types are declared using the `type` keyword:

```
type Point
  x int
  y int
```

Properties:

* `Point` has two fields: `x` and `y`, both of type `int`
* Fields are **immutable** once a value is assigned
* Type fields may only contain **pure values**

Types define *structure only*; they do not contain behavior.

---

## 2. Nested Structures

Types may contain **nested structures**, defined inline:

```
type Person
  name string
  age int
  address
    street string
    city string
```

Notes:

* `address` is a nested structure within `Person`
* Nested structures do not introduce named types
* Each nesting level is fully typed and immutable

Nested structures improve locality and readability for grouped data.

---

## 3. Construction

Values of a type are created by calling the type name as a constructor.

Purefun supports two construction styles:

* **Named arguments** (recommended)
* **Positional arguments** (allowed, but less safe)

### Named Argument Construction (Recommended)

```
john = Person(
  name: 'John',
  age: 42,
  address: (street: 'Main St', city: 'Bigtown')
)
```

Advantages:

* Field names must match the type declaration
* Order-independent
* Clear and robust to future changes
* Works naturally with nested structures

### Positional Argument Construction

```
john = Person('John', 42, ('Main St', 'Bigtown'))
```

Rules:

* Fields are assigned in declaration order
* Less readable
* More error-prone if the type definition changes

---

## 4. Accessing Fields

Fields are accessed using **dot notation**:

```
john.name           # 'John'
john.address.city   # 'Bigtown'
```

Rules:

* Nested fields are accessed by chaining dots
* Field access never mutates data
* No copies are created; values remain immutable

---

## 5. Immutable Updates

Because types are immutable, updating a field creates a **new instance**.

```
john2 = john(address: (street: 'New St'))
```

* `john` remains unchanged
* `john2` is a new value with the updated field

Nested updates use named arguments at the appropriate level:

```
john3 = john(address: (street: 'New St', city: 'Smalltown'))
```

Only the specified fields are replaced; all other fields are preserved.

---

## 6. Semantics and Notes

* **Immutability**: Fields cannot be modified after creation
* **Lightweight**: Types are intended for simple structured data
* **Pure values**: Type instances contain no behavior or side effects
* **Lexical scope**: Type values can be captured by functions and closures

### Best Practices

* Prefer **named argument construction**
* Prefer **immutable updates** over reconstruction
* Use nested structures for logically grouped data

### Future Extensions

Purefun may later introduce additional type categories, such as:

* Tuples
* Enums / sum types
* Generics
* Additional structural type forms

These are not part of the current language definition.
