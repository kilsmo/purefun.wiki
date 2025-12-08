Purefun uses **recursion** instead of traditional loops. Recursion allows functions to repeatedly process data while remaining pure and predictable.

## 1. Basic Recursion

```
pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Base case: `n <= 1` returns `1`.

Recursive case multiplies `n` by `self(n - 1)`.

`self()` calls the current function recursively.

## 2. Tail Recursion

```
tail factorial(n num, acc num = 1) : num
  n <= 1 -> acc
  _ -> self(n - 1, n * acc)
```

* Tail recursion allows runtime optimization.

* `self()` calls the function recursively.

* `acc` carries intermediate results.

## 3. Recursion with Numeric Ranges

Example — summing numbers from `1` to `n`:

```
pure sumUpTo(n num) : num
  tail inner(i num, acc num) : num
    i <= 0 -> acc
    _ -> self(i - 1, acc + i)

  inner(n, 0)
```

* `acc` accumulates the total sum.

* Tail recursion ensures no call stack growth.

## 4. Summary

Purefun favors `**pure recursion** over loops.

Tail recursion is preferred for performance.

Recursive calls always use self() for clarity and consistency.

Works naturally with conditionals, expressions, and numeric computations.
