---
created: 2026-02-06T16:19:26-08:00
date: 2026-02-06
title: "TIL: You need to configure path aliases like '@/*' in your 'tsconfig.json' AND your 'vite.config.ts'."
---
#TIL you need to configure path aliases like `@/*` in your `tsconfig.json` AND your `vite.config.ts`.

https://stackoverflow.com/questions/77249074/how-do-i-use-typescript-path-aliases-in-vite

[Have a "Rollup failed to resolve import " problem. · vitejs/vite · Discussion #19060 · GitHub](https://github.com/vitejs/vite/discussions/19060#discussioncomment-11661043)

> [!cite] @sapphi-red
> You have `paths` set in `tsconfig.json`, but that tells TypeScript that this mapping exists in other tools (not the other way around).

That post links to the docs:

> [!cite] [tsconfig § paths](https://www.typescriptlang.org/tsconfig/#paths:~:text=Note%20that%20this%20feature%20does%20not%20change%20how%20import%20paths%20are%20emitted%20by%20tsc%2C%20so%20paths%20should%20only%20be%20used%20to%20inform%20TypeScript%20that%20another%20tool%20has%20this%20mapping%20and%20will%20use%20it%20at%20runtime%20or%20when%20bundling.)
> Note that this feature does not change how import paths are emitted by `tsc`, so `paths` should only be used to inform TypeScript that another tool has this mapping and will use it at runtime or when bundling.