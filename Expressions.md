# Expressions

In Purefun, **expressions are computations that always produce a value**.

There are no statements in Purefun — *everything* is an expression.

---

## 1. Expression Categories

Purefun supports the following kinds of expressions:

### Literals

Literal values include numbers, strings, booleans, and characters:

```
42
"hello"
true
'c'
```

### Operators

Arithmetic, comparison, and logical operators are expressions:

```
1 + 2 * 3
x > 5
!flag && ready
```

### Function Calls

Calling a function is an expression that evaluates to the function’s result:

```
pure double(n num) : num
  n * 2

# returns 20
double(10)
```

Function calls may be nested and used wherever a value is expected.

### Bindings

Binding an expression to a name is itself an expression:

```
x = 10
y = x * 2
```

The value of a binding expression is the value it binds.

### Conditional Expressions

Conditional expressions choose a value based on ordered conditions:

```
category =
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

* Conditions are evaluated top-down
* The first matching branch determines the result
* All branches must produce compatible values

### Match Expressions

Match expressions branch on a value and return a result:

```
color
  'red' -> 'Stop'
  'green' -> 'Go'
  _ -> 'Unknown'
```

Match expressions are expressions themselves and always evaluate to a value.

---

## 2. Expression Rules

* Every expression produces **exactly one value**
* Expressions may be freely **nested**
* There are no statement forms such as `if`, `for`, `while`, or assignment
* All control flow is expressed through expressions

### Anonymous Functions

Anonymous functions are expressions and may appear wherever a value is expected:

```
# returns 7
applyTwice((x num) : num x + 1, 5)
```

Anonymous functions may capture values according to normal lexical scoping rules.

---

## 3. Purity and Evaluation

* Expressions are **pure by default**
* Side effects occur only when calling `side` functions
* Evaluation respects immutability and lexical scoping

These rules ensure that expression evaluation is predictable and composable.

---

## 4. Notes

* Expressions form the foundation of Purefun’s execution model
* Higher-order functions, closures, and functional patterns are all built from expressions
* The absence of statements simplifies reasoning about code and evaluation order
