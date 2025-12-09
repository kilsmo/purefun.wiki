## 1. Overview

Purefun encourages **explicit error handling** using types rather than exceptions. The two main types are:

* `Maybe<T>` – represents an optional value

* `Result<T, E>` – represents success or failure with an error

These types enable **safe, predictable handling of errors** in pure functions.

2. Maybe Type

* **Definition:** Encapsulates an optional value: either `Just(value)` or `Nothing`.

* **Usage:** Ideal when a function **may or may not return a value**.

**Example:**

```
pure findUser(id num) : Maybe<User>
  id == 42 -> Just(User(name: "Alice", age: 30))
  _ -> Nothing
```

**Pattern Matching:**

```
match findUser(42)
  Just(user) -> printLine(user.name)
  Nothing   -> printLine("User not found")
```

## 3. Result Type

**Definition:** Represents success or failure. Two variants: `Ok(value)` and `Err(error)`.

**Usage:** Ideal for functions that **may fail with a reason**.

**Example:**

```
pure parseNumber(s string) : Result<num, string>
  s == "42" -> Ok(42)
  _        -> Err("Invalid number")
```

**Pattern Matching:**

```
match parseNumber("42")
  Ok(n)  -> printLine("Parsed: " + n)
  Err(e) -> printLin
```

## 4. Benefits

* **No exceptions:** Errors are explicit in function signatures.

* **Pure functions remain pure:** Error handling does not introduce side effects.

* **Safe chaining:* You can compose functions that return `Maybe` or `Result` safely.

* **Example: Chaining Maybe**

```
pure safeIncrement(m Maybe<num>) : Maybe<num>
  match m
    Just(n) -> Just(n + 1)
    Nothing -> Nothing
```

## 5. Summary of Rules

* Use `Maybe` when a value **may be missing**.

* Use `Result` when a function **may fail with an error**.

* Pattern matching is the primary way to extract values.

* Functions returning `Maybe` or `Result` are still `pure` by default.

