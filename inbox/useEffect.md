---
created: 2024-12-02T18:08:22-08:00
tags:
  - ReactHooks
---

- effect as in side effects
- tl;dr it's for fetching data from a server, or browser managed components (e.g. a Video element)
	- "synchronize a component with an external system"
- effects are for side effects caused by the rendering process itself rather than by an event handler, e.g. some sort of user interaction
	- the example in the doc is a ChatRoom component connecting to a server. That happens regardless, not because a user clicked a button (although I guess you could design it that way)
- Effects run after every commit (meaning writing to the real DOM) but can skip unnecessary runs by specifying dependencies
- cannot run effects during render, which should be a pure calculation
- references
	- [useEffect – React](https://react.dev/reference/react/useEffect)
	- [Synchronizing with Effects – React](https://react.dev/learn/synchronizing-with-effects)