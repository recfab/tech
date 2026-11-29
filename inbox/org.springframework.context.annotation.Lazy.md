---
created: 2025-11-05T16:52:58-08:00
day: "[[2025-11-05]]"
title: "@Lazy"
up: "[[Spring Framework IoC Container]]"
---
- Typically, properties marked with [[org.springframework.beans.factory.annotation.Autowired|@Autowired]] will be injected during object construction
- With this annotation, it will be injected after object construction
- Required for [[Self-injection in Spring IoC]]
	- otherwise it tries to inject the object that it currently creating into itself