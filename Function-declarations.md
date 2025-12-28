In Purefun, functions are declared in the Declarations section (Section 2). Functions can be pure or side, depending on their behavior.

## 1. Syntax
pure functionName(params...) : returnType
  `#` body

side functionName(params...) : returnType
  `#` body with side effects

* `pure` → function has **no side effects**.

* `side` → function may perform I/O or other side effects.

Indentation defines the function body; braces are not used.

Zero-parameter functions still require parentheses:

```
pure sayHello() : void
  printLine('Hello')
```

## 2. Parameters and Return Types

```
pure double(n num) : num
  n * 2
```                                                                        

Parameters are declared as name type.

Return type follows the `:`.

The last expression in the body is automatically returned; no return keyword is needed.

Multiple parameters are supported:

```
pure add(a num, b num) : num
  a + b
```

## 3. Using Top-Level Bindings

Functions can capture top-level bindings, types, or other functions declared earlier in Section 2:

```
pi = 3.14159
factor = 2

pure circleArea(r num) : num
  pi * r * r

pure doubleValue(n num) : num
  n * factor
``

circleArea captures pi.

doubleValue captures factor.

Order matters: a function can only capture bindings declared before it.

Functions can also capture other functions:

```
pure square(x num) : num
  x * x

pure doubleSquare(y num) : num
  square(y) * 2
```

4. Recursive Functions

Pure functions can be recursive using `self()` instead of the function name.