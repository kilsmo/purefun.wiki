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

## 2 The `Maybe<T>` Type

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

Use `Maybe` when:

* the absence of a value is **expected**

* failure does **not require explanation**

* there is no exceptional condition

Typical use cases:

* lookups

* optional fields

* boundary conditions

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

### 3.2 When to Use `Result`

Use `Result` when:

* failure is **meaningful**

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

### 3.4 Handling `Result` Values

```
formatResult(r Result<num, string>) : string
  Ok(n) -> 'Parsed: ' + n
  Err(e) -> 'Error: ' + e
```

## 4. Composition and Chaining

Both `Maybe` and `Result` compose naturally using pure functions.

### 4.1 Chaining `Maybe`

```
pure increment(m Maybe<num>) : Maybe<num>
  Some(n) -> Some(n + 1)
  None -> None
```

### 4.2 Chaining `Result`

```
pure incrementResult(r Result<num, string>) : Result<num, string>
  Ok(n) -> Ok(n + 1)
  Err(e) -> Err(e)
```

No special syntax is required.

Composition is explicit and predictable.

## 5. Purity and Error Handling

* Functions returning `Maybe` or `Result` are still **pure**

* Errors do not introduce side effects

* No hidden control flow exists

* All outcomes are statically visible

A pure function **may fail**, but it may never throw.

## 6. Error Handling and FFI

### 6.1 FFI Boundary Rules

Foreign Function Interface (FFI) calls introduce impurity by definition.

Purefun enforces the following rules:

* **All FFI-bound functions are** `side`

* **FFI failures must be surfaced as** `Result`

* **No foreign exceptions may escape into Purefun**

* **Undefined behavior is forbidden at the language boundary**

### 6.2 Example FFI Binding

```
side ffi_readFile(path string) : Result<string, IOError>
```

At the Purefun boundary:

* crashes are caught

* exceptions are converted

* errors are represented explicitly

### 6.3 Re-entering Pure Code

```
pure parseConfig(r Result<string, IOError>) : Result<Config, ConfigError>
  Ok(text) -> validateConfig(text)
  Err(e) -> Err(ConfigError.IO(e))
```

This preserves:

* purity

* determinism

* safety

## 7. Summary of Rules

* Use `Maybe<T>` when a value may be missing

* Use `Result<T, E>` when a computation may fail

* Pattern matching is the only way to extract values

* No exceptions exist in Purefun

* All failures are explicit and typed

* FFI errors must be contained as `Result`

* Pure functions never observe hidden failures

## Final Guarantee

Purefun’s error model guarantees that:

* **no failure is invisible**

* **no error is accidental**

* **no pure function is dishonest**

* **no undefined state can exist**

Error handling in Purefun is not a workaround —
it is a **first-class, principled part of the language design**.
