---
created: 2025-10-28T17:29:35-07:00
day: "[[2025-10-28]]"
url: https://react.dev/learn/keeping-components-pure
up: "[[React]]"
---
- Specifically the concern is purity _during rendering_.
- Can think of Components kind of like formulas
	- same input -> same JSX
- the bad example closes over a global variable
- side effects don't need to be pure because they don't happen during rendering
	- usually belong in event handlers
	- [[useEffect]] should be a last resort
- Why does React care about purity?
	- because they are pure functions, they can run in multiple environments including on the server
	- if the inputs haven't changed, React can skip re-rendering entirely
	- React can restart rendering at any time without worrying about unfinished calculations