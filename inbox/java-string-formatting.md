---
created: 2025-04-01T16:53:26-07:00
title: String formatting in Java
up: "[[Java]]"
---
- https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Formatter.html
- `String.format` uses `%s`-style format strings
- slf4j uses their own thing with curly braces as the placeholders.
	- more efficient than `String#format`.
	- See https://www.slf4j.org/faq.html#logging_performance also
