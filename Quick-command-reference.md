This page contains some quick reference for commands that are potentially confusing.

# Ranges
Stacked has an assortment of operators devoted to generating integer ranges.

```
a b |>   is   [a, b]
a b ..   is   [a, b)
a b #>   is   [a, a + b]
  z :>   is   [0, a)
  z ~>   is   [1, a]
```

Each range vectorizes, so something like `5 ~> ~>` is valid. This example would produce:

```
((1)
 (1 2)
 (1 2 3)
 (1 2 3 4)
 (1 2 3 4 5))
```