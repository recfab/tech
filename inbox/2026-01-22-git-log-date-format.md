---
created: 2026-01-22T13:50:56-08:00
date: 2026-01-22
title: How to format the commit date in the output of 'git log'
---
- git log can take a `--date=format` option
	- can take a named format, or `format:` followed by a `strftime` format string (i.e. what the builtin `date` command uses)
		- e.g.: `format:'%Y-%m-%d %H:%M'`
	- builtin named formats
		- `iso`
		- `iso-strict` (or iso8601)
		- `relative`
		- `local`
		- `rfc` - RFC 2822 format
		- `short`
		- `raw` seconds since epoch, with tz offset e.g. `1768332301 -0800`
		- `unix` seconds since epoch `e.g. 1768332301`
	- can set the default format using the config key `log.iso`
		- this affects any command that display commit dates e.g. `log`, `show`, `blame`
## References

- git
	- [Git - git-log Documentation](https://git-scm.com/docs/git-log)
	- https://git-scm.com/docs/git-log#_date_formats
	- [Git - pretty-formats Documentation](https://git-scm.com/docs/pretty-formats)
- strftime
	- [strftime(3) - Linux manual page](https://man7.org/linux/man-pages/man3/strftime.3.html)
	- [Python strftime reference cheatsheet](https://strftime.org/)