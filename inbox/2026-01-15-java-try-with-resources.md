---
created: 2026-01-15T09:34:28-08:00
title: try-with-resources
---
I thought I had a note for this already...

In [[Java]], you can wrap the instantiation of an Autoclosable in a `try` keyword, and it will handle calling the `close` method for you, including in the case of errors.

This is roughly equivalent to using the `using` keyword when instantiating an `IDisposable` in C#.

## Syntax

```java
try (Reader in = new FileReader("path/to/data.csv")) {
	// ...
}
```

