---
created: 2025-10-31T11:54:27-07:00
extracted_from: "[[com.fasterxml.jackson.databind.ObjectMapper]]"
day: "[[2025-10-31]]"
title: TypeReference
part-of: "[[jackson-databind]]"
---
Enables strongly typed conversions when used with [[com.fasterxml.jackson.databind.ObjectMapper|ObjectMapper]].

This is an abstract class, so use an anonymous class to instantiate:

```java
TypeReference<MyPojo> ref = new TypeReference<MyPojo>() {};
```

## References

- https://javadoc.io/static/com.fasterxml.jackson.core/jackson-core/2.12.1/com/fasterxml/jackson/core/type/TypeReference.html