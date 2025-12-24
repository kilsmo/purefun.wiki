Pattern matching is one of Purefun’s core features.

It allows values to be **inspected, decomposed, and transformed** using a uniform pattern syntax.

In Purefun, pattern matching is **expression-based** and **value-driven**:

* A value is matched against a sequence of patterns

* Patterns are checked **top to bottom**

* The **first matching pattern** is selected

* The result of its expression becomes the value of the whole construct

There is no special `match` keyword.

Pattern matching is simply applied **directly to a value**.

## 1. Pattern Expressions

The general form of a pattern expression is:

```
value
  pattern1 -> expr1
  pattern2 -> expr2
  ...
```

This form can be used **anywhere an expression is allowed**, including:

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

## 4. Variable Binding Patterns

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

## 5. Constructor Patterns (ADTs)

Algebraic data types can be destructured directly using constructor patterns.

Example with a `Maybe<T>` type:

```
m
  Some(v) -> 'Got: ' + v
  None -> 'Missing'
```

Constructor patterns:

* Match on the constructor name

* Destructure contained values positionally

* Fail if the constructor does not match

## 6. Tuple Patterns

Tuples are matched positionally using parentheses.

```
point
  (x, y) -> 'Coordinates: ' + x + ', ' + y
```

Nested tuple patterns are allowed:

```
value
  (a, (b, c)) -> a + b + c
```

Tuple patterns are commonly used for lightweight data grouping and multiple return values.

## 7. List Patterns

Purefun does not require special list syntax for pattern matching.

Lists are typically defined as ADTs and matched using constructor patterns.

Example ADT-style list:

```
list
  Empty -> 0
  Node(head, tail) -> head + self(tail)
```

Any additional list syntax (such as `[]` or `[h | t]`) is considered optional sugar and does not change the underlying pattern model.

## 8. Multi-line Pattern Bodies

A pattern branch may contain multiple expressions.

```
p
  Some(v) ->
    squared = v * v
    'Squared: ' + squared

  None ->
    'No value'
```

The value of the **last expression** in the branch is the result.

## 9. Exhaustiveness

Purefun does **not currently enforce exhaustiveness checking**.

If no pattern matches at runtime, the result is undefined.

To avoid this, it is strongly recommended to include a final wildcard pattern:

```
value
  pattern -> expr
  _ -> defaultValue
```

## 10. Nested Pattern Expressions

Because pattern matching is expression-based, pattern expressions can be nested naturally.

```
result
  Ok(v) ->
    v > 0 -> 'Positive'
    _ -> 'Zero or negative'

  Error(msg) ->
    'Error: ' + msg
```

This eliminates the need for separate conditional or match constructs and keeps control flow explicit and local.

## 11. Best Practices

* Put **specific patterns first**, general ones later

* Use `_` as a safe fallback

* Prefer constructor and tuple patterns over manual unpacking

* Keep related branching logic in a single pattern expression

* Treat pattern matching as a primary control-flow tool

**Design Principles Recap**

* One pattern syntax everywhere

* No special `match` or `case` keywords

* Values drive control flow

* Destructuring and branching are unified

* Expressions always return values

Pattern matching in Purefun is not a feature layered on top of the language —
it *is* the language’s control flow.
