---
created: 2026-01-26T17:12:17-08:00
date: 2026-01-26
tags:
  - TIL
title: Path Mapping in TypeScript
---
- I was thinking about how to refer to files in a repo in documentation, and remembered `@/path/to/Whatever.tsx` in React apps. 
- I like this syntax, but I didn't know what was responsible for providing it, or how to configure it.
- Turns out, this a feature of TypeScript, called **path mapping** and it allows you to configure an alias to be used for imports. 
	- the `compilerOptions.paths` property of `tsconfig.json` is a map of import names to an array of paths.
	- See [TypeScript: TSConfig Reference - Docs on every TSConfig option § Paths](https://www.typescriptlang.org/tsconfig/#paths)
	- many frontend web frameworks automatically configure the alias `"@/*": ["src/*"]` so you can import your components, say, with `import FooComponent from "@/components/FooComponent";`
- See followup [[2026-02-06-til-config-typescript-path-alias|TIL: You need to configure path aliases like '@/*' in your 'tsconfig.json' AND your 'vite.config.ts'.]].