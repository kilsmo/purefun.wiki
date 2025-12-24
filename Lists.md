Lists in Purefun are **immutable, ordered collections** of elements of the same type.

They use a generic type `List<T>`, where `T` is the element type.

All operations on lists produce **new lists**; existing lists are never modified.

## 1. Creating Lists

**Empty List**

```
emptyList = List<int>()   # Empty list of integers
```

**Non-Empty List**

```
numbers = List<int>(1, 2, 3, 4, 5)
names   = List<string>('Alice', 'Bob', 'Charlie')
nested  = List<List<int>>(List<int>(1, 2), List<int>(3, 4))
```

Notes:

* Lists can be **nested**, e.g., `List<List<int>>`

* Lists can appear inline in expressions

## 2. Accessing Elements

```
numbers = List<int>(1, 2, 3, 4, 5)

first = head(numbers)   # 1
rest  = tail(numbers)   # List<int>(2, 3, 4, 5)
```

`head` returns the first element

`tail` returns a list of all elements **except the first**

Both are **pure functions**

**Safety**: Accessing `head` or `tail` of an empty list is a **runtime error**.

## 3. List Operations

**Prepend an Element**

newList = prepend(0, numbers)   # List<int>(0, 1, 2, 3, 4, 5)

**Concatenate Lists**

combined = concat(numbers, List<int>(6, 7))   # List<int>(1, 2, 3, 4, 5, 6, 7)

**Length**
len = length(numbers)   # 5

Indexing
second = numbers[1]   # 2 (zero-based indexing)


**Safety**: Indexing outside the bounds of a list is a runtime error.

All operations produce **new lists**; the original list is never modified.

## 4. Iterating / Mapping

**Map**

Applies a function to each element:

```
pure double(x int) : int
  x * 2

numbers = List<int>(1, 2, 3)
doubles = map(double, numbers)   # List<int>(2, 4, 6)
```

**Map**

Keeps elements matching a condition:

```
evens = filter(
  (x int) : bool
    x % 2 == 0,
  numbers
)   # List<int>(2)
```

Notes:

* Anonymous functions in `map` / `filter` must declare **parameter types** and **return types**

* Purity is **inferred automatically**

## 5. Recursion with Lists

Lists integrate naturally with recursive functions:

```
pure sumList(lst List<int>) : int
  lst == List<int>() -> 0
  _ -> head(lst) + sumList(tail(lst))

sumList(numbers)   # 15
```

Recursive calls **do not modify the original list**

`self()` can be used to refer to the function recursively

Works naturally with **expressions and guards**

**Example with Nested Lists**

```
pure sumNested(lst List<List<int>>) : int
  lst == List<List<int>>() -> 0
  _ -> sumList(head(lst)) + sumNested(tail(lst))
```

Notes:

* Nested lists can be processed recursively

* Type safety ensures `head(lst)` has the expected inner list type

## 6. Notes and Best Practices

* **Immutability**: All list operations (prepend, concat, map, filter) return new lists

* **Safety**: `head`, `tail`, and indexing require non-empty lists / valid indices

Nesting: Lists can be nested to any depth (List<List<T>>)

Anonymous functions: Must have explicit parameter and return types; purity is inferred

Zero-Based Indexing: List indices start at 0

Lists in Purefun are **first-class values**, fully immutable, and integrate with pattern matching, recursion, and higher-order functions.