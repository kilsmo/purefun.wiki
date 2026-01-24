```
atom:int

atom:num
  pure toString(n num) : string
  pure toInt(i int) : int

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
