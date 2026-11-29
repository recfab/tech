---
title: "@Getter"
part-of: "[[lombok|Lombok]]"
tags:
  - Java/Annotations
---
- when on a class
	- generates getters for each non-static member
- when on a member
	- generates a getter method for that member
- Visibility of the generated method can be configured with the `AccessLevel` argument.
- related
	- [[lombok.Setter|@Setter]]