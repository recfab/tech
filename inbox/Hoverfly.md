---
created: 2025-04-14T16:48:14-07:00
---
- "Hoverfly is a lightweight, open source API simulation tool. Using Hoverfly, you can create realistic simulations of the APIs your application depends on."
	- so solving the same problem as Pact.io?
- "dependency sandbox"
- hoverctl
- hoverfly app server
	- starts as a proxy server by default
	- can be run as webserver if you cannot configure your client to use a proxy
- proxy servers should set certain headers
	- https://en.wikipedia.org/wiki/X-Forwarded-For
	- https://en.wikipedia.org/wiki/X-Real-IP
	- https://en.wikipedia.org/wiki/X-Forwarded-Proto
- modes (can only run one at a time)
	- Capture mode (proxy server only)
		- captures requests and responses
		- enable stateful mode when the response changes each time you call it
	- Simulate mode
		- plays back captured requests and responses to avoid dependency on running service
		- if captured with stateful mode enabled, will play back in sequence
	- Spy mode
		- like simulation mode, but will capture if a request isn't found in the simulation
	- Synthesize mode
		- provide simulation data via a middleware
		- use when recording with capture mode is too difficult
	- Modify mode (proxy server)
		- another middleware based mode, but this one also passes the request onto the downstream, with the opportunity to change it
			- example use case: change the api key you use to auth with third party api
	- Diff mode
		- detects differences between simulated response and real response, and serves that info on `GET /api/v2/diff`.
		- no use case on this page
## Environment Variables

- [[HTTP_PROXY]]
- [[HTTPS_PROXY]]

## References

- https://docs.hoverfly.io/en/latest/