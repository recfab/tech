---
title: "@Data"
part-of: "[[lombok|Lombok]]"
tags:
  - Java/Annotations
repo_url: https://github.com/projectlombok/lombok/blob/master/src/core/lombok/Data.java
---
- shorthand for
	- [[lombok.ToString|@ToString]]
	- [[lombok.EqualsAndHashCode|@EqualsAndHashCode]]
	- `@RequiredArgsConstructor` for all fields
	- [[lombok.Getter|@Getter]] for all fields
	- [[lombok.Setter|@Setter]] for all non-final fields.