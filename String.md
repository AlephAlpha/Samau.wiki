# String

String is the type of strings, corresponding to [`String`](http://hackage.haskell.org/package/base-4.8.1.0/docs/Prelude.html#t:String) in Haskell. But a String in Samau is _not_ the same as a List of Chars.

Though the default character encoding of Samau codes is CP737, Unicode is used when converting a String to a list of Integer.

String literals are written inside double quotes.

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

When the output of a program is a string, it's printed without the double quotes.

## Examples

A string:
```
:-) "Hello, World!"
Hello, World!
```

An empty string:

```
:-) ""

```

A string with escape:

```
:-) "abc\ndef"
abc
def
```

## See also

* [[Integer]]
* [[Float]]
* [[Char]]
* [[List]]
* [[Operator]]
* [[▓|B2]]