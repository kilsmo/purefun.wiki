Strings in Purefun are **immutable sequences of characters**, optimized for text processing.

They are **values**, not objects, and follow the same rules as all Purefun data:
once created, they cannot be changed.

## 1. String Literals

Strings are written using **single quotes**.

```
greeting = 'Hello'
name     = 'Alice'
```

The empty string is written as:

```
empty = ''
```

Notes:

* A string literal always evaluates to a value of type string

* Double quotes are not used for strings

## 2. Immutability

Strings are immutable.

This means:

* Individual characters cannot be modified

* Any operation that transforms a string produces a **new string**

* Existing strings remain unchanged

Example:

```
text = 'Hi'

# Error
text[0] = 'X'
```

Immutability makes string operations:

* safe

* predictable

* easy to reason about

* free from hidden side effects

## 3. String Concatenation

Strings are combined using the `+` operator.

```
full = 'Hello ' + 'world'
```

Concatenation:

* produces a new string

* does not modify either operand

* is a pure operation

All string operations in Purefun are pure.

## 4. Indexing

Strings support **zero-based indexing**.

```
# 'H'
first = greeting[0]

# 'o'
last  = greeting[4]
```

Rules:

* The index must be a non-negative number

* Accessing an index outside the valid range is a **runtime error**

* Indexing returns a value of type `char`

* Negative indices are not supported

## 5. Length

The length of a string is obtained using the standard `length` function.

```
# 5
len = length('hello')
```

* `length` always returns a number

* The operation is pure and does not inspect or modify the string

## 6. Substrings

Purefun does not currently provide slicing syntax.

Substring operations are performed using standard library functions:

* `take(n, str)` — returns the first `n` characters

* `drop(n, str)` — removes the first `n` characters

Example:

```
start = take(2, 'hello')   # 'he'
rest  = drop(2, 'hello')   # 'llo'
```

Notes:

* All substring operations are pure

* New strings are always produced

* The original string remains unchanged

(Future slicing syntax such as `str[1:3]` may be added as syntactic sugar.)

## 7. Conversion to and from Lists

Strings can be converted to lists of characters explicitly.

```
# List<char>('a', 'b', 'c')
chars = toList('abc')
```

And reconstructed from lists:

```
# 'abc'
str = fromList(List<char>('a', 'b', 'c'))
```

Notes:

* Conversions are explicit and pure

* `string` and `List<char>` are distinct types

* `char` represents a single Unicode character

## 8. String Comparison

Strings support standard comparison operators.

```
# true
'a' < 'b'

# true
'hello' == 'hello'

# true
'abc' != 'def'
```

Comparison is:

* lexicographical

* based on character ordering

* deterministic and pure

## 9. String Interpolation (Future Feature)

Purefun does not currently support string interpolation.

A possible future syntax might look like:

```
name = 'Alice'
greeting = 'Hello ${name}'
```

Until then, strings are constructed using concatenation.

## 10. Design Notes

* Strings are **values**, not objects

* All string operations are pure and immutable

* Standard library support includes:

  * length

  * take

  * drop

  * toList

  * fromList

* Strings integrate naturally with:

  * expressions

  * recursion

  * pattern-based logic

  * algebraic data types

Immutability ensures safe sharing, predictable evaluation, and referential transparency.
