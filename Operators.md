Purefun uses a familiar set of C-style operators, but with one major difference:

All operators are pure and immutable.
No operator in Purefun mutates data.

There is no assignment operator.
`=` is the binding operator, used only to give a name to a value.

Example:

```
x = 10   // binding, not mutation
```

## 1. Categories of Operators

### 1.1 Comparison Operators

All return a bool:

* `<` (less than)

* `>` (greater than)

* `<=` (less or equal)

* `>=` (greater or equal)

* `==` (equal)

* `!=` (not equal)

Comparison is **structural** for built-in types.

### 1.2 Arithmetic Operators

* `+` (addition)

* `-` (subtraction)

* `*` (multiplication)

* `/` (division)

* `%` (modulo)

All arithmetic produces new values—no in-place mutation.

### 1.3 Logical Operators

* `!` (logical NOT) (`!true`)

* `&&` (logical AND) (`true && false`)

* `||` (local OR) (`true || false`)

Logical operators use **short-circuit evaluation**.

## 2. Binding Operator

`=` Binding Operator

`=` binds a name to an immutable value.

```
x = 3 + 2
y = x * 10
```

Once bound, the name cannot be re-bound within the same scope.

There is **no**:

* variable assignment

* mutation

* `+=`, `-=`, `*=`, `/=`

* `++` or `--`

## 3. Operator Precedence (Highest → Lowest)

Parentheses

Unary

`!` `-` (negation)

Multiplicative

`*` `/` `%`

Additive

`+` `-`

Comparison

`<` `>` `<=` `>=`

Equality

`==` `!=`

Logical AND

`&&`

Logical OR

`||`

Binding
`=` (lowest precedence)

Example:

```
x = 1 + 2 * 3   // x = 7
```

## 4. Associativity

Arithmetic, comparison, and logical operators: left-associative

Binding operator (`=`): non-associative

Examples:

```
a = b = 3   // Error: binding is not associative

1 - 2 - 3   // (1 - 2) - 3
```

## 5. User-Defined Operators

Purefun currently **does not support user-defined** operators, to maintain clarity and simplicity.

(If added later, they would remain immutable and pure.)