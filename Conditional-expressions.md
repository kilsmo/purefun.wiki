In Purefun, conditionals are expressions, meaning they always produce a value.
You can use them wherever a value is expected — in bindings, function returns, or top-level expressions.

## 1. Basic Conditional Expression (Arrow Syntax)

```
age < 13 -> 'child'
age < 18 -> 'teenager'
_ -> 'adult'
```

Each line evaluates a condition (`age < 13`, `age < 18`).

`_` acts as a **catch-all / default case**.

The first matching condition determines the returned value.

** Binding Example **

```
category =
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

`category` now holds the value corresponding to the first true condition.

## 2. Conditional Expression (Indented Syntax)

Purefun also supports indentation-based conditional expressions:

```
age < 13
  'child'
age < 18
  'teenager'
_
  'adult'
```

* Each condition is followed by an **indented result expression**.

* `_` is still the default.

This form is fully equivalent to the arrow syntax.

## 3. Match Expressions

**Match expressions** branch on a value:

```
color
  'red' -> 'Stop'
  'green' -> 'Go'
  _ -> 'Unknown'
```

* `color` is compared to each pattern.

* `_` is the default if no patterns match.

* The match expression **returns the value** associated with the first matching pattern.

## 4. Usage in Functions and Bindings

Conditionals and match expressions can appear **inside any expression context**:

```
pure ageCategory(age num) : string
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

* Evaluates to 'child', 'teenager', or 'adult' depending on `age`.

Supports **short-circuit evaluation**: evaluation stops at the first matching condition.

## 5. Notes
 
Conditionals are **pure expressions**, never performing side effects themselves.

Both arrow and indented forms are **interchangeable**, use whichever improves readability.

Match expressions and conditionals integrate naturally into **bindings, functions, and closures**.