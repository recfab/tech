---
up: "[[Java]]"
---
Lets you pass a variable number of arguments to a method.
Those args get packed into an array.

## Syntax

```java
// definition
public static String format(String pattern, Object... arguments) { 
	/* ... */ 
}

// call-site
String.format("foo %s baz %s", "bar", "quux");
```

## Related

- equiv to `params` keyword in C#
- equiv to rest params in Javascript

## References

- [Varargs (docs.oracle.com)](https://docs.oracle.com/javase/1.5.0/docs/guide/language/varargs.html)