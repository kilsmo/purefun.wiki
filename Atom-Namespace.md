```
atom:int
  pure toString(i int) : string
  pure toNum(s string) : num

  pure eq(a int, b int) : bool
  pure neq(a int, b int) : bool
  pure lt(a int, b int) : bool
  pure lte(a int, b int) : bool
  pure gt(a int, b int) : bool
  pure gte(a int, b int) : bool
  pure neg(n int): int

  pure add(a int, b int) : int
  pure sub(a int, b int) : int
  pure mul(a int, b int) : int
  pure div(a num, b num) : Result<num, DivisionByZeroError>
  pure idiv(a int, b int) : Result<int, DivisionByZeroError>
  pure mod(a int, b int) : Result<int, DivisionByZeroError>


atom:num
  pure toString(n num) : string
  pure toInt(n num) : int

  pure eq(a num, b num) : bool
  pure neq(a num, b num) : bool
  pure lt(a num, b num) : bool
  pure lte(a num, b num) : bool
  pure gt(a num, b num) : bool
  pure gte(a num, b num) : bool
  pure neg(n num): num

  pure add(a num, b num) : num
  pure sub(a num, b num) : num
  pure mul(a num, b num) : num
  pure div(a num, b num) : Result<num, DivisionByZeroError>
  
atom:bool
  not(b bool) : bool
  and(a bool, b bool) : bool
  or(a bool, b bool) : bool
  xor(a bool, b bool) : bool

  eq(a bool, b bool) : bool
  lt(a bool, b bool) : bool

  toString(b bool) : string
  toInt(b bool) : int

atom:string
  pure toCharList(s string) : List<char>   # safe observation
  pure empty() : string                     # empty string
  pure eq(a string, b string) : bool
  pure lt(a string, b string) : bool
  pure length(s string) : int
  pure get(s string, i int) : Maybe<char>
  pure append(a string, b string) : string
  pure slice(s string, start int, end int) : Maybe<string>
  pure remove(s string, start int, end int) : Maybe<string>

atom:char
  pure toString(c char) : Maybe
  pure eq(a char, b char) : bool
```
