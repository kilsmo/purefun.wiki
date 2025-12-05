Closures and scoping are essential concepts in functional programming. Purefun keeps them simple and predictable.

## 1. Lexical Scoping

Purefun uses **lexical (static) scoping**, which means:

* A function can access variables defined in its surrounding scope.

* This access is fixed at definition time, not call time.

Example:

```
x = 10

pure addX(n num) : num
  x + n
```

Here, `addX(5)` always returns `15`, because it captures `x` from the surrounding scope.
