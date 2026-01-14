Pattern matching is a **foundational mechanism** in Purefun. It is the primary way to branch, destructure data, and express control flow.

Purefun’s pattern matching is **expression-based**, **value-driven**, and **uniform**:

* A value is matched against a sequence of patterns
* Patterns are evaluated **top to bottom**
* The **first matching pattern** is selected
* The result of the matching branch becomes the value of the whole expression

There is **no special `match` or `case` keyword**.

Pattern matching is applied **directly to values**, just like any other expression.

---

## 1. Pattern Expressions

The general form of a pattern expression is:

```
value
  pattern1 -> expr1
  pattern2 -> expr2
  ...
```

This construct is an **expression**, not a statement.

It can appear:

* At the top level
* Inside function bodies
* Nested inside other expressions
* Anywhere a value is expected

Pattern expressions always evaluate to a value.

---

## 2. Literal Patterns

Literal patterns match **exact values**.

```
x
  0 -> 'zero'
  1 -> 'one'
  _ -> 'other'
```

Supported literal patterns include:

* Numbers
* Strings
* Booleans
* Characters

Literal patterns are most useful for small finite cases and guards.

---

## 3. Wildcard Pattern (`_`)

The wildcard pattern `_`:

* Matches **any value**
* Binds **no variables**
* Always succeeds

```
status
  'ok' -> 'Success'
  _ -> 'Unknown'
```

Because `_` always matches, it should normally appear **last**.

---

## 4. Variable Binding Patterns

A bare identifier matches **any value** and binds it to a name.

```
x
  v -> 'Value: ' + v
```

Characteristics:

* Always matches
* Captures the matched value
* Shadows all following patterns

Variable binding patterns are useful when the value matters, but its structure does not.

---

## 5. Constructor Patterns (Choices and ADTs)

Values created using `choice` declarations are destructured using constructor patterns.

Example with `Maybe<T>`:

```
m
  Some(v) -> 'Got: ' + v
  None -> 'Missing'
```

Constructor patterns:

* Match on the constructor name
* Destructure contained values **positionally**
* Fail if the constructor does not match

This applies uniformly to all choices, including `Result`, domain-specific ADTs, and lists.

---

## 6. Tuple Patterns

Tuples are matched positionally using parentheses.

```
point
  (x, y) -> 'Coordinates: ' + x + ', ' + y
```

Nested tuple patterns are supported:

```
value
  (a, (b, c)) -> a + b + c
```

Tuple patterns are commonly used for lightweight grouping and multi-value returns.

---

## 7. List Patterns

Purefun does not rely on special list pattern syntax.

Lists are matched using their **underlying constructors**, just like any other choice type.

Example (ADT-style list):

```
lst
  Empty -> 0
  Node(head, tail) -> head + self(tail)
```

Any alternative syntax (such as `[]` or `[h | t]`) is optional sugar and does not change the core model.

---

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

Rules:

* Expressions are evaluated top to bottom
* The **last expression** is the result of the branch

---

## 9. Exhaustiveness and Safety

Purefun does **not currently enforce exhaustiveness checking**.

If no pattern matches at runtime, behavior is undefined.

Best practice is to include a final wildcard branch:

```
value
  pattern -> expr
  _ -> defaultValue
```

This makes control flow explicit and total.

---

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

This replaces traditional conditionals and keeps branching **local and explicit**.

---

## 11. Best Practices

* Put **specific patterns first**, general ones later
* Always include a wildcard fallback when appropriate
* Prefer constructor and tuple patterns over manual extraction
* Keep related branching logic in a single pattern expression
* Use pattern matching as your primary control-flow tool

---

## Design Principles Recap

* One pattern syntax everywhere
* No `match`, `case`, or `switch` keywords
* Values drive control flow
* Destructuring and branching are unified
* All control flow is expression-based

Pattern matching in Purefun is not layered on top of the language —
it **is** the language’s control flow model.
