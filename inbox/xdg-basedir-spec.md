---
created: 2026-01-27T22:13:24-08:00
date: 2026-01-27
title: XDG Base Directory Specification
url: https://specifications.freedesktop.org/basedir/latest/
---
- This spec defines a common structure for the user's home directory
- It recommends storing executables in `$HOME/.local/bin` and that distros add that directory the to `$PATH`, but doesn't specify an envvar for this purpose
- envvars
	- paths must be absolute; separate multiple paths with the path separate, usually a colon (`:`)
	- `*_HOME` should take precedence over the corresponding `*_DIRS`
	- `$XDG_DATA_HOME`
		- data files
		- default: `$HOME/.local/share`
	- `$XDG_CONFIG_HOME`
		- config 
		- default: `$HOME/.config`
	- `$XDG_STATE_HOME`
		- contains data which should survive restarts, but is not important enough to be stored in `$XDG_DATA_HOME`
	- `$XDG_DATA_DIRS`
		- order set of directories to search for data files
		- default: `/usr/local/share/:/usr/share/`
	- `$XDG_CONFIG_DIRS`
		- ordered set of directories to search for config files
		- `/etc/xdg`
	- `$XDG_CACHE_HOME`
		- non-essential cache data
		- default: `$HOME/.cache`
	- `$XDG_RUNTIME_DIR`
		- non-essential runtime files
## Related

- [[XDG etymology]]
- [[Filesystem Hierarchy Standard]]
- https://news.ycombinator.com/item?id=43274756 xdg-ninja
	- Finds files in $HOME that violate XDG conventions