Comments are used to document and explain Purefun code. They are **line-based, indentation-sensitive**, and always apply to the code that follows them.

## 1. Comment Syntax

A comment starts with `#`.

Rules:

* `#` must be the **first character on the line**

* The comment continues until the end of the line

* Comments cannot appear after code on the same line

Example:

```
# This is a normal comment
```

Inline comments are not allowed:

```
x = 10 # invalid
```

## 2. Placement and Indentation

Comments may only appear **above** the code they describe.

Indentation rules:

* A comment must use the **same indentation** as the line immediately below it

* A comment always applies to the **next non-comment line** at the same indentation level

* Comments may appear at any indentation level, including inside functions

**Examples**

Comment describing a top-level binding:

```
# Assign value
x = 10
```

Comment describing a function:

```
# Multiply by 2
pure double(n num) : num
  n * 2
```

Indented comment inside a function body:

```
pure double(n num) : num
  # This comment explains the expression below
  n * 2
```

Multiple consecutive comments are allowed and apply together:

```
# Compute the factorial of a number
# Uses recursion and pattern matching
pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

## 3. Semantic Rules

* Comments have **no effect** on evaluation or purity

* Comment lines are completely ignored by the compiler

* Comments do not create bindings and do not participate in scope or capture

## 4. Design Rationale (Informal)

Purefun enforces comment placement rules to keep code **structurally readable**:

* Comments never trail code, avoiding visual noise

* Indentation makes it unambiguous what a comment refers to

* The rule “comment above, same indentation” mirrors how Purefun groups code by structure

This keeps comments predictable, tool-friendly, and easy to reason about—especially in an indentation-based language.