---
day: "[[2025-08-19]]"
created: "2025-08-19T11:01:51-07:00"
---

- for cross-origin comms
	- page and a popup
	- iframe and parent frame
- send a message to the target window which must define a handler
- must have open window object e.g. via window.open or the `contentWindow` attribute of the iframe
- params
	- message: MessageEvent 
	- transfer: Transferable Objects 
		- this is about transferring an object between contexts, where IIUC, "context" basically means "window" but probably means something like a specific thread scope
	- targetOrigin
	- (transfer and targetOrigin can also be wrapped in an `options` object)
- security concerns (XSS attack)
	- any window can send a message to any other window as long as there is a handle to it
	- so you need to verify your message is coming from a trusted location fist using `source` and `origin` properties
	- always use a real origin instead of the wildcard when sending messages, since the wildcard origin could potentially be hijacked by another window
- pattern: the event on the message handler has a `source` property, which is a window object, so when replying to a message, you can call postMessage on the source property and use the incoming `event.origin` as the targetOrigin

```js
event.source.postMessage( "hi there yourself! the secret response is: rheeeeet!", event.origin, );
```

## References

- [Window: postMessage() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)
- https://developer.mozilla.org/en-US/docs/Web/API/MessageEvent
- https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Transferable_objects