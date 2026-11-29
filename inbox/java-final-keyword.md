---
title: "'final' variables in Java"
---
- marked with the `final`
- Roughly equivalent to ReadOnlyVariableInCSharp
	- though, IIRC, `readonly` is only applicable for member variables, not local variables.
- Prevents reassignment after being initialized
	- note that this means that while values effectively become constants, for references, while the reference cannot be changed, the internal state of the thing it's referencing can be (i.e. it is non-transitive)
- Must initialized either when they are declared, or for member variables, in the constructor
- Sometimes improves performance because the compiler has more information about the lifecycle of the variable
- Because external code cannot modify them, it can improve security by protecting from malicious code

https://www.geeksforgeeks.org/final-keyword-in-java/