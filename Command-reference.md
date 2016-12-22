When I say `Func-like`, I mean either a lambda (`{...:...}`) or a func (`[...]`).

| Command | Arity | Type      | Vectorizes? | Effect | Examples |
|---------|-------|-----------|-------------|--------|----------|
| `!`     |   1   | Decimal   | Yes         | Factorial; multiplies `n` by all numbers from `1` to `floor(n)`. | `3! 6 =` |
| `"`     |   1   | Func-like | No          | Vectorizes the function; alias for `oneach`. | `{ a : a 3 = }" @:foo  (1 2 3 4 5) foo (0 0 1 0 0) =` |

More to come. >_>