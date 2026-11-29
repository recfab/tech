---
created: 2025-09-16T11:16:35-07:00
day: "[[2025-09-16]]"
up: "[[Tanstack Query]]"
---
- query functions can be any function that returns a promise
- errors from the query function will persist as the `error` state of the query
- some utils with throw an error on an unsuccessful response, but the built in `fetch` function does not
	- check `response.ok` and throw your own error if not
- queries return an object with a bunch of things you can check
	- the example on the queries page uses these fields
		- `isPending`
		- `isError`
		- `data`
		- `error`
- not much explicit guidance on patterns for organizing queries and where to handle errors in the docs that I can find

## References

- [Query Functions \| TanStack Query React Docs](https://tanstack.com/query/latest/docs/framework/react/guides/query-functions)