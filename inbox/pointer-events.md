---
created: "2025-10-24T11:03:01-07:00"
day: "[[2025-10-24]]"
---
Governs whether an element can trigger pointer events.


## Values

There are a bunch of values used only by SVGs. I'm skipping them here for now. For HTML, the two values to care about are `auto` and `none`.

### `auto` 

This is the default.

### `none`

- the element is never the target of pointer events
- events will pass thru to whatever is underneath
- can override for child nodes
- however, it will trigger any event listeners on the parent due to event bubbling

## References

- [pointer-events - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/pointer-events)
