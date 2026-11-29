---
created: 2025-10-23T12:09:28-07:00
day: "[[2025-10-23]]"
up: "[[TypeScript]]"
---
- related to Type-only Imports
- default behavior: import elision
	- the compiler detects you are using it only for the type information and skips the import
	- this is important for modules that have side-effects (presumably meaning code that does work at the top level scope)
- This setting forces you to opt-in to that behavior by specifying your import as a type-only import with the `type` keyword
	- "TypeScript 5.0 introduces a new option called `--verbatimModuleSyntax` to simplify the situation. The rules are much simpler - any imports or exports without a `type` modifier are left around. Anything that uses the `type` modifier is dropped entirely."
- Also simplifies avoids a problem where TS might start emitting CommonJS instead of ESM by mistake by forcing explicitness
- The following tsconfig flags are deprecated in favor of this one
	- `importsNotUsedAsValues`
	- `preserveValueImports`
- also related to `isolatedModules`

## References

- [TypeScript: TSConfig Reference - verbatimModuleSyntax](https://www.typescriptlang.org/tsconfig/#verbatimModuleSyntax)
- [TypeScript: Documentation - TypeScript 3.8](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html?utm_source=chatgpt.com)
