---
id: "202403081308"
created: 2024-03-08T13:08:42-08:00
title: Unix Signals
up: "[[unix 1]]"
---

- a limited form of interprocess communication, typically used in Unix-likes
- signals pause normal execution of the process they are sent to
	- only during "non-atomic" instructions
- similar to interrupts
	- interrupts are "mediated" by CPU, handled by kernel
	- signals are mediated by kernel and handled by processes
- format: `SIG<signalname>`

```{toctree}
:caption: Common Unix Signals
SIGINT
SIGTSTP
SIGQUIT
SIGINFO
SIGHUP
```

## References

- https://en.wikipedia.org/wiki/Signal_(IPC)
