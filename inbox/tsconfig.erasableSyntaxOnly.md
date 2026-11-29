---
created: 2026-01-29T17:32:45-08:00
---
A tsconfig setting that when enabled, will allow you to use only TypeScript features that can be erased during runtime. It is intended to for engines (e.g. node) which can execute TypeScript directly, by erasing the type information.

That means:

- No enums, which get turned into objects
- No namespaces, which get turned into IIFEs
- No param properties, which is a shorthand for property assignments.

## References

- https://www.typescriptlang.org/tsconfig/#erasableSyntaxOnly

## Related

- [[verbatimModuleSyntax]]
