---
title: "@Setter"
part-of: "[[lombok|Lombok]]"
tags:
  - Java/Annotations
repo_url: https://github.com/projectlombok/lombok/blob/master/src/core/lombok/Getter.java
---
- when on a class
	- generate setters methods for each non-static member
- when on a member
	- generates a getter method for that member
- Visibility of the generated method can be configured with the `AccessLevel` argument.
- related
	- [[lombok.Getter|@Getter]]