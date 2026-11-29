---
created: 2025-11-05T16:47:32-08:00
extracted_from: "[[Aspect Oriented Programming in Spring Framework]]"
day: "[[2025-11-05]]"
up: "[[Spring Framework IoC Container]]"
---
This is a workaround for the problem of self-invocations bypassing the proxy, which means Aspects e.g. `@Transactional` won't be executed.

```java
class Foo {
	@Lazy
	@Autowired
    private Consumer selfProxy;
}
```

## Related

- [[Aspect Oriented Programming in Spring Framework]]
- [[org.springframework.beans.factory.annotation.Autowired|@Autowired]]
- [[org.springframework.context.annotation.Lazy|@Lazy]]

## References

- https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html#beans-autowired-annotation-self-injection