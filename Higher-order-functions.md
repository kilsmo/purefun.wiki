Higher-order functions are functions that **take other functions** as parameters or **return functions**.
Because Purefun treats functions as values, these patterns are natural and expressive.

Purefun supports both **named functions** and **anonymous functions**, and both can be recursive.

## 1. Passing Functions as Arguments

Functions can be passed just like any other value.

```
pure applyTwice(f (num) : num, x num) : num
  f(f(x))
```

Usage:

```
pure inc(n num) : num
  n + 1

applyTwice(inc, 5) // returns 7
```
