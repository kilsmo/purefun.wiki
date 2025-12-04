In Purefun, the first line of a function definition serves as the function declaration.  
It specifies the function's **behavior**, **name**, **parameters**, and **types**.

## Function behavior

Each function starts with one of the following keywords:

- `pure` — function has **no side effects**  
- `side` — function may perform **side effects**  
- `tail` — function is **tail-recursive** or optimized for tail calls (the existense of the tail keyword is a discussion point)

## Syntax

```behavior functionName(paramName paramType, ...) : returnType```

- `behavior` — one of `pure`, `side`, or `tail`  
- `functionName` — name of the function  
- `paramName paramType` — each parameter with its type  
- `: returnType` — type of the returned value

## Examples

### Pure function

```
pure double(n num) : num
  n * 2
```

- `double` is pure  
- Takes one parameter `n` of type `num`  
- Returns a `num`

### Side function

```
// prints a message to the console
side printLine(msg string)
```
- `printLine` may perform side effects  
- Takes `msg` as a string  
- Returns nothing (`void`)

### Tail function

Tail functions are marked with the `tail` keyword and are optimized for tail calls.

```
tail factorial(n num) : num
  n <= 1 -> 1
  _ -> n * self(n -1)
```

- `factorial` is a tail function.  
- The keyword `self` is used to refer to the function itself when making recursive calls.  
  - This is especially useful for anonymous functions (if/when they are added).  
- `n <= 1 -> 1` and `_ -> n * self(n - 1)` demonstrate concise conditional expressions.
