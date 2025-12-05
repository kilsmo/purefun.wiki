In Purefun, functions are declared in the Declarations section (Section 2). Functions can be pure, side, or tail, depending on their behavior.

## 1. Syntax

```
pure functionName(params...) : returnType
  // body
```

```
side functionName(params...) : returnType
  // body with side effects
```

```
tail functionName(params...) : returnType
  // optimized for recursion
```

`pure` → no side effects

`side` → may perform I/O or other side effects

`tail` → optimized for recursion; can call itself via self()

## 2. Parameters and Return Types

```
pure double(n num) : num
  n * 2
```

* Parameters have the form `name type`

* Return type follows the :

* Last expression in the body is returned automatically

## 3. Using Top-Level Bindings

Functions can capture top-level bindings declared in Section 2:

```
pi = 3.14159
factor = 2

pure circleArea(r num) : num
  pi * r * r

pure doubleValue(n num) : num
  n * factor
```
* `circleArea` captures `pi`

* doubleValue captures factor

* Bindings must be declared before the function to be captured.

* Order matters for closures and pure evaluation.

## 4. Tail-Recursive Functions

* `tail` functions can call themselves using `self()`

```
tail factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n - 1)
```

* `self()` replaces the function name

* Useful for anonymous or recursive functions

## 5. Example: Combined with Bindings

```
bonus = 5

pure addBonus(n num) : num
  n + bonus

seven = 7
printLine('7 + bonus = ' + addBonus(seven))
```

`addBonus` captures bonus from the Declarations section

Functions declared after bindings have full access to them

## 6. Notes


* Functions declared in Section 2 are available in Section 3 (top-level expressions)

* Functions can capture bindings, types, and other functions from Section 2

* All functions are immutable and evaluated lazily unless explicitly called
