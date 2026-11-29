---
created: 2024-04-04T11:28:48-07:00
---
# `VTOrc`

- constantly reading data from mysql instances
	- if sees replica is down, will try to restart replication
	- if sees primary is down, will try to reparent
		- will always reparent to most recently written replica

## SLA: 30s

- vtorc intervention times
	- typically intervenes within 1.5s
	- up to 3s is normal
	- over 30s is abnormal and outside our SLA

## Links

- [The Vitess Docs \| VTOrc](https://vitess.io/docs/15.0/user-guides/configuration-basic/vtorc/)
