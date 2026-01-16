In Purefun, functions are declared **after Sections** and **before Top-Level Expressions**. Functions are immutable, first-class values and are classified as either **pure** or **side**, depending on whether they may perform side effects.

## 1. Syntax

```
pure functionName(params...) : returnType
  # body

side functionName(params...) : returnType
  # body with side effects
```

Keywords:

* `pure` → the function has **no side effects**.

* `side` → the function **may perform I/O or other side effects**.

Rules:

* Indentation defines the function body; braces are not used

* The function body consists of one or more expressions

* Zero-parameter functions still require parentheses:

Example:

```
side sayHello()
  printLine('Hello')
```

## 2. Parameters and Return Types

```
pure double(n num) : num
  n * 2
```                                                                        

* Parameters are declared as `name type`.

* The return type follows `:`.

* The **last expression in the body is automatically returned**

* no `return` keyword is needed.

Multiple parameters are supported:

```
pure add(a num, b num) : num
  a + b
```

## 3. Capturing Bindings and Functions

Functions may capture values that are **lexically available** at the point of declaration.

They can capture:

* Top-level bindings

* Types

* Other functions

* Capabilities bound from sections

Example

```
pi = 3.14159
factor = 2

pure circleArea(r num) : num
  pi * r * r

pure doubleValue(n num) : num
  n * factorA function may only capture declarations that appear before it in the source file.
```

* `circleArea` captures `pi`

* `doubleValue` captures `factor`

**Order Matters**

A function may only capture declarations that appear **before** it in the source file.

Capturing other functions:

```
pure square(x num) : num
  x * x

pure doubleSquare(y num) : num
  square(y) * 2
```

## 4. Recursive Functions

Rules:

* **Pure functions** may be recursive

* Recursive pure functions use `self(...)` instead of the function name

* **Side functions cannot be recursive**

Example:

```
pure factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

Notes:

* The compiler may optimize recursion, including tail-call optimization

## 5. Interaction with Top-Level Expressions

Functions declared in the Declarations part are available to Top-Level Expressions.

Example:

```
bonus = 5

pure addBonus(n num) : num
  n + bonus

seven = 7
printLine('7 + bonus = ' + addBonus(seven))
```

* `addBonus` captures `bonus`

* Bindings declared in Top-Level Expressions **cannot** be captured by functions

## 6. Evaluation and Semantics

* All function values are **immutable**

* Functions are **first-class values**:

  * They can be passed as parameters

  * Returned from other functions

  * Stored in bindings

Evaluation rules:

* **Pure functions** are evaluated lazily when called

* **Side functions** are executed immediately when called

## 7. Summary of Rules

* Functions must be declared after Sections

* Functions must be declared before Top-Level Expressions

* Capture is lexical and order-dependent

* Pure functions may be recursive using `self(...)`

* Side functions may not be recursive

* Indentation defines the function body

* The final expression is the return value
