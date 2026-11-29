---
created: 2025-10-22T13:53:48-07:00
up: "[[React]]"
---

## Syntax Example

```ts
const markup = { __html: '<p>some raw html</p>' };  
return <div dangerouslySetInnerHTML={markup} />;
```

## Recommendations

- only use with trusted and sanitized input; otherwise you leave yourself open to an XSS attack
- create the `{ __html: "..." }` object at the same spot you generate the html to clearly mark it as dangerous.
	- That is, avoid code like this: `<div dangerouslySetInnerHTML={{__html: markup}} />`

## References

- [Common components § Dangerously setting the inner HTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)
