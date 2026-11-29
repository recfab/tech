---
created: 2024-10-02T08:54:10-07:00
extracted_from: "[[2023-06-13 1100 Standup and Alert Review]]"
---
bin log https://dev.mysql.com/doc/refman/5.7/en/binary-log.html
		- bin logs are row based
		- it's how we do the row based replication
			- bin logs sent from NA1 -> EU1 by BLP
			- main time we look at this is when stuff breaks