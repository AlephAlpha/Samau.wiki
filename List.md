# Operator

List is the type of lists of values of any type, including lists itself. 

It is also the type of quoted functions. `[1 2 3]` is a list of three integers: `1`, `2`, `3`; it is also a quoted function that pushes three integers onto the stack when executed.

List literals are written inside square brackets. `` `x `` is a syntax sugar for `[x]`.

Samau supports infinite lists. For example, `N` pushes the infinite list of natural numbers onto the stack.

When the output of a program is a list, the outmost brackets are omitted.

## Examples

A list:

```
:-) [1 2 3]
1 2 3 
```

Another list:

```
:-) [1 1.'a"bc"[1 2[3]]+`1]
1 1.0 'a"bc"[1 2 [3 ]]+[1 ]
```

The `[1+]` in the following example is used as a quoted function:

```
:-) [1 2 3][1+]m
2 3 4
```

## See also

* [[Integer]]
* [[Float]]
* [[Char]]
* [[String]]
* [[Operator]]