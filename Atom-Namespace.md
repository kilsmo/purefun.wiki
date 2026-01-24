```
atom:int
  pure toString(i int) : string
  pure toNum(i int) : num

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
  pure div(a int, b int) : Result<num, DivisionByZeroError>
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
  pure not(b bool) : bool
  pure and(a bool, b bool) : bool
  pure or(a bool, b bool) : bool
  pure xor(a bool, b bool) : bool

  pure eq(a bool, b bool) : bool
  pure neq(a bool, b bool) : bool
  pure lt(a bool, b bool) : bool
  pure lte(a bool, b bool) : bool
  pure gt(a bool, b bool) : bool
  pure gte(a bool, b bool) : bool

  pure toString(b bool) : string
  pure toInt(b bool) : int

atom:string
  pure toCharList(s string) : List<char>   # safe observation
  pure empty() : string                    # empty string
  pure eq(a string, b string) : bool
  pure neq(a string, b string) : bool
  pure lt(a string, b string) : bool
  pure lte(a string, b string) : bool
  pure gt(a string, b string) : bool
  pure gte(a string, b string) : bool

  pure length(s string) : int
  pure get(s string, i int) : Maybe<char>
  pure append(a string, b string) : string
  pure slice(s string, start int, end int) : Maybe<string>
  pure remove(s string, start int, end int) : Maybe<string>

atom:char
  pure toString(c char) : string
  pure eq(a char, b char) : bool
  pure neq(a char, b char) : bool
  pure lt(a char, b char) : bool
  pure lte(a char, b char) : bool
  pure gt(a char, b char) : bool
  pure gte(a char, b char) : bool

atom:side
  side write(s string)
  side readLine() : string

  # Randomness
  side randomInt(min int, max int) : int
  side randomNum(min num, max num) : num

  # Time / sleep
  side now() : num             # timestamp as num
  side sleep(ms int)

  # File / storage (minimal)
  side readFile(path string) : Maybe<string>
  side writeFile(path string, content string) : Maybe<int>

  # Error handling
  side fail(msg string)

  # External command / process (optional, minimal)
  side runCommand(cmd string, args List<string>) : string

atom:choices
  choice Result<T, E>
    ok(val T)
    err(err E)

  choice Maybe<T>
    yes(val T)
    no()
```
