Strings in Purefun are **immutable sequences of characters**, optimized for text operations.

They are **values**, not objects, and follow the same rules as all Purefun data: once created, they cannot be changed.

## 1. String Literals

Strings are written using **single quotes**:

```
greeting = 'Hello'
name = 'Alice'
```

The empty string is written as:

```
empty = ''
```

A string literal always evaluates to a string value.

## 2. Immutability

Strings are **immutable**:

* Individual characters cannot be modified

* Any operation that transforms a string produces a **new string**

Existing strings remain unchanged

Example:

```
text = 'Hi'
text[0] = 'X'   # Error
```

Immutability makes string operations safe, predictable, and easy to reason about.

## 3. String Concatenation

Strings are combined using the `+` operator:

```
full = 'Hello ' + 'world'
```

Concatenation:

* Produces a **new string**

* Does not modify either operand

All string operations are **pure**.

## 4. Indexing

Strings support zero-based indexing:

```
first = greeting[0]   # 'H'
last  = greeting[4]   # 'o'
```

Rules:

* Index must be a non-negative number

* Accessing an index outside the valid range is a **runtime error**

Returns a value of type `char`

Negative indices are **not supported**.

## 5. Length

The length of a string is obtained using the standard `length` function:

```
len = length('hello')   # 5
```

`length` always returns a number.

## 6. Substrings

Purefun does not currently provide slicing syntax.

Substring operations are performed using standard library functions:

* `take(n, str)` — returns the first n characters

* `drop(n, str)` — removes the first n characters

Example:

```
start = take(2, 'hello')   # 'he'
rest  = drop(2, 'hello')   # 'llo'
```

All substring functions are **pure** and produce new strings.

(Future slicing syntax such as `str[1:3]` may be added as syntactic sugar.)

## 7. Conversion to and from Lists

Strings can be converted to lists of characters:

```
chars = toList('abc')   # List<char>('a', 'b', 'c')
```

And reconstructed from lists:

```
str = fromList(List<char>('a', 'b', 'c'))   # 'abc'
```

Notes:

* Conversions are explicit and pure

* Strings and lists are **distinct types**

* `char` is the type of individual characters

## 8. String Comparison

Strings support standard comparison operators:

```
'a' < 'b'             # true
'hello' == 'hello'    # true
'abc' != 'def'        # true
```

Comparison is `lexicographical`, based on character ordering.

## 9. Interpolation (Future Feature)

Purefun does not currently support string interpolation.

If added later, it may look like:

```
name = 'Alice'
greeting = 'Hello ${name}'
```

Until then, strings are constructed using concatenation.

## 10. Design Notes

* Strings are **values**, not objects

* All string operations are **pure and immutable**

* Standard library provides `length`, `take`, `drop`, `toList`, `fromList`

* Strings integrate naturally with pattern expressions and ADTs

* Immutability ensures safe sharing and predictable evaluation

Strings in Purefun are deliberately simple: they provide powerful text handling without hidden mutation or special rules.