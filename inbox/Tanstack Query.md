---
aliases:
  - react-query
---
# Tanstack Query

- https://tanstack.com/query/latest/docs/framework/react/overview
- essentially a caching system around the api calls to your backend
- supports several different frameworks
	- [[React]]
	- Vue
	- Angular
	- Solid
	- Svelte
- `useQuery` 
	- takes a fetching function and a key, and will handle calling that function and caching the results for you
	- this means that for data managed via `useQuery`, you do not also need `useState`
- there are also cache invalidation and mutation but I haven't used those yet
- [Updates from Mutation Responses \| TanStack Query React Docs](https://tanstack.com/query/v5/docs/framework/react/guides/updates-from-mutation-responses)
	- optimistic updates
	- `useQueryClient`, then `queryClient.setQueryData` in the `onSuccess` callback of the mutation

https://tanstack.com/query/latest/docs/framework/react/guides/queries

```tsx
const { data, isPending, isError, isSuccess, error } = useQuery(/*...*/);
```