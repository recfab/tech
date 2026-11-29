---
created: 2025-11-04T11:43:28-08:00
day: "[[2025-11-04]]"
aliases:
  - AOP
---
> [!caution]
> I learned this stuff in the context of [[Spring Boot]]. I've tried to keep spring-specific notes separate, but it's possible there are some mixed in

- Jargon
	- [[Aspect]]
	- [[Join Point]] - a point during execution of a method (wat????)
	- [[Advice (AOP)]]
	- [[Pointcut]]
	- [[Introduction (AOP)]]
	- [[Target object]] - aka advised object
		- often proxied
	- [[AOP Proxy]]
		- implement the Aspects
		- created by AOP Framework, often dynamically
	- [[Weaving (AOP)]]
		- the process of connecting all this stuff together
		- can be done at compile time, load time or runtime
- [[Aspect Oriented Programming in Spring Framework]]

## References

- [AOP Concepts \:\: Spring Framework](https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html)
