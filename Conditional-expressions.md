Purefun treats conditionals as expressions, meaning they always return a value. You can use them wherever a value is expected — in bindings, function returns, or top-level expressions.

## 1. Basic Conditional Expression (Arrow Syntax)

```
age < 13 -> 'child'
age < 18 -> 'teenager'
_ -> 'adult'
```

* Each line tests a condition (age < 13, age < 18).

* The _ (underscore) acts as a catch-all/default.

* The last matching condition returns the value.

You can bind the result to a variable:

```
category = 
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

## 2. Conditional Expression (Indented Syntax)

Purefun also supports indentation-based conditionals:

```
age < 13
  'child'
age < 18
  'teenager'
_
  'adult'
```

Conditions are followed by indented result expressions.

`_` still represents the catch-all/default case.

## 3. Match Expressions

Match expressions let you branch on the value of a variable:

```
color
  'red' -> 'Stop'
  'green' -> 'Go'
  _ -> 'Unknown'
```

The value of color is compared with each pattern ('red', 'green').

`_` is the default if no patterns match.

This behaves like a conditional expression and returns the matched result.

## 4. Usage Notes

Conditionals and match expressions always return a value.

Can be used inside expressions or function returns:

```
pure ageCategory(age num) : string
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

Supports short-circuit evaluation: once a match is found, remaining conditions are ignored.
