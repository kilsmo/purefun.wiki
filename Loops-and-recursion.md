Loops and Recursion

Purefun is a **purely functional language**. It does **not** include traditional imperative loops such as `for`, `while`, or `do…while`.

Iteration and repeated computation are expressed using:

* **Recursion** — the primary mechanism

* **Higher-order functions** — such as `map`, `filter`, `fold`, and `reduce`

All recursive and iterative operations are **pure and immutable**.

## 1. Recursion Basics

Recursive functions are defined like any other function.

**Base cases** stop recursion

**Recursive cases** call `self()` to refer to the current function

Example: factorial

```
pure factorial(n int) : int
  n == 0 -> 1
  _ -> n * self(n - 1)
```

Explanation:

Base case: `n == 0` returns 1

Recursive case: multiply `n` by `self(n - 1)`

self() always refers to the current function

## 2. Recursion with Lists

Lists are naturally processed with recursion.

Example: sum of a list

```
pure sumList(lst List<int>) : int
  lst == List<int>() -> 0
  _ -> head(lst) + self(tail(lst))
```

Base case: empty list returns 0

Recursive case: `head(lst)` plus recursive sum of `tail(lst)`

Recursive calls are pure and do not modify the original list

Nested Lists Example

```
pure sumNested(lst List<List<int>>) : int
  lst == List<List<int>>() -> 0
  _ -> self(head(lst)) + self(tail(lst))
```

Nested lists are processed recursively

Type safety ensures `head(lst)` has the expected inner list type

## 3. Iteration via Higher-Order Functions

When possible, use higher-order functions to express iteration concisely:

```
numbers = List<int>(1, 2, 3, 4, 5)

squared = map(
  (x int) : int -> x * x,
  numbers
)  # List<int>(1, 4, 9, 16, 25)
```

Other common higher-order functions:

`filter` — keeps elements that satisfy a predicate

`fold` / `reduce` — combines list elements into a single value

Benefits:

* Avoids explicit recursion

* Makes code more readable

* Preserves immutability and purity

4. Tail Recursion Optimization

Purefun encourages **tail-recursive functions** for efficiency:

* A function is **tail-recursive** if the recursive call is the last action in the function

* Tail-recursive functions can run in **constant stack space**

Example: tail-recursive sum

```
pure sumTail(lst List<int>, acc int) : int
  lst == List<int>() -> acc
  _ -> self(tail(lst), acc + head(lst))
```

`acc` accumulates the result

Avoids stack growth even for large lists

## 5. Design Principles

* No mutable counters or loop variables

* Recursion and higher-order functions replace traditional loops

* Pattern matching and guards make branching natural

* Functions always return values; there are **no statements**

* `self()` is the only valid way to call a function recursively