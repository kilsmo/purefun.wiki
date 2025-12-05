Tuples in Purefun are lightweight, immutable groupings of values.
They are ideal for returning multiple results or structuring data without defining a full type.

Purefun tuples are written using parentheses:

```
(1, 2)
('x', true, 99)
```

Tuples can contain any number of elements.

## 1. Tuple Construction

Tuples are created simply by listing values:

```
point = (10, 20)
info = ('Nick', 42, true)
```

Nested tuples are allowed:

```
nested = (1, (2, 3))
```

## 2. Tuple Destructuring

Tuples can be destructured anywhere a pattern is used:

### 2.1 In a binding

```
(x, y) = (3, 7)
```

Now `x = 3` and `y = 7`.

With nested tuples:

```
(a, (b, c)) = (1, (2, 3))
```

### 2.2 In a function parameter

```
pure addPair(p (num, num)) : num
  (x, y) = p
  x + y
```

Or destructure directly in the parameter:

```
pure addPair((x, y) (num, num)) : num
  x + y
```

(The exact syntax can be refined later, but this expresses the intention clearly.)

### 2.3 Directly in pattern matching

## 4. Using _ for Ignoring Values

You can ignore parts of a tuple:

```
(_, y) = (1, 2)
```

Or mix:

```
(a, _, c) = (1, 2, 3)
point
  (x, y) -> 'Point: ' + x + ', ' + y
```

With mixed patterns:

```
mixed
  (x, Some(v)) -> x + v
  _ -> 0
```

## 5. Tuples vs. Types

Tuples are preferred when:

* The structure is short-lived

* The meaning is obvious from context

* You just want to return several values

Use `type` when:

* Fields require names

* You want clarity, documentation, or future extensions

* The structure is part of your program’s domain model

Example converting a tuple to a type:

```
type Point
  x num
  y num
```
