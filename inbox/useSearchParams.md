---
created: 2025-10-27T11:43:55-07:00
day: "[[2025-10-27]]"
up: "[[react-router]]"
---
This is how you work with query strings in [[react-router]].

```tsx
import { useSearchParams } from "react-router";

export function SomeComponent() {
  const [searchParams, setSearchParams] = useSearchParams();
  // ...
}
```

`searchParams` is an instance of [[URLSearchParams]].

It is stable reference so can be used as a dependency in [[useEffect]] calls.

It's mutable so you can modify `searchParams` directly, but changes will only reflect in the URL bar of the browser if you use `setSearchParams`.

Can take a `defaultInit` argument to set default values for the parameters when they don't exist. The simplest version of this is an object with kvps, but it can take an array of tuples, or an existing [[URLSearchParams]] instance.

> [!warning]
> This hook is implemented with [[useLocation]], which can only be used inside the context of a `<Router/>` component.

## References

- https://reactrouter.com/api/hooks/useSearchParams
