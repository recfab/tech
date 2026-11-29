---
created: 2025-10-22T15:49:01-07:00
day: "[[2025-10-22]]"
up: "[[React]]"
---

- `useReducer` takes a reducer function and initial state
	- optionally, you can pass a transformer function which will be run on the passed initial state
- reducer function signature: `reducer(state, action)`
- Similar to [[useState]] but consolidates state changes into a single function
- conventions
	- `state` is an object or array
	- `action` is a `{ type: "..." }` object representing what the user did, e.g. `{ type: "incremented_age" }`
	- reducer functions are written as switch statements over the `type`
- References
	- [useReducer – React](https://react.dev/reference/react/useReducer)
	- [Extracting State Logic into a Reducer – React](https://react.dev/learn/extracting-state-logic-into-a-reducer)
		- [Extracting State Logic into a Reducer – React § Comparing useState and useReducer](https://react.dev/learn/extracting-state-logic-into-a-reducer#comparing-usestate-and-usereducer)
