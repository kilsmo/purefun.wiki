Purefun has two fundamental ways of defining data:

* `type` — structured data (records / structs)

* `choice` — complementary data (alternatives / outcomes)

This document explains **why** `choice` **exists**, how it differs from `type`, and when it should be used.

## 1. Why choice exists

A `type` answers the question:

* *What fields does this value contain?*

A `choice` answers a different question:

* *Which situation are we in, and what data belongs to that situation?*

These questions are fundamentally different.

They are **complementary**, not competing concepts.

Many real-world problems cannot be modeled correctly using only structured data.

## 2. Structured types (`type`)

A `type` always contains all of its fields.

```
type Point
  x num
  y num
```

If you have a `Point`, you always have:

* an `x`

* a `y`

There is no ambiguity and no conditional presence of data.

## 3. Choice types (`choice`)

A choice represents **one of several mutually exclusive states**.

```
choice Shape
  circle(radius num)
  rectangle(width num, height num)
```

A Shape is **exactly** one of:

* `circle`

* `rectangle`

Only the data belonging to the active alternative exists.

This concept is sometimes called:

* an enum with data

* a tagged union

* a sum type

In Purefun, it is simply a `choice`.

## 4. Mental model

A `choice` can be understood as:

* a **named set of alternatives**

* where each alternative may carry its own data

* and **only one alternative can exist at a time**

This is similar in spirit to unions in lower-level languages, but with:

* no invalid states

* no unchecked access

* full compiler enforcement

## 5. `choice` as the complement to `type`

Some concepts are not “a thing with fields”.

They are inherently conditional:

* success or failure

* value or absence

* one case or another

Trying to model these with structs leads to:

* nullable fields

* boolean flags

* partially valid states

`choice` prevents these problems by construction.

## 6. Example: optional presence

Sometimes a value may or may not exist.

```
choice Defined[T]
  no()
  yes(value T)
```

This expresses exactly two possibilities:

* `no()` → no value exists

* `yes(value)` → a value exists, and it is of type `T`

If a function returns `Defined[num]`, it **must** return one of these two cases.
No third state is possible.

## 7. Choice in the atom layer: division

Some operations cannot always succeed.

Division is the canonical example.

```
div(a num, b num) : Result[num, DivError]
```

Division may:

* succeed → produce a value

* fail → division by zero

This cannot be modeled safely with a plain numeric type.

8. Division result as a choice

```
choice DivError
  byZero()

choice Result[Ok, Err]
  ok(value Ok)
  err(error Err)
```

This makes `div`:

* total

* explicit

* safe

There are:

* no hidden exceptions

* no sentinel values

* no undefined behavior

The caller must handle all cases.

## 9. Why Result, not Defined

`Defined[T]` answers:

“Is there a value or not?”

`Result[Ok, Err]` answers:

“Did this succeed or fail — and why?”

Division fails **for a reason**, so `Result` is the correct abstraction.

## 10. Single-state choices

A `choice` may legally contain only one alternative:

```
choice Authenticated
  authenticated()
```

This represents a **named fact** or **proof**, not data.

Single-state choices are:

* valid

* intentional

* uncommon

They should not be used to represent “nothing”, but rather to make a specific state explicit and type-safe.

## 11. When to use `choice`

Use `choice` when:

* multiple outcomes are valid

* states are mutually exclusive

* different states carry different data

* you want to make invalid states impossible

## 12. Summary

* `type` → all fields always exist

* `choice` → exactly one alternative exists

They solve different problems.

Together, they form Purefun’s core data model.

If `type` describes **what something is**,
`choice` describes **what happened**.
