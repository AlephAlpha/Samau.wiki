# Operator

Operator is the type of operators, or functions, or single-character commands.

Every character in the CP737 code page is an operator, except digits, spaces, `"`, `'`, `[`, `]`, and `` ` ``.

## Examples

`+` is an operator to pop two numbers and push the sum of them:

```
:-) 2 2+
4 
```

`m` is an operator to pop a list `l` and a quoted function `f` and push `map f l`:

```
:-) [1 2 3][1+]m
2 3 4 
```

A quoted operator:

```
:-) [+]
+
```

## See also

* [[Integer]]
* [[Float]]
* [[Char]]
* [[String]]
* [[List]]