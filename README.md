# strx

String extras for [clank](https://github.com/dalurness/clank): the
functions that kept coming up while writing CLI tools but aren't
builtins.

```bash
clank pkg add github.com/dalurness/clank-strx
```

```clank
use &strx (repeat, center, truncate, wrap, is-blank)

main : () -> <io> () =
  print(center("title", 20))          #        title
  print(repeat("-", 20))              # --------------------
  print(truncate("a very long line of text", 12))   # a very lon..
  for line in wrap("lorem ipsum dolor sit amet", 12) do print(line)
```

## API

| Function | Signature | Notes |
|---|---|---|
| `repeat` | `(Str, Int) -> Str` | n <= 0 gives `""` |
| `center` | `(Str, Int) -> Str` | pad both sides with spaces |
| `center-with` | `(Str, Int, Str) -> Str` | custom fill char |
| `truncate` | `(Str, Int) -> Str` | ends with `..` when cut |
| `wrap` | `(Str, Int) -> [Str]` | word wrap; long words overflow |
| `is-blank` | `(Str) -> Bool` | empty or whitespace-only |

Run the tests with `clank test src`.
"# clank-strx" 
