---
tags: []
---
# Tablet

- https://vitess.io/docs/archive/14.0/concepts/tablet/
- https://vitess.io/docs/archive/14.0/user-guides/configuration-basic/vttablet-mysql/
- combo of 
	- vttablet
	- [[areas/recfab-net/inbox/MySQL]]
## Tablet Modes

### `PRIMARY` 
- deprecated alternative: `MASTER`
- what it says on the tin 
### Promotable to PRIMARY
- `REPLICA`
	- what it says on the tin
### Not promotable to PRIMARY
- `RDONLY`
	- used for background processes 
		- backups
		- dumping data to other systems
		- heavy analytical queries
	- Will not semi-sync ack
		- by design so that RDONLY is never the best candidate for promotion
- `BACKUP`
	- stopped replication at snapshot to it can upload a new backup
	- returns to previous type afterwards
- `RESTORE`
	- started with no data and is restoring itself
	- will become `REPLICA` or `RDONLY` when ready
- `DRAINED`
	- reserved for Vitess background process
		- e.g. `RDONLY` tablets for resharding
