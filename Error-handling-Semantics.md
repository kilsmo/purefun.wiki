Purefun enforces **explicit, type-driven error handling**.

Errors are represented as values, never as exceptions.

This design ensures that:

* all failure cases are visible in function signatures

* pure functions remain pure

* control flow is predictable and analyzable

* no undefined or hidden error states exist

Purefun provides two core algebraic data types for error handling:

* `Maybe<T>` — represents the absence of a value

* `Result<T, E>` — represents success or failure with an explicit error

## 1. Design Principles

Purefun error handling follows these rules:

1. **No exceptions**

2. **Errors are values**

3. **Failure must be explicit**

4. **Purity is never compromised**

5. **Undefined states are forbidden**

A function that can fail must say so in its return type.

## 2 The Maybe<T> Type

### 2.1 Definition

`Maybe<T>` represents an optional value.

```
type Maybe<T>
  Some(value T)
  None
```

A value of type `Maybe<T>` is either:

`Some(value)` — the value exists

`None` — the value is missing

### 2.2 When to Use `Maybe`

Use Maybe when:

* the absence of a value is expected

* failure does not require explanation

* there is no exceptional condition

Typical use cases:

lookups

optional fields

boundary conditions

### 2.3 Example

```
pure findUser(id num) : Maybe<User>
  id == 42 -> Some(User(name: 'Alice', age: 30))
  _ -> None
```

### 2.4 Handling `Maybe` Values

Values are extracted via pattern matching:

```
describeUser(m Maybe<User>) : string
  Some(user) -> user.name
  None -> 'User not found'
```

## 3. The `Result<T, E>` Type

### 3.1 Definition

`Result<T, E>` represents a computation that may fail with an explicit error.

```
type Result<T, E>
  Ok(value T)
  Err(error E)
```

A value of type `Result<T, E>` is either:

`Ok (value)` — successful computation

`Err(error)` — failure with an error value

### 3.2 When to Use Result

Use Result when:

* failure is meaningful

* an error reason must be preserved

* the caller is expected to react differently to different failures

Typical use cases:

* parsing

* validation

* I/O

* FFI calls

* business rules

### 3.3 Example
pure parseNumber(text string) : Result<num, string>
  text == '42' -> Ok(42)
  _ -> Err('Invalid number')

### 3.4 Handling Result Values
formatResult(r Result<num, string>) : string
  Ok(n) -> 'Parsed: ' + n
  Err(e) -> 'Error: ' + e

3. The Result<T, E> Type
3.1 Definition

Result<T, E> represents a computation that may fail with an explicit error.

type Result<T, E>
  Ok(value T)
  Err(error E)


A value of type Result<T, E> is either:

Ok(value) — successful computation

Err(error) — failure with an error value

3.2 When to Use Result

Use Result when:

* failure is meaningful

* an error reason must be preserved

* the caller is expected to react differently to different failures

Typical use cases:

* parsing

* validation

* I/O

* FFI calls

* business rules

### 3.3 Example
```
pure parseNumber(text string) : Result<num, string>
  text == '42' -> Ok(42)
  _ -> Err('Invalid number')
```

### 3.4 Handling Result Values
```
formatResult(r Result<num, string>) : string
  Ok(n) -> 'Parsed: ' + n
  Err(e) -> 'Error: ' + e
```
