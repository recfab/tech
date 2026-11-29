---
created: 2025-12-03T18:01:35-08:00
day: "[[2025-12-03]]"
up: "[[Java]]"
---
In Java, you can refer to an instance method of a class without having an actual instance, using the syntax `Class::method`.

This enables you to assign the reference to a variable, or pass it as an argument to another method.

## Passing method references to other methods

One common use case is with the stream API. 
For example, if you have a collection of `users` and you want to get a list of their usernames, you might write something like this:

```java
List<String> usernames = users.stream()
	.map(user -> user.getUsername())
	.toList();
```

Using a method reference, you could rewrite this as:

```java
List<String> usernames = users.stream()
	.map(User::getUsername)
	.toList();
```

## Capturing method references in a variable

Method references have type `Function`, so you can capture this function like so:

```java
Function<User,String> getUsername = User::getUsername;
```

And call it on a `user` instance later with:

```java
String username = getUsername.apply(user);
```

## References

- [Method References in Java \| Baeldung](https://www.baeldung.com/java-method-references)
- [Method References (The Java™ Tutorials \> Learning the Java Language \> Classes and Objects)](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)