In Purefun, functions are declared in the Declarations section (Section 2). Functions can be pure or side, depending on their behavior.

## 1. Syntax

```
pure functionName(params...) : returnType
  // body
```

```
side functionName(params...) : returnType
  // body with side effects
```

`pure` → no side effects

`side` → may perform I/O or other side effects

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

## 4. Recursive Functions

* A pure function can't call itself by name, instead, it needs to use self() to be recursive.

* A side function can never be recursive.

* The compiler will optimize the recursive function, for example use tail recursion when it makes sense.

```
pure factorial(n num) : num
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
