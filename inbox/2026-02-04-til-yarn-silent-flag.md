---
created: 2026-02-09T10:33:26-08:00
date: 2026-02-04
title: TIL about yarn's --silent flag
tags:
  - TIL
via: "[[EREG-256]]"
---
Yarn has a `-s|--silent` flag that suppresses additional output usually added by yarn itself.

Without the silent flag: 

```shell
$ yarn run compile
yarn run v1.22.22
$ node src/tools/agent-tsc.cjs
# ... big blob of json ...
}
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
```

With the flag:

```shell
$ yarn run compile
# ... just the big blob of json ...
```