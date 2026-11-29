---
created: 2024-08-16T14:03:26-07:00
extracted_from: "[[ES-235]]"
title: Variance in Java
aliases:
tags:
---
- Java generics are invariant by default so passing `List<QueryDocumentSnapshot>` to a method that takes `List<DocumentSnapShot>` doesn't work
- however, you can instead define the method as taking `List<? extends DocumentSnapshot>` and that will work.
