# Variables
- Variables in tcab are strongly typed (mostly).
- Variables are allowed to be defined with a dynamic size or with a static size.

# Built-in Types
- char - 8 bit value
- short - 16 bit integer value
- int - 32 bit integer value
- long - 64 bit integer value
- float - 32 bit floating point value
- double - 64 bit floating point value
- bool - 1 bit true/false value
- void - no value
- String - a mutable array of characters
- fn(argType1, argType2, ...) -> returnType - function that takes in the given argTypes and returns the given returnType

# Arrays
- Those types can also be defined as arrays using square brackets "[]" directly after the type.
- To create an array of ints:
```tcab
int[] test = [1, 2, 3, 4];
```

# Dynamics
- "\*" represents dynamic (or dynamically inferred if that is not too much of a stretch)
## Inferred Types
- To define a variable with an inferred type:
```tcab
* variable = 2.54;
```
- This will create a variable named variable with type float with value 2.54.
- By default, floating point numbers will be inferred as float and integer numbers will be inferred as int.
## Dynamically Sized Variables
- Variables can be defined as dynamic in their size (like python)
- To denote that a variable should have dynamic sizing, use "\*" directly after the type
```tcab
// An integer that can grow to more than 32 bits
int* test = 100;
// An array of integers that can grow to more than 4 values
int[*] test = [1, 2, 3, 4];
// A variable with inferred type and dynamic size
** test = 9.999;
// An array of an inferred type that can grow to more than 2 values (but the inferred type must be the same across the entire array)
*[*] test = ["hello", "world"];
```
