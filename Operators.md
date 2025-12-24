# Purefun Operators

Purefun uses a familiar set of C-style operators, but with one major difference: **all operators are pure and immutable**. No operator mutates data. There is **no assignment operator** — `=` is the binding operator, used only to give a name to a value.

Example:

```
x = 10   # binding, not mutation
```

<html><head></head><body>
Category | Operators | Notes
-- | -- | --
Arithmetic | `+`, `-`, `*`, `/`, `//`, `%` | All produce new values; / returns num, `//` is integer division (`int` only), `%` is remainder (`int` only)
Comparison | `<`, `>`, `<=`, `>=`, `==`, `!=` | Structural comparison for built-in types; returns `bool`
Logical | `!`, `&`, `|`  
Binding | = | Binds a name to an immutable value; lowest precedence

</body></html>

## 2. Binding Operator

`=` binds a name to a value. Once bound, the name cannot be reassigned.

```
x = 3 + 2
y = x * 10
```

No reassignment operators exist:

```
+=, -=, *=, /=, ++, --
```

## 3. Operator Precedence (Highest → Lowest)

1. Parentheses `( … )`

2. Unary: `!`, `-` (negation)

3. Multiplicative: `*`, `/`, `%`, `//`

4. Additive: `+`, `-`

5. Comparison: `<`, `>`, `<=`, `>=`

6. Equality: `==`, `!=`

7. Logical AND: `&&`

8. Logical OR: `||`

9. Binding: `=` (lowest precedence)

Example:

```
x = 1 + 2 * 3   # x = 7
```

## 4. Associativity

* Arithmetic, comparison, and logical operators: **left-associative**

Binding operator (`=`): **non-associative**

Examples:

a = b = 3   # Error: binding is not associative
1 - 2 - 3   # (1 - 2) - 3

## 5. User-Defined Operators

Purefun currently **does not support user-defined operators**, to maintain clarity and simplicity.
If added in the future, they will remain immutable and pure.

## 6. Notes

* All operators are pure and **do not mutate data**

* `=` is only for binding, not mutation

* Short-circuit logical evaluation is guaranteed

* Arithmetic and comparison are strict on numeric types (`int` vs `num`)

* `//` provides integer division without converting to `num`
