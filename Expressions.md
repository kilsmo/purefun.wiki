Expressions in Purefun are **computations that produce a value**.  

They can use **literals**, **operators**, **function calls**, and **bindings**.

## 1. Bindings

The `=` operator creates a **binding** between a name and an immutable value:

`i = 3 + 2`

* i is now bound to the value 5

* Once bound, i cannot be changed (immutable)

**Note:** `=` is not an assignment operator like in C or Java; it only creates a binding.

## 2. Operators

Purefun supports **C-style operators**:

### Comparison

* `<` less than `a < b`

* `>` greater than `a > b`

* `<=` less or equal `a <= b`

* `>=` greater or equal `a >= b`

* `==` equal `a == b`

* `!=` not equal `a != b`

* `!` logical NOT `!true`

### Arithmetic

* `+` addition `3 + 2`

* `-` subtraction `5 - 1`

* `*` multiplication `2 * 4`

* `/` division `10 / 2`

* `%` modulo `7 % 3`


### Logical

* `&&` logical AND `true` and `false` 

* `||` logical OR `true` or `false`

Expressions can be **nested** and combined freely.

## 3. Function return values

* Every expression returns a value.

* In a function, the last expression automatically becomes the return value:

```
pure double(n num) : num
  n * 2   // returns n * 2
```

* There is no return keyword in Purefun.

### Notes

* Purefun expressions are **immutable**: operators compute new values but do not change existing bindings.

* The last expression rule applies both in functions and in top-level expressions.
