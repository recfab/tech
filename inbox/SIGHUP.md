---
created: 2024-08-05T11:44:19-07:00
up: "[[UnixSignals|Unix Signals]]"
title: SIGHUP (Unix Signals)
aliases: 
tags:
---
- "hangup" signal
- can be used to implement hot code reloading to reduce the development loop time
- The wikipedia page mentions that Daemons will use it to implement a process restarting itself e.g. in the case that it needed to re-read the config file
- defaultHandler:: "abnormal termination" (sounds like "undefined behavior" to me)
- this is a legacy name. It comes from when users would connect to mainframes via dumb terminals. It indicated that the controlling terminal disconnected, i.e. "hung up".
- ## References
	- [SIGHUP - Wikipedia](https://en.wikipedia.org/wiki/SIGHUP)