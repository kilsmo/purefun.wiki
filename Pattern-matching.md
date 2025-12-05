Pattern matching is one of Purefun’s most powerful features.
It allows expressions to be inspected and deconstructed by comparing them against structured patterns.
Each pattern is checked **top-to-bottom**, and the first matching branch is executed.

Pattern matching in Purefun appears in two places:

1. Conditional expressions (value -> expr)

2. Function bodies (same syntax, but often multiline)

This page describes all supported patterns.

## 1. Literal Patterns

Match against simple literal values:

```
x
  0 -> 'zero'
  1 -> 'one'
  _ -> 'other'
```

Works with numbers, strings, booleans, and characters.

## 2. Wildcard Pattern

_ matches anything and does not bind a name.

```
status
  'ok' -> 'Success'
  _ -> 'Unknown'
```

Always put _ last.

## 3. Variable Binding Patterns

A pattern can bind a name, capturing part of a value:

```
x
  v -> 'Value: ' + v
```

This is useful when you don’t care about the structure, only the value.

## 4. Constructor Patterns (for ADTs)

ADTs defined using the type system can be destructured directly.

Example with `Maybe<T>`:

```
m
  Some(v) -> 'Got: ' + v
  None -> 'Missing'
```

Example with tuples:

```
point
  (x, y) -> 'Coordinates: ' + x + ', ' + y
```

## 5. List Patterns

If you want these, we can later extend the list syntax, but for now Purefun supports:

**Head/Tail pattern**

```
list
  [] -> 0
  [h | t] -> h + self(t)
```

or equivalent ADT-style lists:

list
  Empty -> 0
  Node(head, tail) -> head + self(tail)

(Depending on how lists are fully defined in the standard library.)

## 6. Match Blocks

A match block can be used directly on any expression:

```
color
  'red' -> 'Stop'
  'green' -> 'Go'
  _ -> 'Unknown'
```

## 7. Multi-line Pattern Bodies

A pattern may return a multi-line expression:

```
p
  Some(v) ->
    squared = v * v
    'Squared: ' + squared

  None ->
    'No value'
```

The value of the **last expression** becomes the result.

## 8. Exhaustiveness

Purefun does **not yet** enforce exhaustiveness,
but adding `_` as a final pattern is strongly encouraged.

## 9. Best Practices

Put specific patterns first, `_` last.

Use constructor patterns to avoid manual data unpacking.

Prefer match expressions over chained conditionals.

Example transforming nested matches into a single clean structure:

```
result
  Ok(v) ->
    v > 0 -> 'Positive'
    _ -> 'Zero or negative'

  Error(msg) ->
    'Error: ' + msg
```
