Purefun uses **recursion** instead of traditional loops.

Recursion allows functions to repeatedly process data while remaining pure and predictable.

## 1. Basic Recursion

```
pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Base case: `n <= 1` returns 1

Recursive case multiplies `n` by `self(n - 1)`

`self()` calls the current function recursively

## 2. Recursion with Accumulators

Example — factorial with an accumulator:

```
pure factorialAcc(n num, acc num = 1) : num
  n <= 1 -> acc
  _ -> self(n - 1, n * acc)
```

* `acc` carries intermediate results

* Recursion avoids loops but remains pure

* The compiler may optimize recursive calls internally

## 3. Recursion with Numeric Ranges

Example — summing numbers from `1` to `n`:

```
pure sumUpTo(n num) : num
  pure inner(i num, acc num) : num
    i <= 0 -> acc
    _ -> self(i - 1, acc + i)

  inner(n, 0)
```

* `inner` is a local, named function

* `acc` accumulates the total sum

* Recursion works naturally with conditionals and arithmetic

## 4. Summary

* Purefun favors **pure recursion** over loops

* Recursive calls use `self()` for clarity and consistency

* Recursion composes cleanly with expressions, guards, and higher-order functions
