---
aliases:
- Open Systems Interconnection model
---
up:: [[Network Engineering]]

- 7 layers of networking
	- L1: Physical layer
		- the nodes
	- L2: Data Link Layer
		- how data is formatted for transmission,
		- MAC addresses
	- L3: Network
		- Routers
	- L4: Transport
		- TCP - packet
			- Transmission Control Protocol
			- did you get what I meant to send?
			- Wireshark
		- UDP - datagram
			- User Datagram Protocol
			- datagram is a block of data without an IP associated (no address headers)
		- TLS
	- L5: Session
		- connection between applications
		- NetBIOS
		- RPC
	- L6: Presentation
		- data formatting
		- character encoding
		- encryption
	- L7: Application
		- HTTP
		- FTP
		- all the fancy stuff the (e.g.) browser does for you
- TCP/IP defines what a `port` is
- NLB (L3)
	- like ELB but can operate on any port
	- for AWS NLBs can do TLS cert termination even though normally could not
- ELB (L3 and L4)
	- 2 ports `80` and `443`
	- Target group is elastic
	- cannot terminate certs
- ALB (L7)
	- can speak primitives of layer 7 function
	- can inspect request, e.g. extract path and route based on that
		- path-based routing
	- can terminate certs
	  
	  L3 = where you get an IP
	  L4 = where you use it
## References
-