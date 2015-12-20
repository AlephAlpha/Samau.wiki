Welcome to the Samau wiki!

Samau is a golfing language inspired by [Burlesque](http://mroman.ch/burlesque), [J](http://jsoftware.com/), [Joy](http://www.latrobe.edu.au/humanities/research/research-projects/past-projects/joy-programming-language), [Mathematica](http://wolfram.com/mathematica/), [Seriously](https://github.com/Mego/Seriously) and other languages.

## Types
There are 6 data types in Samau: Integer, Float, Char, String, List and Operator.

In Samau, the negative sign is `_` instead of `-`. Every character in the CP737 code page other than digits, spaces, `"`, `'`, `[`, `]`, and `` ` `` is an operator. `` `x`` is a syntax sugar for `[x]`.

Examples:
* Integer: `42`, `_1`
* Float: `3.14`, `1.`, `_.1`
* Char: `'a`, `'1`, `'\n`
* String: `"Hello, world!"`, `"1\n12\n123"`
* List: `[1 2 3]`, `[_1 3.14 'c "string" [list]]`
* Operator: `+`, `π`

## Evaluation
Reads the input, executes the code, then prints the top of the stack.

## Commands
* Stack Manipulation
 * `!` pop
 * `;` dup
 * `$` swap
 * `@` roll
* Numeric Function
 * `+`
 * `-`
 * `*`
 * `/`