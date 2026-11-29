---
presenter: "[[Antonios Gkogkakis]]"
url: https://hubspot.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e626eef1-5c0d-4684-8c8c-ac7801068dba&start=8.273126
---
# An in-depth look at MySQL indexes (Panopto)

Example: data in a simple text file (not a RDBMS)

Inserts are easy: just put them at the end of the file.

Lookup by specific ID might be harder

Simple index: store the byte offset of each row in the file

also store the index on disk but it's much smaller, having just (ID, byte offset) and can often be kept in memory

(was having trouble keeping up and pausing/unpausing the video while typing, so i took more notes starting on page 289 of green physical notebook. These are kind of raw. hopefully they still make sense later)

When and index grows can create and index for your index

group orig index by block

map row id -> block (representative row)

keep doing this and each level takes less space, meaning less disk i/o

rotate this and you have a B+ tree

follow until you reach a leaf node to get the actual leaf node. each visit is a disk i/o

Storage engine is an abstraction on this stuff. we use InnoDb

`show index from <tbl> where key_name = <index_name>`

term: nodes of idx are called "pages". by default each page is 16k

physical storage:

Abstraction: "tablespace"

`system` tablespace stored in `ibdata1`

when using `innodb_file_per_table` each table is stored in a `.ibd` file

range scans

e.g. `select name from employees where years > 1` 

create a new index on `name, years`

updates and deletes can cause "page splits"

`merge_threshold` (default 50%) defines when to try to merge pages

ex: 10k inserts with random ids `id: varchar(37)` - will select pages randomly, often causing page splits, creating lots of pages and you may not touch those pages again

tool: innodb ruby (sp?)

ex: 10k records with autoinc ints as id -> fills the pages efficiently

large keysize may not stay in memory

tips:

- sequential keys => fast inserts
- keep keys smapp
- logically greoup composite kyes e.g. based on portal_id and use in multi-selects, inserts
- delete data in bulk to reduce table size. piecemeal deletes won't do this because of `merge_threshold`
- delete in pk order to recude i/o and cpu utilization

optimizations:

split lage tables into multiple based on columns that are accessed together
soft deletes still take space. consider moving toa. different table

can ident when have too many indexes by watching memory usage in buffer pool and performance

can "rebuild" an index to force merge pages

compare: postgress uses a "heap file"