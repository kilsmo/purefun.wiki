Lists in Purefun are **immutable, ordered collections** of elements of the same type.

They use the generic type `List<T>`, where `T` is the element type.

All operations on lists produce **new lists**.
Existing lists are never modified.

## 1. Creating Lists

**Empty List**

```
emptyList = List<int>()
```

Creates an empty list of integers.

**Non-Empty Lists**

```
numbers = List<int>(1, 2, 3, 4, 5)
names   = List<string>('Alice', 'Bob', 'Charlie')
nested  = List<List<int>>(List<int>(1, 2), List<int>(3, 4))
```

Notes:

* All elements must have the same type

* Lists may be **nested** (`List<List<T>>`)

* List literals are expressions and may appear inline

## 2. Accessing Elements

```
numbers = List<int>(1, 2, 3, 4, 5)

# 1
first = head(numbers)
# List<int>(2, 3, 4, 5)
rest  = tail(numbers)
```

* `head(list)` returns the first element

* `tail(list)` returns a list containing all elements **except the first**

* Both functions are **pure**

**Safety**

* Calling `head` or `tail` on an empty list is a **runtime error**

Safety is enforced by program structure, not mutation or checks

## 3. List Operations

**Prepending an Element**

```
# List<int>(0, 1, 2, 3, 4, 5)
newList = prepend(0, numbers)
```

**Concatenating Lists**

```
# List<int>(1, 2, 3, 4, 5, 6, 7)
combined = concat(numbers, List<int>(6, 7))
```
**Length**

```
# 5
len = length(numbers)
```

**Indexing**

```
# 2 (zero-based)
second = numbers[1]
```

**Safety**

* Indexing outside the bounds of a list is a **runtime error**

* All operations return **new lists**

* The original list is never modified

## 4. Mapping and Filtering

**Map**

Applies a function to each element of a list.

```
pure double(x int) : int
  x * 2

numbers = List<int>(1, 2, 3)

# List<int>(2, 4, 6)
doubles = map(double, numbers)
```

**Filter**

Keeps elements that satisfy a predicate.

```
# List<int>(2)
evens = filter(
  (x int) : bool
    x % 2 == 0,
  numbers
)
```

Notes:

* Functions passed to `map` and `filter` must be **pure**

* Anonymous functions must declare:

  * parameter types

  * return type

* Purity is enforced by the language

## 5. Recursion with Lists

Lists integrate naturally with recursive functions.

```
pure sumList(lst List<int>) : int
  lst == List<int>() -> 0
  _ -> head(lst) + self(tail(lst))
```

Usage:

```
# 15
sumList(numbers)
```

Notes:

* The original list is never modified

* Recursion uses `self()` explicitly

* Base cases prevent invalid access to empty lists

**Nested Lists**

```
pure sumNested(lst List<List<int>>) : int
  lst == List<List<int>>() -> 0
  _ -> sumList(head(lst)) + self(tail(lst))
```

* Nested lists can be processed recursively

* Type safety guarantees correct inner list types

## 6. Notes and Best Practices

* **Immutability**
All list operations return new lists

* **Safety**
`head`, `tail`, and indexing require valid input

* **Recursion-first**
Prefer recursion or higher-order functions over indexing

* **Zero-based indexing**
List indices start at `0`

* **First-class values**
Lists may be passed, returned, captured, and composed freely

Lists in Purefun are designed to work seamlessly with:

* recursion

* higher-order functions

* closures

* immutable data modeling
