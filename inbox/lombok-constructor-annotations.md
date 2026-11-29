---
title: Lombok constructor annotations
up: "[[lombok|Lombok]]"
---
Lombok provides several annotations to generate constructors. They are:

- [[lombok.NoArgsConstructor|@NoArgsConstructor]]
- [[lombok.RequiredArgsConstructor|@RequiredArgsConstructor]]
- [[lombok.AllArgsConstructor|@AllArgsConstructor]]

When used on a class, generates constructors that take no args, required args or all args, respectively.
Required in this context means fields which are `final` and not initialized.
When combined with `@NonNull`, will generate the appropriate null checks, throwing an [[java.lang.NullPointerException|NPE]] for any null arguments.

Can also be used to generate factory methods by passing the name of the intended method to the `staticName` parameter, in which case the generated constructors will be private.