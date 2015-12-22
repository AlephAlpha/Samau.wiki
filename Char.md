# Char

Char is the type of characters, corresponding to [`Char`](http://hackage.haskell.org/package/base-4.8.1.0/docs/Prelude.html#t:Char) in Haskell. 

Though the default character encoding of Samau codes is CP737, Unicode is used when converting a Char to an Integer.

Char literals are written with a single quote.

The following escape characters are allowed:

| Escape | Unicode | Character  |
|----|--------|-----------------|
| \0 | U+0000 | null character  |
| \a | U+0007 | alert           |
| \b | U+0008 | backspace       |
| \f | U+000C | form feed       |
| \n | U+000A | newline         |
| \r | U+000D | carriage return |
| \t | U+0009 | horizontal tab  |
| \v | U+000B | vertical tab    |
| \" | U+0022 | double quote    |
| \' | U+0027 | single quote    |
| \\\ | U+005C | backslash      |

When the output of a program is a string, it's printed without the single quote.

## Examples

A character:
```
:-) '1
1
```

Another character:

```
:-) 'α
α
```

A Char with escape:

```
:-) '\n


```

## See also

* [[Integer]]
* [[Float]]
* [[String]]
* [[List]]
* [[Operator]]
* [[▓|B2]]