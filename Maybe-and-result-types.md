Paurefun includes two essential algebraic data types for representing optional values and error-aware computations:

* **Maybe** — for values that may or may not exist

* **Result** — for values that may succeed or fail

Both types encourage explicit handling of failure conditions, making code safer and more predictable.

## 1. The `Maybe<T>` Type

`Maybe<T>` represents a value that is either:

* **Some(value)** — the value exists

* **None** — the value is missing

```
type Maybe<T>
  Some(value T)
  None
```

### 1.1 Construction

```
x = Some(42)
y = None
```

### 1.2 Safe access with pattern matching

```
describe(m)
  Some(v) -> 'Value: ' + v
  None -> 'No value'
```

### 1.3 Typical usage

Returning optional results:

```
pure findIndex(list List<T>, target T) : Maybe<num>
  list == Empty -> None
  Node(head, tail) ->
    head == target -> Some(0)
    Some(i) -> Some(i + 1)
    None -> self(tail)
```

## 2. The Result<T> Type

`Result<T>` represents a computation that may succeed or fail.

type Result<T>
  Ok(value T)
  Error(message string)

### 2.1 Construction

```
success = Ok(10)
failure = Error('Invalid input')
```

### 2.2 Handling results

```
format(result: Result<int>)
  Ok(v int) -> 'Result: ' + v
  Error(msg string) -> 'Error: ' + msg
```

## 3. Why Use Maybe and Result?

They offer **predictable control flow** and eliminate **hidden exceptions**, making Purefun programs easier to reason about, optimize, and validate.

## 4. Interaction with Higher-Order Functions

Both ADTs work seamlessly with Purefun’s higher-order features.

Example using anonymous functions:

```
mapMaybe(m, fn)
  Some(v) -> Some(fn(v))
  None -> None

mapResult(r, fn)
  Ok(v) -> Ok(fn(v))
  Error(msg) -> Error(msg)
```

## 5. Common Patterns

### 5.1 Defaulting

```
fromMaybe(m, default)
  Some(v) -> v
  None -> default
```

### 5.2 Chaining Result operations

```
pure parseInt(text string) : Result<num>
  text == '' -> Error('Empty string')
  _ -> Ok(text.toNum()) // example future stdlib feature
```
