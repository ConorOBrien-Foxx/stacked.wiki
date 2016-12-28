When I say `Func-like`, I mean either a lambda (`{...:...}`) or a func (`[...]`).

When it is said that a function vectorizes, it means it performs the operation described element-wise, optionally to a specified side. For example, `+` is said to vectorize across both sides, and `get` is said to vectorize across the right side. Visually:

```
(* `+` vectorizes over left and right sides *)
(1 2 3 4) 1 +          (* is equal to `(2 3 4 5)` *)
(1 2 3) (2 3 4) +      (* is equal to `(3 5 7)` *)
1 (1 2 3) +            (* is equal to `(2 3 4 5)` *)
1 3 +                  (* is equal to `4` *)

(* `get` vectorizes over the right side only *)
(1 2 3 4) 0 get        (* is equal to `1` *)
(1 2 3 4) (0 1) get    (* is equal to `(1 2)` *)
```
For convenience, if a function has arity `1`, its argument is referred to as `n`, and this function is said to be _monadic_. If a function has arity `2`, its first argument is said to be `x` and its second argument to be `y`, and is said to to be _dyadic_. (Note: `y` is found at the top of the stack; like `x y op`.) A monadic function that takes a function and yields a function is said to be an adverb, and its argument is called `f`.

As for types, a func-like is one of `Lambda` and `Func`; `type[]` is an array of that type (e.g. `Decimal[]` is an array of decimals).

| Command | Arity | Type        | Vectorizes? | Effect | Examples |
|---------|-------|-------------|-------------|--------|----------|
| `!`     |   1   | Decimal     | Yes         | Factorial; multiplies `n` by all numbers from `1` to `floor(n)`. | `3!`<br>**`6`** |
| `!`     |   1   | Func-like   | No          | Executes a function; alias for `exec`. | `3 [1+] !`<br>**`4`** |
| `!=`    |   2   | Any, Any    | No          | Yields non-equality of arguments. |
| `"`     |   1   | Func-like   | No          | Vectorizes `f`; alias for `oneach`. | `{ a : a 3 = }" @:foo  (1 2 3 4 5) foo`<br>**`(0 0 1 0 0)`** |
| `#`     |   2   | Any, Any    | Yes (right) | Obtains member `y` from `x`. For arrays, this is equivalent to getting the `y`th member. | `(1 2 3) 1 #`<br>**`2`** <br> `ALPHA 9 get`<br>**`'J'`** |
| `#!`    |   1   | Func-like[] | n/a         | Yields a function that applies each monad `f_k` of `F` to the argument; alias for `execeach`. | `(sqrt square) #! @:t`<br>`4 t`<br>**`(2 16)`** |
| `#/`    |   1   | Func-like   | No          | Yields a function that reduces `f` over the argument. | `$+ #/ @:SUM`<br>`(1 2 3) SUM`<br>**`6`** |
| `%`     |   2   | Decimal     | Yes         | Modulus function | `(_3 _2 _1 0 1 2 3) 2 %`<br>`(_1 0 _1 0 1 0 1)`|