# Conditionals and Match Expressions

In Purefun, **conditionals are expressions**, meaning they always produce a value.

They can be used wherever a value is expected: in bindings, as function results, or in top-level expressions.

---

## 1. Conditional Expressions (Arrow Syntax)

The arrow form is the most compact way to express conditionals:

```
age < 13 -> 'child'
age < 18 -> 'teenager'
_ -> 'adult'
```

Rules:

* Each line consists of a **condition** and a **result expression**
* Conditions are evaluated **top-down**
* The first matching condition determines the result
* `_` acts as a **catch-all / default case**

### Binding Example

```
category =
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

`category` is bound to the value produced by the first matching condition.

---

## 2. Conditional Expressions (Indented Syntax)

Purefun also supports an indentation-based form:

```
age < 13
  'child'
age < 18
  'teenager'
_
  'adult'
```

Rules:

* Each condition is followed by an **indented result expression**
* `_` remains the default case
* Evaluation rules are identical to the arrow syntax

The arrow and indented forms are **fully equivalent** and interchangeable.

---

## 3. Match Expressions

Match expressions branch on a **single value**:

```
color
  'red' -> 'Stop'
  'green' -> 'Go'
  _ -> 'Unknown'
```

Rules:

* The match value (`color`) is compared against each pattern
* Patterns are tested **top-down**
* The first matching pattern determines the result
* `_` acts as the default if no patterns match

A match expression always evaluates to a value.

---

## 4. Usage in Functions and Bindings

Conditionals and match expressions may appear in **any expression context**:

```
pure ageCategory(age num) : string
  age < 13 -> 'child'
  age < 18 -> 'teenager'
  _ -> 'adult'
```

* The function evaluates to `'child'`, `'teenager'`, or `'adult'`
* Evaluation **stops at the first matching condition or pattern**

This provides natural short-circuit behavior.

---

## 5. Semantics and Notes

* Conditional and match expressions are **pure**
* They do not perform side effects themselves
* All branches must produce compatible values
* Both syntactic forms exist purely for readability

Conditionals integrate naturally with **bindings, functions, closures, and higher-order expressions**, reinforcing Purefun’s expression-oriented design.
