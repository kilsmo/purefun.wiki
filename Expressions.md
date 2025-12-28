In Purefun, **expressions are computations that always produce a value**.
There are no statements in Purefun — everything is an expression.

## 1. Types of Expressions

Expressions can include:

* **Literals** — numbers, strings, booleans, characters

```
42
"hello"
true
'c'
```

* **Operators** — arithmetic, comparison, logical

```
1 + 2 * 3
x > 5
!flag && ready
```

* **Function calls** — named or anonymous

```
pure double(n num) : num
  n * 2

double(10)   # returns 20
```

* **Bindings** — names bound to values

```
x = 10
y = x * 2
```

* **Conditional expressions** — return a value depending on conditions

```
category =
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

* **Match expressions** — branch on values and return a result

```
color
  'red' -> 'Stop'
  'green' -> 'Go'
  _ -> 'Unknown'
```

## 2. Expression Rules

* Every expression **returns a value**.

* Expressions can be **nested**, e.g., inside bindings, function arguments, or conditionals.

* Purefun **does not have statements** like `if`, `for`, `while`, or assignment — all logic is expressed through expressions.

* **Anonymous functions** are expressions themselves and can be used wherever a value is expected.

```
applyTwice((x num) : num x + 1, 5)   # returns 7
```

## 3. Notes

* Expressions in Purefun are **pure by default**; side effects occur only in `side` functions.

* Combining expressions with **immutability and lexical scoping** ensures predictable, safe computation.

* Expressions form the foundation for **higher-order functions, closures, and functional patterns**.
