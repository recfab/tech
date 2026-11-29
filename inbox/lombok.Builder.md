---
title: "@Builder"
part-of: "[[lombok|Lombok]]"
tags:
  - Java/Annotations
---

This annotation simplifies implementing the [[Builder Pattern]].
Builder method names will be based on the field names.

When combined with [[lombok.Singular|@Singular]] on a `List<T>` field, will generate a builder method that takes an single item and add that item to the underlying list.
The default behavior (without `@Singluar`) is for the builder method to take the entire list and overwrite the field.
