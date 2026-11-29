---
created: 2026-06-07T18:57:12-07:00
title: rsync reference
---
# rsync reference

```shell
$ rsync -av "/path/to/source-dir/" "/path/to/dest-dir/"
```

## flags

- `-a`, `--archive` = archive mode, shorthand for `-Dgloprt`.
- `-D` = device files
- `-g` = group files
- `-l` = preserve symlinks
- `-o` = owner files
- `-p` = permissions
- `-r` = recursive
- `-t` = show timestamps
- `-v` = verbose
