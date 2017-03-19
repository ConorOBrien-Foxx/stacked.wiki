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

[~] denotes that the types can be swapped (arguments are swapped accordingly).

| Command          | Arity | Type                   | Vectorizes? | Effect | Examples |
|------------------|-------|------------------------|-------------|--------|----------|
| `!`              |   1   | Decimal                | Yes         | Factorial; multiplies `n` by all numbers from `1` to `floor(n)`. | `3!`<br>**`6`** |
| `!`              |   1   | Func-like              | No          | Executes a function; alias for `exec`. | `3 [1+] !`<br>**`4`** |
| `!=`             |   2   | Any, Any               | No          | Yields non-equality of arguments. |
| `"`              |   1   | Func-like              | No          | Vectorizes `f`; alias for `oneach`. | `{ a : a 3 = }" @:foo  (1 2 3 4 5) foo`<br>**`(0 0 1 0 0)`** |
| `#`              |   2   | Any, Any               | Yes (right) | Obtains member `y` from `x`. For arrays, this is equivalent to getting the `y`th member. | `(1 2 3) 1 #`<br>**`2`** <br> `ALPHA 9 get`<br>**`'J'`** |
| `#!`             |   1   | Func-like[]            | n/a         | Yields a function that applies each monad `f_k` of `F` to the argument; alias for `execeach`. | `(sqrt square) #! @:t`<br>`4 t`<br>**`(2 16)`** |
| `##`             |   2   | Any, Any               | Yes (right) | Obtains member `k` from `x`, for which `k = y mod (size x)`. | `(1 2 3) 4 ##`<br>**`2`** |
| `#$`             |   2   | Any, Any               | No          | Forms `x` in the shape of `y`; alias for `SHAPE`. | `(4 4) (1 2 3) #$`<br><pre><b>((1 2 3 1)<br> (2 3 1 2)<br> (3 1 2 3)<br> (1 2 3 1))</b></pre> |
| `#&`             |   1   | Any                    | No          | Fixes the shape of `n`; alias for `fixshape`. | `((1 2 3) (4) (5 6)) #&`<br><pre><b>((1 2 3)<br> (4 0 0)<br> (5 6 0))</b></pre> |
| `#,`             |   2   | Any, Any               | No          | The array `(x y)`; alias for `pair`. | `3 (4) #,`<br><b>`(3 (4))`</b> |
| `#.`             |   1   | String                 | Yes         | Gives the UTF-8 codepoint of the first character of `n`. | `('a' 'b') #.`<br><b>`(97 98)`</b> |
| `#/`             |   1   | Func-like              | No          | Yields a function that reduces `f` over the argument. | `$+ #/ @:SUM`<br>`(1 2 3) SUM`<br>**`6`** |
| `#:`             |   1   | Decimal                | Yes         | Gives the UTF-8 character with codepoint `n`. | `(97 98) #:`<br><b>`('a' 'b')`</b> |
| `#>`             |   2   | Decimal, Decimal       | Yes         | Range from `x` to `x + y`, inclusive. | `2 4 #>`<br><b>`(2 3 4 5 6)`</b> |
| `#\`             |   1   | Func-like              | Yes         | Equivalent to `#\ !`. | `(1 2 3 4) $+ #\`<br><b>`10`</b> |
| <code>#\`</code> |   1   | Iterable, String       | Yes (right) | Equivalent to `join`. | <code>'asdf' ' ' #\`</code><br>**`'a s d f'`** |
| `#~`             |   1   | String                 | Yes         | Equivalent to `eval`. | `'3 4 +' #~`<br>**`7`** |
| `%`              |   2   | Decimal, Decimal       | Yes         | Modulus function | `(_3 _2 _1 0 1 2 3) 2 %`<br>**`(_1 0 _1 0 1 0 1)`** |
| `%%`             |   2   | Decimal, Decimal       | Yes         | Modulus function (strictly positive) | `(_3 _2 _1 0 1 2 3) 2 %%`<br>**`(1 0 1 0 1 0 1)`** |
| `*`              |   2   | Decimal, Decimal       | Yes         | Multiplication | `3 (4 5 6) *`<br>**`(12 15 18)`** |
| `*`              |   2   | [~] String, Decimal    | Yes         | String repetition | `3 'Hi' *`<br>**`'HiHiHi'`** |
| `*`              |   2   | [~] Func-like, Decimal | Yes         | Applies `x` `y` times. | `3 [1+] 4*`<br>**`7`** |
| `+`              |   2   | Decimal, Decimal       | Yes         | Addition | `3 (1 2 3) +`<br>**`(4 5 6)`** |
| `+`              |   2   | String, String         | Yes         | String concatenation | `'He' 'llo' +`<br>**`'Hello'`** |
| `+`              |   2   | Func-like, Func-like   | Yes         | Applies `x` then `y`. | `2 $square $double + !`<br>**`8`** |
| `++`             |   2   | Iterable, Iterable     | No          | Concatenation. | `(1 2 3) (4 5 6) ++`<br>**`(1 2 3 4 5 6)`** |
| `++`             |   2   | Func-like, Func-like   | No          | Equivalent to `\+`. | `3 [1+] [2*] ++ !`<br>**`7`** |
| `,`              |   2   | Any, Any               | No          | Like `++`, but doesn't complain about types. | `3 (4) ,`<br>**`(3 4)`** |
| `-`              |   2   | Decimal, Decimal       | Yes         | Subtraction. | `5 (1 2 3) -`<br>**`(4 3 2)`** |
| `-`              |   2   | String, String         | Yes         | Removes all (Regex) instances of `y` from `x`. | `'Hello' 'l+' -`<br>**`'Heo'`** |
| `..`             |   2   | Decimal, Decimal       | Yes         | Range from `x` to `y`, right-exclusive. | `3 6 ..`<br>**`(3 4 5)`** |
| `...`            |   1   | Any[]                  | No          | Merges the contents of `n` into the stack. | `1 2 (4 5) ...`<br>Stack: **`(1 2 4 5)`** |
| `...`            |   1   | Any                    | No          | No-op. | `3 'hi' ...`<br>Stack: **`(3 'hi')`** |
| `/`              |   2   | Decimal, Decimal       | Yes         | Division. | `4 (1 2 4) /`<br>**`(4 2 1)`** |
| `/`              |   2   | String, String         | Yes         | Removes all instances of `y` from `x`. | `'3 + 4' ' + ' /`<br>**`'34'`** |
| `:`              |  n/a  |                        | n/a         | Duplicate the top of the stack. | `3 :`<br>Stack: **`(3 3)`** |
| `:>`             |   1   | Decimal                | Yes         | Range from `0` to `n`, right-exclusive. | `4 :>`<br>**`(0 1 2 3)`** |
| `<`              |   2   | Decimal, Decimal       | Yes         | Less-than. | `3 (2 3 4) <`<br>**`(0 0 1)`** |
| `<`              |   2   | String, String         | Yes         | Less-than by alphabetic ordering. | `'a' 'b' <`<br>**`1`** |
| `<=`             |   2   | Decimal, Decimal       | Yes         | Less-than or equal-to. | `3 (2 3 4) <=`<br>**`(0 1 1)`** |
| `<=`             |   2   | String, String         | Yes         | Less-than or equal-to by alphabetic ordering. | `'a' 'b' <=`<br>**`1`** |
| `>`              |   2   | Decimal, Decimal       | Yes         | Greater-than. | `3 (2 3 4) >`<br>**`(1 0 0)`** |
| `>`              |   2   | String, String         | Yes         | Greater-than by alphabetic ordering. | `'a' 'b' >`<br>**`0`** |
| `>=`             |   2   | Decimal, Decimal       | Yes         | Greater-than or equal-to. | `3 (2 3 4) >=`<br>**`(1 1 0)`** |
| `>=`             |   2   | String, String         | Yes         | Greater-than or equal-to by alphabetic ordering. | `'a' 'b' >=`<br>**`0`** |
| `<=>`            |   2   | Decimal, Decimal       | Yes         | `-1` if `x < y`, `0` if `x == y`, `1` if `x > y`. | `2 (1 2 3) <=>`<br>**`(1 0 _1)`** |
| `<=>`            |   2   | String, String         | Yes         | `-1` if `x < y`, `0` if `x == y`, `1` if `x > y`. | `'b' ('a' 'b' 'c') <=>`<br>**`(1 0 _1)`** |
| `=`              |   2   | Any, Any               | No          | Equality. | `1 2 =`<br>**`0`** |
| `BAND`           |   2   | Decimal, Decimal       | Yes         | 32-bit-wise and. | `3 5 BAND`<br>**`1`** |
| `BOR`            |   2   | Decimal, Decimal       | Yes         | 32-bit-wise or. | `3 5 BOR`<br>**`7`** |
| `BXOR`           |   2   | Decimal, Decimal       | Yes         | 32-bit-wise xor. | `3 5 BOR`<br>**`6`** |
| `DEBUG`          |  n/a  |                        |             | Debugs the stack. | |
| `DEL`            |   2   | String                 | No          | Removes all (Regex) instances of `y` recursively from `x`. | `'<<><><>>>' '<>' DEL`<br>**`'>'** |
| `FIX`            |   1   | Any                    | No          | See `#&`. | `((1 2 3) (4) (5 6)) #&`<br><pre><b>((1 2 3)<br> (4 0 0)<br> (5 6 0))</b></pre> |
| `FSHAPE`         |   3   | Any[], Any, Func-like  | No          | Creates an array of shape `x`: then, applies `F(y, i)` for `i` from `0` to `prod(x)`. | `(3 4) (0 5) $## FSHAPE`<br><pre><b>((0 5 0 5)<br> (0 5 0 5)<br> (0 5 0 5))</b></pre> |
| `table`          |   3   | Any, Any, Func-like    | No          | Maps `f` over `a` with `b`. | `(1 2 3) (4 5 6) $+ table`<br><pre><b>((5 6 7)<br> (6 7 8)<br> (7 8 9))</b></pre> |