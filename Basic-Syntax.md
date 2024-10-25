# Object Oriented Syntax
- When discussing classes and methods, tcab's syntax is very similar to Java.
- Other than that, there are many small syntactic differences.
- One main difference is that the file on which you run the compiler must contain a class name Main with a function name main (with a single String[] argument for cli args). This will be the entry point of the resulting program.

## Comments
- There are three different types of comments in tcab
1. Single line comments are denoted with "//". Anything after the two slashes is ignored by the compiler.
2. Multi line comments are started with "/*" and ended with "*/". Anything between the two slashes is ignored by the compiler.
3. Documentation Blocks are started with "&{" and end with a matching "}". Anything within the Documentation Block is ignored by the compiler.

## **Access Specifiers**
- Classes, Functions, and variables can be defined as public, private, or protected using the respective keyword before the class keyword.
- Classes, Functions, and variables that are not defined with an **Access Specifier** are assumed to be private.

## Defining a class
- Classes may inherit from other classes using the extends keyword. You may inherit from as many classes as you want. 
- Classes can be defined within other classes (known as **Sub-classes**).
- Classes are defined using:
1. An access specifier (optional)
2. The "class" keyword
3. The new classes' name
4. The "extends" keyword (optional)
5. Any Parent classes this extends

## Examples of Defining a Class
```tcab
// Example class
public class Main{
    public class SubClass{
    }
}

// Example Child Class
private class Child extends Main, Main.SubClass{
    // This class is a child of multiple classes
}
```


## Terminology
### Public Classes
- Public classes are visible to other classes with access to this scope
### Private Classes
- Private classes are invisible to other classes with access to this scope (but visible to this class)
### Protected Classes
- Like private classes, but is also visible to classes that inherit this class
### Access Specifier
- The keywords public, private, and protected, which tell the compiler which classes can access that resource.
### Sub-class
- A class that is defined inside of another class
### Parent Class
- A class that is inherited from by another class
### Child Class
- A class that inherits from a Parent Class
