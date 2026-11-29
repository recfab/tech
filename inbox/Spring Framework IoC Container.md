---
created: 2024-10-31T08:31:05-07:00
extracted_from: "[[2024-10-30]]"
aliases:
  - Spring Dependency Injection
---
> [!note]
> Searching the Spring docs for "injection" (or some variation) turns up very little. 
> Search for "IoC Container" instead.

- https://www.baeldung.com/spring-autowire
- [[org.springframework.beans.factory.annotation.Autowired|@Autowired]]
- `@SpringBootApplication` = `@Configurtion + @EnabledAutoConfiguration + @ComponentScan`
- Add `@Component` to class
- When put `@Autowired` on private property of Component, will inject without needing getters/setters
	- if you use constructor injection instead
- When put on setter, will call that setter instead
- can also put on constructor
- if do not specify `@Autowired(required=false)` and the bean doesn't exist (or isn't configured) will throw an error
- add `@Qualifier(<component name>)` when there are mult poss matches
- There is a mildly confusing way to create custom qualifier annotations by creating an annotation interface and then using it on classes to define the sub-case, and on the property to use it
- Can sometimes avoid need to use qualifier by naming the property the same as what would go in qualifier
## References

- [The IoC Container \:\: Spring Framework](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Bean Scopes \:\: Spring Framework](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
- 