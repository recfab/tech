---
created: 2024-07-01T14:03:26-07:00
title: Java Beans
up: "[[Java]]"
---
- 114 page spec available [here](http://www.oracle.com/technetwork/java/javase/documentation/spec-136004.html) (Must accept license)
	- "A Java Bean is a reusable software component that can be manipulated visually in a builder tool"
- https://stackoverflow.com/a/3295517
	- All properties must be private and accessed via getters/setters
	- Must have a public, zero-argument constructor
	- Must implement `Serializable`