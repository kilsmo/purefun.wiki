Loops and Recursion

Purefun is a **purely functional language**.
It deliberately does *not* provide imperative looping constructs such as `for`, `while`, or `do…while`.

All repetition and iteration are expressed using:

* **Recursion** — the fundamental mechanism

* **Higher-order functions** — such as `map`, `filter`, `fold`, and `reduce`

All recursive and iterative computation in Purefun is:

* pure

* immutable

* expression-based

There are no mutable counters, loop variables, or statements.

## 1. Recursion Basics

Recursive functions are declared like any other function.

A recursive function consists of:

* **Base cases** — terminate recursion

* **Recursive cases** — invoke `self()` to continue computation

Example — factorial:

```
pure factorial(n int) : int
  n == 0 -> 1
  _ -> n * self(n - 1)
```

Explanation:

* Base case: `n == 0` returns `1`

* Recursive case: multiply `n` by the factorial of `n - 1`

* `self()` always refers to the **current function definition**

Recursion is explicit and statically visible.

## 2. Recursion with Lists

Lists are naturally processed using recursion.

Example — sum of a list:

```
pure sumList(lst List<int>) : int
  lst == List<int>() -> 0
  _ -> head(lst) + self(tail(lst))
```

Explanation:

* Base case: an empty list returns `0`

* Recursive case:

  * `head(lst)` returns the first element

  * `tail(lst)` returns the remaining list

* The original list is never modified

**Nested Lists**

Recursive functions compose naturally over nested structures.

```
pure sumNested(lst List<List<int>>) : int
  lst == List<List<int>>() -> 0
  _ -> sumList(head(lst)) + self(tail(lst))
```

Notes:

* Each level of structure is handled independently

* Type safety guarantees correct element types at every step

* No runtime mutation occurs

## 3. Iteration via Higher-Order Functions

When appropriate, higher-order functions provide a concise and declarative alternative to explicit recursion.

Example — mapping over a list:

```
numbers = List<int>(1, 2, 3, 4, 5)

squared = map(
  (x int) : int
    x * x,
  numbers
)
# List<int>(1, 4, 9, 16, 25)
```

Common higher-order iteration functions include:

* `map` — transform each element

* `filter` — keep elements that satisfy a predicate

* `fold` / `reduce` — combine elements into a single value

Benefits:

* No explicit recursion

* Improved readability

* Stronger intent expression

* Preserved immutability and purity

## 4. Tail Recursion

Purefun encourages **tail-recursive** functions for efficiency.

A function is tail-recursive when:

* The recursive call is the **final operation**

* No computation occurs after the recursive call returns

Tail-recursive functions can be executed in **constant stack space**.

Example — tail-recursive list sum:

```
pure sumTail(lst List<int>, acc int) : int
  lst == List<int>() -> acc
  _ -> self(tail(lst), acc + head(lst))
```

Explanation:

* `acc` accumulates the running result

* No stack growth occurs for large lists

* Behavior is equivalent to an imperative loop, but remains pure

## 5. Design Principles

Purefun’s approach to iteration is guided by the following principles:

* No mutable loop variables or counters

* No statements — only expressions

* Recursion replaces traditional loops

* Higher-order functions express common iteration patterns

* `self()` is the only valid way to perform recursion

* All repetition is explicit, analyzable, and referentially transparent
