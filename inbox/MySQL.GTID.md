---
created: 2024-10-02T08:53:32-07:00
extracted_from: "[[2023-06-13 1100 Standup and Alert Review]]"
---
GTID https://dev.mysql.com/doc/refman/5.7/en/replication-gtids-concepts.html
		- Global transaction id
		- 2 parts
			- primary's unique id
			- incrementing integer
		- let's us track to make sure the replicas math
		- day-to-day
			- check lags by comparing how many GTIDs are replicated
				- we have metrics
				- mismatches causes by failovers