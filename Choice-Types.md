Purefun has two fundamental ways of defining data:

* `type` — structured data (records / structs)

* `choice` — complementary data (alternatives / outcomes)

This page explains **why** `choice` **exists**, how it differs from `type`, and when it should be used.

## 1. Why `choice` exists

A `type` answers the question:

* What fields does this value contain?

A `choice` answers a different question:

* Which situation are we in, and what data belongs to that situation?

These are **complementary**, not competing concepts.

Many problems cannot be modeled correctly with only structs.

## 2. Struct types (`type`)

A `type` always contains **all** of its fields.

```
type Point
  x num
  y num
```

If you have a `Point`, you always have:

* an `x`

* a `y`

There is no ambiguity.

## 3. Choice types (`choice`)

A `choice` represents **one of several mutually exclusive states**.

```
choice Shape
  circle(radius num)
  rectangle(width num, height num)
```

A `Shape` is **exactly one** of:

* a `circle`

* a `rectangle`

Each state has its **own data**, and only that data exists.

This is sometimes described as:

* “an enum with data”

* “a tagged union”

* “a sum type”

But in Purefun, it is simply a **choice**.

## 4. Mental model

You can think of a choice as:

* A **named set of alternatives**

* Where each alternative may carry data

* And only one alternative is active at a time

This is similar to a `union` in C/C++, but:

* safe

* explicit

* enforced by the type system

## 5. Why choice is needed (the complement to `type`)

Some concepts are *not* “a thing with fields”.

They are:

* success **or** failure

* value or **no** value

* one case **or** another case

Trying to model these with structs leads to:

* nullable fields

* flags

* invalid states

`choice` prevents invalid states by construction.

Example: `Defined[T]`

Sometimes a value exists, sometimes it doesn’t.

```
choice Defined[T]
  no()
  yes(value T)
```

This says:

* `no()` → no value exists

* `yes(value)` → a value exists, and it is of type `T`

If a function returns `Defined[num]`, it **must** return either:

* `no()`

* `yes(someNumber)`

There is no third option.

## 6. Choice in the atom layer: division

Some operations **cannot always succeed**.

Division is the canonical example.

```
div(a num, b num) : Result[num, DivError]
```

Division may:

* succeed → return a number

* fail → division by zero

This cannot be modeled safely with a plain `num`.

## 7. Division result as a choice

```
choice DivError
  byZero()

choice Result[Ok, Err]
  ok(value Ok)
  err(error Err)
```

Now `div` is total and explicit:

* No hidden exceptions

* No magic values

* No undefined behavior

The caller **must** handle both cases.

## 8. Why `Result`, not `Defined`, for `div`

`Defined[T]` answers:

“Is there a value or not?”

`Result[Ok, Err]` answers:

“Did this succeed, or fail — and why?”

Division fails *for a reason*, so `Result` is the correct choice.

## 9. Single-state choices

A `choice` may legally have only one state:

```
choice Authenticated
  authenticated()
```

This represents a **named** fact or **proof**, not data.

Single-state choices are:

* allowed

* rare

* useful when the *name* itself carries meaning

They should not be used to represent “nothing”.

## 10. When to use choice

Use `choice` when:

* There are multiple valid outcomes

* States are mutually exclusive

* Each state has different data

* You want to make invalid states impossible

## 11. Summary

`type` → *all fields always exist*

`choice` → *exactly one state exists*

They solve **different problems**

Together, they form Purefun’s core data model

* If `type` describes **what something is**,
`choice` describes **what happened**.
