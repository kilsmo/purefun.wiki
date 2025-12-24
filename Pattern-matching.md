Pattern matching is one of Purefun’s core features.
It allows values to be inspected, decomposed, and transformed using a uniform pattern syntax.

In Purefun, pattern matching is expression-based and value-driven:

A value is matched against a sequence of patterns

Patterns are checked top to bottom

The first matching pattern is selected

The result of its expression becomes the value of the whole construct

There is no special match keyword.
Pattern matching is simply applied directly to a value.

## 1. Pattern Expressions

The general form of a pattern expression is:

```
value
  pattern1 -> expr1
  pattern2 -> expr2
  ...
```

This form can be used ***anywhere an expression is allowed***, including:

* At the top level

* Inside function bodies

* Nested inside other expressions

## 2. Literal Patterns

Literal patterns match exact values.

```
x
  0 -> 'zero'
  1 -> 'one'
  _ -> 'other'
```

Supported literal types include:

* Numbers

* Strings

* Booleans

* Characters

## 3. Wildcard Pattern (_)

The wildcard pattern `_` matches any value and binds nothing.

```
status
  'ok' -> 'Success'
  _ -> 'Unknown'
```

Because `_` always matches, it should normally appear last.

4. Variable Binding Patterns

A bare identifier pattern matches any value and binds it to a name.

```
x
  v -> 'Value: ' + v
```

This pattern:

* Always matches

* Captures the value in `v`

* Shadows any following patterns

Variable binding patterns are useful when you care about the value but not its structure.