---
created: 2025-09-05T10:52:05-07:00
extracted_from: "[[Java]]"
day: "[[2025-09-05]]"
up: "[[Java]]"
tags:
  - envvars
---
# `JAVA_HOME` 

- Points to the root of the SDK installation directory.
- It's not clear to me whether this is required if you installed using an installer, which will install java binaries to a location already on the path (i.e. `/usr/bin/java`)

```sh
$ export JAVA_HOME='/Library/Java/JavaVirtualMachines/jdk-20.jdk/Contents/Home'
$ export PATH='$JAVA_HOME/bin:$PATH'
```