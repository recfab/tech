---
website: https://brew.sh/
---
# Homebrew

A package manager for macOS.
I think it supports some Linuxes now also.

I've only ever been an end user of homebrew--I've never written a recipe--so these notes are focused on that use case.

You can install open source packages from the default "tap" (a repository basically) using 

```shell
$ brew install package-name
```

Not all packages are in the default tap, so the `tap` command allows you to add new ones.
Software that isn't in the default repo will usually include the relevant tap command in their README

```shell
$ brew tap repo/path
```

The argument, `repo/path` corresponds to a repo on github e.g. `brew tap atlassian/homebrew-acli` corresponds to https://github.com/atlassian/homebrew-acli.

Some commands take a `--cask` flag. Casks are macOS apps which are not open source, but still installable through homebrew.
