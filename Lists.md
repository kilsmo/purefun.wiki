Lists are immutable, ordered collections of elements of the same type. Purefun uses a generic list type `List<T>`, where `T` is the element `type`.

## 1. Creating Lists

**Empty list**

```
emptyList = List<int>()  // Empty list of integers
```

**Non-empty list**

```
numbers = List<int>(1, 2, 3, 4, 5)
names = List<string>('Alice', 'Bob', 'Charlie')
```

## 2. Accessing Elements

* **Head** → first element of the list

* **Tail** → all elements except the first

```
numbers = List<int>(1, 2, 3, 4, 5)

first = head(numbers)   // 1
rest  = tail(numbers)   // List<int>(2, 3, 4, 5)
```

* `head` and `tail` are **pure functions**

* Accessing `head` of an empty list is an error

## 3. List Operations

* **Prepend** an element

```
newList = prepend(0, numbers)  // List<int>(0, 1, 2, 3, 4, 5)
```

* **Concatenate** lists

```
combined = concat(numbers, List<int>(6, 7))  // List<int>(1,2,3,4,5,6,7)
```

* **Length**

```
len = length(numbers)  // 5
```
* **Indexing**

```
second = numbers[1]  // 2
```

## 4. Iterating / Mapping

* `map` applies a function to each element:

```
numbers = List<int>(1, 2, 3)
doubles = map(double, numbers)  // List<int>(2, 4, 6)
```

`filter` keeps elements matching a condition:

```
evens = filter(lambda x: x % 2 == 0, numbers)  // List<int>(2)
```

## 5. Recursion with Lists

Lists work naturally with **recursive functions**:

```
pure sumList(lst List<int>) : int
  lst == List<int>() -> 0
  _ -> head(lst) + sumList(tail(lst))
```

* `sumList(numbers) → 15`

* Recursive operations on lists are **pure and immutable**

## 6. Notes

* Lists are **immutable**: operations like `prepend` or `concat` create **new lists**

* `head` and `tail` are safe only on **non-empty lists**

* Lists can be nested: `List<List<int>>` is valid
