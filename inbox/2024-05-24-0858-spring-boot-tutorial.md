---
created: 2024-05-24T08:58:47-07:00
url: https://www.youtube.com/watch?v=m-kIRWfP5vM
---
# YT: Spring Boot Tutorial for beginners - Full! Learn from Scratch!

- install java and maven first
	- I did this through homebrew
	- I had to symlink openjdk so that java can find it
- https://spring.io/
- spring initializer: https://start.spring.io/
	- choose "Spring Web" dependency
- can run the main function
- I had to muck with SDKs a bit, don't totally understand what why this works
	- I set to use the Java 22 SDK from oracle, and lang version 22
	- When I tried the open JDK 21 I got errors about "release version 21" not being supported or something like that.
- define routes
- MVC pattern
- `@RestController`
- `@GetMapping("/staff")`
- Create a `Staff` model
	- IntelliJ was very helpful to write a new Staff model
	- it guessed the fields and I can just hit tab
	- also, right clieck, Generate lets you create getters and setters easily
- [-] What is the difference between `Integer` and `int`?
- `@RequestBody`
- `@PathVariable`
	- in a mapping, define these with `@GetMapping("/staff/{staffId}")`
- Service class for business logic
- `throw new HttpClientErrorException(HttpStatus.CONFLICT, "Duplicate entry not allowed")`
	- converts to 500 error at api level, but will show the `409 Conflict` in the logs
- `HttpStatus.CONFLICT` = code 409