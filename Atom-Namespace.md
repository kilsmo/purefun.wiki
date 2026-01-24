```
atom:int

atom:num
  pure toString(n num) : string
  pure toInt(i int) : int

atom:bool
  pure toString(b bool) : string
  pure toInt(b bool): int

atom:string
  pure toCharList(s string) : List<char>   # safe observation
  pure charToString(c char) : string       # controlled construction
  pure empty() : string                     # empty string
  pure equal(a string, b string) : bool
  pure less(a string, b string) : bool
  pure length(s string) : int
  pure get(s string, i int) : Maybe<char>
  pure append(a string, b string) : string
  pure slice(s string, start int, end int) : Maybe<string>
  pure remove(s string, start int, end int) : Maybe<string>

atom:char
  pure toString(c char) : string
  pure equal(a char, b char) : bool
```
