---
url: https://mysql.rjweb.org/doc.php/index_cookbook_mysql
tags:
up: "[[areas/recfab-net/inbox/MySQL]]"
---
# MySQL - Building the best INDEX for a given SELECT

> Here's the way to approach creating an INDEX, given a SELECT. Follow the steps below, gathering columns to put in the INDEX in order. When the steps give out, you _usually_ have the 'perfect' index.  
>   
>     1.  Given a WHERE with a bunch of expressions connected by AND: Include the columns (if any), in any order, that are compared to a constant and not hidden in a function.  
>     2.  You get one more chance to add to the INDEX; do the first of these that applies:  
>     ⚈   2a. One column used in a 'range' -- BETWEEN, >, LIKE w/o leading wildcard, etc.  
>     ⚈   2b. All columns, in order, of the GROUP BY.  
>     ⚈   2c. All columns, in order, of the ORDER BY.

**Indexes are b-trees**

> BTrees allow very efficient for  
    ⚈  Given a key, find the corresponding row(s);  
    ⚈  "Range scans" -- That is, start at one value for the key and repeatedly find the "next" (or "previous") row.

**Clustered Indexes store the index information with the row data.** With InnoDB PKs are clustered indexes.

For secondary keys, it reads the index stored in its own B-tree, to find the PK, then reads the clustered index for the row data.

In MyISAM, all indexes are separate b-trees. Leaf nodes are typically byte offsets into the data file.

**Ordering of the fields in the index relative to ordering of the fields in the query is important.** This advice applies in WHERE, ORDER BY and GROUP BY clauses. Caveat: in WHERE clauses with multiple (=) checks, those fields can be in any order. Range scans must be in order.

Single-field indexes on fields with low cardinality (e.g. a boolean `flag` field) is not useful and the execution engine may choose to do a full table scan anyway. However, including a low cardinality field in a composite index can be very useful.

An **index containing all fields in the query is called a *Covering index***. In such cases, the query engine may not need to look at the table data at all, since all the data needed is in the index. Note that prefix indexes cannot cover.

**Prefer fewer indexes and remove redundant ones e.g. `INDEX(a)` is redundant when `INDEX(a, b)` exists.** Note, however, that because ordering matters **`INDEX(b)` would not be redundant**.

Indexes must be updated when data is changes (inserts, updates and deletes), which can slow those operations down.

`WHERE a=1 OR a=2` is often optimized to `WHERE a IN (1,2)`

In cases where the optimizer cannot improve a query, you may be able to force it to by using a `UNION` as each part of a `UNION` is optimized separately.

You cannot index `TEXT`, `BLOB`, large `VARCHAR` or large `BINARY` columns. However you can create a prefix index using part of the field e.g. `INDEX(foo(20))` would index the first 20 characters of `foo`.

Tip: for dates, use `INTERVAL` to avoid having to calculate end-of-month yourself, e.g. `WHERE date_col >= <some date> AND date_col < <some date> + INTERVAL 3 MONTH`.

> Use ON for saying how the tables are "related". Use WHERE for "filtering", by specifying which rows to keep. For human consumption, please put the conditions in WHERE or ON according to that rule.  
>  
> The Optimizer sees clauses in WHERE and ON as equivalent except in the case of LEFT JOIN.

A _nested loop join_ is when the execution engine finds the appropriate row in the first table, then looks up the corresponding record in the other table. An _index merge_ is when it scans both tables and filters them down to the correct rows afterward. Nested loop joins are more common. Which table is "first" is decided by the optimizer.

Use `EXPLAIN` before and after adding an index to verify the optimizer has the same understanding of the query and index that you do.

Sub-queries, or "derived tables" do not have indexes, although sometimes the optimizer will make an index on the fly. This will show in `EXPLAIN` as `auto-key`. Consider rewriting the query with a JOIN when the optimizer cannot create an `auto-key`.

For information about partitioning, see [PARTITION Maintenance in MySQL](https://mysql.rjweb.org/doc.php/partitionmaint)

Can use `FULLTEXT` indexes on large CHAR, VARCHAR and TEXT columns, using the syntax `MATCH (...) AGAINST (...)`. This syntax supports multiple columns e.g. `MATCH (company, product, description)` and you should use this syntax in place of comparing each field individually with `LIKE %string%`. 

- [<] Read more about FULLTEXT searches at [MySQL - MySQL 8.0 Reference Manual - 12.9 Full-Text Search Functions](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search.html) 

A `+` in front of a word in the `AGAINST(...)` clause means that word is mandatory. The blog says to avoid doing this with short words but does not explain why.

Use `EXPLAIN FORMAT=JSON` to get additional details about the cost analysis and various steps. For even more information, you can use the _optimizer trace_ by with `SET optimizer_trace='enabled=on'`, running your query, then selecting from `INFORMATION_SCHEMA.OPTIMIZER_TRACE`. 

- There are additional variables related to the optimizer trace. Read about them in the manual. For reference, two listed in this blog are `optimizer_trace_offset` and `optimizer_trace_limit`. 

EXPLAIN only gives an estimate of the number of rows affected and often this is a poor estimate. You can get better estimate by flushing the the status with `FLUSH STATUS` before running your query, and running `SHOW SETTION STATUS LIKE 'Handler%'` afterwards. There is some manual work to get the answer and results marked `Handler_read_%` will help you here.
