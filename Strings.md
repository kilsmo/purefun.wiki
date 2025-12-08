Strings in Purefun are immutable sequences of characters. They behave similarly to lists, but are optimized for text operations.

## 1. Creating Strings

Strings are written using single quotes:

```
greeting = 'Hello'
name = 'Alice'
```

Empty string:

```
empty = ''
```

## 2. String Concatenation

Use the `+` operator to combine strings:

```
full = 'Hello ' + 'world'
```

Concatenation always produces a `new` string, since strings are immutable.

## 3. Indexing

Strings can be indexed like lists:

```
firstChar = greeting[0]   // 'H'
lastChar  = greeting[4]   // 'o'
```

Out-of-range indexing is an error.

## 4. Length

```
len = length('hello')  // 5
```

## 5. Substrings

Until slicing syntax is added, substring operations can be done through:

* **take(n, str)** → first n characters

* **drop(n, str)** → remove first n characters

Example:

start = take(2, 'hello')  // 'he'
rest  = drop(2, 'hello')  // 'llo'


(Slicing like str[2:] or str[1:3] may be added later.)

## 6. Conversion Between Strings and Lists

Strings can be converted to lists of characters:

```
chars = toList('abc')  // List<char>('a','b','c')
```

And back:

```
str = fromList(List<char>('a','b','c')) // 'abc'
```

Conversions are pure and create new sequences.

## 7. String Comparison

All usual comparison operators work:

```
'a' < 'b'      // true
'hello' == 'hello'  // true
'abc' != 'def' // true
```

Comparison is lexicographical (dictionary order).

## 8. Interpolation (maybe)

If Purefun adds string interpolation later, it might look like:

```
name = 'Alice'
greeting = 'Hello ${name}'
```

But for now, only concatenation is supported.

## 9. Immutability

Strings are **immutable**, so:

```
text = 'Hi'
text[0] = 'X'   // Error
```

Any modification produces a new string instead.
