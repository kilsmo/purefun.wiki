# Maybe and Result

Purefun includes two essential **algebraic data types** for representing optional values and error-aware computations:

* **Maybe** — for values that may or may not exist
* **Result** — for computations that may succeed or fail

In modern Purefun, these are **declared using `choice`**, not `type`. This reflects that they are *closed sets of alternatives* and integrates them directly with pattern expressions.

Both types encourage **explicit handling of absence and failure**, making programs safer, more predictable, and easier to reason about.

---

## 1. The `Maybe<T>` Choice

`Maybe<T>` represents a value that is either present or absent.

```
choice Maybe<T>
  Some(value T)
  None
```

`Some` and `None` are the *only* possible shapes of a `Maybe` value.

### 1.1 Construction

```
x = Some(42)
y = None
```

There is no implicit default, null, or undefined value.

---

### 1.2 Accessing Values with Pattern Expressions

The **only** way to access a `Maybe` value is through a pattern expression.

```
pure describe(m Maybe<T>) : string
  Some(v) -> 'Value: ' + v
  None -> 'No value'
```

Key properties:

* No implicit unwrapping
* No runtime exceptions
* All cases must be handled explicitly

---

### 1.3 Typical Usage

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
* Explicit propagation of absence

---

## 2. The `Result<T>` Choice

`Result<T>` represents a computation that may succeed or fail with an error value.

```
choice Result<T>
  Ok(value T)
  Error(message string)
```

A `Result` always contains **either** a success value **or** an error value — never both.

---

### 2.1 Construction

```
success = Ok(10)
failure = Error('Invalid input')
```

There are no exceptions and no hidden control flow.

---

### 2.2 Handling Results

Results are handled using the same pattern-expression mechanism.

```
pure format(result Result<num>) : string
  Ok(v) -> 'Result: ' + v
  Error(msg) -> 'Error: ' + msg
```

There is no implicit success path — failures must be handled explicitly.

---

## 3. Why Use `Maybe` and `Result`?

These choices:

* Eliminate hidden control flow
* Make failure states explicit
* Enable local reasoning about behavior
* Improve predictability and composability

In Purefun, **absence and failure are modeled as data**, not as control flow.

---

## 4. Interaction with Higher-Order Functions

Because `Maybe` and `Result` are ordinary choices, they work naturally with higher-order functions.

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

---

## 5. Common Patterns

### 5.1 Providing a Default Value

```
pure fromMaybe(m Maybe<T>, default T) : T
  Some(v) -> v
  None -> default
```

---

### 5.2 Producing a `Result`

```
pure parseInt(text string) : Result<num>
  text == '' -> Error('Empty string')
  _ -> Ok(text.toNum())  # example future stdlib feature
```

This illustrates:

* Validation via pattern expressions
* Structured error values
* No exceptions or early exits

---

## Design Principles Recap

* `choice` defines closed sets of alternatives
* Absence and failure are explicit
* There is no implicit unwrapping
* Pattern expressions are the only access mechanism
* `Maybe` and `Result` compose naturally
* Error handling is part of normal control flow

In Purefun, failure is not exceptional —
it is **modeled, matched, and transformed like any other value**.
