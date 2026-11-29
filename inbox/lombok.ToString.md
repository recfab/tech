---
title: "@ToString"
part-of: "[[lombok|Lombok]]"
tags:
  - Java/Annotations
---
- on a class
	- generates a nice `.ToString` method.
- includes all non-static fields by default
	- exclude fields by marking them with `@ToString.Exclude`.
	- alternatively, reverse this behavior by passing `onlyExplicitlyIncluded=true` and include specific fields by marking them with `@ToString.Include`.