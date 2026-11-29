---
up: "[[areas/recfab-net/inbox/MySQL|MySQL]]"
---
# MySQL 8.0 manual 17.1.3.1 GTID Format and Storage

link: https://dev.mysql.com/doc/refman/8.0/en/replication-gtids-concepts.html

A "global transaction identifier" (GTID) is created for every transaction on the source and is unique across all servers in the replication topology. It is represented as `<source_id>:<transaction_id>` where `<source_id>` is typically the `server_uuid` of the server and `<transaction_id>` is a monotonically-increasing, 1-based, sequence number with no gaps.

"client transactions" are commited on the source. "replicated transactions" are reproduces on the replicas. Client transactions that are written to the binlog are assigned a monotonically increasing GTID. A client transaction may not be written to the binlog e.g. because it was read-only or filtered out, will not be assigned a GTID.

GTIDs can be applied to the same replica at most once, and receipt of the GTID will be persisted by the replica, even if it is not written to the replica's own binlog. "Persistence" here, means that it is written to the system table `mysql.gtid_executed`.

aside: A "Purged" GTID is the id of a transaction that has been committed but is not present in a binlog file. See 
https://dev.mysql.com/doc/refman/8.0/en/replication-options-gtids.html#sysvar_gtid_purged

A GTID set is a single GTID or range of GTIDs. Representation: GTID ranges are represented as a colon-delimited string, where the first item is the source_id and subsequent items are "intervals". Intervals can be either a single sequence_number, or a range of sequence numbers in `M-N` format. Ranges from multiple servers can be part of the same set, in which case the sources are separated by commas.

Example from the docs: 
`2174B383-5441-11E8-B90A-C80AA9429562:1-3, 24DA167-0C0C-11E8-8442-00059A3C7B00:1-19`.

```sql
CREATE TABLE gtid_executed (
    source_uuid CHAR(36) NOT NULL,
    interval_start BIGINT(20) NOT NULL,
    interval_end BIGINT(20) NOT NULL,
    PRIMARY KEY (source_uuid, interval_start)
)
```

This table is cleared it you execute `reset master`.

This table will be compressed periodically by replacing sequential intervals for the same source with a single, larger interval.

When binary logging is enabled, this table will be compressed on binary log rotation. 

When binary logging is disabled, this table will be compressed after a certain number of transactions occur, determined by [gtid_executed_compression_period](https://dev.mysql.com/doc/refman/8.0/en/replication-options-gtids.html#sysvar_gtid_executed_compression_period) on a foreground thread named `thread/sql/compress_gtid_table`. This thread is not visible in `show processlist` but is visible in the `performance_schema.threads` table.

