---
created: 2024-09-17T22:14:09-07:00
title: How to detect Makefile targets with VSCode
---
In Visual Studio Code, when you hit `Cmd+Shift+B` to build, it will automatically detect some tasks

For Makefile tasks, it defaults to using `nmake`, and likely won't find that because who even fucking uses that.
You can change this by updating settings: "Task Explorer: Path to Programs" (`taskExplorer.pathToPrograms`)

```json
"taskExplorer.pathToPrograms": {
  "make": "make"
}
```