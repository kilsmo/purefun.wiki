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

* The return type follows the `:`.

* The **last expression in the body is automatically returned**

  * no `return` keyword is needed.

* Multiple parameters are supported:

```
pure add(a num, b num) : num
  a + b
```

## 3. Using bindings

Functions can capture bindings, types, or other functions declared earlier:

```
pi = 3.14159
factor = 2

pure circleArea(r num) : num
  pi * r * r

pure doubleValue(n num) : num
  n * factor
```

* `circleArea` captures `pi`.

* `doubleValue` captures `factor`.

* **Order matters**: a function can only capture bindings declared before it.

Functions can also capture other functions:

```
pure square(x num) : num
  x * x

pure doubleSquare(y num) : num
  square(y) * 2
```

## 4. Recursive Functions

* **Pure functions** can be recursive using `self()` instead of the function name.

* **Side functions** cannot be recursive.

* The compiler may optimize recursion, including using tail recursion.

## 5. Example: Combined with Bindings

```
bonus = 5

pure addBonus(n num) : num
  n + bonus

seven = 7
printLine('7 + bonus = ' + addBonus(seven))
```

* `addBonus` captures `bonus`.

* Pure functions are evaluated **lazily** when called.

## 6. Notes

* Functions declared are available for top-level expressions.

* Functions can capture **bindings, types, and other functions** declared earlier.

* **All function values are immutable**.

* **Pure functions** are evaluated lazily; **side functions** are executed immediately when called.

* Functions are **first-class values**: they can be passed as parameters, returned from other functions, or stored in bindings.
