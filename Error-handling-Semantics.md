Purefun enforces **explicit, type-driven failure modeling**.

Failures are represented as **values**, never as control flow.
There are no exceptions, no implicit error paths, and no hidden failure states.

This ensures that:

* all possible outcomes are visible in function signatures

* pure functions remain pure

* control flow is explicit and analyzable

* undefined behavior is structurally impossible

Purefun provides two core **choice types** for modeling failure:

`Maybe<T>` — absence of a value

`Result<T, E>` — success or failure with an explicit reason

## 1. Core Principles

Error semantics in Purefun follow these rules:

**1. No exceptions exist**

**2. Failure is modeled as data

**3. All failure is explicit

**4. Purity is never weakened

**5. Undefined states are forbidden

If a function can fail, that fact must appear in its return type.

## 2. Maybe<T> — Optional Values

### 2.1 Definition

`Maybe<T>` represents the presence or absence of a value.

```
choice Maybe<T>
  Some(value T)
  None
```

A `Maybe<T>` value is exactly one of:

* `Some(value)` — a value exists

* `None` — no value exists

No additional meaning is implied.

### 2.2 When to Use `Maybe`

Use `Maybe<T>` when:

* absence is **expected and normal**

* no explanation is required

* the caller only needs to know whether a value exists

Typical use cases:

* lookups

* optional configuration

* boundary or sentinel conditions

`None` is not an error — it is a valid outcome.

### 2.3 Example

```
pure findUser(id num) : Maybe<User>
  id == 42 -> Some(User('Alice', 30))
  _ -> None
```

### 2.4 Consuming `Maybe`

The only way to access a `Maybe` value is via pattern expressions:

```
pure describeUser(m Maybe<User>) : string
  Some(user) -> user.name
  None -> 'User not found'
```

There is no implicit unwrapping and no default path.

## 3. `Result<T, E>` — **Explicit Failure**

### 3.1 Definition

`Result<T, E>` represents a computation that may fail with a reason.

```
choice Result<T, E>
  Ok(value T)
  Err(error E)
```

A `Result<T, E>` value is exactly one of:

* `Ok(value)` — successful result

* `Err(error)` — failure with an explicit error value

### 3.2 When to Use `Result`

Use `Result<T, E>` when:

* failure is **meaningful**

* an explanation must be preserved

* different failure causes matter to the caller

Typical use cases:

* parsing

* validation

* I/O

* FFI boundaries

* business rules

Failure is part of the domain model.

### 3.3 Example

```
pure parseNumber(text string) : Result<num, string>
  text == '42' -> Ok(42)
  _ -> Err('Invalid number')
```

### 3.4 Consuming `Result`

```
pure formatResult(r Result<num, string>) : string
  Ok(n) -> 'Parsed: ' + n
  Err(e) -> 'Error: ' + e
```

All outcomes are handled explicitly.

## 4. Composition

Both `Maybe` and `Result` compose naturally using pure functions.

No special syntax is required.

### 4.1 Composing `Maybe`

```
pure increment(m Maybe<num>) : Maybe<num>
  Some(n) -> Some(n + 1)
  None -> None
```

### 4.2 Composing `Result`

```
pure incrementResult(r Result<num, string>) : Result<num, string>
  Ok(n) -> Ok(n + 1)
  Err(e) -> Err(e)
```

Failure automatically propagates by construction.

## 5. Purity and Failure

* Returning `Maybe` or `Result` does **not** affect purity

* Failure does not imply effects

* No hidden control flow exists

* All outcomes are statically visible

* A pure function may model failure —
but it may never throw, abort, or escape.

## 6. FFI and Failure Semantics

### 6.1 Boundary Rules

Foreign code is inherently effectful.

Purefun enforces strict boundaries:

* All FFI-exposed functions are `side`

* All FFI failures must be surfaced as `Result`

* No foreign exceptions may cross into Purefun

* Undefined behavior is not representable

### 6.2 Example FFI Binding

```
side ffi_readFile(path string) : Result<string, IOError>
```

At the boundary:

* crashes are caught

* foreign exceptions are converted

* failures become explicit values

### 6.3 Returning to Pure Code

```
pure parseConfig(r Result<string, IOError>) : Result<Config, ConfigError>
  Ok(text) -> validateConfig(text)
  Err(e) -> Err(ConfigError.IO(e))
```

This preserves:

* purity

* determinism

* composability

## 7. Summary

* Use `Maybe<T>` for optional values

* Use `Result<T, E>` for meaningful failure

* Pattern expressions are the only access mechanism

* No exceptions exist

* No failure is implicit

* All outcomes are typed and visible

* FFI failures are contained and modeled
