---
title: "@With"
tags:
  - Java/Annotations
repo_url: https://github.com/projectlombok/lombok/blob/master/src/core/lombok/With.java
---
When used on a class, generates a `withField` for each field, which returns a new instance of the class with the passed value for that field.
Similar to the `with` keyword in [[fsharp 1]] and related functional languages.
Should be combined with [[lombok.Value|@Value annotation]].