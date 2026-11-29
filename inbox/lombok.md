---
website: https://projectlombok.org/
docs-url: https://projectlombok.org/features/
repo_url: https://github.com/projectlombok/lombok
title: Lombok
---

Lombok is a [[Java]] library that reduces boilerplate code via code generation, primarily based on annotations on your classes.

```{toctree}
:caption: Lombok annotations
:glob: true
lombok-constructor-annotations
lombok.*
```



## Single-purpose annotations

- [[lombok.Getter|@Getter]]
- [[lombok.Setter|@Setter]]
- [[lombok.ToString|@ToString]]
- [[lombok.EqualsAndHashCode|@EqualsAndHashCode]]
- [[lombok-constructor-annotations|@NoArgsConstructor, @RequiredArgsConstructor, and @AllArgsConstructor annotations]]

## Composite annotations

- [[lombok.Data|@Data annotation]]
- [[lombok.Value|@Value annotation]]
- [[lombok.Builder|@Builder annotation]]
- [[lombok.With|@With annotation]]

## etc.

There are some other features I don't think I'm likely to need, but want to note for awareness.

- `var`
- `val`
- `@Log` and it's variants
- `experimental`
- `@SneakyThrows`
- `@Synchronized` and `@Locked`
- `@Cleanup`
