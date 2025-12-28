## 1. Comments

A comment starts with `#` and continues to the end of the line.

Example:

```# This is a normal comment```

## 2. Placement

Comments may appear anywhere in a source file, including:

* Inside definitions

* After expressions

* On the same line as code

Example:

```x = 10 # assign value```

pure double(n num) : num
  n * 2 # multiply by two

## 3. Notes

* Comments have no effect on evaluation or purity.

* Comments may appear in both pure and side functions.

* Everything after `#` on a line is ignored by the compiler.
