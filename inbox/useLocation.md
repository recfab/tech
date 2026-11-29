---
created: 2025-10-27T12:08:50-07:00
day: "[[2025-10-27]]"
up: "[[react-router]]"
---
> [!warning]
> This hook can only be used in the context of a `<Router/>` component. 
> By extension, the same is true of any hooks which are implemented with this hook, e.g. [[useSearchParams]].

Returns the current `Location` object for the router.

```ts
interface Location<State> {
    hash: string;
    key: string;
    pathname: string;
    search: string;
    state: State;
}
```


## References

- [useLocation \| React Router](https://reactrouter.com/api/hooks/useLocation)
- [Location \| React Router API Reference](https://api.reactrouter.com/v7/interfaces/react_router.Location.html)