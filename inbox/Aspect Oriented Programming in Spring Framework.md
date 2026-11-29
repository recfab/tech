---
created: 2025-11-04T13:54:19-08:00
day: "[[2025-11-04]]"
aliases:
  - Spring AOP
---
- This note is about how [[Aspect Oriented Programming]] works in [[Spring Framework]]
- Goal: tight integration of AOP with [[Spring Framework IoC Container]]
	- it is not general purpose
	- Only supports method execution [[Join Point|join points]]. Use [[AspectJ]] if you need field level join points
- Spring models [[Advice (AOP)]] as interceptors
	- TIP: use the most specific type that does what you need
	- types
		- before
		- after return normally
		- after throw
		- after finally
		- around
- [[AOP Proxy|proxy-based]] https://docs.spring.io/spring-framework/reference/core/aop/proxying.html
	- uses [[JDK Proxy|JDK Proxies]] by default but can also use [[CGLIB]]
	- this means that self-invocations occur directly on the `this` ref rather than on the proxy
		- ideally, refactor to avoid self-invocation
		- workaround: [[Self-injection in Spring IoC]]
		- last resort: use `AopContext.currentProxy()`
			- cons
				- this is a Spring AOP class, so it tightly couples your code to Spring AOP
				- `factory.getProxy()` will return the proxied type, forcing you cast to your pojo
				- your class is now aware of being AOP targeted, which kinda goes against the point of AOP
- can only advise Beans

## References

- docs entrypoint: [Aspect Oriented Programming with Spring \:\: Spring Framework](https://docs.spring.io/spring-framework/reference/core/aop.html)
- [Spring AOP Capabilities and Goals \:\: Spring Framework](https://docs.spring.io/spring-framework/reference/core/aop/introduction-spring-defn.html)
- a blog: [Aspect Oriented Programming with Spring Boot - niels.nu](https://niels.nu/blog/2017/spring-boot-aop)
