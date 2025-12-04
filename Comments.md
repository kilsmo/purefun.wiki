Comments in Purefun are of two types: **normal comments** and **doc comments**.

## 1. Normal comments

A normal comment starts with `//` and continues to the end of the line.

Example:

```// This is a normal comment```

## 2. Doc comments

A doc comment starts with /// and continues to the end of the line.

Example:

```/// This is a doc comment```

Doc comments are intended for documentation-related tooling.
The exact semantics for interpreting doc comments are not yet defined.

## 3. Placement

Comments may appear anywhere in a source file, including:

* Inside definitions

* After expressions

* On the same line as code

Example:

```x = 10 // assign value```
