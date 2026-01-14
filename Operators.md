Purefun provides a familiar set of operators for arithmetic, comparison, and logic.
All operators are **pure, immutable,** and **expression-based**.

There is **no assignment** in Purefun.

The symbol `=` **is not an operator that mutates** — it is the **binding operator**, used only to associate a name with a value.

```
# binding, not mutation
x = 10
```

Once a name is bound, it can never be rebound.

## 1. Design Principles

* All operators return **new values**

* No operator mutates data

* No hidden state or side effects

* Operators are ordinary expressions

* Evaluation is predictable and referentially transparent

## 2. Arithmetic Operators

* `+` (addition)

* `-` (subtraction, or if unary negation)

* `*` (multiplication)

* `/` (division) (always return `num`, the operands are either both `int` or both `num`

* `//` (integer division, both operands must be `int`)

# 3. Comparison Operators

Comparison operators return `bool`.

* `<`
* `>`
* `<=`
* `>=`
* `==`
* `!=`

Examples:

```
x > 10
a == b
count != 0
```

Comparison is strict and type-safe.

## 4. Logical Operators

Logical operators operate on `bool` values.

* ! (logical NOT)

* && (logical AND)

* && (logical OR)

Logical operators use **short-circuit evaluation**.

Example:

```
x > 0 && isValid(x)
```

## 5. The Binding Operator (=)

The binding operator associates a name with a value.

```
total = price * quantity
```

Rules:

* Binding happens **once**

* Rebinding is not allowed

* `=` never mutates existing values

* Binding is **lexical and immutable**

There are **no reassignment or mutation operators**:

`+=  -=  *=  /=  ++  --` **does not exist** in Purefun.

## 6. Operator Precedence

(Highest → Lowest)

1. Parentheses ( … )

2. Unary operators: !, -

3. Multiplicative: *, /, %, //

4. Additive: +, -

5.Comparison: <, >, <=, >=

6. Equality: ==, !=

7. Logical AND: &&

8. Logical OR: ||

9. Binding: = (lowest)

Example:

```
# x = 7
x = 1 + 2 * 3
```

## 7. Associativity

* Arithmetic operators are **left-associative**

* Comparison and logical operators are **left-associative**

* Binding (`=`) is **non-associative**

Examples:

```
# (1 - 2) - 3
1 - 2 - 3
        
# error
a = b = 3
```

Binding must always appear exactly once per name.

## 8. User-Defined Operators

Purefun does **not** support user-defined operators.

This is a deliberate design choice to preserve:

* Readability

* Consistency

* Predictable semantics

If operator extensions are ever introduced, they will remain pure and immutable.

## 9. Summary

* All operators are pure expressions

* No operator mutates data

* `=` is binding, not assignment

* Operator precedence is explicit and predictable

* Logical operators short-circuit

* Numeric operations are type-safe

* Purefun favors clarity over cleverness

Operators in Purefun are simple by design —
they **compute values**, never **change state**.
