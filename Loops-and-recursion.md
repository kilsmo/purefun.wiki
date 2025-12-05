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
