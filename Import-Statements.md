# Import Statements
- Import statements allow reusing code in multiple files.
- In tcab, import statements require that the referenced files exist in the local directory. There is no system-wide install of libraries.
```
// import all code from a file named test.tcab in the current directory
import test;

// import all code from a file named test.tcab in the parent directory (1 level up)
import .test;

// import all code from a file named test.tcab in a directory named cool
import cool.test;

// import all code from a file named test.tcab in the parent of the parent directory (2 levels up)
import ..test;
```

# Accessing Imported code
- To access constructs within the imported code, either create a use (alias) statement or use the full name of the import path.
```
import test;
// suppose test has a class named Test
* testTest = new test.Test();

```