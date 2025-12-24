Purefun includes two essential algebraic data types for representing optional values and error-aware computations:

* Maybe — for values that may or may not exist

* Result — for computations that may succeed or fail

Both types encourage **explicit handling of absence and failure**, making programs safer, more predictable, and easier to reason about.

## 1. The `Maybe<T>` Type

`Maybe<T>` represents a value that is either present or absent.

```
type Maybe<T>
  Some(value T)
  None
```

### 1.1 Construction

x = Some(42)
y = None

### 1.2 Accessing values with pattern expressions

The only way to safely access a `Maybe` value is through pattern matching.

```
pure describe(m Maybe<T>) : string
  Some(v) -> 'Value: ' + v
  None -> 'No value'
```

There is no implicit unwrapping and no default success path.

### 1.3 Typical usage

Returning an optional result from a function:

```
pure findIndex(list List<T>, target T) : Maybe<num>
  list
    Empty -> None
    Node(head, tail) ->
      head == target ->
        Some(0)
      _ ->
        self(tail)
          Some(i) -> Some(i + 1)
          None -> None
```

This example demonstrates:

* Structural matching on ADTs

* Nested pattern expressions

* Explicit handling of all cases

## 2. The `Result<T>` Type

`Result<T>` represents a computation that may succeed or fail with an error value.

```
type Result<T>
  Ok(value T)
  Error(message string)
```

### 2.1 Construction

```
success = Ok(10)
failure = Error('Invalid input')
```

### 2.2 Handling results

Results are handled using the same pattern-expression syntax.

```
pure format(result Result<num>) : string
  Ok(v) -> 'Result: ' + v
  Error(msg) -> 'Error: ' + msg
```

There is no implicit success path and no exception mechanism.

## 3. Why Use `Maybe` and `Result`?

These types:

* Eliminate hidden control flow

* Make failure states explicit

* Enable local reasoning about behavior

* Improve predictability and composability

In Purefun, absence and failure are modeled as **data**, not control flow.

## 4. Interaction with Higher-Order Functions

Because `Maybe` and `Result` are ordinary ADTs, they work naturally with higher-order functions.

### 4.1 Mapping over `Maybe`

```
pure mapMaybe(m Maybe<T>, fn (T -> U)) : Maybe<U>
  Some(v) -> Some(fn(v))
  None -> None
```

### 4.2 Mapping over `Result`

```
pure mapResult(r Result<T>, fn (T -> U)) : Result<U>
  Ok(v) -> Ok(fn(v))
  Error(msg) -> Error(msg)
```

These functions preserve failure while transforming successful values.

## 5. Common Patterns

### 5.1 Providing a default value

```
pure fromMaybe(m Maybe<T>, default T) : T
  Some(v) -> v
  None -> default
```

### 5.2 Producing a `Result`

```
pure parseInt(text string) : Result<num>
  text == '' -> Error('Empty string')
  _ -> Ok(text.toNum()) // example future stdlib feature
```

This example illustrates:

* Using pattern expressions for validation

* Returning structured errors instead of throwing exceptions

## 🔍 Design Principles Recap

* Absence and failure are represented explicitly

* There is no implicit unwrapping

* Pattern matching is the only way to access values

* `Maybe` and `Result` compose naturally with higher-order functions

* Error handling is part of normal control flow

In Purefun, failure is not exceptional —
it is **modeled, matched, and transformed like any other value**.