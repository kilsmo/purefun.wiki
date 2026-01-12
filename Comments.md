## 1. Comments

A comment starts with `#`, `#` is always the first character on the line, and the comment continues to the end of the line.

Example:

```# This is a normal comment```

## 2. Placement

Comments may only appear with the same indentation as the line below it, and continues to then end of the line.

Example:

```
# assign value
x = 10
```

Example:

```
# Multiply by 2.
pure double(n num) : num
  n * 2
```

```
# Indented comment inside function.
pure double(n num) : num
  # This comment is indented.
  n * 2
```


## 3. Notes

* Comments have no effect on evaluation or purity.
* Comment lines are ignored by the compiler.
