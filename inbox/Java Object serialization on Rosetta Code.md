---
tags: []
up: "[[Java]]"
---
## Java Object serialization on Rosetta Code

link: https://www.rosettacode.org/wiki/Object_serialization

### Serialization in Java

- implement `Serializable`
	- https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html
- `static final long serialVersionUID` = hardcoded value to protect from class changes invalidating existing serialized objects
	- if not defined, it will be calculated based on details of the class and compiler and therefore subject to change when you change the class
