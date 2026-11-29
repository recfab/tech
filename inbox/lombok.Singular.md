---
created: 2025-11-18T09:39:14-08:00
day: "[[2025-11-18]]"
title: "@Singular"
tags:
  - Java/Annotations
---

When combined with [[lombok.Builder|@Builder]], with `@Singular` on a `List<T>` field, will generate a builder method that takes an single item and add that item to the underlying list.
The default behavior (without `@Singluar`) is for the builder method to take the entire list and overwrite the field.