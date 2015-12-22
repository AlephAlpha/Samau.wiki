Welcome to the Samau wiki!

Samau is a golfing language inspired by [Burlesque](http://mroman.ch/burlesque), [J](http://jsoftware.com/), [Joy](http://www.latrobe.edu.au/humanities/research/research-projects/past-projects/joy-programming-language), [Mathematica](http://wolfram.com/mathematica/), [Seriously](https://github.com/Mego/Seriously) and other languages.

## Types
There are 6 data types in Samau: [[Integer]], [[Float]], [[Char]], [[String]], [[List]] and [[Operator]].

## Program
In a Samau code, everything is a function. An operator carries out some operation, while other literals pushes the value onto the stack. A program is the composition of a sequence of function. 

## Evaluation
Reads the input as a string, pushes it to the stack, executes the code, then prints the top of the stack. 

In the REPL, it won't read any input, and the initial stack is empty.

## Operators
* [[List of all operators]]

## Examples:
### Hello World

```
"Hello, World!"
```

### Quine

```
[;:];:
```

### Cat
An empty program is a cat program.