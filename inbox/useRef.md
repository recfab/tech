---
tags:
  - ReactHooks
created: 2025-09-22T10:46:27-07:00
day: "[[2025-09-22]]"
title: useRef
---

- get a non-reactive value 
	- persists across renders
	- local to the instance of the component
- `ref.current` is mutable
- use cases
	- if pass to the `ref` prop of a component, react will set `ref.current` to that component
	- set to the result of `setInterval` so that you can `clearInterval` later
- pitfall
	- Do not read or write a ref during rendering. Do so in event handlers and [[useEffect]] instead.
- references
	- [useRef – React](https://react.dev/reference/react/useRef)