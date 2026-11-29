---
created: 2026-01-13T14:08:57-08:00
title: "@Sql"
tags:
  - Java/Annotations
---

- use alongside [[org.springframework.boot.test.contextSpringBootTest|@SpringBootTest]] to load custom data in your repos for integration testing
- will search for files under `src/test/resources`

```java
@Sql({"/data-core.sql", "/data-procedure-ready.sql"})
```