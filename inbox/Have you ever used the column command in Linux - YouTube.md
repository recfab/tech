---
created: 2025-02-07T17:12:21-08:00
extracted_from: "[[2025-02-07]]"
title: Have you ever used the "column" command in Linux? - YouTube
url: https://www.youtube.com/watch?v=uL7KvRskeog
---
- channel: Veronica Explains
- part of util/linux package, and is available on BSDs
- this covers the basic uses of column. While the command does support additional options, for more complex uses, Veronica recommends AWK
- `cat file-with-list.txt | column`
	- alt `column file-with-list.txt`
	- (piping is more common)
- option `-t` for table mode
	- option `-s` for separator/delimiter
	- option `-N` for "neat output" to name the columns of the table
	- option `-H` to hide columns by name in the output
	- option `-O` to change the output order of the columns, or choose specific columns
	- `cat /etc/passwd | column -t -s ":" -N USERNAME,PW,UID,GID,COMMENT,HOME,INTERPRETER -H PW`
- option `-J` for JSON output
	- option `-n` for naming the table